# 具身智能日报｜2026-12-06

## 1. [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159v1)

RoboMo面向人形机器人从高层任务指令到自主、稳定全身控制的转化缺口，针对现有系统依赖预规划轨迹或遥操作的问题，提出条件驱动的运动生成与控制框架。该方法以运动跟踪器引导可微世界模型，将人体式运动生成与全身动力学联系起来，使策略能够预测动作的物理后果，再形成可执行动作。研究重点并非单纯生成自然姿态，而是让高层条件、跟踪目标与动力学约束协同，为复杂全身任务的自主控制提供可行路径。

**为什么重要：** 该框架把运动生成、物理预测与全身控制纳入同一闭环，有助于提升人形机器人复杂动作的可执行性，并减少对预规划轨迹和人工遥操作的依赖。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:45

## 2. [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133v1)

S²Mem研究记忆增强视觉—语言—动作模型在长时程操作中的“双重稀疏”：决定性视觉线索只在执行中短暂出现，而多数示范动作仅凭当前画面即可预测，常规动作微调因而削弱历史读取及动作对记忆的依赖。论文从稀疏线索中构建与决策相关的记忆，使模型不仅保存历史，还能在关键时刻调用真正影响动作的信息。该问题直接关联长任务中的状态恢复、因果依据保持和抗干扰能力，也为检验VLA是否实际使用记忆提供清晰切入点。

**为什么重要：** 这项工作将记忆研究从“是否存储历史”推进到“是否在决策时读取关键线索”，为长时程VLA的能力评估、状态恢复与抗干扰训练提供依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:35

## 3. [DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks](https://arxiv.org/abs/2612.06043v1)

DemoPrior提出由单段示范视频直接生成动作的VLA策略，目标是让机器人面对训练中未出现的操作任务时，仍能仅凭一次演示完成模仿。论文指出，已有方法或依赖训练任务及其变化范围内的适应机制，泛化受任务覆盖度限制，或只把测试时演示作为弱条件信号和轨迹提示。该研究将示范本身转化为更强的动作先验，重点考察视频理解、任务结构提取与动作生成能否形成闭环，为低样本、开放任务的机器人学习提供统一路径。

**为什么重要：** 若单段示范能有效约束动作生成，机器人对新任务的数据与再训练需求有望下降，并为开放场景中的快速技能迁移和少样本学习提供通用接口。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 00:43

## 4. [智元机器人进入西门子德国工厂，参与真实生产环境作业](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1Pem9ORUJlR0tzaExlSDEyOUxqd3BwWUxvck5RakN2M0x1U2hnZ1dia0tvLUNCa3ZtdzgtSWppaTZkX3NUMDVOZUY1Q3ZnMW5v?oc=5)

盖世汽车报道，智元机器人已进入西门子德国工厂参与实际作业，使中国具身智能产品进入海外大型制造企业的真实生产环境。与展会演示相比，工厂场景更强调任务稳定性、现场适配和持续运行能力，可作为观察人形机器人工业落地的直接案例；现有信息未披露具体机型、投放数量、承担工序及是否属于正式量产部署，部署规模与实际成效仍不宜外推。

**为什么重要：** 该案例把具身智能评价从展会演示推进到海外工厂现场，有助于观察机器人在任务稳定性、流程适配和持续运行方面的真实工业化门槛。

> 来源：盖世汽车｜发布时间：2026-12-06 09:39

## 5. [WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning](https://arxiv.org/abs/2612.06185v1)

WAX面向跨本体机器人学习，试图让人类与多种机器人的操作经验共同服务于共享模型，同时处理动作空间和运动模式不一致的问题。论文提出对“世界—动作”表示进行落地对齐，在建立可比较运动语义的同时保留本体差异，避免把不同执行器的动作简单视为同一标签。该方向关系到异构数据能否真正合并训练，也影响跨机器人迁移时共享知识与本体特定控制之间的边界，是多本体操作基础模型需要解决的表示学习问题。

**为什么重要：** 统一而保留差异的世界—动作表示，可提高人类及异构机器人数据的复用价值，为跨本体预训练、技能迁移和共享操作基础模型奠定表示基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:10

## 6. [LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts](https://arxiv.org/abs/2612.06147v1)

LoopEngine关注通用机器人策略部署后持续产生的混合成败轨迹，研究如何利用这些真实滚动数据递归改进策略。只模仿成功轨迹收益有限，因为它们多重复模型已经掌握的行为；失败轨迹虽能暴露能力缺口，直接训练又可能引入错误动作。论文围绕这一矛盾构建部署数据驱动的自我改进流程，将数据筛选、学习与再次部署连成循环，使评估后的真实运行成为持续学习信号，而非依赖一次性离线示范集。

