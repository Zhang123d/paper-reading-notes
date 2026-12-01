# Agent Skill 恶意检测 · 论文阅读笔记

当前重点阅读 **Agent Skill 的恶意检测**：关注技能说明、代码与配置如何共同形成恶意行为，以及检测方法怎样建立证据、控制误报并适应真实生态。

**14 篇精读笔记 · 46 项既往背景文献与工具 · 时间线与关系图**

## 当前重点：Agent Skill 恶意检测与相关防御

| 论文 | 会议 / 阅读版本 | 研究主题 | 核心贡献 | 阅读关注点 |
| --- | --- | --- | --- | --- |
| [SkillTrojan](skilltrojan/README.md) | ICML 2026 | 可执行技能后门、运行副作用、静态扫描 | 将正常任务正确性与运行副作用分别计分，并用原版技能检验效用变化。 | 答案正确时，怎样知道技能还执行了哪些操作？ |
| [Skill-Inject](skill-inject/README.md) | arXiv v3，2026 | Skill 提示注入、上下文授权、安全与效用评测 | 构建带任务与授权策略的 Skill 注入基准，提供攻击执行与正常任务完成的运行评测流程。 | 同一操作获准与被禁止时，Agent 能否分别正确执行和拒绝？ |
| [Seeing Is Not Screening](seeing-not-screening/README.md) | NeurIPS 2026（作者主页）；arXiv v1 | 多模态隐藏指令、跨模态分析、行为链推演 | 构造文档与图片协同的隐藏指令攻击，并提出多模态分析与行为链推演的扫描方法。 | 扫描器是否覆盖 Agent 能理解的全部材料？推演风险与实际执行证据有何区别？ |
| [SkillSieve](skillsieve/README.md) | arXiv v3，2026 | 分层检测、语义分析、多模型复核 | 将静态筛查、四维语义分析和多模型复核组成分层检测流程，按风险分配分析成本。 | 如何减少误报和模型调用，同时避免入口漏报与复核过度放行？ |
| [MalSkillBench](malskillbench/README.md) | arXiv v3，2026 | 运行验证、攻击分类、检测器评测 | 构建带标签的恶意 Skill 数据集，提供可复用的样本生成与沙箱验证流程。 | 恶意标签怎样通过沙箱核验？真实样本的构成如何改变检测器排名？ |
| [MaliciousSkillBench](malicious-skill-bench/README.md) | arXiv v1，2026 | 数据集整合、结构去重、跨来源评测 | 整合并去重多个来源的 Skill，建立可按恶意模板和来源分别隔离的评测基准。 | 换到未见来源后，恶意召回与正常误报如何变化？ |
| [MalSkills](malskills/README.md) | ASE 2026录用；arXiv v2 | 神经符号检测、跨文件依赖、恶意技能 | 提出基于 Skill 依赖图的神经符号检测方法，关联跨文件的敏感操作与数据流。 | 如何把说明、配置与脚本中的分散线索连成恶意行为证据？ |
| [Malicious Agent Skills](malicious-agent-skills/README.md) | USENIX Security 2026 | 行为验证、恶意标签、生态测量 | 结合静态筛查、沙箱验证和人工复核，构建真实恶意 Skill 样本集并分析其攻击策略。 | 如何从可疑模式确认故意恶意，并刻画攻击策略？ |
| [AttriGuard](attriguard/README.md) | USENIX Security 2026 | 间接提示注入、运行时防御、工具调用归因 | 提出工具调用归因防御，通过削弱外部指令后的影子重放识别可疑调用。 | 削弱外部内容的控制作用后，工具调用是否仍由用户任务支持？ |

后续笔记优先采用「**标题作者、论文代码与关键词 → 背景局限 → 切入与创新 → 技术手段 → 实验与结论**」的故事线，重点解释创新如何实现，尽量贴近原文并保留出处；优先保留核心框架图。

**2026-12-01 更新**：新增 SkillTrojan，结合原版技能对照、扫描放行率和工具调用分布，解读答案正确时仍可能发生的执行副作用。

**2026-11-18 更新**：新增 Skill-Inject，梳理注入—任务对、三类策略条件、容器执行与双目标判定，说明公开资源的使用方式及阅读版本的统计限制。

**2026-11-17 更新**：新增 Seeing Is Not Screening，解释 SkillCamo 的跨模态隐藏指令与 ExecScan 的行为链推演，区分扫描放行与实际攻击成功，并保留误报及统计口径限制。新增 SkillSieve，梳理静态筛查、四项语义分析与多模型复核，重点区分检测效果、误报代价和成本统计口径，并补充公开数据的复现边界。

