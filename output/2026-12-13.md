# 具身智能日报｜2026-12-13

## 1. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)

现有异步动作分块虽能让VLA推理与机器人执行重叠，却仍依据开始推理时的过期视觉观测规划下一段动作，高频控制中容易出现观测与执行错位。WM4VLA引入世界模型前瞻，在当前动作块执行期间预测状态变化，为后续动作块生成提供更及时的上下文。该框架重点补偿异步范式的信息失配，而非单纯压缩模型；现有材料未给出具体时延、成功率或机器人平台数据。

**为什么重要：** 世界模型前瞻直接针对实时VLA部署中的观测陈旧问题，有望在高频操作与移动控制中提升动作连续性，同时保留异步推理带来的吞吐优势。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:13

## 2. [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206v1)

语言引导无人机导航不仅要理解指令，还要处理三维相对运动以及动作引发的视角和视觉变化。WarpGeo-VLA将几何基础模型的空间知识与VLA的视觉—指令先验结合，通过几何预测和视角变形，显式连接当前观察、执行动作与后续视图。该统一建模路径面向需要精确相对运动和视角变化的细粒度UAV导航，避免空间结构仅隐含在通用表征中；入选摘要未披露基准提升或实飞配置。

**为什么重要：** 把可预测的几何后果纳入VLA，有助于缩小图像到动作映射与三维空间推理之间的差距，为无人机精细导航及更广泛的视点相关操作提供思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:59

## 3. [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024v1)

现有VLA安全过滤通常在动作外部限制其对原策略的偏离，原动作一旦受阻，系统未必知道如何在满足约束的同时继续推进任务。DoS-VLA将经过优化的安全策略蒸馏进视觉语言动作模型，使安全约束与任务推进在策略内部协同学习，而非依赖运行时模块与主策略各自修正。研究目标是在保留VLA操作能力的同时改善受阻后的行为引导；当前材料未列出蒸馏成本、风险下降幅度或实验平台。

**为什么重要：** 将安全策略内化到VLA，可减少外部过滤器与任务策略相互掣肘的问题，为机器人操作在接近人类、障碍物或受限空间时提供更一致的行为依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:15

## 4. [Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations](https://arxiv.org/abs/2612.17334v1)

动捕手套和DexUMI式外骨骼能较低成本采集灵巧手运动学演示，但记录通常只有手部运动，缺少机器人真正执行所需的关节命令，接触施力时这一缺口尤其关键。论文提出生成式动作合成，从运动学演示推断机器人动作，尝试把人手或外骨骼示教转化为可执行控制信息。该方向旨在扩大灵巧操作数据来源、减少对机器人遥操作示教的依赖；现有摘要未说明推断精度、力控效果及适配的手部本体。

**为什么重要：** 若运动学示教能可靠转成执行动作，低成本人手演示便可进入机器人训练流程，缓解灵巧操作数据昂贵、跨本体采集困难与接触任务监督不足。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 5. [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172v1)

开放世界机器人智能体既需要任务泛化，也不能让显式推理拖慢实时执行。PyRUA-Coder 1.0从动作表示入手，指出文本动作与显式推理之间的耦合，并采用可执行代码表达机器人行为；相比孤立的末端执行器动作，代码可承载更完整的任务过程。该工作探索代码生成、执行与开放环境适应的统一路径，为减少长链显式推理等待提供思路，但输入材料未给出实时频率、任务成功率或支持的机器人接口。

**为什么重要：** 以可执行代码统一推理产物与机器人行为，可能改善开放世界智能体的响应速度和过程可检查性，也为复用软件工具链组织长程任务提供接口。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:37

## 6. [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072v1)

开发者在一台机器人上实现和调试任务时会积累大量经验，但跨本体、相机或场景迁移通常仍需补充数据并重新训练。该研究让编程智能体把本地经验蒸馏为显式、可检查的任务技能，再由另一智能体适配到不同机器人，而非直接搬运模型权重。其重点是把隐性调试过程变成可复用知识，降低逐台采数和更新模型的需求；现有摘要未披露技能表示形式、适配成功率或测试的机器人数量。

**为什么重要：** 可检查的显式技能为跨机器人复用工程经验提供轻量载体，若能稳定适配不同本体，将减少重复采数训练，并便于开发者审计和修改迁移过程。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:48

## 7. [DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering](https://arxiv.org/abs/2612.17331v1)

