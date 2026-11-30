# 具身智能日报｜2026-11-30

## 1. [Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots](https://arxiv.org/abs/2611.37799v1)

该研究聚焦人形机器人的全身导航，指出这一通用具身智能载体仍大量沿用轮式与四足平台的解耦控制范式。论文重新审视导航中各模块被分开处理的设计，既承认模块化方案便于扩展优化，也把讨论推进到如何结合人形机器人的全身运动能力，为区别于既有平台的导航方法提供研究视角，核心问题是导航设计是否仍应沿用其他机器人平台的控制分工。

**为什么重要：** 该议题有助于打破人形机器人导航对轮式、四足方案的依赖，推动感知、规划与全身运动协同，为通用具身智能研究和复杂场景自主移动提供基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 01:32

## 2. [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](https://arxiv.org/abs/2611.37948v1)

CogACT2针对通用机器人操作中模型持续复杂化的趋势，回到简洁的视觉—语言—动作模型及其预训练。研究将强性能与可泛化操作作为目标，讨论在引入多样先验和更宽建模框架之外，如何通过预训练提升VLA能力，重点落在通用操作技能的跨任务适用性，也为评估模型复杂度与实际收益提供一个更简洁的研究参照。

**为什么重要：** 若简洁模型经预训练即可增强泛化，便能降低通用操作系统的模型复杂度，并为VLA研究判断参数扩张、先验引入是否必要提供实验依据。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 02:59

## 3. [ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision](https://arxiv.org/abs/2611.37854v1)

ALV面向人形机器人的全身智能，提出从动作、语言到视觉的反向推进思路，与常见由视觉和语言生成动作的路线形成对照。研究背景是VLA与世界—动作模型依靠大规模示范提升操作能力，但人形全身示范稀缺，且运动数据可能并不完美，因此需要重新组织全身能力的建模与学习路径，使动作侧信息成为理解语言和视觉的起点。

**为什么重要：** 该方向围绕全身示范稀缺这一核心瓶颈，探索动作先行的学习路径，可能降低人形机器人数据采集压力，并促进全身感知、语言理解与操作协同研究。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 02:11

## 4. [Metric-VLA: Closing the Loop Between 3D Object Pose and Action](https://arxiv.org/abs/2611.37830v1)

Metric-VLA关注VLA策略执行度量指令时的短板，例如“把瓶子向右移动10厘米”。现有策略虽能从大规模任务数据中学习多样操作技能，却难以把精确距离要求转化为动作；该研究将三维物体位姿与动作置于闭环联系中，探索让机器人依据可度量的空间状态完成操作，而非只理解任务语义，研究对象因此同时涉及物体空间估计与动作执行之间的反馈关系。

**为什么重要：** 度量指令执行能力关系机器人操作的精度与可控性，将三维位姿反馈接入动作闭环，可推动VLA从语义层面的任务完成走向可验证的空间控制。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 01:53

## 5. [Propeller Damage Detection: Adapting Models to Diverse UAV Sizes](https://arxiv.org/abs/2611.37770v1)

该研究提出无人机螺旋桨损伤检测模型的训练方法，并面向不同尺寸无人机之间的迁移使用进行改造。其核心是新的领域适配方法：先形成螺旋桨损伤检测能力，再调整模型以适配机型尺寸变化，研究重点是减少检测模型对单一无人机规格的依赖，服务多尺寸平台上的损伤识别，并将模型训练与跨规格适配放在同一套方法流程中考察。

**为什么重要：** 螺旋桨状态直接影响无人机运行安全，可跨尺寸适配的损伤检测方法有助于降低逐机型开发成本，提升自主巡检、故障维护与机队管理能力。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 01:10

## 6. [RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation](https://arxiv.org/abs/2611.37700v1)

RoboHome面向具身智能的长时程移动操作，提供全屋仿真场景与数据生成方案。针对真实机器人采集此类数据成本高的问题，研究把自动生成整户家庭场景和运动操作轨迹作为重点，使场景构建与轨迹生产能够服务长时程任务及大规模预训练，为机器人连续移动并完成操作提供仿真数据基础，形成从环境到轨迹的数据供给流程。

**为什么重要：** 自动化的全屋场景与轨迹生成可缓解真实采集瓶颈，为长时程移动操作策略的训练、评测和规模化预训练提供可扩展数据来源与任务环境。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 00:22

## 7. [Parvulus: A 10M-Scale World Action Model for Robot Manipulation](https://arxiv.org/abs/2611.37870v1)

