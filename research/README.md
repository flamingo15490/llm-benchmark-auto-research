# LLM Benchmark Auto Research

北京大学《机器学习》个人课程项目。截止日期为 2027 年 1 月 10 日。最终交付包括研究报告、Benchmark 数据、可复现实验代码和结果。

- [研究状态](research-state.yaml)、[研究日志](research-log.md)、[研究路线](research-roadmap.md)
- [主要发现](findings.md)、[最新汇报](to_human/latest-report.md)、[人类决策记录](to_human/decisions-needed.md)
- [环境报告](to_human/phase_0_environment.md)、[第一阶段报告](to_human/phase_1_literature_review.md)
- [检索和证据记录](literature/search-log.md)、[详细综述](literature/literature-review.md)、[文献数据库](literature/papers.csv)、[Benchmark 对照表](literature/benchmark-database.csv)

CSV 使用 UTF-8 BOM，供 Excel 和脚本读取。成绩字段保留论文原量纲，适用模型、样本、评分方式和来源位置在同一行。空白资产字段表示本轮未核实直接地址。共享论文通过 `paper_id` 关联。

继续研究时，从 `research-state.yaml` 和 `to_human/decisions-needed.md` 恢复，先查看 `literature/search-log.md` 避免重复检索。本轮仅覆盖 Phase 0–1。
