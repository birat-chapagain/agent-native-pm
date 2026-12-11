## The parts, and the first stage

**BELIEVED — Build six parts. Start with the first question a fresh worker needs answered: “What has already been decided that changes my work?”** The owner should be able to answer once, in his own words. Code should then find the work that relied on the old answer.

| Part | Who does what | What it keeps on disk and where its responsibility ends |
|---|---|---|
| Record store | Plain code gives each task, claim, result and decision an ID, author, state and current revision. | One local `work/state.json` initially. A single writer checks the expected revision and replaces the file atomically. Revisions detect conflicting edits. Only current records are kept. The store checks consistency. It cannot judge truth. |
| Evidence and dependency checker | Plain code checks cited passages and follows links backwards to find affected work. | A citation holds a project-relative path, field or passage, and content fingerprint. Each consumer records the claim revisions it used. Reverse links are rebuilt from those records. A changed passage calls for a recheck. It does not prove the claim false. |
| Brief and handoff tool | A local command selects relevant rulings, open questions, evidence and checks. The caller gives that brief to the worker. | The task holds references to what the worker was given and the last change it saw. The tool can print text or JSON. It selects passages without paying a model to paraphrase them. |
| Owner decision path | The owner answers a specific question. Code matches his response to the item and revision he saw. | Keep the original in the existing review app. The decision stores the question, choices, blocked work and answer pointer. Publishing, withdrawing or finishing a review cannot itself grant approval. |
| Lead, worker and checker | The lead defines the goal and acceptance test. The worker does the work. A checker judges the result against the test when judgment is needed. | The task names permitted actions, deliverable and checker. The result names the output, evidence used, checks and gaps. The caller enforces permissions. A checker can accept a calculation. Only the owner can settle his preference. |
| Cost ledger | Plain code attaches measured usage to the task. The lead supplies any figure the runner cannot collect. | Reuse the desk’s `cost.jsonl` with a task reference. Keep missing usage visible as unknown. Cost informs the next assignment. It never stops one mid-task. |

**KNOWN — The first stage has a real acceptance test.** The team corrected 11 stale lines in six documents. Some still showed Aoi’s sheet and close-ups waiting despite explicit approval. Others misstated kit progress. A worker also missed a relevant ruling. The raw review answers identify both the verdict and its revision. [Project log](/home/user/animation/NOTES.md:42) · [Experiment score](/home/user/animation/out/experiments/agent_pm_1/scoring.md) · [Sheet answer](/home/user/animation/review/answers/cast-aoi-sheet2.json) · [Close-up answer](/home/user/animation/review/answers/cast-aoi-details2.json)

**BELIEVED — Stage 1 should produce one usable brief and one discrepancy list.** For the cast and kit pilot, the lead identifies the authoritative answers, kit status and rulings. Code searches the six documents for their names and aliases. The lead marks which passages assert *current* status, so a dated account of what was pending stays valid. Code compares those passages with their sources and includes applicable rulings in the worker’s brief regardless of age. Replay the reported old wording in a small test. Require all 11 discrepancies, the missed ruling in the brief, both approvals shown correctly, and the unshown lineup still open. A miss stops expansion while the team fixes coverage.

## Five calls, following one decision

**KNOWN — Aoi’s plan assumes 1.60 m. The owner settled Tetsu’s ratio at 1.25 times her height. His resulting 2.00 m therefore rests on an open choice.** The 1.64 m answer below is hypothetical. [Project map](/home/user/animation/PROJECT.md:59) · [Recorded ratio](/home/user/animation/docs/DECISIONS.md:32)

| Proposed call | Inputs, output, checks and worked example — **BELIEVED** |
|---|---|
| `read` | Give it a task and optionally a claim or question. It returns the goal, acceptance test, relevant changes, open decisions and exact passages. It checks scope and fingerprints. An ambiguous or missing passage returns “unknown.” A Tetsu worker sees “1.25 approved” and “1.60 m assumed” before opening either plan. |
| `file` | Give it a record, expected revision and retry ID. It returns the saved ID and revision, or a conflict. It checks required fields, links and write authority. An identical retry gets the same receipt. The worker files “2.00 m if Aoi is 1.60 m,” linking both inputs. An attempted owner approval through `file` is refused. |
| `challenge` | Give it the claim, competing evidence, the actions that differ and a way to decide. It returns a dispute attached to the claim and names the settler. Here the actions are “fix Tetsu at 2.00 m” and “keep his plan parametric.” The owner’s height choice decides between them. Repeating an objection without fresh evidence or a new check adds no new dispute. |
| `settle` | Give it the decision or result, expected revision, disposition and evidence. It returns a receipt and affected IDs. Suppose the owner answers **1.64 m** in the review app. Code verifies the exact question, revision and answer, then flags the derived height and results using it. A withdrawn item, a worker’s paraphrase or approval of Aoi’s picture cannot settle her height. |
| `changes` | Give it a task and its last receipt. It returns outstanding changes, the paths by which they affect the task, and the next receipt. Scope is checked. Duplicate notices collapse. A running worker gets the correction through its caller. A finished plan is flagged before reuse. The worker recalculates **1.64 × 1.25 = 2.05 m** and files the revised output. The checker verifies the calculation and cited revisions before clearing the flag. |

