# Phase 2 检索与取证记录

日期 2026-12-04（东京）。从工作流中有后果的错误入手，以问题优先、失败边界、跨学科迁移和能力拆分收集线索。先发散到查询投影、规则作用域、证据集合、统计依赖、决策信息价值、计划修复、自我委托、因果可迁移和组合泛化，再对每条路径追查直接近邻及反证。Phase 1 的三条线索沿用记录。

## 实际检索设置

- 主研究者通过 Crossref `query.bibliographic` 查询 2024-01-01 至 2026-12-04，每条最多看前 8 条。关键词包括 `value of information large language models information acquisition benchmark decision`、`cost aware information gathering diagnostic planning`、`dynamic decision consistency preference reversal sunk cost`、`calibration knowledge boundary source access confidence`、`belief revision confidence dependent evidence correlation`、`causal transportability selection bias reasoning`、`planning options preserve reversibility commitment`、`dependency duplicated evidence Bayesian reasoning`、`selective prediction calibration under distribution shift` 和 `constraint question unique implied variable solution existence`。若前几条成果无关，结合 arXiv 与官方论文链接补查。
- Hugging Face Papers 搜索 `active information gathering`、`Bayesian reasoning`、`causal transportability`、`causal selection bias`、`uncertainty calibration`、`systematic generalization`、`decision commitment` 和 `PlanBench`，每条最多 8 条。补查 `value of information`、`belief revision`、`correlated evidence`、`budget aware clarification` 与 `replanning` 时部分请求遇到 SSL 超时或 EOF。Crossref 对部分依赖性查询返回 429。索引只作入口，成绩取主文表、官方数据或标明出处的作者输出。
- 检索延伸到有限域投影、证据博弈、决策论、医疗自我委托、经济行为、反事实规划和形式组合。跨领域相似性用于发现可能漏掉的构念，最近邻比较落在实验操纵、失败定义、模型版本和评分上。公开的相邻弱点只作假设依据。

审查约定为每个候选保留最强近邻、现有切片与待验证切片。无法获得原文、仅是摘要或仅有仓库结果的证据要在候选文件注明。不同协议的绝对分数不拼为一张模型排行榜。项目没有执行真实模型调用。
