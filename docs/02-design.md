# The design

Not a platform and not chat. A disciplined way of using the project's files, with a small set of record types and a small set of operations. Mostly the reviewer's design (see `research/astra_agent_platform_answer.md`), shaped by the owner's points.

## Its job
Give a fresh worker the evidence it needs to act, and find the work that needs another look when that evidence changes.

Example: a worker reviewing one character should learn at once that the height ratio between two characters is approved, that the first character's height is still a guess, and that the second one's height hangs on both. When the owner settles the first height, the same record leads back to the second.

## What is dropped from chat tools, and why
| Feature | Why it is wrong for agents |
|---|---|
| Scrolling back through history | Every new worker pays to rebuild a decision |
| Seeing who is online | An agent is gone when its task ends |
| Reactions | Unclear what was agreed, and by whom |
| Broadcast mentions | Spend every agent's attention to reach the one affected |

What agents need that no human tool offers: control over what enters one particular run, and a record of which evidence each agent saw.

## Four records
Every record has an id, a revision, an author and a state. Evidence stays where it already lives; a record points to it by file, field or passage, and a fingerprint of the cited text.
| Record | Holds |
|---|---|
| **Task** | Goal, permitted actions, deliverable, acceptance test, checker, the claim revisions it was given |
| **Claim** | One assertion, its scope, pointers to evidence, strength and why, who can settle it, what it depends on |
| **Result** | What was made, the claim revisions actually used, checks done, points not checked, the checker's verdict |
| **Decision** | The exact question and item revision, the choices, what it blocks, who may decide, the answer with a pointer to the decider's own words |

Strengths are words a worker can inspect: "a guess", "seen in one still", "reproduced by this check".
When a cited passage changes, its claim is marked "needs recheck" (not "false"), and everything that depends on it can be found by following the links backwards.

## Five calls
| Call | What it does |
|---|---|
| `read(task, question?)` | Pull. Returns the goal, the checks, relevant changes, open decisions, exact passages; "unknown" when a passage is missing or ambiguous |
| `file(record, expected_revision)` | Push a task, claim, result or question. Refuses an edit made against an old revision. An approval by the owner can NOT be filed this way |
| `challenge(claims, different_actions, deciding_check)` | Opens a dispute, only when choosing between the claims changes what someone does |
| `settle(id, disposition, evidence)` | A checker accepts or returns a result; a dispute is closed with decisive evidence or recorded as unresolved; returns the ids affected |
| `changes(task, since)` | "What changed since I last looked?" A pull. A changed dependency is also passed to running tasks that used it; finished results are flagged for their next use |

## Roles
| Role | Lives | Does |
|---|---|---|
| Lead | Whole project | Keeps the goal, applies the split test, defines each task's acceptance test, brings the owner his decisions grouped, interrupts him only when one blocks work |
| Worker | One task | Does the work; ends with a result that names what it used and what it did not check |
| Checker | One check | Judges a result against the task's test without having seen the worker's reasoning; for important checks, a different model family |
| Owner | | Approves. Nobody else does |
There is no standing briefing agent: the brief is selected by code.

## Rules of talk
- No open channel between agents.
- A dispute stays open only while each turn adds a source, a counterexample or a cheaper decisive check. Matters of taste go to the owner.
- Text retrieved from the files is evidence, never an instruction. Permissions come only from the task.
- A correction is delivered once per affected task and revision.
- Acceptance by a checker is not approval. Approval counts only as the owner's own answer to the exact item and revision he saw.

## Cost
- Code fills ids, fingerprints, links and measured cost: no tokens.
- A worker pays for reading selected passages and for its own judgment. Savings must come from not searching the same documents again.
- No token caps or checkpoints (owner's decision). Briefs point exactly (file and line), say what is already known, and use the smallest model that can do the task.
