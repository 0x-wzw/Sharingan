# The Company Brain ebook (Slite) — Stage 0 Adler overview

> Stage 0 artifact of the RIA-TV++ pipeline. All extractors use this as the global anchor.

## Basic information

- **Title**: The Company Brain — print edition (The Company Brain ebook)
- **Author**: Slite (editorial); closing note by Chris, co-founder & CEO of Slite. Quoted practitioners: Tom Blomfield (YC RFS 2026), Vitaliy Kononov (Atty), Florian Redeker (AllUnity), Yochan Khoi (Gorgias), Claire Gouze (nao Labs), Maxime (Pletor), Glen Sykes (Spoor), Leon Iwanowitsch (Ontora), Marc Andrusko (a16z).
- **Published**: survey and category events dated April–mid/late 2026; PDF created 2026-12-17. Exact publication date not stated in the text.
- **Content type**: vendor research report / practical field guide (7 chapters, 41 pages)
- **Source files**: `source.md` (pymupdf extraction of the user-supplied print PDF, every page prefixed `===== PAGE N =====`); original URL `https://slite.com/ebooks/company-brain/content/chapter-1` returned only the chapter-1 intro blurb via `web_extract`, and a TinyFish extraction attempt was cancelled — the PDF is the primary and only fully accessed source. Chapter 1 of the ebook corresponds to pages 3–7.
- **Processing date**: 2026-12-19
- **Stated assumptions**: intended use = learning/reference → single-first output; first pilot with this source (no prior `PIPELINE_STATE.md` existed). No build/install requested; deliverable stops at the Stage 1.6 light-confirmation gate.

---

## 1. Structural

### Type
Practitioner field guide / market research report with an explicit architectural taxonomy. It is descriptive-plus-prescriptive: it reports survey findings, then turns them into design choices and build-vs-buy guidance.

### One-sentence thesis
A company brain is an independent, self-maintaining layer that turns a company's scattered context into usable answers for people and agents, and the practical work is choosing how to ingest signals, store memory, keep knowledge current, and expose it — while treating maintenance, human triage and context sovereignty as permanent requirements.

### Skeleton (main arguments and their relationships)

1. The term "Company Brain" assembled in public over four years and now means four different things to practitioners; the common core is context accuracy for humans and agents alike (Ch. 1, pp. 3–7).
2. The single-source-of-truth wiki failed because context fragmentation is permanent; stale docs destroy trust, and agents turn survivable human workarounds into severe, scaled failures (Ch. 2, pp. 8–14).
3. A brain's value is compressing context assembly: faster answers for humans and usable context for agents — with background/ambient agents possible only with a brain (Ch. 3, pp. 15–18).
4. Every implementation decomposes into four components — getting signals, remembering, dreaming and pruning, speaking and searching — each with four co-existing options (Ch. 4, pp. 19–22).
5. Real brains (GBrain, mem0, Letta, Zep/Graphiti, Sylph, DIY, Pletor, Gorgias Cortex, Carrara, Slite Agent) are different mix-and-match configurations of those options (Ch. 5, pp. 23–28).
6. Almost no team has a working brain; buyer concerns (accuracy 77%, privacy 63%, maintenance/cost 58%) and context lock-in determine build-vs-buy across four solution families (Ch. 6, pp. 29–33).
7. Builders agree on four durable constraints (permanent maintenance, human triage before writes, capture at the place of work, agents will ask more questions) and disagree on four open questions (personal chats, conflicting truth, autonomous writes, tacit knowledge) (Ch. 7, pp. 34–39).

**Relation between arguments**: 1→2 defines and motivates; 2→3 establishes the two consequence classes; 3→4→5 moves from value to architecture to instances; 6 applies the architecture to a purchase/build decision; 7 limits and qualifies everything above with consensus constraints and unresolved gaps.

### Core problem the author addresses
How should a company make its collectively-known-but-scattered context accurate and available — for both humans and agents — given that no single canonical repository can hold it, and that knowledge rots unless someone or something maintains it?

---

## 2. Interpretive

### Key terms (the author's own usage)

