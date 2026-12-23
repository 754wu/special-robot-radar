# 免费大模型辅助分类审核

分类冲突时暂用模型类别并进入二次复核；分类一致则记录已审核、不再重复抽查。

- 规则分类资源：2927
- 具有当前分类版本模型建议：1872
- 本次新增建议：41
- 当日新增待复核候选：8
- 历史待复核候选：0
- 本次应用审核建议：41
- 本次新增独立审核事件：41
- 累计历史审核事件（去重）：4042
- 累计涉及不同资源：2420
- 本次实际改变主分类：7
- 本次API调用次数：16
- 今日累计API调用次数（北京时间）：16/40
- 今日P4抽查API调用次数（北京时间）：4/20
- 本次理论最大审核数：48
- 本次有效输出率：85.4%
- 固定免费模型：openrouter/free
- 规则与模型主分类不一致：142

## 失败原因统计

- output_truncated: 2

## 安全诊断（不含模型原文）

- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}
- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}

## 本次分类修改

- Mini Pupper 4 on an obstacle course: Nav2 reports "goal reached" too early: 感知建图与导航 -> 感知建图与导航
- Multimodal Unstructured Drive (MUDrive): 基础软件与系统 -> 基础软件与系统
- Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs: 基础软件与系统 -> 基础软件与系统
- Grounding Visual Evidence for Long-Range Language-Conditioned Navigation: 感知建图与导航 -> 感知建图与导航
- World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction: 小脑与运动控制 -> 大脑与具身智能
- Ego4Wrist: What the Wrist Sees from Egocentric Videos: 小脑与运动控制 -> 基础软件与系统
- APREBot: Active Perception System for Reflexive Evasion Robot: 感知建图与导航 -> 感知建图与导航
- I put a cmd_vel gate behind Nav2 Jazzy. Idle silence tripped it right away: 特种应用与产品 -> 基础软件与系统
- From Joint Angles to Path: Learning a Forward Dynamics Model of a Quadruped Joint Controller for Planning Around and Under Obstacles: 感知建图与导航 -> 感知建图与导航
- From Distributional Operators to Single-Trajectory Simulated Quadruped Control: Online Slow-Jacobian Surrogates and Stratified Experience Replay: 小脑与运动控制 -> 小脑与运动控制
- FOSDEM 2027: Robotics & Simulation Devroom, schedule: 基础软件与系统 -> 基础软件与系统
- guma-robots/unitree-quadruped-inspection-mission: 基础软件与系统 -> 基础软件与系统
- guma-robots/unitree-sim2real-preflight-bench: 基础软件与系统 -> 基础软件与系统
- Consistency-Aware Whole-body Control for Safe and Efficient Sequential Mobile Manipulation in Semi-Static Environments: 小脑与运动控制 -> 小脑与运动控制
- A Review of Deep Reinforcement Learning and SLAM Fusion for Mobile Robot Navigation: 感知建图与导航 -> 感知建图与导航
- SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain: 小脑与运动控制 -> 小脑与运动控制
- Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning: 小脑与运动控制 -> 大脑与具身智能
- CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots: 感知建图与导航 -> 感知建图与导航
- Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?: 大脑与具身智能 -> 基础软件与系统
- Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline: 小脑与运动控制 -> 小脑与运动控制
- Lateral Reciprocal Collision Avoidance: A Probabilistic Social-Norm-Inspired Strategy for Deadlock-Free Multi-Robot Navigation: 感知建图与导航 -> 感知建图与导航
- LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination: 基础软件与系统 -> 基础软件与系统
- Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model: 小脑与运动控制 -> 小脑与运动控制
- MXI-MemICL: Towards In-Context Robot Manipulation through Self-Retrieved Interaction Memory: 大脑与具身智能 -> 大脑与具身智能
- The prosocial robot navigation charter: a framework based on normative cards: 大脑与具身智能 -> 感知建图与导航
- TacClaw-Infinity: A Large-Scale Vision-Tactile-Language-Action Dataset for Dexterous Manipulation: 基础软件与系统 -> 基础软件与系统
- Behavioural Quality Is Not Learning Utility: Objective Mismatch in Human Behaviour Models for Robot Learning: 基础软件与系统 -> 基础软件与系统
- Video2STL: Grounding VLM-Generated Temporal Specifications for Robot Learning: 大脑与具身智能 -> 大脑与具身智能
- Structural design and analysis of a new wheel-legged robot: 硬件与防爆 -> 硬件与防爆
- Real-Time Mapping and Planning Intelligent Paths using Optical LiDAR and Quadruped Robot: 感知建图与导航 -> 感知建图与导航
- A Foot Resistive Force Model for Legged Locomotion on Muddy Terrains: 小脑与运动控制 -> 小脑与运动控制
- Shield-Loco: Shielding Locomotion Policies with Predictive Safety Filtering: 小脑与运动控制 -> 小脑与运动控制
- High-Load-Density Electro-Permanent Magnetic Foot with Controllable Adhesion for Quadruped Wall-Climbing Robots: 硬件与防爆 -> 硬件与防爆
- Teaching-Based Robotic Arm System with BiLSTM Pattern Recognition for Food Processing Automation: 小脑与运动控制 -> 小脑与运动控制
- Curiosity Guided Reinforcement Learning for Collaborative UAV and Quadruped Robot Search: 感知建图与导航 -> 小脑与运动控制
- Simulation of Mobile Robot Navigation System using Hector SLAM on ROS: 感知建图与导航 -> 感知建图与导航
- Dataset collection from a SubT environment: 基础软件与系统 -> 基础软件与系统
- Gait Control Applications on Four Legged Robot: 小脑与运动控制 -> 小脑与运动控制
- Graph-based Path Planning and ABC-optimized IT2FLS for Autonomous Mobile Robot Exploration Within Unknown Environments: 感知建图与导航 -> 感知建图与导航
- Kinematic Analysis and Gait Planning of a Three-branch Relative Robot for On-orbit Assembly: 小脑与运动控制 -> 小脑与运动控制
- A multi‐objective approach for local path planning of autonomous mobile robot based on metaheuristics: 感知建图与导航 -> 感知建图与导航

