# 免费大模型辅助分类审核

分类冲突时暂用模型类别并进入二次复核；分类一致则记录已审核、不再重复抽查。

- 规则分类资源：2618
- 具有当前分类版本模型建议：1540
- 本次新增建议：36
- 当日新增待复核候选：7
- 历史待复核候选：0
- 本次应用审核建议：36
- 本次新增独立审核事件：36
- 累计历史审核事件（去重）：3255
- 累计涉及不同资源：1972
- 本次实际改变主分类：8
- 本次API调用次数：19
- 今日累计API调用次数（北京时间）：19/40
- 今日P4抽查API调用次数（北京时间）：5/20
- 本次理论最大审核数：57
- 本次有效输出率：63.2%
- 固定免费模型：openrouter/free
- 规则与模型主分类不一致：118

## 失败原因统计

- invalid_fields: 3
- missing_or_invalid_batch_items: 1
- output_truncated: 5

## 安全诊断（不含模型原文）

- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}
- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}
- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}
- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}
- {"error": "output_truncated", "shape": "empty", "length": 0, "finish_reason": "length", "served_model": "liquid/lfm-3-1.7b:free"}

## 本次分类修改

- Aizazbadar/LLM-based-autonomous-warehouse-mobile-robot-using-ROS-2: 基础软件与系统 -> 感知建图与导航
- Aron0709/quadruped-rl: 小脑与运动控制 -> 小脑与运动控制
- zxinyu-robot/portfolio: 感知建图与导航 -> 感知建图与导航
- OpenRUA: What if coding agents just used native ROS 2 directly?: 基础软件与系统 -> 基础软件与系统
- NavRl: who goes first when fleets share corridors: 特种应用与产品 -> 感知建图与导航
- Delay-Robust Tracking Control of Quadruped Robots via Adaptive Error Bounds: 小脑与运动控制 -> 小脑与运动控制
- Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents: 大脑与具身智能 -> 基础软件与系统
- mertcookimg/robot-system-quest: 基础软件与系统 -> 基础软件与系统
- VizMini2: RViz and ROS 2 tools on your phone and PC, now open source, no account, no ads: 基础软件与系统 -> 基础软件与系统
- FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch: 基础软件与系统 -> 小脑与运动控制
- batchplan-ros update: workcell collisions, planner controls, and batchplan 0.15: 基础软件与系统 -> 基础软件与系统
- Free hands-on ROS 2 Jazzy course: from turtlesim to a MoveIt 2 pick-and-place (browser lab + real Jazzy): 基础软件与系统 -> 基础软件与系统
- ros2-snapshot: save the whole running ROS 2 graph to one YAML file and diff it later: 基础软件与系统 -> 基础软件与系统
- Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation: 感知建图与导航 -> 大脑与具身智能
- Reasoning on Call: Efficient Agentic Robot Control for Long-Horizon Robot Manipulation: 大脑与具身智能 -> 大脑与具身智能
- ASTRA: ASV Simulator for Transferable Realistic Autonomy: 基础软件与系统 -> 基础软件与系统
- GEMOR-GS: Global Extrinsic-calibration-refined Mapping and Online Relocalization for 3D Gaussian-Splatting SLAM: 感知建图与导航 -> 感知建图与导航
- GAWM: A Compact Latent World-Action Model for Multi-Task Robot Manipulation: 小脑与运动控制 -> 大脑与具身智能
- GOFusion: Real-Time Gaussian-Occupancy Submap Fusion for Fisher-Informed Autonomous Robot Navigation: 感知建图与导航 -> 感知建图与导航
- BubbleCBF: Constructive Safety for Second-Order Systems and Application to Autonomous Robot Navigation in Unknown Environments: 小脑与运动控制 -> 小脑与运动控制
- Embedding Physics Priors in Robot Learning: A Survey: 小脑与运动控制 -> 感知建图与导航
- From LLM-Generated Specifications to Learned Quadruped Locomotion: 小脑与运动控制 -> 小脑与运动控制
- Autonomous Navigation of a Mobile Robot in a Known Map with Dynamic Obstacles: 感知建图与导航 -> 感知建图与导航
- Experimental Assessment of the Performance of the Snake Robot: 硬件与防爆 -> 硬件与防爆
- Robot Squid Game: Quadrupedal Locomotion for Traversing Narrow Tunnels: 小脑与运动控制 -> 小脑与运动控制
- AI-Assisted IoT Firefighting Robot for Intelligent Fire Detection and Real-Time Response: 特种应用与产品 -> 特种应用与产品
- Adaptive mapless mobile robot navigation using deep reinforcement learning based improved TD3 algorithm: 感知建图与导航 -> 小脑与运动控制
- DEVELOPMENT OF THE NAVIGATION SYSTEM OF AN AUTONOMOUS MOBILE ROBOT USING ROS 2: 基础软件与系统 -> 基础软件与系统
- Quadruped Robot Mastering Obstacle Avoidance: Integrating Perception and Decision-making: 感知建图与导航 -> 感知建图与导航
- Modeling multi-legged robot locomotion with slipping and its experimental validation: 小脑与运动控制 -> 小脑与运动控制
- Slip considered path planning of a novel angled-spoke based robot in a terrain mixture of granular media and rigid support: 感知建图与导航 -> 感知建图与导航
- TOWARDS EFFECTIVE STRATEGIES FOR MOBILE ROBOT USING REINFORCEMENT LEARNING AND GRAPH ALGORITHMS: 感知建图与导航 -> 感知建图与导航
- SLAM based vision self-navigation robot with RTAB-MAP algorithm: 感知建图与导航 -> 感知建图与导航
- On Legible and Predictable Robot Navigation in Multi-Agent Environments: 感知建图与导航 -> 感知建图与导航
- Research on the Design of Omni-Directional Mobile Robot for Sound Seeking, Positioning and Navigation: 硬件与防爆 -> 硬件与防爆
- Robot Navigation in Complex Workspaces Using Conformal Navigation Transformations: 感知建图与导航 -> 感知建图与导航

