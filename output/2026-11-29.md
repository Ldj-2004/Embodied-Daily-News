# 具身智能日报｜2026-11-29

## 1. [Nav4Manip: From Navigation to Dexterous Mobile Manipulation through Co-Evolution](https://arxiv.org/abs/2611.34655v1)

论文面向复杂、非结构化环境中的灵巧移动操作，指出这类任务是机器人完成实用工作的基础，但现有系统仍受多项衔接问题制约。其中，导航结果对下游操作而言过于粗糙，难以直接满足精细控制的空间要求。Nav4Manip据此把导航与灵巧移动操作纳入协同进化框架，强调两类能力共同调整，而不是先独立完成导航、再把误差留给操作阶段处理。

**为什么重要：** 该研究把导航质量与精细操作直接联动，有助于移动机器人弥合从抵达目标附近到可靠执行任务之间的能力断层，并为全身协同系统设计提供参考。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:29

## 2. [Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778v1)

论文研究视觉语言模型充当机器人使用智能体时的支撑框架设计。这类智能体能够理解多样场景，并通过策略代码和工具控制机器人，但即使延长推理过程，仍难以准确预测三维夹爪位姿，暴露出场景理解与精确空间控制之间的落差。该大规模研究以harness为对象，关注模型、代码与工具应如何组织，为评估智能体机器人系统提供比单纯增加推理长度更具体的观察视角。

**为什么重要：** 该研究将评价焦点从单一模型能力扩展到智能体支撑框架，可帮助机器人研发者识别三维控制瓶颈，并更系统地选择代码、工具与推理组织方式。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 01:39

## 3. [Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs](https://arxiv.org/abs/2611.34914v1)

论文指出，视觉语言动作模型虽可作为低层控制器，却容易把物体应去往的位置绑定在训练时的场景布局上；当物体被移动或障碍物挡路时，机器人可能把物体送到错误位置，甚至发生碰撞。Cairn为此引入以物体为中心的三维轨迹先验，用来引导参数冻结的VLA，使运动目标与空间路径受到外部先验约束，同时保留既有低层控制模型，研究重点并非重新训练一套控制器。

**为什么重要：** 在不解冻底层模型的情况下注入物体级空间约束，可降低VLA适配新布局和障碍环境的改造成本，也有利于复用已有通用控制器。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 02:57

## 4. [FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation](https://arxiv.org/abs/2611.34884v1)

论文将灵巧性的核心归结为手指级控制，并指出既有灵巧操作与人—物交互生成方法很少允许用户明确指定交互应如何完成，五指手常被简化为夹爪式表达。FineDex尝试衔接细粒度人—物交互生成与人形机器人灵巧操作，把交互过程中的手部细节作为连接两类任务的桥梁，研究生成结果如何服务于更具体的五指操作描述与控制需求，也将交互生成的细粒度要求延伸到人形机器人操作侧。

**为什么重要：** 把手指级意图纳入人—物交互生成，有望提升人形机器人操作数据与任务描述的精细度，推动五指灵巧手从简单抓握走向可指定交互。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 02:40

## 5. [优必选发布全新一代工业人形机器人Walker S3](https://news.google.com/rss/articles/CBMipwFBVV95cUxQS2N6cFA5MlJ5dDRwcE00eHhLVnU1RTBWSHBpaTlneHRScVYxUXQ3SlRwcm9YbGFucXB6Nk1GcmdzNWhEeVE4R0c0UDRNMXRzN0RVcndNZVlHOUFILXJtVVZoQ2VsTkRRNjROY0V2UlEzclloYnMtbHVHTXk4aUR0N2F1anF4SFNZVm9MbGdqOVVWUVdYOHdYVUpEb2ZWeFFQWXBKYlRMTQ?oc=5)

