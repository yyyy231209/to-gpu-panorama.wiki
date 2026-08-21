# 常见问题 · Wiki

> **FAQ & Troubleshooting** — Mali headers, `clImportMemoryARM` link failure, dma-heap, and camera format mismatch.

---

排查前先跑 `make check-libs`：它能一次性区分「链接库选错」与「头文件缺失」两类问题，节省定位时间。

## Mali 头文件缺失 / Missing Mali headers

**现象**：编译报 `clImportMemoryARM was not declared`、`cl_import_properties_arm was not declared`。

**原因**：`clImportMemoryARM` / `cl_import_properties_arm` 是 ARM Mali 私有扩展，只声明在 Mali 提供的 `CL/cl_ext.h` 里，通用 Khronos 头不含。

**处理**：

1. 安装 Mali OpenCL SDK 或板端 libmali 包的头文件；
2. 确认 Mali 头文件在编译包含路径中（仓库 `Makefile` 的 `CPPFLAGS` 为 `-I. -I/usr/local/include -I/usr/include/opencv4`；若头文件装在 `/usr/include/mali` 等非默认路径，需在 `CPPFLAGS` 追加 `-I<该路径>`）；
3. 确认 `warp_pipe.h` 里 `#define CL_TARGET_OPENCL_VERSION 300` 后包含 `<CL/cl_ext.h>`。

---

## clImportMemoryARM 链接失败 / clImportMemoryARM link failure

**现象**：编译通过但链接报 `undefined reference to clImportMemoryARM`，或运行时提示符号缺失。

**原因**：链接到了通用 ICD loader `/lib/aarch64-linux-gnu/libOpenCL.so.1`，而非 Mali 驱动；该 loader 不导出 `clImportMemoryARM`。

**处理**：

- 保持 `Makefile` 的链接参数：`-L/usr/lib/aarch64-linux-gnu/libmali-x11 -l:libOpenCL.so.1` 及 `-Wl,-rpath,...`；
- 运行 `make check-libs` 验证 `ldd` 显示：
  ```
  libmali.so.1 => /usr/lib/aarch64-linux-gnu/libmali-x11/libmali.so.1
  ```
  若出现 `ERROR: Mali OpenCL driver is not selected`，说明实际选中的库不正确，需调整 `LDFLAGS` 指向 libmali-x11 目录。

---

## dma-heap 不可用 / dma-heap unavailable

**现象**：运行报 `open dma_heap: No such file or directory` 或 `Permission denied`。

**原因**：

- 内核未开启 DMA-BUF heap（CMA），或未挂载 `/dev/dma_heap/cma-uncached`；
- 普通用户对 `/dev/dma_heap/cma-uncached` 无读写权限。

**处理**：

- 确认节点存在：`ls -l /dev/dma_heap/cma-uncached`；
- 内核配置开启 DMA-BUF heap 并带 CMA heap；
- 按 README 用 `sudo ./warp_pipe_bench /dev/video21` 运行。

---

## 相机格式不符 / Camera format mismatch

**现象**：启动报 `camera did not accept a valid MJPEG capture format`，或解码/缓冲尺寸异常。

**原因**：`v4l2_capture_init` 请求 1280×720 MJPEG 后回读校验失败——相机不接受 MJPEG、`width`/`height`/`sizeimage` 为 0，或分辨率不是 1280×720。

**处理**：

1. 用 `v4l2-ctl --list-formats-ext -d /dev/videoXX` 确认相机支持的 MJPEG 分辨率；
2. 确认代码硬编码 `W/H/STRIDE`、`NV12_SIZE`、remap 表尺寸、MPP 解码格式均为 1280×720 MJPEG，两者必须一致；
3. 换镜头或改分辨率后重新生成 `map_x.bin`/`map_y.bin`（见 [Remap-Guide](Remap-Guide)）。

---

## 其它常见问题 / Other issues

| 现象 | 处理 |
|---|---|
| `cp_open(...) failed` | 视频节点不存在或无权限；用 `v4l2-ctl --list-devices` 确认节点，勿用 UVC metadata 节点 |
| `open map_x.bin failed` / `short read from ...` | remap 表缺失或尺寸不对；确认当前目录下有 1280×720 float32 的 `map_x.bin`/`map_y.bin` |
| `MPP reset failed` / `dropped ... decoded frame(s)` | MJPEG 码流异常导致解码器复位；检查相机码流与 `sizeimage` 容量 |
| `clGetDeviceIDs(GPU) failed` | libmali 驱动未加载或非 GPU 设备；确认 `libmali.so.1` 已选中且板端 GPU 可用 |
| `allocate NV12/RGB DMA-BUF failed` | CMA heap 空间不足或节点缺失，见上文 dma-heap 一节 |

---

**回首页**：[Home](Home)
