# Phase 1 文献调研报告

2026-12-04 · 北京大学《机器学习》个人课程项目

## 本阶段完成了什么

覆盖了十类领域，登记 36 项文献或官方证据及对应 Benchmark 协议。三位研究角色并行核查论文和评分，主研究助理负责反方向查重与合并。输出包括 [文献数据库](../literature/papers.csv)、[Benchmark 对照表](../literature/benchmark-database.csv)、[十领域综述](../literature/literature-review.md) 和 [可复做检索记录](../literature/search-log.md)。数据同时含论文、预印本和少量官方榜单或仓库证据，证据类型逐行标明。

## 关键发现

| 公开证据 | 对课程选题的影响 |
| --- | --- |
| SCHEDBench 中，GPT-5.5 和 Gemini 3 Flash Preview 的全变体排程可行率是 **55.9% 和 29.5%**。另在匹配的 470 题上，GPT-5.5 的原文到全变体可行率为 **84.0% 到 61.5%**。两种协议独立解读。 | 短板现时可见，约束措辞和顺序扰动也已有求解器验证的近邻。 [原论文 §5.1](https://aclanthology.org/2026.findings-emnlp.852.pdf) |
| TreeCut 中，o3-mini 的零样本最坏分箱答幻率为 **44.0%**，加少样本示例后四档为 **2.4%–3.6%**，可答题正确率 100%。 | 基础删条件任务对提示方式敏感，单看零样本会高估延续研究的空间。 [原论文表 1–3](https://aclanthology.org/2025.acl-short.84.pdf) |
| CausalReasoningBenchmark 中，GPT-5.3 能正确选出识别策略标签的比例是 **81.0%**，完整规格正确率是 **37.9%**。该结果来自论文的单模型、带 Python 工具协议。 | 选择方法与正确应用识别条件值得分测。现有工作已经采用这一划分，跨模型差异仍待验证。 [原论文 §6、表 5](https://arxiv.org/html/2602.20571) |
| DeReLab 已对 **900** 个对话、**18,390** 个回合提供形式真值和确认、反驳、无关更新对照。HANDBOOK.md 中最佳参测配置的程序化严格通过率为 **36.2%**。 | 多轮规则更新仍有可测缺口；一般信念修订和长规则执行已有直接前例。 [DeReLab](https://aclanthology.org/2026.emnlp-main.1625/) · [HANDBOOK.md](https://arxiv.org/html/2607.25398) |
| CoRE 同协议下 GPT-5 的严格程序输出正确率 **87.91%**，中间状态探针 **64.93%**。NoLiMa 中 GPT-4.1 的短文与 128K 准确率分别为 **97.0%** 和 **64.7%**。 | 当评测从最终输出转向过程探针，或从字面检索转向隐式关联，分数仍有变化空间；已有任务需要作为复用或查重基线。 [CoRE 表 1](https://arxiv.org/html/2604.25399v1#S4.T1) · [NoLiMa 附录 E](https://arxiv.org/html/2502.05167) |

## 最值得优先查清的空白

第一优先排查**全局多解时，模型能否识别指定查询仍然唯一确定**。这个问题可以由有限域枚举给出真值，并与整体矛盾、整体唯一、查询确实欠定做匹配对照。对于欠定情况，独立评分器可以验证两份合法且查询值不同的解。现有公开资料分别覆盖删必要信息、生成可行排程、判断逻辑结论、以及反事实可识别性。**尚缺证据表明上述完整对照在这一场景具有新颖性，或近期模型确实在此处出错。** [TreeCut](https://aclanthology.org/2025.acl-short.84/) · [FOLIO](https://aclanthology.org/2024.emnlp-main.1229/) · [SCHEDBench](https://aclanthology.org/2026.findings-emnlp.852/) · [反事实识别性仓库](https://github.com/zackary-masri/counterfactual-identifiability-bench)

另外两条值得对照已有工作的线索是**带权限与作用域的规则撤销**和**能接受多种正确证书的最小充分证据**。前者可用状态机，后者可用小型证明图。可以分别与 DeReLab、DeltaLogic、HANDBOOK.md，以及 ProofWriter、ALCE 和 VERITYGATE 对照。 [DeltaLogic](https://arxiv.org/html/2604.02733) · [ProofWriter](https://aclanthology.org/2021.findings-acl.317/) · [ALCE](https://aclanthology.org/2023.emnlp-main.398/) · [VERITYGATE](https://arxiv.org/html/2610.00833v1)

## 反方意见

- 查询可识别性可能已经是已知逻辑分类的特例。在 FOLIO、自然语言 SAT、SQL 澄清工作或反事实识别代码中找到同样的交叉分箱及见证时，应撤回创新性判断。 [FOLIO](https://aclanthology.org/2024.emnlp-main.1229/) · [NL SAT](https://aclanthology.org/2024.acl-long.815/) · [CLARITY](https://aclanthology.org/2026.acl-industry.86/)
- 证书任务可能测到 JSON 格式、自然语言转写或搜索量。应先看给定结构表示与给定金标中间状态时的成绩。若差距主要发生在解析层，结论需限于该能力。
- 反事实仓库在宽松评分下的五模型配对结果已接近 100%，而严格拒答差异很大。换分母、允许的回答类型或提示就可能改变饱和结论。该证据来自仓库，出版信息待核。 [仓库对照输出](https://raw.githubusercontent.com/zackary-masri/counterfactual-identifiability-bench/69dcc92eb5d3df13a463079de5d44fdcb2cc3121/runs_scenarios/compare_output.txt)

## 状态和下一次人类决策

- **已验证** 论文报告的主要分数、各自协议、代表性近邻和数据入口。项目级 Skill 已由桌面 app-server 实测发现。 [环境报告](phase_0_environment.md)
- **初步支持** 小规模、由程序给真值且有成对控制的诊断题符合课程资源。
- **尚未验证** 三个狭窄切口的创新性、模型差异和数据质量；本轮无模型 API 或本地推理。
- **存在争议** 饱和判定依赖提示和评分协议，部分结果仍来自较旧模型。检索是有边界的范围综述，2026 证据优先覆盖近邻，部分领域没有全量榜单。
- **已排除** 将一般排程扰动、基础删条件算术拒答、普通信念修订、单针检索或主观长证明评分直接作为本次项目切入点。

建议下一轮按上述优先级完善最近邻矩阵，再形成用户要求的 5–10 个可检验方向。当前资源范围适合保留有限域和程序可核验的设计。Phase 2 尚未开始，本轮无需批准 API。最终选题和正式构建由你决定。 [决策记录](decisions-needed.md)
