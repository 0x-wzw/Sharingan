---
name: agent-go-live
description: |
  按 promotion→shadow→go/no-go→rollout→cutover/rollback→adoption 顺序上线，证据驱动判停。 怎么上线 agent；go/no-go 怎么判；shadow mode 怎么做；rollout 与回滚计划。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-go-live
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-go-live
---
## R — Reading (原文)

**[f25]** source/article.md, line 269 — Production environment promotion and smoke test

> "Once the environment is set up, we recommend running a production smoke test to confirm the agent reaches every tool and can complete a case."

**[f26]** source/article.md, line 282 — Production shadow mode (same rubric, no acting on outputs)

> "With the production stack in place, we run the agent on live cases alongside the current process, without acting on its outputs. SMEs grade the agent and the current process on the same rubric."

**[f27]** source/article.md, line 290 — Go/no-go as near-mechanical evidence gate

> "By this point, the go-live decision should be close to mechanical: stakeholder teams have already agreed to the criteria set in Phase 2. Evidence against those criteria has already been gathered in Phase 3."

**[f28]** source/article.md, line 294 — Two go-live failure modes (no decision owner / ops not ready)

> "Two failure modes are still common at this phase:"

**[f29]** source/article.md, line 307 — Phased rollout and review-reduction decision

> "Teams need to decide whether to roll an agent out all at once, for certain case types first, or through a time-boxed pilot. In a phased rollout, the team starts with the case types where the agent did best in production shadow mode and then widens the scope."

**[f30]** source/article.md, line 311 — Cutover and rollback-trigger planning before go-live

> "We also recommend planning the cutover before go-live, including cases already in flight, and defining a rollback trigger specific enough for whoever is on call to act on without a meeting."

**[f31]** source/article.md, line 313 — Training plus change management (per-group value narrative)

> "Training is not enough on its own, so plan for change management too. Explaining how the agent works often does not change how people work. For each group of users, explain why they should use it: what gets easier for them, what changes in their day, and what stays with them."

**[p28]** source/article.md, line 269–278 — 

> "Once the agent clears the bar on the golden dataset, we promote the stack into the production environment. The internal build team:"
> "- Deploys the MCP servers, containers, and agent runtime from the test environment into production;"
> "- Repoints each tool at the production systems of record with production credentials;"
> "- Integrates the agent with the surrounding systems it reads from and writes back to, such as case management, ticketing, or document stores;"
> "- Implements the trigger workflow that starts the agent, such as a schedule, an event from an upstream system, or a user request;"
> "- Deploys the agent UI where users and reviewers see its output and act on it; and"
> "- Implements the agent identity, access controls, and entitlements agreed in the acceptance criteria."
> "Once the environment is set up, we recommend running a production smoke test to confirm the agent reaches every tool and can complete a case."

**[p29]** source/article.md, line 282–284 — 

> "With the production stack in place, we run the agent on live cases alongside the current process, without acting on its outputs. SMEs grade the agent and the current process on the same rubric."
> "Any agent errors found through this process are added to the golden dataset, and the team continues hillclimbing. Shadow mode also builds confidence in the agent before go-live, measures cost and latency, and surfaces the integration problems that never appear in a test environment."

**[p30]** source/article.md, line 290–299 — 

> "By this point, the go-live decision should be close to mechanical: stakeholder teams have already agreed to the criteria set in Phase 2. Evidence against those criteria has already been gathered in Phase 3."
> "The team records the go/no-go decision with the evidence and finalizes sign-off from the business sponsor as well as any required governance stakeholders."
> "This is where agreeing acceptance criteria early, with the right stakeholders, pays off. The approvers are confirming a bar they set with evidence they asked for."

**[p31]** source/article.md, line 294–297 — 

> "Two failure modes are still common at this phase:"
> "- **No single decision owner.** Several stakeholders each hold part of the decision, so go/no-go stalls with no one able to make the call."
> "- **Operations are not ready.** There is no named owner, rollback trigger, or trained team yet. In regulated settings, the governance documents may not reflect the new process."

**[p32]** source/article.md, line 307–309 — 

> "Teams need to decide whether to roll an agent out all at once, for certain case types first, or through a time-boxed pilot. In a phased rollout, the team starts with the case types where the agent did best in production shadow mode and then widens the scope."
> "Human review comes down the same way. Most agents in regulated work launch with a person checking some or all of their output, along with an agreement with the business and risk teams on the evidence that lets them move to reviewing smaller samples."

**[p33]** source/article.md, line 311–315 — 

> "We also recommend planning the cutover before go-live, including cases already in flight, and defining a rollback trigger specific enough for whoever is on call to act on without a meeting."
> "The team also trains the people who will work with the agent. They need to know what it does, what it does not do, how to escalate, and how to override it. And they need to know that overriding it is expected rather than a sign that something has gone wrong."
> "Training is not enough on its own, so plan for change management too. Explaining how the agent works often does not change how people work. For each group of users, explain why they should use it: what gets easier for them, what changes in their day, and what stays with them."

## I — Interpretation (自述)

Agent 上线与 Go/No-Go：按 promotion→shadow→go/no-go→rollout→cutover/rollback→adoption 顺序上线，证据驱动判停。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f25, f26, f27, f28, f29, f30, f31, p28, p29, p30, p31, p32, p33（13 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "Once the environment is set up, we recommend running a production smoke test to confirm the agent reaches every tool and can complete a case."

（source/article.md line 269）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「按 promotion→shadow→go/no-go→rollout→cutover/rollback→adoption 顺序上线，证据驱动判停。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 怎么上线 agent。
- go/no-go 怎么判。
- shadow mode 怎么做。
- rollout 与回滚计划。

**语言信号**：“怎么上线 agent”；“go/no-go 怎么判”；“shadow mode 怎么做”；英文关键词 go-live, shadow mode, go/no-go, rollout。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 上线与 Go/No-Go」这一意图，不替代相邻能力的判定。

