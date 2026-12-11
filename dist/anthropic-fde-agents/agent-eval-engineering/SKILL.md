---
name: agent-eval-engineering
description: |
  在 build 前书面锁定验收标准，并用生产快照与加权 grader 建 eval 基座。 怎么定义验收标准；构建 golden dataset；eval 数据怎么选；加权 grader 怎么设计。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-eval-engineering
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-eval-engineering
---
## R — Reading (原文)

**[f12]** source/article.md, line 197 — Acceptance criteria locked in writing before build (go/no-go gate)

> "We recommend agreeing to these criteria in writing, with the teams who will sign off on them, before the build starts. Treat specific quality targets as a starting point, and adjust them once you have run real experiments with real data, since it is often hard to know what is achievable before then. Then lock the targets before production testing, because a bar that keeps moving is a common reason a go-live is delayed (Figure 5). The agreed bar is a gate for go-live, not a ceiling: the team can continue improving the agent after it is live."

**[f13]** source/article.md, line 199 — Acceptance bar compared to results-after bar (moving bar failure)

> "A bar set after the results keeps moving, while a bar agreed at design time turns go-live into a go/no-go decision"

**[f16]** source/article.md, line 223 — Golden dataset from production snapshot

> "The best starting point is a snapshot of every production system the agent reads, for all cases in a period, rather than a set of past cases that SMEs pick and export by hand."

**[f18]** source/article.md, line 233 — Eval data fallback ladder (no live access → historical → sanitized; avoid synthetic)

> "If read access to live data is not available early, the team can start from historical cases, with SMEs annotating the reasoning behind each outcome. This gets the build moving, but usually creates more work in production shadow mode, because historical records lean toward the common paths and rarely include the reasoning."

**[f19]** source/article.md, line 237 — Six eval-data discipline rules

> "Whichever source the team uses to create evals, a few rules hold:"

**[f20]** source/article.md, line 246 — Turn acceptance criteria into cost-weighted graders

> "Next, we recommend turning the acceptance criteria from Phase 2 into graders. These are either code-based checks where an answer can be matched, or a model score against an SME-drafted rubric for judgment calls (with SMEs reviewing a sample)."

**[p15]** source/article.md, line 188–195 — 

> "This is everything the approvers will judge the agent on. It includes the most critical components that define the agent's value, risk, and functionality. The criteria cover:"
> "- **Accuracy targets:** how they are measured, including sampling coverage and the approach to regression testing."
> "- **Critical errors:** a short list of mistakes, agreed upon with risk and compliance, that the agent must never make or that must always be caught. Tiering types of risk allows the team to set accuracy targets per risk tier."
> "- **Human-in-the-loop checkpoints**: guardrails on high-risk or irreversible actions."
> "- **Entitlements:** which systems and data the agent can read, which it can write to, and what stays human-only."
> "- **Interaction:** how the agent is triggered, where users see its output, and how they escalate or override it."
> "- **Business metrics:** the leading and lagging measures, and how each will be baselined."

**[p16]** source/article.md, line 197 — 

> "We recommend agreeing to these criteria in writing, with the teams who will sign off on them, before the build starts. Treat specific quality targets as a starting point, and adjust them once you have run real experiments with real data, since it is often hard to know what is achievable before then. Then lock the targets before production testing, because a bar that keeps moving is a common reason a go-live is delayed (Figure 5). The agreed bar is a gate for go-live, not a ceiling: the team can continue improving the agent after it is live."

**[p19]** source/article.md, line 221–223 — 

> "We measure the agent against a golden dataset: a set of real cases, with the inputs the agent sees and the outputs the work should produce."
> "The closer the eval data is to production, the better. An agent improves by learning from the work it will actually do, and the longer it is built on data that differs from production, the longer its performance will remain suboptimal. The best starting point is a snapshot of every production system the agent reads, for all cases in a period, rather than a set of past cases that SMEs pick and export by hand."

**[p20]** source/article.md, line 225–227 — 

> "Using production data has two benefits. First, it removes an intermediate step: the team does not need to hillclimb on historical offline data first and then rework the agent once it meets live data. Second, it front-loads the work of setting up the prod environment before the build rather than after it."
> "This approach avoids asking SMEs to craft test cases and instead keeps their bandwidth for reviewing the agent's output, marking where it went wrong, and giving plain-text feedback on what it should have done."

**[p22]** source/article.md, line 233–235 — 

> "If read access to live data is not available early, the team can start from historical cases, with SMEs annotating the reasoning behind each outcome. This gets the build moving, but usually creates more work in production shadow mode, because historical records lean toward the common paths and rarely include the reasoning."
> "Synthetic data can also sound like a good workaround, but we advise against relying on it beyond first prototypes, since it is hard to reach good eval quality with it. A better option is sanitized and masked historical data that keeps the structure and messiness the agent will actually face."

**[p23]** source/article.md, line 237–244 — 

> "Whichever source the team uses to create evals, a few rules hold:"
> "- **Freeze inputs as the agent sees them.** No pre-cleaning or cherry-picking: if production data is messy, the eval data should be messy too."
> "- **Match production proportions.** Cover common paths, edge cases, and known hard variants in roughly the same mix the team sees today."
> "- **Keep the rationale, not just the label.** A pass or fail with no reasoning tells you the agent is wrong, but gives no context to help fix the issue."
> "- **Version and lock the set.** Hillclimb against a frozen version and add new cases to the next one. Sometimes a case turns out to be wrong and needs to be removed or corrected, especially when the set is small. When that happens, account for it before comparing two agent runs to ensure that a score change reflects a change in agent performance and not the eval set."
> "- **Keep a held-out set.** Repeated changes to prompts and skills can tune the agent to the eval set rather than the task. Keep a set of cases the team does not use for hillclimbing and check against it before each release."
> "- **Agree on sensitive data handling.** Settle how sensitive data is handled before any of it moves."

## I — Interpretation (自述)

Agent 验收标准与 Eval 工程：在 build 前书面锁定验收标准，并用生产快照与加权 grader 建 eval 基座。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f12, f13, f16, f18, f19, f20, p15, p16, p19, p20, p22, p23（12 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "We recommend agreeing to these criteria in writing, with the teams who will sign off on them, before the build starts. Treat specific quality targets as a starting point, and adjust them once you have run real experiments with real data, since it is often hard to know what is achievable before then. Then lock the targets before production testing, because a bar that keeps moving is a common reason a go-live is delayed (Figure 5). The agreed bar is a gate for go-live, not a ceiling: the team can continue improving the agent after it is live."

（source/article.md line 197）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「在 build 前书面锁定验收标准，并用生产快照与加权 grader 建 eval 基座。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 怎么定义验收标准。
- 构建 golden dataset。
- eval 数据怎么选。
- 加权 grader 怎么设计。

**语言信号**：“怎么定义验收标准”；“构建 golden dataset”；“eval 数据怎么选”；英文关键词 acceptance criteria, acceptance bar, golden dataset, grader。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 验收标准与 Eval 工程」这一意图，不替代相邻能力的判定。

