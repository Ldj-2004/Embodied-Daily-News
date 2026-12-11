# 具身智能日报｜2026-12-12

## 1. [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206v1)

该论文面向语言引导的无人机导航，研究如何把自然语言指令、三维运动及其造成的视觉变化联系起来。作者指出，视觉语言动作模型与世界动作模型往往将空间结构隐含在内部表示中，因而提出面向细粒度无人机导航的几何预测型VLA，尝试让视角变化与动作决策建立更明确的几何关联。

**为什么重要：** 把几何预测引入无人机VLA，有助于补足语言指令、视角变化与三维运动之间的空间联系，为精细导航提供新的建模思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:59

## 2. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)

该论文关注视觉语言动作策略推理延迟过高、难以支撑实时机器人控制的问题。现有异步动作分块方法可将VLA推理与机器人执行重叠，但每个新动作块仍依据开始规划时的状态生成，执行期间的环境变化难以及时反映；研究据此探索利用世界模型的前瞻能力改善实时VLA控制。

**为什么重要：** 该研究直击大模型推理与机器人连续执行之间的时序矛盾，为降低状态陈旧对控制的影响、推动VLA实时部署提供方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:13

## 3. [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024v1)

该论文研究如何在保持机器人操作任务性能的同时提升VLA模型的安全性。作者指出，现有运行时安全过滤器通常通过几何约束限制行为，安全能力与任务策略相互分离；DoS-VLA因此采用蒸馏思路，将经过优化的安全策略融入视觉语言动作模型，使安全决策成为模型能力的一部分。

**为什么重要：** 将优化后的安全策略蒸馏进VLA，可减少安全完全依赖外部过滤器的局限，为兼顾操作成功率与约束遵循提供新路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:15

## 4. [Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations](https://arxiv.org/abs/2612.17334v1)

该论文面向灵巧手数据采集，关注运动捕捉手套和DexUMI式外骨骼提供的运动学示范。此类数据比机器人遥操作示范更易、更快收集，却只记录可观察到的手部运动，没有直接给出机器人应执行的动作；研究因此探索生成式动作合成，从运动学示范中推断可用于机器人的动作。

