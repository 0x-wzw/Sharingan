# 术语表 — How Anthropic's engineers turn ideas into AI agents

> 定义均为原文逐字引用，出处见 `source/article.md` 行号。

## agent-shaped

"A good agent-shaped use case is one that both leverages the reasoning capabilities of models and provides the business with real impact." (line 64)
"Checkpoint 1 asks whether it is agent-shaped, through both a technical and a commercial lens." (line 56)
key_distinction: |
≠ "anything an LLM can do" — the author requires BOTH a technical shape (orchestration,
judgment, steerability, verifiable output, definability; lines 84–94) AND a commercial
shape (business value, volume, error tolerance, compensating controls, durability;
lines 96–106). Passing only one lens is not agent-shaped.
≠ "high-judgment" alone — simpler options (code / ML / OR / single API) must be ruled out
first (lines 68–74).
why_it_matters: |
This is the first of two prioritization gates. Downstream skills must apply both lenses and
rule out deterministic code first; using the colloquial "AI-suitable" would skip the
commercial-lens and rule-out steps and mis-route use cases.
tags: [term, core-concept, prioritization]

## ready to build

"A use case can be agent-shaped and valuable, but still not ready to build. This checkpoint looks at what the build will require and asks whether each of the items below is in place or has a firm date." (line 114)
key_distinction: |
≠ "requirements are clear" — the bar includes systems/environments, process knowledge,
data access, people (business DRI, SME weekly time, engineer, executive sponsor), and
a security/compliance review path (lines 116–120). "in place or has a firm date" is strict.
"In our experience, most of the schedule risk in a build sits in this list." (line 122)
why_it_matters: |
Second prioritization gate; routes to Delay vs Build (line 124). Skills must treat
cross-team dependencies (access, environment, review) as build prerequisites started on
day one, not as afterthoughts.
tags: [term, core-concept, prioritization, readiness]

## compensating controls

"Are controls layered (for example, a human maker-checker process, reconciliations, attestations), so that one missed check does not always lead to an agent error reaching the final output?" (line 104)
key_distinction: |
≠ "add one human approval step" — the author requires LAYERED controls such that a single
missed check is not sufficient for an error to reach final output. Also tied to
"Error tolerance" (line 102): controls answer whether the workflow can tolerate the
agent's error mode.
why_it_matters: |
One of the five commercial-shape criteria. Downstream skills must design layered controls
(maker-checker, reconciliations, attestations), not a single gate, when assessing whether
an error-tolerant workflow is viable.
tags: [term, control, risk]

## ARD (Agent Requirement Document)

"These sessions produce an Agent Requirement Document (ARD), similar to a product requirement document." (line 146)
"By the end of discovery, the ARD is the working document the agent design starts from." (line 158)
key_distinction: |
Similar to a PRD but with a fixed seven-section scope: "Business problem and impact /
Current-state workflow / Proposed agent scope / Guardrails and human review / Evaluation
and success criteria / Security and governance / Roles, risks, and timeline" (lines 148–154).
Evaluation and governance are explicitly first-class sections, unlike a typical PRD.
why_it_matters: |
The central artifact of Phase 2 and the input to architecture design and the prototype
(line 215: "using the SOP and the ARD as the basis of the first agent spec"). Skills
producing discovery output should use this exact section structure.
tags: [term, artifact, discovery]

## acceptance criteria / acceptance bar

