<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./night.gif">
  <img src="./day.gif" width="100%" alt="wangdetong-ctrl · 卫星飞过海岸灯塔">
</picture>

我研究**无监督多模态变化检测**，也开发**遥感影像解译工具**。

同一片海岸，用不同传感器拍了两次。怎样才能忽略海水的色差，又不漏掉新建的码头？

<img src="./coast.png" width="100%" alt="像素示意图，第二期的海面上多了一座码头。右图只标出新增的码头，忽略整幅影像的色调差异。">

<sub>像素示意图 · T1 和 T2 是两期影像，右图用橙色标出新增的码头。</sub>

### [遥感影像解译平台](https://github.com/wangdetong-ctrl/Rs_interpretation_platform_v1)

在 Qt 桌面端载入两幅 RGB 影像，用 LibTorch 调用模型，查看并保存变化检测结果。

`C++17`　`Qt`　`PyTorch`　`LibTorch`　`CMake`

### 研究简介

**[MTD](https://github.com/wangdetong-ctrl/MTD)**　用 Mean Teacher 引导影像差异的细化。  
**[RAD-Net](https://github.com/wangdetong-ctrl/RAD-Net)**　面向无监督多模态变化检测的网络。

### 代码足迹

<img src="./snake.svg" width="100%" alt="贪吃蛇沿时间轴依次经过有 GitHub 活动记录的日期">

[查看全部仓库 →](https://github.com/wangdetong-ctrl?tab=repositories)
