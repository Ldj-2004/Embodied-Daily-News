# 具身智能日报｜2026-12-03

## 1. [Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations](https://arxiv.org/abs/2612.02385v1)

该研究关注视觉—语言—动作模型能否让普通公众有效教导机器人。现有VLA已可借助大规模专家示范学习通用机器人行为，并通过少样本微调适配新任务，但这些能力是否真正适用于背景、经验各异的用户仍缺乏研究。论文围绕VLA的实用性与数据采集接口展开用户研究，考察不同人群使用系统开展机器人教学的条件，为评估专家数据之外的机器人学习路径提供依据。

**为什么重要：** 它把VLA评估从模型能力扩展到真实用户与数据接口，有助于判断公众示教能否成为可扩展、可靠的机器人训练数据来源。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 02:35

## 2. [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290v1)

该论文提出GigaEvo-Robotics，一个面向长时程操作的智能体进化框架，旨在减少机器人控制器开发中反复调试、任务专属适配和能力复用的负担。系统把失败运行轨迹作为改进线索，通过迭代演化形成可复用技能，并面向长任务利用既有能力；研究同时在仿真和真实机器人上检验这一流程。其核心并非只优化单次任务表现，而是把失败经验转化为后续任务可调用的技能资产。

**为什么重要：** 该框架尝试打通失败诊断、策略迭代与技能复用，为降低长时程机器人系统的调试成本和跨任务开发门槛提供新路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 01:38

## 3. [How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation](https://arxiv.org/abs/2612.02116v1)

现有移动操作基准多以终态成功为核心，容易忽略机器人如何完成任务。该研究提出面向偏好对齐移动操作的评估思路，将家庭场景中的用户偏好纳入过程评价，例如物体如何选择和摆放，以及任务期间采取何种中间决策，而不只检查最后是否到位。论文据此考察任务执行方式与用户期望的一致程度，为比较同时涉及移动、操作与连续决策的系统提供更细致的视角。

**为什么重要：** 把过程偏好纳入移动操作评价，可推动家用机器人从任务完成转向合规、体贴地执行，并暴露单纯终态成功率掩盖的问题。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 00:04

## 4. [VLAI Robotics Future Power连续完成三轮融资，物理AI操作基座量产落地](https://news.google.com/rss/articles/CBMi2AJBVV95cUxNWmRTN19xZU9sUXZkSTE2aWpsWTBFb2pzUkl5NlZETE8xb3RKVm9YQ29pLWd5T0I2X1BVUjRPandrRk1qUnFUcV9tNF8wdkQ1QWtWLWlnWWhPUzl4alJiemF1dnZBUVVOMWk5cjVmZVBkODlUZnM5TWNjUUtwc3dfN0tDUDh0QVJuT2RhZkpnbWJJUjJyMXhoTXh6V3k2QjBZcmJkbzdrdmJZQXdXay1hUG53MmsyTnVRT19kaVV6bEhncWZvSmw1VDFOSUJvTXpLYUQxZEdfZnRxSlpzOVI0UnpQNFotTUhTUXpvdWZUX3BXU3FRNzY0cmktUlFFZU02NHc5VldpeFJxRVRSUWNzVFJtaXloNW5FVV9YLWdsR3J3dUdhVTF1Yno5MnU0LWl0WUpoZzN3U0ZoT0VTOUNpMU85OE0tREg3YWd6c0JnVl95dy14QUxiYw?oc=5)

VLAI Robotics Future Power宣布连续完成三轮融资，并披露其物理AI操作基座已进入量产落地阶段，覆盖超过70%的行业客户。现有信息将融资进展与产品商业化同步发布，显示该公司正同时推进资本补充和市场交付；但各轮融资金额、投资方、产品具体形态、量产规模及行业客户的统计口径均未披露，相关覆盖比例仍需结合公司后续材料理解。

**为什么重要：** 若量产与客户覆盖数据得到进一步验证，将为物理AI操作模型从演示走向商业交付提供观察样本，也反映资本对具身操作基础设施的投入。

> 来源：StreetInsider｜发布时间：2026-12-02 11:34

## 5. [Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2612.02433v1)

模仿学习已能让机器人从专家示范中完成多种操作，但长时程任务要求策略持续跟踪进度，并在执行过程中重新定位当前相关物体。Relate2Act因此引入关系条件策略，把对象之间的关系作为任务推进与操作依据，而非只依赖固定目标或局部视觉线索。该方法面向长时程操作中的阶段衔接与对象重新定位，旨在让策略持续判断当前应处理的对象及其关系，从而降低任务拉长后上下文丢失的影响。

**为什么重要：** 以对象关系显式支撑进度跟踪和目标重定位，有助于提升长时程模仿学习的结构化程度，为多阶段操作提供更可解释的决策依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 02:58

