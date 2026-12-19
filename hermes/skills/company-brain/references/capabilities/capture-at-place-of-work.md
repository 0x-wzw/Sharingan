# Capture at Place of Work

## R — Reading (verbatim source)

> "Capture only survives when it rides along with work that is happening anyway, invisibly and at the moment the knowledge is created. Any brain that depends on someone remembering to feed it starves on schedule."
>
> — Slite, *The Company Brain*, Ch. 7, p. 37.

---

## I — Interpretation

The reason brains stay empty is not that people lack discipline; it is that capture is a separate, deliberate step competing with the actual work. The source's move is to stop asking people to remember and instead change the workflow so recording knowledge is a side effect of work already happening. Concretely: attach a logging step to the end of an agent skill so the brain updates as the task completes; mine work or conversation traces on a schedule for context the brain is missing; or let the brain watch activity in connected tools instead of waiting for someone to write things down.

The completion test is starvation, not intention: does the brain update without anyone deliberately feeding it? If capture still requires a manual submit step, the design has not passed. The source offers three practitioner patterns, not a general implementation recipe, and it gives no privacy boundary for always-on activity watching — that gap must be flagged, not filled in.

---

## A1 — Application example

### Example 1: Three practitioner patterns (source case)
- **Type and source**: Source-reported practitioner anecdotes from a single vendor-authored field guide, not measured results — Ch. 7, p. 36.
- **Problem / input**: The source says even committed knowledge-base users could not keep feeding their brains. Glen Sykes (Spoor) reports that, despite good intentions, he was not doing the feeding either.
- **How the method is applied**: The source lists three patterns — Claire Gouze (nao Labs) ends every agent skill with a logging step so the brain updates as a side effect of getting things done; Yochan Khoi's team at Gorgias mines its own conversation traces nightly for what the knowledge graph is missing; Slite Agent watches activity in connected tools rather than waiting for anyone to write things down.
- **Conclusion**: Capture is moved into the work rather than left to human discipline.
- **Result**: The source reports no measured capture rate or outcome; these are illustrative anecdotes, and the passive-watching pattern is Slite's own product behaviour.

### Example 2: Starving engineering brain (paper walkthrough)
- **Type and source**: Explicitly labelled synthetic walkthrough following the source's rules (Stage 1.5 V2); not an author case, not a real result.
- **Problem / input**: A team's brain starves because engineers will not log decisions.
- **How the method is applied**: attach a logging step to the end of an existing agent skill, add nightly trace mining for missing context, then apply the completion test "brain updates without deliberate feeding".
- **Conclusion / result**: The design is accepted only if the test passes; no outcome is claimed by the source.

---

## A2 — Future trigger ★

### When does the user hit this?
1. The brain is empty or stale because engineers will not log decisions or write docs.
2. The team keeps "remember to update the wiki" reminders and they do not work.
3. An agent skill already does the work and the user wants capture as its side effect.
4. The team has conversation or task traces and suspects context is missing from the brain.
5. Designing ingestion for a new brain and deciding whether to rely on manual submission or automatic capture.

### Language signals (activate on these)
- "nobody updates the brain / docs", "engineers won't log decisions", "feed the brain", "starves on schedule"
- "logging step", "side effect of getting things done", "mine traces", "capture at the place of work"
- "文档没人维护", "无感采集", "自动记录", "工作流改造", "采集即工作副产品", "没人记得喂给 brain"

### Distinction from neighbouring skills (finalised in Stage 3)
- vs `brain-maintenance-triage-gate`: that governs what happens to a proposed write once captured (review queue, approve / expire); this governs getting capture to happen at all at the source.
- vs `company-brain-architecture-canvas` (u01, "getting signals" component): that chooses a capture method at design time; this retrofits capture into an existing work routine and tests for starvation.
- vs documentation training: that tries to change people; this changes the workflow.

---

## E — Execution

**Required inputs**: the work surface where knowledge is created (tool, agent skill or step); existing agent skills or routines to attach to; available activity or trace logs; who currently owns feeding the brain. If there is no existing work surface or trace source, ask first — do not invent an integration.

**Deliverable and completion criteria**: a workflow-change record with an attached capture step and a starvation-test result. No invented capture rates and no privacy boundary invented where the source gives none.

When activated, the agent should:

1. **Locate the capture gap** — identify where the missing knowledge is created and the deliberate step currently required to record it.
   - Completion: a named work step plus the manual feed step it depends on.
2. **Attach capture to existing work** — add a logging / side-effect step to an existing agent skill or work step (the nao Labs pattern).
   - Completion: capture fires with no new deliberate human action. Stop condition: if the only option is a manual submit form, flag "starvation risk" and stop — do not claim success.
3. **Mine traces for gaps** — add a scheduled pass over work or conversation traces to find context the brain is missing (the Gorgias pattern).
   - Completion: a list of missing-context candidates produced on a schedule.
4. **Consider passive activity watching** — note it as an option only where the source supports it (the Slite pattern), explicitly subject to a privacy boundary the source does not supply.
   - Completion: recorded as an option with an explicit privacy caveat; stop if always-on watching is proposed without that caveat.
5. **Apply the completion test** — does the brain update without anyone deliberately feeding it?
   - Completion: a yes / no answer with evidence; if no, return to step 2.

**Output contract**: record columns [work surface | attached capture step | trace-mining schedule | deliberate-feed step removed? | privacy caveat | starvation-test result]. Complete when the record is filled and the starvation test is either passed or explicitly failed with a reason.

---

## B — Boundary ★

### Do not use this skill when
- The question is what gets approved or written once knowledge is captured (that is the write gate).
- The task is choosing ingestion architecture at design time (that is the architecture canvas).
- The proposed fix is a documentation-training programme — this skill rejects discipline fixes.
- The ask is privacy or compliance sign-off for activity monitoring; the source supplies no such boundary.

### Warnings stated in the source
- No general implementation recipe is given; only three practitioner patterns.
- "Starves on schedule" is asserted with no rate.
- The passive-watching pattern is the vendor's own product behaviour, not an independent finding.

### Author blind spots / era limitation (Stage 0 critique)
- Standpoint: Slite sells Slite Agent, and its activity-watching pattern is a product feature; alternatives that keep capture manual are not compared.
- No measured capture rates are offered; the anecdotes are single-vendor.
- The category is a mid/late-2026 snapshot with architecture still moving (p. 34).

### Confusable neighbours
- `brain-maintenance-triage-gate` (u03), `company-brain-architecture-canvas` / getting-signals (u01), documentation training.

---

## Related skills (Stage 3)
- depends-on: none
- contrasts-with: `brain-maintenance-triage-gate` (input capture vs write approval)
- composes-with: `brain-maintenance-triage-gate`
