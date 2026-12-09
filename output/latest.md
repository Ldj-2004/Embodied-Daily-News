# 具身智能日报｜2026-12-09

## 1. [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611v1)

VAGA聚焦机器人基础模型高层规划监督不足的问题：现有数据通常只提供整段任务指令，缺少与动作时间对齐的子任务标注，导致高层策略拆解任务、低层VLA依据子任务生成动作时难以获得充分监督。该方法以可扩展的子任务监督为目标，将任务分解与执行数据更系统地连接，为规划训练和子任务条件控制提供学习依据。其应用重点是复杂长程操作，让任务进度、子目标与底层执行之间建立更清晰对应，而不是仅依赖端到端的整段指令。

**为什么重要：** 该工作补足长程操作中规划与执行之间的监督断层，有助于提升VLA任务分解、子目标跟踪和阶段控制能力，并降低精细监督扩展的难度。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 02:02

## 2. [Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation](https://arxiv.org/abs/2612.13532v1)

该研究同时发布TouchAtlas数据集与TouchCompass模型，面向接触过程决定成败的富接触操作。TouchAtlas包含32081条视觉—触觉—语言—动作轨迹，覆盖105项任务和26类接触行为，并记录成功、恢复、部分成功及失败等执行结果；TouchCompass采用分层视觉触觉世界动作模型，从接触过程与多模态轨迹中学习操作策略。两者结合，将接触行为、任务约束与最终结果联系起来，为策略提供比单纯成功示范更细致的学习信号。

**为什么重要：** 大规模且包含失败与恢复过程的多模态轨迹，可帮助机器人理解接触行为的动态变化，推动视觉触觉模型从识别接触状态走向利用过程信号进行可靠操作。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 01:13

## 3. [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645v1)

该研究针对VLA模型可解释性不足与机器人数据稀缺的双重限制，提出在推理阶段调控行为，而非完全依赖重新训练。方法将稀疏自编码器与基于权重的转向结合，干预视觉语言动作模型的内部表征，使研究者能够分析模型并控制其输出，为数据受限条件下的行为调整提供新路径。由于机器人错误会直接造成物理后果，这一路线同时关联内部机制解释、行为调试和部署安全，重点是把干预放到实际推理过程之中。

**为什么重要：** 推理时干预为VLA提供可分析的调试入口，有望降低异常行为修正对重训和新增数据的依赖，并为机器人物理部署前的安全控制增加一道手段。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 02:28

## 4. [Reflection Robotics发布RM-1，一次示教学习电子制造精细操作](https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing)

Reflection Robotics发布首个机器人基础模型RM-1，采用Transformer架构，称其可兼容数百万台现有工厂机械臂。模型以数万小时视频等相对稀疏数据训练，能通过简短示教学习分拣、紧固等精细任务，并配合自研臂载相机实现亚毫米级精度；演示中，多台机械臂协作放置Arduino电路板并用螺钉固定。公司正与多家大型制造商推进产线应用。

**为什么重要：** 该路线以数据效率和真实精密装配为切入点，若能在既有机械臂上复现，将缩短工业任务部署周期，并为少示教、高精度操作提供产业化参照。

> 来源：TechCrunch Robotics｜发布时间：2026-12-09 20:00

## 5. [ABB与Meltio扩展合作，在美组装机器人金属增材制造单元](https://roboticsandautomationnews.com/2026/12/09/abb-robotics-and-meltio-bring-on-demand-metal-parts-production-to-us-factories/108352)

ABB Robotics与Meltio扩大合作，由美国FORCE Automation组装机器人单元，帮助制造商在现场生产和修复金属零件。该单元集成Meltio打印头、ABB IRB4600机器人、双轴变位机与控制软件，利用激光熔化金属丝逐层成形；两家公司称，许多零件的生产时间可由三天缩短至最短三小时。系统支持不锈钢、工具钢、钛及镍合金，可用于汽车、航空航天、国防、采矿和能源等行业，也能修复磨损表面或为旧零件增补材料。

**为什么重要：** 该方案把成熟工业机器人与金属增材制造封装为可落地单元，凸显机械臂在按需备件、设备维修和供应链韧性中的直接产业价值。

> 来源：Robotics & Automation News｜发布时间：2026-12-09 19:30

## 6. [银河通用发布AstraBrain及新一代全尺寸人形机器人](https://news.google.com/rss/articles/CBMiSEFVX3lxTFBtM20zVFdMZGNEUi1WMjd4OURvV1hyUS1LN3MxNjhpb0s5UUFZaE9pYlR4RFRJRmRmSk1ocUdFbERINWJFYmZxNw?oc=5)

