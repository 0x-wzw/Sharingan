---
name: agent-discovery-ard
description: |
  通过发现深潜与基线指标，产出含风险与 owner 的七段式 ARD。 如何做 agent 发现；怎么写 ARD；收集基线指标；七段式需求文档。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-discovery-ard
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-discovery-ard
---
## R — Reading (原文)

**[f08]** source/article.md, line 142 — Discovery deep-dive + baseline metrics + ARD

> "We suggest running discovery as a series of deep-dive sessions with business subject matter experts (SMEs) and engineers. In these sessions, we observe the workflow end to end, capturing each step as well as the systems and tools used."

**[f09]** source/article.md, line 156 — ARD as living design document with owner assignment

> "Surfacing the risks and dependencies in each of these sections during discovery gives each one an owner and time to resolve it alongside the build. The same issues found the week before go-live are the unwelcome surprises that typically push the timeline out."

**[p09]** source/article.md, line 132–140 — 

> "The reality is that in most enterprises, the knowledge of how the work is done today is not written down, and where it is, it is often out of date. It sits with the time-constrained people who do the work, so discovery needs to use their time well."
> "Discovery moves fastest when you have:"
> "- Well-defined SOPs;"
> "- Clearly articulated edge cases;"
> "- One business DRI who settles conflicting information;"
> "- SMEs with dedicated review time; and"
> "- Recordings of discovery sessions for Claude to analyze."

**[p11]** source/article.md, line 146–158 — 

> "These sessions produce an Agent Requirement Document (ARD), similar to a product requirement document. It covers:"
> "- Business problem and impact"
> "- Current-state workflow"
> "- Proposed agent scope"
> "- Guardrails and human review"
> "- Evaluation and success criteria"
> "- Security and governance"
> "- Roles, risks, and timeline"
> "Surfacing the risks and dependencies in each of these sections during discovery gives each one an owner and time to resolve it alongside the build."

## I — Interpretation (自述)

Agent 发现与 ARD 撰写：通过发现深潜与基线指标，产出含风险与 owner 的七段式 ARD。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f08, f09, p09, p11（4 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "We suggest running discovery as a series of deep-dive sessions with business subject matter experts (SMEs) and engineers. In these sessions, we observe the workflow end to end, capturing each step as well as the systems and tools used."

（source/article.md line 142）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「通过发现深潜与基线指标，产出含风险与 owner 的七段式 ARD。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 如何做 agent 发现。
- 怎么写 ARD。
- 收集基线指标。
- 七段式需求文档。

**语言信号**：“如何做 agent 发现”；“怎么写 ARD”；“收集基线指标”；英文关键词 discovery, ARD, baseline metrics, seven-section。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 发现与 ARD 撰写」这一意图，不替代相邻能力的判定。

