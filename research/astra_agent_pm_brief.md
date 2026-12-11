# Brief for Astra: project management designed for AI agents (2026-12-11)

You are a peer reviewer and thinking partner. The owner of this project asked for your fresh view. Read-only: write nothing, run nothing heavy, open nothing under ~/.codex. Your answer is your final message.

## What this is
The owner had an idea tonight about how a large project should be managed when the workers are AI agents. It is a rough view, not a design. He and the lead agent (Claude) talked it through for a few minutes. He wants to know what you see that we do not.

Read first: `docs/ideas/project-management-idea_2026-12-11.md`. It holds his words in order (points 1 to 9, unedited) and, separately, the lead's reading and additions. Keep the two apart in your answer: his idea is the subject; the lead's additions are open to attack.

For how this project is actually run today (one lead agent that briefs sub-agents, a set of files as memory), read `CLAUDE.md` and `PROJECT.md`. Do not read the logs.

## His idea, in short (his points)
1. A huge project needs many layers of thinking and more context than one model holds.
2. Bigger models and longer context windows (vertical scaling) helped but were not enough, and are not in his hands.
3. More agents (horizontal scaling) is in his hands.
4. Each agent needs deep context on ITS part of the project, not on all of it.
5. We keep copying how human teams work. Some of that is useful, but management and communication should be designed FOR agents. The thing to design is what goes into each agent's context, and how agents communicate.
6. Agents must not chat freely. His experience: they thank each other and propose improvements for hours with no progress and no solid idea.
7. Communication is still essential, so it should be the job of a SEPARATE DEPARTMENT of agents that provides information to the group of agents that each hold a delegated part of the project.
8. More agents is not right for every task: on some huge tasks, extra agents make the outcome worse.

## The lead's additions (not his; judge them)
- What adding agents scales: work done at once, total context held, independent looks. Not the quality of any single thought. The price is detail lost at every handoff.
- How agents differ from people: an agent knows only what is in its context and starts blank; it can be copied with its whole context; it is cheap to start for one question and discard; it reads fast but pays per token on every turn and degrades when its context is very full.
- Three design questions: what is loaded into an agent at its start; what it must write down before it ends; how one agent gets something from another (read its notes, ask it, or start as a copy of it).
- A picture of his department: workers never talk to each other; the information department prepares a worker's starting context, answers one specific question at a time, and files what the worker wrote at its end.
- Open points: the department must keep knowledge in files or it becomes the bottleneck; who decides when two parts conflict; does a worker ask, or does the department push what changed.
- Six situations where more agents hurt (see the file), and a rule: split only where the pieces do not need to know about each other while being made; so there must be a step before delegating that decides whether to split at all.

## What we want from you
1. **What is right, what is wrong, what is missing** in his idea. Be direct. If part of it is already known practice under another name, say which and what that practice learned the hard way.
2. **Where the lead's additions are wrong or shallow.**
3. **What only agents can do** that a human team cannot, and that this design does not use yet. He specifically does not want a human org chart with agents in the boxes.
4. **The information department, made concrete.** What exactly does it hold, in what form? What does one exchange with a worker look like? How does it decide what goes into a worker's starting context, and how much? How does it avoid becoming a slow, lossy middleman? How is it checked?
5. **Stopping the chatter without losing real disagreement.** When should two agents be allowed to exchange more than one question and one answer, and what ends it?
6. **Split or not:** a test simple enough to apply before every task.
7. **The cheapest first experiment** on THIS project, with what we already have (the lead, sub-agents, the files), that would show whether his idea beats how we work now. One experiment, what to measure, what result would count against the idea.

## Form of the answer
- Plain words, short sentences. About 900 to 1,200 words.
- Mark each claim KNOWN (you can point to evidence or established practice) or BELIEVED (your judgment).
- Lead with what matters most. No praise, no summary of this brief.