## 分类冲突（前80条）

- Aizazbadar/LLM-based-autonomous-warehouse-mobile-robot-using-ROS-2 | 规则：感知建图与导航 | 模型：感知建图与导航 | 理由：系统仅整合现有LLM与导航栈，未体现新型智能体或导航算法贡献 | https://github.com/Aizazbadar/LLM-based-autonomous-warehouse-mobile-robot-using-ROS-2
- NavRl: who goes first when fleets share corridors | 规则：感知建图与导航 | 模型：感知建图与导航 | 理由：提出NavRl学习层，实现多机协同导航决策，显著提升任务完成率 | https://discourse.openrobotics.org/t/navrl-who-goes-first-when-fleets-share-corridors/60583
- Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents | 规则：基础软件与系统 | 模型：基础软件与系统 | 理由：提出ManipISA框架，实现LLM与执行层交互，降低成本提升精度 | https://arxiv.org/abs/2612.05002
- FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch | 规则：小脑与运动控制 | 模型：小脑与运动控制 | 理由：提出FIDO机器人玩抓球的数据收集方法，学习可泛化的物体动力学模型 | https://arxiv.org/abs/2611.37297
- Ryon-droid/Climber_legged_rl | 规则：小脑与运动控制 | 模型：基础软件与系统 | 理由：提供可迁移的机器人RL工作空间、模型和部署规划，属于软件系统交付物 | https://github.com/Ryon-droid/Climber_legged_rl
- Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics | 规则：大脑与具身智能 | 模型：小脑与运动控制 | 理由：共享对象关系状态与身份解耦，效应交换对齐跨身份动作，实现视频到机器人动作生成。 | https://arxiv.org/abs/2611.34302
- Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：无法根据摘要确定主要贡献类别，需人工复核确认 | https://arxiv.org/abs/2611.32381
- Technical Co-Founder (ROS 2 / PX4 / Swarm Autonomy) — Validated Defense-Tech Pipeline | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：提出去中心化无人机C2层架构含局部共识选举自治 | https://discourse.openrobotics.org/t/technical-co-founder-ros-2-px4-swarm-autonomy-validated-defense-tech-pipeline/60235
- Ramp Autonomy: a ROS 2 / Gazebo stack for ramp ascent and descent on a loaded AMR | 规则：基础软件与系统 | 模型：感知建图与导航 | 理由：开源坡道自动驾驶控制栈并适配重力与载荷安全 | https://discourse.openrobotics.org/t/ramp-autonomy-a-ros-2-gazebo-stack-for-ramp-ascent-and-descent-on-a-loaded-amr/60220
- A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations | 规则：基础软件与系统 | 模型：特种应用与产品 | 理由：提出基于ROS2的人机回环框架，将手势转为UAV导航指令，用于搜救。 | https://arxiv.org/abs/2611.29507
- Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：首创记忆引导的自适应推理框架，通过视觉上下文确定认知视野，实现最多一次额外移动无额外模型调用。 | https://arxiv.org/abs/2611.25587
- What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation | 规则：大脑与具身智能 | 模型：感知建图与导航 | 理由：H2E以LLM规划师会话蒸馏冻结VLA，测试时仅用VLA执行具身导航 | https://arxiv.org/abs/2611.16246
- xvcenh/wheel-leg | 规则：特种应用与产品 | 模型：基础软件与系统 | 理由：提供了从固件、CAN总线、ROS2到Web仪表盘的完整遥测软件栈。 | https://github.com/xvcenh/wheel-leg
- DoF-Query Transformer for Adaptive Fusion of Egocentric Vision and Forearm HD-sEMG in Continuous Hand Kinematics | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出基于ViT和EMG的DoF查询融合解码器，实现20个手关节角度的连续回归 | https://arxiv.org/abs/2611.20196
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
- GAWM: A Compact Latent World-Action Model for Multi-Task Robot Manipulation | 规则：大脑与具身智能 | 模型：大脑与具身智能 | 理由：核心为紧凑隐式世界动作模型与任务自适应token压缩，提升推理效率 | https://arxiv.org/abs/2610.37091
- Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use | 规则：大脑与具身智能 | 模型：感知建图与导航 | 理由：基于感知通道的双臂故障诊断可辨识性，不属导航检测，证据不足 | https://arxiv.org/abs/2610.37533
- Autonomous Pallet Jack Project – An Ongoing Robotics Project | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：项目介绍为主，缺乏明确研究创新点，难以判断类别 | https://discourse.openrobotics.org/t/autonomous-pallet-jack-project-an-ongoing-robotics-project/59254
- New course: Agentic Robotics with ROS 2, from AI agents to VLA models (code on GitHub) | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：主要交付为可复用课程、代码、数据集与技能服务器工具，非新模型或智能体 | https://discourse.openrobotics.org/t/new-course-agentic-robotics-with-ros-2-from-ai-agents-to-vla-models-code-on-github/59239
- VisGeo-PipeTrack: A Visual Geometric Servo Control Framework with MPC-RCAPID Control for UAV-Based Dynamic Pipes Tracking | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：提出了利用视觉几何约束和MPC-RCAPID控制的UAV动态管道跟踪框架，实现管道运动下的精确跟踪 | https://arxiv.org/abs/2610.35342
- FlowHOI: Flow-based Semantics-Grounded Generation of Hand-Object Interactions for Dexterous Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：提出FlowHOI框架，生成语义化手物交互序列，实现手物结构显式表示 | https://arxiv.org/abs/2602.13444
- RetroNav: Scene-Grounded Retrospection and Retry for Self-Evolving Lifelong Navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出训练免自我进化导航记忆与失败反思机制 | https://arxiv.org/abs/2610.35172
- October CWG Meeting - Deep Venture and ResQ ROV: From COTS to Capability | 规则：特种应用与产品 | 模型：硬件与防爆 | 理由：仅为会议通知，未明确提出新算法、硬件或软件交付物，证据不足。 | https://discourse.openrobotics.org/t/october-cwg-meeting-deep-venture-and-resq-rov-from-cots-to-capability/59056
- Training in Deployment: Human-in-the-loop Online Post-Training for Robot Manipulation | 规则：小脑与运动控制 | 模型：大脑与具身智能 | 理由：具身基础模型在线人在回合后训练框架TIDE，通过证明条件监督学习实现适配 | https://arxiv.org/abs/2610.29264
- Upcoming ROS 2 Workshop: Building AI Robots with Vision-Language Models and ROS 2 | 规则：基础软件与系统 | 模型：大脑与具身智能 | 理由：研讨会通知，未展示具体的研究输出、算法或系统设计，仅为主题活动预告。 | https://discourse.openrobotics.org/t/upcoming-ros-2-workshop-building-ai-robots-with-vision-language-models-and-ros-2/59032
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
- Embedding Physics Priors in Robot Learning: A Survey | 规则：感知建图与导航 | 模型：感知建图与导航 | 理由：系统综述物理先验在机器人学中的应用，未确立具体新贡献，需人工审查。 | https://doi.org/10.48550/arxiv.2609.22319
- Vision‐Language‐Action Models for Embodied Artificial Intelligence: A Comprehensive Survey | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：论文核心贡献为VLA模型综述，属文献综述而非技术创新 | https://doi.org/10.1002/rob.70340
- Efficient Ripeness Monitoring in Open-Facility Environments Using a Quadruped Robot and Panoramic AI Recognition | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：交付自主巡检型轮腿四足番茄成熟度监测系统，并完成商业温室部署验证 | https://doi.org/10.20944/preprints202608.0999.v1
- Vision-Language-Action and Vision Language Models for Robot Manipulation: A Comprehensive Review Towards Real-World Applications | 规则：大脑与具身智能 | 模型：基础软件与系统 | 理由：综述论文仅提供分类分析，无新模型或系统交付 | https://doi.org/10.20944/preprints202606.0400.v1
- Deep Reinforcement Learning for Mobile Robot Navigation in Indoor Environments | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：深度强化学习用于室内移动机器人导航，提出了深度强化学习方法实现室内环境下的自主导航决策 | https://doi.org/10.1109/raiie70320.2026.11566902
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
- Adaptive mapless mobile robot navigation using deep reinforcement learning based improved TD3 algorithm | 规则：小脑与运动控制 | 模型：小脑与运动控制 | 理由：提出改进TD3算法，加入潜在状态编码器和内在奖励，实现无图导航 | https://doi.org/10.3389/frobt.2025.1625968
- Evaluation of LiDAR SLAM algorithms for construction robots in large public construction sites | 规则：感知建图与导航 | 模型：基础软件与系统 | 理由：构建大型公共工程施工现场三维SLAM数据集并评估算法性能 | https://doi.org/10.1007/s44242-025-00092-8
- Prototypes of intelligent robots for first aid in natural disasters: A bibliometric analysis | 规则：特种应用与产品 | 模型：基础软件与系统 | 理由：本文为灾难机器人研究的文献综述，未提出新算法或系统 | https://doi.org/10.31893/multirev.2026304
- Imitation learning for legged robot locomotion: a survey | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：综述类工作，未提出新的算法模型系统，仅为文献综述分析，难以归类研究输出。 | https://doi.org/10.3389/frobt.2025.1678567
- Design and Implementation of a Servo-Actuated Quadruped Robot with Optimized Locomotion Control | 规则：小脑与运动控制 | 模型：硬件与防爆 | 理由：设计并实现伺服驱动四足机器人，侧重于物理结构、驱动器与机构优化设计。 | https://doi.org/10.1109/iccca66364.2025.11325488
- Comparative analysis of localization methods for autonomous mobile robots using Robot Operating System 2 | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：本文对现有定位方法进行了比较分析但未提出新架构或方法，属于算法评估而非核心贡献 | https://doi.org/10.21439/jme.v8i.122
- The Smallest Impulse-based Firefighting Drone for Rapid Response: Making every second count! | 规则：特种应用与产品 | 模型：硬件与防爆 | 理由：题名指向超小型脉冲消防无人机设计，但摘要未说明结构创新 | https://doi.org/10.1109/ssrr68451.2025.11391279
- SDA-LLM: Spatial DisAmbiguation via Multi-turn Vision-Language Dialogues for Robot Navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出多轮VLM空间消歧对话提升导航理解能力 | https://doi.org/10.1109/iros60139.2025.11246115
- Design of an Anti-disturbance Motion Control Method for Bipedal Wheel-Legged Robots for Unstructured Terrain | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：标题与摘要未提供足够的技术细节以确定具体研究贡献 | https://doi.org/10.1109/cac67268.2025.11487023
- Uncertainty-Aware Autonomous Robotic Inspection Based on Active Vision and Deep Reinforcement Learning | 规则：小脑与运动控制 | 模型：感知建图与导航 | 理由：提出不确定性引导动态视角选择并融合多时刻预测，属视觉感知方法。 | https://doi.org/10.12783/shm2025/37531
- Integrating large language models for intuitive robot navigation | 规则：感知建图与导航 | 模型：大脑与具身智能 | 理由：提出基于大语言模型的智能体框架，包含路径规划与推理模块，侧重于任务决策。 | https://doi.org/10.3389/frobt.2025.1627937
- Multi-layer robotic controller for enhancing the safety of mobile robot navigation in human-centered indoor environments | 规则：感知建图与导航 | 模型：小脑与运动控制 | 理由：提出多层次导航系统，室内机器人安全导航核心贡献，属于动作-政策学习。 | https://doi.org/10.3389/frobt.2025.1629931
- Development and Testing of an Autonomous Mobile Robot for Material Handling Using SLAM and Nav2 | 规则：感知建图与导航 | 模型：特种应用与产品 | 理由：开发集成SLAM和Nav2的物料搬运自主移动机器人系统并进行测试验证 | https://doi.org/10.30880/jamea.2025.06.01.003
- Design of Mechanics and Locomotion System For Box Culverts Inspection Robot | 规则：小脑与运动控制 | 模型：硬件与防爆 | 理由：设计箱涵检查机器人的机械与移动机构，并完成控制调参 | https://doi.org/10.33022/ijcs.v14i3.4907
