# 单手视触觉融合灵巧操作调研

更新日期：2026-11-28。按任务保留代表项目。入选时优先核对真实单手执行、实机部署使用的视觉与触觉、GitHub 代码、公开视频入口和复现条件。机械臂和固定工装可以辅助，另一只手参与稳定或操作则按双手任务处理。

## 代表项目

| 任务 | 项目与时间 | 融合与硬件 | 代码和视频 | 展示价值与复现条件 |
| --- | --- | --- | --- | --- |
| 多指拨动开关 | UVTA · 2026.09 | 腕部 RGB 与 20 维指尖触觉共同输入策略。North 平台的右臂和 22 自由度 Sharpa Wave。 | [代码](https://github.com/uni-vta/UVTA) · [论文](https://arxiv.org/abs/2609.34182) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/switch.mp4) | 食指、中指稳住样件，拇指拨动。优先复现，公开数据可按任务下载。专用现成权重待核实。 |
| 掌内转刮板与擦拭 | DEX-X · 2026.09 | 相机点云与指尖接触统一表示。Franka FR3、Sharpa Wave、RealSense。 | [代码](https://github.com/gcfy63821/dexx_lab) · [论文](https://arxiv.org/abs/2609.07747) · [转刮板 MP4](https://dexx-code.github.io/dexx-code/static/videos/demo_rotate_squeegee.mp4) · [擦拭 MP4](https://dexx-code.github.io/dexx-code/static/videos/demo_squeegee_1.mp4) | 同时呈现手内调姿与工具效果。仓库附权重、仿真评估和实机部署说明，先验收仿真再迁移。 |
| 滴管移液 | UVTA · 2026.09 | 腕部 RGB 与指尖触觉，同开关任务平台。 | [代码](https://github.com/uni-vta/UVTA) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/tube.mp4) | 一只手完成抓持、吸液、搬运、释放，展示连续调力。公开数据任务名为 `tube`。 |
| 螺纹旋合 | UVTA · 2026.09 | 腕部 RGB 与指尖触觉，同开关任务平台。 | [代码](https://github.com/uni-vta/UVTA) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/light.mp4) | 从已松放在灯座上的灯泡开始，单手旋合至点亮。展示有明确终点，未覆盖从桌面拾取后自主对孔。 |
| 夹钳转移易损物 | DexTacWAM · 2026.09 | 头部和右腕视觉与多指触觉进入世界模型，22 自由度 Sharpa 触觉手。资料明确该任务由右手完成。 | [代码](https://github.com/dextacwam/DexTacWAM) · [论文](https://arxiv.org/abs/2609.24976) · [MP4](https://dextacwam.github.io/static/videos/web/tasks/tongs.mp4) | 用手持夹钳转移小番茄，体现工具传力。难度高，公开触觉编码器和任务数据，世界模型与动作专家需重新训练。 |
| 分离叠碗 | DexTacWAM · 2026.09 | 头部和右腕视觉与多指触觉进入世界模型，同上。 | [代码](https://github.com/dextacwam/DexTacWAM) · [MP4](https://dextacwam.github.io/static/videos/web/tasks/bowl_destack.mp4) | 右手分离顶层碗，其余一摞保持立稳。比需要另一只手稳住杯堆的 T-Rex 拆叠杯更符合单手要求。 |
| 在手旋转与扰动恢复 | WM-Craftnet · CoRL 2026 | 论文实机系统使用腕部深度与触觉。Sharpa Wave 和 RealSense D405。 | [代码](https://github.com/sharpa-robotics/WM-Craftnet) · [项目](https://wmcraftnet.github.io/) · [实机扰动恢复 MP4](https://wmcraftnet.github.io/static/videos/real/corner_cube_robust_h264.mp4) | 展示受扰后恢复旋转。仓库随附 Z 轴权重对应本体状态和深度配置，复现实测触觉版本需要匹配权重或重训。 |

## 待补齐的任务

- **精密插装**。VTAP 的主动掌先视觉定位、后触觉找孔，有 [实机 MP4](https://yuhao-zhou.com/vtap/static/videos/PIH-Final_.mp4) 和 [论文](https://arxiv.org/abs/2607.15448)。独立控制代码待核实。DEX-X 项目页所列插轴片段属于仿真。
- **柔性线材**。Touch2Trace 展示拇指和食指连续送线，部署使用触觉和本体状态，适合做触觉对照。[项目与视频](https://grmmtt.github.io/corl26-touch2trace/)
- **双物在手轮转**。如果需要同时操控两个物体的独立展示，保留 Robot Synesthesia 的番茄与土豆轮转。[项目](https://yingyuan0414.github.io/visuotactile/) · [代码](https://github.com/YingYuan0414/in-hand-rotation)

优先复现顺序：UVTA 拨动开关、DEX-X 刮板调姿与擦拭、UVTA 滴管移液。表中难度与优先级来自公开资料，尚无本地实机复现结果。
