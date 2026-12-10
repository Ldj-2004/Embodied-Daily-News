# 具身智能日报｜2026-12-10

## 1. [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277v1)

论文聚焦机器人操作中任务级推理与精确、高效动作执行的衔接，指出视觉语言模型虽具备较强的任务理解和长时程推理能力，直接用于机器人控制却成本较高。研究提出Steer-S1，以“可引导性预训练”扩展世界—动作模型，探索让世界建模与动作执行形成可扩展结合的训练路径。现有摘要未披露模型规模、实验平台、基线或定量提升，因此尚不能判断其效率与控制精度的实际收益。

**为什么重要：** 该工作把长时程推理、世界建模与低成本动作执行纳入同一扩展框架，为VLA操作模型的训练效率与部署方式提供新方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:40

## 2. [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307v1)

论文研究如何把真实世界观测或用户指令转化为可持续存在的交互世界，认为系统需围绕同一个不断演化的状态，统一空间结构、物理因果、连续编辑和实时照片级合成。研究提出WorldScape 3.0，将其定位为以现实为依据的智能体式世界模型，面向开放式交互而非一次性场景生成。现有摘要未说明模型架构、支持的编辑操作、运行硬件及定量结果，实时性与物理一致性仍待实验细节验证。

**为什么重要：** 持续状态、物理因果与可编辑合成的统一，关系到机器人能否在可交互世界模型中开展长时程规划、训练和策略评估。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 01:04

## 3. [RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](https://arxiv.org/abs/2612.15228v1)

论文指出，机器人智能体正把视觉语言推理、动作结果预测和机器人控制整合进交互控制闭环，但视觉语言模型、动作条件世界模型与机器人策略需要可共同比较的评估方式。RoboExam被设计为面向机器人组件与系统的共享任务基准，以共享任务组织不同组件和系统层面的测试。现有摘要尚未列出任务数量、场景与数据来源及评分指标，也未给出不同模型在该基准上的对比结果。

**为什么重要：** 统一评价组件与完整系统，有助于定位VLM、世界模型和控制策略各自的短板，减少机器人研究中不可复现、难横向比较的结果。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:17

## 4. [Efficient Real-World RL Post-Training in OOD Environments](https://arxiv.org/abs/2612.15351v1)

论文关注预训练机器人策略在任务设置变化后的失效问题，尤其指出视觉语言动作模型经监督微调后，在接触丰富任务中仍可能表现不佳。研究把真实世界强化学习用于分布外环境中的高效后训练，以预训练策略为起点提升其对新任务设置的适应能力。现有摘要未披露具体算法、样本或时间预算、实验任务及相对基线结果，因此其样本效率、安全约束和跨环境泛化收益仍无法量化。

**为什么重要：** 若能在真实分布外环境中以较低成本完成后训练，将直接缓解VLA部署后重新采集数据和反复监督微调的适应难题。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 01:36

## 5. [Soft Aerial Grasping with GP-Corrected Constant-Curvature Whole Body Planning](https://arxiv.org/abs/2612.15255v1)

论文研究软体连续臂与空中平台结合后的抓取规划问题。软体连续臂的固有柔顺性适合对定位误差容忍度要求较高的操作，但集成到空中平台后会带来显著的控制和规划挑战；研究据此提出高斯过程校正的恒曲率全身规划方法，用于柔性空中抓取的全身运动规划。现有摘要未给出高斯过程校正对象、实验平台、抓取目标与成功率，实际抗误差能力和控制效果仍需结合全文判断。

**为什么重要：** 该方法把软体手臂建模、误差校正与空中全身规划结合，为无人机执行贴近、柔顺抓取和非结构化环境操作提供技术路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:31

## 6. [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210v1)

论文指出，驾驶视觉语言动作模型虽能把视觉语言模型的世界知识带入端到端自动驾驶，但其预训练侧重二维图文对齐，难以编码充分的度量三维结构。GeoAuto提出输出层几何监督，针对驾驶VLA的输出补充几何约束，以回应现有方法在三维结构学习上的不足。现有摘要未说明监督信号的构造、是否需要额外标注、训练开销，以及在感知、规划或控制指标上的具体结果。

