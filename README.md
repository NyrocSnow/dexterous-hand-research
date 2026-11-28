# 单手视触觉融合灵巧操作调研

更新日期：2026-11-28。每项提供论文和演示视频。表中注明实机动作、关键传感方式及可用代码或数据。每段演示只收录一只机器人手执行的任务，允许机械臂移动手腕和固定工装支撑，第二只手出现时须全程无操作或辅助。选取有明确操作结果的任务，例如开盖、插装、分拣、移液和工具使用。

| 任务 | 项目 | 论文 | Demo | 动作与资源 |
| --- | --- | --- | --- | --- |
| 多指拨动开关 | UVTA · 2026 | [论文](https://arxiv.org/abs/2609.34182) | [拨动开关](https://uni-vta.github.io/static/videos/multiview-v31/switch.mp4) | 单手食指、中指稳住样件，拇指拨动。腕部 RGB 与指尖触觉，Sharpa Wave。[代码](https://github.com/uni-vta/UVTA) |
| 连续摇杆控制 | T-Dex · CoRL 2023 | [论文](https://proceedings.mlr.press/v229/guzey23a.html) | [操纵摇杆](https://tactile-dexterity.github.io/mfiles/main_task/gamepad_frames_compressed.mp4) | 用视觉与触觉进行特征匹配，控制 Allegro Hand 拨动摇杆。[代码](https://github.com/irmakguzey/tactile-dexterity) |
| 夹钳转移易损物 | DexTacWAM · 2026 | [论文](https://arxiv.org/abs/2609.24976) | [夹钳转移小番茄](https://dextacwam.github.io/static/videos/web/tasks/tongs.mp4) | 右手使用夹钳，结合头部、右腕视觉与 Sharpa 指尖触觉。已公开任务数据与触觉编码器。[代码](https://github.com/dextacwam/DexTacWAM) |
| 用刮板清理台面 | DEX-X · CoRL 2026 | [论文](https://arxiv.org/abs/2609.07747) | [擦台面](https://dexx-code.github.io/dexx-code/static/videos/demo_squeegee_1.mp4) | Franka FR3、Sharpa Wave、RealSense。统一表示场景点云与指尖接触。单手持刮板擦拭台面。仓库附仿真评估、权重和实机部署说明，训练流程包含仿真强化学习教师。[代码](https://github.com/gcfy63821/dexx_lab) |
| 滴管移液 | UVTA · 2026 | [论文](https://arxiv.org/abs/2609.34182) | [抓握、吸液、转移与释放](https://uni-vta.github.io/static/videos/multiview-v31/tube.mp4) | 腕部 RGB 与指尖触觉控制 Sharpa Wave。公开数据任务名为 `tube`。[代码](https://github.com/uni-vta/UVTA) |
| 透明容器操作 | TransDex · 2026 | [论文](https://arxiv.org/abs/2603.13869) | [摇瓶](https://transdex.github.io/static/videos/Shaking1_3x.mp4) · [倾倒](https://transdex.github.io/static/videos/Pouring1_3x.mp4) | 融合稀疏深度点云、手部几何与多指触觉，应对透明物体深度缺失。视频为 3× 播放。[代码](https://github.com/LFGfg/TransDex) |
| 触辨软硬并分拣 | UVTA · 2026 | [论文](https://arxiv.org/abs/2609.34182) | [硬球](https://uni-vta.github.io/static/videos/multiview-v31/ball_hard.mp4) · [软球](https://uni-vta.github.io/static/videos/multiview-v31/ball_soft.mp4) | 先接触探测外观相似的球，再按软硬分放。公开数据任务名为 `ball`。[代码](https://github.com/uni-vta/UVTA) · [数据](https://huggingface.co/datasets/Chopper233/UVTA) |
| 分离叠碗 | DexTacWAM · 2026 | [论文](https://arxiv.org/abs/2609.24976) | [单手取出顶层碗](https://dextacwam.github.io/static/videos/web/tasks/bowl_destack.mp4) | 右手分离顶层碗，其余一摞立稳。使用头部、右腕视觉和多指触觉。[代码](https://github.com/dextacwam/DexTacWAM) |
| 打开翻盖盒 | AdapTac-Dex · IROS 2025 | [论文](https://arxiv.org/abs/2505.13982) | [三指开盖](https://adaptac-dex.github.io/media/videos/baseline/openbox/openbox_ours_325.mp4) | Flexiv Rizon 4、LEAP Hand、PaXini、RealSense L515。用测得与预测的力调节视觉和触觉的权重。[代码](https://github.com/kingchou007/adaptac-dex) |
| 旋紧螺纹灯泡 | UVTA · 2026 | [论文](https://arxiv.org/abs/2609.34182) | [从松放到旋紧点亮](https://uni-vta.github.io/static/videos/multiview-v31/light.mp4) | 腕部 RGB 与指尖触觉控制手指和腕部配合。初始灯泡已松放在灯座上。[代码](https://github.com/uni-vta/UVTA) |
| 旋松罐盖 | Contact-Grounded Policy · RSS 2026 | [论文](https://arxiv.org/abs/2603.05687) | [单手开罐](https://contact-grounded-policy.github.io/static/videos/website%20jar%20task.mp4) | Franka Panda、Allegro V5、四枚 Digit360。双视角 RGB 与指尖触觉联合预测接触过程。 |
| 精密插轴 | ViTacFormer · RSS 2026 | [论文](https://roboticsproceedings.org/rss22/p129.html) | [遮挡下单手插轴](https://roboverseorg.github.io/ViTacFormerPage/static/videos/peg_insertion/succ.mp4) | 右手从竖架取轴再插入固定孔，论文设置为 0.5 mm 间隙。腕部与俯视相机加 SharpaWave 指尖触觉。[代码](https://github.com/RoboVerseOrg/ViTacFormer) |
| 主动掌触觉找孔 | VTAP Gripper · IROS 2026 | [论文](https://arxiv.org/abs/2607.15448) | [自主找孔并插轴](https://yuhao-zhou.com/vtap/static/videos/PIH-Final_.mp4) | 主动掌先视觉定位，再切换到接触成像找孔。使用可重构三指末端。 |
| 柔性物体翻立 | AdapTac-Dex · IROS 2025 | [论文](https://arxiv.org/abs/2505.13982) | [翻立海绵](https://adaptac-dex.github.io/media/videos/baseline/flip/flip_ours_112.mp4) | 指端与指腹三轴力配合深度点云，三指将海绵翻立约 90°。[代码](https://github.com/kingchou007/adaptac-dex) |
| 手内连续送线 | Touch2Trace · 2026 | [论文](https://arxiv.org/abs/2609.15921) | [触觉与本体状态演示](https://grmmtt.github.io/corl26-touch2trace/assets/video/tracing-tactile-proprioception.mp4) | Tesollo DG-5F 用拇指、食指连续捏送线材。部署输入为触觉与本体状态。线材入孔另有 [WireFishing-M 采集数据](https://data.mendeley.com/datasets/64dsrcnhst/1)。 |
