---
stage: mirror
created: 2026-11-14
tags: [cangjie, sharingan, hermes, skills]
---

# Hermes-format distilled skills — Ubuntu VM mirror v2.0.0 merge + v2.1.0 refresh

The Ubuntu VM's cangjie stack (2026-11-14 merge). Canonical knowledge lives in the
Obsidian vault (`Knowledge/40-Templates/cangjie/`); this directory is the distributable
mirror gathered into Sharingan at release v2.0.0.

- `skills/` — 13 distilled skills (Hermes format, <=60-char trigger-first descriptions)
- `cangjie-lightweight/SKILL.md` — the SHORT-FORM distillation path (tweets, clips, repos,
  papers -> one Hermes skill): fetch source, extract the method, author Hermes-format
  SKILL.md, install, mirror to vault + bundle releases. Routing rule: long-form
  (books/courses/podcasts) -> the RIA-TV++ pipeline (this repo's main skill);
  short-form -> this path.

| Skill | Version | Source |
|---|---|---|
| harness-eval-method/SKILL.md | 1.0.0 | garrytan/g-harness-evals repo @ edacaa8 + tweet 2121463161069228382, distilled 2026-11-13 |
| harness-starter-stack/SKILL.md | 1.0.0 | X post 2118759929947328571 (@Kiiiiira777, 2026-11-06): Dario Amodei clip + 14 free repos — all repos… |
| knowledge-base-builder/SKILL.md | 1.0.0 | session-built 2026-11-12 — FDE knowledge base build-on process, standalone cron spec |
| multi-agent-economy/SKILL.md | 1.2.0 | external repo |
| parallel-venture-validation/SKILL.md | 1.1.0 | X post 2119367655278723559 (@alvinfoo, 2026-11-08) — Paul Cheek (MIT Sloan) clip, transcript extract… |
| skepsis-application-framework/SKILL.md | ? | external repo |
| venture-machine/SKILL.md | 1.0.0 | session-built 2026-11-09 — venture machine operation (kanban funnel, driver, bots, triage, Sahati ex… |
| whatsapp-crew-bridge/SKILL.md | 1.0.0 | How Agents Use WhatsApp.md — operator brief, user-provided, distilled 2026-11-11 |
| cangjie-lightweight/SKILL.md | 1.0.0 | session-built pipeline skill (Oct-8 framework + 2026-11 policy sync) |

Policy: these files are mirrors; the vault stays canonical. No secrets — the 04:20
harness_sync-style fail-closed scans apply to any future mirror updates.

## v2.1.0 additions — Tier-1-hardened skills (local cangjie profile, 2026-11-14 fleet audit)

All added skills passed the NVIDIA SkillEvaluator Tier-1 gate (1 residual error each =
environment-blocked skillspector; full reports in the cangjie workspace `skills-audit-r3/`).

| Skill | Version | Source |
|---|---|---|
| mediacrawler-cangjie/SKILL.md | 1.0.0 | session-built — crawl → distill pipeline runbook |
| skillevaluator-harness/SKILL.md | 1.0.0 | session-built — NVIDIA SkillEvaluator external-validation layer |
| venture-validation-machine/SKILL.md | 1.0.0 | composed umbrella — parallel-venture-validation × venture-machine × poteto-swarm-method |
| wechat-video-ingest/SKILL.md | 1.1.0 | session-built — WeChat Channels → OCR ingest |
| youtube-crawler/SKILL.md | 1.0.0 | session-built — YouTube transcript collector |

## Mirror policy (v2.1.1)

Distilled *bundles* (llms-from-scratch, karpathy-llm-usage) and the FDE funnel
(10 cards + router) are **deliberately not mirrored** here: their production workflow
is the same RIA-TV++ pipeline Sharingan ships, but their canonical outcomes live in
the Obsidian Vault (`Knowledge/40-Templates/cangjie/` + installed profile skills).
Sharingan mirrors process and infrastructure, not vault-canonical outputs.

## v2.2.1 doctrine swap — Tetherline supersedes poteto-swarm-method

`tetherline-doctrine` removed from the mirror: its content was merged into
[Tetherline](https://github.com/0x-wzw/tetherline) (the doctrine of bounded autonomy —
poteto-core, estate-hardened) with full attribution. The six Tetherline skills
(tetherline-doctrine, tetherline-protocol, trust-ladder, verification-skill-builder,
swarm-org-design, sample-and-garden) are the deployable doctrine and are synced from
the tetherline repo, not mirrored here (same policy as vault-canonical outputs:
Tetherline's repo is canonical for doctrine).

## v2.4.0 — WeMM-Video Tier-1 distilled bundle (craft layer)

Distilled from [arXiv:2611.26409](https://arxiv.org/abs/2611.26409) and
[Tencent/WeMM-Video](https://github.com/Tencent/WeMM-Video) via RIA-TV++ v2.5.
All entries carry `metadata.layer: craft`, `stack-source: repo:0x-wzw/Sharingan`,
and passed the NVIDIA SkillEvaluator Tier-1 gate (8/8 PASS).

| Skill | Version | Role |
|---|---|---|
| wemm-video-router/SKILL.md | 1.0.0 | source router for 4 retained router cards |
| progressive-modality-curriculum/SKILL.md | 1.0.0 | freeze-what-works curriculum for new modalities |
| timestamped-token-interleaving/SKILL.md | 1.0.0 | explicit time axis before fusing temporal streams |
| failure-mode-ordered-post-training/SKILL.md | 1.0.0 | stage order by diagnosed failure mode |
| teacher-allocation-by-capability/SKILL.md | 1.0.0 | teacher choice for retention vs improvement |
| anti-repetition-loop/SKILL.md | 1.0.0 | offline hard negatives + LoRA-only rounds |
| reward-routing-by-verifiability/SKILL.md | 1.0.0 | rule/rubric/teacher reward routing |
| dimension-based-evaluation/SKILL.md | 1.0.0 | dimensions, metric conventions, provenance |

Full evidence trail (overview, candidates, verified units, RIA cards, DIGEST,
blind trigger tests, output tasks) lives in the gitignored working directory
`books/wemm-video/` and is installed locally; only the compiled skills are mirrored here.

## v2.4.1 — Firecrawl pack

| admin-internal-listener-exposure/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| before-production-hardening-gates/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| dev-vs-selfhost-env-isolation/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| engine-forcing-precedence/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| firecrawl-source-router/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| llm-extraction-model-selection/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| prompt-injection-capability-triage/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |
| verification-done-criteria/SKILL.md | 1.0.0 | firecrawl/firecrawl @ 41b36df, RIA-TV++ Stage 1.5 distilled 2026-11-21 |

## v2.4.2 — Company Brain Tier-1 distilled bundle (craft layer)

Distilled from the Slite ebook *The Company Brain* (2026, 41-page print edition;
requested chapter 1 at `slite.com/ebooks/company-brain/content/chapter-1` yielded
only an intro blurb, so the user-supplied PDF is the primary source) via RIA-TV++ v2.5.
Compiled in `single` mode by explicit user choice: one discoverable entry with
8 internal capability cards. Frontmatter carries `metadata.layer: tier1-distilled`,
`metadata.stack-source: repo:0x-wzw/Sharingan`, `approval_source: agent`,
`read_scope: profile` and a source line. Internal Stage-4 pass: 48 blind trigger
prompts (F1 1.000 for all 8 capabilities, 0 sibling confusions) and 16 real output
cases (new 16/16 vs without 6/16). External keyless Tier-1 quality gate: 90.2/100
Grade A PASS; `validate_skill_pack.py` 0 errors / 0 warnings. Tier 2/3 and live
Skill Lift are `SKIPPED-ENV` (LLM key + Docker required).

| Skill | Version | Role |
|---|---|---|
| company-brain/SKILL.md | 1.0.0 | single entrypoint; 8 capability cards under `references/capabilities/` |

Full evidence trail (Stage 0 overview, 138 candidates, verification, coverage audit,
RIA cards, Zettelkasten links, DIGEST, eval suites) lives in the gitignored working
directory `books/company-brain/`; only the compiled skill is mirrored here.
