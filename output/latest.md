# 具身智能日报｜2026-12-19

## 1. [EgoCraft: A Recipe for Turning Human Experience into Robot Skills](https://arxiv.org/abs/2612.29351v1)

EgoCraft 研究将大规模第一视角人类视频转化为机器人可学习的操作技能，重点解决视频缺少可靠动作标签、与遥操作示范存在视角差异，以及人手与机器人末端运动学不一致等问题。该方案把这些差异视为数据利用流程的核心设计约束，而非将人类视频直接等同于机器人示范，为利用日常人类经验扩充操作训练数据、探索跨具身技能迁移提供方法路径。

**为什么重要：** 该工作有望降低操作学习对遥操作示范的依赖，为人类经验向不同机器人迁移及训练数据规模化提供新的方法思路与工程参考。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:38

## 2. [ChatGPT 的 Skydive 电脑语音控制功能登陆 Windows](https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control)

OpenAI 将本周早些时候登陆 macOS 的 ChatGPT Skydive 电脑语音控制功能扩展到 Windows 桌面应用，用户可授权其录制音频和屏幕内容，以语音操控电脑；OpenAI 称不会保存屏幕图像或音频。该功能最初面向每月100美元起的 Pro 与 Business Premium 用户，即日起至1月2日，每月20美元的 Plus 和 Business Standard 订阅者也可每周免费试用一小时，报道援引实测称其响应迅速。

**为什么重要：** 语音直接操控电脑展示了感知屏幕并执行动作的通用智能体路径，其权限、隐私与交互效率经验也可借鉴到机器人控制。

> 来源：The Verge｜发布时间：2026-12-19 07:04

## 3. [Flow Policy Optimization with Steerable Editing](https://arxiv.org/abs/2612.29330v1)

Flow Policy Optimization with Steerable Editing 面向流策略的在线强化学习，针对多模态动作建模虽适用于通用机器人控制、但交互数据与多步生成成本较高的问题。不同于仅提高高价值动作概率或直接筛选样本，该方法把当前价值较低的动作也视为可编辑候选，结合动作采样与价值引导编辑，将其移向高价值区域，以提升在线优化的数据利用与计算效率。

**为什么重要：** 把低价值动作转化为可优化候选，可减少在线强化学习中的无效采样与生成开销，为通用机器人策略的高效持续改进提供路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:29

## 4. [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441v1)

MEO-WM 针对潜空间世界模型零样本机器人规划中的单视角限制，研究多视角感知收益与计算成本之间的权衡。单摄像头会削弱三维感知精度并降低遮挡鲁棒性，直接扩展多视角又会显著增加规划开销；该效率导向的多视角世界模型面向无需任务专项训练的操作规划，力求保留多视角几何信息，同时让候选动作评估维持可承受的计算量。

**为什么重要：** 在遮挡与三维感知更可靠的多视角建模和实时规划成本之间取得平衡，有助于提升零样本机器人操作规划的实用性与部署效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:59

## 5. [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342v1)

SwiftWAM 比较通用机器人智能体与世界动作模型的执行特点，指出后者虽适合快速的领域专用控制，却常依赖数十亿参数的预训练视频或视觉语言骨干，难以在消费级 GPU 上开展高频闭环推理。该研究从头训练滚动多视界潜空间世界动作模型，以较轻量方式兼顾动作预测与实时操作，重点探索世界动作模型的高效形态，而非继续扩大通用骨干。

**为什么重要：** 轻量化世界动作模型若能兼顾预测与闭环速度，将降低实时操作对大型预训练骨干和高端算力的依赖，利于机器人端部署。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:34

## 6. [What Your Policy Cannot See: Robot Data Curation via Observability Estimation](https://arxiv.org/abs/2612.29411v1)

