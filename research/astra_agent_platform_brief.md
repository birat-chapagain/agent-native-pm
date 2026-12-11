# Brief for Astra: the shared place agents work through (design discussion, 2026-12-11)

You are a peer reviewer and thinking partner. Read-only: write nothing. Do not run `codex` or any heavy command. Open nothing under ~/.codex. Your answer is your final message.

## Where we are
You answered an earlier brief today on the owner's idea of project management designed for AI agents (`research/astra_agent_pm_answer.md`). Since then we ran your experiment and the owner took two decisions. Read, in this order:
1. `docs/ideas/project-management-idea_2026-12-11.md`: the whole thread. The owner's words are quoted and kept apart from the lead's. It now also holds a proposed structure (four roles, five kinds of message), the test result, his decision on cost, and his newest request at the end.
2. `out/experiments/agent_pm_1/scoring.md` and `brief_B.md`: the scored test and the brief the information agent wrote.
You do not need other files, but you may open project files to check a claim. Do not read logs whole.

Short version of the test: a worker briefed by a temporary information agent caught 10 of 12 fixed points against 8 for a worker briefed the lead's usual way, at 2.4 times the tokens (388k against 162k). The gain was the list "what changed lately and what leans on it". As a by-product the information route found 11 out-of-date lines in 6 project documents. The owner then decided: no token caps; agents are told to be efficient. He finds the cost high.

## His new request, in his words
"i think we need to design a platorm like colaborative platorm type thing where ifpormatom can we passed , like how slack and otehr softawer work for humans what will that look like for us ... we dont want product right aywsa ... ask how will it conncet to all agents and communication protocals or something that ai can use ... i am taliing metaophose ok make it clear the prodcut might do diffrent job for ai than human they operate diffrently"

Read that carefully: Slack is a METAPHOR. He is not asking for chat for agents. He is asking what the equivalent shared place is for agents, given that agents work differently from people, and it may do a different job altogether. This is a design discussion. Nothing is to be built now.

## Who the "agents" are here (the real mix it must serve)
- A lead agent (Claude, in Claude Code) that starts sub-agents (Claude models of different sizes), each with its own fresh context, which end after one task.
- You (GPT, through the Codex CLI), so far read-only as reviewer; the owner notes you could also manage agents of your own.
- An image model reached only through a relay, which cannot be instructed, only given pictures and a short prompt.
- The owner: one person, who approves; nobody else does. His attention is the scarcest resource. He must never be flooded.
- Memory today: plain files in the project (a map, part documents, decisions, backlog, a running log), kept by the lead. No git.

## What we want from you
1. **The job.** What job does this shared place do for agents that differs from what a chat tool does for people? Name the human features that are useless or harmful for agents and say why. Name what agents need that no human tool offers.
2. **The units.** If not messages and channels, what are the things it holds? For each: its required fields. Take into account what we learned: claims need evidence, a strength, who can settle them, and what relies on them; files go stale; reading is where tokens go; approvals belong to one person.
3. **The verbs: the protocol.** The small set of operations an agent can perform against it, written as calls with their inputs and outputs. Which are pulls, which are pushes, and what decides who gets a push. How a dispute opens and what closes it. How a result is accepted. Keep it small enough to hold in a brief.
4. **Connecting every kind of agent.** How would Claude sub-agents, Codex agents, an image relay and a human each connect to the same place? Which existing standards or mechanisms could it ride on instead of something new (for example the Model Context Protocol, agent-to-agent protocols, a command-line tool, plain files, a local HTTP service)? Say what you KNOW each can do and what you only believe; our own knowledge of these may be out of date. What is the lowest common denominator that works for all four today?
5. **Cost.** How does the design make each worker read LESS, not more? Where would it add cost, and is that cost paid once or on every task?
6. **How it fails.** At least: the place becoming a bottleneck or a single point of failure; text written by one agent being obeyed as an instruction by another; loops and chatter; a claim by an agent being taken as the owner's approval; stale content looking current; two model families trusting each other too much or too little. For each, the guard.
7. **The smallest thing worth trying** on this project with what exists (files, a small command-line tool, the lead and its sub-agents), and what to measure. One step, not a roadmap.
8. **Is the frame wrong?** If "a platform" is the wrong way to think about this, say what the right frame is.

## Form of the answer
- Plain words, short sentences. 1,100 to 1,500 words.
- Mark each claim KNOWN (evidence or established practice you can name) or BELIEVED (your judgment).
- Lead with the answer to question 1 and question 8. No praise, no summary of this brief.
