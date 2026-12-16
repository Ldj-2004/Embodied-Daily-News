# 具身智能日报｜2026-12-16

## 1. [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](https://arxiv.org/abs/2612.24933v1)

通用机器人需要利用机器人演示之外的多样世界经验，HWM-0（Horizon World Model）因此将具身理解、世界预测与动作预测整合到统一世界模型中。其核心思路是让同一模型同时处理对环境与自身行为的理解、未来状态推演以及动作学习，为跨任务机器人学习提供共同基础，并探索通过扩大世界经验来源推动通用机器人能力扩展。报告将该统一建模路径作为规模化机器人学习的技术起点。

**为什么重要：** 统一世界模型把环境预测与动作学习置于同一框架，有助于减少对单一机器人演示数据的依赖，为通用具身策略的规模化训练提供新路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 01:26

## 2. [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999v1)

多指灵巧手以人手为参照，可直接复用为人手设计的工具与操作策略，被视为通用具身操作的重要末端执行器。该文围绕灵巧操作中的分层策略学习梳理研究现状并讨论未来方向，关注如何把复杂手部控制组织为不同层级的决策与学习问题，以发挥多指结构在工具使用和通用操作中的潜力，并为后续方法选择与研究规划提供参考。

**为什么重要：** 分层策略有望拆解多指灵巧手的复杂控制难题，为工具复用、跨任务操作和通用机器人末端执行器研究提供系统化参考。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 02:01

## 3. [Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors](https://arxiv.org/abs/2612.24864v1)

视觉—语言—动作模型已能完成多种视觉引导操作，但插入、按压等富接触任务不仅取决于机器人运动到哪里，还取决于施加多大力度，现有VLA在这类场景仍有困难。该研究提出仅依靠相机、无需力传感器的教学思路，让VLA学习富接触操作，目标是在保留视觉模型通用性的同时，降低接触任务对额外力觉硬件的依赖。

**为什么重要：** 相机方案若能覆盖插入与按压等接触任务，可降低力传感器带来的硬件和集成成本，推动VLA进入更精细的机器人装配与操作环节。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 00:49

## 4. [Predicting Semantic Latents for Robust and Efficient World-Action Models](https://arxiv.org/abs/2612.24777v1)

World-Action Models通过共同预测未来像素与机器人动作，将预训练视频生成模型用于机器人控制，但像素生成容易受光照、外观等与控制无关的因素干扰。该研究改为预测语义潜变量，构建更稳健、高效的世界—动作模型，使模型把容量集中于与任务相关的未来变化，而非逐项重建视觉细节，从而改善视频先验向动作学习迁移的方式。

**为什么重要：** 用语义潜变量替代易干扰的像素目标，可提升世界动作模型的控制相关性与训练效率，为视频生成先验服务机器人决策提供更稳健接口。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 00:13

## 5. [Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998v1)

世界动作模型借助视频生成器的物理先验学习机器人策略，通常联合预测未来视频和动作，却把两者之间的对应关系留给模型隐式学习；这一做法在较简单操作中可能足够，但难以充分支撑灵巧控制。该研究以物理表征为灵巧世界动作模型提供基础，显式连接视觉未来与动作学习，重点改善预测目标与控制信号相互脱节的问题，使视频物理先验更直接地服务于灵巧操作。

**为什么重要：** 显式建立物理表征、未来视频与动作之间的联系，有助于提高灵巧策略的可解释性和可迁移性，推动世界模型走向复杂手物交互。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 02:01

## 6. [Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video](https://arxiv.org/abs/2612.24835v1)

从人类第一视角视频扩展灵巧机器人学习，需要把原始RGB记录转化为逐帧对齐的监督信号，包括双手与头部相机的度量三维位姿，以及同一时间轴上的分手动作语言。Anneal用单一世界模型联合产出这些标注，将手部位姿、相机轨迹和动作语义统一到视频帧中，为从自然人类活动记录构建可用于灵巧操作学习的数据提供一体化路径。

**为什么重要：** 统一生成位姿、相机轨迹与动作语言，可降低第一视角视频转化为机器人监督数据的成本，为大规模灵巧操作模仿学习提供数据基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 00:37

## 7. [RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation](https://arxiv.org/abs/2612.24939v1)

编程智能体可在低成本、可重置的沙盒中反复测试程序，而机器人在真实场景试错往往代价高且不可逆。RehearseBot据此提出多智能体框架，先重建观察到的场景，再在物理沙盒中依据任务规范进行演练，让操作策略在执行前接受可重复的测试与修正，面向需要多步试错的智能体操作任务降低真实环境实验风险。