**为什么重要：** 输出层几何监督为VLA补齐度量空间知识提供了直接切入点，其思路也可启发机器人策略融合三维约束与端到端动作学习。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:01

## 7. [RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](https://arxiv.org/abs/2612.15479v1)

论文将机器人策略的大规模评估视为关键瓶颈：真实世界测试成本高且难以复现，仿真基准又需要大量环境工程和人工设计的任务评估器。研究提出RobotArena∞ 360，以仿真原生的智能体评分开展开放世界机器人评测，目标是降低逐环境、逐任务构建评价机制的负担。现有摘要未披露环境规模、任务覆盖、评分智能体构成，以及其评分与真人评价或真实机器人表现的一致性。

**为什么重要：** 仿真原生自动评分若能可靠对应真实表现，将显著扩大策略回归测试和开放世界比较规模，加速具身模型迭代与筛选。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 02:55

## 8. [银河通用2026生态大会发布全尺寸双足人形机器人](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPTFhSMFNVd3R3N281Z2I2aURlWGsyQnVDYnAtbk1pOFZDQ2lvVG5IeS1PVE5Td0hBVTczVEpRLVRMQ0l6QTNPVFE5VGpEUFdSRk1MT0lycE0wV3ZkcndsUk1WekZscktzeUF2N0hVVGdMT1dlWTdGWklCcnp1Y2cwQTVydjNUcmFO?oc=5)

银河通用在2026生态大会上发布全尺寸双足人形机器人，这是当前报道能够确认的核心进展。新产品选择在公司生态大会亮相，被纳入银河通用这一阶段对外展示的产品布局，但现有材料未提供机器人名称、身高负载、自由度、运动或操作能力。报道同样没有披露售价、量产时间和应用场景，后续评估仍需以官方参数及真实任务演示为依据。

**为什么重要：** 全尺寸双足产品为人形机器人产业增加新的观察对象，其研究价值仍取决于后续公开的运动控制、操作能力与制造细节。

> 来源：Sohu｜发布时间：2026-12-10 17:23

## 9. [银河通用在2026生态大会发布全尺寸双足人形机器人](https://news.google.com/rss/articles/CBMiakFVX3lxTE8tT0NWdGVsMHZYUEZXRnhySGl4N24tZnVKdzhJaDE5emp3eGlJR1pqSkRRYVRKZ0c4Q1QtdVZWWW5ZVlctMDcxTFlMa21Ta0hIX2JITE5EcVpPZ2ZycF9jNDZRNl81QTJsMkE?oc=5)

据雷峰网报道，银河通用在2026生态大会发布了一款全尺寸双足人形机器人，发布场合和产品形态均已明确。该消息将双足人形机器人列为本届生态大会的重要发布内容，但原始摘要未包含设备名称、技术参数、演示任务或软硬件配置。现阶段也无法据此确认其量产节奏、目标行业及商业化安排，不能仅凭“全尺寸双足”推断实际作业水平。

**为什么重要：** 该发布反映国内厂商继续推进全尺寸双足形态，但能否形成产业影响，还需验证全身控制、灵巧操作、可靠性与成本。

> 来源：雷峰网｜发布时间：2026-12-10 17:23

## 10. [英伟达发布Reflex 2：扩展至全系RTX GPU，首发支持《The Finals》](https://www.theverge.com/news/1052753/nvidia-reflex-2-release-date-the-finals)

英伟达在首次公布近两年后正式推出Reflex 2，首发仅支持《The Finals》，并扩展到所有RTX GPU及RTX Spark设备；原版Reflex已覆盖逾200款游戏。新技术以Frame Warp根据最新鼠标或手柄输入更新相机位置，在画面输出前扭曲已渲染帧，并利用既往帧的相机、颜色和深度数据填补空洞。RTX 5070搭配锐龙7 9800X3D的测试中，延迟由未开启时的50毫秒降至13毫秒，总体减少74%，但暂不支持帧生成。

**为什么重要：** 虽然首发面向游戏，其根据最新输入重投影画面的低延迟思路，可为遥操作、仿真交互和机器人视觉显示的实时性设计提供参考。

> 来源：The Verge｜发布时间：2026-12-10 18:00

