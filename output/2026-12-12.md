# 具身智能日报｜2026-12-12

## 1. [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206v1)

该研究面向语言引导的无人机导航，关注如何把自然语言指令、三维运动及其视觉后果连接起来。论文指出，视觉—语言—动作模型与世界动作模型通常将空间结构隐式处理，难以充分支撑细粒度导航；因此提出几何预测式VLA，通过“视角变换—行动重思”的思路引入几何预测，使动作决策与导航观察建立更明确的空间联系。

**为什么重要：** 该工作把几何预测引入无人机VLA，为提升语言导航的空间理解、视角变化适应与细粒度控制能力提供了新的研究路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:59

## 2. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)

论文聚焦视觉—语言—动作策略推理延迟高、难以满足机器人实时控制的问题。现有异步动作分块方法可将VLA推理与机器人执行重叠，但每个新动作块仍依据开始规划时的状态生成，执行期间的环境变化难以及时反映。研究提出引入世界模型前瞻的实时VLA路线，希望利用预测信息弥补异步规划与当前状态之间的脱节，兼顾推理效率和动作响应。

**为什么重要：** 世界模型前瞻有望缓解异步VLA的状态滞后，对高频机器人控制、动态环境响应及大模型策略实机部署具有直接工程价值。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:13

## 3. [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024v1)

该研究关注VLA机器人操作中安全约束与任务性能难以兼顾的问题。论文指出，现有运行时安全过滤器通常执行几何约束，这类外部约束虽能介入动作，却未必能覆盖更广泛的安全策略。DoS-VLA因此采用蒸馏思路，将经过优化的安全策略融入视觉—语言—动作模型，使安全能力成为策略本身的一部分，而不是仅依赖执行阶段的外部拦截，目标是在保障安全的同时维持操作任务表现。

**为什么重要：** 将优化安全策略蒸馏进VLA，有助于减少外部过滤与任务策略的冲突，为灵巧操作和人机共存场景提供更内生的安全保障。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:15

## 4. [Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations](https://arxiv.org/abs/2612.17334v1)

论文面向灵巧手操作的数据采集与动作恢复问题。动捕手套和DexUMI式外骨骼采集的运动学示范，比机器人遥操作示范更容易、快速获得，但其只记录可观察的手部运动，并不直接包含机器人可执行动作。研究提出生成式动作合成，从这类运动学示范推断机器人动作，尝试把低成本采集的手部示范转化为可用于灵巧机器人学习的数据，弥合观测运动与控制指令之间的差距。

