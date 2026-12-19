---
name: company-brain
description: |
  Design, diagnose and govern a company brain: an independent context layer that turns scattered company knowledge into answers for people and agents. Covers configuration, stale-context triage, maintenance gates, build-vs-buy, lock-in, agent context needs and capture.
version: 1.0.0
license: MIT
metadata:
  author: Cangjie Distillation <agent@example.com>  # source: Slite
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.company-brain
  cangjie.capability-count: 8
  cangjie.entrypoint-count: 1
  layer: tier1-distilled
  stack-source: repo:0x-wzw/Sharingan
  tags: [company-brain, knowledge-management, ai-agents, cangjie, distilled]
  hermes:
    tags: [company-brain, knowledge-management, ai-agents, cangjie, distilled]
approval_source: agent
read_scope: profile
source: Sharingan RIA-TV++ distillation of The Company Brain (Slite, 2026); internal Stage-4 pass; Tier-1 90.2/100
---
# The Company Brain — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- Writing marketing copy or book summaries
- Generic code review
- Legal or contract review
- Capacity planning with invented numbers

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. Fragmentation is permanent: meet data where it lives instead of mirroring everything into one canonical store.
2. Every brain has four components: getting signals, remembering, dreaming and pruning, speaking and searching.
3. Humans survive stale docs with judgement; agents apply the same bad context at scale without it.
4. Human triage before writes is the current consensus gate, explicitly interim.
5. Treat context sovereignty as non-negotiable; the brain should sit above platforms and models.
6. Capture only survives as an invisible side effect of work already happening.

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| design a company brain configuration；check a knowledge-layer plan covers all four components；sketch target architecture after a build/buy decision | references/capabilities/company-brain-architecture-canvas.md | references/capabilities/brain-maintenance-triage-gate.md、references/capabilities/agent-context-needs-matrix.md、references/capabilities/brain-build-vs-buy.md |
| diagnose why the wiki/docs lost trust；assess agent-side risk from stale docs before rollout；prioritise context repair after an agent wrong-answer incident | references/capabilities/stale-context-failure-triage.md | references/capabilities/brain-maintenance-triage-gate.md、references/capabilities/agent-context-needs-matrix.md |
| design an agent write and approval gate for the knowledge base；choose expiry versus deletion for contradicting facts；plan self-maintenance routines for a brain | references/capabilities/brain-maintenance-triage-gate.md | references/capabilities/stale-context-failure-triage.md、references/capabilities/capture-at-place-of-work.md、references/capabilities/router-company-brain.md |
| decide build vs buy for a company brain；pick a solution family for a small or non-technical team；test whether an in-house brain is maintainable | references/capabilities/brain-build-vs-buy.md | references/capabilities/context-sovereignty-check.md、references/capabilities/company-brain-architecture-canvas.md |
| check context lock-in before committing；assess a candidate brain's vendor independence；evaluate switching and exit risk of a brain choice | references/capabilities/context-sovereignty-check.md | references/capabilities/brain-build-vs-buy.md |
| determine what context each of my agents needs；compare agent failure modes without company context；decide whether a background agent needs a brain | references/capabilities/agent-context-needs-matrix.md | references/capabilities/company-brain-architecture-canvas.md、references/capabilities/router-company-brain.md |
| make capture a side effect of work；stop the brain starving because no one logs decisions；redesign ingestion around existing workflows | references/capabilities/capture-at-place-of-work.md | references/capabilities/brain-maintenance-triage-gate.md |
| wire the brain into agent routines；insert a pre-task context step before agent tasks；plan for agent query load after rollout | references/capabilities/router-company-brain.md | references/capabilities/agent-context-needs-matrix.md、references/capabilities/brain-maintenance-triage-gate.md |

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

- Source gives no mechanism for the asked decision — record the gap instead of inventing one
- A percentage is reported rather than measured — label it reported
- A write path has no approval gate — stop and design one
