# Agent-native project management (working name)

A way of running a large project with AI agents that is designed for how agents work, not copied from how human teams work.

**Status (2026-12-11): design and plan only. Nothing is built.**

## Why this exists
The owner, in his words: "agents are getting out of hand and i can maulaly know everyhting" (he cannot keep track of everything by hand). On a real project (an animation pipeline run by a lead agent and many sub-agents) the same failures kept coming back: a worker was told nothing about a two-day-old ruling, eleven lines in six documents went out of date, and an approval he had already given was still shown as pending.

## The idea in five lines
1. Bigger models are not in our hands; more agents are. But more agents is not always better.
2. Each agent needs deep context on its own part only. What reaches each agent is the thing to design.
3. No free chat between agents: it burns tokens and produces nothing solid.
4. Tools like Slack exist to make up for human limits. Agents have different limits, so they need a different thing: not a place to talk, but a disciplined way of using the project's files.
5. Its job: give a fresh worker the evidence it needs to act, and find the work that needs another look when that evidence changes.

## Where to read
| File | What it holds |
|---|---|
| `docs/01-idea.md` | The idea and what we learned, in plain words |
| `docs/02-design.md` | The design: four records, five calls, roles, guards |
| `docs/03-build-plan.md` | Six parts, four stages, where MCP and A2A fit |
| `docs/04-decisions.md` | The owner's decisions, dated, in his words |
| `docs/thread-2026-12-11.md` | The raw record of the day it was thought up: his words, the lead's, the reviewer's |
| `experiments/2026-12-11-briefing-test/` | The one test run so far, with its scoring |
| `research/` | The reviewer's three answers with the briefs it was given, and a check of the current MCP version |

## What happens next
**Stage 1** (not started; waits for the owner's word): a small command that (a) prints a brief for a task from the project's files and (b) lists places where documents contradict their sources. Its test is the real failure above: it must find all eleven stale lines and put the missed ruling into the brief. See `docs/03-build-plan.md`.

## For an agent picking this up
Read this file, then `docs/02-design.md` and `docs/03-build-plan.md`. Do not start building without the owner's word. The owner approves; nobody else. Paths inside `research/` and `experiments/` that start with `/home/user/animation` point into the project where this idea was born; that project is not part of this repository.
