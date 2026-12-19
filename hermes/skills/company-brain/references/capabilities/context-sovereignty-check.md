# Context Sovereignty Check

## R — Reading (verbatim source)

> "That's why, whether you're buying or building a Company Brain, one requirement should be non-negotiable: Treat context sovereignty as a requirement, whoever you buy from and whatever you build. Context lock-in compounds quietly. You pay it in every answer, every agent, and every workflow built on top of it. That is why the company brain has to be its own layer. It should sit above the platforms and the models, so it owes loyalty to neither."
>
> — Slite, *The Company Brain*, Ch. 6, p. 31.

---

## I — Interpretation

A brain earns its value by reading across all of a company's sources. That same reach means whoever operates it ends up holding the most complete, portable copy of the company's context in one place. The warning in the source is not about export formats: lock-in is measured by how much gets built on top of the brain — answers, agents and workflows — and that debt compounds silently, paid again with each new dependency.

The method is a decision-time check, not a post-hoc audit. For a candidate brain, map how it reaches each source, note any dependency on a single platform's bulk API or non-Marketplace access, list what will be built on top, then apply one non-negotiable requirement: the brain should sit above the platforms and the models, owing loyalty to neither. Where that independence is absent, record it as a risk instead of assuming a later migration will fix it. Platform-policy claims must be re-checked, because the source states them without citation and with a timestamp.

---

## A1 — Application example

### Example 1: Platform-policy lock-in illustration (source case)
- **Type and source**: Source-reported platform-policy illustration, not a measured study — Ch. 6, p. 30; Marc Andrusko (a16z) quote on API gating, p. 30.
- **Problem / input**: A team picks a brain that is a feature inside a suite, with ingestion depending on one platform's bulk API. The source states that, as of mid-2025, third-party tools could no longer bulk-index Slack messages and non-Marketplace apps were rate-limited and could not store historical data long-term.
- **How the method is applied**: (1) identify the platform tie in ingestion; (2) enumerate downstream answers, agents and workflows that would be built on the brain; (3) apply the independence requirement — is the brain its own layer above platforms and models, or a feature of one?; (4) flag the Slack claim as uncited and time-stamped for re-verification.
- **Conclusion**: The platform tie is a compounding lock-in exposure that belongs in the decision record now, not after workflows exist.
- **Result**: The source reports no measured outcome. The paper walkthrough (Stage 1.5 V2) produces a lock-in register, the independence requirement, and a re-check flag on the uncited Slack claim.

---

## A2 — Future trigger ★

### When does the user hit this?
1. Evaluating a brain that is a feature inside a suite the team already uses.
2. At a build-vs-buy decision, before signing, when ingestion relies on one platform's API.
3. After a platform tightens API access or rate limits and the brain's ingestion breaks.
4. When many agents or workflows are about to be wired onto one brain and switching cost is unexamined.
5. In an architecture review asking whether the brain should be its own layer or live inside a tool.

### Language signals (activate on these)
- "are we locked in?", "what if we switch vendors / cancel?", "is this just a feature of Notion / Slack?"
- "context sovereignty", "lock-in", "vendor lock-in", "own layer", "exit plan"
- "平台依赖", "供应商绑定", "数据主权", "锁定风险", "独立层", "退出方案"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `brain-build-vs-buy`: that picks a solution family by team size, worry and internal owner; this is the lock-in / independence check attached to that decision.
- vs a generic data-export portability check: export format alone is not the test here; the test is compounding dependency and whether the brain sits above platforms and models.
- vs `stale-context-failure-triage`: that diagnoses document staleness; this diagnoses dependency concentration.

---

## E — Execution

**Required inputs**: candidate brain (name/type); source platforms and how each is read (API / bulk / webhook / live); planned or existing downstream dependents (answers, agents, workflows); any available contract terms. If platform ties or downstream dependents are unknown, ask first — do not guess or invent contract clauses.

**Deliverable and completion criteria**: a populated lock-in risk register, one explicit independence verdict, and a short list of claims to re-check. No invented exit tests and no percentages asserted as measured results.

When activated, the agent should:

1. **Map ingestion dependencies** — for each source, record the access method and mark whether it depends on one platform's bulk API or non-Marketplace access.
   - Completion: every source has a method and a tie flag.
2. **Enumerate downstream dependents** — list the answers, agents and workflows that will sit on the brain, with an owner if known.
   - Completion: a written list. Stop condition: if none exist yet, record "greenfield — lock-in potential only" and continue.
3. **Apply the independence requirement** — decide whether the brain is its own layer above platforms and models, or a feature of one.
   - Completion: a verdict (own-layer / feature-of-X / unclear) with evidence.
4. **Compile the risk register** — for each platform tie record: abstraction layer present? fallback present? downstream dependents? compounding exposure? Flag any tie with neither abstraction nor fallback.
   - Completion: every row filled and each unmitigated tie flagged.
5. **Flag claims to re-check** — mark the Slack bulk-indexing claim and any other vendor/platform claim as time-stamped and uncited.
   - Completion: each such claim carries a "re-verify current state" tag.

**Output contract**: table columns [source | access method | platform-tied? | abstraction layer? | fallback? | downstream dependents | exposure flag], plus a one-line independence requirement and a "claims to re-check" list. Complete when all rows are filled, one independence verdict is stated, and no unmeasured figure is presented as fact.

---

## B — Boundary ★

### Do not use this skill when
- The question is answer accuracy or retrieval quality — a different concern.
- There is a single-tool knowledge base with no cross-source ingestion and no agent workflows — little lock-in surface.
- The need is a legal, data-residency or compliance review; sovereignty here is architectural, not legal.
- A purchase has already been finalised and the ask is routine vendor feature comparison.

### Warnings stated in the source
- "The brain has to be its own layer" is Slite's implemented position, not compared with suite-native alternatives that reject it.
- The Slack bulk-indexing claim is uncited and time-stamped mid-2025; no contract terms or exit test are given.

### Author blind spots / era limitation (Stage 0 critique)
- Standpoint: Slite sells Slite Agent, so the independence requirement is a product position.
- No benchmark shows an independent layer beats good retrieval over the source tools; the strongest counter-argument — that maintaining a second representation may cost more than fixing source systems — is untested.
- The category is a mid/late-2026 snapshot; the architecture chapter was already stale by interview time (p. 34).

### Confusable neighbours
- `brain-build-vs-buy` (u04), generic data-export / DX portability checks, `stale-context-failure-triage` (u02).

---

## Related skills (Stage 3)
- depends-on: none
- contrasts-with: generic data-export portability checks (format-level vs compounding dependency depth)
- composes-with: `brain-build-vs-buy`
