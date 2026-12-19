# Stale-Context Failure Triage

## R — Reading (verbatim)

> "Every problem above has been survivable because humans supply the judgement the docs lack. When a person finds an obviously outdated document, they can check it with a colleague. Agents can't. Agents need that same context to do any work at all, and they arrive with none of the judgement."
>
> — Slite, *The Company Brain*, Chapter 2 ("Why the continued hype?"), p. 11.

## I — Interpretation

Context is permanently fragmented across tools, so documents get neglected; the book describes a five-step decay — write, read, goes stale, distrusted, rewritten elsewhere — in which one wrong answer destroys trust and a fresh copy starts in another tool. The core claim is an asymmetry of consequence: humans survive the same defect because they carry judgement (they ask a colleague, cross-check versions, notice a page feels old and verify), while agents arrive with none of that judgement and apply the bad context at scale and without caveat. The method has two moves. First, locate the specific artefact on the decay cycle — is it merely ageing, already contradicted by reality, or already distrusted and duplicated? Second, rate the consequence separately for each consumer class: for a human, survivable or costly; for an agent, typically severe when the missing caveat becomes a universal rule, a "2024" page reads as confidently as yesterday's, or the agent retrieves whichever version ranks highest and presents it as truth. The output is a shared diagnosis vocabulary plus a consumer-specific severity and priority, used to decide what to repair before an agent rollout. The stage labels and severity ratings are an analytical framing, not a measured metric — the source provides no staleness or trust scale and no timing for the stages.

## A1 — Application Example

### Example 1 — the junior's Confluence report (source case)
- **Type & source**: Source case — practitioner scenario told by Florian Redeker (Product Manager, AllUnity), Chapter 2, p. 12 (repeated on p. 38). IMPORTANT: the speaker introduces it with "Let's say" — it is an illustrative scenario, not a documented incident, and the source reports no measured outcome.
- **Input/problem**: A junior who joined four weeks ago writes a lengthy report on a subject he knows nothing about and saves it in Confluence. Before AI, nobody finds the page; an agent now finds it and assumes it holds authority because it sits in a real Confluence doc.
- **How the method was applied**: Defect = an authoritative-looking page whose content is unreliable/stale relative to reality. Cycle stage = goes stale → distrusted (it has not yet been rewritten elsewhere). Human consequence = survivable; a colleague would recognise the author's inexperience and check. Agent consequence = severe; the agent applies the page's claims universally and draws "very strange conclusions" with no caveat.
- **Conclusion**: The same artefact is a survivable annoyance for people and a severe failure for agents; the agent-facing risk, not the human one, should drive repair priority before rollout.
- **Outcome**: Unstated — the source gives no resolution, only the practitioner's question about how to funnel such content without being blocked all the time. Do not invent a fix or a result.

