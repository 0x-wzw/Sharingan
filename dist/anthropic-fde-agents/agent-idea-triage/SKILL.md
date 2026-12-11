---
name: agent-idea-triage
description: |
  先用双清单判定 agent-shaped，再判 ready to build，输出 Build/Delay/Redirect/Backlog 四route之一。 这个场景该不该做 agent；是否 ready to build；如何分流 agent 想法；agent-shaped 判定。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-idea-triage
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-idea-triage
---
## R — Reading (原文)

**[f03]** source/article.md, line 56 — Two-checkpoint prioritization grid with four routes

> "We put each use case through two checkpoints. Checkpoint 1 asks whether it is agent-shaped, through both a technical and a commercial lens. Checkpoint 2 asks whether it is ready to build."

**[f04]** source/article.md, line 68 — Rule out other solutions before scoping an agent

> "Before scoping an agent, we ask whether another solution would handle the work better. For example, if an existing Claude product already covers the task, we suggest starting there."

**[f05]** source/article.md, line 82 — "Should this be an agent?" dual checklist (technical + commercial)

> "If the answer is yes, or mostly yes, across this checklist, we advise an agent build."

**[f06]** source/article.md, line 114 — Ready-to-build readiness gate

> "This checkpoint looks at what the build will require and asks whether each of the items below is in place or has a firm date. Only then is a dedicated team assigned:"

**[p04]** source/article.md, line 54–60; 124 — 

> "We put each use case through two checkpoints. Checkpoint 1 asks whether it is agent-shaped, through both a technical and a commercial lens. Checkpoint 2 asks whether it is ready to build."
> "A use case that is agent-shaped but not yet ready goes to Delay (Figure 2), with a short list of what needs to change. Use cases that pass both checkpoints get a dedicated team and move on to Phase 2: Discover and design."

**[p05]** source/article.md, line 68–76 — 

> "Before scoping an agent, we ask whether another solution would handle the work better. For example, if an existing Claude product already covers the task, we suggest starting there."
> "Or a non-AI tool may be better for the job. An ML model is often better for prediction, an OR solver for optimization, plain code for fully deterministic workflows, and a single API call for a one-pass classification or summarization task."
> "So we judge the process step by step. Where deterministic rules are enough, we recommend writing code (Figure 3). A common failure is building an agent for work that turns out to be fully deterministic once someone writes the rules down."

**[p06]** source/article.md, line 82–106 — 

> "If the answer is yes, or mostly yes, across this checklist, we advise an agent build."
> "Technical shape: can an agent do this work well?"
> "**Orchestration:** Does the work span multiple steps and systems, with reasoning needed between them?"
> "**Judgment:** Does each case need interpretation of context, ambiguity, or policy? Or does it follow fixed rules?"
> "**Steerability:** Is there a written SOP, policy, or template to steer the agent? If not, could someone write one in days?"
> "**Verifiable output:** Is the output structured and checkable, such as a report, filing, extraction, or decision memo?"
> "**Definability:** In one sentence each, can you name the trigger, the inputs, and what done looks like?"
> "Commercial shape: should we build it?"
> "**Business value:** Is there a measurable outcome the business cares about, such as cost, cycle time, capacity, revenue generation, or risk reduction?"
> "**Volume and frequency:** Are volume and frequency high enough that automation clears an ROI bar once cost per case is included?"
> "**Error tolerance:** Can the workflow tolerate the agent's error mode and risk profile? If not, what human review and controls would it need?"
> "**Compensating controls:** Are controls layered (for example, a human maker-checker process, reconciliations, attestations), so that one missed check does not always lead to an agent error reaching the final output?"
> "**Durability:** Will this still be worth having in a year, or are new model capabilities likely to make it unnecessary in the short term?"

**[p07]** source/article.md, line 114–124 — 

> "A use case can be agent-shaped and valuable, but still not ready to build. This checkpoint looks at what the build will require and asks whether each of the items below is in place or has a firm date. Only then is a dedicated team assigned:"
> "- **Systems and environments:** source systems and APIs named, credentials and network paths confirmed, and a test environment that mirrors production, so neither the MCP servers nor the prod environment is blocked later."
> "- **Process knowledge:** current standard operating procedures (SOPs), documented decision logic, and the edge cases experienced people handle by instinct."
> "- **Data access:** read access to live production data, ideally with a way to snapshot it. This lets the team build evals from snapshots of live systems rather than hand-picked historical cases, and reach production shadow mode sooner."
> "- **People:** a business DRI with the authority to settle disputed cases, SMEs with dedicated weekly time for review, an engineer who can build and deploy the connectors, an executive sponsor who can unblock, and teams that are ready to adopt the new ways of working. Even a strong agent will have little impact if the organization is not ready to change its ways of working."
> "- **Security and compliance:** the review path identified and started early enough to run in parallel with the build, rather than at go-live."

## I — Interpretation (自述)

Agent 想法分流与就绪判定：先用双清单判定 agent-shaped，再判 ready to build，输出 Build/Delay/Redirect/Backlog 四route之一。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f03, f04, f05, f06, p04, p05, p06, p07（8 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "We put each use case through two checkpoints. Checkpoint 1 asks whether it is agent-shaped, through both a technical and a commercial lens. Checkpoint 2 asks whether it is ready to build."

（source/article.md line 56）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「先用双清单判定 agent-shaped，再判 ready to build，输出 Build/Delay/Redirect/Backlog 四route之一。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 这个场景该不该做 agent。
- 是否 ready to build。
- 如何分流 agent 想法。
- agent-shaped 判定。

**语言信号**：“这个场景该不该做 agent”；“是否 ready to build”；“如何分流 agent 想法”；英文关键词 agent-shaped, ready to build, prioritization, triage。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 想法分流与就绪判定」这一意图，不替代相邻能力的判定。

