# 具身智能日报｜2026-12-08

## 1. [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)

Humanoid World面向人形机器人在人类环境中的移动操作，建立从仿真到现实世界的综合基准，把行走、姿态协调与灵巧手部动作放在同一任务框架中考察。研究指出，遥操作采集示范不仅成本高，而且难以跨不同机器人本体扩展，因此将仿真作为可规模化的替代路径，用于支持相关能力的系统评估、方法比较与真实世界迁移研究。摘要尚未列出任务数量与实验指标。

**为什么重要：** 该基准有助于统一评估人形机器人全身协调与仿真迁移能力，降低跨本体比较和真实示范采集对研发迭代的制约。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 01:05

## 2. [GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation](https://arxiv.org/abs/2612.11564v1)

GEAR-Nav研究目标条件视觉语言导航，针对VLA模型高度依赖机器人示范、采集成本高昂且在密集杂乱环境中覆盖不足的问题，提出几何能量引导的聚合与优化方法。论文将野外第一视角视频视为可扩展的数据来源，希望缓解专用机器人数据的局限，并通过几何信息的聚合和精炼服务导航决策；现有摘要未提供数据集规模、成功率等实验结果。

**为什么重要：** 若能把海量第一视角视频转化为可用导航监督，将减少对昂贵机器人示范的依赖，并推动视觉语言导航适应密集杂乱的真实环境。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 01:44

## 3. [STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory](https://arxiv.org/abs/2612.11683v1)

STEMFly聚焦仍较少被探索的无人机视觉语言导航，要求飞行器理解自由形式指令，并在公里级户外环境中持续飞行。方法从传感器落地、时间多样性和情景记忆三个方向增强导航，将机载传感信息与语言目标对应，并利用跨时刻信息和既往经历支撑长程决策；摘要未给出具体模型结构、评测数据集、任务设置或性能提升幅度。

**为什么重要：** 无人机长程导航同时考验语言理解、空间定位与记忆，该框架为复杂户外飞行任务提供系统化研究路径，也拓展了具身智能从地面到空中的评测边界。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:52

## 4. [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](https://arxiv.org/abs/2612.11628v1)

SpaVLA针对视觉语言动作模型虽能继承预训练视觉语言模型的丰富语义知识，却难以形成三维空间理解并据此生成动作的问题，探索从显式三维空间理解到机器人操作的连接路径。研究将空间表征置于动作生成之前，使语义能力不只停留在识别与描述层面，而能为操作决策提供几何依据；现有摘要未披露空间表示形式、训练配置及基准结果的具体数值。

**为什么重要：** 显式三维理解可补足VLA从语义识别到动作生成之间的几何环节，为物体定位、空间关系推理和更可靠机器人操作提供研究基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:25

## 5. [日本力争物理AI领导地位，英伟达与高通加码机器人布局](https://news.google.com/rss/articles/CBMimgFBVV95cUxOR3VSRnlJNDEzQktrT2p0cTVqSHFfdGUyWERqMU83NDJ1d0dpR2RwWktWSTN2YXN5M3BQWTFfblE2YWxDb3Nwem51UjZ1RzNLZDBnclFaUFhKbGxpRHU1S3V1LUc1X2NfNkFRZUV4VDc1eHBnMG5oY2JwUzRXVG1INEpJSVVGbDVVT3FEeTJZQzJFUmtOdGhoeDRn?oc=5)

Digitimes报道，日本把争取物理人工智能领域的领导地位作为产业目标，与此同时，英伟达和高通正在扩大各自的机器人业务布局。该消息将国家政策方向与两家芯片企业的机器人推进放在同一产业背景下，显示竞争焦点正延伸到物理世界中的智能系统；但现有材料未提供日本的投资规模、实施时间表，也未说明英伟达和高通的新产品、合作对象或量产计划。

**为什么重要：** 日本产业政策与芯片平台厂商同步加码，可能影响机器人计算平台、供应链和研发生态的区域分工，值得持续跟踪实际项目与资本投入。

> 来源：digitimes｜发布时间：2026-12-08 11:26

## 6. [ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model](https://arxiv.org/abs/2612.11705v1)