## 分类冲突（前80条）

- World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：提出世界表征策略学习语义时空几何表征的未来动力学模型以实现可扩展预训练 | https://arxiv.org/abs/2612.36783
- Ego4Wrist: What the Wrist Sees from Egocentric Videos | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：提出腕视角视频合成框架，为机器人学习扩充训练数据，属数据生成工具 | https://arxiv.org/abs/2612.37306
- I put a cmd_vel gate behind Nav2 Jazzy. Idle silence tripped it right away | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：设计基于ROS 2的车速安全网关，实现空闲探测、逆命令屏蔽和速度上限控制 | https://discourse.openrobotics.org/t/i-put-a-cmd-vel-gate-behind-nav2-jazzy-idle-silence-tripped-it-right-away/61349
- Ryon-droid/Climber_legged_rl | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：提供可迁移的机器人RL工作空间、模型和部署规划，属于软件系统交付物 | https://github.com/Ryon-droid/Climber_legged_rl
- Adaptive Arbitration in Command Space for Target Following Under Passability Mismatch | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：提出命令空间自适应仲裁门协调跟随与避障专家，实现通行不匹配下目标跟随 | https://arxiv.org/abs/2612.16210
- AMM: An Aerial–Terrestrial Morphing Mobile Robot with Foldable Landing Gear | 规则：小脑与运动控制 | 模型：硬件与防爆 | 理由：创新可折叠降落起落架机构及转子遮挡几何补偿方法，明确硬件创新 | https://doi.org/10.3390/act15120658
- Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：创新的无相机导航规划器通过跨Embodiment迁移实现通用模型，满足贡献 | https://doi.org/10.48550/arxiv.2612.10789
- patelshubham099/quadruped-locomotion-lab | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：仿真平台集成控制、导航、硬件计算与仪表盘，主体贡献不明确，多类别等可能。 | https://github.com/patelshubham099/quadruped-locomotion-lab
- Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：提出Neso机器人使用代理模型，从任务指令、视觉观察和机器人状态生成端效器命令 | https://arxiv.org/abs/2612.02557
- Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：提出ManipISA框架，实现LLM与执行层交互，降低成本提升精度 | https://arxiv.org/abs/2612.05002
- SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：基于仿真足部跌落的地形可行性感知编码器用于人形机器人步态学习 | https://arxiv.org/abs/2612.01397
- RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出在线视觉查询定位的有界对象级记忆压缩框架 | https://arxiv.org/abs/2612.00920
- How can I use CPU Lidar on Gazebo Harmonic? | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：标题仅为使用CPU LiDAR提问，未公开新算法或交付物，仅为查询讨论CPU LiDAR的情况 | https://discourse.openrobotics.org/t/how-can-i-use-cpu-lidar-on-gazebo-harmonic/60463
- Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation? | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：提出统一视觉语言动作移动导航基准，含五类任务及分布外评估 | https://arxiv.org/abs/2611.38808
- DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出离散流匹配世界动作模型学习统一控制范式 | https://arxiv.org/abs/2611.39651
- Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics | 规则：大脑与具身智能 | 模型：小脑与运动控制 | 理由：共享对象关系状态与身份解耦，效应交换对齐跨身份动作，实现视频到机器人动作生成。 | https://arxiv.org/abs/2611.34302
- Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：无法根据摘要确定主要贡献类别，需人工复核确认 | https://arxiv.org/abs/2611.32381
- On Agentic Manipulation Policies | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出通用模型直接操控机械臂的智能体策略框架并零样本验证 | https://arxiv.org/abs/2611.09892
- DexWAC: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出DexWAC统一世界-演员-评论家模型用于灵巧操作 | https://arxiv.org/abs/2611.32654
- The prosocial robot navigation charter: a framework based on normative cards | 规则：感知建图与导航 | 模型：感知建图与导航 | 理由：产出为面向语言智能体的社会导航规范框架，缺乏具体导航算法或模型实现，类别归属不确定。 | https://doi.org/10.3389/frobt.2026.1794252
- Technical Co-Founder (ROS 2 / PX4 / Swarm Autonomy) — Validated Defense-Tech Pipeline | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：提出去中心化无人机C2层架构含局部共识选举自治 | https://discourse.openrobotics.org/t/technical-co-founder-ros-2-px4-swarm-autonomy-validated-defense-tech-pipeline/60235
- Ramp Autonomy: a ROS 2 / Gazebo stack for ramp ascent and descent on a loaded AMR | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：开源坡道自动驾驶控制栈并适配重力与载荷安全 | https://discourse.openrobotics.org/t/ramp-autonomy-a-ros-2-gazebo-stack-for-ramp-ascent-and-descent-on-a-loaded-amr/60220
- A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations | 规则：基础软件与系统 | 模型：特种应用与产品 | 理由：提出基于ROS2的人机回环框架，将手势转为UAV导航指令，用于搜救。 | https://arxiv.org/abs/2611.29507
- MOLA cloud: free online LiDAR SLAM from ROS bags, plus camera and LiDAR-camera calibration | 规则：感知建图与导航 | 模型：基础软件与系统 | 理由：发布基于ROS包的在线LiDAR SLAM云服务 | https://discourse.openrobotics.org/t/mola-cloud-free-online-lidar-slam-from-ros-bags-plus-camera-and-lidar-camera-calibration/60188
- A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：创新层次化视语导航框架，结合三维高斯自动化数据生成，实现三维空间结构化指令预测 | https://arxiv.org/abs/2611.23930
- Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D | 规则：基础软件与系统 | 模型：小脑与运动控制 | 理由：审计ANYmal D学习式仿真器，运动控制与基础软件类别难以确定。 | https://arxiv.org/abs/2611.23118
- xvcenh/wheel-leg | 规则：特种应用与产品 | 模型：基础软件与系统 | 理由：提供了从固件、CAN总线、ROS2到Web仪表盘的完整遥测软件栈。 | https://github.com/xvcenh/wheel-leg
- DoF-Query Transformer for Adaptive Fusion of Egocentric Vision and Forearm HD-sEMG in Continuous Hand Kinematics | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出基于ViT和EMG的DoF查询融合解码器，实现20个手关节角度的连续回归 | https://arxiv.org/abs/2611.20196
- Long-Distance Real-World Navigation of the Legged-Wheeled Robot Go2-W Using Deep Reinforcement Learning | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：扩展深度强化学习策略到腿轮机器人并构建长距离自主导航 | https://arxiv.org/abs/2606.21387
- Hal1lZtrk/Firefighter-Spider-Robot | 规则：特种应用与产品 | 模型：小脑与运动控制 | 理由：六足消防仿真含卡尔曼滤波楼梯平衡控制并实现避障灭火 | https://github.com/Hal1lZtrk/Firefighter-Spider-Robot
- Low-Cost Mobile Bimanual Manipulation for Long-Horizon Toilet Cleaning | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：平台、数据集与模型评估并存，主交付物不明确，难以确定是系统贡献还是应用。 | https://arxiv.org/abs/2611.15381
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
- Optimization and Experimental Evaluation of a Legged Robot Mechanism Based on Task Space Partitioning | 规则：小脑与运动控制 | 模型：硬件与防爆 | 理由：提出基于任务空间划分腿机构尺寸优化，建立五杆运动学与雅克比性能指标，属机构设计。 | https://doi.org/10.3390/fractalfract10060401
- NavWAM: A Navigation World Action Model for Goal-Conditioned Visual Navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出扩散策略联合学习世界模型预测与动作价值，实现视野前瞻直接转化为导航动作。 | https://doi.org/10.48550/arxiv.2606.13494
- Vision-Language-Action and Vision Language Models for Robot Manipulation: A Comprehensive Review Towards Real-World Applications | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：综述论文仅提供分类分析，无新模型或系统交付 | https://doi.org/10.20944/preprints202606.0400.v1
- Design and Field Implementation of a Communication System for Inspection Robots in Caged Broiler Houses | 规则：基础软件与系统 | 模型：特种应用与产品 | 理由：构建层级通信系统，实现巡检机器人现场设备协同与云端数据上传。 | https://doi.org/10.3390/electronics15112406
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
