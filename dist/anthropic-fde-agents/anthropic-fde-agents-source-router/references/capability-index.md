# 能力索引（完整版）

| capability_id | 标题 | 重要度 | 意图 | 关键词 | 能力卡 |
|---|---|---|---|---|---|
| cap.anthropic-fde-agents.agent-idea-triage | Agent 想法分流与就绪判定 | critical | 这个场景该不该做 agent；是否 ready to build；如何分流 agent 想法；agent-shaped 判定 | agent-shaped、ready to build、prioritization、triage、checkpoint、Build Delay Redirect Backlog、双清单、四去向 | capabilities/agent-idea-triage.md |
| cap.anthropic-fde-agents.agent-discovery-ard | Agent 发现与 ARD 撰写 | high | 如何做 agent 发现；怎么写 ARD；收集基线指标；七段式需求文档 | discovery、ARD、baseline metrics、seven-section、owner、edge cases、SOP、recording、发现、需求文档 | capabilities/agent-discovery-ard.md |
| cap.anthropic-fde-agents.agent-architecture-platform | Agent 架构与平台设计 | high | 设计 agent 架构；设计 agent 平台；MCP server 怎么规划；hosting 如何选择 | architecture、platform、MCP、runtime、infrastructure、hosting、reimagine、target state、架构、平台设计 | capabilities/agent-architecture-platform.md |
| cap.anthropic-fde-agents.agent-eval-engineering | Agent 验收标准与 Eval 工程 | critical | 怎么定义验收标准；构建 golden dataset；eval 数据怎么选；加权 grader 怎么设计 | acceptance criteria、acceptance bar、golden dataset、grader、eval、fallback ladder、held-out、production snapshot、验收、评测集 | capabilities/agent-eval-engineering.md |
| cap.anthropic-fde-agents.agent-hillclimb | Agent Hillclimb 迭代改进 | critical | 怎么改进 agent 表现；失败模式怎么聚类；ground truth 错了怎么办；hillclimb 何时停止 | hillclimb、cluster failures、ground truth、versioned release、stop rule、budget、iteration、迭代、失败聚类 | capabilities/agent-hillclimb.md |
| cap.anthropic-fde-agents.agent-go-live | Agent 上线与 Go/No-Go | critical | 怎么上线 agent；go/no-go 怎么判；shadow mode 怎么做；rollout 与回滚计划 | go-live、shadow mode、go/no-go、rollout、cutover、rollback、smoke test、change management、上线、灰度 | capabilities/agent-go-live.md |
| cap.anthropic-fde-agents.agent-sustain | Agent 上线后持续运营 | high | 上线后谁来维护 agent；怎么做 agent 持续运营；SOP 与 agent 指令如何同步；复用产出怎么规划 | sustain、owner、release process、SOP sync、regression eval、drift、reuse、reusable artifacts、持续运营、交接 | capabilities/agent-sustain.md |
| cap.anthropic-fde-agents.front-load-schedule-risk | 前置排期风险工作 | medium | 排期风险工作怎么前置；评审何时启动 | schedule risk、day one、review、front-load、排期、评审 | capabilities/front-load-schedule-risk.md |
| cap.anthropic-fde-agents.phase3-build-steps | Phase 3 五步构建顺序（f14） | medium | Phase 3 有哪些步骤；构建顺序怎样 | build steps、ordering、overlap、Phase 3、构建顺序、五步 | capabilities/phase3-build-steps.md |
| cap.anthropic-fde-agents.day-zero-prototype | Day-zero 原型组装（f15） | medium | 首个原型怎么做；day-zero 原型规格 | prototype、day-zero、SOP、ARD、prompt、tools、原型 | capabilities/day-zero-prototype.md |
| cap.anthropic-fde-agents.sme-review-harness | SME 评审 UI 与评测 harness（f17） | medium | SME 怎么评审输出；评测 harness 怎么搭 | SME review、harness、feedback loop、UI、评审、反馈 | capabilities/sme-review-harness.md |
| cap.anthropic-fde-agents.prototype-vs-production | 原型快生产慢的周边工作 | high | 为什么上线比原型慢；长周期工作是什么 | prototype、production、long pole、access、SME、compliance、原型、生产化 | capabilities/prototype-vs-production.md |
| cap.anthropic-fde-agents.stakeholder-surprises | 利益相关者期望与后期意外 | medium | 怎么避免后期意外；stakeholder 期望怎么对齐 | stakeholder、expectations、late surprise、playbook、期望、意外 | capabilities/stakeholder-surprises.md |
| cap.anthropic-fde-agents.day-one-review-list | Day-one 依赖评审清单 | medium | 第一天要启动什么评审；上线依赖清单 | access、environment、security、architecture、review、day one、评审 | capabilities/day-one-review-list.md |
| cap.anthropic-fde-agents.phase3-ordering-plan | Phase 3 顺序计划（p17） | medium | Phase 3 计划怎么排；五步如何映射 | Phase 3、ordering、plan、eval、hillclimb、launch、顺序 | capabilities/phase3-ordering-plan.md |
| cap.anthropic-fde-agents.prototype-spec-skeleton | 原型规格骨架（p18） | medium | 原型规格怎么写；四要素有哪些 | prototype spec、skeleton、SOP、ARD、prompt、knowledge、规格 | capabilities/prototype-spec-skeleton.md |
| cap.anthropic-fde-agents.codefree-review-loop | 无代码评审与 harness 循环（p21） | medium | 一键 harness 怎么用；评审循环怎么闭环 | code-free、SME UI、one-command、harness、feedback、评审循环 | capabilities/codefree-review-loop.md |
| cap.anthropic-fde-agents.pre-kickoff-levers | Pre-kickoff 三项排期杠杆 | medium | 开工前要准备什么；排期杠杆有哪些 | pre-kickoff、readiness、SME time、up-front criteria、开工、杠杆 | capabilities/pre-kickoff-levers.md |
