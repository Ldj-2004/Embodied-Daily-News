# 具身智能日报｜2026-12-14

## 1. [PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034v1)

PLAMI面向长时程机器人操作，针对视觉—语言—动作模型执行动作高效、却难以持续推理和从失败中恢复的问题展开研究。论文同时指出，通用智能体具备互补的推理与适应能力，但将其直接用于机器人控制仍面临衔接挑战，因此尝试把两类能力纳入更高效的操作智能体框架。其目标是在长任务中兼顾动作执行、进程推理与异常恢复，而非只优化单步控制。

**为什么重要：** 该工作直指长时程操作中执行效率与高层推理脱节的问题，为构建能纠错、能持续完成任务的机器人智能体提供思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-12 02:59

## 2. [EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)

EmbodiChain围绕物理AI的生成式仿真与模型学习展开，关注让系统同时理解物理世界如何演化，以及具身智能体如何在其中行动。论文认为，规模化这些能力需要多样且具有物理依据的经验，还需要支持预测等功能的计算模型。该研究因此把经验生成、世界动态建模与智能体行动学习放在同一问题框架下，探索面向物理AI的统一训练基础；输入摘要未给出系统模块、数据规模或具体实验结果。

**为什么重要：** 生成式仿真若与模型学习形成闭环，可扩充物理一致的具身经验，并为预测、行动和策略评估提供统一基础，降低真实采集压力。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 22:13

## 3. [A Generalist via Latent Actions for Real-World Robot Manipulation](https://arxiv.org/abs/2612.18079v1)

该论文研究借助潜在动作构建真实世界机器人操作通用模型，目标是让机器人能够在多样环境中可靠地辅助人类并代为完成任务。研究以视觉—语言—动作模型在通用操作上已展现的潜力为基础，将潜在动作作为连接操作知识与动作学习的关键方向，重点讨论从通用表征走向可执行操作的问题。输入摘要未披露模型结构、训练数据规模或实验结果，因此可确认的核心进展是这一通用操作学习路线及其真实应用定位。

**为什么重要：** 潜在动作路线关系到跨环境操作知识能否统一复用，为通用VLA减少对特定动作空间的依赖、推动真实机器人泛化提供研究方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 15:18

## 4. [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668v1)

Thinker-RSI是一种面向人形机器人的自我改进智能体框架，研究认为自主人形机器人除了多样运动技能，还必须具备推理、协调以及从经验中改进的能力。该框架将高层能力与机器人技能执行纳入统一的智能体系统，并以自我改进为核心组织任务经验，服务于更自主的人形机器人。现有摘要仅展示其统一高层能力的设计起点，未提供硬件平台、任务数量、技能范围或性能提升等数据。

**为什么重要：** 该框架把人形机器人的技能、推理与经验改进放到同一系统层，有助于研究持续自主学习能力，而不只是增加孤立动作技能。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 23:17

## 5. [Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627v1)

Lento 1.0面向实时通用机器人使用智能体，提出以最小完备接口降低控制延迟。论文指出，基于大型专有视觉语言模型的机器人使用智能体虽比专用视觉运动策略更具泛化性，却受远程API、冗长思维链代码等因素拖累，难以满足实时控制要求。该工作因此聚焦接口精简与执行效率，在保留通用任务能力的目标下重新组织模型与机器人之间的交互；输入摘要未列出速度提升、硬件配置或任务评测结果。

**为什么重要：** 实时性是通用智能体进入闭环机器人控制的关键门槛，最小完备接口为降低推理与通信开销提供了新的系统级设计思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 22:56

## 6. [Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models](https://arxiv.org/abs/2612.18243v1)

该论文提出基于潜在世界模型的未来上下文规划，核心思路是先想象更远未来，再决定下一步行动。研究针对长时程视觉规划中的两类矛盾：更长的动作条件轨迹会累积模型误差，而在较短时域内又难以匹配遥远目标。工作利用紧凑表征空间预测动作后果，并将远期目标信息与下一步规划联系起来，旨在减少短视决策，同时避免单纯延长预测轨迹带来的误差。摘要未提供具体基准成绩。

**为什么重要：** 未来上下文规划尝试同时缓解误差累积与目标短视，对依赖世界模型完成长时程导航和操作的机器人具有直接方法价值。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 17:47