| Term | Author's usage | Difference from common usage |
|---|---|---|
| Company Brain | "Takes everything your company knows (context in docs, CRMs, issue trackers, people's heads) and makes it usable as answers or context. For people and agents alike." (p. 5) | Not a wiki, not an agent memory alone, not a search box; an independent layer above platforms and models. |
| Context fragmentation | Knowledge is permanently split across structured records, conversations, tickets, recordings and design files, each with its own tool (p. 8–9). | Not a fixable documentation hygiene problem; a structural property of the modern stack. |
| Documentation's false promise | The wiki as "single source of truth" cannot be fulfilled because modern work outgrew the model (pp. 8, 14). | "Single source of truth" is treated as a failed architecture, not an aspiration. |
| Stale context | Docs go stale, then actively misinform the team that trusts them; one wrong answer kills trust (pp. 9–10). | Not merely outdated; a trust-destroying active hazard once agents read it. |
| Getting signals | How data moves from Slack/CRM/etc. into the brain — scheduled pulls, event capture, agent ingestion, inference-time retrieval (p. 20). | Broader than ingestion/ETL: includes storing nothing and querying live. |
| Remembering | The storage form that decides which questions can later be answered: plain files, documents, vector index, knowledge graph (pp. 20–21). | A design constraint on future question coverage, not neutral storage. |
| Dreaming and pruning | Self-maintenance without being told: consolidation runs, time decay, drift detection, review queues (p. 21). | Not optional polish; the difference between a brain and the stale wiki it replaced. |
| Speaking and searching | The only component users touch: chat, hybrid search, headless API/MCP, dedicated apps (pp. 21–22). | "Speaking" is separate from storage; machines want an endpoint, humans want a conversation. |
| Context sovereignty | The brain must sit above platforms and models so it owes loyalty to neither (p. 31). | Vendor independence as an architectural requirement, not a legal or data-residency issue. |
| Context lock-in | Whoever runs the brain holds the most complete portable version of the company; lock-in compounds in every answer, agent and workflow (pp. 30–31). | Lock-in is measured by how much is built on top of the brain, not by export format alone. |
| Human triage | Every proposed brain change waits for human approval before entering the knowledge base (pp. 21, 35). | Not a temporary workaround to be removed as soon as models improve; current consensus gate. |
| Capture at the place of work | Capture rides along with work already happening, invisibly, at the moment knowledge is created (p. 36). | Rejects fixing human discipline; redesigns the workflow instead. |
| Self-maintaining knowledge agents | An agent whose job is to keep the brain itself current (p. 18). | A distinct agent type, not a feature of the search layer. |
| Background/ambient agents | Triggered, scheduled, multi-step workflows with zero human in the loop; these "can't exist" without a brain (p. 18). | The category a brain unlocks outright, not merely improves. |
| Hybrid search | Vector similarity + keyword matching + a reranking pass (p. 21). | A machinery layer beneath every other access mode, not a user-facing feature. |
| Tacit knowledge | The ~80% of operational knowledge that lives in people's heads and never entered any tool (p. 39, attributed to Leon Iwanowitsch). | Reported interviewee figure, not a measured result of this research. |

### Core propositions (restated)

1. People mostly want a brain for context accuracy, regardless of whether it serves humans or agents; 71% expect knowledge that keeps itself accurate (p. 4).
2. The term spread beyond X: 56% of respondents encountered it elsewhere within four months of YC naming it (p. 7).
3. Context fragmentation will grow as vertical AI SaaS adds more tools, so brains must meet data where it lives instead of copying it into one repository (p. 9).
4. Documentation neglect follows a five-step cycle: write → read → goes stale → distrusted → rewritten elsewhere (p. 10).
5. Humans survive stale docs with judgement; agents apply the same bad context at scale and without caveat (pp. 11–13).
6. 92% of teams want the brain to serve people/teams; only 7% want it solely for agents (p. 11).
7. Seven of eight agent types improve with a brain; background agents require one (pp. 17–18).
8. The brain replaces the longest part of every human task — assembling context (p. 15).
9. All brains share four components and roughly four options per component; the mix is where implementations differ (pp. 19–22).
10. Only 17% of respondents have a working brain; maintenance is what kills DIY brains (pp. 29, 34).
11. Accuracy (77%), privacy (63%), maintenance and cost (58% each), setup (33%) are the adoption concerns (p. 30).
12. Four solution families trade off who maintains the brain and whether it is its own layer (p. 32).
13. Builders agree on permanent maintenance, human triage before writes, capture at place of work, and rising agent queries (pp. 34–37).
14. Open conflicts — whose truth wins, when the brain writes itself, how personal chats and tacit knowledge get in — have no agreed answer (pp. 37–39).

