# 性能调优 · Wiki

> **Performance Tuning** — GPU warp vs CPU, reading benchmark numbers, and FPS optimization directions.

---

## GPU warp 对比 CPU / GPU vs CPU

本工程是全景拼接演进序列的第 2 代：把最耗时的图像变换（warp）从第 1 代的纯 CPU 搬移到 Mali GPU。

| 维度 | CPU warp | GPU warp（本工程） |
|---|---|---|
| 执行单元 | 通用 CPU 核 | Mali GPU 并行工作项 |
| 数据通路 | 通常需 CPU 侧回读/拷贝 | `clImportMemoryARM` 直接导入 DMA-BUF，零拷贝 |
| 单帧规模 | 1280×720 = 92 万像素串行/受限并行 | 每像素一个工作项，一次 `NDRange` 并行 |

优势的关键在于**零拷贝**：MPP 硬解输出的 NV12 DMA-BUF 通过 `clImportMemoryARM` 直接交给 GPU，无需 CPU 拷贝或回读；warp 输出同样落回 DMA-BUF，再由 RGA 转 BGR。

---

## bench 数据解读 / Reading the benchmark

`run_bench()` 每 30 帧打印一次统计：

```
[cam1] 30 frames 1.2s = 25.0 FPS
```

- **FPS** = `frames / seconds`，反映「采集→解码→warp→RGA」整条链路的吞吐；
- **dropped** 行 `[cam1] dropped N decoded frame(s)` 表示 MPP 解码失败触发复位、帧被丢弃（首次与每 30 帧打印一次）；
- 多路时每条线程独立打印，可对比各相机节点间的一致性。

判读要点：

- 若 FPS 接近相机原生帧率（如 30fps），说明链路不是瓶颈；
- 若 FPS 显著低于相机帧率且伴随 `dropped` 增长，瓶颈多在采集超时或 MPP 解码复位；
- 多路合计吞吐受 GPU/RGA 共享资源与内存带宽共同限制，单路 FPS 会随路数增加而摊薄。

---

## 零拷贝链路 / Zero-copy path

链路中 DMA-BUF 句柄全程传递、不落地拷贝：

```
V4L2 MJPEG DMA-BUF → mpp_buffer_import → MPP 解码 NV12
   → mpp_buffer_get_fd → clImportMemoryARM → GPU warp
   → CMA NV12 DMA-BUF → wrapbuffer_fd_t → RGA NV12→BGR
```

任何一处退化为 `clCreateBuffer`/`memcpy` 都会引入 CPU↔GPU 往返，是 FPS 下降的主要来源。

---

## FPS 优化方向 / Tuning directions

基于当前实现的可观测特征：

| 方向 | 说明 |
|---|---|
| **减少同步等待** | `warp_exec` 每次 `clFinish` 同步阻塞；多帧流水线化（双缓冲 + 事件）可隐藏 GPU 延迟 |
| **扩大采集缓冲** | 当前 `V4L2_CAPTURE_BUFFER_COUNT = 4`；高延迟场景可增加缓冲深度以平滑抖动 |
| **MPP 解码同步化** | 当前单路 `CameraPipe` 刻意同步（`decode_get_frame` 等待本包帧）；多路并发时保证每路独立上下文 |
| **kernel 访存优化** | 双线性采样按 `y*t+x` 顺序访问，注意 NV12 交织 UV 的 stride 对齐；`global_size={W,H}` 已最大化并行度 |
| **remap 表精度** | 保持 `float32` 且尺寸与 `W/H` 一致，避免 kernel 内越界分支拖慢 |
| **平台环境** | 确认链接到 libmali-x11 驱动（`make check-libs`），避免落到通用 ICD loader 造成的缺失与回退 |

调优时优先用 `sudo ./warp_pipe_bench /dev/video21` 单路建立基线，再逐步加到 4 路观察吞吐变化，避免直接多路无法定位瓶颈。

> 注意：FPS 统计每 30 帧刷新一次，观察结果时让程序稳定运行若干周期再读数，避免冷启动与首帧解码抖动影响判断。

---

**回首页**：[Home](Home)
