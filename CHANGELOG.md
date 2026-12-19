# Changelog

## [2.4.2] - 2026-12-19

### Added

- **Company Brain Tier-1 distilled bundle** (`hermes/skills/company-brain/`): one
  single-mode entry with 8 internal capability cards distilled from the Slite ebook
  *The Company Brain* (2026) via RIA-TV++ v2.5. Seven capabilities promoted, one
  budget-demoted router card, all eight preserved in the bundle.
- Evidence trail in the gitignored `books/company-brain/` working directory:
  Stage 0 Adler overview, 138 candidates from five extractors, triple verification,
  coverage audit, RIA++ cards, Zettelkasten links, 21-term glossary, DIGEST,
  trigger and output eval suites.

### Changed

- `docs/STACK.md`: craft layer 116 → 117; distribution 195 → 196; stack map v2.2.3.
- `hermes/INDEX.md`: new v2.4.2 Company Brain bundle section.
- `README.md`: distilled-bundles row now names WeMM-Video and Company Brain.
- `sharingan.version` set to 2.4.2; `cangjie.version` stays 2.5.0 upstream.

### Fixed

- `.gitignore`: exclude `dist/` build output (previously only `dist_build/` was
  ignored, leaving compiled bundles as untracked noise after a Stage 5 compile).

### Verification

- 48 blind trigger prompts: F1 1.000 across all 8 capabilities, 0 sibling confusions.
- 16 real output cases: `new_skill` 16/16 vs `without_skill` 6/16 mechanical assertions.
  Eight assertion markers were corrected with recorded reasons; no expected answer
  or skill text was changed to pass a test.
- `validate_skill_pack.py`: 0 errors, 0 warnings on both the dist and installed copies.
- Keyless SkillEvaluator Tier 1: 90.2/100 Grade A PASS; publication eligibility
  INCOMPLETE (expected). Tier 2/3 and Skill Lift `SKIPPED-ENV`.
- `cangjie.py doctor` PASS; all installed SKILL.md frontmatter YAML-valid.

## [2.4.0] - 2026-11-21

### Added