**为什么重要：** 该方法把部署现场转化为持续数据来源，有助于通用机器人策略围绕真实失败补齐能力缺口，并为长期运行中的数据筛选和递归自我改进提供框架。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:41

## 7. [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252v1)

论文研究仿真模仿学习中的“教师—学生差距”：读取真实物体状态和接触信息的特权代码能够生成示范，但从这些数据训练出的机器人策略常明显弱于教师。作者引入编码智能体进行数据策展，让智能体围绕失败原因和训练需求改造数据生成过程，而不是单纯扩大示范数量，并探索将策略成功率推近特权代码的可行性。该思路把自动编程、失败诊断和数据闭环结合起来，为缩小教师与学生策略之间的性能差距提供新的自动化路径。

**为什么重要：** 以编码智能体诊断并改造示范数据，可减少依赖人工反复调参和盲目扩量的仿真训练流程，为低成本提升模仿策略成功率提供数据工程思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:43

## 8. [Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients](https://arxiv.org/abs/2612.06199v1)

Toccata研究如何把人类手物交互示范扩展为可执行的灵巧机器人数据，传统物理跟踪多依赖强化学习，计算量随数据增长，而接触处的精确仿真梯度又容易消失或爆炸，限制大规模训练。论文提出通过世界模型梯度学习通用灵巧手物跟踪策略，在保持物理可执行性的同时提高跟踪训练的可扩展性。该工作连接人类示范、接触动力学与跨规模数据学习，可为灵巧操作策略提供更稳定的动作先验和训练来源。

**为什么重要：** 可扩展的物理跟踪有望降低人类手物示范转化为机器人训练数据的成本，并为接触丰富的灵巧操作提供更稳定、可执行的动作监督。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:17

## 9. [SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning](https://arxiv.org/abs/2612.06289v1)

SuGA针对接触丰富操作的多任务后训练：机器人基础模型若直接混合各任务数据，精密技能可能退化，任务间正向迁移也难以兑现。作者分析跨任务梯度在后训练中的相互作用，发现迁移方向会随动作去噪噪声水平改变，说明冲突并非静态、单一层面的现象。基于此提出“外科式”梯度对齐，以更细粒度地处理有益与有害更新，为单一多任务策略的能力保持、接触技能迁移和训练稳定性提供新的优化视角。

**为什么重要：** 揭示去噪噪声水平与跨任务迁移的关系，可帮助多任务后训练减少精密操作能力退化，并为统一机器人策略保留和迁移接触技能提供优化依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:55

## 10. [SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning](https://arxiv.org/abs/2612.06090v1)

SageVLA-A2以统一的任意到任意自回归推理组织具身基础模型，强调数据组织方式对零样本指令跟随的影响。模型在同一自回归视觉语言骨干中，用共享词元空间表示长视觉历史、多模态具身推理和离散动作，再配轻量级流匹配解码器实现低延迟控制。其设计试图减少感知、推理与动作模块割裂，让长时观察和推理结果直接服务于动作生成，是VLA统一架构与实时执行结合的一次系统探索。

**为什么重要：** 共享词元空间与轻量动作解码把长时感知、具身推理和实时控制连成一体，为提升VLA零样本指令跟随及降低执行延迟提供架构参考。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:15

## 11. [DexNDF: Object-Aware Geometric Dexterous Hand Priors](https://arxiv.org/abs/2612.06306v1)

DexNDF面向稀疏示范下的灵巧操作先验学习，核心是建立随物体变化的机器人手构型空间表示。论文提出跨本体、物体感知的几何神经距离场，并以TorusHand在圆的乘积空间上表示转动关节；再结合本体特定嵌入、物体感知抓取池化和负采样学习共享结构。相比只拟合少量成功手势，该表示试图刻画可行构型的几何关系，为不同手型之间的抓取迁移、构型搜索与后续策略学习提供连续先验。

**为什么重要：** 连续、物体感知的手部构型先验可缓解稀疏成功示范的覆盖不足，为异构灵巧手的抓取搜索、跨本体迁移和后续策略学习提供统一几何基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:59

