---
name: agent-hillclimb
description: |
  全量跑、读 trace、先聚类失败再改 primitives，按预算与 stop rule 发布版本。 怎么改进 agent 表现；失败模式怎么聚类；ground truth 错了怎么办；hillclimb 何时停止。
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.anthropic-fde-agents.agent-hillclimb
  cangjie.capability-revision: 1
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.source-title: "How Anthropic's engineers turn ideas into AI agents"
  cangjie.tags: anthropic-fde-agents, promoted, agent-hillclimb
---
## R — Reading (原文)

**[f21]** source/article.md, line 252 — Hillclimbing four-step iteration loop

> "We refer to hillclimbing as the iterative process of refining agent instructions to improve task performance on a benchmark until it meets the acceptance criteria."

**[f22]** source/article.md, line 256 — Cluster failures before patching (root-cause over recent-case)

> "We typically fix the most common mode first, rather than the most recent case. Clustering before patching is what keeps the agent tuned to the end-to-end workflow rather than to individual cases."

**[f23]** source/article.md, line 259 — Fix the ground truth too (policy-drift case)

> "We often fix the ground truth as well as the agent. For example, a claims reviewer might have labeled a case \"approve,\" while the agent correctly denied it because the policy was updated last quarter."

**[f24]** source/article.md, line 261 — Versioned releases with hillclimb budget and stop rule

> "We also recommend shipping versioned releases so there is a clear record of which version produced which result, and continuing until the agent meets the acceptance criteria on the golden dataset."

**[p25]** source/article.md, line 252–257 — 

> "We refer to hillclimbing as the iterative process of refining agent instructions to improve task performance on a benchmark until it meets the acceptance criteria."
> "A typical hillclimbing iteration looks like:"
> "1. **Run the full set.** Run every case, ideally with several trials each."
> "2. **Read the traces.** Have SMEs look at the output and the full transcript (the tool calls, reasoning, and intermediate results) to identify the positive and negative steps the agent takes."
> "3. **Cluster the failures.** The team uses Claude Code to parse large numbers of agent trajectories and SME feedback. This helps identify root causes and report clusters of failure modes, such as stopping before verifying the output or choosing the wrong tool. We typically fix the most common mode first, rather than the most recent case. Clustering before patching is what keeps the agent tuned to the end-to-end workflow rather than to individual cases."
> "4. **Patch the primitives.** Change the system prompt, tools, or skills to close that failure mode, then rerun the full set to confirm it improved and that nothing else regressed."

**[p26]** source/article.md, line 259 — 

> "We often fix the ground truth as well as the agent. For example, a claims reviewer might have labeled a case "approve," while the agent correctly denied it because the policy was updated last quarter."

**[p27]** source/article.md, line 261–263 — 

> "We also recommend shipping versioned releases so there is a clear record of which version produced which result, and continuing until the agent meets the acceptance criteria on the golden dataset."
> "Before starting, teams may set a budget and a stop rule for hillclimbing, since each round runs every case along with the graders, and the cost of long agent runs can add up quickly. Teams can use a smaller subset of cases for quick checks outside of the hillclimb loop, and save full runs for changes worth confirming."

## I — Interpretation (自述)

Agent Hillclimb 迭代改进：全量跑、读 trace、先聚类失败再改 primitives，按预算与 stop rule 发布版本。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：f21, f22, f23, f24, p25, p26, p27（7 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "We refer to hillclimbing as the iterative process of refining agent instructions to improve task performance on a benchmark until it meets the acceptance criteria."

（source/article.md line 252）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「全量跑、读 trace、先聚类失败再改 primitives，按预算与 stop rule 发布版本。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 怎么改进 agent 表现。
- 失败模式怎么聚类。
- ground truth 错了怎么办。
- hillclimb 何时停止。

**语言信号**：“怎么改进 agent 表现”；“失败模式怎么聚类”；“ground truth 错了怎么办”；英文关键词 hillclimb, cluster failures, ground truth, versioned release。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Agent Hillclimb 迭代改进」这一意图，不替代相邻能力的判定。

