# Remap 表生成

本页说明 `map_x.bin` / `map_y.bin` 的格式，以及使用 `cv::initUndistortRectifyMap` 生成 1280×720 float32 映射表的方法。

---

## Remap 表的作用

`map_x.bin` / `map_y.bin` 是两张 **1280×720 的 `float32` remap 表**：连续存放的 `CV_32FC1` x/y 映射数据。OpenCL `warp` kernel 按 `y*dw+x` 顺序读取，对每个输出像素 `(x, y)` 取源坐标 `(map_x[y*1280+x], map_y[y*1280+x])` 做双线性采样。

这类表可由相机标定/去畸变流程生成（例如 `cv::initUndistortRectifyMap`），本质上是「目标坐标 → 源坐标」的映射。仓库附带的 `map_x.bin` / `map_y.bin` 为单路 warp 的示例数据，实际部署请按自己的相机参数生成。

---

## 文件格式

| 项 | 值 |
|---|---|
| 数据 | 单通道 `float32`（`CV_32FC1`） |
| 尺寸 | 1280 × 720 = 921600 个 float / 文件 |
| 字节数 | `1280 × 720 × 4 = 3,686,400` 字节 |
| 排列 | 行主序，`map[y*W+x]` |
| 读取方向 | kernel 按输出像素 `(x,y)` 索引源坐标 |

`warp_pipe.cpp` 加载时要求完整读满 `W*H` 个 float，短读会报错 `short read from ...: <n>/921600 floats`。

---

## 使用 cv::initUndistortRectifyMap 生成

```cpp
#include <opencv2/opencv.hpp>
#include <cstdio>

int main()
{
    // 3x3 相机内参 camera intrinsics
    cv::Mat K = (cv::Mat_<double>(3, 3) << fx, 0, cx,
                                            0, fy, cy,
                                            0,  0,  1);
    // 畸变系数 distortion coefficients (k1,k2,p1,p2[,k3])
    cv::Mat D = (cv::Mat_<double>(1, 5) << k1, k2, p1, p2, k3);

    cv::Mat mapx, mapy;
    cv::initUndistortRectifyMap(K, D, cv::Mat(), K,
                                cv::Size(1280, 720),
                                CV_32FC1, mapx, mapy);

    // 将 mapx / mapy 的连续 float32 数据写入 map_x.bin / map_y.bin
    FILE *fx = fopen("map_x.bin", "wb");
    fwrite(mapx.data, sizeof(float), 1280 * 720, fx);
    fclose(fx);

    FILE *fy = fopen("map_y.bin", "wb");
    fwrite(mapy.data, sizeof(float), 1280 * 720, fy);
    fclose(fy);
    return 0;
}
```

要点：

- `newCameraMatrix` 传 `K`（不缩放、不做额外裁剪）时生成的是「去畸变」映射；
- 输出类型必须 `CV_32FC1`（单精度浮点），与 kernel 的 `__global const float *` 匹配；
- 只写数据体，**不要**写 `cv::FileStorage` 或 `imwrite` 的带格式文件。

---

## 需要重新生成的情况

remap 表是「相机内参 + 畸变系数 + 分辨率」的函数，三者任一变化都必须重新生成并**覆盖**这两个文件：

| 变化 | 原因 |
|---|---|
| 换镜头 | 内参 `K` / 畸变系数 `D` 改变，映射关系失效 |
| 改分辨率 | 表尺寸与 `warp_pipe.cpp` 硬编码的 `W/H/STRIDE`（1280×720）不再匹配 |
| 调整畸变模型 | 系数个数或模型（如 k3）变化 |

分辨率必须始终与代码硬编码的 `W`/`H`/`STRIDE`（1280×720）一致，否则 OpenCL 缓冲尺寸与 MPP 输出不匹配。

---

## 与代码的耦合点

- `warp_pipe.cpp` 中 `#define W 1280 / H 720 / STRIDE 1280`；
- `load_maps()` 读满 `W*H` 个 float 并上传为 `clCreateBuffer` 常量缓冲；
- kernel 以 `mx[y*dw+x]` / `my[y*dw+x]` 取源坐标，`dw = 1280`。

因此生成脚本中的 `cv::Size` 必须与这三处硬编码一致。

---

**回首页**：[Home](Home)
