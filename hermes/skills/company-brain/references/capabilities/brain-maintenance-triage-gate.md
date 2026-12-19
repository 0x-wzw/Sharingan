# Brain Maintenance and Human-Triage Write Gate

## R — Reading (verbatim)

> "Dreaming and pruning are how the brain keeps its own knowledge current without being told to. Knowledge rots, and a brain that never prunes becomes the stale wiki it replaced. Together, dreaming and pruning help create a Knowledge Base that maintains itself."
>
> — Slite, *The Company Brain*, Chapter 4 ("The Architecture of a Company Brain"), p. 21.

## I — Interpretation

A brain that never maintains itself degrades into the stale wiki it was meant to replace, so maintenance is a permanent function, not polish. The book splits it two ways. Self-maintenance handles staleness by type: consolidation runs reorganise and re-link what came in; time decay lowers the retrieval weight of old, unused facts or expires them; drift detection compares doc claims against live activity and flags mismatches; review queues hold every proposed change for human approval. The write gate is the second half: an agent may draft a change, but it does not write straight into the knowledge base. The proposal enters a queue as a diff, a human approves or rejects it, and a contradiction is handled by marking the older fact expired rather than deleting it, so history survives. The gate's rationale is that company context is political and moving — agents struggle to tell a scoped plan from an authoritative conversation — and that human review is the simplest way to stop bad information from compounding while models are unreliable. The gate is explicitly interim: builders expect to open it as models improve. The source gives no decay rate, drift tolerance, review SLA or staffing estimate, so any concrete values are an implementation convention, not a sourced rule.

## A1 — Application Example

### Example 1 — Sylph's draft-and-diff workflow (source case)
- **Type & source**: Source case — product teardown of Sylph, Chapter 5, p. 25 (corroborated by the builder-consensus chapter, p. 35). Vendor/practitioner self-description, reported, not independently measured.
- **Input/problem**: Agents should be able to propose improvements to a Git-backed brain without being able to promote their own edits into the store of record.
- **How the method was applied**: Agents place proposed improvements in `_drafts/` for human review; a person approves an output; Sylph then compares the approved draft with what was kept and updates its own rules from the diff. Related source cases: Zep/Graphiti marks an older fact expired rather than deleting it when new information contradicts it (p. 25); Carrara keeps every memory human-approved with a dedicated acceptance interface (p. 27).
- **Conclusion**: Draft → human decision → diff → self-update is the concrete shape of the write gate; expiry preserves history where deletion would lose it.
- **Outcome**: The source describes the workflow only. No failure rate, review latency or accuracy result is reported (unstated).

### Example 2 — synthetic paper walkthrough (not a source case)
- **Type & source**: Clearly labelled synthetic walkthrough — the V2 paper exercise recorded in verified.md (u03); NOT an author case and NOT a real run.
- **Input/problem**: An agent proposes replacing a policy page based on a Slack thread; a wrong update would cost more than a slow one.
- **How the method was applied**: The proposal enters a review queue as a diff; a human approves or rejects it; the superseded contradiction is expired rather than deleted; a re-check trigger for eventually opening the gate is recorded.
- **Conclusion**: The cost asymmetry (wrong > slow) is the condition under which a review queue is worth its delay.
- **Outcome**: Expected/observed output is a queue record and decision; no real deployment result exists.

## A2 — Future Trigger ★

### Situations where this skill is needed
1. Designing how an LLM/agent may write into a knowledge base; the user asks whether the AI can update docs automatically.
2. Worried that wrong updates will compound; the user wants a gate that stops bad writes without trusting the model blindly.
3. Deciding what to do when a doc contradicts live reality — delete the old page, de-weight it, or mark it expired.
4. An organisation already has agents drafting changes and needs an approval workflow (queue, diff, PR, inbox).
5. Asking how to budget for ongoing maintenance — the card gives the structure but no effort numbers (the source has none).

### Language signals
- "let the AI auto-update our docs", "can agents write to the knowledge base", "human in the loop before writes"
- "review queue / approval gate / side-by-side diff", "expire vs delete a fact", "how do we stop bad writes compounding"
- "让 AI 自动改文档", "人工审核", "agent 写知识库", "过期而不是删除", "差异审核", "知识库维护谁来管"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `stale-context-failure-triage` (u02): diagnoses an existing stale artefact; this skill designs the forward-looking write gate and maintenance routines.
- vs `capture-at-place-of-work` (u07): gets knowledge into the brain as a side effect of work; this skill governs what is allowed to enter and what gets pruned.
- vs `company-brain-architecture-canvas` (u01): covers the whole configuration; this skill is the maintenance row in detail.
- vs code review / PR review: those govern code changes; this skill governs knowledge-base truth claims and expiry.
- vs generic data-governance approval: those rarely distinguish soft de-weighting from expiry or face the agent-writes paradox.

