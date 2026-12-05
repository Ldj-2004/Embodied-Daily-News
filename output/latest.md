# 具身智能日报｜2026-12-05

## 1. [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159v1)

RoboMo面向人形机器人自主、稳定的全身运动控制，尝试打通运动生成与全身动力学之间的隔阂。其核心是以运动跟踪器引导可微世界模型，让生成过程不只关注动作外观，也能纳入动力学约束；研究针对现有系统过度依赖预规划轨迹或遥操作的问题。输入摘要未给出模型结构、实验平台及量化提升，因此可确认的是方法目标与技术路线，而非具体性能结论。

**为什么重要：** 该路线若成立，可把高层动作生成与底层动力学可行性衔接起来，为人形机器人减少预规划和遥操作依赖、实现自主全身控制提供研究路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:45

## 2. [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252v1)

该研究关注仿真模仿学习中的“教师强、学生弱”现象：教师由可读取物体真实状态与接触信息的特权代码生成示范，但训练出的机器人策略仍可能表现不佳。论文提出智能体式数据策展，让编码智能体参与训练数据与示范流程的改进，目标是把策略成功率提升至特权代码教师的水平。摘要片段未说明任务数量、策展规则或实验增幅，具体收益不能据此量化。

**为什么重要：** 它把机器人数据质量问题交给可执行的编码智能体处理，为降低特权教师与部署策略之间的性能差距提供了自动化数据治理路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:43

## 3. [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133v1)

S²Mem研究带记忆视觉—语言—动作模型在长时程机器人操作中的信息保留问题，指出执行过程中的决定性视觉线索往往转瞬即逝，构成其所述“双重稀疏性”的一方面。方法旨在从稀疏线索中提炼与决策相关的记忆，而非简单累积全部历史，让后续动作能够利用关键时刻的信息。现有摘要未展开另一类稀疏性、记忆结构和基准成绩，相关机制与效果仍需正文确认。

**为什么重要：** 长时程操作的难点不仅是记住更多画面，更是保留会改变决策的线索；该工作为VLA记忆压缩与关键事件利用提供了明确问题框架。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:35

## 4. [DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks](https://arxiv.org/abs/2612.06043v1)

DemoPrior提出一次性视频到动作的学习方案，训练视觉—语言—动作策略，使其仅凭一段示范视频模仿此前未见的操作任务。研究重点是把单段示范转化为可调用的任务先验，直接连接视频理解与动作生成，从而探索策略面对新任务时的快速泛化能力。摘要片段只提到现有方法依赖适应机制但未完整说明其缺陷，也未提供机器人类型、任务集和成功率。

**为什么重要：** 单段视频即可定义新任务的设想，有望降低机器人技能扩展的数据与适配成本，是评估VLA能否从预训练泛化走向快速任务迁移的重要方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 00:43

## 5. [WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning](https://arxiv.org/abs/2612.06185v1)

WAX面向跨本体机器人学习，希望让人类与多种机器人的操作经验共同服务于模型训练。研究指出，不同主体的动作空间和运动模式存在差异，使共享表征难以直接建立；为此，论文以世界—动作表征落地为核心，探索把经验中的环境信息与动作信息联系起来。摘要片段未说明具体编码器、训练数据来源或迁移实验，因此不能推断其支持的本体数量和性能提升。

**为什么重要：** 统一世界与动作表征有助于缓解跨本体数据难以复用的问题，为利用人类视频和异构机器人经验训练通用操作策略提供研究方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:10

## 6. [LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts](https://arxiv.org/abs/2612.06147v1)

LoopEngine研究通用机器人策略部署后的递归自我改进：系统会持续产生新的运行轨迹，但这些轨迹同时包含成功与失败，不能直接等同于高质量模仿数据。论文围绕如何利用这批混合部署数据展开，并考察仅模仿成功轨迹这一做法的局限，目标是把改进组织成可持续迭代的闭环。摘要片段尚未交代失败样本的使用方式、数据筛选机制和实验结果，因而只能确认其训练设定与目标。

**为什么重要：** 部署数据若能安全转化为后续训练信号，机器人策略就可在真实使用中持续修正短板，减少对反复人工采集示范的依赖。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:41

## 7. [SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning](https://arxiv.org/abs/2612.06090v1)

