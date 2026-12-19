# GLOSSARY — The Company Brain

> Stage 3 shared term dictionary. Author definitions come from the source; no term is expanded from prior knowledge.
> Reported figures stay labelled reported. Every entry carries its source location and the gap that remains.

## Company Brain (g01)

**Source**: Chapter 1, p. 5 (definition); pp. 3-4 (survey definitions)

**Author definition**

> "A company brain takes everything your company knows (context in docs, CRMs, issue trackers, people's heads) and makes it usable as answers or context. For people and agents alike."
> Tom Blomfield (YC RFS 2026): "a living map of how the company works that turns its own artifacts into an executable skills file for AI."

**Key distinction**

!= "wiki" / "documentation hub" — Slite says no wiki has ever come close (p. 8)
!= "agent memory" alone — serves people and agents alike (p. 5); only 7% want it for agents alone (p. 11)
!= "AI search box" — search is only one access door (p. 21)
= an independent layer above platforms and models that owes loyalty to neither (p. 31)

**Why it matters downstream**

Downstream skills must not equate this with building a wiki or enabling search. The object of every later decision is an independent context layer; mis-scoping it produces a documentation-cleanup skill instead of a brain-design skill.

**Boundary / missing condition**

No formal operational definition beyond the one sentence; the book admits four competing practitioner interpretations (p. 3) and that the field is <6 months old with no settled standard (p. 34). Recheck current definition before reuse.

Tags: term, core-concept

## context fragmentation (g02)

**Source**: Chapter 2, pp. 8-9

**Author definition**

> "A modern business runs on structured records, unstructured conversations, databases, tickets, meeting recordings, and design files, and each of these has earned its own dedicated tool. So the stack kept growing, and the distance between knowledge workers and the insight they needed kept widening. Your context is fragmented, and will stay that way." (p. 8)
> "A Company Brain has to work across sources and meet data where it lives, rather than mirror everything into one canonical repository." (p. 9)

**Key distinction**

!= "documentation hygiene problem" that better discipline can fix
= a structural, permanent property of the modern tool stack, expected to WORSEN as vertical AI SaaS adds tools (p. 9)

**Why it matters downstream**

Skills must design for cross-source retrieval rather than consolidation into one canonical store. Treating fragmentation as fixable leads to the failed single-source-of-truth architecture the book rejects.

**Boundary / missing condition**

The permanence claim is an author assertion, not a tested finding; no measurement of fragmentation or forecast method is given. "Will stay that way" is a premise, not evidence.

Tags: term, core-concept, problem

## single source of truth (g03)

**Source**: Chapter 2, pp. 8, 14; Chapter 7, p. 40

**Author definition**

> "For the last twenty years, our answer was to imagine a single source of truth for information. Every wiki, intranet, and shared drive was built on that insight... No wiki so far, including ours, has ever come close to solving the problem because modern work outgrew the model." (p. 8)
> "Documentation promised to be the single source of truth, but context fragmentation has proved that it can never fulfil that promise." (p. 14)

**Key distinction**

!= an aspiration to strive toward — the author treats it as a FAILED architecture
= the specific promise documentation made and broke; in the closing note the CEO calls a real single source of truth something only became "within arm's reach" with ChatGPT in 2022 (p. 40)

**Why it matters downstream**

Downstream skills must not recommend "establish a canonical wiki." The term is load-bearing as the foil the brain replaces; using it in its positive common sense inverts the book's argument.

**Boundary / missing condition**

"Never fulfil" is asserted without a failure-rate study; the text is a vendor's retrospective and Slite itself sold a knowledge base. Note the internal tension with the p. 40 closing note.

Tags: term, problem, contradicted

## stale context (g04)

**Source**: Chapter 2, pp. 9-10, 14

**Author definition**

> "Since context gets fragmented, docs get neglected. Neglected docs go stale, and stale documentation actively misinforms the team that trusts it." (p. 9)
> "Documentation's false promise creates a problem of stale context, which fractures trust in the reliability of async documentation. While humans have worked around stale documentation to minimise damage, Agents have no ability to do so." (p. 14)
> Five-step cycle (p. 10): "Write -> Read -> Goes stale -> Distrusted -> Rewritten elsewhere."

**Key distinction**

!= merely "outdated" — once trusted it becomes an ACTIVE hazard: "one wrong answer kills the trust" (p. 10)
!= a human-only annoyance — for agents a stale page "reads as confidently as yesterday's update" (p. 13)
= a trust-destroying failure mode that scales from "someone wastes 20 minutes" to "the system confidently executes on wrong facts" (p. 13, reported respondent quote)

