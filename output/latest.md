# 具身智能日报｜2026-12-02

## 1. [RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation](https://arxiv.org/abs/2611.41658v1)

RAPID面向真实世界人形机器人操作，提出架构无关的后训练方法，适配预训练视觉—语言—动作模型、世界动作模型和智能体式策略等不同路线。研究立足人形机器人将足式移动与双臂灵巧操作相结合的特点，服务家庭与工业环境中的通用部署需求，重点是在既有策略上继续训练和改进，减少为不同模型架构分别设计适配流程的需要，让后训练能够跨策略类型复用。

**为什么重要：** 架构无关的后训练若可复用，将降低不同人形策略适配真实任务的成本，并为移动能力与双臂操作的协同改进提供统一入口。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:13

## 2. [LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)

LoopCA研究联合具身4D世界建模，通过预测未来外观与三维几何，刻画动作和相机变化如何共同重塑机器人观察到的世界，并将这类模型作为策略训练的学习型模拟器。方法引入循环计算，同时对齐相机与动作控制，把视角变化纳入动作条件下的未来预测，而非只生成下一帧画面；这一设计面向具身智能对行动后果的预判，让策略训练所用模拟信息同时包含视觉变化与空间结构。

**为什么重要：** 联合预测外观、三维几何与相机运动，可为策略训练提供更一致的可控模拟环境，减少视觉想象与真实空间状态相互脱节的问题。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 02:59

## 3. [Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections](https://arxiv.org/abs/2611.41730v1)

该研究考察公开VLA检查点跨机器人迁移时的夹爪敏感性：即使任务保持不变，仅更换夹爪也可能降低操作成功率。团队在LIBERO仿真中测试五种VLA策略的公开检查点，分别改变夹爪外观及其物理属性，以识别不同策略特有的失败模式，并研究无需训练的修正方法；工作由此把机器人间迁移问题细化到执行末端差异，而不是只用整体成功率判断模型是否能够直接复用。

**为什么重要：** 揭示夹爪外观与物理差异引发的策略特定失效，可为公开VLA模型跨机器人部署提供低成本诊断依据和免训练修复思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:45

## 4. [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697v1)

WB-RSI面向人形机器人全身操作，研究递归式自我改进，使机器人能够从自身经验持续提升，而不必等待离线重训练。方法结合世界模型规划与主动感知，强调积累并复用经过验证的经验：规划用于评估后续行动，主动感知用于补充决策所需信息，再将可靠经验回流到后续操作中，形成面向全身操控的自我改进闭环，服务于机器人在实际部署过程中的长期能力积累。

**为什么重要：** 把经验验证、世界模型规划和主动感知连成闭环，为人形机器人长期自主改进提供比周期性离线重训练更灵活的技术路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:32

## 5. [RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience](https://arxiv.org/abs/2611.41672v1)

RAAG针对VLA策略仅依据当前观测生成动作、在分布偏移下容易失效的问题，提出无需训练的检索增强动作生成方法。该方案从成功经验中检索可复用信息，并以夹爪与物体的几何关系引导动作生成，为当前决策补充有关未来交互结果的参照；与只依赖即时视觉输入的方式相比，它把成功操作中的空间关系转化为动作依据，在不开展额外训练的情况下利用既有经验改善决策。

**为什么重要：** 免训练检索与几何引导为VLA快速适配分布变化提供轻量方案，也让成功经验能以更明确的空间约束参与动作决策。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:19

## 6. [MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation](https://arxiv.org/abs/2611.41642v1)

MIKASA-Robo-MMM面向移动操作中的记忆评估，关注家庭机器人在不同工作区域之间移动时，能否利用在一处看到的旧信息决定另一处的后续行动。针对许多VLA策略只使用当前观测、记忆增强VLA评估仍不充分的问题，该工作将跨位置的信息保持与调用纳入移动操作测试，把考察重点从单帧反应扩展到结合历史观察完成决策，更贴近家庭任务中边看、边移动、边记住环境状态的需求。

**为什么重要：** 专门衡量跨位置、跨观测的记忆使用，可补足只看当前画面的VLA评测盲区，推动家庭机器人维持连续的任务上下文。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:05

## 7. [Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals](https://arxiv.org/abs/2611.41679v1)