SageVLA-A2是一种具身基础模型，核心是采用统一的any-to-any自回归推理，并强调训练数据的组织方式会影响模型所学能力。它在同一个自回归视觉—语言骨干中建模长序列信息，研究目标包括零样本指令跟随，即不针对新指令单独训练也能理解并执行。摘要片段未列出输入输出的完整组合、数据配比、机器人任务和评测数字，具体零样本范围不宜扩大解释。

**为什么重要：** 把数据组织、统一推理与零样本指令执行放在同一骨干中，为减少具身模型任务专用适配、提升新指令泛化提供了系统设计视角。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 01:15

## 8. [DexNDF: Object-Aware Geometric Dexterous Hand Priors](https://arxiv.org/abs/2612.06306v1)

DexNDF面向稀疏示范下的灵巧操作先验学习，重点刻画随物体变化的机器人手构型空间。论文提出一种跨本体、物体感知的几何神经距离场，把手与物体之间的几何关系纳入先验表示，以便不同灵巧手能够利用物体相关信息。现有摘要未完整披露关节表示、距离场训练方式和迁移结果，因此不能补充其支持的具体手型、示范规模或性能数字。

**为什么重要：** 物体感知的几何先验有望降低稀疏示范下灵巧手构型学习难度，并为不同手型之间复用操作知识提供统一表示。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:59

## 9. [SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning](https://arxiv.org/abs/2612.06289v1)

SuGA关注机器人基础模型面向接触密集型操作的后训练，目标是用一个多任务策略覆盖多种技能，而非为每项任务维护专用模型。研究指出，简单汇总各任务数据可能损害精细操作能力，正向迁移也难以充分实现；为此，论文提出“外科式”梯度对齐，从优化层面处理多任务更新之间的关系。摘要片段未说明对齐判据、涉及任务或精度保持幅度，不能据此给出量化结论。

**为什么重要：** 多任务后训练若能在共享技能的同时保护精细操作，将有助于减少专用策略维护成本，推动接触丰富任务向统一机器人模型整合。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:55

## 10. [Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients](https://arxiv.org/abs/2612.06199v1)

Toccata研究如何规模化灵巧手—物体跟踪，并把人类手部与物体交互示范转化为机器人可执行的物理运动。论文指出，物理跟踪虽能增强示范的可执行性，但多数跟踪器依赖强化学习，计算需求会随数据增长；其技术路线转向利用物理仿真梯度，以降低扩展过程中的优化负担。摘要片段未提供跟踪对象数量、速度提升或迁移实验，具体规模化收益仍待正文验证。

**为什么重要：** 物理仿真梯度若能有效降低强化学习跟踪成本，将有利于把更多人类手物交互示范转化为灵巧操作训练数据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-04 02:17

## 11. [特斯拉2026股东大会推进智能驾驶落地，并明确人形机器人量产节点](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1BNXY5eklGYVcyU18ydHFkZW1YMmpmVEJIbjl0SGN4RWVyQ3FEUzFBT3ozeTdOc3NybUNsUk9FTGNyNXBLQ0hzdUhKSFFSaVJnMXozNFFDa202VVE2aXc?oc=5)

特斯拉在2026年股东大会上同时披露智能驾驶与人形机器人业务的推进安排，重点包括继续推动智能驾驶能力落地，以及为人形机器人明确量产节点。两项议题被放在同一产业化议程中，显示公司正把车辆智能化与机器人产品化并行推进。现有材料仅保留会议报道标题，未给出具体功能版本、量产日期、产能或交付目标，因此不能进一步确认这些计划的规模与节奏。

**为什么重要：** 量产节点与智能驾驶落地安排关系到特斯拉能否把AI研发转化为可交付产品，也为人形机器人供应链评估产业化进度提供观察窗口。

> 来源：太平洋汽车｜发布时间：2026-12-05 02:54

## 12. [马斯克称Optimus人形机器人量产的竞争对手在中国](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9JR1M0TmxNSkJXb0t4R2VDWXQ2VzFaMEVGSFdtSU1EZklCRUU0cWhJM2VpRGdmdDAtSnQ3dFZocDNZbzFIQk5xaVE5dmFZczdhWldTSWdoRjcwOEpKN3c?oc=5)

马斯克在谈到Optimus人形机器人时，将其量产竞争指向中国，核心判断是特斯拉在这一环节需要面对来自中国的对手。报道关注点并非单一原型或演示能力，而是人形机器人走向规模化生产后的产业竞争格局。现有材料没有列出被点名的中国企业、Optimus量产时间、成本或产能数据，也未提供马斯克完整讲话语境，具体比较范围仍需原始发言确认。