优必选发布全新一代工业人形机器人Walker S3，产品明确面向工业应用。现有材料仅以报道关键词提及大模型、VLA、灵巧手、自由度和执行器，相关讨论覆盖任务智能、手部操作与本体硬件，但未给出这些模块的具体配置、性能指标或测试数据，也未披露量产节奏、客户部署和售价，因此目前可确认的进展主要是新品发布及其工业人形机器人定位。

**为什么重要：** 新一代工业机型将VLA、灵巧操作与执行器等议题放到同一产品语境中，可作为观察人形机器人技术整合与工业落地进展的后续线索。

> 来源：新浪财经_金融信息服务商｜发布时间：2026-11-29 15:58

## 6. [三星首款人形机器人原型拟于1月亮相CES，瞄准工厂与家庭应用](https://economictimes.indiatimes.com/industry/cons-products/electronics/samsung-joins-tesla-chinas-unitree-in-humanoid-robot-race-plans-january-debut-of-prototype-what-we-know/articleshow/136259000.cms)

三星电子已向董事会展示其首款人形机器人原型，并计划于1月在拉斯维加斯CES公开亮相。演示重点包括全身控制，以及利用手臂和双手抓取、操纵物体；公司7月设立的Robotics eXperience部门负责相关研发、长期战略与商业化。三星目标到2030年将人形机器人引入制造流程，同时探索家务和老年照护等消费场景，并将高可靠手部操作视为工厂部署的关键难点。

**为什么重要：** 三星的加入使人形机器人竞争进一步扩展至大型电子制造企业，其对手部可靠性和工厂成功率的强调，也凸显了工业部署远高于演示验证的门槛。

> 来源：economictimes.indiatimes.com｜发布时间：2026-11-29 12:15

## 7. [三星加入人形机器人竞赛，计划1月公开原型并推进制造业部署](https://news.google.com/rss/articles/CBMinAJBVV95cUxOdWtFd1RaZnZadkxlY1djUTZtMmJjeXJVWjF3Q1lCTEgwTmtYb1Rjd0tmQWNKNzRMUDkxRi1xSVk0aE96X2E5eTRwNXVSWFVwRXBBR0NjMFUtdkhzdkpQUWZTY240YW43MnU3Y1gtWFNxR1N3d3NURWl1Zl93bGNFV2V6VC1ILUpYckttQWxEUjB5NUFQaG84WTNoX0x4cWtNb05yTGxqeVgxclVFSzA1bkdsRUtlZHVfU2t6aTA0c2lETXlYcHd3S3RKbkQwQi1NX3ZvZGJ2bVVFekptbGxxbENRbkJ3cExBcFphS1lzaURJX0xTZ0tZTW5SZ1pfWXJZQTljR0Y2QktpMFU0MklyR2dld0tXbEh3ekltZdIBogJBVV95cUxNbnoxMjl4RjgzZE9VZGlfOF9ibXdidFBVN0pnRXpWdFhCaXE0bUVfOTVfNXV4ckRVYjJUTWJxaEcxNHZybDFkLXl0RW1ESXl3cXJDUFRvSVF1dm5HcjcwTXZoeUZkcThvZlhfN2lWQVJncjE4TzFGZjk1VUJhNzFnOU5jVThSOEhzWmFMMkd4X2c1OGtjQW5DZXlNa0VLcWZsWldxV2FHcVdhMm1NRDZtUEpIcmJSRXNOWUZ3M1I0ZHlfekt1TENrRUdKejQ4cThfWEU2TE5zSEZTQ1B4cFBwbGtlYjROX2hNckZUWGF6QnJBU3k5cFVyMUdHblNLMF9JeFp1UU1OSGd5SVh2Szlxc0NCNjZCVy0zWnpBWFplNl9tdw?oc=5)

据路透社报道，三星电子计划1月在拉斯维加斯CES公开首款人形机器人原型，此前已在首尔机器人研究中心向董事会演示。该原型展示全身控制及手臂、双手取放和操纵物体的能力，三星尤其关注工厂任务所需的高可靠手部操作。其RX部门于7月成立并直接向联席CEO TM Roh汇报；长期规划包括到2030年推动AI工厂并在制造流程引入人形机器人，也考虑家务与老年照护。

