# Phase 1 检索与筛选记录

检索日期 2026-12-04（东京）。本轮是范围综述，目标是比较十类任务的测量方法与公开证据。查询以近三年为主，保留 CLadder 等必要经典对照。检索结果采用目的抽样，覆盖代表性工作、近年工作与最接近初始假设的工作。索引返回结果未做全量去重统计，无法用本文献样本估计某类研究的发表数量。

## 策略与复做方法

第 1 轮用各领域的任务关键词发现论文，通过 arXiv 和 ACL Anthology 正文核对实验，再用作者官方仓库和 Hugging Face 核实资产。第 2 轮用可能击穿创新性的关键词反向检索，并回查近邻正文。Crossref 复做方式为 GET `https://api.crossref.org/works`，参数 `query.bibliographic=<查询>`、`filter=from-pub-date:2025-01-01,until-pub-date:2026-12-04`，每个下列主体查询看前 5 条，排除领域不相关结果。索引只提供线索。成绩取论文正文、附录或官方作者数据，第三方转载不进入成绩表。

| 范围 | 实际使用的关键词或入口 |
| --- | --- |
| 数学与逻辑 | GSM-Symbolic、Proof or Bluff、math reasoning saturation 2026 |
| 约束与组合优化 | constraint satisfaction unsatisfiable multiple solutions LLM 2026、SCHEDBench、ZebraLogic |
| 因果与统计 | CLadder、causal reasoning benchmark、统计推断与因果识别近邻 |
| 信息不足 | ill posed math underdetermined target unanswerable LLM 2026、TreeCut、AbstentionBench、CLARITY |
| 长上下文 | RULER、NoLiMa，按短长上下文、显式与隐式检索对照 |
| 多轮更新 | multiround belief revision state tracking LLM 2026、Multi-IF、Lost in Conversation、DiscoTrack、Multi-Constraint State Tracking with Negation |
| 语义鲁棒性 | GSM-Symbolic、SCHEDBench、controlled semantic perturbations |
| 反事实 | counterfactual structural causal model LLM 2026、CLadder rung 3、counterfactual identifiability |
| 复杂指令 | IFBench、IFScale、RIFT，重点区分不同单位的准确率 |
| 扩展 | 程序语义、证据定位、时间区间约束，重点核查 2026 工作 |

OpenAlex 和 Semantic Scholar 在工作组尝试中返回 HTTP 429。改用 Crossref、arXiv、ACL Anthology 和官方仓库。Crossref 的欠定问题查询混入数学逆问题，反事实查询混入应用诊断与可解释性论文，均按研究构念筛掉。数据库限定为可核对且对课程选题有参考价值的条目。没有整合所有 2026 榜单，也未统一重跑论文。模型成绩时间口径见每一行的原始来源。

### 定向补查

- 统计推理补查尝试 arXiv Atom 的 `ti:StatBench`、`ti:"statistical reasoning"` 与 `ti:"statistical inference"`，分别遇到限流或超时。改用 Crossref 标题检索，找到 ClimateViz，并核查 ACL 原论文表 5 和表 9。图表语境下的证据与纯数理统计推理分开解读。

- arXiv Atom 查询窗口 2025-01-01 至 2026-12-04。语义扰动、程序语义、证据归因、时间推理分别查看最多 35 个结果。证据归因结合 `grounding OR citation OR faithfulness` 与 `benchmark OR evaluation`；程序语义覆盖 `code execution`、`program equivalence`、`code reasoning`。
- 信息不足与评测查找优先查看最多 18 条相关结果，再用 `benchmark AND context`、`benchmark AND (state-tracking OR constraint-update OR belief-revision)` 查 2026 标题。广义长上下文及部分算术欠定扩展查询超时，使用已知论文的正式出版页面、近邻与仓库补查。
- Crossref 追加 `LLM benchmark variable unique value projected model counting natural language constraints solution identification` 与 `LLM benchmark forced variables backbone satisfiability language model`，2024 至当前截止日每条前 5 条。返回集合缺乏直接的查询投影近邻；两条宽查询精度偏低，结果只表明需要转用 FOLIO、自然语言 SAT 和反事实识别论文的引用链。
- 排除 ACL 2026 的 `Unlocking the Unsolvable` 作为欠定证据。文中的「无解」用模型 pass@64 为零操作化，题目可以有合法数值解。反事实识别项目的公开实验输出有用，但所述正式刊物独立核实失败。FLoRE 全文和 TRACEBench 匿名仓库分别遇到 403 和 401。

## 证据规则

- 论文表格及章节出处和协议放入对照表。测试整体、子集、平均、极端分箱和分数满分分别保留。
- 模型接近满分的判断只给到相应任务、子集和提示协议。缺少近期强模型结果时标记全局饱和未知。
- 局限、任务适配性、与拟议切口的关系是本项目的判断。近邻只读到索引或摘要时作为待核实线索。
- 没有证据证明先前不存在同类任务。系统检索、评分和实际 API 试验留在相应后续阶段。
