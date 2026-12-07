# 具身智能日报｜2026-12-07

## 1. [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941v1)

论文研究如何从部分可观测的真实环境中学习随机世界模型，指出现有方法常在像素空间或以重建为目标训练，容易使高层动态结构被感知细节掩盖。Denoising Predictive Coding 将表征学习与动力学建模端到端结合，通过去噪预测编码生成环境演化，使潜在表示直接面向可行动预测，而非只还原观测。该模型希望为后续策略学习与规划提供统一基础，把环境表征、未来预测和控制所需信息放在同一学习框架中。

**为什么重要：** 这项工作把世界模型的评价重心从像素重建转向可行动预测，有助于提升机器人在不完全观测下学习策略和规划时所需表征的质量。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:41

## 2. [A Simple World Action Model](https://arxiv.org/abs/2612.07966v1)

论文探讨世界动作模型能否以简洁结构完成下一动作块预测，并将研究范围限定在训练中已经见过的任务，重新审视下游视觉微调、未来想象与迭代动作去噪等常见组件。该方法以当前观测为条件，把视觉世界建模与动作预测直接衔接，避免继续叠加生成与控制模块。其核心是检验复杂机制是否确实为良好策略性能所必需，从而寻找最小而有效的模型组成，而非默认更复杂的设计必然更好。

**为什么重要：** 该研究为辨析世界动作模型中各组件的实际贡献提供参照，有助于减少不必要的生成与训练开销，并明确简洁策略设计的适用边界。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:55

## 3. [LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation](https://arxiv.org/abs/2612.07734v1)

LiteVA 面向任务已由上游调度器明确指定的工业工作站，认为通用视觉—语言—动作模型为开放语言接地和跨任务迁移扩展至数十亿参数，在这类封闭场景中会带来冗余。该策略以任务条件、视觉和本体感知观测为输入，直接映射为动作，参数量仅为9.54M。研究重点是构造紧凑的实时视觉—动作策略，为资源受限的工业控制器和任务边界清晰的机械臂操作提供轻量方案，不以开放式语言任务泛化为目标。

**为什么重要：** 在任务定义明确的工业操作中，紧凑策略有望降低控制器算力与部署负担，说明参数规模并非实时机器人落地的唯一优化方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 00:10

## 4. [TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation](https://arxiv.org/abs/2612.07906v1)

论文针对长时程操作中语义事件与动作块运行在不同时间尺度的问题：一个事件可能跨越多个动作块，而系统对近期命令的响应还会随交互状态和执行节奏变化。TempoLAM 采用事件引导框架，把稳定的事件内容表示与自适应时间对齐结合，既保持跨动作块的事件意图一致，又让控制能够响应执行速度变化。该设计意在避免长任务中的语义漂移，并减少固定时序假设造成的语义与控制不协调。

**为什么重要：** 稳定语义与可变执行节奏的解耦，有助于长时程机器人在多阶段任务中维持意图一致，降低误差和时序失配带来的控制冲突。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:10

## 5. [MorphMPC: Morphology-Aware Dexterity Transfer Across Embodiments via Differentiable Contact Model Predictive Control](https://arxiv.org/abs/2612.07741v1)

MorphMPC 研究如何将人类操作示范迁移到不同机器人本体，以减少逐平台采集机器人专用示范的成本，并直接处理接触几何与驱动方式差异带来的困难。框架把自适应接触分配和可微接触模型预测控制组成双层优化，将形态差异显式纳入迁移过程，而不是简单重放人手的运动轨迹。该方法面向跨灵巧手及不同执行器的接触丰富型操作，为示范、接触决策与本体的联合适配提供统一建模思路。

**为什么重要：** 把形态差异和接触分配纳入可微控制，可减少跨本体技能复用对专用示范的依赖，为灵巧操作向不同硬件迁移提供方法路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 00:14

## 6. [AOPSI: Assisted On-Policy Self-Improvement for World Action Models](https://arxiv.org/abs/2612.07980v1)

论文聚焦世界动作模型依赖昂贵且多样性有限的专家示范，以及闭环执行中的动作暴露偏差：预测动作一旦偏离专家动作，访问状态分布便会移出训练数据，继而损害后续预测。AOPSI 引入辅助式在线策略自我改进，让模型在自身执行所引发的状态分布上继续学习，同时保留辅助机制控制探索风险。其目标是缓解闭环误差累积，而非单纯增加离线示范数量，使自我改进过程受到辅助机制约束。