"This is everything the approvers will judge the agent on. It includes the most critical components that define the agent's value, risk, and functionality." (line 188)
"We recommend agreeing to these criteria in writing, with the teams who will sign off on them, before the build starts." (line 197)
key_distinction: |
≠ "quality target to aspire to" — "The agreed bar is a gate for go-live, not a ceiling:
the team can continue improving the agent after it is live." (line 197)
≠ "set after seeing results" — "a bar that keeps moving is a common reason a go-live is
delayed" (line 197); Figure 5 contrasts a post-results moving bar with a design-time bar.
≠ "agent capability limit" — it is a go/no-go gate judged by approvers (line 290).
Scope covers accuracy targets, critical errors, human-in-the-loop checkpoints,
entitlements, interaction, business metrics (lines 190–195).
why_it_matters: |
Locked in writing before build (stage-2 cross-cutting concern). Downstream go-live skills
must treat the bar as a pre-agreed gate and surface "moving acceptance bar" as an
anti-pattern (named in line 30 as a common setback).
tags: [term, core-concept, gate, go-live]

## golden dataset

"We measure the agent against a golden dataset: a set of real cases, with the inputs the agent sees and the outputs the work should produce." (line 221)
key_distinction: |
≠ "a hand-picked set of historical cases" — "The best starting point is a snapshot of every
production system the agent reads, for all cases in a period, rather than a set of past
cases that SMEs pick and export by hand." (line 223)
It is a living set: newly found errors are added ("Any agent errors found through this
process are added to the golden dataset", line 284; also line 325) and version-locked
"Hillclimb against a frozen version and add new cases to the next one." (line 242).
why_it_matters: |
The eval/hillclimb/regression substrate used across steps 07, 08, 10, 13. Skills must
build it from production snapshots and maintain a held-out set, versioning and rationale.
tags: [term, core-concept, eval]

## evals / evaluation harness

"Behind it sits an evaluation harness: one command runs every test case through the agent, grades the results, and reports a score, so each round of feedback can be compared with the last." (line 229)
key_distinction: |
≠ "ad-hoc tests" — evals are a versioned, production-like dataset plus graders derived
from the Phase 2 acceptance criteria: "turning the acceptance criteria from Phase 2 into
graders" (line 246). Graders are "either code-based checks ... or a model score against
an SME-drafted rubric for judgment calls" (line 246), weighted by error cost (line 248).
why_it_matters: |
The measurement loop depends on evals being production-shaped and comparable round to
round; skills must not substitute synthetic data beyond first prototypes (line 235).
tags: [term, eval, infrastructure]

## hillclimbing

"We refer to hillclimbing as the iterative process of refining agent instructions to improve task performance on a benchmark until it meets the acceptance criteria." (line 252)
key_distinction: |
≠ "patch the most recent failing case" — "We typically fix the most common mode first,
rather than the most recent case. Clustering before patching is what keeps the agent
tuned to the end-to-end workflow rather than to individual cases." (line 256)
The four steps are explicit: run full set → read traces → cluster failures → patch
primitives (lines 254–257). A held-out set guards against overfitting (line 243).
why_it_matters: |
Iterative improvement core of Phase 3; downstream skills must enforce cluster-before-patch
ordering and versioned releases (line 261), not ad-hoc prompt tweaks.
tags: [term, core-concept, iteration]

## production shadow mode

"With the production stack in place, we run the agent on live cases alongside the current process, without acting on its outputs. SMEs grade the agent and the current process on the same rubric." (line 282)
key_distinction: |
≠ "canary / gradual rollout" — in shadow mode outputs are NOT acted upon; it is run to
gather evidence and build confidence, measure cost/latency, and surface integration
problems absent in test (line 284). Errors found are fed back into the golden dataset
and hillclimbing continues (line 284).
why_it_matters: |
Final Phase 3 step and evidence source for go-live; skills must not conflate it with
rollout (Phase 5 step 12, lines 305–315), which does act on outputs with human review.
tags: [term, core-concept, deployment, evidence]

## go/no-go decision

"By this point, the go-live decision should be close to mechanical: stakeholder teams have already agreed to the criteria set in Phase 2. Evidence against those criteria has already been gathered in Phase 3." (line 290)
"The team records the go/no-go decision with the evidence and finalizes sign-off from the business sponsor as well as any required governance stakeholders." (line 292)
key_distinction: |
≠ "a debate about whether the standard is good enough" — it is a mechanical check of
already-agreed criteria against already-gathered evidence; "The approvers are confirming
a bar they set with evidence they asked for." (line 299)
Common failure modes: "No single decision owner" and "Operations are not ready"
(lines 296–297).
why_it_matters: |
Go-live skill must verify a single decision owner, rollback trigger, and trained team
before treating the decision as complete; otherwise it stalls (line 296).
tags: [term, gate, go-live]

## business DRI

"a business DRI with the authority to settle disputed cases" (line 119)
"One business DRI who settles conflicting information" (line 138)
key_distinction: |
≠ "a stakeholder / point of contact" — the author specifically grants authority to
SETTLE DISPUTED CASES and resolve conflicting information; this is a decision-rights
role, not an advisory one. Paired with "an executive sponsor who can unblock" (line 119).
why_it_matters: |
Readiness and discovery both require this role; skills that merely list "stakeholders"
lose the authority-to-decide property that unblocks disputes during build.
tags: [term, role, governance]

## SME (subject matter expert)

"Time from subject matter experts to review whether its outputs are right" (line 25)
"SMEs with dedicated weekly time for review" (line 119)
key_distinction: |
≠ "occasional consultant" — the author requires DEDICATED WEEKLY TIME (lines 119, 139).
Their judgment is the eval signal: "keeping their bandwidth for reviewing the agent's
output, marking where it went wrong, and giving plain-text feedback on what it should
have done" (line 227), and they read full traces during hillclimbing (line 255).
why_it_matters: |
SME time is named as a primary schedule constraint ("expert availability" long pole,
line 340). Skills must budget dedicated review time rather than assume ad-hoc access.
tags: [term, role, eval]

## SOP (standard operating procedure)

"**Steerability:** Is there a written SOP, policy, or template to steer the agent? If not, could someone write one in days?" (line 90)
key_distinction: |
≠ "static documentation" — the SOP both steers the agent (line 90) and must be kept
bi-directionally in step with it: "When a procedure changes, update the agent's
instructions at the same time ... The same applies in reverse: each decision SMEs make
during the build goes back into the SOP" (line 326). The author also notes SOPs are
often unwritten or out of date (line 132).
why_it_matters: |
Used as basis of the first agent spec (line 215) and in maintenance (line 326). Skills
must check for a writable/steerable SOP and enforce two-way synchronization.
tags: [term, artifact, maintenance]

## agent platform / MCP servers / agent runtime

"the agent platform, which includes the MCP servers that connect the agent to the company's systems, the runtime the agent runs in, and the supporting infrastructure around them." (line 172)
"The agent runtime is the sandboxed environment where the agent runs and its tools execute, and its design must account for isolation, credential handling, and network access." (line 178)
key_distinction: |
≠ "just the agent" — the platform is a separate, reusable output: "the platform should
carry over, so each new agent in the same business unit builds on it rather than
redesigning it" (line 174). MCP servers should be "designed around the agent's tasks
rather than mirroring every API endpoint" (line 176); supporting infrastructure covers
container lifecycle, session state, observability (line 180).
why_it_matters: |
Listed among reusable outputs alongside the agent itself (lines 332–334). Skills must
treat platform design as a distinct step and design tools task-first.
tags: [term, architecture, platform]

## long pole (schedule)

"In our experience, the build itself is rarely the long pole. Environment setup, system access, expert availability, scope definition, and sign-off are." (line 340)
key_distinction: |
≠ "the agent build is the bottleneck" — the author explicitly inverts the common
assumption: most schedule risk sits in readiness items (line 122) and non-build work
(line 22: "most of that time goes to the work around the agent rather than the agent itself").
why_it_matters: |
Frames prioritization and planning skills: teams shorten the long pole by checking
technical readiness before kickoff, naming SMEs with allocated time, and agreeing
acceptance criteria up front (line 342).
tags: [term, scheduling, insight]