**Why it matters downstream**

Stale-context diagnosis is a reusable skill (write->read->stale->distrusted->rewritten). Skills must treat staleness as an operational risk for agents, not a documentation nicety, and must not assume humans will sanity-check.

**Boundary / missing condition**

No method is given for measuring staleness or "trust" (overview task-02); the cost-shift quote is a single survey respondent's report, not a measured result.

Tags: term, problem, core-concept

## getting signals (g05)

**Source**: Chapter 4, p. 20

**Author definition**

> "Getting signals is how the brain learns what happened in the company today. Without a steady feed, every answer it gives describes an older version of your company. Tools produce activity at different speeds and volumes, so capture methods trade freshness against cost and noise."
> Four approaches (p. 20): "Scheduled pulls... Event capture... Agent ingestion... Inference-time retrieval. Nothing gets stored. The brain queries live sources the moment a question arrives."

**Key distinction**

!= "ingestion" / "ETL" — deliberately broader: one valid option stores NOTHING and queries live at inference time
= the ingestion component of the four-component architecture, defined by a freshness/cost/noise trade-off

**Why it matters downstream**

A configuration skill must offer all four options, including "store nothing," and must not assume the brain always copies data into its own store. Confusing this with ETL drops the inference-time-retrieval branch that matters for data-residency decisions.

**Boundary / missing condition**

The four-option set is an inductive fit to a dozen brains with no selection criteria or benchmark (overview task-05); the book states retrieval strategy is still "an open argument" with five rerankers and three search philosophies (p. 34).

Tags: term, architecture-component

## remembering (g06)

**Source**: Chapter 4, pp. 20-21

**Author definition**

> "Remembering is the form in which the brain stores knowledge so it can be found again. That form decides which questions the brain will be able to answer later. Richer forms answer more questions but cost more to build and maintain, which is why four coexist." (p. 20)
> Four forms: "Plain files... Documents... Vector index... Knowledge graph. Entities and relationships stored as typed edges." (pp. 20-21)

**Key distinction**

!= neutral storage — the storage form is a DESIGN CONSTRAINT on which future questions are even answerable
!= always-one-format — the book endorses deliberately combining a readable tier for humans with a dense structured tier agents open (p. 21)

**Why it matters downstream**

Skills choosing a memory form must frame it as a question-coverage decision, not a database selection. Some brains ship no graph at all (Slite, Letta, p. 34), so the skill must not mandate a graph.

**Boundary / missing condition**

No benchmark compares the forms; graph-vs-no-graph has no consensus (p. 34). "Richer forms answer more questions" is asserted without quantification.

Tags: term, architecture-component

## dreaming and pruning (g07)

**Source**: Chapter 4, p. 21

**Author definition**

> "Dreaming and pruning are how the brain keeps its own knowledge current without being told to. Knowledge rots, and a brain that never prunes becomes the stale wiki it replaced. Together, dreaming and pruning help create a Knowledge Base that maintains itself. Staleness shows up in different ways: through age, disuse, or contradiction with reality. Each needs its own routine." (p. 21)

**Key distinction**

!= optional polish / cleanup — it is the difference between a brain and the stale wiki it replaced
= an umbrella component containing four distinct routines: consolidation runs, time decay, drift detection, review queues (p. 21)

**Why it matters downstream**

Maintenance is what kills DIY brains (p. 34), so any brain-design skill must budget for this component rather than treating launch as completion. Downstream skills should route to the four sub-routines.

**Boundary / missing condition**

The component is a book-coined label with no external standard; the four routines are asserted as exhaustive with no evidence no fifth exists. Maintenance failure rate ("most DIYers walk away") is asserted without data (p. 34).

Tags: term, architecture-component, core-concept

## speaking and searching (g08)

**Source**: Chapter 4, pp. 21-22

**Author definition**

> "Speaking and searching are how people and agents get answers out of the brain. This is the only component users ever touch and the payoff for the other three. Different askers need different doors: humans want a conversation, while machines want an endpoint." (p. 21)
> Modes: "Chat... Hybrid search... Headless API or MCP... Dedicated apps." (pp. 21-22)

**Key distinction**

!= a synonym for retrieval — it is a separate component from storage and covers distinct "doors" for different askers
= human-facing conversation and machine-facing endpoint are DIFFERENT access modes, not one search box

