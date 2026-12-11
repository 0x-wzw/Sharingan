## R — Reading (原文)

**[p17]** source/article.md, line 203–211 — 

> "A team building agents typically runs the build in five steps:"
> "- Build a prototype of the agent;"
> "- Create the evals that define what good looks like;"
> "- Hillclimb the agent against those evals;"
> "- Set up production; and"
> "- Run the agent in production shadow mode alongside the team that does the work today."
> "In practice, the steps overlap, as we keep adding to the evals and [hillclimbing](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) through production shadow mode, but we find it useful to start them in this order."

## I — Interpretation (自述)

Phase 3 顺序计划（p17）：Phase-3 五步计划映射到 eval/hillclimb/launch 晋级能力，按顺序推进。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：p17（1 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "A team building agents typically runs the build in five steps:"
> "- Build a prototype of the agent;"
> "- Create the evals that define what good looks like;"
> "- Hillclimb the agent against those evals;"
> "- Set up production; and"
> "- Run the agent in production shadow mode alongside the team that does the work today."
> "In practice, the steps overlap, as we keep adding to the evals and [hillclimbing](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) through production shadow mode, but we find it useful to start them in this order."

（source/article.md line 203–211）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「Phase-3 五步计划映射到 eval/hillclimb/launch 晋级能力，按顺序推进。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- Phase 3 计划怎么排。
- 五步如何映射。

**语言信号**：“Phase 3 计划怎么排”；“五步如何映射”；英文关键词 Phase 3, ordering, plan, eval。

**与相邻能力的区分**：Phase-3 ordering plan whose five steps map to promoted eval/hillclimb/launch skills. 触发后按意图只加载本卡，不跨域硬套其它能力。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「Phase 3 顺序计划（p17）」这一意图，不替代相邻能力的判定。

