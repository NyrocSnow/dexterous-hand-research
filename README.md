# 单手视触觉融合灵巧操作调研

更新日期：2026-11-28。按任务保留代表项目。入选时优先核对真实单手执行、实机部署使用的视觉与触觉、GitHub 代码、公开视频入口和复现条件。机械臂和固定工装可以辅助，另一只手参与稳定或操作则按双手任务处理。

## 代表项目

| 任务 | 项目与时间 | 融合与硬件 | 代码和视频 | 展示价值与复现条件 |
| --- | --- | --- | --- | --- |
| 多指拨动开关 | UVTA · 2026.09 | 腕部 RGB 与 20 维指尖触觉共同输入策略。North 平台的右臂和 22 自由度 Sharpa Wave。 | [代码](https://github.com/uni-vta/UVTA) · [论文](https://arxiv.org/abs/2609.34182) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/switch.mp4) | 食指、中指稳住样件，拇指拨动。优先复现，公开数据可按任务下载。专用现成权重待核实。 |
| 掌内转刮板与擦拭 | DEX-X · CoRL 2026 | 相机点云与指尖接触统一表示。Franka FR3、Sharpa Wave、RealSense。 | [代码](https://github.com/gcfy63821/dexx_lab) · [论文](https://arxiv.org/abs/2609.07747) · [转刮板 MP4](https://dexx-code.github.io/dexx-code/static/videos/demo_rotate_squeegee.mp4) · [擦拭 MP4](https://dexx-code.github.io/dexx-code/static/videos/demo_squeegee_1.mp4) | 同时呈现手内调姿与工具效果。仓库附权重、仿真评估和实机部署说明，先验收仿真再迁移。 |
| 滴管移液 | UVTA · 2026.09 | 腕部 RGB 与指尖触觉，同开关任务平台。 | [代码](https://github.com/uni-vta/UVTA) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/tube.mp4) | 一只手完成抓持、吸液、搬运、释放，展示连续调力。公开数据任务名为 `tube`。 |
| 螺纹旋合 | UVTA · 2026.09 | 腕部 RGB 与指尖触觉，同开关任务平台。 | [代码](https://github.com/uni-vta/UVTA) · [MP4](https://uni-vta.github.io/static/videos/multiview-v31/light.mp4) | 从已松放在灯座上的灯泡开始，单手旋合至点亮。展示有明确终点，未覆盖从桌面拾取后自主对孔。 |
| 夹钳转移易损物 | DexTacWAM · 2026.09 | 头部和右腕视觉与多指触觉进入世界模型，22 自由度 Sharpa 触觉手。资料明确该任务由右手完成。 | [代码](https://github.com/dextacwam/DexTacWAM) · [论文](https://arxiv.org/abs/2609.24976) · [MP4](https://dextacwam.github.io/static/videos/web/tasks/tongs.mp4) | 用手持夹钳转移小番茄，体现工具传力。难度高，公开触觉编码器和任务数据，世界模型与动作专家需重新训练。 |
| 分离叠碗 | DexTacWAM · 2026.09 | 头部和右腕视觉与多指触觉进入世界模型，同上。 | [代码](https://github.com/dextacwam/DexTacWAM) · [MP4](https://dextacwam.github.io/static/videos/web/tasks/bowl_destack.mp4) | 右手分离顶层碗，其余一摞保持立稳。比需要另一只手稳住杯堆的 T-Rex 拆叠杯更符合单手要求。 |
| 在手旋转与扰动恢复 | WM-Craftnet · CoRL 2026 | 论文实机系统使用腕部深度与触觉。Sharpa Wave 和 RealSense D405。 | [代码](https://github.com/sharpa-robotics/WM-Craftnet) · [项目](https://wmcraftnet.github.io/) · [实机扰动恢复 MP4](https://wmcraftnet.github.io/static/videos/real/corner_cube_robust_h264.mp4) | 展示受扰后恢复旋转。仓库随附 Z 轴权重对应本体状态和深度配置，复现实测触觉版本需要匹配权重或重训。 |
| 精密插轴 | ViTacFormer · RSS 2026 | 腕部鱼眼、俯视立体相机与指尖高分辨率触觉用交叉注意力融合。实机平台配 Realman 双臂和 17 自由度 SharpaWave 开发版手，本任务只用右手持轴。 | [代码](https://github.com/RoboVerseOrg/ViTacFormer) · [论文](https://roboticsproceedings.org/rss22/p129.html) · [31.8 秒实机 MP4](https://roboverseorg.github.io/ViTacFormerPage/static/videos/peg_insertion/succ.mp4) | 自主从竖架取轴，沿斜台移到孔口，在视觉遮挡下完成 0.5 mm 间隙插入。作者在该工装上报告 10/10。Apache-2.0，公开训练、推理脚本和示例数据入口。插轴专用数据、权重和实机后端待核实，实机复现难度高。 |
| 触辨软硬并分拣 | UVTA · 2026.09 | 腕部 RGB 与 20 维指尖触觉融合。North 平台右臂、22 自由度 Sharpa Wave。 | [代码](https://github.com/uni-vta/UVTA) · [数据](https://huggingface.co/datasets/Chopper233/UVTA) · [硬球 MP4](https://uni-vta.github.io/static/videos/multiview-v31/ball_hard.mp4) · [软球 MP4](https://uni-vta.github.io/static/videos/multiview-v31/ball_soft.mp4) | 对外观相似的球体先接触探测，再分放到对应容器。用于展示触觉参与物性判断。可按 `ball` 下载公开数据，专用现成权重待核实。 |
| 单手打开翻盖盒 | AdapTac-Dex · IROS 2025 | 深度点云与三轴指端、指腹触觉，按接触力自适应调整融合权重。Flexiv Rizon 4、16 自由度 LEAP Hand、PaXini 阵列和 RealSense L515。 | [MIT 代码](https://github.com/kingchou007/adaptac-dex) · [论文](https://arxiv.org/abs/2505.13982) · [实机 MP4](https://adaptac-dex.github.io/media/videos/baseline/openbox/openbox_ours_325.mp4) | 用拇指、食指和中指重置接触位置并掀开盒盖。公开训练、部署脚本和触觉编码器，开盖专用策略权重待核实。实机难度高。 |
| 柔性物体翻立 | AdapTac-Dex · IROS 2025 | 同开盒平台。指端与指腹三轴力配合点云，在手指遮挡处提供接触反馈。 | [MIT 代码](https://github.com/kingchou007/adaptac-dex) · [实机 MP4](https://adaptac-dex.github.io/media/videos/baseline/flip/flip_ours_112.mp4) | 拇指、食指和中指抬起海绵一侧并将其翻立约 90°。适合比较纯视觉动作与接触调力，任务专用策略权重待核实。 |

## 待补齐的任务与对照

- **插装备选**。VTAP 适合研究主动掌先用视觉粗定位、再靠触觉找孔的方法，专用三指末端与控制代码仍是复现门槛。[实机 MP4](https://yuhao-zhou.com/vtap/static/videos/PIH-Final_.mp4) · [论文](https://arxiv.org/abs/2607.15448)。3DTouch（2026.11）在 UR7e 与 XHand 上做了插头对接和漏斗插入，用 RGB-D 与五指三维力阵列在统一坐标系表示接触。公开代码与可下载 Demo 待核实。[论文](https://arxiv.org/abs/2611.23961)。WiTac 电池插入由一只手稳住电池座，另一只手插入，适合作双手参考。[论文](https://arxiv.org/abs/2611.21057)
- **单手开罐**。Contact-Grounded Policy（RSS 2026）用 Franka Panda、Allegro V5 与四枚 Digit360 实机旋开罐盖，输入包括双视角 RGB 与指尖触觉。比旋合灯泡更适合展示盖子松脱，但当前公开代码待核实，保留 UVTA 为螺纹任务首选。[论文](https://arxiv.org/abs/2603.05687) · [实机 MP4](https://contact-grounded-policy.github.io/static/videos/website%20jar%20task.mp4)
- **指尖拨弦**。FACT（2026.10）明确用右手依次拨竖琴弦，按 10 根弦中发出清晰声音的数量计分。手不持外部工具，触觉调力效果可以直接听到。作者页暂未发布代码，单项视频地址本轮返回 404，已验证项目总片可以下载。[论文](https://arxiv.org/abs/2610.19155) · [总片 MP4](https://fact-1-0.github.io/videos/fact.mp4)
- **柔性线材**。Touch2Trace 仍是单手连续送线的演示代表，部署使用触觉和本体状态。[项目与视频](https://grmmtt.github.io/corl26-touch2trace/)。如果要研究线材入孔，可用 WireFishing-M（2025）的公开数据做起点。它用 Franka Panda、Allegro Hand 和 DIGIT 记录七种线材穿入透明 L 形管，提供同步多视角 RGB、触觉和机器人状态。采集包含人工引导及随机轨迹，常规试验保持手指抓握指令固定，适合做感知与数据对照。[论文](https://pmc.ncbi.nlm.nih.gov/articles/PMC12547867/) · [数据](https://data.mendeley.com/datasets/64dsrcnhst/1)
- **掌内轴向平移**。VibeAct（2026.06）用 xArm7 与 LEAP Hand，在机械臂固定时靠多指交替换接触点，把盒子或罐子沿其长轴在手中送进或收回。控制观测含固定相机点云、本体状态与压电麦克风估计的逐指接触和滑移。两段实机 MP4 已核验下载，公开代码和权重仍待核实。[论文](https://arxiv.org/abs/2606.27344) · [盒子送进 MP4](https://vibeact.github.io/assets/task_compressed/real/box_feed.mp4) · [罐子收回 MP4](https://vibeact.github.io/assets/task_compressed/real/can_retract.mp4)
- **双物在手轮转**。如果需要同时操控两个物体的独立展示，保留 Robot Synesthesia 的番茄与土豆轮转。[项目](https://yingyuan0414.github.io/visuotactile/) · [代码](https://github.com/YingYuan0414/in-hand-rotation) · [番茄与土豆 MP4](https://yingyuan0414.github.io/visuotactile/videos/compressed_1080p/tomato-potato.mp4)
- **透明容器操作**。TransDex（2026）把稀疏深度点云、手部几何和指尖、指腹触觉结合，用单手摇动锥形瓶、滚转立在台面的透明杯或倾倒。相较已有滴管移液和在手旋转，它的主要新增价值是透明目标造成的深度缺失。仓库公开训练与部署代码，示例数据、策略权重和复用许可证待核实。三个实机视频均为 3× 播放。[论文](https://arxiv.org/abs/2603.13869) · [GitHub](https://github.com/LFGfg/TransDex) · [摇瓶 MP4](https://transdex.github.io/static/videos/Shaking1_3x.mp4) · [转杯 MP4](https://transdex.github.io/static/videos/Rotating1_3x.mp4) · [倾倒 MP4](https://transdex.github.io/static/videos/Pouring1_3x.mp4)
- **连续摇杆控制**。T-Dex（CoRL 2023）用 Allegro Hand、XELA 触觉和 Kinova 臂，通过视觉和触觉特征邻近匹配执行单手摇杆操作，适合作为 UVTA 离散开关拨动的连续控制对照。作者有代码与数据入口，仓库复用许可证待核实。[论文](https://proceedings.mlr.press/v229/guzey23a.html) · [GitHub](https://github.com/irmakguzey/tactile-dexterity) · [实机 MP4](https://tactile-dexterity.github.io/mfiles/main_task/gamepad_frames_compressed.mp4)

优先复现顺序：UVTA 拨动开关、DEX-X 刮板调姿与擦拭、UVTA 滴管移液。表中难度与优先级来自公开资料，尚无本地实机复现结果。