## 6. [北京加快具身智能商业落地，建设国家级人形机器人数据训练场与具身数据开源平台](https://news.google.com/rss/articles/CBMiS0FVX3lxTE1vczhIaVI5TldvMm5QbjJmWWthNXZ4Y2dJRTBHTFJJQU92SDJpaUpjby1OeHBocHg4TndORUxXS3BpUXMtMnhBM0x6UQ?oc=5)

北京提出加快具身智能商业落地，并建设国家级人形机器人数据训练场和具身数据开源平台。政策重点同时指向应用转化与数据基础设施：前者推动技术进入实际业务，后者为训练、验证和数据共享提供公共支撑。现有摘要未披露建设地点、投资规模、开放数据范围、参与机构及商业落地项目清单，因此目前可确认的是建设方向，尚不能据此推断平台投产时间或产业量化收益。

**为什么重要：** 训练场与开源平台若形成统一、可复用的数据供给，将降低具身模型采数与验证成本，并为人形机器人商业试点提供公共基础支撑。

> 来源：新浪网｜发布时间：2026-12-02 11:50

## 7. [SafeWorld与NVIDIA合作推进机器人安全测试](https://news.google.com/rss/articles/CBMiqAFBVV95cUxQdWJuZXFJWWxZQXZMelFONjBZMmpoNXFLSlk1X2ZBaVJTellIUUt3Y3hkRkpEYmc1empWa1c4Qy1WaW9qNkctQV9TZmdjSUN4QzdDcUZGSnFibFg5c3h1aXMtcUozR28wdDdTWldScmtYMkczM2I0UmpkQmRkc1FlY01JRFFOTlZjdFF1Zi1BeERUaDV6X0JOcHJqNFJOUE10NjNYdm9LYXA?oc=5)

SafeWorld宣布与NVIDIA合作，进一步推进机器人安全测试。现有信息可确认双方围绕测试环节建立协作，但尚未披露具体平台、适用机器人类型、测试指标、仿真与实机验证的分工，也没有合作期限或商业化安排。因而，该消息目前更适合作为机器人生态加强安全验证合作的信号，而不能据此推断其已经形成新的认证标准，或证明某类机器人通过了特定等级的安全测试。

**为什么重要：** 机器人走向真实环境部署需要可重复的安全验证，此次合作为观察测试工具、计算平台与部署流程如何衔接提供了产业案例。

> 来源：The Robot Report｜发布时间：2026-12-03 06:44

## 8. [FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation](https://arxiv.org/abs/2612.02196v1)

该研究指出，面向具身系统的场景流估计既要精确、具有真实尺度，又要能跨场景泛化，而现有方法难以同时满足三点。FoundationFlow是一种仅使用仿真数据训练的场景流模型，却在分布外数据上表现出较强能力，并采用简单、直接的零样本估计方式。其目标是把仿真中学到的运动表征迁移到未见场景，为机器人理解环境中物体与自身的三维运动提供统一的度量信息。

**为什么重要：** 无需目标场景再训练的度量场景流可缩小仿真到现实的感知落差，为具身系统的运动理解、避障与操作提供通用几何信号。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 00:47

## 9. [ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting](https://arxiv.org/abs/2612.02194v1)

灵巧重定向要求机器人手在形态与接触几何不同的情况下复现人的操作。仅靠运动学映射虽然能生成机器人指令，却往往难以保持示范中的物体运动，因此需要额外修正。ReDexT围绕残差策略学习这一修正量，并强调训练多样性对泛化的作用，使策略不只适配单一映射或有限接触条件；研究重点是检验多样化训练如何改善残差控制在灵巧重定向中的泛化表现。

**为什么重要：** 该研究把训练多样性与残差策略泛化直接联系起来，为跨手型、跨接触条件复现人类灵巧操作提供更可扩展的学习思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 00:46

## 10. [现代汽车支持的Motional在拉斯维加斯通过Uber推出无人驾驶机器人出租车](https://news.google.com/rss/articles/CBMitgFBVV95cUxQb3NpU0hsajl2VXJtVkY4YVdPbGg0S0Q5azlXa0FPdXl5Q3llZ3JiNTZmUkdyaHp3b0pObi1XVmVZYjlfSGxtaWtSX2ZLSm0tQmhEdlhhVTNsZkxET2dwOUFDN0dTMllqWVdBSlVTUTlQMTlKano0ajZ0TTI5cHEwVzh3QXdyc1dBV08tTHU5eG0wVEZTWWktdW9QZHpwbm9PalZmdDMwc2tITWMyUDRoamQ0MHdYdw?oc=5)

现代汽车支持的Motional在拉斯维加斯通过Uber推出无人驾驶机器人出租车服务，将自动驾驶车辆接入网约车平台的出行场景。现有摘要未披露投入车辆数量、服务覆盖区域、运营时段、是否配置车内安全人员及收费方式，也未给出订单或里程数据。因此，目前可确认的是Motional、Uber与拉斯维加斯这一落地组合，不能把该发布直接等同于无人出租车已实现大规模、无限制运营。

