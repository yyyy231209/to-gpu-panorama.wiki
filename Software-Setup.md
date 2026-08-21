# 软件环境 · Wiki

> **Software Setup** — Mali OpenCL headers + libmali-x11 driver, Rockchip MPP, RGA (libim2d), OpenCV4, dma_heap.

---

## 依赖总览 / Overview

| 依赖 | 包 / 来源 | 关键产物 |
|---|---|---|
| Mali OpenCL 头文件 | Mali OpenCL SDK 或板端 libmali 包 | `CL/cl_ext.h`（含 `clImportMemoryARM`） |
| Mali GPU OpenCL 驱动 | 板端 GPU 驱动包（libmali-x11） | `libOpenCL.so.1`（SONAME `libmali.so.1`） |
| Rockchip MPP | `librockchip-mpp-dev` | `librockchip_mpp`、`rockchip/*.h` |
| RGA | `librga-dev` | `librga` / `rga/im2d.h` |
| OpenCV 4 | `libopencv-dev` | highgui / imgproc / core |
| 内核 dma_heap | 内核开启 DMA-BUF heap（CMA） | `/dev/dma_heap/cma-uncached` |

---

## Mali OpenCL 头文件与 libmali-x11 / Mali OpenCL

这是本工程**最关键**的依赖：`warp_pipe.h` 使用了 ARM Mali 私有扩展 `clImportMemoryARM` 与 `cl_import_properties_arm`。这两个声明**只存在于 Mali 提供的 `CL/cl_ext.h`**，通用 Khronos 头不含，编译会报 `clImportMemoryARM was not declared`。

- 头文件需在编译包含路径中：仓库 `Makefile` 的 `CPPFLAGS` 为 `-I. -I/usr/local/include -I/usr/include/opencv4`；若 Mali 头文件安装在非默认路径（如 `/usr/include/mali`），需在 `CPPFLAGS` 追加 `-I<该路径>`。
- 驱动库固定在 `/usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1`，其 SONAME 是 `libmali.so.1`。
- **不能**链接通用 ICD loader `/lib/aarch64-linux-gnu/libOpenCL.so.1`，否则缺少 `clImportMemoryARM`（导入 DMA-BUF 必需）。

`make check-libs` 会验证 `ldd` 结果：

```
libmali.so.1 => /usr/lib/aarch64-linux-gnu/libmali-x11/libmali.so.1
Mali OpenCL link check: OK
```

---

## Rockchip MPP / MPP

```bash
sudo apt install librockchip-mpp-dev
```

提供 MJPEG → NV12 的硬件解码 API（`mpp_create` / `mpp_init` / `mpp_buffer_import` / `decode_put_packet` / `decode_get_frame`）。包名与软件源以板端发行版 / 厂商源为准。

---

## RGA（librga / libim2d）/ RGA

```bash
sudo apt install librga-dev
```

提供 2D 图像加速器驱动，工程使用 `im2d` 的显式 API（`wrapbuffer_fd_t` + `imcvtcolor`）完成 NV12 → BGR 转换，输入输出均为 DMA-BUF fd。

---

## OpenCV 4 / OpenCV4

```bash
sudo apt install libopencv-dev
```

- 窗口模式显示（`cv::imshow` / `cv::putText`）与 `cv::Mat` 包装 RGB DMA-BUF；
- 生成 remap 表时可参考 `cv::initUndistortRectifyMap`（见 [Remap-Guide](Remap-Guide)）。
- 头文件路径 `-I/usr/include/opencv4`。

---

## dma_heap（CMA）/ dma_heap

内核需开启 DMA-BUF heap 并挂载 CMA heap，程序运行依赖 `/dev/dma_heap/cma-uncached`：

- `dma_buf_alloc` 打开该节点并用 `DMA_HEAP_IOCTL_ALLOC` 分配物理连续、CPU 可 mmap 的内存；
- 该节点一般需要 `sudo` 权限（`README` 中运行命令带 `sudo`）。

---

## 安装命令汇总 / Install summary

```bash
# MPP 硬解
sudo apt install librockchip-mpp-dev

# RGA（libim2d）
sudo apt install librga-dev

# OpenCV 4
sudo apt install libopencv-dev

# Mali OpenCL 头文件 + libmali-x11 驱动：来自板端 GPU 驱动包 / Mali OpenCL SDK
#   头文件 → 编译包含路径（含 CL/cl_ext.h 的 clImportMemoryARM；如 /usr/include/mali，需加入 CPPFLAGS）
#   驱动库 → /usr/lib/aarch64-linux-gnu/libmali-x11/libOpenCL.so.1

# 内核 dma_heap：确认存在
ls -l /dev/dma_heap/cma-uncached
```

安装后先 `make -j2 && make check-libs`，链接自检通过再运行基准。

---

**回首页**：[Home](Home)
