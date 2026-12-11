## R — Reading (原文)

**[p18]** source/article.md, line 215–217 — 

> "Here we build the day zero prototype, using the SOP and the ARD as the basis of the first agent spec. The prototype brings together the agent's core building blocks: the system prompt, [the skills that capture how the work is done](https://claude.com/resources/articles/building-agents-with-skills-equipping-agents-for-specialized-work), the tools it uses to reach company systems, and the knowledge it draws on. These are the same pieces the team will refine during hillclimbing."

## I — Interpretation (自述)

原型规格骨架（p18）：从 SOP + ARD 写出原型规格骨架（prompt/skills/tools/knowledge）。

本能力把书中该主题的原则组织成可复用的执行骨架：明确输入（现状、约束、已有材料），产出可检查的中间物（决策/文档/规格/数据集/迭代结果/上线证据/持续职责），并在每一步设置完成标准与判停点，避免凭直觉跳步。
覆盖的已验证条目：p18（1 条）。每一条都对应书中的一个独立可核验主张，本卡只做忠实转述，不引入外部案例或虚构结果。

## A1 — Application Example（书中案例或明确标记的演练）

**类型**：书中明确给出的流程/对比示例；原文未给出具体公司、耗时或结果数据时，此处不推断。

> "Here we build the day zero prototype, using the SOP and the ARD as the basis of the first agent spec. The prototype brings together the agent's core building blocks: the system prompt, [the skills that capture how the work is done](https://claude.com/resources/articles/building-agents-with-skills-equipping-agents-for-specialized-work), the tools it uses to reach company systems, and the knowledge it draws on. These are the same pieces the team will refine during hillclimbing."

（source/article.md line 215–217）

执行方式：以上述原文为输入约束，按本能力的 E 段步骤走一遍，预期得到「从 SOP + ARD 写出原型规格骨架（prompt/skills/tools/knowledge）。」中描述的输出；书中未声明该示例的实际结果，故结论只写预期产出，不写已验证成效。

## A2 — Future Trigger ★

**触发情境**（用户会在什么情况下需要本能力）：

- 原型规格怎么写。
- 四要素有哪些。

**语言信号**：“原型规格怎么写”；“四要素有哪些”；英文关键词 prototype spec, skeleton, SOP, ARD。

**与相邻能力的区分**：Prototype-spec skeleton whose primitives are downstream hillclimb targets, not an independent deliverable. 触发后按意图只加载本卡，不跨域硬套其它能力。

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

**相邻但易混淆**：其它 promoted/router 能力卡各有独立输出契约；本卡只覆盖「原型规格骨架（p18）」这一意图，不替代相邻能力的判定。