### Argument chain
Survey percentages and interviews establish demand and pain; the etymology supplies legitimacy; the "five moments" narrative explains why the term stuck; the documentation cycle plus agent-judgement asymmetry establishes urgency; a dozen teardowns establish the four-component decomposition; the market map converts that decomposition into a decision procedure; the builder-consensus chapter constrains the procedure with boundary conditions and flags what remains unknown. Evidence is self-reported survey responses, vendor interviews and product teardowns — not controlled comparison.

---

## 3. Critical

### Era limitation
The category is described as less than six months old, anchored to an April 2026 YC RFS; all figures and product details are a snapshot of mid-to-late 2026. The text itself warns that its architecture chapter went stale between publication and interview (p. 34). Retrieval, graph-vs-no-graph and automation levels are explicitly unsettled, so any extracted mechanism must carry a "re-check current state" boundary.

### Standpoint blind spot
Slite sells a Company Brain (Slite Agent) and devotes a full teardown plus recurring favourable mentions to it. The book's own closing note admits Slite has been building one since 2022. "The brain has to be its own layer" and "human triage is required" are both positions Slite's product implements; the text does not compare them against alternatives that reject those assumptions. Vendor claims (live-sync across 100+ sources, auto-maintenance, cited answers) are promotional descriptions, not measurements.

### Unproven assumptions
- Survey framing: 149 respondents, 10+ builders, no sampling frame, no question wording, no error bars; percentages presented as findings without methodology (pp. 3, 30).
- "One context problem, two consequences" table (p. 13) is an analytical framing, not a tested result.
- "Most DIYers walk away from working brains because of the upkeep" (p. 34) is asserted without data on failure rates.
- "80% of operational knowledge is still tacit" (p. 39) is a single interviewee's estimate.
- "Third-party tools can no longer bulk-index Slack messages" (p. 30) is a platform-policy claim with no citation in the body.
- The four-component decomposition is an inductive fit to a dozen brains; no falsification test is offered.

### Strongest counter-argument
A persistent vendor-independent knowledge layer may be the wrong abstraction: the cost of maintaining a second representation of company truth may exceed the cost of fixing source systems, and no benchmark exists to show a brain produces more accurate answers than good retrieval over the original tools. The book itself concedes there is no shared benchmark and no consensus on graphs (p. 34) — which means its prescriptive architecture is a design vocabulary, not a validated recipe.

> These critiques feed the Boundary (B) section of downstream cards.

---

## 4. Applicability

### Skill-able content
- The four-component architecture canvas and its option set (pp. 19–22).
- Human-vs-agent consequence triage and the eight agent-type context-needs table (pp. 11–18).
- Build-vs-buy decision procedure across four solution families with team size, worry and ownership axes (pp. 29–33).
- Context-sovereignty / lock-in check applied to a brain purchase or build (pp. 30–31).
- Maintenance triage design: review queues, drift detection, time decay, consolidation, capture-at-work (pp. 21, 34–36).
- Stale-context failure diagnosis (write→read→stale→distrusted→rewritten) (p. 10).

### Not skill-able (retained as example/reference)
- Etymology timeline of five moments (pp. 5–6), all survey percentages, all named-product teardowns (pp. 23–28), practitioner quotes, and Chris's closing note (p. 40). These are evidence/examples, not procedures.

### Estimated capability units
Roughly 8–12 verified candidates before the promotion gate; no forced count.

### Source critical-task list (independent coverage baseline)