ContactForge面向从人类示范学习灵巧机器人技能，指出常规模型无关方法会把物理交互知识隐式编码在策略参数中，使知识难以跨任务复用。论文据此引入共享的接触中心世界模型，以接触与物理交互为核心承载可迁移知识，并尝试摊销灵巧技能学习成本；摘要尚未说明模型训练方式、支持的机器人手型、任务数量及相较基线的具体提升。

**为什么重要：** 把接触知识从单一策略中剥离并沉淀为共享世界模型，有望提高人类示范与物理交互经验的复用率，降低新灵巧技能的学习成本。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:58

## 7. [UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)

UniWAVE关注以视频模型捕捉物理动态并引导机器人行为的世界动作模型。研究认为，这一范式虽已成为具身智能的有前景路径，但视频表征与机器人动作之间存在表示鸿沟，可能妨碍二者直接衔接；因此工作以“将世界统一为视频”为核心，探索面向具身智能的统一建模方式。现有摘要未交代动作接口、训练数据来源、机器人平台或真实任务评测结果。

**为什么重要：** 缩小视频与动作的表示鸿沟，关系到生成式世界模型能否真正输出可执行行为，也影响视频预训练成果向机器人控制迁移的效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:44

## 8. [AnyContrast: Representing Anything with General-Purpose Contrastive Supervision](https://arxiv.org/abs/2612.11604v1)

AnyContrast面向通用多模态嵌入模型，后者已把表征学习扩展到多样化、遵循指令的检索任务，但现有模型仍呈现专用化特征，并依赖每个任务固定的指令设置。论文提出通用对比监督，希望用更通用的学习信号表征任意对象与任务，减少对逐任务专用设计的依赖；摘要未给出支持的模态清单、训练数据规模、统一指令机制及检索基准表现。

**为什么重要：** 更通用的对比监督有助于减少机器人感知检索系统的任务专用设计，为跨模态场景理解、经验调用和具身数据组织提供统一表征基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:10

## 9. [From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics](https://arxiv.org/abs/2612.11385v1)

该研究指出，预训练VLA模型内部包含丰富的审慎推理信号，但标准推理流程忽略了反映其跨模态思考过程的动态注意力模式。论文提出内省注意力方法，从模型犹豫到作出决策的过程中观察并利用注意力动态，以引导机器人动作生成，而不是只读取最终输出；摘要未披露信号提取位置、动作修正规则、评测任务和成功率变化等具体实验信息。

**为什么重要：** 利用模型内部注意力而非仅依赖最终动作输出，为识别犹豫、诊断跨模态推理和改进VLA决策提供了新接口，可能增强复杂任务中的可控性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 00:13

## 10. [Spirit AI开源Spirit v1.8，提升机器人训练数据效率](https://roboticsandautomationnews.com/2026/12/07/spirit-ai-releases-open-source-model-to-improve-robot-learning-efficiency/108208)

Spirit AI发布开源具身基础模型Spirit v1.8：在可比模型实验中，其使用500小时预训练数据的预测误差低于v1.5使用5000小时数据的水平，缩放指数幅度约提高25%。模型经六类任务、每类100条示范微调后，Moz1在真实家庭演示分纸杯、操作咖啡机及从冰箱取饮料；另在66个未见场景、194条指令和970次试验中取得40.4%零样本成功率，GitHub同步提供模型及Moz1、Franka权重。

**为什么重要：** 该结果把数据质量、训练配比与可复用能力置于单纯扩充数据量之前，开源权重也有利于复现评估并降低通用机器人模型的研发门槛。

> 来源：Robotics & Automation News｜发布时间：2026-12-08 02:05

## 11. [特斯拉股东大会明确Optimus量产节点，机器人ETF大成标的指数涨4.75%](https://news.google.com/rss/articles/CBMia0FVX3lxTE1DT3JhanAyX1FVaXQ1d19hOGxBdDNjbHNpZWdmRHBGalNwOXY1alFMTnk1OWtvaFUyREdVZlN0Y3l4c2hiZWNMT182Y1dpcWNWcTZnMjJjS2E4UDFQbU9OUXVfZ0VodzNnOHdz?oc=5)