## Where A2A and MCP fit

**KNOWN — I opened the following public documentation on 11 December 2026.** These are documented product capabilities. The installed CLIs and their configuration were not exercised.

| Capability | Claude Code | Codex CLI |
|---|---|---|
| Call or serve MCP tools | Can call configured servers and expose its tools over standard input/output with `claude mcp serve`. [Claude Code MCP](https://code.claude.com/docs/en/mcp) | Can call MCP tools. OpenAI says it removed `codex mcp-server` and directs integrations that launch Codex to its app server. [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [Server removal](https://learn.chatgpt.com/docs/mcp-server) |
| Start workers with inherited access | Yes. Children inherit eligible built-in and MCP tools, subject to role and background restrictions. [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) | Yes. Children inherit parent permissions and MCP servers. Agent configuration can narrow supported capabilities. [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Speak A2A | I could verify an external client path for Claude Code. Native client or server support remains unverified. [Official A2A CLI](https://github.com/a2aproject/a2a-cli) | The same official client supports use from Codex. Native client or server support remains unverified here too. [Official A2A CLI](https://github.com/a2aproject/a2a-cli) |

**KNOWN — The lead’s distinction needs one correction.** A2A can carry structured claims and dependency references inside a message or artifact. The standard supplies task exchange, status and artifacts. Our project must define what a dependency means and whose answer counts. MCP lets a client invoke tools supplied by a server. [A2A specification](https://a2a-protocol.org/latest/specification/) · [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)

**BELIEVED — Use A2A when the lead needs to hand Astra a job and collect it later.** Only the receiving manager needs a reachable service for a request the lead later polls. Its workers can still end after one assignment. Send the task ID, acceptance test and accessible evidence. Return the result against that ID. Locally, plain files and the command suffice. Add MCP if both clients need direct access to the five calls. Starting with A2A buys interoperability but spends the first trial on endpoints, access and retry handling. A perfectly delivered brief could still tell a worker that an approved sheet is pending.

## Build order after the first stage

| Stage — **BELIEVED** | What it replaces | Measure and stop rule |
|---|---|---|
| 2. Add dependency links to one real plan | The lead remembering where a changed height was used. | Change one assumption in a trial. Find every prelisted dependent and flag zero unrelated results. Stop if any dependent can pass acceptance on the old input. |
| 3. Use the command on three ordinary reviews | Handwritten recaps and repeated searches. Keep each worker’s freedom to inspect original evidence. | Compare reading volume, total tokens and missed constraints with comparable reviews. Continue only if median reading falls without more missed constraints or lost independent findings. Three tasks guide the next trial. |
| 4. Trial one connector only when needed | MCP replaces caller relaying of tool requests. A2A replaces manual handoff between independent managers. | Choose the recurring problem actually observed. Try three handoffs, including a retry. Require one filed result per job and fewer manual relays. Stop if the local command is equally convenient. |

## Running cost, limits and early warning signs

**KNOWN — The usual worker used 161,858 tokens and caught 8/12 scored points. The briefer plus worker used 388,448 and caught 10/12.** Roughly 714,000 paid for the whole experiment, including scoring. The cheaper worker also found two faults the other missed. The owner chose efficiency without token caps or checkpoints. [Experiment and owner’s decision](/home/user/animation/docs/ideas/project-management-idea_2026-12-11.md)

**BELIEVED — Per task, the lead writes a goal, boundary and check. The worker adds the claims actually used, new evidence and unchecked points to its ordinary result.** Code fills IDs, hashes, links and measured cost for zero model tokens. Reading the selected text and judging it still cost tokens. Savings should come from avoiding repeated searches through the map, log and plans. An assignment without a returned record stays open. Acceptance requires dependencies or an explicit “none.” That makes omission inspectable without demanding a form for every observation.

**BELIEVED — Keep the records, authority rules, citations and five calls general.** Film parts, character ratios, review verdict formats, model names and ledger paths belong in project settings or adapters. Defer chat rooms, a standing briefing agent, a dashboard and automatic team formation. Each adds work before establishing whether a fresh worker can act on the right evidence.

| Risk — **BELIEVED** | Earliest visible sign |
|---|---|
| Missing links give false confidence | A changed assumption surprises someone whose result was shown as current. |
| Filing becomes a chore | Workers repeatedly declare “none” while citing shared assumptions in prose. |
| The brief supplies the conclusion | Workers recall rulings but miss faults outside the selected passages. |
| Approval drifts beyond its scope | A sheet verdict settles a height, or survives replacement of the reviewed item. |
| Coordination costs erase the gain | Reading per task falls while total tokens or owner interruptions rise. |