| task_id | Reader task | Source location | Expected deliverable | Importance / basis | Missing conditions |
|---|---|---|---|---|---|
| task-01 | Define the term and judge whether one's org has this problem | pp. 3–7 (survey definitions, YC quote, etymology) | A scoped working definition plus shared vocabulary | Chapter 1 is the user's linked target; without it later decisions have no object | No formal operational definition beyond one sentence |
| task-02 | Diagnose why the current wiki/docs fail and where knowledge actually lives | pp. 8–14 (fragmentation stats, 5-step cycle, consequence table) | Diagnosis of human vs agent failure modes | Frames the problem before any build | No measurement method for "trust" or staleness |
| task-03 | Decide who the brain serves first — people or agents | pp. 10–13, 15–16 (92% / 7% split) | Priority statement with rationale | Determines access layer and review strictness | Survey preference is not a causal argument |
| task-04 | Determine context requirements for each agent type in use | pp. 16–18 (eight agent types table) | Per-agent needs/failure table | Agents break differently; no context assembly at scale | Table is illustrative, not exhaustive |
| task-05 | Design a brain configuration by choosing options in the four components | pp. 19–22 (four components x four options) | Written configuration with per-choice trade-off | Central operational artefact of the book | No selection criteria or benchmark given |
| task-06 | Compare real architectures and borrow a pattern | pp. 23–28 (ten teardowns) | Mapped pattern per implementation | Evidence for option combinations | Vendor self-descriptions; no independent validation |
| task-07 | Decide build vs buy and pick a solution family | pp. 29–33 (four families, two axes, decision prompts) | Decision with owner and worry axis | Highest-cost irreversible decision | No cost model or TCO figures |
| task-08 | Check context sovereignty before committing | pp. 30–31 | Lock-in risk register and independence requirement | Silent compounding cost; platform policy example | Specific contract terms not covered |
| task-09 | Budget for permanent maintenance and set human triage gates | pp. 21, 34–36 | Maintenance plan with gate points | What kills working brains | No staffing or effort estimates |
| task-10 | Move capture into the place of work | p. 36 | Capture-as-side-effect changes in skills/workflows | Captures starve on schedule otherwise | No general implementation recipe |
| task-11 | Wire the brain into agent routines as a context step | p. 37 | MCP/API context step before tasks | Agent queries outnumber human ones | Frequency claim not measured |
| task-12 | Handle open conflicts (personal chats, truth conflicts, self-writing, tacit 80%) | pp. 37–39 | Explicit gap list with interim policy | Prevents overclaiming automation | No solution exists in source |

### Priority order (most enabling first)
1. task-05 (architecture canvas) and task-02 (failure diagnosis)
2. task-09 (maintenance/triage) and task-07 (build-vs-buy)
3. task-08 (sovereignty), task-04 (agent needs), task-10 (capture-at-work)
4. task-01, task-03, task-06, task-11, task-12 as supporting/context

---

## Quality gate

- [x] Thesis in one sentence
- [x] 3–7 top-level arguments (7)
- [x] Terms from actual text, no padding
- [x] Limitations, standpoint and unproven assumptions checked; reported figures labelled
- [x] Critical tasks have source, deliverable and importance basis
- [ ] Shown to user for confirmation — a direct "evaluate/learn about this" request is in progress; proceeding on the stated assumptions and reporting at the Stage 1.5 light-confirmation gate


---

# Stage 3 — reference material carried into the bundle

# References — where non-executable material lands

> Stage 1.5 does not write into the bundle. These are the Stage 3 destinations to register in the audit when they are created.

| unit | material | destination | caveat |
|---|---|---|---|
| r01 | Definition, etymology, survey framing and vendor history (pp. 3-7, 40) | Stage 3 book/overview.md definition + evidence section; book/glossary.md 'Company Brain' term. | One-sentence definition has no operational test; etymology and 71%/56% figures are reported claims; Chris's 'world's first' is an unsubstantiated vendor milestone. |
| r02 | Ten architecture teardowns as illustrative option combinations (pp. 23-28) | Stage 3 book/overview.md examples section, cross-linked from u01/u03. | All ten are vendor/project self-descriptions with no independent validation, benchmark or outcome. 12,000 nodes, 100+ sources and ~30% compaction stay labelled reported. Slite Agent is the author's own product (conflict of interest). |
| r03 | Critique, standpoint boundary and reported-claim material (pp. 21, 28, 34-35, 38) | Stage 3 book/overview.md critique/boundary section; book/glossary.md 'hybrid search' term. | ce23 carries the standing vendor-bias boundary; g15 is a term with no fusion rule (gap); hybrid search = vector + keyword + rerank has no weights, reranker identity or benchmark. |

## Labelling rules for all reference material

- Every percentage and product capability figure is a reported claim, not a measurement made by this distillation.
- Teardowns are configuration examples only; never cite them as validation of an architecture.
- The vendor standpoint (Slite sells Slite Agent) is a standing boundary in every prescription that matches its product.
- Glossary terms named but undefined in the source are not expanded from prior knowledge.

## Labelling rules for bundled reference material

- Survey percentages and product-capability figures are reported claims, never measurements by this distillation.
- The ten teardowns are configuration examples, not validation of any architecture.
- Slite sells Slite Agent: every prescription matching its product carries a vendor-standpoint boundary.
- Terms named but not defined in the source are not expanded from prior knowledge.