**为什么重要：** 若能把低成本运动学示范转化为机器人动作数据，将降低灵巧手示教门槛，并扩充跨采集方式的操作训练数据来源与多样性。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 5. [优必选跻身中东首只人形机器人ETF前十，中国核心资产权重居首](https://news.google.com/rss/articles/CBMijAFBVV95cUxPei1LcXVyTUc5bXBqbmxmZDh0aXhucVZvd3JiV0RWYlBhSkM0Ynp1U1I4V1E3eDdTelpRYm1qTklOWk9nQ2xSUkZMUF9XNEtpY1cwM3F3QzFtR20tTkpRWFA4eVJwZE9waHlwejFoN0gtV29IRFdpS3RBNFlSWXNweDRrcGI2WTVGbWV3Nw?oc=5)

优必选进入中东首只人形机器人ETF的前十大成份股，并在该指数的中国核心资产中占据最高权重。这一消息将中国人形机器人企业与中东市场的主题投资工具直接联系起来，体现其被纳入相关资产配置视野。现有信息主要聚焦指数权重和成份股排名，未披露ETF名称、具体权重、上市地点及资金规模，因而更适合作为资本市场关注度变化的信号，而非企业经营业绩的直接证明。

**为什么重要：** ETF成份与权重变化反映资本市场对中国人形机器人资产的定价和关注，有助于观察产业融资预期与国际化传播。

> 来源：Sohu｜发布时间：2026-12-12 10:48

## 6. [Weight Space Misfolding](https://arxiv.org/abs/2612.17230v1)

论文研究直接修改神经网络权重的权重空间编辑，这类方法可改变模型知识、行为与对齐。研究进一步关注由模型介导的权重空间操控，即权重空间编程或权重内注入，并以“权重空间误折叠”概括其研究主题，考察直接操控内部参数所带来的新问题。现有摘要突出了这类编辑对模型内部机制的介入，为理解其作用方式、能力边界与潜在风险提供讨论框架。

**为什么重要：** 随着模型被用于机器人策略，权重级编辑可能影响行为与对齐，该研究提醒业界审视内部参数修改带来的可靠性与安全问题。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:13

## 7. [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172v1)

论文关注机器人使用智能体如何同时满足实时执行与开放世界泛化这两项看似竞争的目标。作者认为，显式推理的需求与基于文本的动作表示存在内在联系，并据此提出PyRUA-Coder 1.0，探索实时开放世界机器人使用智能体的新路径。研究从动作表示这一基础环节重新审视二者矛盾，尝试在保留开放世界适应能力的同时降低实时执行负担，为机器人智能体的系统设计提供不同切入角度。

**为什么重要：** 该研究把实时性瓶颈与动作表示联系起来，为开放世界机器人智能体兼顾泛化、推理开销和在线执行提供了新的设计视角。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:37

## 8. [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072v1)

论文研究如何把开发者在机器人任务实现和调试中积累的本地经验迁移到新本体、相机或场景。作者指出，常见学习方法通常需要采集新数据并重新训练模型权重，迁移成本较高。该工作提出将本地经验转化为可迁移机器人技能，使经验不只服务于原机器人，而可面向“我的机器人到你的机器人”进行复用，重点探索减少对新数据和再训练依赖的技能转移方式。

**为什么重要：** 降低新本体、相机和场景下的数据与再训练需求，可加快机器人技能部署，并提升开发者调试经验在多平台间的复用价值。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 00:48

## 9. [DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering](https://arxiv.org/abs/2612.17331v1)

DexReach面向任务驱动的多指操作，研究生成全身抓取与接触感知运动，并配置GPU加速和在线安全过滤。其目标不仅是到达抓取姿态，还要让接触在摩擦锥和努力约束内维持规定任务力旋量，同时覆盖无碰撞获取、路径点搬运、容器放置等环节。该框架把接触可行性、全身运动生成与运行中安全检查结合，服务于复杂抓取及后续操作流程。

**为什么重要：** 把任务级接触约束、全身运动与在线安全过滤统一起来，可推动多指机器人从单次抓取走向搬运、放置等连续安全操作。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:59

## 10. [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317v1)

全身运动跟踪是人形机器人运动技能与控制的基础，但硬件形态快速多样化，使现有跟踪器仍需针对每台机器人训练。CanonMimic提出规范化接口，以单一策略支持对未见过人形机器人的零样本运动跟踪，试图通过统一接口处理不同本体。该研究的核心是跨本体泛化，而非为新型号重复建立专用控制器，从而降低人形机器人运动技能迁移的训练与适配负担。

**为什么重要：** 零样本跨本体跟踪可减少每台人形机器人的专属训练成本，为硬件快速迭代下的技能复用和统一控制接口提供重要支撑。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 02:57

## 11. [What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy](https://arxiv.org/abs/2612.17166v1)

共享自主中的扩散策略可让操作者通过运动引导表达操作意图，但既有范式主要是操作者向机器人单向传递信息。该研究反向关注“我的机器人能做什么”，利用引导式扩散揭示策略模式，让机器人策略具备的能力与可行动方向向操作者显现。其目标是在保留人类意图引导的同时补充机器人到人的信息反馈，为共享自主中的双向沟通与协同决策提供基础。

**为什么重要：** 让策略主动向操作者展示可行能力，有助于减少人机意图与机器人能力之间的错配，提升共享自主操作的透明度与协同效率。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-11 01:32

## 12. [优必选入列中东首只人形机器人ETF前十，机器人ETF天弘标的指数翻红](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9Nd19PUFA1WkxoNWpKU1hGanVyMm1Na3ZlS283Rnc3Z2lkMGJFZGIySU5icWNfWkdrTUVlVVJYSUdmWTUyUVhWenFOOWZhRTBObjhqbnpqNFI?oc=5)

优必选进入中东首只人形机器人ETF前十大成份股；与此同时，机器人ETF天弘（159770）的标的指数拉升翻红，申购接近2000万份，在深市同标的产品中位列第一。两条信息分别涉及海外主题指数中的中国人形机器人资产，以及境内机器人ETF的交易与申购表现。现有摘要未给出优必选具体权重、ETF行情区间和申购对应日期，不能据此推断公司订单、营收或技术进展。

**为什么重要：** 相关成份股与申购数据提供了观察人形机器人资本热度的窗口，但产业判断仍需与订单、交付和盈利等经营指标区分。

> 来源：Jiemian.com｜发布时间：2026-12-11 13:39

## 13. [物理AI规模化背后的隐性数据难题](https://news.google.com/rss/articles/CBMihwFBVV95cUxQejZvMTVweERlaV9TQm5KemJ2TTU2RkREU0k0OXAySWdjOWxnTVFGaG0weVZjdW5oOXNVXzdpUHpvQ1MxbTVrZ0ZEbEtlcG4zTjcyVXIzSzlQcndVT2RiT2ZqZEpUNGhVMUVjdWNsSkptZWtDS0FtZXh2ZGRTTHdPNnlpNkY1R1U?oc=5)

The Robot Report指出，机器人行业正面临“数据很多却难以支撑规模化”的隐性数据问题，物理AI基础设施需要随行业扩张而升级。相关播客第274期邀请LatentWorlds AI联合创始人兼CTO Alejandro Daniel Noel，讨论机器人集群数据的采集、同步检索、调试与训练复现，并将策略CI/CD和边云采集纳入部署后端，强调数据层对规模化落地的支撑。

**为什么重要：** 该讨论把行业焦点从模型规模延伸到数据闭环与部署后端，提示机器人企业同步建设可复现、可调试的数据基础设施能力。

> 来源：The Robot Report｜发布时间：2026-12-12 06:39

## 14. [LatentWorlds以DataCore构建物理AI机器人数据基础设施](https://www.therobotreport.com/the-hidden-data-problem-holding-back-physical-ai)

The Robot Report第274期播客对话LatentWorlds AI联合创始人兼CTO Alejandro Daniel Noel，聚焦物理AI规模化背后的数据基础设施。LatentWorlds面向机器人部署后端推出DataCore，覆盖机器人策略CI/CD、边缘到云端采集、同步检索，以及用于调试和训练的可复现数据集。Noel曾在苏黎世Google Cloud工作三年半，参与的产品已部署于全球数百万辆汽车，目前负责公司的机器学习工程与云基础设施开发。

**为什么重要：** 策略CI/CD、边云同步与可复现数据集直接影响机器人迭代和故障追溯，是物理AI从试点走向大规模机队运营的基础能力。

> 来源：The Robot Report｜发布时间：2026-12-12 06:37

## 15. [Helm.ai推出Open Box物理AI软件平台](https://news.google.com/rss/articles/CBMisgFBVV95cUxQTnNqUkZ4N1laNFNBTWpxdTl4TVdzeUpZLWNBN05CR0t1TGloZm1OYkU2RlcxQ2NYRDE2aXRzcU9tQUs0Z0xJbmVjQ2R2elJzX0dTYzl5SHhfaUZQZ2Y5UUpkazZ4VlY3Zm05RG81Vmk4WjVwTlVBbHEyaDNNakJiOVRKVW51bGdIOExraFk5OGstd1hkNmczZ0w0OWZibU5TV1VReUhYVkFIR20tOGJlZHBn?oc=5)

Helm.ai宣布推出Open Box物理AI软件平台，将新产品明确指向物理AI应用。现有资料只确认平台名称、发布主体和所属方向，尚未披露其功能模块、适配的机器人或车辆类型、开放接口、部署方式、客户及性能数据，因此不能进一步判断它覆盖感知、训练还是控制环节。此次发布表明Helm.ai正在以独立软件平台形式布局物理AI，但实际开放程度与商用进展仍待官方技术资料说明。

**为什么重要：** 新平台反映物理AI竞争正延伸至软件工具链，但其产业价值仍取决于开放接口、真实机器人适配和部署效果等后续证据。

> 来源：Robotics & Automation News｜发布时间：2026-12-12 02:01

---

生成时间：2026-12-12T23:43:11+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