**为什么重要：** 该思路针对离线示范分布与真实闭环状态分布的错位，有助于提升世界动作模型持续执行时的稳健性，并探索更低成本的自我改进方式。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:59

## 7. [Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)

论文讨论仅由动作与视频数据训练世界模型，进而获得可交互且物理准确的模拟环境这一目标，并指出许多先进方法直接借用文生视频模型的现成 VAE 编码器，因而继承临时形成、难以解释或控制的潜在空间。Beyond Pixels 以状态中心信息为视频世界模型提供接地，尝试让潜在表示不只承载像素重建细节，也能反映更适合动作预测、状态理解和控制的环境结构，将视觉生成与机器人可用状态联系起来。

**为什么重要：** 以状态信息约束视频潜在空间，可推动世界模型从逼真的画面生成走向可解释、可控制的环境建模，更直接地服务机器人决策。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 01:17

## 8. [StereoViT: Stereo Vision Transformer for Robust Robot Manipulation](https://arxiv.org/abs/2612.07985v1)

论文指出，双目相机能以被动、低成本传感器为机器人提供度量几何，双目输入也已被证明可优于单目 RGB 改善操作策略，但机器人学习仍缺少广泛采用的双目特征骨干。现有领先双目模型依赖代价体、特征 warping 和迭代细化，几何需要经过多步处理才显现。StereoViT 因此探索面向机器人操作的立体视觉 Transformer，为策略提供更直接、统一的双目表征，把双目感知与操作学习放在同一骨干设计中。

**为什么重要：** 统一的双目表征有望降低几何信息进入操作策略的处理复杂度，为低成本深度感知和更稳健的空间操作提供可复用视觉基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:59

## 9. [Cléo: From Robot-Use To Robot-Dev Agents](https://arxiv.org/abs/2612.07934v1)

Cléo 区分依赖缓慢、审慎 System 2 推理的机器人使用智能体与新提出的机器人开发智能体，后者面向真实世界所需的高频响应，执行全栈机器人开发，并不要求任务专用人类示范。智能体负责搭建环境、在其中生成数据，再把开发流程延伸到可用控制系统。其核心不是让大模型逐步遥控每个动作，而是自动生成和训练能够实时运行的任务方案，将模型能力用于开发过程而非逐步在线控制。

**为什么重要：** 把大模型从实时动作遥控转向环境、数据和控制系统的自动开发，为兼顾高频执行与低示范依赖的机器人应用提供新的系统分工。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 02:34

## 10. [Belief-Based Geometric Policy Composition for Shared Autonomy](https://arxiv.org/abs/2612.07790v1)

BAGEL 面向共享自主中的意图推断与控制权分配问题，指出仅依赖目标估计选择辅助策略或决定自主权限，容易在操作者需要偏离预测运动时产生冲突辅助。该框架把对操作者意图的信念估计与几何策略组合结合，使自主帮助不再被单一目标预测锁死。其设计试图在直接人工控制和自主协助之间保持更连续的协调，适用于需要人机共同完成操作、且意图可能变化的任务。

**为什么重要：** 该框架把意图不确定性与控制权协调纳入同一过程，有助于减少共享自主中的对抗性辅助，提升人机共同操作的连续性与适应性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-05 00:47

## 11. [小鹏高阶通用人形机器人 IRON 计划2027年1月进入硬件量产阶段](https://news.google.com/rss/articles/CBMiTEFVX3lxTFA5dXpaNFVUVVRJQWhSY1pKT0NXLThmSVpDY2dVSktLb0pUc2JPUDgtSzJiYzczTUIyelNkR0t6VDVlSzN5c0FKNm0xdnE?oc=5)

小鹏披露高阶通用人形机器人 IRON 的量产时间表，预计于2027年1月进入硬件量产阶段，将产品推进从展示和研发验证进一步引向制造准备。该消息明确了硬件量产的时间目标，但公开摘要没有给出产能、良率、订单或客户交付数据。因此，目前可确认的是小鹏对 IRON 制造节点的规划，能否按期爬坡并形成稳定交付，仍需后续产线建设、生产进展与客户信息验证，不能等同于已经实现规模交付。

**为什么重要：** 明确量产节点将检验人形机器人从原型展示走向制造与交付的能力，也为观察小鹏软硬件协同和供应链准备提供时间坐标。

> 来源：凤凰网科技｜发布时间：2026-12-06 21:58

## 12. [三星考虑为人形机器人搭载全固态电池](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5pZ1RrcWRldFdqWFFyZVM1R2JrN0ZIc2lOaUY3LWtNRlB4Z3pTM01maDBKU25YLVJXUUN6aDVINHUxZWxnQTREVTlHUlNNeEtxMDRKZnJEc1RrMEps?oc=5)

