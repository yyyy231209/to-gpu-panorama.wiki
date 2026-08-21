# 架构详解 · Wiki

> **Architecture Deep Dive** — V4L2 capture → MPP decode → DMA-BUF → Mali OpenCL warp (`clImportMemoryARM`) → RGA output.

---

## 总体数据流 / Data flow

单路处理链路如下，全程以 DMA-BUF 句柄在组件间传递，避免 CPU 侧拷贝：

```
V4L2 MJPEG (DMA-BUF)
        │
        ▼
MPP 解码 (MJPEG → NV12)
        │  mpp_buffer_get_fd()
        ▼
clImportMemoryARM ──▶ Mali GPU OpenCL warp (NV12 remap)
        │
        ▼
RGA imcvtcolor (NV12 → BGR)
        │
        ▼
RGB DMA-BUF（无头基准中仅统计 FPS；窗口模式下显示）
```

每个 Worker（`WarpPipe`）拥有**独立的** V4L2 流、MPP 解码器、OpenCL 上下文与 RGA 调用，互不共享。

---

## V4L2 采集 / V4L2 capture

`v4l2_streaming.cpp` 负责每实例的私有采集：

1. `open(dev, O_RDWR | O_NONBLOCK | O_CLOEXEC)` 打开视频节点；
2. `VIDIOC_S_FMT` 请求 `V4L2_PIX_FMT_MJPEG`、1280×720，再 `VIDIOC_G_FMT` 回读并校验确为 MJPEG；
3. 从 CMA heap 分配 `V4L2_CAPTURE_BUFFER_COUNT = 4` 个 DMA-BUF（`cma-uncached`）作为采集缓冲；
4. `VIDIOC_REQBUFS`（`V4L2_MEMORY_DMABUF`）→ 逐个 `VIDIOC_QBUF` → `VIDIOC_STREAMON`。

取帧用 `poll()`（超时 200ms）+ `VIDIOC_DQBUF`，帧结构 `MjpegFrame` 记录 `dma_fd`、`bytesused`、`sequence` 与 `timestamp`。

---

## MPP MJPEG 硬解 / MPP decode

`mpp.cpp` 用同步模式解码：`mpp_init(MPP_CTX_DEC, MPP_VIDEO_CodingMJPEG)`，输出格式固定 `MPP_FMT_YUV420SP`（NV12）。

- 输出缓冲按 `hor_stride * ver_stride * 2` 分配（保守容量，`hor_stride = MPP_ALIGN(1280,16) = 1280`、`ver_stride = MPP_ALIGN(720,16) = 720`）；OpenCL 导入侧按 `warp_pipe.cpp` 的 `NV12_SIZE = STRIDE * H * 3 / 2`（标准 NV12 尺寸）导入，导入尺寸小于缓冲容量，安全；
- 输入侧用 `mpp_buffer_import`（`MPP_BUFFER_TYPE_EXT_DMA`）把 V4L2 的 MJPEG DMA-BUF 直接导入 MPP，**不解包拷贝**；
- `mpp_meta_set_frame(KEY_OUTPUT_FRAME)` 把预分配的 NV12 帧绑定到包上，`decode_get_frame` 取回后校验帧指针、`errinfo`/`discard`/`info_change` 与输入包回环。

返回约定（`mpp_dec_frame`）：`0` 输出就绪；`-1` 解码器已复位、帧丢弃；`-2` 复位失败、须关闭复用该 DMA-BUF 前先 `cp_close`。

---

## DMA-BUF 与 CMA heap / DMA-BUF & CMA

`dma_alloc.cpp`（源自 Rockchip RGA samples，Apache-2.0）封装 `dma_heap` 分配：

- 打开 `/dev/dma_heap/cma-uncached`，`DMA_HEAP_IOCTL_ALLOC` 得到 fd，再 `mmap` 映射用户态虚拟地址；
- 返回 `{fd, va}`，供 V4L2、MPP、OpenCL、RGA 复用。