**为什么重要：** 这一表态凸显人形机器人竞争正从功能展示转向制造与量产能力，中国供应链和整机企业也因此成为全球产业格局的重要观察对象。

> 来源：汽车之家｜发布时间：2026-12-04 12:50

## 13. [路透：黄仁勋在华盛顿承压，英伟达在中国获得同情](https://news.google.com/rss/articles/CBMipwFBVV95cUxPdlVsLTVmbXJjU2NKYUtWc21MZndoYkxiLWM5MTB6ajIwQzZvWDZrc042bHQ5ZUNMak5hX1VDZFdIR3YzT1pEMlk4S2hKZmp2bko5ekVFUlB6bGNLdDY5WnZoZlFhMF9IVVhoUUJCYlBpM04yNzkwa0tmT3Rhc3RfbDFnaDN1YkpZLUdDUmswRlR2WGdoakRlcDBXamdGd1FFMmhFTVUyNA?oc=5)

路透社报道以英伟达首席执行官黄仁勋在华盛顿承压、却在中国获得同情的反差为线索，呈现其在中美不同政治与产业环境中的处境。报道主题涉及这家AI芯片公司的外部压力及中国方面的反应，而非某款机器人或芯片新品发布。现有材料只有标题，未说明华盛顿施压的具体议题、中国同情的表达方式、采访对象或黄仁勋回应，不能据此补充政策与商业结论。

**为什么重要：** 英伟达所处政策与舆论环境影响AI计算供给和生态合作，具身智能团队需关注训练算力、机器人边缘计算平台及供应链的潜在波动。

> 来源：Reuters｜发布时间：2026-12-04 22:01

## 14. [英特尔谈机器人计算布局：把合适的智能放在合适的位置](https://www.therobotreport.com/put-the-right-intelligence-in-the-right-place)

The Robot Report第273期播客邀请英特尔Physical AI与机器人总经理Nagesh Puppala，讨论如何将合适的智能部署在合适的位置。Puppala任职于客户端计算事业部，负责战略与执行；节目同时介绍英特尔开放、可扩展的机器人平台，将AI推理、感知和实时控制结合，目标是帮助开发者与企业从原型走向生产。其职业经历还包括领导英特尔媒体业务，并具备超过25年的工程、产品营销和平台建设经验。

**为什么重要：** 推理、感知与实时控制的协同关系到机器人延迟、成本和规模化部署，开放计算平台也有助于缩短具身智能从实验室原型到产业系统的转化路径。

> 来源：The Robot Report｜发布时间：2026-12-05 07:33

## 15. [Asylon获美国空军数百万美元合同，将Agility人形机器人用于飞机检查](https://news.google.com/rss/articles/CBMi6wFBVV95cUxQY2xWc2Q0clZPWGVzbXRhMGRsUGZPcHk3aEhEc2FIUzExVElIcDFUbHAtbjVTREUtTVUwM25pWVg2blR3bDBSc0tPMzJ0NjdKTk1ZLXk0bjFHekVSdkR3b2pRTXUtRVp2QUNqOGV6R1YyTGxDOE1EYzRIcE45cnAyc0JEcC1Hd2ZPLXgtenRrb2pwUm9wQ3gzck5sUUdYQXZMSG45TTI1aEhXbF8xcGtURTB2UktsOFZuY2c2Y0hGRHhCWjM5THhrbUpnZjlWQnFIdmVCcExORi1sU1BBOWpyV25wbXhzTWVuUXpF?oc=5)

Asylon Robotics获得美国空军一份数百万美元合同，计划把Agility Robotics的人形机器人引入飞机检查场景。该合作将人形平台与航空维护中的检查任务结合，合同性质显示项目已由单纯技术展示进入面向具体用户的应用推进阶段。现有材料未披露合同的精确金额、执行周期、机器人型号、检查项目或部署基地，也未说明是否已进入实地运行，因此不能把签约直接等同于规模化交付。

**为什么重要：** 飞机检查对移动、感知与操作可靠性要求较高，该合同为人形机器人进入高价值专业维护流程提供了真实需求牵引和验证场景。

> 来源：Agility Robotics｜发布时间：2026-12-04 05:46

---

生成时间：2026-12-05T17:19:19+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
