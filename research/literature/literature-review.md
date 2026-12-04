# Phase 1 文献综述与评测对照

数据截止为研究执行日 2026-12-04。各行的成绩对应原始文献的模型和协议。较新结果优先用于判断前沿短板，旧研究记录构念与初始缺口。模型、提示、样本和工具约束不同，横向数字仅作测量对照。查分出处、作者和资产见 [文献库](papers.csv) 与 [对照表](benchmark-database.csv)。

| 领域 | 公开证据和饱和判断 | 局限及可评价的后续问题 |
| --- | --- | --- |
| 1 数学与逻辑 | MathArena 2026 表 2 中 GPT-6.1 Sol 在 ArXivMath、BrokenArXiv、ArXivLean 分别为 90.4%、80.2%、35.8%，Claude Opus 5.5 为 79.8%、77.8%、47.2%。部分旧算术模板接近上限。高难证明样本可能接近地板 | 答案型、伪命题辨识、定理证明的评分协议不同，前两者模型判分，Lean 子集机器核验。可考虑有限域反例证书，把判真和构造见证分别测量。[MathArena](https://arxiv.org/html/2605.00674) · [USAMO](https://arxiv.org/html/2503.21934v6) |
| 2 约束与组合优化 | SCHEDBench 零样本无工具的全变体可行率 GPT-5.5 55.9%，Gemini 3 Flash Preview 29.5%。ZebraLogic 的 o1-full 从 small 97.2% 降至 x-large 42.5% | 约束抽取、找到任意可行解和最优化都会影响排程分。ZebraLogic 金标刻意唯一。有限域枚举可分开度量 SAT、全局解空间和查询投影，也可验证不同见证。[SCHEDBench](https://aclanthology.org/2026.findings-emnlp.852.pdf) · [ZebraLogic](https://arxiv.org/html/2502.01100) |
| 3 因果与统计 | 174 个实际研究查询里，GPT-5.3 配 Python 解释器，策略标签正确 81.0%，完整识别规格正确 37.9%，相对估计误差中位数 13.5%。单一模型的完整规格有缺口 | 观察研究的识别策略可能存在多个合理参考。已知分布和干预模型的合成对照可区分选模型、写识别条件、数值估计及不确定性表达。真实估计复现成本较高。[CausalReasoningBenchmark](https://arxiv.org/html/2602.20571) |
| 4 信息不足 | TreeCut 中 o3-mini 少样本答幻率为 2.4%–3.6%，可答组准确率达 100%。InsufficiencyBench 上 GPT-5.5 缺失项定位 F2 为 .437，完整组过度标记 .448。基础删条件任务在特定设置接近上限，法律定位仍难 | 拒答率、拒答召回、可答题正确性和缺失项定位度量不同。结构化答案可检查标签和见证。法律题需要专家标注，楔入数据库模式或有限约束时须对照 CLARITY。[TreeCut](https://aclanthology.org/2025.acl-short.84.pdf) · [InsufficiencyBench](https://arxiv.org/html/2608.20220) · [CLARITY](https://aclanthology.org/2026.acl-industry.86/) |
| 5 长上下文 | NoLiMa 的 GPT-4.1 短上下文基线 97.0%，32K 79.8%，128K 64.7%。FactGuard 里 Gemini-3-Pro-Preview 英文可答 90.50%、缺证据 53.00%。单针与短文本近上限，隐式检索和缺证据切片仍有差距 | 检索、关联常识和推理需要通过提供金标证据、同长度重排与无检索条件区分。RULER 可生成真值。直接删证据已经有 FactGuard，CL-bench 的开放 rubric 又增加判分依赖。[NoLiMa](https://arxiv.org/html/2502.05167) · [RULER](https://arxiv.org/html/2404.06654) · [FactGuard](https://aclanthology.org/2026.emnlp-main.1888/) |
| 6 多轮交互与动态更新 | Multi-IF 中 o1-preview 平均准确率从首轮 .877 到第三轮 .707。2026 DeReLab 中 GPT-5.1 在默认推理和继承任务的 C1−C2 条件差为 .94 和 .25，Qwen3-32B 思考模式为 .01、.07 | Multi-IF 主动排除冲突；DeReLab 已逐轮验证确认、反驳和无关更新，条件差受先前作答筛选。状态机可核验规则撤回、作用域结束和保留旧规则，需比较给定金标状态与完整历史条件，并对照 DeltaLogic、MCST、StateBench。[Multi-IF](https://arxiv.org/html/2410.15553) · [DeReLab](https://aclanthology.org/2026.emnlp-main.1625/) · [DeltaLogic](https://arxiv.org/html/2604.02733) · [StateBench](https://arxiv.org/html/2611.03094) |
| 7 语义鲁棒性 | GSM-Symbolic 匹配 100 题的 GPT-4o 原题 95.0%、符号化 94.9%、NoOp 63.1%。SCHEDBench 470 题匹配子集可行率 GPT-5.5 原文 84.0%、全变体 61.5%，顺序扰动超随机噪声的结论只在 13 模型中的 5 个成立 | 用已知真值变换做成对比较，需同时报告两题都正确、该变才变、错误答案偶然一致等指标。数值改动改变答案，措辞扰动应保持答案，混用会失去解释力。GSM-Plus 已涵盖多数常见扰动，2026 年新旧题源对照仍受题源混杂。[GSM-Symbolic](https://arxiv.org/html/2410.05229v2#A1.T1) · [GSM-Plus](https://aclanthology.org/2024.acl-long.163/) · [SCHEDBench](https://aclanthology.org/2026.findings-emnlp.852.pdf) · [MATH-Perturb 分析](https://arxiv.org/html/2612.03956v1) |
| 8 反事实 | CounterBench 的 GPT-4o 标准提示 52.8%、CoIn 89.4%，基本子型在 CoIn 下 100%。CLadder 第 3 层旧 GPT-4 60.55%。公开识别性项目的五模型配对汇总宽松分近 100%，严格弃答差异大 | 固定 SCM 上计算反事实与考虑多模型时的识别性是两种任务。后者已有精确枚举与叙事改写实现，重新评估前须比对许可、宽严评分和真值构造；不能把低严格拒答直接当成更广义推理失败。[CounterBench](https://arxiv.org/html/2502.11008) · [CLadder](https://arxiv.org/html/2312.04350v3) · [识别性项目](https://github.com/zackary-masri/counterfactual-identifiability-bench) |
| 9 指令遵循与复杂执行 | IFScale 的 o3-high 在 10 条与 500 条指令为 100% 和 62.8%。HANDBOOK.md 的严格通过率 Claude Fable 5 为 36.2%、GPT-5.6 Sol 23.5%、Gemini 3.1 Pro 10.0%。RIFT 的跳转设置可能出现地板 | 关键词规则过于表层，环境任务混合工具选择、检索、规则执行。先测程序约束或必要/禁止状态，再独立报格式成功率。IFBench 已覆盖跨轮新增约束，RIFT 已测打乱流程。[IFScale](https://arxiv.org/html/2507.11538) · [HANDBOOK.md](https://arxiv.org/html/2607.25398) · [IFBench](https://github.com/allenai/IFBench) · [RIFT](https://arxiv.org/html/2601.18924) |
| 10 扩展领域 | CoRE 同协议下 GPT-5 输出 87.91%、过程探针 64.93%，o3 为 82.42%、67.60%。VERITYGATE 里 Sonnet 4.6 一次修复后声明存活率 52.1→54.3%，每实例通过声明 7.15→6.67；FACTS Grounding v2 官方 GPT-5 69.6% | 程序可运行真值支持中间状态评分，CoRE 已覆盖同类设计。证据核验可对有效集合、最小性和覆盖率做确定性评分，须避免与 ProofWriter 和 ALCE 重复。时间区间追踪可用 Allen 代数验证，TRACEBench 已覆盖合成难度与过程验证。[CoRE](https://arxiv.org/html/2604.25399v1#S4.T1) · [VERITYGATE](https://arxiv.org/html/2610.00833v1#S4.T2) · [FACTS](https://deepmind.google/blog/facts-benchmark-suite-systematically-evaluating-the-factuality-of-large-language-models/) · [TRACEBench](https://arxiv.org/html/2607.04784v1) |

## 在何处还能衡量同一个清晰能力

统计推理另有独立的多模态对照。ClimateViz 表 5 的图表和文字输入零样本标签准确率，Gemini 2.5、GPT-4o、o3 依次为 76.2%、67.8%、59.3%，人类为 89.3%。表 9 把图片换为 DePlot 提取的表格，三模型分别为 53.5%、51.5%、47.6%。可用同源的原始表格与图表区分视觉读取和统计判断，论文的替换条件也带入提取误差。 [ClimateViz 表 5、9](https://aclanthology.org/2025.emnlp-main.1196.pdf)

**查询值与全局解数。** 对有限域约束集先检查可满足性，再比较所有解在指定查询上的投影。已有多个完整解、查询投影却只有一个值，这个分箱可以测试模型是否把全局多解误判为当前查询无法确定。两份相容解且查询值不同可以作为欠定证书。证书评分由独立枚举器检查，模板设计应尽量拆除「少一条句子必然欠定」等表面捷径。简单删前提、二分类 SAT、组合排程与反事实识别已有各自近邻，跨任务复用同一逻辑也可能仅是改写。[TreeCut](https://aclanthology.org/2025.acl-short.84/) · [Natural Language Satisfiability](https://aclanthology.org/2024.acl-long.815/) · [SCHEDBench](https://aclanthology.org/2026.findings-emnlp.852/) · [Counterfactual Identifiability](https://github.com/zackary-masri/counterfactual-identifiability-bench)

**有作用域和权限的规则修订。** 匹配历史长度、关键词和最终所需推理，区分规则被授权撤回、仍有效、互相冲突、或仅收到过期版本。状态机可生成逐轮真值。DeReLab、DeltaLogic、MCST、StateBench 和 HANDBOOK.md 分别覆盖大块设计，后续须找能体现独立能力的分箱。模型误读自然语言与状态回溯失败也需要通过程序状态输入的对照区分。[DeReLab](https://aclanthology.org/2026.emnlp-main.1625/) · [MCST](https://aclanthology.org/2026.acl-srw.119.pdf) · [HANDBOOK.md](https://arxiv.org/html/2607.25398)

**最小充分证据。** 针对同一结论评测模型能否给出不同的充分集合，并在移除关键证据后判断结论仍能否推出。先明确最小指包含极小还是最小基数，使用小型证明图枚举所有允许答案。需要先控制检索，然后检验有效性、充分性和最小性。该切口和现有多跳证据收集、规则合成证明与引用完整性任务高度相关，须以严格最近邻对照确定价值。[ProofWriter](https://aclanthology.org/2021.findings-acl.317/) · [HoVer](https://aclanthology.org/2020.findings-emnlp.309/) · [ALCE](https://aclanthology.org/2023.emnlp-main.398/) · [VERITYGATE](https://arxiv.org/html/2610.00833v1)

## 反方与排除记录

- 合成真值可靠性取决于语义渲染。题目、模板、真值分箱、答案格式可能相互泄漏。后续按模板／图结构族分组切分，将无语义的表面基线与独立求解器交叉验算，并对语言歧义作人工抽检。
- 同一输出需分开记录可解析率、主任务准确率、证书有效率。给满分条件前明确同义的可执行答案集合。对于匹配对照按题族而非改写条目估计不确定性；比较有提示示例和无示例的成绩以发现脆弱基线。
- 手工长证明评分和低分地板不适合作为当前资源下的默认入口。普通算术删前提、通用排程措辞扰动、一般逻辑结论修订都有直接前例。仅用这些元素重新做一套公开数据的价值偏低。
- 近邻还包括 RiddleBench 的重排和无关条件、DiscoTrack 的多语篇章跟踪、When Tools Hurt 的证据修订、FLoRE 的形式语言鲁棒性、OEIS-Equiv 的 Lean 程序等价。FLoRE 全文未核；OEIS-Equiv 原文表 2 中最佳参测模型仅 3/200，适合作为地板风险参照。 [RiddleBench](https://aclanthology.org/2026.findings-eacl.228/) · [DiscoTrack](https://aclanthology.org/2026.emnlp-main.1020/) · [When Tools Hurt](https://aclanthology.org/2026.findings-emnlp.446/) · [FLoRE](https://doi.org/10.1145/3799682.3840982) · [OEIS-Equiv](https://arxiv.org/html/2611.39250v1#S5.T2)
