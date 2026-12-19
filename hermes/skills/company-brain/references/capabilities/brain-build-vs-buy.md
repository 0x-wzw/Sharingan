# Brain Build-vs-Buy Decision

## R — Reading (verbatim)

> "The cleanest way to see them is to ask who runs the upkeep and whether the brain is its own layer or a feature of something else. The map splits into four families."
>
> — Slite, *The Company Brain*, Chapter 6 ("Where the market is"), p. 31.

## I — Interpretation

The highest-cost, hardest-to-reverse decision in a brain project is whether to build in-house or buy, and which kind of solution to pick. The book reduces a crowded market to two axes: who maintains the brain (you or the vendor) and whether it is its own independent layer or a feature of another product. Crossing them gives four families: self-hosted patterns (you build and maintain, independent), dedicated company brains (vendor maintains, independent), memory SDKs (you build, but memory stays tied to one product's users and sessions rather than becoming shared company context), and bundled incumbents (vendor maintains, but the layer exists to make one suite smarter, not to span your stack). The decision procedure is to record three prompts — team size band, the single biggest adoption worry, and whether the internal owner is technical — place the org on the two axes, shortlist a family, and then apply the in-house gate: does the company really want to maintain ingestion, retrieval, permissions, evaluation and governance indefinitely? Finally, list the five buyer concerns (accuracy, privacy/permissions, maintenance burden, cost, setup effort) to resolve before deployment. All percentages in this chapter are self-reported survey figures — they describe respondents' worries and preferences, not measured outcomes or costs, and must never be presented as measurements.

## A1 — Application Example

### Example 1 — synthetic paper walkthrough (not a source case)
- **Type & source**: Clearly labelled synthetic walkthrough — the V2 paper exercise recorded in verified.md (u04); NOT an author case and NOT a real procurement. The source supplies the axes and prompts but not a worked answer: the print edition omits the answer→family mapping table because the interactive matcher was not accessed (gap n03 in verified.md). Do not present the shortlist below as a source result.
- **Input/problem**: 40-person team; non-technical owner; top worry "wrong answers"; no internal AI team.
- **How the method was applied**: Team size falls in the 1–50 band; the owner is non-technical and there is no internal team to maintain a system. On the upkeep-owner axis this points to vendor-maintained; on the independence axis, needing shared context across the stack points to its own layer. That combination shortlists dedicated company brains. The in-house gate fails: the org does not want to maintain ingestion, retrieval, permissions, evaluation and governance indefinitely. The five concerns are then listed as questions to resolve before deployment — accuracy, who sees what, maintenance burden, running cost, setup effort. (The source reports concern figures such as 77% accuracy and 63% privacy as self-reported survey responses; 47%/28%/25% self-hosted/memory-SDK/dedicated and 17% with a working brain are likewise self-reported, not measured.)
- **Conclusion**: A small non-technical team worried about wrong answers is steered toward a vendor-maintained, independent family rather than self-hosting or a memory SDK.
- **Outcome**: Expected/observed output is a shortlist with the axes and gate recorded, not an actual purchase or a validated success.

### Example 2 — source case: a memory SDK mistaken for a brain (source case)
- **Type & source**: Source case — the "Memory SDKs" family description, Chapter 6, pp. 32–33, plus the builder consensus on permanent maintenance (p. 35). Descriptive, not a measured comparison.
- **Input/problem**: A team considers a developer memory SDK as "our company brain".
- **How the method was applied**: The independence axis exposes that such memory "stays tied to the product's users, sessions, and workflows, rather than becoming shared context for the whole company"; the upkeep axis shows the team would still build it.
- **Conclusion**: It fails the independence test and is excluded from a shared-brain shortlist — this is the nearest trap the second axis is designed to catch.
- **Outcome**: The source reports the distinction as a category definition; no benchmark or cost comparison is provided (unstated).

## A2 — Future Trigger ★

### Situations where this skill is needed
1. Asked "should we build our own company brain or buy one", or "which tool should we pick".
2. Evaluating a memory SDK or a suite's built-in AI feature as "our brain" — need to catch that it is not shared, independent company context.
3. A procurement or budget cycle where the team is small or the owner is non-technical.
4. Asked "can we build this in-house" — need the in-house maintenance gate.
5. Re-opening a prior build/buy decision because the market moved.

### Language signals
- "build or buy", "which brain should we pick", "should we build it in-house", "can our team maintain this"
- "is Notion AI / a memory SDK a company brain", "who would own it internally", "what worries us most is wrong answers"
- "自建还是采购", "该买哪个 brain", "我们能不能自己搭", "这个算不算公司大脑", "谁来维护", "预算够不够"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `context-sovereignty-check` (u05): deep-audits lock-in of a chosen candidate; this skill selects the family and ownership first.
- vs `company-brain-architecture-canvas` (u01): specifies the four components once a family is chosen; this skill does not design components.
- vs `stale-context-failure-triage` (u02): diagnoses present failures; this skill addresses a procurement decision.
- vs generic tool/vendor selection or build-vs-buy for ordinary software: those lack the independence axis and the memory-SDK trap specific to company brains.

## E — Execution

**Required inputs**: team size band (1–50 / 51–200 / 200+); the single biggest adoption worry (wrong answers / who sees what / setup and upkeep / running cost); whether the internal owner is technical and whether an internal AI team exists; whether independence across the stack is required; current suite/tools. If team size, top worry or the internal owner are unknown, ask — do not fill them from guesswork.

**Output contract**: a shortlist table with columns [family, candidate, upkeep-owner axis, independence axis, in-house gate result, five-concern checklist, open gap]. Completion = both axes recorded with reasons, the gate result recorded, at least one family shortlisted, and no family conflated with a memory SDK or a suite feature.

When activated, the agent should execute:

1. **Collect the three decision prompts** — team size band, top worry, internal owner technical or not. Completion: all three recorded with the source context.
2. **Place the org on both axes** — upkeep owner (you vs vendor) and independence (its own layer vs a feature of something else). Completion: a position on each axis with a one-line reason.
3. **Map the position to one or two families** among self-hosted patterns, dedicated company brains, memory SDKs, bundled incumbents. Completion: a shortlist with a reason per family. Stop condition: if the candidate is a memory SDK or a bundled suite feature but the user needs shared independent context, mark it "not a brain for this need" and exclude it.
4. **Apply the in-house gate** for any self-hosted option: does the org want to maintain ingestion, retrieval, permissions, evaluation and governance indefinitely? Completion: gate result recorded; if no, drop self-hosting and move to a vendor-maintained family.
5. **List the five concerns to resolve before deployment** — accuracy, privacy/permissions, maintenance burden, cost of daily ingestion and maintenance, setup effort. Completion: each concern has a concrete pre-deployment question; all figures cited alongside are labelled self-reported survey responses, not measured results.
6. **Write the shortlist** and re-check it against current market state. Completion: the output contract fields are filled; note that the source's answer→family mapping table is unavailable (interactive tool not accessed) so this is a reasoned placement, not a lookup.

**Stop conditions**: team size/worry/owner missing → ask; no independence requirement and a suite feature is acceptable → bundled incumbents may stay on the list, with that assumption stated; decision is about LLM model choice or ordinary software procurement → out of scope.

## B — Boundary ★

### When not to use this skill
- Designing the brain's internal architecture (u01) or auditing lock-in in depth (u05).
- Procurement unrelated to company brains, or choosing an LLM/model vendor.
- A personal second brain with no team or shared-context requirement.

### Failure modes warned about in the source
- Only 17% of people have a working brain (reported survey figure) — building one that serves a whole team is genuinely hard, not a weekend project.
- What kills brains is maintenance; "most DIYers walk away from working brains because of the upkeep" (p. 34, asserted without failure data).
- A memory SDK is not a brain: its memory stays tied to one product's users, sessions and workflows (p. 32).
- A bundled incumbent is designed to make its suite smarter, not to create an independent brain across the stack (p. 32).
- Buyer concerns "will naturally surface afterward" if not tackled before deployment (p. 29).

### Author blind spots / era limits (Stage 0 critique)
- No TCO or cost model; the print edition omits the answer→family mapping table (interactive tool not accessed); the four families are inductive and vendor-framed. The 47%/28%/25% family split, the 17% working-brain figure and the concern percentages are all self-reported survey responses, not measured outcomes.
- Slite sells a dedicated Company Brain (Slite Agent), and "its own layer" plus the standalone-vendor framing favour its product; suite-native alternatives are not compared.
- Strongest counter-argument: an independent second representation may cost more than fixing source systems, and no benchmark shows a brain beats good retrieval over the originals.
- Era limit: the market is a mid/late-2026 snapshot in a category less than six months old, so any decision must be reopened as the market moves; the architecture chapter was already stale by interview (p. 34).

### Confusable neighbours
- Generic tool/vendor selection, RAG stack selection, data-platform procurement, ordinary build-vs-buy analysis, context-sovereignty audit (u05).

## Related skills (Stage 3)
- depends-on: none
- contrasts-with: `company-brain-architecture-canvas` (chooses the solution family; this specifies components once a family is on the table)
- composes-with: `context-sovereignty-check`, `company-brain-architecture-canvas`
