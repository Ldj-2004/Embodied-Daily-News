# 具身智能日报｜2026-12-17

## 1. [Physical Intelligence发布新机器人“大脑”，OpenAI Skydive引发“ChatGPT时刻”讨论](https://news.google.com/rss/articles/CBMi2gFBVV95cUxNRkVPZVNBbklBa1JYN0lxSldjeG1FVmx2RjQ4c2FURFphUng0UjRXSFhDSXJrMkJ0MFE0OElDZDB1TG5KZ0ZueW1YRGJtUmc2WEljc0pwcW5OZ0MtR2N4RHk0UlNIRUlyRUl6SG1yUUZjOUJ3VjJVYU51Q2ZOZFk5elpZS095ZW9mZWlEM0w4REtaY3dDVGpNc2hvRzFJajhZc1NOOUJaRE1nRURyY1pibEpTemFmNzY5ZjZWXzg2UEhRZEFwX3Y1MHRyUDVGTDRKMUR2N082RVlfdw?oc=5)

《Fortune》报道，Physical Intelligence公布一款新的机器人“大脑”，报道同时提及OpenAI的Skydive，并把相关进展放入机器人领域是否迎来“ChatGPT时刻”的讨论。现有材料没有披露新系统的名称、模型架构、适配平台、实验任务或量化结果，也没有说明Skydive的具体技术形态，因此无法进一步确认两者关系及实际能力。可确定的信息仅限于新系统发布和行业讨论升温，不宜据此推断其已实现通用操作或规模部署。

**为什么重要：** 这一报道反映机器人基础模型正在获得更高行业关注，也提醒研究者将发布热度与可验证能力分开，避免在缺少任务、平台和对比数据时直接套用“ChatGPT时刻”的判断。

> 来源：Fortune｜发布时间：2026-12-16 23:00

## 2. [EtherWM: Large Video Models for Minute-Long Robot World Modeling](https://arxiv.org/abs/2612.26939v1)

EtherWM面向分钟级机器人世界建模，将33B参数的MiniMax-H3大型视频模型适配到需要持续动作跟随和交互一致性的场景。方法设置轻量Motion Tower，根据视觉历史与已执行轨迹预测潜在状态变化，通过显式转移预测和可学习的流校正，利用转移结果与H3干净视频估计之间的分歧改进预测。研究重点是缓解长时域生成中动作响应逐渐失真、交互一致性难以维持的问题。

**为什么重要：** 分钟级世界建模关系到机器人能否在更长任务中预测动作后果并保持交互一致，该路线也为大视频模型接入轻量运动预测与校正模块提供了研究思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 00:49

## 3. [WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models](https://arxiv.org/abs/2612.26898v1)

WAIM研究汇集不同机器人本体的操作经验，以减少在每个平台重复示教同一技能的需求，并考察动作表示如何影响跨机器人知识共享及预训练视频先验的利用。其World Action Image Models采用视频式世界动作模型框架，联合预测观测与动作，把世界建模、动作预测和图像表示放进同一学习过程。工作目标是扩展跨本体操作预训练，让已有操作经验更易复用到不同机器人平台。

**为什么重要：** 跨本体经验复用可降低逐平台采集示教和调参的成本，而联合观测与动作预测有助于检验视频先验能否真正转化为可执行的机器人操作知识。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 00:26

## 4. [SMASH让人形机器人仅凭机载摄像头完成乒乓球对打](https://spectrum.ieee.org/ping-pong-humanoid-robot)

香港大学与具身智能公司Kinetix研发的SMASH系统，让Unitree G1人形机器人仅依靠机载摄像头完成乒乓球对打，并可在户外等无动作捕捉场地的环境运行。头部双目相机以60Hz追踪来球，机载NVIDIA Jetson Orin完成定位与规划，感知到动作端到端延迟低于20毫秒；研究团队还采集职业选手20小时、400组动作样本训练策略。其相机方案成本低于2500美元，无需通常耗资数万美元的外部动捕设备。

**为什么重要：** 该演示把高速视觉、全身控制与低成本机载感知结合起来，为评估动态操作提供基准，也显示人形机器人摆脱专用场地、进入仓储和家庭等开放环境的可能。

> 来源：IEEE Spectrum Robotics｜发布时间：2026-12-16 23:00

## 5. [TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](https://arxiv.org/abs/2612.26920v1)