该研究关注机器人模仿学习中被忽视的数据质量问题：示范即使完成任务，也可能缺少与动作决策相关的信息。FOCUS 以信息论方式量化离线示范的可观测性，即策略观测能在多大程度上解释产生动作所需的信息，并将该指标用于机器人数据筛选，把数据整理从“是否成功”推进到“策略能否看见关键依据”，以剔除信息不完整的示范、提高训练数据有效性。

**为什么重要：** 可观测性筛选可补充仅按任务成功率选数据的做法，减少视觉或状态信息缺失造成的无效模仿，提升机器人训练数据质量。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:56

## 7. [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037v1)

DirectAct 检视世界动作模型与视觉语言动作模型中流匹配动作专家的迭代去噪开销，提出确定性动作生成方法。它保留条件骨干和动作专家的原有架构，让动作专家直接预测完整动作块，而非经过多步去噪生成，以验证直接预测能否在降低计算量的同时维持控制性能；研究针对通用操作策略的推理瓶颈，关注动作块模型在实时闭环控制中的部署效率。

**为什么重要：** 省去迭代去噪直接生成动作块，有望缩短通用操作策略的推理延迟并降低算力需求，为高频实时闭环控制提供更简洁的实现。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 00:11

## 8. [亚马逊携手 Zipline，计划 2027 年在美国推出无人机订单配送](https://roboticsandautomationnews.com/2026/12/18/amazon-partners-with-zipline-to-launch-drone-delivery-services-in-2027/108989)

亚马逊与自主无人机配送企业 Zipline 签署协议，计划自2027年起从美国部分配送站点运送客户订单，重点服务承诺30分钟内送达的 Amazon Now，部分当日达站点也将提供该选项。Zipline 将在选定站点建设配送基础设施，并依既有 FAA Part 135 认证运营；亚马逊 Prime Air 继续服务当日达及大型履约中心，公告时其已覆盖美国13个州，首批服务区域、站点数量和财务条款尚未披露。

**为什么重要：** 该合作将专业无人机运营商接入零售履约网络，有助于检验自主配送在航线密度、站点集成和监管协同下的规模化能力。

> 来源：Robotics & Automation News｜发布时间：2026-12-19 07:38

## 9. [Imitative Autonomous Play for Robotic World Model Data Collection](https://arxiv.org/abs/2612.29261v1)

Imitative Autonomous Play 从训练数据覆盖角度研究机器人世界模型构建，指出准确的动力学预测需要覆盖多样物理交互，而探索数据的采集方式会直接影响模型能力。该方法将自主玩耍用于世界模型数据收集，并引入模仿机制组织探索，以缓解真实机器人采集交互数据的负担；目标并非单独训练某项任务策略，而是为世界模型提供更丰富的动态经验，支持后续策略改进与评估。

**为什么重要：** 以有组织的自主探索扩充物理交互覆盖，可减少真实机器人数据采集压力，并为世界模型评估和下游策略学习提供更全面的动态经验。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:55

## 10. [DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training](https://arxiv.org/abs/2612.29272v1)

DexLoop 是面向真实机器人策略后训练的异步边云学习系统，针对真实交互在时间、计算和人力上的高成本，将机器人端执行与云端学习解耦，使交互数据采集与策略更新能够异步推进。研究在单任务设置中开展评估，重点面向可部署策略的实际后训练流程，而非纯仿真基准；该系统旨在持续利用真实机器人经验，缩短执行与学习之间的等待。

**为什么重要：** 异步边云后训练可提高真实机器人与算力的利用率，为策略持续吸收实机经验、缩短迭代周期提供可部署的基础设施思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:58

## 11. [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191v1)

DualWM 试图统一两类世界模型：特征空间模型便于规划器将预测与目标图像比较，却不能生成视频；视频扩散模型虽能生成视频，但每次预测需要多步去噪，难以支撑大量候选动作评估。该研究以单个扩散网络同时承担特征空间预测与视频生成，使同一模型兼顾规划所需的快速比较和可视化生成能力，为减少机器人世界模型在规划与生成之间的重复建模提供方向。