**为什么重要：** 该上线把自动驾驶系统接入真实打车需求，可检验无人驾驶车辆在派单、道路交互和持续运营中的可靠性及平台协同能力。

> 来源：Reuters｜发布时间：2026-12-02 21:05

## 11. [NVIDIA与AWS在Amazon EC2上正式提供Vera Rubin，推进智能体AI与物理AI](https://news.google.com/rss/articles/CBMingFBVV95cUxQb0tJZG0zaV82al9hN0ZfMU8zVHRSYmtpT0xJeUNsakZnY0w5Q3FCMTFZcEhwZ2FNS010bU54a2I4QUVldjctVFFhZUJRMlRzUS1nOUhTTEhyNjRYWk1OX05SSncycm1ac0FtY0VLR2RwOERucXl3OVdhbjFkYTV2QzM0Ym9ZMU96LVhBRThoSEttT3B3SDFoNDExV3Y1UQ?oc=5)

NVIDIA与AWS宣布，Vera Rubin已在Amazon EC2上进入正式可用阶段，并将该云基础设施的推进方向指向智能体AI和物理AI。现有信息未列出具体实例型号、开放区域、价格、性能测试或首批机器人客户，因此尚不能量化其训练加速和成本改善。对具身智能而言，可确认的进展是相关计算能力开始通过公有云提供，至于能否满足仿真、世界模型和机器人训练的特定需求，仍需实际工作负载验证。

**为什么重要：** 新计算平台经由公有云正式开放，可能降低物理AI团队获取高端算力的门槛，但其实际价值仍取决于机器人训练负载的性能与成本。

> 来源：NVIDIA Blog｜发布时间：2026-12-02 02:05

## 12. [CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](https://arxiv.org/abs/2612.02452v1)

交互式视频世界模型在视角变化和长时间探索后，常难保持场景身份与几何结构一致。CohereWorld提出强化学习后训练框架，引入两类互补机制，强化空间一致性和长时程一致性，让模型生成后续画面时持续保持既有场景状态。该工作面向可交互世界模型，不只追求单帧视觉质量，而是把多视角下的同一场景身份、几何稳定性与长时间连续探索纳入训练目标。

**为什么重要：** 更稳定的空间和长时程一致性可提升交互世界模型用于机器人想象、规划与训练的可信度，减少探索过程中的场景漂移。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 02:59

## 13. [LiRA-Bench: Fine-Grained Evaluation of Lighting Robustness and Augmentation for Robotic Manipulation](https://arxiv.org/abs/2612.02179v1)

现有机器人操作基准通常把光照仅视为粗粒度分布偏移，难以识别具体光照因素造成的失败，也不易判断训练时光照增强究竟改善了什么。LiRA-Bench提出细粒度评估框架，将光照鲁棒性与数据增强放在同一套分析中，用于拆解不同因素对操作策略的影响。该基准强调针对性诊断，而非只报告整体成功率，从而帮助研究者区分模型在照明变化下的具体薄弱环节及增强收益。

**为什么重要：** 细粒度光照诊断能让操作模型的失效原因和增强收益更可辨识，为家庭、工厂等复杂照明环境下的可靠部署提供评估依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 00:35

## 14. [PhysGenHOI: Physics-Conditioned Hand--Object Interaction Video Generation](https://arxiv.org/abs/2612.02329v1)

视频生成模型可以合成视觉上可信的手—物交互，但画面自然并不意味着物理过程成立。PhysGenHOI将物理条件引入手—物交互视频生成，关注物体被如何操作既取决于其物理属性，也取决于手与物体的交互方式。研究据此把物体属性、操作条件和视频演化联系起来，目标是避免把视觉相似误当作物理正确，使生成结果同时接受视觉外观与物理有效性的约束。

**为什么重要：** 物理有效的手物交互视频更适合作为操作学习与世界模型研究材料，可降低仅具外观真实感的数据对机器人策略训练的误导。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 01:59

## 15. [Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators](https://arxiv.org/abs/2612.02316v1)

选择性干预有望让一名操作员同时支持多台自主操作机器人，并在纠正过程中收集可用于策略学习的示范，但这要求操作员迅速理解场景、给出有效修正并及时响应。该研究围绕多自主机械臂人类监督的接口设计，梳理监督、介入与改进之间的关系，关注如何兼顾多任务场景理解和及时协助。其重点不是完全取消人工，而是把人的判断分配到最需要的时刻，并同时服务现场可靠性与后续策略学习。

**为什么重要：** 该接口研究把人工监管、异常纠正和示范采集合并考虑，为一人管理多台机器人及持续改进自主策略提供可落地的人机协同思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-02 01:51

---

生成时间：2026-12-03T06:53:57+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