TrustIntervene针对真实机器人在人在环强化学习中频繁依赖人工干预的问题，研究由世界模型驱动的可认证干预。论文指出，现有干预智能体虽可重放示教或学习人的恢复经验，却通常以开环方式行动，难以在采取行动前判断后续风险。该工作把干预决策置于世界建模框架，通过预判后续状态形成干预保证，目标是同时改善真实机器人智能体强化训练的安全性与人工监督效率。

**为什么重要：** 把人工接管从经验式、开环反应推进到带未来状态预判和保证的决策，可减少危险试错与监督负担，为真实机器人强化学习的安全训练提供更明确接口。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 00:40

## 6. [ABB发布OmniCore RobotDriver，向物理AI开发者开放机器人接口](https://roboticsandautomationnews.com/2026/12/16/abb-launches-omnicore-robotdriver-for-physical-ai-developers/108826)

ABB Robotics于12月15日推出OmniCore RobotDriver软件库，为物理AI开发者提供原生C++、Python接口和官方ROS 2驱动，连接采用OmniCore控制器的工业与协作机器人。开发者可经Externally Guided Motion与Command接口实时传输机器人位置和命令，接入遥操作及AI推理工具，并记录高频反馈生成训练数据。ABB还表示，Python接口可支持把自然语言任务转换为机器人命令的AI智能体。

**为什么重要：** 统一编程接口、ROS 2驱动与高频数据回流，可缩短基础模型和工业硬件之间的集成链路，让研究者在保留工业运动控制能力的同时开展AI训练与验证。

> 来源：Robotics & Automation News｜发布时间：2026-12-17 07:35

## 7. [Generative Artificial Intelligence](https://arxiv.org/abs/2612.26960v1)

该文以哲学分析考察生成式人工智能，重点讨论语言模型及其变体。面对这类系统，作者既不采取未经审视的热情，也不作全盘否定，而是尝试建立更审慎的评价方式；现有摘要仅展示这一研究定位，未给出具体评价维度、论证结论、实验设置或与机器人系统的实证结果。因而可确认其贡献属于概念与规范层面的分析，不能将其解读为新的生成模型、训练方法或机器人性能提升。

**为什么重要：** 这项分析提醒具身智能研究者在引入语言模型及其变体时区分概念判断与实证证据，避免以盲目乐观或全面否定替代对能力边界和适用条件的审慎评估。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 00:59

## 8. [HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction](https://arxiv.org/abs/2612.27022v1)

HandLoop从RGB视频重建三维手部运动，面向把人类示范转化为机器人学习数据的需求。针对遮挡和深度歧义导致的手部位姿偏移，以及既有运动先验只能在视觉估计之后修复姿态的问题，该方法把视觉置于轨迹世界模型的闭环中，使模型能够重新检查图像并预测后续运动。其目标不是仅生成看似合理的手形，而是让手部运动知识与视觉证据共同参与重建。

**为什么重要：** 视觉闭环的手部重建有望提高遮挡场景中示范数据的时空一致性，为模仿学习、遥操作数据转化和精细操作提供更可靠的三维手部运动监督。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 01:35

## 9. [Physical Intelligence发布π1机器人基础模型，任务保持时长达到π0.7的10倍](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPbGcxNDY4akxYcVU0M2syRUxwSFpWNHhmckd2RFdkMVpPZ004eE5KM242VFVKX1c0bFR4UEdkNXBtSEJiUkllY2dRTjVOdVBMc0ctRFg4cUsyb2t5OGloVEdXVXB2RTd1MTd3UXRwZ0Q1UUg5RXVOSE4tVFR5X1F1WUNTYkdnWEVwa1p1VnNrcmlKNmZ0QkY4WngxOGlSWWMwNHhySzRPdjA?oc=5)

AI Weekly报道，Physical Intelligence发布π1机器人基础模型；报道标题给出的核心对比是，π1可保持任务的时间达到此前π0.7的10倍。现有材料未说明该指标对应单次连续执行、长时任务跨度还是其他测试口径，也未提供机器人类型、任务清单、成功率、模型结构和训练数据。因而π1相较π0.7的具体改进范围及10倍结果的可复现条件仍待完整论文或技术报告确认，不能扩展为所有任务均有同等提升。

**为什么重要：** 若该长时任务指标能在明确评测中得到验证，将直接关系机器人在多阶段操作中的持续执行能力；当前信息也凸显基础模型发布需要同步公开任务设置与对比口径。

> 来源：AI Weekly｜发布时间：2026-12-17 02:28

## 10. [Hyundai WIA与CarbonSix集成示范学习系统，推进工厂机器人技能训练](https://roboticsandautomationnews.com/2026/12/16/hyundai-wia-carbonsix-robot-learning/108769)