多指任务驱动操作不仅要到达目标，还需在最终姿态满足任务力旋量、摩擦锥和关节力矩约束，并覆盖抓取、运输、放置、释放与撤离全过程。DexReach以GPU加速生成全身抓取和接触感知运动，并加入在线安全过滤，避免仅检查浮动手部负载、却在机械臂逆运动学后失效。研究把接触可行性与无碰撞运动纳入同一规划链条，面向多指机械臂系统；输入材料未给出求解速度或实验成功率。

**为什么重要：** 将任务接触约束、全身运动与在线安全检查联动，可减少规划在逆运动学或执行阶段才失效的情况，推动多指操作从姿态到达走向完整任务闭环。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 8. [TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events](https://arxiv.org/abs/2612.17163v1)

机器人奖励模型可为强化学习、轨迹排序、演示筛选和失败检测提供密集反馈，但许多视觉语言奖励模型只使用粗粒度时间段或终局标签，难以监督中间物理交互。TouchMeter将奖励建模落到真实接触与交互事件上，使进度估计不只依赖外观变化，试图补足视觉结果与真实物理过程之间的监督缺口。该方法面向更可解释的操作过程反馈，并服务策略训练和离线数据质量控制；现有材料未列出事件标注方式及评测提升。

**为什么重要：** 以接触事件锚定奖励，可降低视觉相似却物理失败轨迹造成的误判，为强化学习、失败检测和演示筛选提供更贴近执行过程的监督信号。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:31

## 9. [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317v1)

人形机器人硬件形态快速分化，而现有全身运动跟踪器往往需要针对每台机器人单独训练。CanonMimic提出规范化接口，让单一策略吸收不同形态的运动跟踪经验，并以零样本方式迁移到训练时未见的人形机器人。研究重点是跨形态泛化，而非继续增加单机跟踪精度，目标是让新型号更快获得基础运动技能、降低逐机训练成本；入选摘要未提供跟踪误差、测试形态数量或动作类型。

**为什么重要：** 规范化接口把运动跟踪从逐机训练推向跨形态复用，若零样本迁移可靠，可缩短新型人形机器人的控制适配周期并降低动作数据与调参成本。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:57

## 10. [What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy](https://arxiv.org/abs/2612.17166v1)

在基于扩散策略的共享自主操作中，操作者通常通过运动引导表达意图，信息却只从人流向机器人，无效转向或把机器人引出训练分布的风险难以及时察觉。该研究反转部分信息流，利用引导扩散揭示策略内部的可行动作模式，让系统把自身能力与可行选择反馈给操作者。其目标是形成双向协同，而非要求人盲目修正机器人；当前材料未说明反馈界面、引导方式及用户实验结果。

**为什么重要：** 让机器人显式展示策略可支持的动作模式，可把共享自主从单向纠偏变为双向协商，帮助操作者避开分布外指令并提高人机意图沟通效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:32

## 11. [优必选新人形机器人演示模拟救援：单膝跪地搭人梯并抬担架](https://news.google.com/rss/articles/CBMiWEFVX3lxTE5sR3FEb3I3M3VOZ1JYSUc0Y0VUVFVQM3pRVElwYnhVSmVRV2tQTS1kZ0F2WEtSdXE4X3c4N2MtUk94NmVGd0NzdVJGVXdlZTFmRHczSkN4ZEE?oc=5)

优必选展示全新人形机器人的模拟救援能力，演示包括单膝跪地搭建人梯和抬担架等动作，将全身平衡、支撑姿态与协作配合放入救援情境检验。相比行走或舞蹈展示，这些动作更强调躯干、下肢与负载之间的协调，以及支撑姿态下的稳定控制。报道内容以模拟场景为主，未披露机器人型号、负载重量、动作成功率或自主程度，因此不能等同于真实灾害环境部署，但呈现了任务化全身控制的展示方向。

**为什么重要：** 跪地支撑、人梯与担架搬运把救援需求转化为全身接触和负重协调问题，可检验人形机器人能否从展示性运动走向任务导向的平衡与协作控制。

> 来源：驱动之家｜发布时间：2026-12-13 16:46

## 12. [它石智航称AWE3.5具身大模型持续释放泛化能力，定位通用智能基座](https://news.google.com/rss/articles/CBMiWEFVX3lxTFBsZWpQbGJaY2pVS2pOQ3QwZmlISnUwN3Rmay1IbG1kMEEzR0xWRFpLYldRQm5wMW5XM29UZ3BpT3d5WXE3T3M4b1d4Z2Z4Qll4eVJPVHVSaXk?oc=5)

它石智航披露AWE3.5具身大模型持续释放泛化能力，并将模型定位为可通用泛化、可信赖、可规模化的智能基座。此次进展的核心看点是同一具身模型能否复用操作能力，而非为每个场景单独堆叠策略；报道重点仍停留在模型能力释放，未列出完整基准结果、机器人本体配置或客户部署细节。其开放任务表现、失败恢复、跨场景稳定性及真实环境验证，将决定这次模型升级的实际研究与产业价值。

**为什么重要：** 同一具身模型的跨场景复用关系到通用操作能否规模化，但在缺少公开基准与部署细节时，仍需以开放任务和真实场景表现检验其泛化主张。

> 来源：证券时报｜发布时间：2026-12-13 13:22

## 13. [Comau借euroFMX与GRAIL项目推进电池制造和厂内物流工业AI](https://roboticsandautomationnews.com/2026/12/12/comau-advances-industrial-ai-in-battery-manufacturing-and-intralogistics/108623)

Comau通过欧洲研究项目euroFMX和GRAIL，把工业AI用于电池制造与厂内物流，并提供专业知识和验证设施。euroFMX试点将分析、优化电池电芯母排的激光焊接，以工业过程数据训练和验证自主AI智能体，同时覆盖追溯、循环经济与供应链流程；GRAIL则参与欧洲通用机器人基础模型研究，聚焦柔性厂内物流、自主配料和机器人操作。测试包括抓取未见物体及在动态环境安全导航，Comau将提供验证实验室，目标是在真实工况下验证并加快技术采用。

**为什么重要：** 两个项目把生成式AI、基础模型与焊接和物流现场验证结合，有助于检验机器人自主性在真实工业约束下的可靠性，而非停留在概念演示。

> 来源：Robotics & Automation News｜发布时间：2026-12-12 21:00

## 14. [The Verge：SpaceX与特斯拉合并设想为何告吹](https://news.google.com/rss/articles/CBMihgFBVV95cUxOUDZleGgtX3daTjR4NFdLME5pbWU2LVhZMmRsdXZ2c19Scm1qQWRUUnhHRzBmeld0SnJEUV9hd1N2X3BlZnZyRS1zb1V6a0thU0J5SjBubV96R3RLWWhEQUxKOVljWF9WVFBCMFozMEJFQkZYTnlicXQyb3ItSHVaQ0htaURnQQ?oc=5)

The Verge以《SpaceX与特斯拉合并为何告吹》为题，讨论两家公司合并设想未能推进的原因；但当前入选材料只有标题，未提供谈判时间、交易条款、涉及人物、双方回应或消息来源。能够确认的内容仅限于这篇报道关注SpaceX与特斯拉的公司层面安排，无法据此梳理合并方案如何变化，也不能判断其对机器人、自动驾驶或研发资源协同的影响，相关细节仍需以报道正文和企业正式披露为准。

**为什么重要：** 公司层面合并与资源安排可能影响机器人和自动驾驶研发协同，但当前材料信息不足，不能据此推断具身智能项目或产业合作的实际变化。

> 来源：The Verge｜发布时间：2026-12-12 23:00

## 15. [Aseon Labs研发机器人补给站，为自动驾驶出租车提供充电、清洁与检查](https://roboticsandautomationnews.com/2026/12/12/interview-with-aseon-labs-engineer-robotic-pit-stops-for-robotaxis/108604)

Aseon Labs正研发面向自动驾驶出租车队的机器人补给站，以机械臂、可更换工具、视觉和力反馈完成充电、清洁与检查，并适配不同车型配置。公司计划把服务舱设在车辆五分钟可达范围内，将每日三次保障造成的往返空驶由约三小时压至三十分钟，为每车每天释放约二点五小时运营时间。其门洛帕克实验室已有演示舱，计划2027年首次推出；上述收益仍为公司测算，尚无商业车队独立运营结果。

**为什么重要：** 把高频车辆保障前移到需求附近，可减少robotaxi空驶并提升可用时长，也为机械臂在非标车辆、力控接触和持续现场运维中的应用提出明确场景。

> 来源：Robotics & Automation News｜发布时间：2026-12-12 19:16

---

生成时间：2026-12-13T22:37:22+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