**Why it matters downstream**

Skills must choose an access layer appropriate to the audience and must expose a machine endpoint (API/MCP) if agents are to use the brain; human-chat-only designs exclude agent workflows the book says will dominate query volume (p. 37, reported).

**Boundary / missing condition**

The "only component users touch" framing is analytical, not measured; suppliers' cited-answer and live-sync claims (p. 28) are vendor descriptions, not validated capabilities.

Tags: term, architecture-component

## context sovereignty (g09)

**Source**: Chapter 6, pp. 30-31

**Author definition**

> "Treat context sovereignty as a requirement, whoever you buy from and whatever you build." (p. 31)
> "That is why the company brain has to be its own layer. It should sit above the platforms and the models, so it owes loyalty to neither." (p. 31)

**Key distinction**

!= a legal / data-residency / compliance concern
= an ARCHITECTURAL requirement that the brain be an independent layer owing loyalty to no platform or model vendor

**Why it matters downstream**

A build-vs-buy skill must check independence explicitly; the book calls this the one non-negotiable requirement. Ignoring it hides compounding platform dependence behind an attractive bundled feature.

**Boundary / missing condition**

"Own layer" is a position Slite's own product implements; the text does not compare it against alternatives that reject it (standpoint blind spot). No contract terms or specific independence tests are provided (overview task-08).

Tags: term, requirement, core-concept

## context lock-in (g10)

**Source**: Chapter 6, pp. 30-31

**Author definition**

> "Whoever runs it holds the most complete, portable version of your company that has ever existed in one place. This potentially creates the largest context lock-in vulnerability in your tool stack." (p. 30)
> "Context lock-in compounds quietly. You pay it in every answer, every agent, and every workflow built on top of it." (p. 31)

**Key distinction**

!= ordinary data-export lock-in judged by file format
= lock-in measured by how much is BUILT ON TOP of the brain — it compounds across answers, agents and workflows and is therefore mostly invisible at purchase time
Related but distinct: "model lock-in" and "context lock-in" are the two axes of the vendor map (p. 31)

**Why it matters downstream**

A purchase skill must assess dependency depth, not just export options. Treating this as a simple data-portability question understates the cost the book calls the largest in the stack.

**Boundary / missing condition**

"Largest lock-in vulnerability" is asserted without a lock-in measurement method or TCO model. The Slack bulk-indexing restriction (p. 30) is a platform-policy claim with no citation in the body; verify current policy before reuse.

Tags: term, risk, core-concept

## human triage (g11)

**Source**: Chapter 4, p. 21; Chapter 7, p. 35

**Author definition**

> "Review queues. Every change the brain proposes waits in an inbox for human approval. Useful wherever a wrong update costs more than a slow one." (p. 21)
> "AI Agents can't autonomously declare what's true about your knowledge... That is why most builders are defaulting to human triage before adding new context." (p. 35)
> Examples: "Pletor is building an inbox for brain amendments. Gorgias routes every graph fix through a reviewed PR. Sylph's agents can't promote their own drafts." (p. 35)

**Key distinction**

!= a temporary workaround to be removed as soon as models improve — it is the current unanimous builder gate
!= generic "human in the loop" — specifically a gate before WRITES to the knowledge base, not before reads/answers
= every interviewed builder keeps a human in the loop (p. 35, 38); authors expect gates to "open as that happens" (p. 36)

**Why it matters downstream**

Skills must place an approval gate before any write path. Dropping the gate because models are assumed good enough is exactly the failure the chapter warns against; conflict-over-truth is political (p. 38).

**Boundary / missing condition**

Unanimity is from a small, self-selected builder set; no evidence the gate is optimal or permanent. The book explicitly leaves "when does the brain get to write itself?" unanswered (p. 38).

Tags: term, requirement, consensus

## capture at the place of work (g12)

**Source**: Chapter 7, pp. 36-37

**Author definition**

> "That is why builders are no longer trying to fix human discipline. They're moving capture into the work itself." (p. 36)
> "Capture only survives when it rides along with work that is happening anyway, invisibly and at the moment the knowledge is created. Any brain that depends on someone remembering to feed it starves on schedule." (p. 37)

**Key distinction**

!= asking people to document more / fixing discipline
= redesigning the workflow so knowledge capture is an invisible side effect of work already happening

**Why it matters downstream**

A maintenance-planning skill must change tooling/workflows (logging step in agent skills, trace mining, activity watching) rather than exhort users. Capture that relies on volunteers predictably starves.

