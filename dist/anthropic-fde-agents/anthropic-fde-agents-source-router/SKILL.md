---
name: anthropic-fde-agents-source-router
description: |
  Source-router entry for the compact pack: routes agent-lifecycle intents to 18 grounded capability cards covering all 67 verified candidates, and points to 7 promoted standalone skills where a separable, assertion-testable contract exists.
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Abby Sticha (Anthropic FDE team; 7 contributors)
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: router
  cangjie.bundle-id: bundle.anthropic-fde-agents
  cangjie.capability-count: 18
  cangjie.entrypoint-count: 8
---
# How Anthropic's engineers turn ideas into AI agents — 来源路由入口（compact pack）

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 与 agent 落地生命周期无关的一般编程或模型训练问题。
- 书中标注为 reference / needs_review 的外部文章（不构成已验证能力）。
- 要求虚构具体公司部署结果或耗时数据——原文未提供此类结果。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 原型快、生产慢：绝大多数时间花在 agent 周边工作（系统访问、SME 评审、合规签字）。
2. 两道分流关：先判 agent-shaped（技术+商业双清单），再判 ready to build，输出四去向之一。
3. 验收标准必须在 build 之前书面锁定；看结果再定标准会导致标准漂移与上线延迟。
4. Eval 数据优先用生产快照，保留输入原样与判断理由，版本锁定并留 held-out set。
5. Hillclimb 先聚类失败模式再改 primitives，不要只修最近一个 case，并设预算与 stop rule。
6. Go/no-go 应接近机械式证据检查；上线后 sustain 是持续状态，直到 agent 退休。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 这个场景该不该做 agent；是否 ready to build；如何分流 agent 想法；agent-shaped 判定 | references/capabilities/agent-idea-triage.md | 已晋级为独立 Skill `agent-idea-triage`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 如何做 agent 发现；怎么写 ARD；收集基线指标；七段式需求文档 | references/capabilities/agent-discovery-ard.md | 已晋级为独立 Skill `agent-discovery-ard`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 设计 agent 架构；设计 agent 平台；MCP server 怎么规划；hosting 如何选择 | references/capabilities/agent-architecture-platform.md | 已晋级为独立 Skill `agent-architecture-platform`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 怎么定义验收标准；构建 golden dataset；eval 数据怎么选；加权 grader 怎么设计 | references/capabilities/agent-eval-engineering.md | 已晋级为独立 Skill `agent-eval-engineering`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 怎么改进 agent 表现；失败模式怎么聚类；ground truth 错了怎么办；hillclimb 何时停止 | references/capabilities/agent-hillclimb.md | 已晋级为独立 Skill `agent-hillclimb`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 怎么上线 agent；go/no-go 怎么判；shadow mode 怎么做；rollout 与回滚计划 | references/capabilities/agent-go-live.md | 已晋级为独立 Skill `agent-go-live`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 上线后谁来维护 agent；怎么做 agent 持续运营；SOP 与 agent 指令如何同步；复用产出怎么规划 | references/capabilities/agent-sustain.md | 已晋级为独立 Skill `agent-sustain`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 排期风险工作怎么前置；评审何时启动 | references/capabilities/front-load-schedule-risk.md | — |
| Phase 3 有哪些步骤；构建顺序怎样 | references/capabilities/phase3-build-steps.md | — |
| 首个原型怎么做；day-zero 原型规格 | references/capabilities/day-zero-prototype.md | — |
| SME 怎么评审输出；评测 harness 怎么搭 | references/capabilities/sme-review-harness.md | — |
| 为什么上线比原型慢；长周期工作是什么 | references/capabilities/prototype-vs-production.md | — |
| 怎么避免后期意外；stakeholder 期望怎么对齐 | references/capabilities/stakeholder-surprises.md | — |
| 第一天要启动什么评审；上线依赖清单 | references/capabilities/day-one-review-list.md | — |
| Phase 3 计划怎么排；五步如何映射 | references/capabilities/phase3-ordering-plan.md | — |
| 原型规格怎么写；四要素有哪些 | references/capabilities/prototype-spec-skeleton.md | — |
| 一键 harness 怎么用；评审循环怎么闭环 | references/capabilities/codefree-review-loop.md | — |
| 开工前要准备什么；排期杠杆有哪些 | references/capabilities/pre-kickoff-levers.md | — |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 用户只需书名/作者/章节等概览信息时，用核心原则与 overview 回答，不加载能力卡。
- 意图在路由表与索引都无法命中时，明确告知超出本书范围，不硬套流程。
- 遇到 needs_review 的源条件缺失时，回到阶段 1.5 核查，不推断补全。