该研究针对VLA策略多面向准静态场景、目标物体一旦运动性能便明显下降的问题，提出利用运动学残差适配移动物体操作。工作指出，同一抓取在不同物体速度下需要由不同动作块实现，因此将速度相关的变化用于调整策略输出，而不是完全依赖标准微调重新学习；这种设计把动态目标带来的动作差异显式纳入适配过程，面向运动物体抓取等需要随速度调整执行轨迹的任务。

**为什么重要：** 将物体速度引起的动作变化拆成运动学残差，为动态抓取提供更有针对性的适配路径，降低通用策略直接迁移到运动场景的困难。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:24

## 8. [SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models](https://arxiv.org/abs/2611.41634v1)

SkilledVLA探索将经典机器人技能整合进视觉—语言—动作模型，在保留VLA统一架构的同时引入已有技能能力。研究基于VLA能够学习多类任务、泛化到新场景和新指令且无需完全依赖人工设计控制流程的优势，尝试让通用策略与经典技能协同，而非只依赖端到端动作生成；其目标是把两类机器人开发路线接到同一操作框架中，为需要复用成熟技能的任务提供新的组合方式。

**为什么重要：** 经典技能与通用VLA结合，有望在保留语言和场景泛化能力的同时复用成熟控制经验，为机器人系统的工程可靠性提供补充。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:01

## 9. [Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846v1)

Harness²关注VLM机器人智能体在精细操作上的短板：这类智能体虽已在通用操作基准中取得领先表现，面对成功依赖毫米级对准和稳定接触的任务仍会失败。工作提出利用VLM Harness构建机器人Harness，将模型能力组织为面向精细操作的支撑框架，并延续通过重写此类框架改进智能体的思路，把优化重点落到精细对齐与接触稳定性，而非只提升宏观任务指令的完成能力。

**为什么重要：** 把VLM智能体的改进焦点落到毫米级对准与稳定接触，可推动通用操作模型进入装配等更依赖精密控制和可靠接触的任务。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 02:39

## 10. [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)

Navigation Code World Model面向具身导航，将语义路径规划与视觉渲染解耦，用代码世界模型承载到达语义目标所需的空间推理。研究指出，导航世界模型需要模拟未来观测以支持规划，而现有视频世界模型常在像素或潜空间中把空间状态与视觉外观耦合；该方法把可规划的路径信息与画面生成分开处理，使规划不必完全依赖视频外观预测，为目标导向导航提供职责更清晰的世界模拟结构。

**为什么重要：** 分离路径推理与画面生成，有助于减少外观变化对空间规划的干扰，让导航世界模型更直接地服务语义目标决策与行动评估。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-01 01:44

## 11. [腾讯混元研究人员Tan Xu加入智元机器人，带领百人团队研发具身智能模型](https://news.google.com/rss/articles/CBMidkFVX3lxTE5KZHR6ZHRLQ3JFLThpTThpamFOd05fVUdqLVBQVmYxenB5aXQzdldRS1N3bnpSMDB5em5uUHpDNTJpVk5XRnROMW4wSHR4ZjllVnJMTU9FOEwyTDRUYWZ1dUpyMC12YWlscUtnSl9oOHdvcmlEeVE?oc=5)

据BigGo Finance报道，腾讯混元研究人员Tan Xu已加入智元机器人，将带领一支100人的团队开发具身智能模型。现有信息披露了其任职去向、团队规模与研发方向，但未给出具体模型架构、产品落地时间表或性能指标；这次人事变动将大模型研发背景与机器人企业的具身模型建设直接联系起来，后续仍需通过团队成果判断其对整机能力的影响。

**为什么重要：** 大模型研究人员带领百人团队研发具身模型，反映机器人企业正加大基础模型与人才投入，但实际技术收益仍待后续成果验证。

> 来源：BigGo Finance｜发布时间：2026-12-01 08:56

## 12. [NVIDIA携手ARPA-H推进医疗机器人，以仿真工具链支持自主专科介入](https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research)