**为什么重要：** 该计划把消费电子巨头的研发、制造场景与机器人商业化结合起来，其全身控制和手部操纵进展将成为判断人形机器人工业竞争力的重要观察点。

> 来源：The Economic Times｜发布时间：2026-11-29 11:36

## 8. [Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics](https://arxiv.org/abs/2611.34644v1)

论文指出，许多具身世界模型在为RGB重建优化的潜空间中预测未来状态，这类目标并未显式优先保留与运动生成有关的物体级语义和几何信息。研究提出MotionRep视觉表示，将关注点从像素重建转向面向物体中心动力学的未来视觉表征，希望让世界模型所学内容更直接地描述物体及其运动相关信息，而非仅以画面还原质量作为表示学习导向，其核心差异在于表示学习的优化对象与用途。

**为什么重要：** 面向物体语义与几何学习未来表示，有助于减少世界模型只重画面还原、轻视运动信息的偏差，为下游运动预测与规划提供更适用的状态表征。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:24

## 9. [RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies](https://arxiv.org/abs/2611.34864v1)

论文关注VLA策略继承人类示范缓慢节奏的问题：如果直接以这些示范微调，策略在部署时也可能保持较低操作速度。RePace围绕示范加速进行推理，在微调之前处理示范速度，使提速成为训练数据与策略学习过程的一部分，而无需在部署阶段额外配置速度选择模块。该思路把执行效率前移到后训练准备环节，区别于运行时再调节速度的做法，研究重点是示范加速应如何被合理利用。

**为什么重要：** 把提速前移到示范处理和微调阶段，可减少部署端额外控制逻辑，为VLA在真实节拍要求下的效率优化提供一条较简洁的工程路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 02:30

## 10. [A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models](https://arxiv.org/abs/2611.34698v1)

论文指出，预训练VLA模型很少能一次性满足新平台的全部行为要求，而没有大规模部署机器人队伍的团队，往往又缺乏足够数据来修复由此暴露的失败。研究提出失败驱动的数据飞轮，用后训练阶段的失败案例牵引数据积累与模型迭代，使有限团队能够围绕实际缺陷组织改进，而不是先假定已经拥有覆盖新平台需求的大规模数据集，核心是让失败经验持续回到数据与训练流程。

**为什么重要：** 失败驱动迭代有助于中小团队把有限采集资源集中到真实短板，降低新平台适配对大规模机器人队伍和无条件扩充数据量的依赖。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:54

## 11. [RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution](https://arxiv.org/abs/2611.34675v1)

论文面向机器人在陌生环境中通过交互适应、习得新技能，并随练习提高执行效率的需求。现有VLA策略虽能提供高效控制，却常需要额外人类示范来弥补新技能学习上的不足。RoboEvo$^2$提出递归式机器人自我改进，将外部支撑框架与策略置于协同进化过程中，使技能获取和高效执行不再是彼此孤立的环节，并围绕交互后的持续提升组织系统，以递归方式展开后续改进。

**为什么重要：** 支撑框架与策略共同进化，连接了交互式技能学习和高效控制，为减少持续人工示范依赖、提升机器人长期自主适应能力提供研究方向。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:39

## 12. [Commit2Drive: Perception-Grounded Language Decisions as Commitments for Trajectory Planning in Vision-Language-Action Driving Models](https://arxiv.org/abs/2611.34614v1)

论文研究引入语言推理的端到端自动驾驶VLA。此类模型同时输出语言决策与行驶轨迹，因而比只给出轨迹的规划器更具可解释性，但现有方法中的语言决策与感知依据、后续轨迹之间仍存在衔接不足。Commit2Drive把由感知支撑的语言决策视为一种承诺，再用于约束轨迹规划，使“为何这样行驶”的解释与“实际如何行驶”建立更明确的联系，这一设计同时面向规划过程与解释一致性。