## 7. [RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation](https://arxiv.org/abs/2612.18229v1)

RPGNav面向在线拓扑视觉—语言导航，引入参考路线进度引导，以补充逐步专家动作监督。该导航设定依靠结构化空间记忆支持长时程规划，但既有训练主要关注每一步是否模仿专家动作，虽能学习导航决策，却难以直接表达沿参考路线推进的整体进度。论文据此把路线进度作为额外规划依据，服务在线拓扑地图上的持续导航与目标推进，重点改善局部动作监督与长程任务目标之间的衔接。摘要未披露数据集和成功率。

**为什么重要：** 将路线进度纳入在线拓扑导航监督，有助于把局部决策与全局长程目标连接起来，为空间记忆和持续规划提供更明确的训练信号。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 17:36

## 8. [Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.19032v1)

Visual Thought Action Model研究如何将视频基础模型落地为可泛化的机器人操作能力，以利用其中可迁移的操作知识，降低对昂贵机器人示范数据的依赖。论文指出，强大的通用视频模型虽然能够理解和遵循视觉指令，但这种能力并不会自动转化为有效的闭环机器人控制。该工作因此围绕视频模型与动作执行之间的接地问题展开，尝试把视觉理解转化为可持续反馈、可执行的操作过程，面向跨任务泛化而非单一演示复现。摘要未给出实验数据。

**为什么重要：** 把视频基础模型的视觉知识接入闭环控制，有望扩大机器人操作数据来源，并为低成本迁移和跨场景泛化提供新的技术路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-12 02:59

## 9. [Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985v1)

该研究构建Echo-RoboWorld机器人数据平台，将动作条件视频世界模型适配到头戴相机视角，用于通用机器人数据生成与学习。论文强调，逼真的机器人视频本身并不能告诉学习者当时下发了哪些动作，也无法说明任务成功是否经过验证，因此仅依赖视觉真实感不足以形成可靠训练数据。平台以动作条件建模补足视频与控制及任务结果之间的联系，探索把世界模型转化为服务多种机器人学习需求的数据基础设施。输入摘要未提供数据规模或验证指标。

**为什么重要：** 动作标签与成功验证是机器人学习数据可信度的关键，该平台探索用世界模型补足这些信息，有助于提高合成数据的可训练性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-12 02:42

## 10. [$Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration](https://arxiv.org/abs/2612.18396v1)

$Σ$-0面向人形机器人灵巧全身操作，提出从任意来源示范中学习的方向。现有示范可来自不同全身控制器下的遥操作、可穿戴人体动捕以及公开在线数据集，但既有接口会把每段示范与其采集或控制方式绑定，限制跨来源复用。该研究试图解除这种绑定，让人形机器人能够统一利用异构示范学习全身协调与灵巧操作，为多源经验转化为可执行技能提供路径。摘要未披露模型结构、示范规模及评测结果。

**为什么重要：** 解除示范与采集接口的绑定可显著扩大人形机器人可用经验来源，对全身操作数据复用、技能迁移和规模化训练具有价值。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 20:01

## 11. [中信证券：OpenAI新模型落地机器人场景，物理AI供应链进入配置窗口](https://news.google.com/rss/articles/CBMidkFVX3lxTE5wal9FeTJPVERWQ2xlVkpnWUdIZWV3azNHQlhJUHZ6X0VHOXBPV1oxRi12akNRU1d0T3QtU0tvTVNZcXMyMXRjc3NTTzV5UWxPd0VuOGR5MGo4SmoxSWpLbF9fZmdZVVY3ZFhhWUgyVkdndmlIdXc?oc=5)

中信证券发布观点称，OpenAI新模型正进入机器人应用场景，并由此判断物理AI供应链进入配置窗口。现有材料仅保留这一投研结论，未说明新模型的名称、能力指标、落地机器人形态，也未列出具体供应链环节、受益企业或财务预测。因此，该消息可确认的核心是券商将模型进展、机器人场景与物理AI产业投资节奏联系起来，而非某款机器人已经完成商业部署。

**为什么重要：** 该观点把基础模型进展与物理AI供应链投资窗口相连，可作为观察机器人产业预期变化的参考，但不能据此判断实际落地规模。