韩民族日报报道，三星正在考虑为人形机器人搭载全固态电池，相关布局也使韩中下一代电池竞争延伸到机器人领域。若全固态路线进入机器人验证，将同时关联整机能源系统、结构设计与产品规划，而不只是单一电芯替换。不过，现有摘要仅披露拟采用方向，没有给出样机、量产时间或性能指标，因此目前仍属于产品规划与供应链信号，尚不能据此判断机器人续航、安全性或部署成本的实际改善幅度。

**为什么重要：** 下一代电池若进入人形机器人验证，将把能源系统纳入整机竞争，但其对续航、安全和量产的真实影响仍需样机与指标验证。

> 来源：韩民族日报｜发布时间：2026-12-07 16:51

## 13. [Physical AI 在美国建筑工地投入应用，报道称现场作业加快](https://news.google.com/rss/articles/CBMingFBVV95cUxPVWFHSUhqcnNLR0ZNX3h1LXNrX29aWjkySGdyN2VRZTZ2Mlc5TF9fSGRZWlpXa0hWSTk2S0pDY2xaZFVCTUFaOFNmYm1ycGk3WTZrNHlhX0RBNHJLYmxYUUdQWEZuZG9hSUF5QTVmS0FReGtLdnpHRE5aSUZQZmVNNGxPaWVLaHJxSm5ZcS1JenJXTVJYbHFMeHlUQ3NnZw?oc=5)

Seoul Economic Daily 的现场报道聚焦 Physical AI 在美国建筑工地的应用，称相关技术正在加快现场作业，显示智能技术开始进入真实施工流程。与单纯展示机器人动作不同，该线索关注技术在工地环境中的实际使用，但现有摘要未列出使用企业、机器人类型、具体工序、效率数据或客户名称。因此，目前只能确认报道涉及美国建筑工地应用，不能进一步确认部署规模、自动化程度，也不能量化其对施工效率和经济收益的贡献。

**为什么重要：** 建筑工地的非结构化环境可检验 Physical AI 的真实适应能力，但在缺少工序与效率数据时，其工程价值和规模化前景仍待核实。

> 来源：Seoul Economic Daily｜发布时间：2026-12-07 14:11

## 14. [2.05米全尺寸双足人形机器人“鸿鹄贰号”发布](https://news.google.com/rss/articles/CBMiTEFVX3lxTFA0UkktV1pFSEcwUGx3UVZDSnVyWGNaSllQREUxM3JReVAtakVnaFA1NEFnczNwQnk2VHVERFJNeXY4U3NjNVRyTEw5THA?oc=5)

“鸿鹄贰号”全尺寸双足人形机器人正式发布，报道给出的身高为2.05米，并称其为目前全球最高的全尺寸双足人形机器人。超大尺寸会对整机结构、驱动和平衡控制提出更高要求，但现有摘要没有披露自由度、负载、行走能力、研发主体或应用计划。当前最明确的信息仍是产品发布与尺寸纪录，尚不能仅凭身高判断其运动性能、操作能力或产业化成熟度，相关工程能力需要后续演示与参数验证。

**为什么重要：** 全尺寸双足平台放大结构、驱动与平衡控制挑战，其发布拓展了人形机器人形态探索，但实际能力仍取决于可验证的运动与操作表现。

> 来源：凤凰网科技｜发布时间：2026-12-07 10:07

## 15. [Agility Robotics CEO 将在 CES 2027 发表主题演讲，新一代 Digit 同场亮相](https://roboticsandautomationnews.com/2026/12/06/agility-robotics-ceo-peggy-johnson-to-keynote-ces-2027-as-robotics-takes-center-stage/108140)

Agility Robotics CEO Peggy Johnson 将于1月7日在 CES 2027 技术领袖晚宴发表主题演讲，讨论人形机器人商业化、劳动力融合及 Physical AI 对全球供应链的影响。公司还将展示继2026年首次参展后推出的最新一代 Digit 人形机器人。展会于1月6日至9日在拉斯维加斯举行，新增5万平方英尺机器人与零部件展区，并设12万平方英尺企业 AI 展区。

**为什么重要：** 头部人形机器人企业登上 CES 核心议程并展示新一代产品，反映机器人与 Physical AI 正加速进入制造、物流和供应链的产业讨论。

> 来源：Robotics & Automation News｜发布时间：2026-12-06 10:13

---

生成时间：2026-12-07T18:00:58+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
