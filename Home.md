# RK3588 GPU 全景变换 · Wiki

> **Panorama Stitching Evolution Gen2 — Mali GPU OpenCL Warp Worker**
> 相机 MJPEG → MPP 硬解 → Mali GPU OpenCL warp（clImportMemoryARM 零拷贝）→ 输出，单路 warp Worker。

---

## 这是什么 / What This Is

本仓库是 RK3588 全景拼接**演进序列的第 2 代**：把第 1 代里最耗时的图像变换（warp）从 CPU 搬到 Mali GPU，用 OpenCL + `clImportMemoryARM` 直接导入 DMA-BUF 实现零拷贝。

| 代际 | 仓库 | 拼接实现 |
|---|---|---|
| 第 1 代 | `from-cpu-panorama` | 纯 CPU warp |
| 第 2 代 | **本仓库** | Mali GPU OpenCL warp |
| 第 3 代 | `zero-copy-vpu-gpu-rga-stitch` | GPU warp + RGA 混合 |

---

## 快速开始 / Quick Start

构建与运行以仓库 `README.md` 为准：

```bash
make
./warp_pipe_bench
```

注意：代码使用 `clImportMemoryARM` / `cl_import_properties_arm` 等 **ARM Mali 私有扩展**，需安装 Mali OpenCL 头文件与 libmali-x11 驱动库（详见 `README.md`「环境依赖」与 `Makefile` 注释）。

---

## 页面导航 / Navigation

| 主题 | 位置 |
|---|---|
| 构建与运行 | `README.md`「构建 / 运行」 |
| Remap 表生成（map_x/map_y.bin） | `README.md`「Remap 表生成」 |
| 环境依赖与 Mali 头文件 | `README.md`「环境依赖」 |
| 输入约束（1280×720 MJPEG） | `README.md`「输入约束」 |

---

## 相关仓库 / Related

- [from-cpu-panorama](https://github.com/yyyy231209/from-cpu-panorama) — 第 1 代纯 CPU
- [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) — 第 3 代零拷贝

---

## 许可 / License

MIT。其中 `dma_alloc.h/.cpp` 源自 Rockchip RGA samples，为 Apache-2.0 许可，详见 `NOTICE`。