**为什么重要：** 把可重置沙盒和任务规范引入机器人智能体，可在真实执行前发现操作风险，降低实体试错成本，并为多步操作策略验证提供工程化路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 01:29

## 8. [Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention](https://arxiv.org/abs/2612.24820v1)

冻结的视觉—语言—动作策略一旦出现早期异常，上层机器人使用智能体需要及时介入，但现有监测方法在顺序执行场景仍有局限，早期失败因此难以识别。Smoke Before Fire面向这一缺口研究序列化VLA失败检测，把持续到来的执行信息用于判断风险，目标是在故障完全发生前发出可用信号，为上层智能体争取及时干预的时间，避免问题沿任务流程继续扩大。

**为什么重要：** 面向冻结VLA的序列早期预警可连接低层控制与上层智能体干预，减少失败扩大和实体损伤，是机器人自主系统安全部署的重要环节。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 00:32

## 9. [机器人公司CEO实测OpenAI Skydive：实时视频配合鼠标即可控制真实机械臂](https://news.google.com/rss/articles/CBMiVkFVX3lxTFA3T3MxWFRaQWJTTkpiOXpabGNHZXhiRENqanl0S3RIZXNwUDRpVzVKOVhsaVZUNzZMRjczeTZQQUVqTVhyZXBWWF9vOVNVaDMyRE9fenRn?oc=5)

BlockBeats报道，一家机器人公司的CEO实际测试了OpenAI的Skydive，用实时视频和鼠标点击控制真实机械臂，并将其评价为“这就是机器人基础模型”。展示重点在于把观看实时画面、指定目标与机械臂执行串成直接交互流程，呈现出以视觉画面和简单指针输入驱动设备的操作方式；现有材料未披露任务成功率、适配机型或产品开放时间。

**为什么重要：** 若实时视频与指针输入能够稳定映射为机械臂动作，将显著简化机器人交互和任务下发，为基础模型走向通用操作入口提供产品化参照。

> 来源：BlockBeats｜发布时间：2026-12-15 18:56

## 10. [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144v1)

real2sim视觉重建工具可以恢复物体形状，但外观不能唯一决定摩擦、质量分布等交互物理属性，导致数字模型未必能真实回应机器人操作。PokeBot提出低成本、易获取的解决框架，只需一部手机并主动轻戳物体，便面向仿真构建可用于物理交互的数字孪生，把便携采集与物理参数补全结合起来，缩小真实物体与仿真环境之间的差距。

**为什么重要：** 低成本补齐摩擦与质量分布等物理信息，可提升数字孪生对真实交互的还原度，降低real2sim数据采集门槛并改善仿真训练迁移。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 02:59

## 11. [Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator](https://arxiv.org/abs/2612.24847v1)

工业机械臂有望降低手术机器人研究的设备门槛，但整臂逆运动学会把姿态指令分配到冗余关节，在狭窄的多机器人工作空间中引发不期望的近端运动。该研究以七自由度工业机械臂为平台，提出腕部映射遥操作方案，把操作者的控制重点映射到腕部，探索在保留工业平台可及性的同时改善受限空间中的姿态控制，为手术机器人研究提供更易部署的实验路径。

**为什么重要：** 腕部映射有望抑制冗余关节带来的危险近端运动，让低成本工业机械臂更适合受限空间实验，扩宽手术机器人算法研究的硬件基础。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-12-16 00:42

## 12. [赛力斯发布物理AI品牌AIROB，并在超级工厂部署人形机器人](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPakNWb3ZrV1RERk41RlFGVEp1SllJTHJPX094eUNMV2RCaDF0ZExhZHZaSE8zcTZnek1acmhVMTVPYkEtWUx2RDFHcER6alVZZFNLdzNzR2x6dVIwa1RmSEtsdkF4dG5kT1hsSFVtVDd3LV92blBqUVF2NmZnSVpPNG90SV9TMDctQW1XNlk5NjlpSkdZSEFBM2h6VVlrQzh4TVV5d0p6V3pjZGFKSUVOSW9Wc2ZCZDVvb0p4bU9fYlN2dkJfQjdrdTE4U2ZaRGtxaU40Z2ppSWM?oc=5)