银河通用发布具身智能模型“银河星脑AstraBrain”，并首次揭晓新一代全尺寸人形机器人，形成模型与机器人本体同步更新的产品组合。同期披露的数据显示，其工业机器人累计自主作业已达100万小时，为此次全栈发布提供了真实运行背景。现有信息尚未说明AstraBrain的模型参数、新机器人的硬件规格及具体交付时间，后续仍需观察新能力能否在既有业务中转化为持续部署和稳定作业。

**为什么重要：** 模型、本体与百万小时真实作业数据同时亮相，有助于检验全栈具身智能能否从发布展示走向可复制部署，但商业化成效仍待运行数据验证。

> 来源：凤凰网｜发布时间：2026-12-09 19:56

## 7. [CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation](https://arxiv.org/abs/2612.13474v1)

CoEvoDAgger面向VLA策略受复合误差影响、进入分布外状态后难以自主恢复的问题，将DAgger的专家干预重构为可自我改进的智能体框架。它尝试以仿真中的智能体教师替代难以规模化的人类在线接管，同时不假定教师始终可靠，而是正视其在恢复过程中也会犯错的挑战。框架强调教师与学习策略共同改进，为操作数据纠偏、失败恢复和后续策略训练提供新的闭环路径。

**为什么重要：** 该思路把数据聚合从依赖完美专家转向师生共同进化，若能稳定工作，可降低在线人工接管成本，并增强操作策略面对复合误差的恢复能力。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 00:33

## 8. [VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](https://arxiv.org/abs/2612.13613v1)

VLA-HIL研究资源受限嵌入式平台上的VLA部署，指出仅测推理速度或计算效率，无法充分反映算力与时序约束对闭环操作的影响。该工作引入硬件在环的闭环评估，将策略置于真实计算预算和执行节奏中考察，连接离线模型基准与机器人端侧任务表现。其评估框架可用于比较不同模型、硬件平台及部署配置，强调应以实际闭环控制效果判断端侧可用性，而不能用单一离线指标替代。

**为什么重要：** 硬件在环评估把延迟、计算预算与任务表现放进同一测试闭环，有助于筛选真正可上机的VLA方案，减少基准高分却端侧表现不佳的部署风险。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 02:04

## 9. [Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation](https://arxiv.org/abs/2612.13510v1)

CIVI针对富接触操作中的感知歧义，即画面相近但接触状态和负载可能不同，提出接触信息视觉运动接口。该方法把力与力矩信息编码进RGB观测，使不同视觉运动策略能够复用接触信息；其动作监督教师进一步将力旋量历史与视觉token融合，学习接触敏感表征。与为每种策略单独改造输入系统不同，CIVI在图像空间完成力觉—视觉融合，让接触信号更容易接入既有视觉运动学习流程。

**为什么重要：** 统一接口降低力觉信息接入不同策略的改造成本，可补足纯视觉对接触状态的感知盲区，为富接触任务提供更可复用的多模态表征。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 01:02

## 10. [优必选与中国电信推出人形机器人营业员“小优”](https://news.google.com/rss/articles/CBMiqAJBVV95cUxPbk9IZ1JCM3Z0Q0E2WVNFQk5fYVo1ZmxYVWRrZlRpdWtDWllYYjVyYjY3aDlsMFhkNEtlNXdVQzNTb0pBYWxyUnNUbFZ3UmdBZUlDblRnSE1rT3FVVzRjenBmVFZ2SVlQSzNjSzgzTW1kZzA5YjBmczRyX2NfRjBfVVVheXEyVjlCekpwaUstaFdBTXl2c2tnM2NCbE1aM3RFaVNYV080Yy05RFFrTE1BUkRrNTFvcFVvbm9mX3lRUmRTMTA5dmtTeHdfQW5RSFo0ZkJ0dVp2UkZHdlp5UVE0b0x0TkF2UjhCYVJQbU5RLU9LakdWMHBxLWc4STRZOU9DMWtZcjBISXQ2RUU3c0E0YXlMWm1pX2Y4TkQzbXNIa25GZWM4QlJBaw?oc=5)

天翼电信终端公司与优必选联合发布人形机器人营业员“小优”，将人形机器人用于电信营业厅的接待与服务，并计划向全国数万家营业厅网点拓展。该合作把优必选的机器人本体能力与中国电信的线下渠道场景结合，为大规模真实环境部署提供了潜在入口。不过，现阶段披露内容主要是产品发布和拓展计划，实际进店数量、已落地网点、具体服务功能及长期运行效果仍待后续验证。

