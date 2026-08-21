# RK3588 GPU 全景变换

> 演进序列第 2 代：相机 MJPEG 经 MPP 硬解、Mali GPU OpenCL warp 和 RGA 转换后输出 BGR。

---

## 项目说明

本仓库是 RK3588 全景拼接演进序列的第 2 代：把第 1 代里最耗时的图像变换（warp）从 CPU 搬到 Mali GPU，用 OpenCL + `clImportMemoryARM` 直接导入 DMA-BUF 实现零拷贝。

| 代际 | 仓库 | 拼接实现 |
|---|---|---|
| 第 1 代 | `from-cpu-panorama` | 纯 CPU warp |
| 第 2 代 | **本仓库** | Mali GPU OpenCL warp |
| 第 3 代 | `zero-copy-vpu-gpu-rga-stitch` | GPU warp + RGA 混合 |

---

## 快速开始

构建与运行的完整步骤见 [Quick-Start](Quick-Start)，核心命令：

```bash
make
sudo ./warp_pipe_bench /dev/video21
```

注意：代码使用 `clImportMemoryARM` / `cl_import_properties_arm` 等 **ARM Mali 私有扩展**，需安装 Mali OpenCL 头文件与 libmali-x11 驱动库（详见 [Software-Setup](Software-Setup)）；运行需 `sudo`（使用 `/dev/dma_heap/cma-uncached`）。

---

## 页面

| 页面 | 内容 |
|---|---|
| [Quick-Start](Quick-Start) | 构建、运行与 1280×720 MJPEG 输入约束 |
| [Software-Setup](Software-Setup) | 环境依赖与 Mali 头文件 |
| [Remap-Guide](Remap-Guide) | `map_x.bin` / `map_y.bin` 格式与生成方法 |
| [Architecture-Deep-Dive](Architecture-Deep-Dive) | 处理链路与组件关系 |
| [Performance-Tuning](Performance-Tuning) | 基准数据与调优方向 |
| [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting) | 常见问题与排查方法 |

---

## 相关仓库

- `from-cpu-panorama` — 第 1 代纯 CPU
- `zero-copy-vpu-gpu-rga-stitch` — 第 3 代零拷贝

---

## 许可

MIT。其中 `dma_alloc.h/.cpp` 源自 Rockchip RGA samples，为 Apache-2.0 许可，详见 `README.md`「许可」与 `LICENSE`。