- **WeMM-Video Tier-1 distilled bundle** (`hermes/skills/`): 8 discoverable entries —
  1 source router (`wemm-video-router`) plus 7 promoted skills distilled from
  [arXiv:2611.26409](https://arxiv.org/abs/2611.26409) and the Tencent/WeMM-Video
  repo. All 11 verified capabilities (including 4 router cards) are in the local
  bundle `books/wemm-video/` (gitignored working dir).
- Full evidence trail: Stage 0 overview, 5 extractor files (96 candidates),
  triple verification, coverage audit, RIA++ cards, Zettelkasten `also_read` links,
  DIGEST, blind trigger tests, and real-output tasks.

### Changed

- `docs/STACK.md`: craft layer 100 → 108; WeMM-Video pack tagged
  `stack-source: repo:0x-wzw/Sharingan`.
- `hermes/INDEX.md`: new v2.4.0 distilled bundle section.
- `sharingan.version` set to 2.4.0; `cangjie.version` remains 2.5.0 upstream.

### Fixed

- `scripts/compile_pack.py`: quote `cangjie.source-title` via `json.dumps` so source
  titles containing `: ` no longer break compiled SKILL.md frontmatter (recorded in
  `scripts/LOCAL_DIFF.md`).

### Verification

- Bundle schema valid (11 capabilities); `validate_skill_pack.py`: 0 errors, 0 warnings.
- NVIDIA SkillEvaluator Tier 1: 8/8 PASS, 0 failed (publication eligibility Incomplete
  = skillspector unavailable, recorded as environment-blocked).
- Blind trigger tests: 41/42 (97.6%); one ambiguous prompt replaced and retained as
  a dual-accept regression. Real output tasks: 14/14 PASS.

## [2.3.0] - 2026-11-19

### Added

- **REA harness** (`harness/rea/SKILL.md`): artifact-level evidence provider for the
  RIA-TV++ pipeline. Uses [morluto/rea](https://github.com/morluto/rea) v6.9.0
  (MIT, npm `rea-agents`) at Stage 1 (new source type: app/bundle/binary), Stage 1.5
  V1 (source-sufficiency evidence), and Stage 4 (grounding of implementation claims).
- Scope rule: REA is evidence, not validation. It never replaces triple verification
  and never produces a SkillEvaluator score. Engine gaps are `SKIPPED-ENV`, never passes.
- Upstream prerequisites and pitfalls documented: Node 22.x >=22.23.4 / 24.x >=24.22.1
  / 26.12.1+, dry-run before `rea setup`, npx-cache durability, 255 MCP tools.

### Changed

- `docs/STACK.md`: harness layer 7 → 8, sync topology notes the new skill.
- `README.md`: harness additions table now lists artifact evidence alongside the
  external validation gate.
- `sharingan.version` set to 2.3.0; `cangjie.version` remains 2.5.0 upstream.

## [2.4.1] - 2026-11-21

### Added

- **Firecrawl pack** (`hermes/skills/`): 8 source-grounded skills distilled from
  `firecrawl/firecrawl` @ `41b36df` — a source router plus 7 promoted capabilities:
  `dev-vs-selfhost-env-isolation`, `admin-internal-listener-exposure`,
  `before-production-hardening-gates`, `llm-extraction-model-selection`,
  `prompt-injection-capability-triage`, `engine-forcing-precedence`,
  `verification-done-criteria`.
- Stage 0 + Stage 1.5 evidence trail under `books/firecrawl/` (report, overview,
  coverage audit, quote recheck, source manifest). Explicit gaps T1 (first-scrape
  tutorial) and T6 (full agent/MCP onboarding) stay external and are NOT claimed.

### Fixed

- All 11 Stage-1.5 quote defects repaired before compile: 8 non-verbatim quotes
  restored from source, 3 over-length quotes shortened; 3 wrong file paths
  corrected. Independent recheck: 0 mismatch / 0 overlength / 0 invalid paths.
- `skill_eval.py` wrapper now honours reviewed, unexpired exception rows
  (`skill|validator|reason|reviewer|expires`) for documented false positives.

### Verification

- Capability bundle schema valid (7 capabilities); compiler hard-gate clean.
- Tier-1 gate on all 8 compiled skills: 8/8 PASS (86.5–89.0, grade B); 6 clean,
  2 via reviewed Security Scan exception for verbatim third-party documentation.

版本口径：`cangjie.version`（根 `SKILL.md` metadata）是上游流水线权威版本号；`sharingan.version` 是本 fork 的发布版本号。
schema 各自带 `schema_version` 独立演进；宿主锁定的盲测与阈值定标是另行记录的运行时证据，
不与仓库发布版本号混为一谈。

## [2.5.0] - 2026-08-30

### 2026-09-13 补充优化（版本号不变）

- **工具书友好的三重验证**：V1 改为来源充分性，单处完整机制可保留；V2 检验适用范围内的新输入执行；V3 检查任务增益，不把作者独创或反常识当通用门槛。
- **内容去向可审计**：分开记录 verified / reference / needs_review / rejected；原书关键任务清单独立于旧通过项，重要内容不静默消失。
- **可操作内容提取**：补齐流程、公式、单位、字段、排障与例题；合成演练明确标记，不冒充作者经历。
- **输出评测修复**：缺失输出计入分母，失败/未完成返回非零；增加 JSON 精确值和数值容差断言，隔离各变体产物。
- **资源随包交付**：single/pack 可携带显式声明的 UTF-8 脚本与 CSV/JSON/Markdown 模板，拒绝越界、符号链接及二进制。
- **回归与发布包**：增加 26 项自动化回归、10 个合成分流样本和 3 个输出任务示例；更新 DeepSeek Harness 包，新增通用 ZIP 及 SHA256。真实书籍效果仍需原文和宿主实测，不把合成样本当效果提升证据。
- **发布口径**：仍为 2.5.0；保留首次发布标签，刷新同一 Release 的安装附件。包内 `BUILD_INFO.json` 标注补包日期与源码提交，GitHub 自动源码归档仍对应原始标签。

基于《倉頡 Skill 优化方案》v1.3.1（`docs/plans/2026-08-23-cangjie-skill-optimization-plan.md`）
的正式发布。产品目标：解决「一本书蒸馏出十几个 Skill」的安装/认知成本问题，
同时把蒸馏、编译、更新、修复和评测收敛为可复现的工程链路。

### Added

- **DeepSeek Harness v2.5.0 Bundle**：补充 `dsh-cangjie-skill-2.5.0.tgz`
  与 SHA256 校验文件；包内包含 Capability Bundle 方法论、统一 CLI、schemas、
  extractors、templates 和迁移文档，并通过临时 `DSH_HOME` 安装与配置识别验证。
- **Capability Bundle 单一事实源**（`.cangjie/capabilities/`）与全套 schema：
  `capability` / `capability-bundle` / `output-decision` / `source-manifest` /
  `change-set` / `dependency-graph` / `eval-suite` / `failure-case` /
  `contracts/source-document` / `contracts/chunk`。
- **双输出模式编译器**：`compile_single.py`（single / router 视图）、
  `compile_pack.py`（compact pack，含 destinations 不变量校验）、
  `select_output_strategy.py`（single-first-v1 auto 决策）。
- **统一 CLI `cangjie.py`**：doctor / migrate-legacy / compile / replan-output /
  update / repair / rollback / eval / benchmark。发布链路带 per-run workdir、
  写锁、staging 校验、本地手改检测（三选一保护）、原子发布与快照回滚。
- **阶段 1.6 晋级门**（`methodology/03b-stage1.6-promotion-gate.md`）：
  五判据 + 预算约束 + split-on-evidence 演化机制。
- **预处理确定性层**：`build_chunks.py`（SourceDocument + 结构化 chunk + 确定性缓存）、
  `build_index.py`（SQLite FTS5，中文 bigram）；提取器分型
  （framework/principle 全文扫描，case/counter-example/glossary 检索式 + 硬覆盖门）。
- **增量更新与修复**：`diff_sources.py`（chunk 级 diff → change-set）、
  `impact_analysis.py`（依赖图构建 + 影响分析）、`apply_skill_patch.py`
  （事务性补丁 + 自动回滚）、`update_flow.py` / `repair_flow.py`
  （九类诊断分类，语义环节交给 Agent）。
- **评测工具链**：`run_trigger_evals.py`（固定种子切分 / 盲测任务包 / 判分）、
  `run_output_evals.py`（匿名三变体 / 机械断言）、`benchmark.py`（A 类静态指标 +
  过程代理指标聚合）。
- **Registry v2**：`registry-entry.schema.json` 改为 v1/v2 `oneOf` 分发器，
  v2 新增 `output_mode` / `entrypoint_count` / `capability_count` / `router_entrypoint`；
  网站目录、卡片、安装提示按模式展示；`validate-registry.mjs` 强制 v2 不变量。
- **CI**：`pipeline-check.yml`（books 包校验、Bundle schema 校验、编译确定性冒烟）。
- **基准资产**：Naval 试点 Bundle 回填、50 条任务集（task-set-v2）、
  静态路由评测报告、正式编译产物 A 类指标（`benchmarks/naval/metrics-v2/`）。
- **官网依赖安全升级**：Astro 升级到 7.2.9、js-yaml 升级到 5.4.1，
  发布锁文件通过 `npm audit`（0 vulnerabilities）。

### Changed

- 根 `SKILL.md` 与 `methodology/` 阶段 2–5：产出对象从 SKILL.md 文件改为
  Bundle 能力卡 + 元数据，交付统一走 `cangjie.py compile`。
- 阶段 0 新增「目的」输入（通读吸收 / 高频任务），作为输出模式决策依据。

### Deprecated

- 「一书一堆平铺 Skill」（legacy pack）不再是新蒸馏的产出形态；
  已有产物继续被 registry v1 与网站兼容。迁移见
  `docs/migrations/2026-08-25-v2.0-to-v2.1.md`。