### Example 2 — synthetic paper walkthrough (not a source case)
- **Type & source**: Clearly labelled synthetic walkthrough — the V2 paper exercise recorded in verified.md (u02); NOT an author case and NOT a real run.
- **Input/problem**: A 2024 refund-policy doc contradicts current policy and is consumed by both a support human and a support bot.
- **How the method was applied**: Locate the doc at "goes stale / distrusted"; rate human impact survivable-to-costly (the person cross-checks before acting) and agent impact severe (a 2024 page reads as confidently as yesterday's). Prioritise context repair before the agent rollout.
- **Conclusion**: Severity is consumer-specific; the shared vocabulary lets a team argue about priority without a metric.
- **Outcome**: Expected/observed output is a severity table, not a real incident result.

## A2 — Future Trigger ★

### Situations where this skill is needed
1. Docs have lost trust; teams keep rewriting knowledge in new tools and the user asks why the wiki keeps failing.
2. Before rolling out a support bot or internal assistant, the user worries about wrong answers coming from outdated docs.
3. Post-incident: an agent gave a confidently wrong answer traced to an outdated page; the user wants a severity rating and a repair order.
4. Asked what stale documentation actually costs, or whether docs matter if agents are the main readers.
5. Deciding where limited maintenance effort goes — human-facing docs versus agent-facing context.

### Language signals
- "stale docs", "outdated documentation", "why nobody trusts the wiki", "the agent gave a wrong answer"
- "our docs contradict what's actually happening", "should I fix this page before the bot goes live"
- "文档过期", "知识库没人信", "AI 引用了旧政策", "机器人答错", "文档一直在别处重写"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `brain-maintenance-triage-gate` (u03): designs the write/approval gate for future changes; this skill diagnoses a present stale artefact and its consequence.
- vs `capture-at-place-of-work` (u07): prevents starvation by changing a workflow; this skill classifies an existing failure.
- vs `agent-context-needs-matrix` (u06): lists what context each agent type needs; this skill rates the damage when that context is stale.
- vs `company-brain-architecture-canvas` (u01): designs a configuration; this skill supplies the motivation and severity input for that design.
- vs generic doc cleanup / knowledge hygiene: those treat all staleness alike; this skill splits human from agent consequence.

## E — Execution

**Required inputs**: the specific defective artefact (where it lives, what it claims, what reality now says); the consumer classes that read it (human roles, agent types, and how each uses it); evidence of trust loss such as rewrites elsewhere or people asking around. If the artefact or its consumers are unknown, ask — do not assign severity by assumption.

**Output contract**: a triage table with columns [artefact, cycle stage, human consequence + mechanism, agent consequence + mechanism, priority, recommended next action]. Completion = every affected artefact has a row; no severity is entered without a named consumer and a one-line mechanism; analytical labels are not presented as measured metrics.

When activated, the agent should execute:

1. **Describe the defect concretely** — what the artefact claims versus what is true now, and where it lives. Completion: a one-sentence defect statement with a location.
2. **Locate it on the five-step cycle**: write → read → goes stale → distrusted → rewritten elsewhere. Completion: one stage assigned with a reason; note if it is already duplicated elsewhere.
3. **Rate each consumer class** using the source's vocabulary — human: survivable / costly; agent: severe / costly — and attach the mechanism (no judgement; applies a rule universally; retrieves the highest-ranked version as truth; a dated page reads as current). Completion: one entry per consumer with a mechanism line.
4. **Set priority**. If any agent consumes the artefact, let the agent-side severity drive repair before rollout; if it is human-only, record survivability but flag doc-debt growth. Completion: a priority with a stated reason. Stop condition: if no consumer is identified, stop and ask rather than guess a severity.
5. **Hand off, do not overreach**. Record a recommended next action; detailed gate design belongs to u03. Completion: an action that is a repair or escalation, not an invented mechanism.

**Stop conditions**: consumers unknown → ask; no evidence the artefact is actually contradicted → rate as "not yet stale" and stop rather than manufacturing a failure; the request is to fix the docs → route to u03/u07.

## B — Boundary ★

### When not to use this skill
- Actually fixing or rewriting the documentation (u03 for the write gate, u07 for capture).
- Measuring accuracy or assigning numeric trust/staleness scores — the source supplies no metric.
- A routine wiki-cleanup task with no agent consumer.
- Choosing a brain architecture or a vendor.

### Failure modes warned about in the source
- "One wrong answer kills the trust" (p. 10): a single defect can flip a doc from relied-upon to distrusted and trigger a rewrite elsewhere.
- Agents "arrive with none of the judgement" (p. 11): treating an agent failure as if a human would have caught it is the core mistake.
- A page from 2024 reads as confidently as yesterday's update (p. 13): recency is invisible to the agent without an explicit staleness signal.
- Autonomous agents risk false output, duplicate work and reputational damage (p. 12).

### Author blind spots / era limits (Stage 0 critique)
- The two-consequence table (p. 13) is an analytical framing, not a tested result; there is no staleness/trust metric and no timing for the stages.
- The 92%/7% human-versus-agent split is a self-reported survey preference, not a causal argument; "hours to seconds" is rhetorical; the junior Confluence story is a "Let's say" scenario.
- Survey framing: 149 respondents, no sampling frame, question wording or error bars. The human-vs-agent severity framing also motivates buying a brain, and Slite sells one.
- Strongest counter-argument: no benchmark shows a brain beats good retrieval over the original tools; agent-severity claims should not be read as measured comparisons.

### Confusable neighbours
- Generic documentation audit, data-quality triage, RAG evaluation / hallucination testing, knowledge-hygiene training.

## Related skills (Stage 3)
- depends-on: none
- contrasts-with: `brain-maintenance-triage-gate` (fixes writes; this diagnoses the failure first)
- composes-with: `agent-context-needs-matrix`, `brain-maintenance-triage-gate`
