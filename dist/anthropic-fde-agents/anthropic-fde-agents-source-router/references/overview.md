# How Anthropic's engineers turn ideas into AI agents — 整书理解 (阶段 0 产出)

> 本文档是 cangjie-skill 流水线的阶段 0 产出，后续所有 extractor 和 skill 都以此为全局上下文。

## 基本信息

- **标题**: How Anthropic's engineers turn ideas into AI agents
- **作者**: Abby Sticha（Anthropic FDE 团队；另有 7 位贡献者）
- **发布时间**: 2026-12-07
- **内容类型**: 长文 / 最佳实践（Notes from the Field 系列）
- **版本来源**: `books/anthropic-fde-agents/source/article.md`（sha256 8200577091966749…）
- **处理时间**: 2026-12-11

---

## 1. 结构 (Structural)

### 类型
企业落地方法论 / 流程手册（playbook）。

### 一句话主旨
把单个 agent 想法推进到生产可用，靠的是一套可重复的五阶段 13 步流程，而真正的长周期工作大多在 agent 本身之外——系统访问、专家评审与合规签字。

### 骨架 (主要论点及其关系)

1. 原型几天可做，但生产化很慢；瓶颈在 agent 周边，不在 agent 本体。
2. 阶段 1「Prioritize」分两道关：是否 agent-shaped（技术+商业双清单）、是否 ready to build（系统/流程/数据/人/合规）。四去向：Build / Delay / Redirect / Backlog。
3. 阶段 2「Discover & design」产出 ARD（Agent Requirement Document），并同时设计 agent 架构、agent 平台（MCP servers + runtime + 基础设施）与验收标准。
4. 验收标准必须在 build 之前书面锁定；移动的标准线是上线延迟的常见原因。
5. 阶段 3「Build, evaluate, prove」五步：原型 → evals → hillclimb → 生产环境 → shadow mode。
6. Eval 数据最好来自生产快照而非手工挑选的历史 case；保持输入原样、比例匹配、保留 rationale、版本锁定、留 held-out set。
7. Hillclimb 四步：全量跑 → 读 trace → 聚类失败模式 → 改 primitives；先修最常见模式，不要只修最近一个 case。
8. 阶段 4「Go live」的决策应接近机械式：阶段 2 已定标准，阶段 3 已收证据。失败模式是没有单一决策人、运维未就绪。
9. 阶段 5「Sustain」持续到 agent 退休：命名 owner、发布流程化、抽样 QA、回归 eval、漂移与成本告警、agent 与 SOP 同步更新。
10. 可复用的产出不止 agent 本身：优先级关卡、MCP servers、runtime、eval suite、验收框架、runbooks、以及走过一轮的团队。

**论点之间的关系**: 层层递进的线性阶段 + 阶段 3 内部的迭代循环；阶段 5 是持续状态而非终点。

### 作者要解决的核心问题
企业有几十到几百个候选 agent 场景，但缺少一套让业务、技术、风险合规各方对「何时能上线、凭什么上线」达成一致的统一方法论，导致数据访问缺口、验收标准漂移、安全评审拖到上线前一周等反复挫折。

---

## 2. 解释 (Interpretive)

### 关键术语 (作者本人的用法)

| 术语 | 作者的定义 | 和常识用法的差异 |
|---|---|---|
| Agent-shaped | 同时满足技术形态（多步编排/判断/可 steer/输出可验证/可定义）与商业形态（价值/量级/容错/补偿控制/持久性）的场景 | 不是「用 LLM 能做」就算 |
| Ready to build | 系统、SOP、数据访问、人员、安全评审路径都已就位或有确定日期 | 比「需求明确」严格得多，包含跨部门依赖 |
| ARD | Agent Requirement Document，覆盖业务问题、现状流程、范围、guardrail、eval、安全治理、角色风险时间线 | 类比 PRD，但把 eval 与治理列为一等章节 |
| Golden dataset | 真实生产 case 的输入输出集合，用于 hillclimb 与回归 | 强调生产快照优先于 SME 手工挑选 |
| Hillclimbing | 迭代改 agent 指令以提升 benchmark 表现直到达标 | 明确要求先聚类失败再 patch，避免过拟合最近 case |
| Production shadow mode | 在真实 case 上与现行流程并行运行、不采取其输出 | 既收证据又建信心，不是灰度发布 |
| Acceptance bar | build 前书面约定的上线门槛，是 go/no-go 门而非能力上限 | 与「看结果再定标准」明确对立 |
| Compensating controls | 分层控制（maker-checker、对账、 attestations），使单次漏检不必然流到最终输出 | 不等于「加一道人工审批」 |

