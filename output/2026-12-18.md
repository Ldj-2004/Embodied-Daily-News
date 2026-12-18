# 具身智能日报｜2026-12-18

## 1. [Boston Dynamics Atlas在现代美国工厂零件排序测试中达98%成功率，计划2028年部署产线](https://news.google.com/rss/articles/CBMidkFVX3lxTE1tYlBtZ1ZBb1RnS05GZ2tGNUxoUV9LSDFIdXJXbXFFdVVheTFGLXNDOXhwdEthZG8ycWQ2NHRDS0tPLW1ydFRDZGNCSHowQmt1TVhFNXBLX2tyVm5XSXl6TzdwQ3ZDQTNNbVlVY05jcWpka1NvZlE?oc=5)

BigGo Finance报道称，Boston Dynamics的Atlas已在现代汽车美国工厂开展零件排序作业，并取得98%的任务成功率；报道同时给出2028年部署生产线的目标。该进展将人形机器人的测试场景落到制造物料处理流程，但现有摘要未说明成功率对应的样本规模、测试持续时间、异常定义及人工接管情况，也未披露部署产线、数量和商业化条件，因此尚不能据此推断整线自主运行能力。

**为什么重要：** 零件排序测试把人形机器人评价推进到真实制造任务，2028年目标也为产线验证、可靠性考核与部署规划提供了观察节点。

> 来源：BigGo Finance｜发布时间：2026-12-17 08:25

## 2. [EgoCraft: A Recipe for Turning Human Experience into Robot Skills](https://arxiv.org/abs/2612.29351v1)

EgoCraft研究如何将大规模第一视角人类视频转化为机器人操作技能，以利用其中覆盖的多样交互与环境。由于这类视频缺少可靠动作标签，且在观察视角、末端执行器运动学上不同于机器人遥操作数据，论文围绕数据利用所需的系统设计展开，而非把人类视频直接视为可训练轨迹，核心目标是保留人类经验的规模优势，并为策略学习提供可用监督。

**为什么重要：** 该研究为利用海量第一视角视频训练操作策略提供了系统化思路，有望缓解机器人遥操作数据规模与多样性不足的问题。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:38

## 3. [波士顿动力Atlas在现代工厂测试中约每20分钟需要人工协助](https://news.google.com/rss/articles/CBMidEFVX3lxTE02aGdkVkowMkVISWJqdzNBcFdtamJyZjB3Tk1wOUVhVnQ1SG1uVndyZmo4eENjd1BRcWlUNXdvWVlxbEhQSFFSUm14QS02YTlUeDMwS1hWc3BpLVN3QVh6OGFKdGlwQjVqa3BKSXBNd1l6WlRx?oc=5)

International Business Times报道，Boston Dynamics的Atlas在现代汽车工厂测试期间，约每20分钟便需要一次人工协助。该阶段性观察把评价重点从单次演示成功率转向持续自主运行、异常恢复和产线节拍；现有摘要未说明测试任务、样本规模、统计周期及人工介入类型，也未给出不同工况下的差异，因此不能将这一频率直接等同于整线部署能力或所有任务下的稳定表现。

**为什么重要：** 持续运行中的介入频率直接影响人形机器人的产线可用性与人力成本，提示产业需同步评估异常恢复和长期稳定性。

> 来源：International Business Times｜发布时间：2026-12-17 21:46

## 4. [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037v1)

DirectAct针对世界动作模型与视觉语言动作模型中的flow-matching动作专家，研究跳过迭代去噪、直接预测整段动作块的可行性。方法采用确定性预测，并保留条件骨干与动作专家的既有架构，目标是在降低计算开销的同时维持控制性能；候选摘要未给出具体基准提升、实时频率或适用任务范围，因此其核心贡献是简化动作生成路径并进行系统检验，而非确认可普遍替代去噪方案。

**为什么重要：** 省去迭代去噪有望缩短动作推理链路并降低部署算力需求，为高频机器人控制和更大规模策略评估提供更高效的选择。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 00:11

## 5. [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342v1)

SwiftWAM面向高频闭环操作，探索从零训练的滚动多时域潜在世界—动作模型。论文指出，通用机器人代理覆盖面广但运行较慢，现有世界动作模型又常依赖数十亿参数的预训练视频或视觉语言骨干，在消费级GPU上产生较高推理延迟；该工作因此寻找更高效的模型形态，希望兼顾领域执行速度与实时控制需求，并减少对大型预训练骨干的依赖。

