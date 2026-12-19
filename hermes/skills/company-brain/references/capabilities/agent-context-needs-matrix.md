# Agent Context Needs Matrix

## R — Reading (verbatim source)

> "Every one of those agents needs company context to do real work, and each kind needs a different slice of it. Each type below sets out what it pulls from the brain and what goes wrong when it can't."
>
> — Slite, *The Company Brain*, Ch. 3, p. 16.

---

## I — Interpretation

Agents are not one audience. A support bot, a coding agent and a scheduled reporting job each need a different slice of company context, and each fails in its own way when that slice is missing. The method is to inventory the agents actually in use, then write two things per agent: the specific context it pulls from the brain, and the concrete failure that occurs without it. Vague entries like "company knowledge" or "it gets worse" defeat the purpose — the entries must be checkable.

The matrix adds one more column: necessity. Most agent types merely improve with a brain; they degrade but can still run. Background or ambient agents — triggered workflows, scheduled jobs and multi-step automations with nobody in the loop — are the exception the source calls a hard dependency: there is no person present to catch an error, so stale context breaks them hardest and the source asserts they cannot exist without a brain. Freshness and human-loop status are therefore checked before rollout, with the background case treated as the highest-risk row. The source's table is illustrative, not an exhaustive taxonomy, and it offers no permissions model.

---

## A1 — Application example

### Example 1: Eight agent types table (source case)
- **Type and source**: Source's illustrative Needs / Breaks table, not a measured study — Ch. 3, pp. 17–18; Florian Redeker (AllUnity) remark on lazy context construction, p. 16.
- **Problem / input**: A team runs several agent types and is treating them as a single consumer of "the wiki". The source table gives, for example, support agents needing product docs, known issues, policy edge cases and tone guidelines, and breaking via wrong answers to customers at scale with escalation rates that erase the savings. Coding agents need architecture decisions, past incidents, internal conventions and "why we did it this way", and break by producing technically correct code that violates unwritten conventions.
- **How the method is applied**: one row per agent type — list the needed slice, list the failure mode, then mark necessity. The source marks seven of eight as improving with a brain and the eighth (background / ambient) as unable to exist without one.
- **Conclusion**: Different agents need different slices, and the zero-human-loop case is a hard dependency rather than a quality improvement.
- **Result**: The source reports no measured outcome for these rows; it is a vendor-authored illustrative table.

### Example 2: Two-agent rollout (paper walkthrough)
- **Type and source**: Explicitly labelled synthetic walkthrough following the source's rules (Stage 1.5 V2); not an author case, not a real result.
- **Problem / input**: A support bot and a scheduled reporting agent are in production.
- **How the method is applied**: produce a per-agent table — support needs product docs, edge cases and tone; background needs fresh context with zero human in the loop — mark the background agent as a hard dependency and highest risk, and check freshness before rollout.
- **Conclusion / result**: The table flags one graceful-degradation row and one hard-dependency row. No outcome is claimed by the source.

---

## A2 — Future trigger ★

### When does the user hit this?
1. Rolling out several agents and treating them as one consumer ("they all just search the wiki").
2. A support, sales or coding agent gives confidently wrong answers and the user needs to identify the missing context slice.
3. Planning a scheduled / background agent and asking whether it needs a brain at all.
4. An architecture or design review deciding what context to expose to which agent, or which agent to pilot first.
5. An agent works in demo but degrades in production, with stale or partial context suspected.

### Language signals (activate on these)
- "what context does each of my agents need?", "each agent needs different context", "why does my support bot get it wrong?"
- "background agent", "cron / scheduled job", "zero human in the loop", "needs vs breaks", "hard dependency"
- "agent 类型", "上下文需求", "后台 agent", "定时任务", "无人值守", "硬依赖", "优雅降级"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `stale-context-failure-triage`: that classifies a document defect and rates human vs agent severity of the same problem; this classifies agent types by the context slice each needs and whether it can function at all.
- vs `router-company-brain` (u08): that wires an existing brain into agent routines as a pre-task step; this defines what each agent should pull before wiring.
- vs generic RAG / retrieval design: that tunes how to fetch; this decides which slices matter and which agents are impossible without a brain.

---

## E — Execution

**Required inputs**: an agent inventory (types or roles in use or planned); for each agent, its task and whether a human is in the loop; its current context source; any known failure incidents (optional). If the inventory or human-loop status is unknown, ask first — do not assume every agent is interactive.

**Deliverable and completion criteria**: one row per agent with needs, breaks, necessity and a freshness-check status. No invented failure data and no percentages presented as measured results.

When activated, the agent should:

1. **List the agents** — enumerate each distinct agent type or role.
   - Completion: one row per agent, no duplicates.
2. **Write "needs from the brain"** — the specific context slice (product docs, edge cases, conventions, tone, policies), not generic "company knowledge".
   - Completion: each row has a concrete, checkable list.
3. **Write "breaks without it"** — the concrete failure mode, not "it gets worse".
   - Completion: each row has a specific failure description.
4. **Mark necessity** — label each row "improves" or "cannot exist". Use human-in-loop status as the test: an agent with nobody to catch an error over stale context is the hard-dependency, highest-risk case.
   - Completion: every row labelled. Stop condition: if an agent is background / ambient, flag it as a hard dependency and require a freshness check before rollout.
5. **Assemble the matrix** — present the rows as a table and state which row must be verified first.
   - Completion: all columns filled; at least one hard dependency flagged if a background agent exists.

**Output contract**: table columns [agent type | needs from brain | breaks without it | necessity (improves / cannot exist) | human-in-loop? | freshness check before rollout?]. Complete when all rows are filled and the highest-risk row is named.

---

## B — Boundary ★

### Do not use this skill when
- The task is tuning retrieval algorithms or rerankers — that is a different layer.
- There is one well-understood agent with a known, fixed context — the matrix adds little.
- The question is permissions or access-control design; the source gives no permissions model (only "permissions-aware" as a need label).
- The user wants an ROI ranking of which agent to build first.

### Warnings stated in the source
- The eight-type table is illustrative, not exhaustive.
- "Seven of the eight improve / the eighth cannot exist" is an assertion, not a tested result.
- The claim that agent queries outnumber human ones "by orders of magnitude" (p. 37) is unmeasured — do not present it as a measured figure.

### Author blind spots / era limitation (Stage 0 critique)
- Standpoint: Slite sells an agent-facing brain, and the claim that a brain unlocks background agents favours its own product.
- No benchmark shows brain-backed agents outperform good retrieval over the original tools.
- The category is a mid/late-2026 snapshot with retrieval and graph design explicitly unsettled (p. 34).

### Confusable neighbours
- `stale-context-failure-triage` (u02), `router-company-brain` / brain-as-context-step (u08), generic RAG design.

---

## Related skills (Stage 3)
- depends-on: none
- contrasts-with: `router-company-brain` (defines needs vs wires the context step)
- composes-with: `company-brain-architecture-canvas`, `router-company-brain`