**为什么重要：** 将语言解释转化为感知可核验的规划承诺，有助于发现决策与轨迹脱节问题，对需要安全审查和行为追责的具身驾驶系统尤其重要。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:01

## 13. [BBC科技频道最新新闻与动态页面](https://news.google.com/rss/articles/CBMiTkFVX3lxTE92bUM4dFZnUmhXaUd3eEoxZDVXaFFKdktGMmQzeFBrNGhpb3BXMXBZSFVSRk1YR3gwY1NEVzZiTHAxWDQzRDRzOUlOc2I0QQ?oc=5)

BBC该条材料仅指向科技频道的最新新闻与更新页面，未给出具体报道标题、涉及企业、技术方案或事件进展，也无法确认其与具身智能或机器人产业的直接关联。现有摘要和正文均未补充可核实的产品、研发、融资或应用信息，因此只能将其记录为科技资讯入口，不能据此推断任何公司动态或技术结论；后续若需采用，仍须回到具体报道核验主体、时间与事实。

**为什么重要：** 该条缺少具体技术或产业事件，暂不能为具身智能研究提供可核实依据，仅适合作为后续查找和核验原始报道的线索，不宜据此形成产业判断。

> 来源：BBC｜发布时间：2026-11-29 15:38

## 14. [DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](https://arxiv.org/abs/2611.34671v1)

论文指出，扩展机器人学习需要同时具备逼真视觉观测与可靠动作监督的示范数据；仿真合成与现实环境存在明显视觉差距，而仅生成视频又难以完整满足机器人训练所需的数据条件。DemoFoundry结合编程智能体与生成式渲染，探索可规模化的照片级真实感机器人数据生产，将场景和流程构建能力与视觉生成结合起来，目标是在扩大数据量的同时保留动作监督这一关键要求，兼顾视觉真实性与训练可用性。

**为什么重要：** 若能让逼真视觉与可靠动作监督同步扩展，将缓解真实机器人示范昂贵和仿真视觉失真的双重约束，为VLA及操作策略训练提供更可复用的数据生产路径。

> 来源：arXiv Robotics｜VLA WM VLN Manipulation UAV｜发布时间：2026-11-26 00:37

## 15. [三星电子筹备首款人形机器人首秀，聚焦全身控制与手部操纵](https://news.google.com/rss/articles/CBMitAFBVV95cUxPLUJwYm81by1zNHIzak9HcVdjQ2cxLUloZXRPd1NmZFZvTXcySHhhbmpzaUYtdFlmelo2Q2JMWDNUajNudTNmcC0tZnM3d1FzemJacU9EdjRhTzRVVnEzVUlXeXZTZDhfdTZkUkx0Yk14a1ROcXpneFpfY3VOZW13em9YU3JKejYxallOTDVqeFhfVFIxWWNDM08tYUVnbzdyMUZHaTJ0UVhlNGFGLXowcnZZTVY?oc=5)

路透社称，三星电子正准备公开其首款人形机器人，原型已向董事会展示，计划1月在CES亮相。三星把全身运动和手部物体操纵作为研发重点，认为工厂应用要求机器人稳定抓取、转动并重新摆放物体；其RX部门统筹研发、长期战略和商业化。公司计划到2030年把工厂改造为AI驱动工厂并引入人形机器人，长期还考虑让消费机器人承担家务、协助老年人。原型尚未公开，三星拒绝对相关消息置评。

**为什么重要：** 三星从芯片和终端制造跨足人形机器人本体，并以自有工厂作为长期应用方向，将加强产业竞争，也为验证灵巧操作能否满足制造可靠性提供重要观察样本。

> 来源：Reuters｜发布时间：2026-11-29 11:31

---

生成时间：2026-11-29T16:55:45+08:00

本日报由自动化系统辅助整理，重要信息请以原始来源为准。