## 11. [小米18在中国发布，沿用18 Pro双2亿像素相机配置](https://www.theverge.com/tech/1053560/xiaomi-18-launch-china-cameras-specs-price)

小米18已在中国上市，与18 Pro、18 Pro Max和18 Fold组成系列，起售价5499元，国际发布尚未确认。该机保留Pro系列的2亿像素主摄和2亿像素长焦，主摄为f/1.67光圈、1/1.28英寸传感器，长焦传感器为1/1.56英寸，同时取消后置副屏。它还配备6.4英寸120Hz OLED屏、骁龙8 Elite Gen 6和7250mAh电池，但不提供Pro机型的隐私显示功能。

**为什么重要：** 其大底双高像素相机与高算力移动平台展示了感知硬件集成趋势，可为机器人视觉模组和端侧感知设计提供消费电子参照。

> 来源：The Verge｜发布时间：2026-12-10 21:48

## 12. [Hyperhands发布F1无销钉仿生灵巧手，拥有37个自由度](https://roboticsandautomationnews.com/2026/12/09/hyperhands-unveils-worlds-first-pin-free-bionic-dexterous-robotic-hand/107744)

专注于灵巧操作的Hyperhands在迪拜GITEX Global 2026完成国际首秀，展示腱驱动仿生灵巧手F1。F1拥有37个自由度，其中19个为主动控制自由度，并采用公司称为全球首创的无销钉仿生架构和柔性关节，目标是在类人灵活性与工业耐用性之间取得平衡。公司还展出L1轻量灵巧手、遥操作系统和模块化手部组件，并以机械设计、触觉感知、运动控制和AI操作算法的一体化推进海外商业化。

**为什么重要：** 高自由度、无销钉柔性关节与触觉控制一体化直接指向精细操作的末端执行器瓶颈，也关系到真实交互数据采集和产业化。

> 来源：Robotics & Automation News｜发布时间：2026-12-10 01:09

## 13. [Coherence Can Mislead: Lifting Evidence for Event-Based Tiny Object Segmentation](https://arxiv.org/abs/2612.15279v1)

论文聚焦事件相机条件下的微小目标分割，指出现有方法通常依赖事件在空间和时间上的相干模式，将目标与背景区分开来。然而，受事件生成机制影响，仅以相干性作为线索在部分情况下并不可靠；研究以“相干性可能误导”为出发点，探索提升事件证据利用的分割方法。现有摘要未说明不可靠线索出现的具体条件、模型结构、数据集及精度结果，方法适用范围仍需实验细节支撑。

**为什么重要：** 揭示时空相干线索的失效风险，有助于提升复杂运动场景下微小目标感知的可靠性，为无人机与机器人事件视觉提供依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:44

## 14. [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.15364v1)

论文关注检索增强生成的文档供应链安全：RAG虽能把大语言模型锚定到领域知识库，却也引入严重的安全漏洞。既有安全研究往往评估相对孤立的环节，DP-RAG则提出双数据库文档供应链投毒设定，用于考察文档知识进入检索生成流程时的复合风险。现有摘要未给出两个数据库的组织方式、攻击成功率、防御方案或受影响系统范围，尚不能据此推断实际攻击门槛与普遍危害。

**为什么重要：** 当RAG用于机器人知识与任务系统时，双库投毒研究提醒具身智能体重视知识来源、检索链路和行动前的安全验证。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 01:44

## 15. [A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models](https://arxiv.org/abs/2612.15254v1)

论文面向具身学习中的未剪辑视频标注，指出这一过程既需要准确的时间定位，也需要忠实描述细粒度交互的语义。通用多模态大语言模型虽具备视频内容概括能力，但零样本条件下能否完成时序动作检测仍需系统检验；研究因此提出相应基准，评估其定位动作片段的能力。现有摘要未披露数据规模、视频来源、动作类别、语义描述评价方式及具体模型表现，基准覆盖范围仍待明确。

**为什么重要：** 该基准可检验多模态大模型自动切分和理解交互视频的能力，关系到具身训练数据标注效率、时序精度与语义质量。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-10 00:31

---

生成时间：2026-12-10T23:30:36+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