Hyundai WIA与机器人软件公司CarbonSix完成技术集成，将前者机器人平台接入后者SigmaKit学习系统，使机器人利用操作员示范和真实车间数据学习制造任务。双方在韩国义王的Hyundai WIA研究设施建立测试平台，用于验证、数据采集、训练和优化，面向零件形状或位置变化、换型频繁及依赖工人技能的场景。后续量产项目仍需客户演示、技术验证和商业可行性审查，目前尚未公布生产客户或量化部署规模。

**为什么重要：** 该合作把示范学习置于真实制造数据和工厂测试平台中验证，有助于检验机器人学习在频繁换型与工件变化下的稳定性，而不仅是算法演示效果。

> 来源：Robotics & Automation News｜发布时间：2026-12-17 05:47

## 11. [Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR](https://arxiv.org/abs/2612.27072v1)

论文关注利用长波红外（LWIR）视频实时跟踪高速运动无人机，指出这一能力对民用和军用应用都很重要。研究面向热红外视频中目标尺寸很小且运动迅速的场景，拟评估现有目标跟踪算法的实际表现；但当前摘要仅说明问题背景，并指出现有算法在此类目标上的行为尚不清楚，未提供数据集规模、无人机速度、对比方法、评价指标或实验结论。因此可确认其贡献方向是性能评估，而不能预先断定某种跟踪器已经满足实时性或复杂环境部署需求。

**为什么重要：** 该评估方向有助于揭示小型高速无人机在长波红外条件下的感知难点，为反无人机系统、低空监测及机载视觉选择跟踪算法和验证实时性能提供依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 01:58

## 12. [Act to See: Evolving Articulated Memory for Vision-Language Manipulation](https://arxiv.org/abs/2612.27082v1)

Act to See研究铰接物体操作中外观信息不足的问题：短暂交互虽能暴露部分运动学结构，后续规划仍需要持续保留并更新这些知识。该视觉语言模型引导框架把物体运动学、任务进度和交互结果组织为结构化、可演化的关节记忆，使机器人依据交互历史安排后续动作，而非只看当前图像。由此，主动探索与后续视觉语言操作规划被连接到同一记忆更新过程。

**为什么重要：** 可演化记忆为铰接物体的多步操作补充当前观测之外的信息，也为视觉语言模型决定何时主动探索、如何利用既往交互结果提供了结构化研究路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 02:03

## 13. [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226v1)

MOSAIC提出并评测“晚绑定操作”：机器人先收集经验，之后才获得具体任务指令，因此当前观测并不充分，历史经历中也只有与任务相关的部分真正有用。该基准针对既有记忆策略通常直接处理完整历史的做法，考察模型能否在事后到来的请求下筛选经历并完成操作。它为长期记忆、历史信息选择和任务条件化控制提供统一测试场景，突出把被动经历转化为按需操作能力的问题。

**为什么重要：** 晚绑定更贴近机器人在未知后续任务时持续积累经历的使用方式，该基准可检验记忆系统是否真正会检索和组织相关经验，而非仅保存更长的视频历史。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 02:59

## 14. [Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems](https://arxiv.org/abs/2612.27056v1)

Safety Handshakes面向决策跨越多个异构自治层级的智能体式具身系统，研究分层安全保证。论文指出，传统安全机制虽能提供物理层面的保证，却难覆盖隐式、依赖上下文且动态演化的危险；智能体式推理具有语义灵活性，又缺乏时间与物理保证。该工作以双向保证的“安全握手”衔接不同层级，尝试在语义判断和可执行安全约束之间建立明确接口。

**为什么重要：** 双向保证有望让高层语义推理与低层实时控制各自承担可检查的安全责任，为多模块机器人减少层级间假设不一致和安全约束断裂提供设计思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 01:50

## 15. [Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations](https://arxiv.org/abs/2612.27036v1)

该工作面向协作式双臂操作中的人机物理交互，提出不依赖力/力矩传感器的学习型自适应导纳控制框架。研究针对力传感器增加硬件成本、测量噪声较大，以及固定导纳参数难以适应负载和交互力变化的问题，通过学习调节柔顺行为，在无直接力反馈的条件下支持双臂协作操作。框架重点兼顾物理交互可靠性、对载荷变化的适应性以及硬件配置简化。

**为什么重要：** 无力传感器的自适应柔顺控制若能在真实系统中验证，可降低双臂协作平台的硬件与维护门槛，并为负载变化下安全的人机物理交互提供更灵活方案。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-17 01:42

---

生成时间：2026-12-17T15:27:14+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
