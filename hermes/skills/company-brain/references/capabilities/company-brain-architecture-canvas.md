# Company Brain Architecture Canvas

## R — Reading (verbatim)

> "We looked inside a dozen company brains for this book, open source and commercial, personal and company-wide, DIY and bought. They differ everywhere except in one place. Each one decomposes into the same four components. The brain gets signals, it remembers, it dreams and prunes, and it speaks when spoken to."
>
> — Slite, *The Company Brain*, Chapter 4 ("The Architecture of a Company Brain"), p. 19.

## I — Interpretation

Different brains use wildly different technology, but the book claims they all answer the same four design questions, so a configuration can be specified by answering each one. Getting signals asks how context moves from the tools that produce it (chat, CRM, docs, tickets) into the brain, trading freshness against cost and noise among scheduled pulls, event capture, agent-written structured summaries, and live retrieval that stores nothing. Remembering asks what form the stored knowledge takes — plain files, documents, a vector index, a knowledge graph, or a deliberate combination — because that form decides which questions can be answered later. Dreaming and pruning asks how the brain keeps itself current without being told: consolidation runs, time decay, drift detection, and review queues. Speaking and searching asks how people and machines get answers out: chat, hybrid search underneath it, a headless API/MCP endpoint, or a dedicated app. The method is to make one explicit choice per row, record its trade-off, and check the whole configuration still covers both human readers and machine consumers. This is a design vocabulary, not a validated recipe: the book gives no selection criterion or benchmark and admits the architecture chapter was already stale by interview time.

## A1 — Application Example

### Example 1 — the book's worked configuration (source case)
- **Type & source**: Source case — the book's own "One example configuration of many", Chapter 4, p. 22, with the Slite Agent teardown on p. 28. This is the vendor's own product configuration, described, not measured.
- **Input/problem**: Need a brain configuration that keeps existing docs as the store while adding maintenance and both human and machine access.
- **How the method was applied**: All four rows are populated. Getting signals — live-sync across "100+ sources" (a vendor capability claim, not a measured count). Remembering — docs stay the store, with verification tags, owners and expiry windows. Dreaming and pruning — auto-maintenance fact-checks docs against other data and places suggested updates as side-by-side diffs in a triage view. Speaking and searching — cited answers in app and API, plus an MCP server other agents can query.
- **Conclusion**: A complete configuration fills all four rows; here docs remain the store while maintenance and machine access are added around them.
- **Outcome**: The source reports only the configuration itself. No accuracy, latency or cost result is given (unstated); the maintenance sub-routines are detailed in a separate unit.

### Example 2 — synthetic paper walkthrough (not a source case)
- **Type & source**: Clearly labelled synthetic walkthrough — the V2 paper exercise recorded in verified.md (u01); NOT an author case and NOT a real run.
- **Input/problem**: 60-person org on Slack, Notion and GitHub; no dedicated maintainer; needs agent API access.
- **How the method was applied**: Scheduled pulls for Notion/GitHub and event capture for Slack; documents plus a vector store; consolidation, drift detection and a review queue; chat plus an API/MCP endpoint, with the trade-offs written beside each choice.
- **Conclusion**: A four-row config that records the missing maintainer as an explicit gap rather than assuming it away.
- **Outcome**: Expected/observed output is a written configuration; no production result exists.

## A2 — Future Trigger ★

### Situations where this skill is needed
1. Asked to design a company brain / internal knowledge layer from scratch and to decide how to ingest, store, maintain and expose context.
2. A wiki or RAG project failed because it only had ingestion and search; the user wants a complete configuration blueprint.
3. Asked to check whether a planned brain covers all necessary parts, with both human and agent consumers in scope.
4. During a build-vs-buy follow-up, asked to sketch the target architecture once a solution family is chosen.
5. Asked "what should our AI memory / knowledge stack look like" across several tools and consumer types.

