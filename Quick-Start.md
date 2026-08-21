# 快速开始 · Wiki

> **Quick Start** — build with `make`, run the `warp_pipe_bench` headless benchmark, and read the FPS output.

---

## 前置条件 / Prerequisites

在 RK3588 板端（aarch64 Linux）上构建与运行，需要先具备以下环境（详见 [Software-Setup](Software-Setup)）：

| 依赖 | 作用 |
|---|---|
| Mali OpenCL 头文件（`CL/cl_ext.h` 含 `clImportMemoryARM`） | 编译期声明 ARM 私有扩展 |
| libmali-x11 驱动（`libOpenCL.so.1`，SONAME `libmali.so.1`） | 提供 Mali GPU OpenCL 运行时 |
| Rockchip MPP（`librockchip_mpp`） | MJPEG → NV12 硬解 |
| RGA（`librga` / `libim2d`） | NV12 → BGR 颜色转换 |
| OpenCV 4（highgui / imgproc / core） | 窗口显示与辅助 |
| 内核 DMA-BUF heap（`/dev/dma_heap/cma-uncached`） | CMA 物理连续内存 |

---

## 构建 / Build

```bash
cd to-gpu-panorama
make -j2
make check-libs
```

`make` 产出可执行文件 `warp_pipe_bench`；`make check-libs` 是**链接自检**，会执行 `ldd` 并校验实际选中的 OpenCL 库：

```
libmali.so.1 => /usr/lib/aarch64-linux-gnu/libmali-x11/libmali.so.1
librockchip_mpp.so ...
librga.so ...
Mali OpenCL link check: OK
```

若末行不是 `Mali OpenCL link check: OK` 而是 `ERROR: Mali OpenCL driver is not selected`，说明链接到了通用 ICD loader 而非 Mali 驱动，请参考 [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting)。

> 链接参数由 `Makefile` 固定为 `-l:libOpenCL.so.1 -lrga -lrockchip_mpp -lopencv_highgui -lopencv_imgproc -lopencv_core -pthread`，并带 `-Wl,-rpath,/usr/lib/aarch64-linux-gnu/libmali-x11`。

---

## 无头基准运行 / Headless benchmark

程序使用 `/dev/dma_heap/cma-uncached`，当前需 `sudo`：

```bash
sudo ./warp_pipe_bench /dev/video21
```

多路时继续追加真实视频节点，最多 4 路：

```bash
sudo ./warp_pipe_bench /dev/video21 /dev/video23 /dev/video25 /dev/video27
```

不带参数时使用默认设备 `/dev/video21 /dev/video23`（2 路）。设备号仅为示例，先用 `v4l2-ctl --list-devices` 确认节点，不要把 UVC metadata 节点当作视频输入。

按 `Ctrl+C` 程序会请求所有 Worker 停止并逐个 join，最终打印 `done` 退出。

---

## 输入约束 / Input constraints

- 相机必须输出 **1280x720 MJPEG**。
- 代码中 `W`/`H`/`STRIDE`（1280×720）、`NV12_SIZE` 与 remap 表尺寸均硬编码为 1280×720，MPP 解码器也固定为 MJPEG。
- 非 1280×720 或非 MJPEG 输入会导致解码失败或缓冲尺寸不匹配；采集阶段会先报错 `camera did not accept a valid MJPEG capture format`（详见 [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting)）。

---

## 期望输出 / Expected output

启动后依次看到采集格式回读信息与基准统计：

```
[cam1] camera opened
width = 1280
height = 720
pixelformat = MJPG
=== 2-camera headless benchmark ===
Press Ctrl+C to stop
[cam1] running benchmark...
[cam2] running benchmark...
[cam1] 30 frames 1.2s = 25.0 FPS
[cam2] 30 frames 1.2s = 24.8 FPS
...
done
```

FPS 统计以**每 30 帧**为周期打印一次，格式为：

```
[<窗口名>] 30 frames <秒数>s = <帧率> FPS
```

`<窗口名>` 为 `cam1`~`cam4`（按命令行设备顺序编号）。FPS 数值取决于相机帧率与平台负载，以上仅为示意。

---

**回首页**：[Home](Home)
