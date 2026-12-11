# The build plan

A plan. Nothing here is built. From `research/astra_agent_build_plan_answer.md`, with the owner's requirements added.

## Six parts
| Part | Done by | What it does | What it does not do |
|---|---|---|---|
| Record store | Code | Keeps tasks, claims, results, decisions with id, author, state, revision; one file at first, one writer, atomic replace | Judge truth |
| Evidence and dependency checker | Code | Checks cited passages by fingerprint; follows links backwards to find affected work | Prove a claim false: a changed passage only means "recheck" |
| Brief tool | Code | Selects rulings, open questions, evidence and checks for a task; prints text or JSON | Paraphrase with a model |
| Owner decision path | Owner, with code matching | Ties his own answer to the exact item and revision he saw | Let publishing, withdrawing or an agent's report count as approval |
| Lead, worker, checker | Agents | The thinking and the work | |
| Cost ledger | Code | Attaches measured cost to each task | Stop a task |

## Four stages
| Stage | Built | Replaces | Passes when | Stop when |
|---|---|---|---|---|
| 1 | A brief for a task, and a list of places where documents contradict their sources | The lead's memory when it writes a brief | Replaying the old wording, it reports all eleven stale lines, puts the missed ruling in the brief, shows both approvals correctly, keeps the unshown item open | Any miss: fix coverage before going on |
| 2 | Dependency links on one real plan | The lead remembering where a changed number was used | One assumption is changed: every listed dependent is found, nothing unrelated is flagged | A dependent can pass on the old input |
| 3 | The command used on three ordinary reviews | Handwritten recaps and repeated searches | Median reading falls with no more missed constraints and no lost independent findings | Reading falls but total tokens or owner interruptions rise |
| 4 | One connector, only for a need that keeps recurring | Relaying by the caller (MCP), or manual handoff between managers (A2A) | Three handoffs including a retry: one filed result per job, fewer manual relays | The local command is equally convenient |

## Where the connectors fit
- **Today:** plain files and a local command, with whoever starts an agent in the middle. This works for Claude sub-agents, Codex, an image model behind a relay, and the owner through a review app.
- **MCP** (an agent calls tools): when both clients need to make the five calls directly.
- **A2A** (one agent hands work to another): for a lead handing a job to another manager that runs on its own, and collecting it later. The owner leans to A2A (2026-12-11). It can carry claims and dependency references inside a message; it cannot say what a dependency means or whose answer counts. Starting with it would spend the first trial on addresses, access and retries.

## Requirement: the latest MCP (owner, 2026-12-11)
From `research/mcp_latest_2026-12-11.md` (a lookup of official pages, not verified by the lead):
- The latest specification is dated 2026-07-28. Nothing is officially called "MCP 2", but it is a breaking rewrite and the official SDKs went to 2.x for it.
- No sessions and no opening handshake: every request stands alone. Servers can no longer send requests to the client. Sampling, roots and logging are deprecated. Long-running tasks are an optional extension. Tool results carry structured content plus a text copy. stdio is unchanged.
- Claude Code supports it (its "v2 runtime") and falls back for older servers. Codex support appears to be opt-in and is unconfirmed.
Design consequences:
1. Build on the 2.x SDK so the new and the previous handshake both work.
2. Tools over stdio as the base.
3. Every call names its task and revision (no session state). The records already work this way.
4. `changes` stays a pull.
5. Depend on nothing that is deprecated.

## Not now
Chat rooms, a standing briefing agent, a dashboard, automatic team forming.

## General or project-specific
General: the records, the authority rules, citations, the five calls. Settings per project: its parts, its verdict formats, model names, ledger paths.

## Earliest signs it is failing
- A changed assumption surprises someone whose result showed as current.
- Workers write "none" for dependencies while citing shared assumptions in prose.
- Workers recall the rulings in the brief but miss faults outside the selected passages.
- An approval of one thing settles another.
- Reading per task falls while total tokens or owner interruptions rise.