**Boundary / missing condition**

All examples are single-vendor anecdotes (nao Labs, Gorgias, Slite). No general implementation recipe or success-rate data is given (overview task-10).

Tags: term, consensus, requirement

## background / ambient agents (g13)

**Source**: Chapter 3, p. 18

**Author definition**

> "Background agents run triggered workflows, scheduled jobs, and multi-step automations with zero human in the loop. They're the category everyone wants next. They're also the category that breaks hardest on stale context, because no one is there to catch the error." (p. 18)
> "These simply can't exist. This is the category the company brain unlocks outright, not improves." (p. 18)

**Key distinction**

!= a use case a brain merely improves — the ONLY one of eight agent types that cannot exist without a brain
!= chat/assistant agents — zero human in the loop means no one catches errors, so context accuracy is a precondition, not a nice-to-have

**Why it matters downstream**

A skill mapping agent types to brain needs must flag background agents as the hard dependency and the highest-risk failure case; it should not lump them with assistants that degrade gracefully.

**Boundary / missing condition**

"Seven of eight improve, the eighth can't exist" is an author-created taxonomy, not a tested result; the eight-type table is illustrative, not exhaustive (overview task-04).

Tags: term, agent-type, core-concept

## self-maintaining knowledge agents (g14)

**Source**: Chapter 3, p. 18

**Author definition**

> "Self-maintaining knowledge agents — The agent that keeps the brain itself current. Needs from the brain: The brain itself, plus signals about what's stale. Breaks without it: The brain rots, and every agent above degrades with it." (p. 18)

**Key distinction**

!= a feature of the search layer — a distinct agent type whose task object is the brain itself
= maintains currency using signals about staleness; its failure degrades every other agent

**Why it matters downstream**

Skills must treat maintenance as an agent responsibility with its own context needs, not an afterthought. This is the mechanism behind the "permanent maintenance" consensus and the dreaming-and-pruning component.

**Boundary / missing condition**

The agent type is described only in a two-line table; no implementation or autonomy level is specified, and builders disagree on how much to automate (p. 34).

Tags: term, agent-type

## hybrid search (g15)

**Source**: Chapter 4, p. 21

**Author definition**

> "Hybrid search. Vector similarity plus keyword matching plus a reranking pass. Useful as the machinery underneath every other mode." (p. 21)

**Key distinction**

!= a user-facing feature — it is the machinery layer beneath chat, API and dedicated apps
= specifically a three-part recipe: vector similarity + keyword matching + reranking pass

**Why it matters downstream**

Skills must not present hybrid search as a product feature users choose; it is the substrate. The book notes five different rerankers and three search philosophies with no shared benchmark (p. 34), so no single recipe is validated.

**Boundary / missing condition**

No benchmark, no reranker selection criteria, and the field is explicitly unsettled (p. 34). Vendor "faster and more accurate search" claims (p. 40) are promotional, not measured.

Tags: term, mechanism, architecture

## review queues (g16)

**Source**: Chapter 4, p. 21

**Author definition**

> "Review queues. Every change the brain proposes waits in an inbox for human approval. Useful wherever a wrong update costs more than a slow one." (p. 21)
> Slite Agent: "Suggested updates appear as side-by-side diffs in a triage view, where you decide what changes." (p. 28)

**Key distinction**

!= a provisional workaround pending better models — a deliberate gate justified by asymmetry: a wrong update costs more than a slow one
!= generic code review — the queue holds brain-proposed KNOWLEDGE changes, surfaced as diffs

**Why it matters downstream**

A maintenance-triage skill must specify a queue with human approval and a diff surface. This is the concrete realization of human triage and the mechanism most builders actually deploy.

**Boundary / missing condition**

No throughput, staffing or effort estimates (overview task-09); whether the gate is permanent is explicitly unresolved (p. 38).

Tags: term, mechanism, maintenance

## time decay (g17)

**Source**: Chapter 4, p. 21 (also Chapter 5, p. 24)

**Author definition**

> "Time decay. Old and unused facts lose retrieval weight, or expire outright. Useful against silent aging." (p. 21)
> mem0: "memory decay gently favors recent, frequently used memories without hiding the rest." (p. 24)

**Key distinction**

!= deletion — decay can be a retrieval-weight adjustment or outright expiry; implementations differ
= a response to "silent aging," one of the three staleness modes (age, disuse, contradiction)

**Why it matters downstream**

