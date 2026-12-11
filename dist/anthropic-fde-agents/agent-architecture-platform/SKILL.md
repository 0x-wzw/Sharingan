---
name: agent-architecture-platform
description: |
  先 reimagine 流程再设计架构，产出目标态图与 MCP/runtime/infra/hosting 规格。 设计 agent 架构；设计 agent 平台；MCP server 怎么规划；hosting 如何选择。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-architecture-platform
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-architecture-platform
---
## R — Reading (原文)

**[f10]** source/article.md, line 162 — Reimagine-then-design agent architecture procedure

> "Before designing the agent, we suggest reimagining the process: what should the end-to-end workflow look like with an agent in it? Some steps will go away, some will be added, and the flow itself may change."

**[f11]** source/article.md, line 172 — Agent platform design (MCP servers + runtime + infrastructure)

> "Next, we design the agent platform, which includes the MCP servers that connect the agent to the company's systems, the runtime the agent runs in, and the supporting infrastructure around them."

**[p12]** source/article.md, line 162–168 — 

> "Before designing the agent, we suggest reimagining the process: what should the end-to-end workflow look like with an agent in it? Some steps will go away, some will be added, and the flow itself may change."
> "The target state then sets out which steps the agent takes, which stay with people, what those people will do differently, where a person reviews the agent's work, and what happens to a case the agent cannot handle."
> "Then design the agent architecture for that workflow: the triggers, the tools, the decision points, the escalation paths, and how the work splits into sub-agents and tools."

**[p13]** source/article.md, line 172–180 — 

> "Next, we design the agent platform, which includes the MCP servers that connect the agent to the company's systems, the runtime the agent runs in, and the supporting infrastructure around them."
> "**MCP servers.** We decide how each tool in the architecture connects to the company's systems, which in practice means [designing the MCP servers](https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp). List the reads and writes each step needs, group them into servers (usually one per source system), and design tools around the agent's tasks rather than mirroring every API endpoint."
> "**Agent runtime.** The agent runtime is the sandboxed environment where the agent runs and its tools execute, and its design must account for isolation, credential handling, and network access."
> "**Supporting infrastructure.** Alongside the runtime, the platform must cover container lifecycle management, session state storage, and observability. Investing time in setting up these components early will reduce time spent on production setup later."

**[p14]** source/article.md, line 182–184 — 

> "In our experience, teams usually decide based on existing constraints such as where the data can go, what the platform team already operates, and who will maintain the agent after handover, rather than on the agent itself. They also weigh how much infrastructure they want to manage, and have the capacity to manage, themselves."

## I — Interpretation (自述)

Agent 架构与平台设计：先 reimagine 流程再设计架构，产出目标态图与 MCP/runtime/infra/hosting 规格。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f10, f11, p12, p13, p14（5 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "Before designing the agent, we suggest reimagining the process: what should the end-to-end workflow look like with an agent in it? Some steps will go away, some will be added, and the flow itself may change."

（source/article.md line 162）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「先 reimagine 流程再设计架构，产出目标态图与 MCP/runtime/infra/hosting 规格。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 设计 agent 架构。
- 设计 agent 平台。
- MCP server 怎么规划。
- hosting 如何选择。

**语言信号**：“设计 agent 架构”；“设计 agent 平台”；“MCP server 怎么规划”；英文关键词 architecture, platform, MCP, runtime。

**与相邻能力的区分**：已晋级为独立 Skill；本卡作为来源原文与背景补充，优先直接使用独立 Skill。 触发后按意图只加载本卡，不跨域硬套其它能力。

## E — Execution (可执行步骤)

**输入契约**：需要用户给出场景描述、现有材料（SOP/ARD/数据/评测结果等）与约束；缺失关键信息时先询问，不静默补值。

1. 收集并确认输入材料与约束；完成标准：能逐项列出已知与未知。
2. 按本能力的核心动作处理（见 R 段逐条原文）；完成标准：每条相关原则都被落实或显式标注不适用。
3. 产出结构化中间物并按完成标准自检；完成标准：输出含结论、依据与开放项。
4. 命中判停条件时停止并回到相应阶段；完成标准：停止原因可追溯。

**输出契约**：结论 + 依据（引用 source/article.md 行号）+ 开放项清单；流程类保留条件分支、角色与依赖步骤，不因求短而删去前置步骤。

## B — Boundary (边界)

**不要用于**：与 agent 落地生命周期无关的任务；外部 reference/needs_review 文章中的主张；要求虚构具体部署结果或把 narrow 启发式当成独立交付物的情形。

**作者警告过的失败模式**：见原书 counter-examples；本能力对应的常见误用是先跳过前置关卡直接推进，或只修最近一个 case、把 ground truth 当成永远正确。

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 架构与平台设计」这一意图，不替代相邻能力的判定。