## E — Execution

**Required inputs**: the proposed change (which doc/fact, and its origin, e.g. an agent draft or a Slack thread); the error-cost comparison (does a wrong update cost more than a slow one?); the review destination and named human approver; the current policy on expiry versus deletion. If there is no named approver or no error-cost sense, ask — do not open autonomous writes by default.

**Output contract**: a queue record and decision log with fields [proposal id, origin, before, after, staleness type, maintenance routine, approver, decision, reason, expiry action, re-check trigger]. Completion = every proposed write has a decision, no autonomous write path remains, and contradictions are expired rather than silently deleted.

When activated, the agent should execute:

1. **Fix the write policy** — agents draft only, never auto-promote. Completion: the write path gives the agent no direct write to the knowledge base.
2. **Route the proposal into a review queue as a diff** (draft versus current). Completion: a queue record exists with before/after and origin.
3. **Human decision** — the named approver accepts or rejects with a reason. Completion: decision, approver and timestamp recorded. Stop condition: if no approver exists, hold the proposal and do not enable self-writing.
4. **Resolve contradictions by expiry, not deletion** — mark the older fact as expired/time-stamped rather than removing it. Completion: history retained and the superseded fact flagged; do not invent an expiration algorithm the source does not state.
5. **Map each observed staleness type to a routine** — consolidation for incoherence as memory grows, time decay for silent aging, drift detection for claim-versus-reality mismatch, review queues where a wrong update costs more than a slow one. Completion: each type has a routine; any numeric decay rate, drift tolerance or SLA is explicitly marked as an implementation convention, not a sourced value.
6. **Record a re-check trigger for the gate** — the source says today's gates are interim and may open as models improve. Completion: a condition for revisiting the gate is documented.

**Stop conditions**: no named approver → hold, never auto-write; a wrong update costs less than a slow one → the source only justifies a review queue under the opposite asymmetry, so justify a lighter gate before dropping this one; request is to diagnose a stale doc → route to u02.

## B — Boundary ★

### When not to use this skill
- Personal brains with no conflicting authors — the source says auto-created knowledge works well there.
- Code review or a generic PR workflow; this is about knowledge truth claims.
- Diagnosing an existing stale doc (u02) or designing capture mechanics (u07).
- A case where a wrong update is cheaper than a slow one, where a full queue may be unnecessary — the source's justification is the reverse asymmetry.

### Failure modes warned about in the source
- AI is not ready to write autonomously to the knowledge base; agents struggle to distinguish a scoped plan from a long authoritative Slack conversation (p. 35).
- Company context is political: people hold contradictory versions and both may be right; an auto-merging model quietly takes sides and leaves one confident, incomplete story (p. 38).
- "Most DIYers walk away from working brains because of the upkeep" (p. 34) — maintenance is the part nobody budgets for.
- Human triage is how builders stop bad information from compounding while models cannot judge context reliably (p. 36).

### Author blind spots / era limits (Stage 0 critique)
- No decay rate, drift tolerance, review SLA or staffing estimate is given; "most DIYers walk away" is asserted without failure data, and the temporal-graph expiry example is contested in the field.
- Human triage is also a Slite product feature (Agent Triage), so the prescription favours the vendor's implementation; the gate is explicitly interim, not a permanent verdict.
- Strongest counter-argument: an independent maintained second representation may cost more than fixing source systems; no benchmark shows a brain beats good retrieval over originals.
- Era limit: the field is unsettled (retrieval, graph-vs-no-graph, automation level) and the architecture chapter was already stale by interview (p. 34), so any gate design needs re-checking against current state.

### Confusable neighbours
- Code review / PR workflow, data-governance approval, content moderation, change-management process, documentation training.

## Related skills (Stage 3)
- depends-on: `stale-context-failure-triage` (classify the failure before designing the gate)
- contrasts-with: `capture-at-place-of-work` (writes approval vs input capture)
- composes-with: `capture-at-place-of-work`, `router-company-brain`