赛力斯发布物理AI品牌AIROB，并在其超级工厂部署人形机器人，将新品牌亮相与制造场景落地同步推进。已知信息表明，AIROB承载其物理AI业务方向，人形机器人则进入超级工厂这一生产环境；这形成了从品牌、技术方向到工厂应用的组合布局，但现有材料未给出机器人数量、具体工位、自主能力或后续量产安排。

**为什么重要：** 汽车品牌把物理AI与人形机器人部署放进同一制造体系，为整机量产、工厂数据采集和真实工位验证提供协同条件，也加剧产业落地竞争。

> 来源：Gasgoo｜发布时间：2026-12-15 15:03

## 13. [Boston Dynamics与Veho合作，将先进机器人技术引入包裹配送](https://news.google.com/rss/articles/CBMisAFBVV95cUxQTXR4cjRlaVlOV3VTUkJ5MjE1cHVIOXZCTkR5YUg2TVFTbVFFTjdyMi1oY2JYRXVpVWl6M05qeFJTYjEtWmdBdFZXRmZyQ2oybmdnU0tja0lkSkFjRjVCUHV4LUMweExSLU1xMFpKQ0stZjMyYng2OWpQQVBhd3ZkNnBRUUhoVEJmanU3STd2eHE0VXZ4VDkxaVo0amJnTy05UFd1TDhwQnVBZk5LY2d6Sw?oc=5)

Boston Dynamics宣布与包裹配送企业Veho合作，把先进机器人技术引入包裹配送流程，合作方向明确指向物流中的实际作业需求。双方将以Boston Dynamics的机器人研发能力与Veho的配送业务场景为结合点，探索机器人在包裹处理与配送体系中的应用；已提供材料未披露部署城市、机器人型号、订单规模、商业化时间表或双方具体分工。

**为什么重要：** 机器人企业与配送网络直接合作，可把技术研发对准真实包裹流和现场约束，为物流机器人验证商业价值、可靠性及运维模式提供场景。

> 来源：Boston Dynamics｜发布时间：2026-12-16 01:29

## 14. [Boston Dynamics计划在美国包裹配送场景部署Spot机器人](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9MMXFoOWo0ZHZKZUpXTTFkSjliUmZtSEJEZDNJSzlnZWI5Z3F4OFBMT3J5MXAyV0NQRlBwd1ViWHJJdmVEb1ZCMlRTcEU0azAzRHVYMWxIUTUxUQ?oc=5)

据韩联社报道，Boston Dynamics计划在美国包裹配送场景中部署Spot机器人，将这一机器人产品引入美国物流作业，应用目标直接落在包裹配送。报道所指向的重点是实际配送业务的部署安排，体现机器人企业与物流场景结合的方向；现有摘要没有说明首批投放数量、覆盖地区、承担的具体配送环节、人工配合方式或正式启用时间。

**为什么重要：** Spot进入美国包裹配送计划，为机器人落地提供真实物流检验场，也将推动行业评估其在高频任务中的可靠性、人机协作与部署成本。

> 来源：Yonhap News Agency｜发布时间：2026-12-16 12:56

## 15. [法院称欧盟有权审查小型交易，但在英伟达相关案件中行动过晚](https://news.google.com/rss/articles/CBMirwFBVV95cUxOTXhrMEJJNDd3R0ozdEZYWWRZQUFkdUg5bzlPd2lyenlCaXBrY2hWNTlpX016akRKb2o3UDZveVpXNUNhd2xfRGxLZEFZaFFMWHBaLXNwN2xNd2JwUHNkand4Xzh4MUVLSldud051cExGcUV2MnE4angwUjFkNlJtaldPU1JNZDYta3pRck1WTUhmV0tjNEFwZXZmeENFSGRSbER4TFNkYnhXd1RQRS13?oc=5)

法院表示，欧盟有权审查规模较小的交易，但在英伟达相关案件中采取行动过晚。该表态同时划出了两个边界：交易体量小并不当然排除欧盟竞争审查，监管机构可以介入；与此同时，审查权仍受程序与时间要求约束，英伟达案中的迟延影响欧盟据此推进处理。现有摘要未披露交易标的、涉案金额、判决对交易本身的直接影响及后续救济安排。

**为什么重要：** 该裁决强化小型科技交易的监管不确定性，可能影响AI芯片与机器人企业的并购、技术整合和投资节奏，具身产业需更重视合规时点。

> 来源：Reuters｜发布时间：2026-12-16 18:29

---

生成时间：2026-12-16T20:36:27+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