Skills must distinguish soft de-weighting from hard expiry and pair time decay with other staleness routines; decay alone cannot catch contradiction with reality (that is drift detection).

**Boundary / missing condition**

No decay function, half-life or parameter is given; the exact behavior is implementation-specific (mem0 vs Zep expiry, pp. 24-25).

Tags: term, mechanism, maintenance

## drift detection (g18)

**Source**: Chapter 4, p. 21

**Author definition**

> "Drift detection. The brain compares what docs claim against live activity in connected tools and flags mismatches. Useful for catching pages that reality has left behind." (p. 21)

**Key distinction**

!= internal consistency checking — it compares stored docs against LIVE activity in connected tools
= flags mismatches; it does not itself correct them (correction goes through review queues)

**Why it matters downstream**

A stale-context diagnosis skill needs an external-grounding mechanism, not just age-based decay. Drift detection is the routine that addresses the "contradiction with reality" staleness mode.

**Boundary / missing condition**

No matching algorithm, threshold or false-positive rate is given; vendor auto-maintenance claims (p. 28) are unverified descriptions.

Tags: term, mechanism, maintenance

## consolidation runs (g19)

**Source**: Chapter 4, p. 21 (also Chapter 5, p. 23)

**Author definition**

> "Consolidation runs. A scheduled job reorganizes and re-links everything that came in that day. Useful for keeping memory coherent as it grows." (p. 21)
> GBrain: "Schedule the dream cycle overnight and GBrain maintains links, repairs citations, and consolidates memory." (p. 23)

**Key distinction**

!= summarization/compaction of a context window — it reorganizes and RE-LINKS accumulated memory
!= continuous — a scheduled (e.g. overnight) job, distinct from session compaction (p. 24, 26)

**Why it matters downstream**

Skills must schedule a coherence-maintenance job as part of the brain lifecycle. Confusing it with compaction drops the long-term graph/link hygiene that keeps memory usable as it grows.

**Boundary / missing condition**

No schedule, cost or recomputation limit is specified; behavior is implementation-specific (GBrain dream cycle vs Letta compaction, pp. 23-24).

Tags: term, mechanism, maintenance

## temporal graph (g20)

**Source**: Chapter 5, p. 25; Chapter 7, p. 34

**Author definition**

> "Zep keeps a temporal graph of people, events, and facts, marking old information as expired when something newer makes it outdated." (p. 25)
> "Facts are embedded and time-stamped, so the graph remembers both what happened and when it was true." (p. 25)

**Key distinction**

!= a plain knowledge graph — it stores WHEN a fact was true, expiring superseded relationships rather than deleting them
!= a settled requirement — Zep bet its architecture on temporal graphs while Slite and Letta ship NO graph; there is no consensus (p. 34)

**Why it matters downstream**

Skills must present graph storage as a contested choice with a specific benefit (history/validity tracking), not a default. Misrepresenting it as required would contradict the book's own no-graph examples.

**Boundary / missing condition**

"No consensus on whether a brain needs a context graph" (p. 34); the 12,000-node figure is one team's self-description, and no benchmark compares graph vs non-graph accuracy.

Tags: term, mechanism, contested

## tacit knowledge (the "80%") (g21)

**Source**: Chapter 7, pp. 38-39

**Author definition**

> Leon Iwanowitsch, co-founder of Ontora (REPORTED, single-interviewee estimate — not measured by this research): "80% of operational knowledge is still tacit, living inside people's heads." (p. 39)
> "Docs are the residue a decision leaves behind, but they do not always capture the reasoning behind it. The senior engineer knows something about the codebase that they've never had a reason to write down, and no connector will ever reach it because it was never in any tool to begin with." (p. 39)

**Key distinction**

!= "undocumented but capturable knowledge" — this was NEVER in any tool, so no connector can reach it
= knowledge that lives in heads and carries the REASONING behind decisions that docs omit
REPORTED FIGURE: the ~80% is one interviewee's estimate; the book itself says "nobody has cracked how to do that at scale yet" (p. 39)

**Why it matters downstream**

Skills must flag this as a known open gap, not a solved ingestion source. Ontora's structured AI-led interviews are one proposed approach, unproven at scale; downstream skills must never present 80% as a measured research finding.

**Boundary / missing condition**

Single-interviewee estimate with no sampling frame or method — MUST stay labelled "reported" in every reuse. No validated method to elicit tacit knowledge at scale; personal AI chats as a source are also unresolved (p. 37).

Tags: term, reported-figure, open-question