全链路共三类 CMA DMA-BUF：4 个 V4L2 采集缓冲、1 个 warp 输出 NV12 缓冲、1 个 RGB 输出缓冲（`W*H*3`）。

---

## Mali GPU OpenCL warp / OpenCL warp

`warp_pipe.cpp` 是 Worker 核心。OpenCL 上下文选择 `CL_DEVICE_TYPE_GPU`（Mali），命令队列用 `clCreateCommandQueueWithProperties`。

**零拷贝导入**是重点——用 Mali 私有扩展 `clImportMemoryARM`，而非 `clCreateBuffer` 拷贝：

```c
cl_import_properties_arm props[] = {
    CL_IMPORT_TYPE_ARM, CL_IMPORT_TYPE_DMA_BUF_ARM, 0
};
int src_fd = mpp_buffer_get_fd(cam.dec.out_buf);   // MPP 输出 DMA-BUF
cl_mem src_cl = clImportMemoryARM(ctx, CL_MEM_READ_ONLY,  props, &src_fd, NV12_SIZE, &err);
cl_mem dst_cl = clImportMemoryARM(ctx, CL_MEM_READ_WRITE, props, &dst_fd,  NV12_SIZE, &err);
```

- `src_cl`：导入 MPP 硬解输出的 NV12 DMA-BUF（`CL_MEM_READ_ONLY`）；
- `dst_cl`：导入 CMA heap 分配的 NV12 输出缓冲（`CL_MEM_READ_WRITE`）；
- `map_x.bin` / `map_y.bin` 用 `clCreateBuffer(CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR)` 一次性上传为常量缓冲。

`warp` kernel 以每个输出像素一个工作项（`global_size = {W, H}`）做**双线性插值重映射**：先算 Y 平面，再算半分辨率的交织 UV 平面，按 `y*dw+x` 读取 `mx`/`my`。执行前 `warp_exec` 会把目标 NV12 清零（Y=0、UV=128），`clEnqueueNDRangeKernel` 后 `clFinish` 同步等待。

---

## RGA 颜色转换 / RGA convert

`rga_convert()` 用 `im2d` 显式 API 把 warp 后的 NV12 转成 BGR：

```c
rga_buffer_t src = wrapbuffer_fd_t(dst_fd, W, H, STRIDE, H, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd_t(rgb_fd, W, H, W, H, RK_FORMAT_BGR_888);
imcvtcolor(src, dst, RK_FORMAT_YCbCr_420_SP, RK_FORMAT_BGR_888);
```

RGB 输出落在 CMA DMA-BUF `rgb_fd` 上；窗口模式下由 `cv::Mat(H, W, CV_8UC3, rgb_va)` 直接包装显示，无头基准不显示。

---

## Worker 与 bench 的关系 / Worker vs. bench

| 组件 | 职责 |
|---|---|
| `WarpPipe`（`warp_pipe.h/.cpp`） | 单路 Worker：持有相机、MPP、OpenCL、RGA 的完整生命周期；对外提供 `init()` / `run()` / `run_bench()` / `stop()` / `close()` |
| `bench.cpp` | 无头基准入口：按参数创建 1~4 个 `WarpPipe`，每个一条线程调 `run_bench()` |

关键差异：`run()` 是**窗口模式**（`cv::imshow` 显示、按 `q` 退出）；`run_bench()` 是**无头模式**，只走 `warp_exec + rga_convert` 并统计 FPS，不显示窗口。`bench.cpp` 只用 `run_bench()`。

`bench.cpp` 注册 `SIGINT`/`SIGTERM` 处理器，触发后调用每个 Worker 的 `stop()`，再 `join()` 所有线程。`cp_next_status()` 的返回值把「超时继续、丢帧计数、致命错误退出」三类情况分派给 `run_bench` 循环处理。

---

**回首页**：[Home](Home)