> 来源：BigGo Finance｜发布时间：2026-12-14 11:35

## 12. [出版商称Meta曾计划扫描数百万本图书训练AI，或销毁实体书](https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning)

据Politico披露，Meta内部“Project Vellum”曾计划在数月内购买并扫描多达2000万本图书，以规避盗版语料争议；相关文件来自出版商和数百名作者对Meta的版权诉讼。另有文件显示，员工曾讨论两周内斥资8000万美元购买100万本书，并称相关行动开始影响全球扫描仪供应。Meta回应称法院已认定此类做法属于合理使用；是否销毁扫描后的图书尚不明确，但内部材料显示公司考虑过该方案。

**为什么重要：** 事件凸显通用模型训练数据的版权与合规成本，机器人基础模型若复用类似数据管线，也需将授权、来源和合理使用风险纳入研发治理。

> 来源：The Verge｜发布时间：2026-12-14 23:27

## 13. [OpenAI发布GPT-6.3 Astra，港股物理AI板块走强、Innovusion涨逾14%](https://news.google.com/rss/articles/CBMidkFVX3lxTE5VRzFjaUpCVzZ0Ylhyak5oNHVoTEI1RXdWNy1CcjdLYkUyTUhITFdCd3ViMXFMYndxTi1DNlluOHFCa2tLZE1fVmlRUTF4ejFjUWlCZjZZcDlqWnpGdTBSVndwZk1JYm1EYi0yaTlXVEt4SmZfRFE?oc=5)

BigGo Finance消息称，OpenAI发布GPT-6.3 Astra后，香港物理AI相关股票走强，其中Innovusion涨幅超过14%。现有材料仅能确认模型发布与板块行情被同时报道，未提供GPT-6.3 Astra的技术规格、机器人能力或开放方式，也未列出其他个股表现、上涨时段及成交数据。因此，该消息反映的是资本市场对物理AI题材的反应，不能直接视为相关公司已获得订单或机器人业务实现增长。

**为什么重要：** 该行情显示新模型发布可能迅速影响物理AI资产定价，但产业判断仍需区分短期市场情绪与机器人技术落地、客户订单及收入贡献。

> 来源：BigGo Finance｜发布时间：2026-12-14 16:55

## 14. [Xbox撤销因《GTA VI》粗俗成就名称误触发的账号封禁](https://www.theverge.com/games/1055594/microsoft-xbox-gta-6-profanity-achievement-ban)

微软正在撤销一批Xbox账号的临时封禁：玩家完成《GTA VI》第二章主线任务后，会自动解锁并分享名为“Tits Ass Drug Money”的成就，随后遭其他用户举报。自动审核系统未能识别被举报的是游戏成就通知而非玩家主动发言，导致部分账号被封两天、无法申诉，并留下可能累积至永久封禁的处罚记录。Xbox Support已承认误判，表示已发布修复并开始移除相关封禁。

**为什么重要：** 此事虽不直接涉及机器人，但其自动审核误判与申诉失效说明，具身系统部署同样需要语境识别、人工复核和可撤销的自动决策机制。

> 来源：The Verge｜发布时间：2026-12-14 18:36

## 15. [机器人餐饮配送服务在英国诺丁汉正式上线](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1RSklPYWVqZlRCZ0JETGY0Y1pzdUN3VW5lTk5XVk1KRS1zX0R5VmY0OS1CVkVWTWxSSy0zYmRIYzJVbWZqUmhOb2dlQ25GR1ZqclBFalJEU2d5WEU?oc=5)

BBC报道，一项机器人餐饮配送服务已在英国诺丁汉上线，标志着当地开始通过机器人提供餐食配送。现有材料未披露运营企业、机器人型号、投放数量、服务范围、配送时段、合作餐厅或收费方式，也没有说明其自主导航能力和远程人工介入机制。因此，目前可确认的进展仅是服务启动及所在城市，不能进一步推断其已覆盖全城、实现完全无人化或形成规模化商业运营。

**为什么重要：** 该上线消息为观察配送机器人进入真实城市服务提供了案例，但缺少车队规模、运行数据与运营方信息，商业成熟度仍待核实。

> 来源：BBC｜发布时间：2026-12-14 14:12

---

生成时间：2026-12-14T23:54:46+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