**为什么重要：** 若能把低成本手部运动记录转化为机器人动作，将拓宽灵巧操作数据来源，降低遥操作采集负担并加快技能学习。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 5. [Weight Space Misfolding](https://arxiv.org/abs/2612.17230v1)

该论文讨论通过直接修改神经网络权重来改变模型知识、行为与对齐的权重空间编辑。研究进一步聚焦由模型介导的权重空间操纵，即权重空间编程或权重内注入，并以“Weight Space Misfolding”概括相关现象，审视这类直接改写参数的机制及其可能带来的问题。

**为什么重要：** 权重级编辑关系模型行为与对齐的可控性，辨析其异常机制可为具身基础模型的安全更新和可靠部署提供警示。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:13

## 6. [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172v1)

该论文提出PyRUA-Coder 1.0，目标是构建兼顾实时执行与开放世界泛化的机器人使用智能体。作者认为，这两项要求看似相互竞争，而显式推理的必要性与文本式动作表示存在内在联系；研究从这一观察出发，重新思考动作表达和推理方式，以缓解开放环境任务中的执行速度压力。

**为什么重要：** 该工作把实时性与开放世界泛化放在同一智能体框架中讨论，为机器人调用工具、执行多样任务时的表示设计提供启发。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:37

## 7. [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072v1)

该论文关注开发者在机器人任务实现和调试中积累的本地经验，并研究如何把这些经验迁移为可复用技能。面对新本体、相机或场景，常见学习方法通常需要补充数据并重新训练模型权重；该工作尝试降低这一依赖，使经验能够跨硬件、观察条件和环境变化进行转移。

**为什么重要：** 让调试经验跨本体和场景复用，有望减少重复采数与训练成本，提升机器人技能交付和系统迭代效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:48

## 8. [优必选进入中东首只人形机器人ETF前十大成份股，机器人ETF天弘标的指数翻红](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9Nd19PUFA1WkxoNWpKU1hGanVyMm1Na3ZlS283Rnc3Z2lkMGJFZGIySU5icWNfWkdrTUVlVVJYSUdmWTUyUVhWenFOOWZhRTBObjhqbnpqNFI?oc=5)

优必选被列入中东首只人形机器人ETF的前十大成份股，成为相关指数配置中的人形机器人企业代表。与此同时，机器人ETF天弘（159770）的标的指数拉升翻红，该基金获得近2000万份申购，申购规模在深市同标的产品中位居第一。

**为什么重要：** 相关指数与资金配置变化反映资本市场对人形机器人产业的持续关注，也为观察优必选等企业的行业权重提供窗口。

> 来源：Jiemian.com｜发布时间：2026-12-11 13:39

## 9. [亚马逊机器人工程师：物理AI的瓶颈常在执行器，机器人首先是物理系统](https://roboticsandautomationnews.com/2026/12/10/interview-with-amazon-robotics-engineer-a-robot-is-a-physical-system-first/108453)

亚马逊机器人硬件开发工程师、IEEE高级会员Santosh Yadav表示，物理AI在工厂落地的瓶颈常出现在执行器而非模型，齿轮、皮带等部件的惯量、刚度、摩擦与回差都会影响重复执行。他还指出，电缆磨损、电气噪声及温湿度、粉尘和振动变化会限制速度与正常运行时间，实验室20℃调好的设备到夏季35℃厂房可能表现不同，因此硬件与控制系统必须协同设计。

**为什么重要：** 这一工程视角提醒行业，通用机器人落地不仅依赖基础模型，还取决于机电可靠性、环境适应性与长期稳定运行能力。

> 来源：Robotics & Automation News｜发布时间：2026-12-11 06:31

## 10. [DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering](https://arxiv.org/abs/2612.17331v1)

该论文提出DexReach，面向任务驱动的多指操作，研究GPU加速的全身抓取、接触感知运动生成与在线安全过滤。目标位姿处的接触需维持规定任务 wrench，并满足摩擦锥和作用力边界，同时处理无碰撞接近、路径点运输、容器放置等连续要求，将抓取可行性与全身运动安全结合考虑。

**为什么重要：** 把任务力学约束、全身运动生成和在线安全过滤统一起来，可推动多指机器人从单纯抵达目标走向可靠完成操作任务。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 11. [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317v1)

该论文提出CanonMimic，以规范化接口探索对未见过人形机器人的零样本全身运动跟踪。全身运动跟踪是人形机器人运动技能与控制的基础，但硬件快速多样化使现有跟踪器仍需针对每台机器人训练；该研究希望用单一策略跨不同本体泛化，减少逐机适配需求。

**为什么重要：** 跨本体零样本跟踪可降低新型人形机器人控制策略的训练成本，为动作技能快速移植和硬件规模化应用提供基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:57

## 12. [What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy](https://arxiv.org/abs/2612.17166v1)

该论文研究共享自主中的双向信息沟通。基于扩散策略的共享自主允许操作者通过运动引导表达操作意图，但既有范式中信息只从操作者流向机器人系统；研究提出借助引导扩散揭示策略模式，让机器人能够展示自身可执行的行为选择，帮助操作者理解“我的机器人能做什么”。

**为什么重要：** 让机器人向操作者展示可行策略模式，可补足共享自主的单向沟通缺陷，改善人机意图协调与操作可预测性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:32

## 13. [银河通用发布具身智能全栈进展，王鹤预判2028年迎行业“ChatGPT时刻”](https://news.google.com/rss/articles/CBMiYEFVX3lxTE43aGR2ZjR2WnhTWXNVNHpaQTBfMVNjQ3R5QUh4NHM2TW1qclphV2tEYkpsZV8yRzZGU25ZOS1rR3V6V0JUTDJCN044QkZic0dJeG45Rmh0V2pUVVJRbUpZbQ?oc=5)

银河通用发布具身智能全栈进展，集中展示公司在相关技术与系统层面的最新布局。创始人王鹤同时给出行业判断，预计具身智能将在2028年迎来类似“ChatGPT时刻”的关键节点；现有材料未披露各项技术细节及评测数据，核心信息为全栈进展发布与这一时间预判。

**为什么重要：** 头部企业的全栈布局与时间表判断，为观察具身智能技术整合、产业投入及规模化落地预期提供了参考。

> 来源：证券之星｜发布时间：2026-12-11 10:50

## 14. [Noble Machines开放Moby工业人形机器人预订，计划2027年二季度交付](https://roboticsandautomationnews.com/2026/12/10/noble-machines-opens-pre-orders-for-moby-industrial-humanoid-robot/108438)

美国Noble Machines发布下一代Moby通用工业机器人并开放早期预订，计划2027年第二季度向客户发货，面向建筑、物流和制造业的物料搬运等任务，可在室内外工作并通过示范学习新任务。公司采用分层开放的全栈平台，提供全身控制、学习技能和任务编排接口；新增投资方包括松下、理光相关基金及清水等，融资金额未披露，并将于CES 2027展示新机。

**为什么重要：** 开放接口与2027年交付计划体现通用工业机器人从演示走向商业部署的尝试，也强调客户对数据、技能和流程的掌控。

> 来源：Robotics & Automation News｜发布时间：2026-12-11 05:23

## 15. [Microsoft Agent Framework介绍Freehand：探索由模型自主管理上下文](https://news.google.com/rss/articles/CBMic0FVX3lxTE5BcndfSlY1ZDZ5bXFWbjdJTGNpOEJBUzlNMGRLS0h5eDA5SFI1U2V6LXQzcUFJMlZmd01tRmF6WlRPTExDZl80SnJYSkpITmVrM3h1eFNqNHVIemZCemhCYnBMdkhzeHlzdDNLY3dlSWhxYlU?oc=5)

Microsoft Dev Blogs发布Freehand相关文章，以“如果模型管理自己的上下文会怎样”为核心问题，将其置于Microsoft Agent Framework下讨论。现有材料仅明确这一探索主题，未给出具体实现流程、基准结果或适用任务，因此可确认的重点是模型自主管理上下文的设想，而非已验证的性能结论。

**为什么重要：** 模型自主管理上下文关乎智能体的信息保留与任务执行方式，可为机器人长期交互和工具调用框架设计提供参考。

> 来源：Microsoft Dev Blogs｜发布时间：2026-12-11 05:07

---

生成时间：2026-12-12T00:44:35+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
