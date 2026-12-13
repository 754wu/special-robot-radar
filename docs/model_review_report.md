# 免费大模型辅助分类审核

分类冲突时暂用模型类别并进入二次复核；分类一致则记录已审核、不再重复抽查。

- 规则分类资源：2775
- 具有当前分类版本模型建议：1706
- 本次新增建议：40
- 当日新增待复核候选：5
- 历史待复核候选：3
- 本次应用审核建议：40
- 本次新增独立审核事件：40
- 累计历史审核事件（去重）：3601
- 累计涉及不同资源：2183
- 本次实际改变主分类：10
- 本次API调用次数：15
- 今日累计API调用次数（北京时间）：15/40
- 今日P4抽查API调用次数（北京时间）：4/20
- 本次理论最大审核数：45
- 本次有效输出率：88.9%
- 固定免费模型：openrouter/free
- 规则与模型主分类不一致：132

## 失败原因统计

- output_truncated: 1

## 安全诊断（不含模型原文）

- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}

## 本次分类修改

- rokbenko/roboglot: 特种应用与产品 -> 大脑与具身智能
- Masalakeerthana/autonomous-recon-ugv: 感知建图与导航 -> 感知建图与导航
- drtikov/microbrainsforagents: 基础软件与系统 -> 基础软件与系统
- thomasthelliez/robotics-engineering-examples: 感知建图与导航 -> 基础软件与系统
- Aerial Robotics Meeting - December 17th 2026: 特种应用与产品 -> 基础软件与系统
- Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots: 小脑与运动控制 -> 小脑与运动控制
- Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2: 大脑与具身智能 -> 大脑与具身智能
- Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware: 大脑与具身智能 -> 大脑与具身智能
- Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience: 基础软件与系统 -> 基础软件与系统
- VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms: 基础软件与系统 -> 基础软件与系统
- Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control: 小脑与运动控制 -> 小脑与运动控制
- An IoT-Based Autonomous Firefighting Robot Using Multi-Sensor Fusion for Early Fire Detection: 感知建图与导航 -> 特种应用与产品
- Rover: an indoor object-search robot on ROS 2 Humble, with the safety veto kept outside ROS, now driving itself in a real home: 特种应用与产品 -> 特种应用与产品
- SBOM generation for ROS 2 packages : existing initiatives and collaboration opportunities: 基础软件与系统 -> 基础软件与系统
- MULTIMODAL CONTROL METHODS FOR A MOBILE ROBO: 基础软件与系统 -> 小脑与运动控制
- MultiModal UW Dataset and ROS2 Synchronization: 基础软件与系统 -> 基础软件与系统
- Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer Functions and Lifting: 小脑与运动控制 -> 小脑与运动控制
- SURA: A Modular and Reconfigurable Architecture for Heterogeneous Surface and Underwater Robotic Systems: 基础软件与系统 -> 基础软件与系统
- Mini Pupper v4 on an obstacle course: ROS 2 navigation with a reinforcement-learned walk: 小脑与运动控制 -> 小脑与运动控制
- MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation: 小脑与运动控制 -> 大脑与具身智能
- Diagnosing and Characterizing Actuator Latency and Estimation Mismatch in Low-Cost Servo-Actuated Quadruped Locomotion: 小脑与运动控制 -> 小脑与运动控制
- Robot View: Calibrated RGB-D and LiDAR Mapping Across Viewer Restarts on an Articulated Mobile Robot: 感知建图与导航 -> 感知建图与导航
- MobileNeTTT: a Lightweight DNN-based Time-To-Transit Estimator for Visual Navigation: 感知建图与导航 -> 感知建图与导航
- WorldComposer: Generative High-Fidelity Simulation with Digital Cousins for Generalizable Robot Learning and Evaluation: 基础软件与系统 -> 基础软件与系统
- SE(3)-LIVOM: Adaptive Multi-LiDAR-Inertial-Visual Odometry and Mapping: 感知建图与导航 -> 感知建图与导航
- Enhancing Multi-Robot Exploration Using Probabilistic Frontier Prioritization With Dirichlet Process Gaussian Mixtures: 感知建图与导航 -> 感知建图与导航
- CT-VAM: A Cerebello-Thalamic-Inspired Vision-Action Model for Efficient Visuomotor Control: 大脑与具身智能 -> 小脑与运动控制
- RadiusFPS: Efficient Farthest Point Sampling on CPUs and GPUs via Spherical Voxel Pruning: 感知建图与导航 -> 感知建图与导航
- Risk-Adaptive and Path-Consistent Dynamic Window Approach for Mobile Robot Navigation: 感知建图与导航 -> 感知建图与导航
- Advancing Terrain-Specific Policies for Robust Deployment: Practical Quadruped Locomotion in IROS 2025 Quadruped Robot Challenges: 小脑与运动控制 -> 小脑与运动控制
- PvP: Data-Efficient Humanoid Robot Learning with Proprioceptive-Privileged Contrastive Representations: 小脑与运动控制 -> 大脑与具身智能
- MujocoROS2Control: Seamless MuJoCo Integration with ROS 2 for Robot Simulation and Control: 基础软件与系统 -> 基础软件与系统
- Heterogeneous Robot Teams With Unified Perception and Autonomy: How Team CSIRO Data61 Tied for the Top Score at the DARPA Subterranean Challenge: 基础软件与系统 -> 特种应用与产品
- Research on Parameter Compensation Method and Control Strategy of Mobile Robot Dynamics Model Based on Digital Twin: 小脑与运动控制 -> 小脑与运动控制
- Quadruped Robot’s Gait Planning and Kinematic Analysis: 小脑与运动控制 -> 小脑与运动控制
- Cafe-Mpc: A Cascaded-Fidelity Model Predictive Control Framework With Tuning-Free Whole-Body Control: 小脑与运动控制 -> 小脑与运动控制
- DEVELOPMENT AND EVALUATION OF A VERSATILE CONTROL SYSTEM IN AN ADAPTABLE MULTI-LEGGED ROBOT USING A MODIFIED PEAUCELLIER-LIPKIN MECHANISM: 小脑与运动控制 -> 小脑与运动控制
- Hilti-Oxford Dataset: A Millimeter-Accurate Benchmark for Simultaneous Localization and Mapping: 基础软件与系统 -> 基础软件与系统
- Thermoelasticity and ArUco marker-based model validation of polymer structure: application to the San Giorgio’s bridge inspection robot: 特种应用与产品 -> 硬件与防爆
- Robert McNeill Alexander. 7 July 1934—21 March 2016: 小脑与运动控制 -> 小脑与运动控制

