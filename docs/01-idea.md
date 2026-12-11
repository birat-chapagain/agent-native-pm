# The idea

Thought up by the owner on 2026-12-11, talked through with a lead agent (Claude) and a peer reviewer from another model family (GPT, called Astra here). His exact words are in `thread-2026-12-11.md`.

## His points
1. A huge project needs many layers of thinking and more context than one model holds.
2. Bigger models and longer context windows (vertical scaling) helped, were not enough, and are not in his hands.
3. More agents (horizontal scaling) is in his hands.
4. Each agent needs deep context on its own part of the project, not on all of it.
5. We keep copying how human teams work. Management and communication should be designed for agents. The thing to design is what goes into each agent's context and how agents communicate.
6. Agents must not chat freely. His experience: they thank each other and propose improvements for hours with no progress.
7. Communication still matters; it should be a job of its own, feeding the agents that each hold a part.
8. More agents is not right for every task. On some big tasks extra agents make the result worse.
9. A second manager from another model family can run agents of its own.
10. Cost matters. No token caps; agents are told to be efficient.
11. "Platform was for human to mitigate human limitations": the agents' equivalent may do a different job.

## What adding agents does and does not do
It adds work done at once, total context held, and looks from minds that have not seen each other's reasoning. It does not make any single thought better. Agents given the same wrong starting point are not independent: they agree with each other.

## How agents differ from people (why human tools do not fit)
| | A person | An agent |
|---|---|---|
| Memory | Carries it from day to day | Has only what is in its context; brings learned habits, not project facts |
| Handing over | Explains, and the reasons get lost | Can be given the exact file; what gets lost is WHY it was chosen |
| Adding one | Slow | Seconds; can be started for one question and discarded |
| Reading | Slow, so gets summaries | Fast, but every token is paid for again on each step |
| Seeing fresh | Cannot unread a brief | Two copies can be given two different pasts and compared |

## When more agents hurt
- One design where every choice depends on the others.
- Work that needs one taste or one voice.
- A hunt where each step depends on what the last one found.
- Work where understanding is the hard part and the doing is small.
- Many hands on one file or one scarce resource.
- A goal that is not clear yet.

**Split test, before every task.** For each piece, finish: "It can start from ___, return ___, and I can check that result by ___." Then ask: if the other worker changes its mind halfway, must both redo their work? If yes, keep one worker until the shared choice is settled.

## What one test showed (2026-12-11)
Same review task, two fresh workers, scored blind against twelve points fixed beforehand.
| | Usual brief from the lead | Brief built by a temporary information agent |
|---|---|---|
| Points caught | 8 of 12 | 10 of 12 |
| Tokens | 162k | 388k |
- The gain came from one thing: a list of what changed lately and what leans on it.
- The cheaper worker still found two real faults the other missed.
- By-product: eleven out-of-date lines in six documents were found. The files are the real memory, and nobody owned keeping them true.
- One task, one run each. Details in `experiments/2026-12-11-briefing-test/`.
