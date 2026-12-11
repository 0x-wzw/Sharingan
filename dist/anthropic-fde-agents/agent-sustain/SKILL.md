---
name: agent-sustain
description: |
  命名 owner 并纳入发布流程，持续测量、同步 SOP、规划复用直到 agent 退休。 上线后谁来维护 agent；怎么做 agent 持续运营；SOP 与 agent 指令如何同步；复用产出怎么规划。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-sustain
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-sustain
---
## R — Reading (原文)

**[f32]** source/article.md, line 319 — Named owner + release-process integration

> "We recommend naming an owner for the agent before it goes live, usually the tech lead for the use case along with the SME lead. The owner keeps the runbooks, eval suite, prompts, and rollback procedure current."

**[f33]** source/article.md, line 323 — Two sustain duties: measure + keep agent and SOP in step

> "Once the agent is live, the owners are responsible for two key things:"

**[f34]** source/article.md, line 340 — Repeatable process as co-equal output + long-pole compression

> "We are often asked how long this takes. In our experience, the build itself is rarely the long pole. Environment setup, system access, expert availability, scope definition, and sign-off are."

**[p34]** source/article.md, line 319–321 — 

> "We recommend naming an owner for the agent before it goes live, usually the tech lead for the use case along with the SME lead. The owner keeps the runbooks, eval suite, prompts, and rollback procedure current. This allows people other than the original build team to run and change the agent."
> "We also help the owner bring the agent into the company's existing release process, so that changes to prompts, tools, or the model are reviewed, tested against the eval suite, and rolled out in stages, as they would be for any other production system."

**[p36]** source/article.md, line 326 — 

> "- **Keeping the agent and the SOP in step.** When a procedure changes, update the agent's instructions at the same time, so the agent is not working from old and new guidance side by side. The same applies in reverse: each decision SMEs make during the build goes back into the SOP, so the enterprise ends up with sharper procedures for its people as well as for its agent."

**[p37]** source/article.md, line 330–338 — 

> "The production agent is just one output. The others are:"
> "- Use case prioritization checkpoints"
> "- MCP servers"
> "- Agent runtime"
> "- Eval suite"
> "- Acceptance criteria framework"
> "- Runbooks"
> "- A team that has now been through the loop once and has a deeper understanding of the agent build methodology"

**[p39]** source/article.md, line 303 — "原型快、生产慢——三项周边工作"

> "Once the agent is signed off, the last phase is to roll it out and keep it working. Unlike Phases 1 to 4, this phase does not end until the agent is retired."

## I — Interpretation (自述)

Agent 上线后持续运营：命名 owner 并纳入发布流程，持续测量、同步 SOP、规划复用直到 agent 退休。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f32, f33, f34, p34, p36, p37, p39（7 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "We recommend naming an owner for the agent before it goes live, usually the tech lead for the use case along with the SME lead. The owner keeps the runbooks, eval suite, prompts, and rollback procedure current."

（source/article.md line 319）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「命名 owner 并纳入发布流程，持续测量、同步 SOP、规划复用直到 agent 退休。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 上线后谁来维护 agent。
- 怎么做 agent 持续运营。
- SOP 与 agent 指令如何同步。
- 复用产出怎么规划。

**语言信号**：“上线后谁来维护 agent”；“怎么做 agent 持续运营”；“SOP 与 agent 指令如何同步”；英文关键词 sustain, owner, release process, SOP sync。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent 上线后持续运营」这一意图，不替代相邻能力的判定。