### 核心命题 (用自己的话)

1. 先把不需要 agent 的方案排除干净——规则确定就写代码，预测用 ML，优化用 OR solver，单次分类/摘要用一次 API 调用；常见失败是写下规则后发现工作完全确定。
2. 大部分进度风险藏在 readiness 清单里，所以访问申请、环境准备、安全与架构评审要在第一天启动，它们常比 build 本身更久。
3. 验收标准与签字方在 build 前书面确定，把上线变成 go/no-go 判断，而不是一场关于标准的争论。
4. Eval 要像生产：输入不预清洗、比例匹配、保留判断理由、版本锁定、留 held-out；合成数据只适合首个原型。
5. 失败模式聚类优先于个案 patch，否则 agent 会拟合 eval 而不是端到端流程；Sometimes ground truth 本身是错的（策略已更新）。
6. Shadow mode 用同一 rubric 同时给 agent 和现行流程打分，错误进入 golden dataset 并继续 hillclimb。
7. Go-live 失败不是标准没达到，而是没有单一决策人或运维没就绪。
8. Sustain 的核心是 owner + 发布流程化 + 每次变更的回归 eval + agent 与 SOP 双向同步。

### 论证链
作者以 FDE 团队在多家企业的实际部署经验为证据，先给出「原型快、生产慢」的观察，再把慢的原因拆成可操作的关卡与清单，最后用「可重复流程本身就是产出」收束。证据类型是 practitioner experience，不是对照实验。

---

## 3. 批判 (Critical) ★

### 作者的时代局限
- 来源单一：Anthropic 自家 FDE 团队，示例中多次引用 Claude 产品与 Anthropic 文档；对其它模型/平台的适用性需要重新验证。
- 无量化基线：文章只说「much longer」「most of the time」，没有给出阶段耗时分布或成功率数据。
- 大型企业语境：假设存在 transformation office、executive sponsor、risk & compliance 部门、SME 专职时间。小团队/初创无法照搬角色配置。

### 隐含假设
- 组织愿意为 SME 分配固定每周评审时间；现实中这常是最大约束。
- 生产系统可以快照、可以有读权限；受监管或第三方系统可能根本拿不到。
- 「写清楚 SOP」是可行的；文章自己承认现实里知识没写下来且常常过期。

### 反例与边界
- 对高度探索性、没有既有 SOP 的任务，Phase 1 的「definability」清单会把它们全部挡掉——这是有意设计，但会牺牲创新场景。
- 文章说 agent-shaped 要「verifiable output」；开放式研究/创意任务不适用。

---

## 4. 应用 (Applicative)

### 对当前 Hermes estate 的可迁移点
- **已有对应**：`verification-done-criteria`（编译不算，要真实请求）、`grounded-citations`（证据链）、`before-production-hardening-gates` 与本文的 acceptance bar / 上线门高度同构。
- **增量**：两道优先级关卡（agent-shaped + ready to build）与四去向路由；ARD 结构；失败聚类再 patch 的 hillclimb 顺序；held-out set 纪律；生产 shadow mode 的「同一 rubric 给双方打分」；SOP 与 agent 指令双向同步。
- **不要照搬**：executive sponsor / transformation office 等角色，改为单一 owner + reviewer 的最小可行配置。

### 原书关键任务清单（用于覆盖率硬门）
1. 判断一个想法是否值得做成 agent（两道关卡 + 四去向）
2. 排除非 agent 方案（确定性代码 / ML / OR / 单次 API）
3. 用 ARD 完成发现并记录基线与风险 owner
4. 设计 agent 架构（trigger/tool/decision/escalation/sub-agent）
5. 设计 agent 平台（MCP server / runtime / 基础设施）
6. 在 build 前书面锁定验收标准
7. 从生产快照构建 golden dataset 并遵守五条 eval 纪律
8. 把验收标准转成 graders 并按错误成本加权
9. 执行 hillclimb 四步并做版本化发布
10. 搭建生产环境并做 smoke test
11. 运行 production shadow mode 并把错误回流 golden dataset
12. 做 go/no-go 决策与签字
13. 规划 rollout、降低人工评审、定义 rollback trigger
14. 命名 owner 并持续测量、维护 agent 与 SOP 同步

---

## 5. 待验证 / 需查证
- 文中引用的外部文章（building effective agents、writing tools for agents、demystifying evals 等）不在本文语料内，只能标为 reference，不能当作本文可闭环能力。
- 「13 steps」的编号在正文只出现 01–13，但 Phase 3 内部五步是子流程，抽取时需区分主步骤与子步骤。
