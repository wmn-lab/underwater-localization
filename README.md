# Point-wise gated multi-source descriptor learning for degraded underwater visual matching and localization

**面向水下退化图像匹配与定位的逐点门控多源描述子学习**

Turbidity and blur can make different underwater landmarks look alike. We learn how much surrounding structure to use at each keypoint, so that a descriptor computed from one image can support both image matching and monocular localization.

浑浊和模糊会让不同位置的局部纹理变得相似。我们根据每个关键点的特征调节周围结构信息的权重，使从单幅图像提取的描述子既能用于图像匹配，也能用于单目定位。

## Supplementary videos · 补充视频

| S1 · EASI | S2 · AFRL | S3 · FLSea |
| :---: | :---: | :---: |
| [![EASI trajectories and position errors](videos/S1.jpg)](https://wmn-lab.github.io/underwater-localization/videos/?v=S1&play=1) | [![AFRL open-water localization](videos/S2.jpg)](https://wmn-lab.github.io/underwater-localization/videos/?v=S2&play=1) | [![Feature matches under blur, turbidity and rotation](videos/S3.jpg)](https://wmn-lab.github.io/underwater-localization/videos/?v=S3&play=1) |
| [▶ Heavy turbidity · 0:42](https://wmn-lab.github.io/underwater-localization/videos/?v=S1&lang=en&play=1) | [▶ Open water · 1:24](https://wmn-lab.github.io/underwater-localization/videos/?v=S2&lang=en&play=1) | [▶ Feature matching · 0:58](https://wmn-lab.github.io/underwater-localization/videos/?v=S3&lang=en&play=1) |
| [重度浑浊水槽定位](https://wmn-lab.github.io/underwater-localization/videos/?v=S1&lang=zh&play=1) | [暗光与聚光灯下的定位](https://wmn-lab.github.io/underwater-localization/videos/?v=S2&lang=zh&play=1) | [浑浊、模糊与旋转下的匹配](https://wmn-lab.github.io/underwater-localization/videos/?v=S3&lang=zh&play=1) |

## Interactive 3D trajectories · 三维轨迹交互

Rotate the view, select methods, or click an error strip to inspect the corresponding camera position. Gray intervals indicate missing poses.

旋转视角、切换对比方法，或点击误差色带查看对应时刻的相机位置。灰色区间表示缺少位姿。

| Scene · 场景 | English | 中文 |
| --- | --- | --- |
| EASI · heavy08 | [Compare position errors at similar coverage](https://wmn-lab.github.io/underwater-localization/?data=EASI&sequence=heavy08&lang=en) | [覆盖率相近时的位置误差](https://wmn-lab.github.io/underwater-localization/?data=EASI&sequence=heavy08&lang=zh) |
| EASI · heavy10 | [Inspect where tracking ends](https://wmn-lab.github.io/underwater-localization/?data=EASI&sequence=heavy10&lang=en) | [查看各方法的轨迹终止位置](https://wmn-lab.github.io/underwater-localization/?data=EASI&sequence=heavy10&lang=zh) |
| AFRL · Bus & Cem | [Full view](https://wmn-lab.github.io/underwater-localization/?data=AFRL&lang=en&view=overview&layout=whole) · [Four panels](https://wmn-lab.github.io/underwater-localization/?data=AFRL&lang=en&view=overview) | [整体视图](https://wmn-lab.github.io/underwater-localization/?data=AFRL&lang=zh&view=overview&layout=whole) · [四幅子图](https://wmn-lab.github.io/underwater-localization/?data=AFRL&lang=zh&view=overview) |

## Code availability · 代码公开计划

**The full implementation, including the model, training code, and evaluation scripts, will be released upon acceptance of the paper.**

论文接收后，我们将公开完整代码，包括模型实现、训练代码和评测脚本。