## 12. [中山大学开源多智能体具身智能后训练成果](https://news.google.com/rss/articles/CBMijAFBVV95cUxNRmJ2ZG5BNEpVbW5VV1VQMVRPT0JZQ3cyMWRPaUhpZTVQQzUxYWRRemdkRl9aeGdPUUxxczBYUHdQbWl2VlcwWHlZaVpaM0c0ZS0wSHVKaXNObmloNVlLYkc1b0tjQ3Y2bmhCeTN2OFZ0NlN4UFV1TXhQdVNyVENiSWtQc05FUmdRTDliNA?oc=5)

搜狐报道，中山大学开源一项面向多智能体具身智能的后训练成果，将研究重点从单次预训练或单智能体能力扩展到多智能体策略的后续优化。对于需要协同感知、任务分配与交互决策的机器人系统，开源后训练工具有助于降低复现、比较和进一步开发的门槛。候选信息尚未列出项目名称、代码地址、模型规模和基准结果，因此相关“世界首个”等表述只能视为报道方说法，尚不足以判断其技术领先幅度和实际性能。

**为什么重要：** 多智能体后训练工具若可复现，将为机器人协同感知、任务分配和交互决策提供共同实验基础，也有助于统一比较不同优化方法的实际收益。

> 来源：Sohu｜发布时间：2026-12-06 08:19

## 13. [Embotech总结宝马四座工厂百万次自动车辆转运经验，系统可用率超99.5%](https://roboticsandautomationnews.com/2026/12/06/embotech-reveals-lessons-learned-from-one-million-automated-vehicle-movements-at-bmw-factories/108124)

Embotech披露，其技术已在宝马集团四座工厂完成逾100万次自动车辆转运，进入系列生产运营超过两年半，日均处理约3500次车辆移动，系统可用率超过99.5%。为支撑高频运行，公司建立自动监控、错误分类与恢复系统，持续检查基础设施激光雷达并自动重新标定，软件更新也先经仿真和小范围生产车辆测试。首个50万次耗时15个月，第二个50万次仅用7个月，下一步拟扩展至宝马美国斯帕坦堡工厂。

**为什么重要：** 百万次、跨工厂且高可用率的长期运行数据，展示了自主移动系统从演示走向生产的工程门槛，也为机器人可靠性、运维和软件迭代提供参照。

> 来源：Robotics & Automation News｜发布时间：2026-12-06 09:35

## 14. [Agility Robotics CEO将亮相CES 2027，新一代Digit人形机器人同场展示](https://roboticsandautomationnews.com/2026/12/06/agility-robotics-ceo-peggy-johnson-to-keynote-ces-2027-as-robotics-takes-center-stage/108140)

Agility Robotics首席执行官Peggy Johnson将于2027年1月7日在CES 2027技术领袖晚宴发表演讲，讨论人形机器人商业化、劳动力融合及物理AI对全球供应链的影响。公司还将展示最新一代Digit人形机器人，该系列此前于CES 2026亮相。展会于1月6日至9日在拉斯维加斯举行，新增5万平方英尺机器人及零部件展区，并新设由Boston Dynamics、NVIDIA和西门子等参与的机器人工作组。

**为什么重要：** 人形机器人企业进入CES核心议程并扩大专属展示空间，反映产业关注点正转向商业化、用工协同和供应链落地，也利于跨企业技术与安全讨论。

> 来源：Robotics & Automation News｜发布时间：2026-12-06 10:13

## 15. [Generative Bionics CEO：人形机器人任务能力不等于与人共处安全](https://roboticsandautomationnews.com/2026/12/06/interview-with-generative-bionics-ceo-a-machine-that-is-clever-on-average-is-not-the-same-as-a-machine-that-is-safe-in-the-worst-case/108147)

Generative Bionics首席执行官Daniele Pucci强调，人形机器人任务能力不等于与人共处的安全性；现阶段只能在受控、有监督的场景逐步提升自主性，跨工作场所的无围栏运行尚未得到验证。其Gene.01平台结合分布式触觉皮肤与独立安全关键控制系统，可检测力、压力、接触和温度；公司计划2027年第一季度与Fincantieri在运营船厂测试，商业发布预计为2028至2030年。与此同时，2026年人形机器人出货量预计超过5万台，针对性国际安全标准却仍在制定。

**为什么重要：** 这一观点把评价重点从平均任务成功率扩展到罕见失效和紧急断电等最坏情况，为共域作业人形机器人的触觉感知、独立控制和安全验证提出要求。

> 来源：Robotics & Automation News｜发布时间：2026-12-06 10:50

---

生成时间：2026-12-06T17:00:22+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