NVIDIA在GTC华盛顿宣布与美国卫生高级研究计划局ARPA-H合作，支持其自主干预与机器人计划，团队可使用Isaac for Healthcare在实体试验前训练和测试机器人，并借助Newton物理引擎及Isaac Lab开展GPU加速仿真和大规模强化学习。公告以卒中取栓说明应用紧迫性：半数美国人距具备该手术能力的医院超过一小时，治疗每延迟10分钟约增加1万美元医疗成本，合作目标是让机器人把专科介入带到更接近患者的位置。

**为什么重要：** 该合作把医疗机器人策略训练、物理仿真与临床前测试串成工具链，有助于降低高风险自主介入系统的开发和验证门槛。

> 来源：NVIDIA Blog｜发布时间：2026-12-01 18:00

## 13. [特斯拉考虑收购EMAG，以扩大人形机器人生产规模](https://news.google.com/rss/articles/CBMingFBVV95cUxNS1lfM2k5NnZGcGtLXzNfRkVHcmdjTzZRNFVxa2ZLR1gySUxTMVdfUHQ5RXdsY0g1YjY2QUFqaDVJU0dGbDhnSEYxZ05DN1JZaWZIMGQ1b0tUcEdva3BXU09Nb1VYN0lMaGJZMlJiVHhmWDhDNlBiTXdjcjZhcWZPcjl0UlhWeXFySlZVemVoYjBaaHNfUHhLdmYyWkZMQQ?oc=5)

据DIGITIMES报道，特斯拉正考虑收购EMAG，以扩大人形机器人生产规模。现有信息将这项潜在交易与其人形机器人制造能力扩张相连，但未披露交易金额、谈判进度或拟收购的具体业务范围，也未说明相关产能将用于哪些产品和产线；因此目前只能确认收购意向及其量产扩产目的，不能将其视为已经完成交易或已经形成新增产能。

**为什么重要：** 若交易继续推进，外部制造能力可能补强人形机器人量产环节，但现阶段仍需严格区分收购意向、交易完成与实际产能落地。

> 来源：digitimes｜发布时间：2026-12-01 11:12

## 14. [MassRobotics、AWS与NVIDIA招募物理AI初创企业，支持机器人开发商业化](https://news.google.com/rss/articles/CBMijAFBVV95cUxOLV8tek1QeDhNWkxwY3VaZGd6NEE4bC01WENsQVlKdGpoNTBLVVYxVXVjZ21pbWNyb19Oekh3aXdtY3cxLWx4U3dZeGdORG02VnQxY0U1cldOY2tlNmZ3bTJKN05rS0psT2szOU96V0o1bjJJa2xIX1lHeWYzZ1NxeUNyeGpaaGx3MFZWOQ?oc=5)

MassRobotics、AWS与NVIDIA正在招募物理AI初创企业，面向开发能够理解、推理、学习并与物理世界交互的机器人系统的团队。该Physical AI Fellowship以工程支持和专家辅导帮助创业公司加快开发与商业化，并提供云计算资源及机器人生态连接；其技术关注包括基础模型开发、仿真和边缘部署，重点不是完成单次演示，而是推动机器人从成功试点进入持续使用和规模部署。

**为什么重要：** 三方资源协同可降低初创团队在算力、仿真与部署上的试错成本，加快物理AI成果转化为可持续运营的机器人产品。

> 来源：The Robot Report｜发布时间：2026-12-01 06:26

## 15. [MassRobotics联合AWS与NVIDIA启动第三期物理AI Fellowship招募，最高提供20万美元云额度](https://www.therobotreport.com/massrobotics-aws-nvidia-seeking-physical-ai-startups)

MassRobotics联合AWS与NVIDIA Inception开放第三期Physical AI Fellowship申请，虚拟项目将于2027年4月5日至6月8日运行，申请截至2027年1月29日。入选团队可获AWS工程指导、NVIDIA专家一对一辅导及最高20万美元AWS额度，并有机会在2027年6月波士顿Robotics Summit & Expo展示；项目自2025年启动以来已支持近20家企业，围绕基础模型、仿真和边缘部署等定制工程问题提供协助。

**为什么重要：** 该计划把云端算力、机器人软件和工程导师集中提供给初创团队，直接针对物理AI从试点走向日常机队部署的商业化瓶颈。

> 来源：The Robot Report｜发布时间：2026-12-01 05:27

---

生成时间：2026-12-02T01:35:31+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