### Language signals
- "design our company brain", "how should we set up our knowledge layer", "what components do we need"
- "we need agent API / MCP access to our docs", "where do we store memory — files, vector DB or graph?"
- "设计公司大脑", "搭建知识层", "我们要用什么架构存知识", "帮我画一个 brain 配置"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `brain-build-vs-buy` (u04): chooses the solution family and upkeep ownership; this skill specifies the four components once a family is on the table.
- vs `context-sovereignty-check` (u05): audits lock-in of a candidate; this skill does not score independence.
- vs `stale-context-failure-triage` (u02): diagnoses an existing failure; this skill designs a configuration.
- vs `capture-at-place-of-work` (u07): changes one workflow so capture becomes a side effect; this skill decides the whole signal row.
- vs generic RAG / document-store design: those cover storage and retrieval only; this skill forces the maintenance and machine-access rows too.

## E — Execution

**Required inputs**: source inventory (which tools hold context, e.g. Slack, Notion, GitHub, CRM); velocity and noise per source; consumer types (human readers, agents, machine endpoints); storage constraints; whether a maintenance owner exists; how costly a wrong write is. If any of these are missing, ask — do not silently assume a maintainer or an endpoint.

**Output contract**: a written four-row configuration table with columns [component, chosen option(s), one-line rationale/trade-off, open gap]. Completion = all four rows populated, every listed source mapped to a signal option, and the machine-access decision stated explicitly.

When activated, the agent should execute:

1. **Inventory sources and tag velocity** (slow-moving / fast-moving / noisy). Completion: every source tagged with a reason.
2. **Choose the getting-signals option per source** from scheduled pulls, event capture, agent ingestion, or inference-time retrieval. Completion: each source has one option plus a freshness-vs-cost-vs-noise rationale.
3. **Choose the remembering form** (plain files / documents / vector index / knowledge graph, or an intentional pairing). Completion: the form is written with the questions it enables and its upkeep cost; do not invent fusion or ranking mechanics the source does not specify.
4. **Choose maintenance routines** from consolidation runs, time decay, drift detection, review queues. Completion: at least one routine with a reason tied to the observed staleness type. Stop condition: if no maintenance owner exists, record this as an open gap (detailed gate design belongs to u03) — do not assume the vendor covers it.
5. **Choose access doors** from chat, hybrid search, headless API/MCP, dedicated apps. Completion: at least one human-facing door and, if agents are consumers, one machine endpoint.
6. **Write the final table and run the completion test**: four rows, no unmapped source, machine access decided. If any row is blank, return to that step.

**Stop conditions**: no owner for maintenance → record the gap and stop before declaring the config production-ready; a source that must remain the only copy → choose live retrieval rather than a stored copy; no machine consumer → mark the API/MCP row intentionally absent with a reason.

## B — Boundary ★

### When not to use this skill
- Choosing build vs buy or a solution family (u04), or auditing lock-in (u05).
- Diagnosing why current docs are stale or why an agent gave a wrong answer (u02).
- Designing capture mechanics or a workflow change (u07), or a retrieval/reranker tuning task.
- A personal second brain with one source and no agent or maintenance concern.

### Failure modes warned about in the source
- A brain that never prunes becomes the stale wiki it replaced (p. 21), so omitting the maintenance row defeats the purpose.
- Different askers need different doors: humans want a conversation, machines want an endpoint (p. 21) — a plan with only chat leaves agents out.
- The architecture does not follow a clean step-by-step guide; it depends on the technology and data at hand (p. 18), so the canvas is not a universal recipe.

### Author blind spots / era limits (Stage 0 critique)
- The four-component decomposition is an inductive fit to about a dozen brains, with no selection criteria and no benchmark. Strongest counter-argument: maintaining a second representation of company truth may cost more than fixing source systems, and no benchmark shows a brain beats good retrieval over originals.
- The architecture chapter was already stale between publication and interview (p. 34); graph-vs-no-graph and retrieval are unsettled; hybrid-search fusion is undefined; "the brain has to be its own layer" is the vendor's implemented position, not a neutral finding.
- Slite sells a Company Brain (Slite Agent) and devotes a teardown to it; the worked p. 22 configuration is the vendor's own product.

### Confusable neighbours
- RAG/embedding pipeline design, data lakehouse/ETL design, wiki or intranet design, agent memory SDK selection.

## Related skills (Stage 3)
- depends-on: none — the canvas is executable before a vendor is chosen
- contrasts-with: `stale-context-failure-triage` (diagnoses an existing failure; this designs a configuration)
- composes-with: `brain-maintenance-triage-gate`, `agent-context-needs-matrix`, `brain-build-vs-buy`