Parvulus是一款千万参数规模的世界动作模型，面向视觉机器人操作，研究背景是相关系统日益依赖数十亿参数模型。论文指出标准模仿学习对模型容量的利用并不充分，并展示潜在物理关联对策略表征的改善作用，以小规模模型探索物理信息与动作学习的结合，为高效操作策略提供另一种建模路径，也把模型规模、表征质量和容量效率放在同一讨论中。

**为什么重要：** 千万级世界动作模型若能有效利用物理信息，将为资源受限机器人提供轻量选择，也能推动研究重新审视模仿学习的容量效率与模型规模取舍。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 02:24

## 8. [宇树机器人将进驻Yijing门店，特斯拉收购德国设备商为Optimus量产铺路](https://news.google.com/rss/articles/CBMidkFVX3lxTE9LRHV2Zlc2RTdIOTg1d2VZbEdTOURWeVhxbEtTZEFCNGFrNVhGTjQxV192WVFXVlpsUVlpRDluRnc0R1I0dnZUMERfRko2QVI5V01rRWl0UHBsdTZ3bmZ0VWRmM0pwN0RCZmQ1VUw5eWhmcmN5YVE?oc=5)

报道同时披露宇树机器人与特斯拉Optimus的两项产业化进展：宇树机器人计划进入Yijing门店，把机器人带到线下零售场景；特斯拉则收购一家德国设备制造商，为Optimus量产铺路。现有信息未披露入驻门店数量、机器人型号与时间表，也未给出交易金额及所购设备的具体用途，两项进展分别指向应用场景落地和制造能力建设。

**为什么重要：** 门店入驻与量产设备布局分别对应机器人的商业场景和制造环节，为观察产品交付、真实运营及规模化生产进程提供两条产业化线索。

> 来源：BigGo Finance｜发布时间：2026-11-30 15:07

## 9. [优必选发布工业人形机器人Walker S3，融合VLA大模型与纯视觉空间智能](https://news.google.com/rss/articles/CBMinwFBVV95cUxQdmQ4UGhSc1VtUE54UmN4SGhRazBGNG9ITlV5VFo1aFBuMnkxWElQNjE2N2dwYjA4Y0cyME1fRGxGdEk1ZzhJSzB1MWc0RHFfS1Y5b182NlotSlk4ZlE0STRMWHVINk9rVGlNN1d1UzVtejFFV0FVUnNQRGwzTUJ1czZ3Z2tINkZHWnNPZ1dJX3ZEZ01KaG1PZi0yNXdsUkE?oc=5)

优必选发布工业人形机器人Walker S3，产品方案融合视觉—语言—动作（VLA）大模型与纯视觉空间智能路线。按照发布信息，新机型面向工业场景，将多模态模型能力与基于视觉的空间感知结合；现有摘要未披露其负载、自由度、部署工厂、量产计划或测试指标，因此可确认的重点是型号更新及其技术组合，而非具体性能提升。

**为什么重要：** Walker S3体现工业人形机器人将VLA任务理解与纯视觉空间感知结合的产品路线，其产业价值仍需由工厂部署、稳定运行与操作指标验证。

> 来源：Sohu｜发布时间：2026-11-30 02:37

## 10. [技嘉追溯被曝现身中国的受限英伟达芯片，线索指向马来西亚客户](https://news.google.com/rss/articles/CBMivAFBVV95cUxQTERyVW5SQ2FCNVJFTE1qd09TUWNCd3hzMFVCVVlCeDJ4MWdLR2l1bjFiLW8wLXZkaXlSMUZXX1ZMYmsyUFNMRlkwU1VGckEwdEpta1pyYVUzOXlrZGRua1FUbUhYRndVeGUzVXRkcWdUVW1qNEF4dDhVOHRzOVppX1hMdHBMbnhLTEw5RHR0X0s3Q2wwS3docU8wSTZ4QjJZTXVxQjBTOHNSdWZSa0JGeDNNWkxwVHIzUXpMTQ?oc=5)

台湾技嘉对据报道出现在中国的受限英伟达芯片展开追溯，并将线索定位到一名马来西亚客户。报道聚焦受限制芯片的流向与供应链核查，现有摘要未说明涉及芯片型号、数量、交易方式，也未给出相关客户是否违规或各方调查结论，因此不宜把追溯结果直接等同于最终责任认定。

**为什么重要：** AI芯片流向核查反映高性能算力供应的合规约束，机器人企业需关注训练与部署硬件的采购连续性、替代方案及跨境供应链风险。

> 来源：Reuters｜发布时间：2026-11-30 08:32

