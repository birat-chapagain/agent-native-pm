**BELIEVED** The strongest part of the owner’s idea is that someone should be responsible for what reaches each worker. The weakest part is assuming that responsibility needs a department of agents. A layout worker can do its job well, record Aoi’s height accurately as an assumption, and still have the next worker treat it as approved. The missing question is *who needs to hear if this turns out to be wrong?* I would make that part of every handoff before adding a permanent role.

**KNOWN** This project already has a case worth designing around. The map gives Aoi a working height of 1.60 m and leaves the decision with the owner. It also says eight review items are waiting in one section and none are waiting in a later, dated section. A worker can quote the right file and still give the wrong answer. The date, the scope of the claim, and who can settle it all matter. [Project map](/home/user/animation/PROJECT.md)

### What earlier systems learned

**KNOWN** Two established practices cover parts of the idea. In a *blackboard system*, specialists work from shared findings. Its designers still needed a way to decide which change deserved whose attention next. In *information hiding*, Parnas showed how dividing a program by processing step could scatter one design decision across several modules. Applied here, the eight production stages tell you where to look. They do not by themselves tell you where work can safely split. [Blackboard control architecture](https://www.sciencedirect.com/science/article/pii/0004370285900633) · [Parnas on decomposition](https://www.cs.lafayette.edu/~gexia/cs301/resources/parnas.html)

### Where the lead’s reading falls short

**BELIEVED** “Every handoff loses detail” points at the wrong cost. A worker can pass the exact sheet it used. What the receiver can miss is *why that sheet was chosen*. Also, four agents need not produce four independent looks. Give them the same mistaken premise and their agreement may make it harder to spot. An extra agent can improve the quality of a decision when it brings evidence the first agent never saw. Counting agents or adding up their context windows tells you little about that gain.

**BELIEVED** The lead’s one-question limit is too strict. The owner described hours of talk without progress. That argues for a stopping condition. It leaves room for a second exchange when the first reveals that two workers understood the question differently. Likewise, “starts blank” misses a useful distinction. A fresh worker brings learned assumptions. What you control is which project evidence and prior conclusions it sees.

### A capability peculiar to agents

**BELIEVED** Use the ability to give the same reasoner two different pasts. For a stills review, give one fresh copy the picture and ask what first catches its eye. Give another copy the same picture plus the intended focus. Collect both answers before either sees the other’s. If only the informed copy sees the intended action, the brief may be supplying meaning the picture fails to carry. A human reviewer cannot unread the brief and look again for the first time. The project already uses blind readers. The further step is varying exactly one piece of context to learn what it changes. [Project map](/home/user/animation/PROJECT.md)

### How the information department would work

**BELIEVED** Keep the facts in the existing part files. For each finding that crosses a part boundary, keep one short entry beside its source. Record the claim, its evidence, its existing strength label, who can settle it, and which current task relies on it. The department can be one temporary agent with permission to assemble a brief. Workers can open the cited sheet, rule, or decision themselves. Nobody should queue for an agent to paraphrase a file they can read.

**BELIEVED** Build the starting brief around the worker’s next decision. Give it the goal, the acceptance check, binding owner instructions, and any open assumption that could change its answer. Start with one screen plus precise source pointers. That is a trial budget. Expand it when the worker can name a decision it cannot make from what it has. Push a correction to workers relying on the changed claim. Let workers pull everything else.

**BELIEVED** A typical exchange would be, “Can I reject this plan because Aoi is the wrong height?” The reply would be, “Her plan uses 1.60 m. The owner still has that open. Report any mismatch against the working plan and leave final height open.” Attach the project map’s *Open decisions* section. At close, the worker names what its result depends on. The lead checks one consequential claim against its source and asks what omitted fact would reverse the result. That checks both the messenger’s accuracy and its selection.

### When to talk and when to split

**BELIEVED** Allow direct exchange when two claims would lead to different actions and each side can identify evidence that might settle the difference. Keep the exchange open while a turn adds a source, a counterexample, or a cheaper decisive check. End it when the check settles the issue or a turn adds none of those. Record any surviving disagreement. The lead can choose the next technical check. A question of taste or approval goes to the owner.

**BELIEVED** Before splitting, finish this sentence for each piece: “It can start from ___, return ___, and I can check that result by ___.” Then ask what happens if the other worker changes its mind halfway through. If that forces both to redo the work, keep one worker until the shared choice is settled. Even then, a second worker may be worthwhile as a blind critic of the finished result.

### One cheap experiment

**BELIEVED** Use the next read-only review of Aoi’s stage-four plan. Ask two fresh workers of the same model and budget for the same deliverable, a list of what can be checked now and what still needs the owner. Brief one the usual way. Have a single temporary information agent brief the other from the same files. Give both equal source access. Before either starts, set the scoring facts from the sources, including the status of Aoi’s height. Have the lead score anonymous answers for missed constraints and unsupported claims. Count all briefing, worker, and correction tokens, including the information agent’s. No image run or new tooling is needed.

**BELIEVED** Fewer material errors at equal or lower total cost would justify another trial. Equal accuracy at higher cost counts against a separate department on this task. So does turning an open owner decision into a settled fact, however polished or cheap the answer.