财富号文章称，特斯拉股东大会明确了Optimus量产节点，并将此与人形机器人商业化提速联系起来；机器人ETF大成（159048）标的指数同期强势上涨4.75%。现有材料未给出量产时间、产能或车型配置，指数表现也不等同于特斯拉机器人已形成收入。相关产业进展仍需以公司正式披露和后续交付为准，不能把市场行情直接视为商业化兑现。

**为什么重要：** 量产节点牵动执行器、传感器与整机供应链的产能预期，但金融市场反应不能替代交付验证，产业判断仍需关注实际制造与部署进度。

> 来源：财富号｜发布时间：2026-12-08 11:54

## 12. [英伟达供应商：美国再工业化需要能源、供应生态与技能人才](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains)

在GTC华盛顿活动上，英伟达物理AI仿真副总裁Rev Lebaredian与Amkor、康宁、美光和罗克韦尔自动化代表讨论美国再工业化，强调仿真、机器人和加速计算可让复杂制造流程实现自动化。美光宣布投资逾2500亿美元建设最多六座存储晶圆厂并创造逾9万个美国岗位；安靠指出，建厂需2至3年，而发电和输电扩张需8至10年。与会者把能源、本土供应生态及建设运营人才列为规模化落地的关键条件。

**为什么重要：** 这些投入与约束说明，物理AI和机器人进入工厂不仅取决于算法，还依赖能源、供应链与人才协同，将影响自动化产能的建设节奏。

> 来源：NVIDIA Blog｜发布时间：2026-12-08 07:05

## 13. [英伟达、微软与OpenAI合作推动AI智能体互联](https://news.google.com/rss/articles/CBMiowFBVV95cUxNYzlhZTFLYU4ta28yV1d2ZkFsMUl4Rkt5dmNfS0V6ZDFVeW5yT3JyWXBLYUtnU0NNMHZvMWIxb2pXMWFPN0dlWVh4TXY5QTZnb2VYVmE2MUN5SllCZ3JzWGwwM2tZVHNHY2tzMlBhRDBmcHpBcGxOTnFxZkxqdTJzbFltNW1zeWpIR1I3Wng0Rm92aWk2MTUtM1h5SUNYRHJuVlpN?oc=5)

The Verge报道，英伟达、微软和OpenAI将合作连接AI智能体，方向是让不同智能体之间建立协作或互通关系。现有材料未说明协议名称、技术接口、产品范围、上线时间及是否涉及机器人控制，因此不能将其直接解读为具身智能平台已经落地；当前可确认的信息主要是三方参与合作，以及推动智能体互联这一目标，具体产业影响仍待后续披露。

**为什么重要：** 若智能体互联形成通用接口，未来可能简化机器人感知、规划与工具服务的组合，但目前对具身智能的价值仍取决于开放标准和实际集成。

> 来源：The Verge｜发布时间：2026-12-08 02:26

## 14. [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)

WorldRender面向代理化条件世界建模，构建多模态、多保真度数据集。其背景是基于大语言模型的三维建模已能把智能体搭建的粗略代理模型与视频扩散渲染器配对，形成面向交互式视频世界模型的混合生成范式，而扩展这一范式仍需配套支撑；该数据集旨在服务这一扩展需求。摘要未披露样本规模、模态组成、保真度划分或下游评测指标。

**为什么重要：** 多模态、多保真数据可连接低成本三维代理与高保真视频生成，为交互世界模型扩展训练覆盖，并服务机器人规划前的环境模拟与评测。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:57

## 15. [Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)

该研究关注视频生成中视觉吸引力与物理动态合理性的双重目标，并强调二者需在有限推理预算下对齐。传统Best-of-N选择必须完整生成每个候选，计算开销较高，奖励引导也面临预算约束；论文提出“物理优先、美学随后”的高效推理时奖励对齐思路，以分阶段安排目标来改善生成选择。现有摘要未提供奖励函数、采样流程、推理加速比例或人工评测结果。

**为什么重要：** 更高效的推理时对齐全物理合理性与画面质量，有助于降低世界模型生成训练素材和模拟环境的成本，提升其服务机器人规划与评测的实用性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-08 02:58

---

生成时间：2026-12-08T19:57:54+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