## 11. [越中合资企业启用汽车工厂，并开建芯片与机器人工厂](https://news.google.com/rss/articles/CBMixgFBVV95cUxORHh2X1Q0cG9MMW91ZHVKRHhIWFV2VGFJYXlnUGVZZGNTSWJJSk8zSXlvdzI3N0JYcTRFOWFENUwtSGpFQk5hZEtsLUd4dWVJZkNxVVU2YjR0c25idXN0S1lwcnJFdmdES1Zzc3h3ajdJRU1KbzdRY1hmOTM2amJxSEVXeTNUbHZ3b2Y4TXZuSEljcnQyR0VMNWpmSDlWWEQ1SU1ReG43ZXZHcWgzd1RFTk11aTctODEyY0RVRS1BZXRwSHl4cEE?oc=5)

一家越中合资企业启动汽车工厂运营，并开始建设芯片与机器人工厂，形成汽车制造、半导体和机器人相关产能的并行布局。报道同时涉及投产与开工两个阶段：汽车工厂已经启用，芯片和机器人项目仍处建设起步；现有摘要未披露企业名称、投资金额、选址、产能、产品类型及投产时间，无法进一步判断机器人项目的业务重心。

**为什么重要：** 汽车、芯片与机器人产能协同建设，可能影响区域机器人制造和零部件供给，但其产业贡献仍取决于后续投资、产品定位与量产进度。

> 来源：Reuters｜发布时间：2026-11-30 10:07

## 12. [网络星期一游戏本优惠盘点：RTX 50系列机型覆盖入门到高端，1100美元起](https://www.theverge.com/gadgets/1045627/black-friday-cyber-monday-gaming-laptop-deals-nvidia-rtx-hp-asus-acer)

The Verge按GPU档位梳理网络星期一游戏本优惠，筛选范围集中在英伟达RTX 50系列，从适合1080p中低设置的RTX 5050到高端RTX 5090，并提醒读者勿被低价旧款RTX 40或30系列吸引。入门示例Acer Nitro V 16英特尔版由1700美元降至1100美元，优惠35%；作者认为部分机型虽在续航、触控板和做工上并不突出，但以GPU配置与价格作为主要取舍依据。

**为什么重要：** 这类GPU价格信息可为机器人团队的本地仿真、模型推理和开发设备采购提供参考，但消费级游戏本并不等同于专业机器人训练与部署方案。

> 来源：The Verge｜发布时间：2026-11-30 01:17

## 13. [COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields](https://arxiv.org/abs/2611.37941v1)

COMPASS面向同时需要推理与灵巧操作的日常任务，以“编译任务场”连接智能体式推理和灵巧策略。研究列举的挑战包括理解含糊指令、从相似干扰物中辨认目标、持续跟踪任务进度及规划物体空间布局，同时还要完成精确协调的动作；其关注点是把高层任务理解与底层操作能力放进同一问题框架，而非将两类要求彼此割裂。

**为什么重要：** 该研究直指长程操作中的认知与控制断层，若能衔接模糊任务推理和精细动作，可提升机器人在真实杂乱场景中的自主规划与任务完成能力。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 02:58

## 14. [Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models](https://arxiv.org/abs/2611.37740v1)

该研究比较并衔接有限元法（FEM）、光滑粒子流体动力学（SPH）与弹簧正则化SPH模型，面向可变形物体的机器人抓取仿真。食品处理和包装等任务需要准确模拟物体形变；FEM虽广泛用于固体力学和抓取仿真，却受固定网格连接限制。论文围绕稳定性与灵活性的平衡展开，为不同形变建模方式服务抓取研究提供比较视角。

**为什么重要：** 更稳定且灵活的可变形物体仿真，有助于食品、包装等机器人在虚拟环境中训练和评估抓取策略，降低直接实物试验的难度与成本。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 00:51

## 15. [Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving](https://arxiv.org/abs/2611.37909v1)

Pisco Sour面向端到端驾驶，将蒸馏与人类示范结合，回应单纯模仿驾驶日志的闭环部署问题。由于训练策略受记录状态覆盖范围限制，模型遇到日志未充分覆盖的情况时容易累积误差；研究因此关注闭环训练与示范学习的互补，把策略蒸馏纳入端到端驾驶学习过程，以探讨如何改善闭环执行，并针对模仿学习部署时的误差累积展开方法设计。

**为什么重要：** 将蒸馏、示范与闭环训练联系起来，有助于缓解模仿驾驶的状态分布偏移，为自动驾驶及移动机器人策略的稳定部署和安全验证提供思路。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-28 02:50

---

生成时间：2026-11-30T18:01:52+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
