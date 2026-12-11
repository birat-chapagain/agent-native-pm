# Brief for Astra: plan how it would be built (2026-12-11)

Read-only: write nothing. Do not run `codex` or any heavy command. Open nothing under ~/.codex. You may consult public documentation on the web for question 3; say what you opened. Your answer is your final message.

## From the owner, to you
He read your last answer (`research/astra_agent_platform_answer.md`) and agrees with it. His words: "i agree with astra that kind understanding i needed , platform was for human to metigate human limitations" and "tell it i like the way of thuinking it brought in how it was able to look beyond my words like platform and give real ideas that mattered". Keep doing that: answer what he needs, not only the words he used.

His request now: "tell it to plan how it will be build what difrrent parts and fucntionalites be". He also said: "a2a loks good to me".

This is a PLAN. Nothing is built until he has read it and said so. Earlier today he said "we dont want product right aywsa".

## What you already have
- `docs/ideas/project-management-idea_2026-12-11.md`: the whole thread, his words apart from the lead's, both of your earlier answers summarised, the test and its cost, his decisions (no token caps; agents are told to be efficient; he finds 714k tokens for a test expensive).
- Your own design: four records (task, claim, result, decision), five calls (read, file, challenge, settle, changes), fingerprints on cited passages, approval only through the owner's own answer.
- The project as it is: `CLAUDE.md` (working rules), `PROJECT.md` (the map), `tools/desk/` (cost ledger and small desk tools), `tools/review/` (the owner's review app: items, answers, publish and withdraw), `docs/` (parts, decisions, backlog), `NOTES.md` (running log). Node 24 and Python 3.14 are on the machine. No git and no version history: the owner ruled that out; do not propose it.

## The lead's view on A2A (judge it; correct it if it is out of date)
A2A is made for agents that run on their own as services and hand each other work. That fits a link between two managers (the lead and you). Our workers are short-lived and started by a caller, so they have no address to be reached at; for them, files and perhaps MCP fit better. A2A carries tasks and results; it does not carry claims, what depends on what, or who may approve. The lead has not verified that Claude Code or the Codex CLI speaks A2A itself.

## What we want
1. **The parts.** Name each part of the thing, what it does, and what it explicitly does not do. For each: is it plain code (no model, no tokens), an agent's job, or the owner's? Prefer code wherever a rule can be checked mechanically. Say what each part stores and in what form on disk, given there is no git.
2. **The functions.** For each of the five calls (or a better set, if planning shows the five are wrong): inputs, outputs, the checks it makes, what it refuses, and one worked example from this project (for instance: the owner settles Aoi's height; follow that through every part until the affected work is found and re-checked).
3. **Connections.** Where exactly would A2A sit, where MCP, where plain files and a command-line tool? Check the current public documentation for whether Claude Code and the Codex CLI can each (a) serve or call MCP tools, (b) speak A2A, (c) start sub-agents that inherit tool access. Mark what you verified today, with the page, apart from what you believe. Then give the owner a straight answer on his A2A leaning: where it is the right choice, where it is not, and what he would lose by starting with it.
4. **Order of building.** Stages, each one small, each ending in something that can be used and measured on this project. For each stage: what is built, what it replaces in how we work today, how we know it helped (a number), and what result would tell us to stop. Put first the stage that would have caught today's real failures (11 stale lines in 6 documents; a worker told nothing about a two-day-old ruling; an approval shown as pending).
5. **What it costs to run.** Per task: what extra a worker or the lead must write, and what reading it saves. Where filing records could become a chore that gets skipped, and how the design makes skipping visible or impossible. He is cost-sensitive: show where tokens are spent and where code spends none.
6. **Generality.** The owner is building for any project, not for this film ("any idea, not one film, not one character"). Which parts are general, and which would wrongly bake in this project's habits?
7. **What not to build**, at least not now, and why.
8. **Risks that would sink it**, each with the earliest sign we would see.

## Form of the answer
- Plain words, short sentences. 1,300 to 1,800 words. Tables where they compare things.
- Mark each claim KNOWN (name the evidence) or BELIEVED.
- Lead with the list of parts and the first stage. No praise, no summary of this brief.
