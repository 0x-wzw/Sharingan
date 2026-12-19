# Company Brain Source Router — Brain-as-Context-Step (u08)

> Router card. This card serves **u08, brain-as-context-step integration into agent routines**, through the source router `router-company-brain`. u08 passed all five promotion-gate criteria but was soft-budget-demoted: its destination in the bundle is **router**, not a promoted skill. The capability is retained in full here and is not merged with another contract or deleted.

## R — Reading (verbatim source)

> "Builders we interviewed already wire the brain into their agent routines as a context step rather than visiting it as a destination. An agent checks context before every task at machine frequency. The moment a company runs real agent workflows, agent queries outnumber human ones by orders of magnitude."
>
> — Slite, *The Company Brain*, Ch. 7, p. 37.

---

## I — Interpretation

The read path of a brain can be delivered as a destination a person visits, or as an input an agent consumes before every task. This unit is about the latter: expose the brain as an endpoint other systems can query (MCP or API), then insert a context check at the start of each agent task so the brain is consulted as a step, not browsed as a place. The source's dual-function framing (p. 15) is that the brain gives people answers faster and gives agents answers when they need them, even in a scheduled run at 3am with nobody to ask.

The second part of the unit is a planning consequence: once real agent workflows exist, query volume is driven by machines at task frequency rather than by people at conversation frequency. The source states this grows "by orders of magnitude" — treat that as a directional claim, not a measurement. The source does not specify what happens when the endpoint is down, nor give latency, rate-limit or cost guidance; those are explicit gaps, not details to invent. As the router card for u08, this capability is reached through `router-company-brain` and is not compiled into a standalone promoted skill.

---

## A1 — Application example

### Example 1: MCP servers and pre-task context step (source case)
- **Type and source**: Source-reported industry examples, not measured results — Ch. 7, p. 37; dual human/agent function, p. 15.
- **Problem / input**: Agents begin tasks without company context, and the brain is treated as a place to visit rather than an input. The source reports that mem0, Guru and Slite all shipped MCP servers, and Gorgias was exposing one for code-first teams.
- **How the method is applied**: expose the brain as an endpoint, insert a context check before each agent task, and record machine-frequency query load as a planning input.
- **Conclusion**: The brain becomes a routine context step; capacity planning shifts from human query counts to agent query volume.
- **Result**: The source reports no measured query volumes, latency figures or failure outcomes.

### Example 2: Coding agent with an MCP endpoint (paper walkthrough)
- **Type and source**: Explicitly labelled synthetic walkthrough following the source's rules (Stage 1.5 V2); not an author case, not a real result.
- **Problem / input**: A coding agent has an MCP endpoint available.
- **How the method is applied**: insert a context check before each task and note machine-frequency query load.
- **Conclusion / result**: The routine has a pre-task context step. Endpoint-down behaviour is not in the source and is left as a gap; no outcome is claimed.

---

## A2 — Future trigger ★

### When does the user hit this?
1. A brain or MCP endpoint exists and an agent starts tasks without consulting it.
2. The brain is treated as a chat destination ("ask the brain") instead of a pre-task input.
3. Planning capacity for agent query volume after rolling out agent workflows.
4. A coding or support agent re-derives context on every task that the brain already holds.
5. Deciding where in an agent routine the context step should be inserted.

### Language signals (activate on these)
- "wire the brain into our agents", "context step before each task", "MCP endpoint", "brain as a destination vs a step"
- "agent queries", "machine frequency", "cron job at 3am", "how do agents get company context?"
- "上下文步骤", "接入 agent 工作流", "机器频率", "agent 查询量", "MCP 端点"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `agent-context-needs-matrix`: that defines what each agent needs; this defines how and when to deliver it (a pre-task step), assuming the brain already exists.
- vs retrieval tuning: that optimises search quality; this is about insertion into the routine and query-load planning.
- vs `capture-at-place-of-work`: that is the write / capture path; this is the read / query path at task time.

---

## E — Execution

**Required inputs**: an available brain endpoint (MCP or API) and how an agent queries it; the agent's task routine (where tasks begin); rough task frequency. If there is no endpoint or no defined routine, ask first. If endpoint-down behaviour is unspecified, do not invent it — record it as a gap.

**Deliverable and completion criteria**: a routine-change record showing a pre-task context step, confirmation that the brain is not destination-only, a qualitative query-load note, and a list of open gaps. No invented latency, rate-limit, cost or failure behaviour; no percentages presented as measured results.

When activated, the agent should:

1. **Confirm the endpoint** — verify a brain endpoint exists and how an agent queries it.
   - Completion: endpoint and query method recorded. Stop condition: if none exists, stop with this as a prerequisite rather than proceeding.
2. **Insert the context step** — before each agent task, add a context check that pulls the relevant slice.
   - Completion: the step runs before task execution, verifiable in the routine definition.
3. **Confirm step, not destination** — the brain is consulted as an input, not a place a human or agent goes to chat.
   - Completion: the routine shows a pre-task query, not only an on-demand chat path.
4. **Note query-load planning** — record expected machine-frequency query volume as a capacity input.
   - Completion: a qualitative note exists. Do not state a measured multiple; "orders of magnitude" is the source's unmeasured claim.
5. **Record the gaps** — endpoint-down behaviour, latency, rate limits and cost are not specified in the source.
   - Completion: each is listed as an open item with no invented values.

**Output contract**: record columns [endpoint | insertion point | pre-task step present? | destination-only? | query-load note | open gaps]. Complete when the pre-task step is present, the path is not destination-only, and gaps are listed without invented numbers.

---

## B — Boundary ★

### Do not use this skill when
- The task is building or configuring the brain itself (that is the architecture canvas).
- The task is defining what context each agent needs (that is the agent-needs matrix).
- The path in question is capture / writing into the brain (that is capture-at-work and the write gate).
- The user wants a real capacity model with numbers — the source provides no latency, rate-limit or cost data.

### Warnings stated in the source
- "Orders of magnitude" is unmeasured.
- Endpoint-down behaviour is absent from the source.
- No latency, rate-limit or cost guidance is given; MCP server availability is vendor-reported (mem0, Guru, Slite; Gorgias exposing one).

### Author blind spots / era limitation (Stage 0 critique)
- Standpoint: Slite ships its own MCP server and promotes the always-on agent pattern, which favours its product.
- No benchmark shows brain-backed agents outperform good retrieval over source tools.
- The category is a mid/late-2026 snapshot and the architecture chapter was already stale by interview time (p. 34); MCP and agent tooling may have moved since.

### Confusable neighbours
- `agent-context-needs-matrix` (u06), `capture-at-place-of-work` (u07), retrieval tuning, `stale-context-failure-triage` (u02).

---

## Related skills (Stage 3)
- depends-on: `agent-context-needs-matrix` (know which agents need what before wiring the step)
- contrasts-with: `agent-context-needs-matrix` (needs definition vs runtime integration)
- composes-with: `brain-maintenance-triage-gate`
