**BELIEVED — The job is to give a fresh worker the evidence it needs to act, and to find the work that needs another look when that evidence changes.** I would frame this as a way of using the project files. A worker reviewing Tetsu should learn, before opening a long plan, that the owner approved the height ratio, that Aoi’s height is still a guess, and that Tetsu’s stated height depends on both. If the owner later settles Aoi’s height, the same record should lead back to Tetsu.

**BELIEVED — Slack’s least useful features here are scrollback, presence, reactions, and broadcast mentions.** Scrollback makes each new worker pay to reconstruct a decision. Presence expires with the worker. A thumbs-up leaves its object and authority unclear. Broadcasts spend everyone’s attention to find the one affected task. The distinctive agent need is control over what enters a particular run. A checker can see the original picture and the acceptance test before seeing the worker’s conclusion. The project can record exactly which evidence each saw.

### What the files should hold

**BELIEVED — Four records are enough.** Give each a stable ID, revision, author, and state. Store evidence where it already lives. A pointer names a file, a field or passage, and a fingerprint of the cited content. These are the required fields beyond the common four.

| Record | Required fields |
|---|---|
| Task | Goal, permitted actions, assigned role, deliverable, acceptance test, checker, claim revisions used. |
| Claim | One assertion, scope, evidence pointers, strength and reason, who can settle it, and any claim it depends on. Show dependent claims, tasks, and results by looking up those links in reverse. |
| Result | Task ID, artifact or answer, claim revisions actually used, checks performed and their evidence, unchecked points, checker’s disposition. |
| Decision | Exact question and item revision, available choices, work blocked, authorized decider, answer or pending status, and pointer to the decider’s original response when answered. |

**BELIEVED — Use strengths a worker can inspect**, such as “guess,” “observed in one still,” or “reproduced by this check.” A recent document can repeat an old mistake. When a cited passage changes, mark the claim “needs recheck.” When only its line number moves, relocate the passage by field or fingerprint. Keep the previous revision so a worker can discover why an earlier result made sense.

### Five calls an agent can learn from its brief

| Call | Direction and effect |
|---|---|
| **BELIEVED** `read(task, question?, since?) → brief or evidence pointers` | Pull. Return the goal, checks, relevant changes, open decisions, and what depends on them. A narrow question returns the supporting passage or “unknown.” |
| **BELIEVED** `file(record, expected_revision) → ID, revision or conflict` | Push a task, claim, result, or pending question. Reject a competing edit against an old revision. Return the existing receipt for an identical retry. |
| **BELIEVED** `challenge(claims, different_actions, deciding_check) → dispute_ID` | Push to the named settler. Open only when choosing between the claims changes someone’s action. Keep the competing evidence together. |
| **BELIEVED** `settle(ID, disposition, evidence, revision) → receipt, affected_IDs` | The named checker accepts or returns a result against its task test. A settler closes a dispute with decisive evidence, or records it unresolved when no new check is available. A blocked choice about taste goes to the owner. |
| **BELIEVED** `changes(task, after_receipt) → corrections, next_receipt` | Pull any missed notices at resume and before acceptance. A changed dependency also triggers a targeted push to active tasks that used it. Finished results get a recheck flag for their next use. |

**BELIEVED — Acceptance has a narrow meaning.** A checker may accept the requested review because its citations hold and its limits are explicit. Only the owner’s response to the identified plan revision can approve that plan. The lead groups pending decisions for the owner and interrupts only when an owner choice blocks current work. Each question says what can proceed after the answer.

### How each participant connects

**KNOWN — Claude Code supports subagents with their own context and scoped tools, including MCP servers. Codex documents subagent delegation and MCP tools.** Those are product capabilities. This project demonstrated Claude delegation and read-only Codex review. The project’s particular Codex CLI setup for managing workers remains untested. [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) · [Codex subagents](https://developers.openai.com/codex/subagents) · [Codex MCP](https://developers.openai.com/codex/mcp)

**KNOWN — MCP specifies standard input/output and Streamable HTTP.** A2A specifies submitting work to another agent, retrieving task state, and exchanging artifacts. Either could carry part of this design. Neither specification establishes which human approved Aoi’s plan. [MCP transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [A2A specification](https://a2a-protocol.org/latest/specification/)

**BELIEVED — The common denominator today is a file-backed handoff mediated by the caller.** The lead gives Claude workers selected passages and files their returns. Codex reads the same pointers and returns a review through its caller. The relay operator keeps the task ID, sends only the pictures and short prompt the image model accepts, then binds the returned picture to that task. The owner sees a picture or a plain question through the existing review flow. Only the caller needs to understand the records. A local command could select the passages for either CLI. MCP becomes useful if both clients need direct tool access. A2A becomes useful if one manager delegates work to another independently running manager.

### Cost and failure

**KNOWN — B caught 10 of 12 points at 388,448 tokens. A caught 8 at 161,858, excluding the lead’s unmeasured brief.** B’s brief already contained much of the answer. A still found the run-counter fault and missing joint limits. Both missed the estimated camera and untested movement. The information route also found 11 stale entries across six documents. One paired run leaves open how much of B’s gain came from the change list. [Scoring](/home/user/animation/out/experiments/agent_pm_1/scoring.md) · [B’s brief](/home/user/animation/out/experiments/agent_pm_1/brief_B.md) · [Experiment account](/home/user/animation/docs/ideas/project-management-idea_2026-12-11.md)

**BELIEVED — Pay once to record a change and again when its evidence changes.** Each task still pays to select records, read them, and verify consequential claims. Supply exact passages and let the worker widen its search when the evidence runs out. Keep the acceptance test visible so a short brief does not quietly narrow the investigation. Ask for efficiency without a token cap or checkpoint.

| Failure | Guard |
|---|---|
| **BELIEVED** The lead or lookup tool becomes a bottleneck. | Keep ordinary readable files, stable pointers, and a recoverable copy. Workers can read sources directly during an outage. Defer acceptance until dependency checks resume. |
| **BELIEVED** A cited note gives the next worker an instruction. | Present retrieved text as evidence. Take permissions only from the trusted task assignment. Enforce them in the caller. |
| **BELIEVED** Corrections cause loops. | Deliver once per affected task and revision. Require fresh evidence or a decisive check to reopen a dispute. |
| **BELIEVED** An agent reports owner approval. | Restrict the approval transition to the owner’s review path. Match the original answer to the exact question, artifact, and revision. |
| **BELIEVED** Stale content looks current. | Check cited fingerprints before reuse. Give one maintainer responsibility for resolving flagged records. |
| **BELIEVED** Model families overtrust or dismiss each other. | Have each check the same underlying evidence independently before comparing conclusions. Give a reproducible discrepancy the same hearing from either family. |

### One trial

**BELIEVED — On the next read-only review, change only the handoff.** Fix the scoring points first. Give two fresh workers of the same model the same usual brief. Give one a short file of relevant changes, sources, and dependent work selected from the project files. Use no separate briefer. Score blind for missed changes, missed independent faults, unsupported claims, and false approvals. Count source text opened, total tokens including preparation, and owner interruptions. The file earns its keep if the worker catches more consequential changes with less reading, preserves independent findings, and leaves the owner’s decisions intact.