## 分类冲突（前80条）

- rokbenko/roboglot | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：主要输出为通信层和大模型，缺乏新模型贡献 | https://github.com/rokbenko/roboglot
- Ryon-droid/Climber_legged_rl | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：提供可迁移的机器人RL工作空间、模型和部署规划，属于软件系统交付物 | https://github.com/Ryon-droid/Climber_legged_rl
- thomasthelliez/robotics-engineering-examples | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：提供相机几何与控制融合等可复现示例代码作为主要软件交付物 | https://github.com/thomasthelliez/robotics-engineering-examples
- Aerial Robotics Meeting - December 17th 2026 | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：仅为社区会议回顾与议程通知未提出具体可验证的技术成果 | https://discourse.openrobotics.org/t/aerial-robotics-meeting-december-17th-2026/60853
- An IoT-Based Autonomous Firefighting Robot Using Multi-Sensor Fusion for Early Fire Detection | 规则：特种应用与产品 | 模型：特种应用与产品 | 理由：集成物联网多传感器融合与灭火导航的完整机器人系统。 | https://doi.org/10.3991/ijoe.v22i12.62486
- MULTIMODAL CONTROL METHODS FOR A MOBILE ROBO | 规则：小脑与运动控制 | 模型：小脑与运动控制 | 理由：本文提出一种基于YOLOv5和有限状态机的视觉助手抓取与物体移交软件架构集成手势语音交互以实现多模态控制 | https://doi.org/10.17683/ijomam/issue26/v2.5
- MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：提出冻结具身模型度量状态读出头与动力学预测模块，构建跨本体状态接口 | https://arxiv.org/abs/2612.03290
- Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：提出ManipISA框架，实现LLM与执行层交互，降低成本提升精度 | https://arxiv.org/abs/2612.05002
- SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：基于仿真足部跌落的地形可行性感知编码器用于人形机器人步态学习 | https://arxiv.org/abs/2612.01397
- RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出在线视觉查询定位的有界对象级记忆压缩框架 | https://arxiv.org/abs/2612.00920
- How can I use CPU Lidar on Gazebo Harmonic? | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：标题仅为使用CPU LiDAR提问，未公开新算法或交付物，仅为查询讨论CPU LiDAR的情况 | https://discourse.openrobotics.org/t/how-can-i-use-cpu-lidar-on-gazebo-harmonic/60463
- DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出离散流匹配世界动作模型学习统一控制范式 | https://arxiv.org/abs/2611.39651
- Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics | 规则：大脑与具身智能 | 模型：小脑与运动控制 | 理由：共享对象关系状态与身份解耦，效应交换对齐跨身份动作，实现视频到机器人动作生成。 | https://arxiv.org/abs/2611.34302
- Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：无法根据摘要确定主要贡献类别，需人工复核确认 | https://arxiv.org/abs/2611.32381
- Technical Co-Founder (ROS 2 / PX4 / Swarm Autonomy) — Validated Defense-Tech Pipeline | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：提出去中心化无人机C2层架构含局部共识选举自治 | https://discourse.openrobotics.org/t/technical-co-founder-ros-2-px4-swarm-autonomy-validated-defense-tech-pipeline/60235
- Ramp Autonomy: a ROS 2 / Gazebo stack for ramp ascent and descent on a loaded AMR | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：开源坡道自动驾驶控制栈并适配重力与载荷安全 | https://discourse.openrobotics.org/t/ramp-autonomy-a-ros-2-gazebo-stack-for-ramp-ascent-and-descent-on-a-loaded-amr/60220
- A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations | 规则：基础软件与系统 | 模型：特种应用与产品 | 理由：提出基于ROS2的人机回环框架，将手势转为UAV导航指令，用于搜救。 | https://arxiv.org/abs/2611.29507
- MOLA cloud: free online LiDAR SLAM from ROS bags, plus camera and LiDAR-camera calibration | 规则：感知建图与导航 | 模型：基础软件与系统 | 理由：发布基于ROS包的在线LiDAR SLAM云服务 | https://discourse.openrobotics.org/t/mola-cloud-free-online-lidar-slam-from-ros-bags-plus-camera-and-lidar-camera-calibration/60188
- A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：创新层次化视语导航框架，结合三维高斯自动化数据生成，实现三维空间结构化指令预测 | https://arxiv.org/abs/2611.23930
- What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation | 规则：大脑与具身智能 | 模型：感知建图与导航 | 理由：H2E以LLM规划师会话蒸馏冻结VLA，测试时仅用VLA执行具身导航 | https://arxiv.org/abs/2611.16246
- xvcenh/wheel-leg | 规则：特种应用与产品 | 模型：基础软件与系统 | 理由：提供了从固件、CAN总线、ROS2到Web仪表盘的完整遥测软件栈。 | https://github.com/xvcenh/wheel-leg
- DoF-Query Transformer for Adaptive Fusion of Egocentric Vision and Forearm HD-sEMG in Continuous Hand Kinematics | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出基于ViT和EMG的DoF查询融合解码器，实现20个手关节角度的连续回归 | https://arxiv.org/abs/2611.20196
- Long-Distance Real-World Navigation of the Legged-Wheeled Robot Go2-W Using Deep Reinforcement Learning | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：扩展深度强化学习策略到腿轮机器人并构建长距离自主导航 | https://arxiv.org/abs/2606.21387
- Hal1lZtrk/Firefighter-Spider-Robot | 规则：特种应用与产品 | 模型：小脑与运动控制 | 理由：六足消防仿真含卡尔曼滤波楼梯平衡控制并实现避障灭火 | https://github.com/Hal1lZtrk/Firefighter-Spider-Robot
- Quadruped Agile Locomotion: Sparsely Gated Mixture of Experts with Visual Input | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出稀疏门控混合专家视觉敏捷运动策略提升 | https://arxiv.org/abs/2604.19344
- Q-OIL: Optimistic Exploration in Learning from Human Interventions | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：基于人类干预进度模型的机器人学习基准测试，类别界定需谨慎 | https://arxiv.org/abs/2611.08576
- GigaBrain-WBC-0.5: A Behavior World Model for Robust Humanoid Whole-Body Tracking with Environment Interaction | 规则：大脑与具身智能 | 模型：小脑与运动控制 | 理由：行为世界模型联合预测动作状态与行为分布，用于人形全身复杂地形跟踪控制。 | https://arxiv.org/abs/2608.18234
- WayTrace: A Map-to-Language-to-Trace Hierarchy for Embodied Urban Navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：整合地图指令、语言理解与轨迹预测，实现城市环境中的语言指令导航与执行 | https://arxiv.org/abs/2611.05129
- Environmental Perception and Sensing Systems for Intelligent Control: Multi-sensor Fusion and Closed-Loop Control Methods | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：综述多传感器融合与闭环控制方法，未提出新算法 | https://doi.org/10.54254/2755-2721/2026.38485
- Semantically Adaptive Control Barrier Functions with Vision-Language Models for Real-Time Robot Navigation | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：提出基于视觉语言模型语义自适应控制约束实时导航安全 | https://arxiv.org/abs/2603.21142
- Keeping the Franka Emika Panda alive: a ROS 2 stack with a reliable position interface | 规则：基础软件与系统 | 模型：小脑与运动控制 | 理由：异步硬件接口解决位置控制抖动，属低层执行创新 | https://arxiv.org/abs/2608.19740
- Information-Driven Collaborative Autonomy for Heterogeneous UAV/UGV Teams | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：基于ergodic control和贝叶斯多伯努利近似的协同自主框架. | https://arxiv.org/abs/2610.39379
- lightBot: rebuilt a ROSOrin Pro from a blank drive after apt update broke it (ROS 2 Humble, Orin NX, 37-chapter guide) | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：仅描述机器人重建维护步骤，未提出新研究输出或方法 | https://discourse.openrobotics.org/t/lightbot-rebuilt-a-rosorin-pro-from-a-blank-drive-after-apt-update-broke-it-ros-2-humble-orin-nx-37-chapter-guide/59328
- Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use | 规则：大脑与具身智能 | 模型：感知建图与导航 | 理由：基于感知通道的双臂故障诊断可辨识性，不属导航检测，证据不足 | https://arxiv.org/abs/2610.37533
- Autonomous Pallet Jack Project – An Ongoing Robotics Project | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：项目介绍为主，缺乏明确研究创新点，难以判断类别 | https://discourse.openrobotics.org/t/autonomous-pallet-jack-project-an-ongoing-robotics-project/59254
- New course: Agentic Robotics with ROS 2, from AI agents to VLA models (code on GitHub) | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：主要交付为可复用课程、代码、数据集与技能服务器工具，非新模型或智能体 | https://discourse.openrobotics.org/t/new-course-agentic-robotics-with-ros-2-from-ai-agents-to-vla-models-code-on-github/59239
- VisGeo-PipeTrack: A Visual Geometric Servo Control Framework with MPC-RCAPID Control for UAV-Based Dynamic Pipes Tracking | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：提出了利用视觉几何约束和MPC-RCAPID控制的UAV动态管道跟踪框架，实现管道运动下的精确跟踪 | https://arxiv.org/abs/2610.35342
- FlowHOI: Flow-based Semantics-Grounded Generation of Hand-Object Interactions for Dexterous Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出FlowHOI框架，生成语义化手物交互序列，实现手物结构显式表示 | https://arxiv.org/abs/2602.13444
- RetroNav: Scene-Grounded Retrospection and Retry for Self-Evolving Lifelong Navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出训练免自我进化导航记忆与失败反思机制 | https://arxiv.org/abs/2610.35172
- October CWG Meeting - Deep Venture and ResQ ROV: From COTS to Capability | 规则：特种应用与产品 | 模型：硬件与防爆 | 理由：仅为会议通知，未明确提出新算法、硬件或软件交付物，证据不足。 | https://discourse.openrobotics.org/t/october-cwg-meeting-deep-venture-and-resq-rov-from-cots-to-capability/59056
- Training in Deployment: Human-in-the-loop Online Post-Training for Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：具身基础模型在线人在回合后训练框架TIDE，通过证明条件监督学习实现适配 | https://arxiv.org/abs/2610.29264
- Upcoming ROS 2 Workshop: Building AI Robots with Vision-Language Models and ROS 2 | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：研讨会通知，未展示具体的研究输出、算法或系统设计，仅为主题活动预告。 | https://discourse.openrobotics.org/t/upcoming-ros-2-workshop-building-ai-robots-with-vision-language-models-and-ros-2/59032
- Fast Motion Retargeting Pipeline for Scalable Humanoid Robot Learning | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：提出FRDV可扩展运动重定向软件框架，包含快速逆运动学与动力学验证管线 | https://arxiv.org/abs/2610.28470
- GazeAct: A Human-Gaze-Annotated Manipulation Dataset for Attention-Regularized Policies | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：基于跨视角人视线迁移的注意力正则化视觉语言动作训练框架核心实现 | https://arxiv.org/abs/2610.24507
- SOMA: Stack-of-Objects Manipulation using a Quadruped Robot | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出全身非手取堆叠强化学习框架与三维推进策略 | https://arxiv.org/abs/2610.20968
- Cross-Embodiment Causal Transfer from Human Videos to Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出CBST方法，实现人类视频到机器人操作的跨形态因果知识迁移并分析了子任务转移中的因果依赖关系 | https://arxiv.org/abs/2610.21798
- Reinforcement Learning from Real-Robot Interaction without High-Quality State Estimates | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出在无外部测量下用UKF估计关键状态并学习递归表示以纠正未观测误差。 | https://arxiv.org/abs/2610.14042
- System design of the Ultra Mobility Vehicle: A driving, balancing, and jumping bicycle robot | 规则：硬件与防爆 | 模型：小脑与运动控制 | 理由：通过模拟驱动优化设计空间链路，结合深度RL实现多样运动行为的零-shot转移 | https://doi.org/10.1126/scirobotics.aed3627
- TRACE: Efficient Transfer Learning for Neural Whole-Body Control Across Humanoid Embodiments | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：利用编码器蒸馏与低秩强化学习实现预训练运动模型的跨具身高效适应 | https://doi.org/10.48550/arxiv.2610.17999
- JitterVLA: A Replay Benchmark for Motion Quality in VLA-Driven Human-Robot Manipulation | 规则：基础软件与系统 | 模型：小脑与运动控制 | 理由：提出VLA人机操作运动质量重放基准，评估并改进轨迹平滑与低层执行控制方法。 | https://arxiv.org/abs/2610.13628
- Fault-Diagnosis-Aware Adaptive Policy Switching for Robust Map-Free Mobile Robot Navigation Under Sensor and Control Degradation | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：提出故障诊断感知健康状态自适应导航策略切换 | https://doi.org/10.3390/s26206452
- Acting from Belief, Looking When Needed: A Bayesian Spatial World Model for Navigation under Intermittent Perception | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出贝叶斯空间世界模型，实现间歇感知下的导航推理与信念更新 | https://doi.org/10.48550/arxiv.2610.11591
- Deep Reinforcement Learning for Autonomous Robotic Systems: A Review of Adaptive Navigation, Motion Planning, And Real-Time Control | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：综述DRL在自主机器人导航、运动规划等方面的方法，未提出具体新方法 | https://doi.org/10.55640/ijidml-v03i09-04
- RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：提出证据门控递归自我改进的机器人代理框架，实现任务规划到技能执行的闭环 | http://arxiv.org/abs/2609.27612v1
- Smoothed-PRM-Guided NMPC for Wheeled Mobile Robot Navigation in an Indoor Environment | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：融合平滑PRM与约束NMPC生成动态可行轨迹 | https://doi.org/10.21203/rs.3.rs-10183116/v1
- MimicAgent: Quadruped Skills via Prompt-to-Trajectory Generation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提示到轨迹生成框架实现四足机器人动态技能学习。 | https://doi.org/10.48550/arxiv.2609.24145
- Vision‐Language‐Action Models for Embodied Artificial Intelligence: A Comprehensive Survey | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：论文核心贡献为VLA模型综述，属文献综述而非技术创新 | https://doi.org/10.1002/rob.70340
- Efficient Ripeness Monitoring in Open-Facility Environments Using a Quadruped Robot and Panoramic AI Recognition | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：交付自主巡检型轮腿四足番茄成熟度监测系统，并完成商业温室部署验证 | https://doi.org/10.20944/preprints202608.0999.v1
- CT-VAM: A Cerebello-Thalamic-Inspired Vision-Action Model for Efficient Visuomotor Control | 规则：小脑与运动控制 | 模型：小脑与运动控制 | 理由：提出CT-VAM模型，实现基于双视图和轻量任务条件的高效闭环动作预测 | https://doi.org/10.48550/arxiv.2606.09572
- Vision-Language-Action and Vision Language Models for Robot Manipulation: A Comprehensive Review Towards Real-World Applications | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：综述论文仅提供分类分析，无新模型或系统交付 | https://doi.org/10.20944/preprints202606.0400.v1
- Deep Reinforcement Learning for Mobile Robot Navigation in Indoor Environments | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：深度强化学习用于室内移动机器人导航，提出了深度强化学习方法实现室内环境下的自主导航决策 | https://doi.org/10.1109/raiie70320.2026.11566902
- NavRL++: A System-Level Framework for Improving Sim-to-Real Transfer in Reinforcement Learning-Based Robot Navigation | 规则：感知建图与导航 | 模型：基础软件与系统 | 理由：提出Sim-to-Real转移分析框架及扰动自适应微调方法，提供完整训练部署管道 | https://doi.org/10.48550/arxiv.2605.15559
- Modular Reinforcement Learning For Cooperative Swarms | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出模块化空间交互状态的多机器人强化学习方法 | https://doi.org/10.48550/arxiv.2605.04939
- SafeNav: A Safety-Constrained Reinforcement Learning Framework for Autonomous Mobile Robot Navigation with Collision-Aware Path Planning | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：提出层级安全框架将动态障碍规划与CBF控制耦合 | https://doi.org/10.21203/rs.3.rs-9441537/v1
- Dynamic Legged Ball Manipulation on Rugged Terrains With Hierarchical Reinforcement Learning | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出分层强化学习框架并优化高低层技能切换 | https://doi.org/10.1109/lra.2026.3682979
- Collision Prediction and Social-Norm-Fusion-Based Social-Navigation Method for Quadruped Robots | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：论文提出基于碰撞预测和社会规范的社会导航模型，属于具身智能领域的任务推理贡献 | https://doi.org/10.3390/biomimetics11040228
- A Review of Fire-Fighting Robots | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：综述论文没有新算法也没有系统硬件交付物 | https://doi.org/10.56726/irjmets90479
- Comparison of ROS 2 QoS Policies for Real-Time Quadruped Robot Control | 规则：基础软件与系统 | 模型：小脑与运动控制 | 理由：仅对现有质量服务策略进行比较，未提出新控制算法或系统 | https://doi.org/10.1109/infoteh68759.2026.11477650
- A robot operating system framework for using large language models in embodied AI | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：ROS与大语言模型智能体集成框架，支持行为提取与动作执行，主贡献是具身智能体。 | https://doi.org/10.1038/s42256-026-01186-z
- Review Paper on Fire Fighting Robot Using Arduino | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：集成传感器与物联网的自主灭火机器人系统 | https://doi.org/10.55041/ijsrem57649
- SmoothTurn: Learning to Turn Smoothly for Agile Navigation with Quadrupedal Robots | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：提出平滑转向学习框架，实现四足机器人敏捷导航中的连续目标切换和动量保持 | https://doi.org/10.48550/arxiv.2603.12842
- Language-Guided Grasping under Partial Observation for Mobile Manipulation in Field Inspection and Maintenance | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出部分观测下语言引导机械臂完整抓取流程 | https://doi.org/10.48550/arxiv.2603.07866
- Leveraging Edge Impulse for Multi-Class Error-Related Potentials: Edge AI Brain-Robot Interface for Correcting Navigation Errors in Assistive Mobile Robot Wheelchairs | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出基于边缘AI的多类错误电位脑机接口，用于校正助行轮椅的导航错误 | https://doi.org/10.1109/icara69401.2026.11480283
- Research on Gait Planning for Wind Turbine Blade Climbing Robots Based on Variable-Cell Mechanisms | 规则：小脑与运动控制 | 模型：硬件与防爆 | 理由：提出可变单元机构与两种可重构配置，进行步态空间与静态稳定性分析。 | https://doi.org/10.3390/s26020547
- AMBUSH: Collaborative Capture in Complex Environments With Neural Acceleration | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：设计了包含离散连续参数的伏击策略用于复杂环境多智能体协同捕获 | https://doi.org/10.1109/tase.2026.3726454
- VLingNav: Embodied Navigation with Adaptive Reasoning and Visual-Assisted Linguistic Memory | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：仅有标题与期刊信息，无法判定其核心是高层推理智能体还是导航策略 | https://doi.org/10.1109/tro.2026.3747248
- Evaluation of LiDAR SLAM algorithms for construction robots in large public construction sites | 规则：感知建图与导航 | 模型：基础软件与系统 | 理由：构建大型公共工程施工现场三维SLAM数据集并评估算法性能 | https://doi.org/10.1007/s44242-025-00092-8
- PvP: Data-Efficient Humanoid Robot Learning with Proprioceptive-Privileged Contrastive Representations | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：提出前体特权对比学习框架学习紧凑潜在表示 | https://doi.org/10.48550/arxiv.2512.13093
- Prototypes of intelligent robots for first aid in natural disasters: A bibliometric analysis | 规则：特种应用与产品 | 模型：基础软件与系统 | 理由：本文为灾难机器人研究的文献综述，未提出新算法或系统 | https://doi.org/10.31893/multirev.2026304
- Imitation learning for legged robot locomotion: a survey | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：综述类工作，未提出新的算法模型系统，仅为文献综述分析，难以归类研究输出。 | https://doi.org/10.3389/frobt.2025.1678567