**为什么重要：** 共享规划与视频生成模型可减少重复训练和多步预测开销，让世界模型同时服务候选动作评估与结果解释，提升机器人规划效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:21

## 12. [WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333v1)

WISP 探索视觉语言模型能否把任务知识直接转化为灵巧手控制器，而不必在每个控制步都被查询。该 Weight Space Programming 方法让 VLM 从零设计小型神经网络并写出权重；每次 rollout 中，网络依据关节和触觉反馈控制灵巧手，rollout 之间再由 VLM 检查并修改策略，从而分离高层任务理解与低层闭环执行，生成轻量专用操作控制器。

**为什么重要：** 将大模型任务理解固化为可迭代修改的轻量控制网络，有望减少运行时大模型调用，并探索关节与触觉反馈驱动的灵巧操作新范式。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:31

## 13. [物理 AI 可解释性实验室 World Mechanics 获 3000 万美元种子前融资](https://roboticsandautomationnews.com/2026/12/18/world-mechanics-raises-30-million-to-investigate-how-physical-ai-models-work/108952)

新成立的人工智能研究实验室 World Mechanics 获得3000万美元种子前融资，由 Andreessen Horowitz 领投，Radical Ventures、Toyota Ventures、Samsung Next 等参投，用于研究 AI 如何推理物理世界。团队将识别模型学到的概念、检查其在新情境中是否正确应用，并检查内部表征、追溯训练数据误差；实验曾发现行车记录仪视频模型似将雨刷运动理解为车辆横穿。实验室已有手术医疗和安全领域早期设计伙伴，计划开放研究方法与软件。

**为什么重要：** 物理 AI 的错误可能直接影响机器人、车辆和手术安全，可解释性工具有望发现常规测试遗漏的表征缺陷，但不能单独证明系统安全。

> 来源：Robotics & Automation News｜发布时间：2026-12-19 04:46

## 14. [Style3D 将数字面料物理仿真拓展至机器人柔性物体操作训练](https://roboticsandautomationnews.com/2026/12/18/from-digital-fabrics-to-robot-training-style3d-explores-the-physics-of-deformable-objects/108953)

杭州仿真技术公司 Style3D 将数字面料与可变形物体物理研究延伸至机器人训练，2026年推出 SynReal 平台；其数据库包含数十万种面料及软材料的物理参数，可测量密度、强度和摩擦等属性。公司参与开源 Newton 物理引擎并提供布料—刚体交互求解器，还探索以仿真扩充真实数据、合成触觉与力信息，首批面向零售物流中的柔性包装和饮料容器，已披露与 Galbot、Hyper3D、Ace Robotics 的商业项目。

**为什么重要：** 高保真柔性体仿真可为衣物和包装等难建模对象提供可复现训练环境，但其实际价值仍取决于物理真实性及向实机迁移的效果。

> 来源：Robotics & Automation News｜发布时间：2026-12-19 04:50

## 15. [GUMA Robots 推出融合工厂图纸与空间地图的机器人自主巡检软件](https://roboticsandautomationnews.com/2026/12/18/guma-robots-introduces-software-for-autonomous-industrial-robot-fleets/108954)

上海机器人系统企业 GUMA Robots 发布 GUMA Robots Studio，将 CAD 工厂图纸与机器人激光雷达地图结合，用于规划工业巡检路线并协同四足、人形机器人集群。平台基于 ROS 2，支持禁入区、减速区和充电站配置，适配 Unitree B2、B2-Ex、As2-W 等四足平台，可按硬件接入热成像、声学传感及仪表 OCR；应用包括工厂物流、变电站和阀门巡检，但公开可视化并非特定商业部署的独立验证。

**为什么重要：** 该软件把多形态机器人接入既有工厂图纸、地图和巡检流程，降低逐任务改造门槛，但规模化价值仍需兼容硬件与真实部署验证。

> 来源：Robotics & Automation News｜发布时间：2026-12-19 04:52

---

生成时间：2026-12-19T14:34:50+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
