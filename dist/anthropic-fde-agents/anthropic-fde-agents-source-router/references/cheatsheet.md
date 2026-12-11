# 决策规则速查 — How Anthropic's engineers turn ideas into AI agents

| 能力 | 一句话规则 |
|---|---|
| Agent 想法分流与就绪判定 | 先用双清单判定 agent-shaped，再判 ready to build，输出 Build/Delay/Redirect/Backlog 四route之一。 |
| Agent 发现与 ARD 撰写 | 通过发现深潜与基线指标，产出含风险与 owner 的七段式 ARD。 |
| Agent 架构与平台设计 | 先 reimagine 流程再设计架构，产出目标态图与 MCP/runtime/infra/hosting 规格。 |
| Agent 验收标准与 Eval 工程 | 在 build 前书面锁定验收标准，并用生产快照与加权 grader 建 eval 基座。 |
| Agent Hillclimb 迭代改进 | 全量跑、读 trace、先聚类失败再改 primitives，按预算与 stop rule 发布版本。 |
| Agent 上线与 Go/No-Go | 按 promotion→shadow→go/no-go→rollout→cutover/rollback→adoption 顺序上线，证据驱动判停。 |
| Agent 上线后持续运营 | 命名 owner 并纳入发布流程，持续测量、同步 SOP、规划复用直到 agent 退休。 |
| 前置排期风险工作 | 第一天就启动访问、环境、安全与架构评审，别等上线前一周。 |
| Phase 3 五步构建顺序（f14） | 原型→evals→hillclimb→生产环境→shadow mode 五步顺序，可重叠推进。 |
| Day-zero 原型组装（f15） | 从 SOP + ARD 组装首个原型，明确 prompt/skills/tools/knowledge 四要素。 |
| SME 评审 UI 与评测 harness（f17） | 用无代码 SME 评审 UI + 一键 harness 收集反馈并回灌 eval。 |
| 原型快生产慢的周边工作 | 原型几天可做，生产化慢在周边：系统访问、SME 时间、合规签字。 |
| 利益相关者期望与后期意外 | 用可重复 playbook 让各参与方期望前置，避免上线前才冒出意外。 |
| Day-one 依赖评审清单 | 第一天启动 access/environment/security/architecture 四类评审。 |
| Phase 3 顺序计划（p17） | Phase-3 五步计划映射到 eval/hillclimb/launch 晋级能力，按顺序推进。 |
| 原型规格骨架（p18） | 从 SOP + ARD 写出原型规格骨架（prompt/skills/tools/knowledge）。 |
| 无代码评审与 harness 循环（p21） | 无代码 SME UI + 一键 harness 构成评审—反馈—回灌 eval 循环。 |
| Pre-kickoff 三项排期杠杆 | 开工前先锁定 readiness、SME 时间、前置验收标准三项杠杆。 |

> 速查只给结论；需要原文依据、案例或反例时读对应能力卡。