**为什么重要：** 该方向直指世界动作模型在普通硬件上的实时部署瓶颈，有助于降低机器人闭环控制的算力门槛、推理延迟与实验成本。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:34

## 6. [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441v1)

MEO-WM研究面向零样本机器人规划的多视角、高效率世界模型，服务于无需任务专项训练的操作规划。现有潜在世界模型规划常依赖单一相机视角，三维感知精度与抗遮挡能力受限；直接扩展到多视角虽可能提高规划准确性，却会显著增加计算成本。该工作将多视角信息与效率目标共同纳入模型设计，试图缓解感知增益与规划开销之间的矛盾。

**为什么重要：** 多视角感知与计算效率的协同设计，可为遮挡环境中的零样本规划提供更实用的世界模型路径，减少任务专项训练需求。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:59

## 7. [Flow Policy Optimization with Steerable Editing](https://arxiv.org/abs/2612.29330v1)

该论文研究利用在线强化学习优化flow policy，以缓解交互数据昂贵和多步动作生成带来的开销。作者提出带可引导编辑的优化思路：不仅让流分布倾向当前高价值动作，也保留并改造当前价值较低、但经编辑可进入高价值区域的样本，从而扩展可优化动作的来源。候选摘要未披露具体实验增益，重点在优化机制本身，以及动作生成与编辑如何协同。

**为什么重要：** 该机制为在线策略优化提供了更充分利用样本的思路，可能改善昂贵机器人交互中的探索效率与流策略训练成本。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:29

## 8. [WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333v1)

WISP探索让视觉语言模型把任务知识直接写成一个小型策略网络的权重，而非在每个控制步反复查询模型。该网络在单次rollout中依据关节与触觉反馈控制灵巧手，rollout之间再由视觉语言模型检查表现并迭代修正策略，形成权重空间编程流程；其目标是从零获得可部署的灵巧操作策略，并把高层任务知识与低层闭环控制分离。

**为什么重要：** 把视觉语言模型的任务知识压缩进轻量闭环策略，可减少控制过程中的大模型查询，为灵巧手实时部署提供新路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:31

## 9. [DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training](https://arxiv.org/abs/2612.29272v1)

DexLoop提出面向真实机器人后训练的异步边云学习系统，将机器人端执行与云端策略学习解耦，使现实交互和策略改进能够异步进行。论文关注从真实世界交互获得高性能、可部署策略时的时间、算力和人力成本，并给出单任务评估；候选摘要未列出完整结果，因此应将其视为学习基础设施与训练流程贡献，其扩展性和泛化主张仍需结合完整实验判断。

**为什么重要：** 异步边云流程可提高真实机器人数据采集与策略更新的并行度，为降低后训练成本和扩大部署规模提供基础设施思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:58

## 10. [What Your Policy Cannot See: Robot Data Curation via Observability Estimation](https://arxiv.org/abs/2612.29411v1)

FOCUS从信息论角度评估离线机器人示范数据的可观测性，即策略观察究竟包含多少与动作相关的信息。论文指出，即使示范最终成功，也可能遗漏决定动作所需的关键信息，而现有数据筛选较少显式处理这一质量维度；该框架将“示范是否成功”与“策略能否看见决策依据”区分开，为模仿学习数据整理提供依据，并补充仅按任务结果筛选数据的做法。

**为什么重要：** 以可观测性筛选示范有助于发现成功但信息不足的数据，提升模仿学习训练集质量，并减少策略失败后的盲目采集。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 02:56

## 11. [Imitative Autonomous Play for Robotic World Model Data Collection](https://arxiv.org/abs/2612.29261v1)

该工作研究用模仿式自主玩耍为机器人世界模型收集训练数据。世界模型可用于预测环境动态、改进策略和辅助评估，但其准确性依赖覆盖多样物理交互的数据；相比单纯依赖人工遥操作或缺乏目标的探索，论文把自主探索与模仿机制结合，面向更稳健的动态模型数据采集。候选摘要未提供最终覆盖率或精度提升数字，核心价值在数据采集机制。