**2026-11-04 更新**：更新 MalSkills、Malicious Agent Skills 图文笔记，并新增 AttriGuard，补充技术细节、实验解读与个人思考。

### 方向调整说明 · 2026-10-25

此前以大模型越狱攻防为主要阅读方向；从本次起，后续阅读重点调整为 **Agent Skill 恶意检测与智能体供应链安全**。已有越狱笔记及背景资料继续保留，作为理解提示注入、代理分析和检测对抗的基础。

## 既往研究背景：大模型越狱

**[大模型越狱：背景与历史研究](jailbreak-background/README.md)**

从已读论文的引言与相关工作出发，按年份汇总攻击、护栏和防御。核心贡献依据原文，出处保留论文名与 PDF 页码。

[研究时间线](jailbreak-background/README.md#timeline) · [核心文献表](jailbreak-background/README.md#literature) · [主要论文关系图](jailbreak-background/README.md#relations) · [文献索引](jailbreak-background/资料/文献索引.json)

## 既往精读：大模型越狱攻防

| 论文 | 会议 / 版本 | 研究主题 | 核心贡献 | 阅读关注点 |
| --- | --- | --- | --- | --- |
| [Causal Analyst](causal-analyst/README.md) | NDSS 2026 | 可读提示特征、因果图、越狱攻防 | 联合训练提示分类器与因果图学习器，并将图用于越狱提示改写和防御。 | 图结构、特征知识与额外训练的收益如何区分？ |
| [TRAP](trap/README.md) | arXiv v1，2026 | 黑盒越狱、策略树、经验复用 | 将越狱技巧组织成策略树，利用攻击反馈更新策略偏好并跨任务复用。 | 跨任务共享偏好是否实现了当前任务的策略匹配？ |
| [Best-of-N](best-of-n/README.md) | NeurIPS 2025 | 随机增强、多模态、查询预算 | 建立文本、图像和音频的随机增强越狱基线，量化成功率随查询预算的变化。 | 预算内至少成功一次与固定输入重复有效有何区别？ |
| [DUALBREACH](dualbreach/README.md) | NDSS 2026 | 双重越狱、本地代理、多目标优化 | 提出基于本地代理的多目标方法，同时针对外部护栏和语言模型优化同一条提示。 | 如何同时面对外部护栏与目标模型，并减少在线试探？ |
| [GCG](gcg/README.md) | arXiv v2，2023 | 对抗后缀、离散搜索、跨任务与跨模型迁移 | 提出梯度引导的离散后缀搜索方法，并验证生成的后缀可跨请求和部分模型迁移。 | 自动搜索的后缀，能否用于未见问题和陌生模型？ |

## 阅读路径

围绕当前方向，可先读 **[Malicious Agent Skills](malicious-agent-skills/README.md)**，了解真实生态中的恶意行为和标签证据。接着读 Guo 等人的 **[MalSkillBench](malskillbench/README.md)**，看生成样本如何通过沙箱验证，以及样本构成如何改变检测结果。Wang 等人的 **[MaliciousSkillBench](malicious-skill-bench/README.md)** 进一步讨论多来源整合、模板复用和来源隔离。**[MalSkills](malskills/README.md)** 讨论如何用依赖图连接跨文件证据，**[AttriGuard](attriguard/README.md)** 则关注工具执行前的行动归因。

接着可读 **[SkillSieve](skillsieve/README.md)**，比较安装前的分层检测如何分配模型调用、减少误报，以及入口漏报和复核过度放行的代价。

**[Seeing Is Not Screening](seeing-not-screening/README.md)** 将问题扩展到图片等资源：扫描器是否看到完整指令，以及多模态分析与模型推演能否弥补检测盲区。可与前述分层检测和沙箱验证方法对照阅读。

补充既往越狱基础时，可通过[背景表与关系图](jailbreak-background/README.md)建立全貌：**Causal Analyst** 关注提示特征与结果，**TRAP** 关注策略选择，**Best-of-N** 关注随机采样与预算，**DUALBREACH** 关注护栏与模型两道防线。

想理解自动化后缀搜索与迁移攻击的基础，可以从 **[GCG](gcg/README.md)** 开始，再与后续方法对照。

论文事实附原文出处，个人理解与评价在笔记中另行说明；图表来源见各篇说明。

欢迎通过 [Issue](https://github.com/Zhang123d/paper-reading-notes/issues) 补充文献或指出理解偏差，并附上原文页码以便核对。