**为什么重要：** 运营商营业厅具备网点密集、任务相对明确的特点，可检验人形机器人在标准化服务中的实用性，并为规模化部署和运维积累真实反馈。

> 来源：新浪财经_金融信息服务商｜发布时间：2026-12-09 09:13

## 11. [FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling](https://arxiv.org/abs/2612.13580v1)

FlashRUA面向由编程大模型直接控制机器人的Robot-Use Agents，处理控制时域与延迟之间的矛盾：每步重新生成代码速度过慢，而把多步动作打包进脚本，又可能在执行偏离后盲目前进。方法通过动作与停止解耦，让长时执行效率和中途异常中止能力得到兼顾，无需训练端到端VLA或世界动作模型。该框架为代码驱动机器人提供更及时的控制与安全干预机制，使智能体不必在频繁重规划和高风险连续执行之间二选一。

**为什么重要：** 动作与停止解耦为代码控制机器人补上独立制动思路，在保留大模型灵活性的同时改善响应速度和异常处置，对开放式机器人智能体安全执行具有参考价值。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 01:41

## 12. [普渡发布升级版D9人形机器人及多机器人智慧商场方案](https://roboticsandautomationnews.com/2026/12/09/pudu-robotics-unveils-upgraded-d9-humanoid-and-multi-robot-smart-mall-at-gitex/108342)

普渡机器人在迪拜GITEX Global 2026发布升级版全尺寸双足人形机器人PUDU D9，并以“Smart Mall”展示多本体协同。D9由具身基础模型PuduFM和智能体平台PuduAgent支持，具备全地形感知与运动、仿生操作及人机交互能力；演示中，D7搬运箱体后交由最大载重300公斤的T300运输，D5四足机器人执行复杂地形导航与巡检，其他机器人承担迎宾和清洁。公司称累计出货已超过15万台，覆盖100多个国家和地区。

**为什么重要：** 该展示以共享模型和智能体平台连接不同本体，说明人形机器人可与配送、巡检和清洁设备分工协作，为商业场景的系统化落地提供样本。

> 来源：Robotics & Automation News｜发布时间：2026-12-09 08:22

## 13. [What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504v1)

论文研究交互式视频世界模型重访场景时所需的记忆：模型既要保留外观与空间布局，又不能让持续增长的历史带来过高上下文成本。工作比较学习式记忆压缩与免训练历史选择两类路线，前者将长程上下文压成紧凑状态，但可能丢失细节和空间一致性；后者保留详细观测，却需面对历史规模带来的开销。研究由此梳理长期空间一致性、细节保留与计算成本之间的取舍，为交互世界模型的记忆设计提供依据。

**为什么重要：** 记忆机制决定世界模型能否在重访和长期交互中维持一致场景，该比较为机器人仿真、规划及多步决策选择合适的历史表示提供了清晰权衡。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 00:59

## 14. [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701v1)

Twin-in-the-Loop研究多智能体视频世界模型的状态持续性：一个主体造成的改变，应在离开视野后依然存在，并能被之后观察同一世界的其他主体看到。方法将视频生成器与共享数字孪生耦合，把数字孪生作为跨视角、跨时间的持久共享状态，弥补视频生成对物体状态维护的不足。该设计面向一致的多主体交互世界模拟，避免不同视角仅局部合理却彼此矛盾，使环境变化能够在时间和观察者之间连续传递。

**为什么重要：** 持久共享状态为多智能体世界模型补上跨视角一致性基础，有助于生成更可信的协同交互与训练场景，并支撑后续规划和策略评估。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 02:59

## 15. [Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience](https://arxiv.org/abs/2612.13513v1)

该工作研究行为基础模型在测试动力学偏离预训练数据时的失效问题。此类模型从无奖励离线数据学习通用策略与后继特征，原本可针对给定奖励直接检索策略，无需重新训练或规划；论文进一步引入基于无奖励经验的持续训练，使模型在测试环境变化后继续更新能力。该路线与依赖上下文学习的记忆式适应形成对照，重点不是保存更多历史，而是通过持续训练应对动力学漂移，为长期部署中的策略适应提供新方向。

**为什么重要：** 无奖励持续训练让通用行为模型具备部署后继续修正的路径，可降低动力学变化导致的策略失配风险，为长期运行机器人的自适应更新提供新选择。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-09 01:04

---

生成时间：2026-12-09T21:00:23+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
