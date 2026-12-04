# Phase 0 环境检查

日期为 2026-12-04（东京）。工作区初始为空，当前目录无 Git 仓库。已建立研究目录、研究状态、日志与决策记录。研究工具的索引和版本见下表。

| 工具 | 检查结果 | 本轮用途 |
| --- | --- | --- |
| Windows PowerShell、Git 2.53.0、Python 3.12.0、Codex CLI 0.136.0 | 命令可执行；Codex desktop app-server 响应初始化与 Skills 枚举 | 可重复检查 Skill 发现，读取公开论文和仓库 |
| SciPy 1.17.1、PyYAML 6.0.3、PyTorch 2.12.0+cu126、pypdf | 依赖已经存在；CPU 二元整数规划实测得最优目标 1，PyTorch 检测 CUDA 可用 | 读取与验收数据、抽取论文。整数规划烟雾测试使用临时两个变量 |
| RTX 4060 Laptop GPU | 8,188 MiB 显存 | 本轮无本地模型推理；容量仅供后续选型 |
| `lm_eval`、Z3、OR-Tools、uv | 当前命令或 Python 环境未发现 | 先用枚举、Python 标准库或现有 SciPy 做原型真值，待任务形态确定后再决定依赖 |
| 凭证 | 检查的 OpenAI、Anthropic、Hugging Face 与 Semantic Scholar 常见环境变量均未配置 | 公开来源读取即可；未使用模型 API |

## 上游项目与 Skills

| 上游 | 已读范围 | 采用方式 |
| --- | --- | --- |
| Orchestra AI Research Skills | 默认分支提交 `773a52944ba4747a18bd4ae9ade53fff041adcbc` 的 README、autoresearch、两种 ideation、lm-evaluation-harness、ARA compiler、research-manager 与 rigor-reviewer 的适用条件与工作流 | 只安装 `brainstorming-research-ideas`。本轮借鉴 autoresearch 的状态与日志思路，后续可在构思阶段使用 Skill。文献检索使用公共索引和论文正文，审查用原始来源与反方问题表。ARA 工作流依赖其自身工件结构 |
| EleutherAI lm-evaluation-harness | 默认分支提交 `d6de81643928d653435c431bae19945d41d32520` 的 README、pyproject、任务与 CLI 指南。最新 release 查询返回 v0.4.13 | 查阅 `lm-eval ls`、`validate`、任务 YAML、过滤器与自定义指标。可作为共同基线入口。多轮状态、成对评分、解证书优先按项目协议独立校验 |
| research-cycle-skill | 默认分支提交 `9408da3f49e0b144ae8e5eefae12328126e6e864` 的 README、安装方式和主 Skill，重点是检索与对抗式近邻核查 | 参考用，保留项目自己的阶段、预算与人类审批机制。其全流程含自动后续阶段，文献命中数也只能作检索线索 |

Orchestra 默认安装器面向 98 个 Skills 并使用用户级目录。这里用 Codex 的 `skill-installer` 指定提交和项目目录，安装到 [项目级 SKILL.md](../../.agents/skills/brainstorming-research-ideas/SKILL.md)。安装副本与上游该提交的 SHA-256 相同。真实桌面 `codex.exe app-server` 使用当前目录执行 `skills/list` 且强制重新扫描，返回 `scope=repo`、`enabled=true`，错误数组为空。这个检查证明可被客户端发现，具体构思工作留在 Phase 2。

本轮新增的 Skill 是 Markdown 指令，无额外运行时依赖。若后续安装 harness，建议在项目隔离环境中锁定 release；基础包引入 datasets 等 Python 数据与评测依赖，HF/API 等后端按用例单独启用。autoresearch 的 Claude Code / OpenClaw 连续执行示例未部署，本阶段续接依靠已保存状态。

三个上游版本可由以下链接复核。 [Orchestra](https://github.com/Orchestra-Research/AI-Research-SKILLs/tree/773a52944ba4747a18bd4ae9ade53fff041adcbc) · [harness 源码](https://github.com/EleutherAI/lm-evaluation-harness/tree/d6de81643928d653435c431bae19945d41d32520) · [harness release](https://github.com/EleutherAI/lm-evaluation-harness/releases/tag/v0.4.13) · [research-cycle](https://github.com/kris-yun/research-cycle-skill/tree/9408da3f49e0b144ae8e5eefae12328126e6e864)

## 交接

**已验证** 项目目录、Skill 发现和 CPU 求解器小例。**初步支持** 公开工具与三位并行调研角色足够开展 Phase 1。**尚未验证** harness 的安装运行、后端模型环境、具体任务评分器和 API 可用性。**已排除** Phase 0 批量安装、训练和付费评测。

反方核查重点是可发现的 Skill 依然需要实际任务验证，GPU 探测也无法证明后续模型能在显存上运行。下一阶段按十类领域检索；当前无需人类决策。