**为什么重要：** 更自主且有引导的数据采集可减轻遥操作负担，并改善世界模型对多样物理交互的覆盖，为策略训练与评估打底。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:55

## 12. [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191v1)

DualWM尝试让同一个扩散网络同时承担特征空间世界模型与视频世界模型：前者生成可供规划器与目标图像比较的特征，后者负责视频生成。该设计既保留特征预测的规划用途，也针对视频扩散每次预测需要数十步去噪、难以支撑大量候选比较的矛盾提出统一方案；其核心贡献是结合规划表征与可视化生成，而非单纯提高视频画质。

**为什么重要：** 统一特征规划与视频生成可让世界模型兼顾候选评估和结果可视化，为降低扩散模型在机器人规划中的使用成本提供思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-18 01:21

## 13. [MISUMI高管：人形机器人灵巧手规模化面临制造考验，早期工业场景或先用可换夹爪](https://roboticsandautomationnews.com/2026/12/17/humanoid-robot-hands-face-a-manufacturing-test-as-production-scales/108841)

MISUMI Americas工程与制造解决方案高级副总裁Todd Taylor表示，灵巧手需在狭小空间内集成电机、齿轮、传感器和布线，单手可增加20个以上自由度，双手在关节、传感与布线复杂度上可媲美机器人其余部分。他认为触觉尚难在可用成本下复现，拇指活动范围也难以紧凑复制；早期固定工位更适合简易可更换夹爪，五指手则适合跨任务操作及使用为人设计的工具。

**为什么重要：** 该访谈从制造与维护视角划清了灵巧手和简易末端执行器的适用边界，为人形机器人量产及场景选择提供工程依据。

> 来源：Robotics & Automation News｜发布时间：2026-12-18 02:14

## 14. [Pneura开发柔性机械臂充电机器人Arc，可自动插拔家用电动车充电插头](https://roboticsandautomationnews.com/2026/12/17/pneura-develops-soft-robotic-arm-for-automatic-home-ev-charging/108888)

Pneura准备演示家用电动车充电机器人Arc，其柔性机械臂可自动插拔充电插头，并利用柔顺材料适应接触与车辆停放位置差异，初期计划支持特斯拉车型。系统结合多种感知方式、安全关键动作的本地控制和物理急停，用户可通过应用预约低价时段充电；Arc获评CES 2027创新奖车辆技术与先进出行类别荣誉产品，公司将在CES期间演示，售价与在线订购信息尚未公布。

**为什么重要：** 自动插拔把柔性机构、安全控制与家庭能源管理结合，展示了柔顺机器人在非精确停车条件下执行接触任务的落地路径。

> 来源：Robotics & Automation News｜发布时间：2026-12-18 06:37

## 15. [富士康就台湾英伟达芯片失窃报道配合警方调查](https://news.google.com/rss/articles/CBMixAFBVV95cUxOd1RtX1VUZjAzWEJkWXlILUp2RmNzSWFuTllvMVQwRU9FRzE3XzFLVlVWVjNHUWhKY1dDd05QMUdUWDVlOXpoeHpXZ2EzMUJPd1RDcUJDU0xkX3ZteXRjZi1ra2R5ak1icm1uZThtbHR2QkIxU2tPRXdadEFMeXBQVG04bFh1UGpGcUR0SDk3RzV6bGtDOElqVHdsZHpyb21UT083dHdESDdXaGktY3MtWU5qM2RyLUZDcFBsVXE4dzVXakFt?oc=5)

路透社报道，富士康在传出英伟达芯片于台湾遭窃后，正配合警方调查。现有候选摘要仅确认配合调查这一进展，未披露失窃芯片的型号、数量、价值、具体地点、发生时间，以及是否涉及生产或出货，也未提供嫌疑人、追回情况或运营影响等信息，因此事件规模、责任归属与供应链后果仍无法判断，宜视为仍在调查中的消息，尚不足以评估其对相关芯片供应的实际影响。

**为什么重要：** 高端芯片关系机器人计算平台供应，虽影响尚不明确，事件仍提示产业关注硬件资产安全、供应链风险管理与备份机制。

> 来源：Reuters｜发布时间：2026-12-17 19:49

---

生成时间：2026-12-18T14:51:00+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
