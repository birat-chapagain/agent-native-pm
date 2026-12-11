# Briefing test, 2026-12-11

**Question:** does a worker briefed by a temporary information agent do better than one briefed the lead's usual way, and at what cost?

**Setup:** one read-only review task (`task_card.md`). Twelve scoring points fixed before either worker started (`key.md`). Worker A got the lead's usual brief (`brief_A.md`). Worker B got a brief built by an information agent from the project files (`brief_B.md`). Same model for both. A fresh agent scored both blind as X and Y (`scoring.md`; `mapping.json` says which was which) and opened the files they cited.

| | A: usual brief | B: information agent's brief |
|---|---|---|
| Points caught, of 12 | 8 | 10 |
| Citations checked / true | 20 / 19 | 23 / 23 |
| Unsupported claims | 1 minor | 1 minor |
| An open owner decision turned into a fact | no | no |
| True findings beyond the key | 15 | 15 (different ones) |
| Words (limit 600) | 971 | 747 |
| Tokens | 161,858 | 194,821 (information agent) + 193,627 (worker) = 388,448 |

Scorer: 163,528 tokens. Whole test: 713,834 tokens.

**Reading:** B was ahead on things that changed in the last two days; its brief carried a list of them. A found two real faults B missed. B cost 2.4 times as much, and its brief already held much of the answer. As a by-product the information route found eleven out-of-date lines in six documents.

**Limits:** one task, one run each. The lead wrote both the key and brief A. The key covered under half of what the workers found true.

The files cited inside the answers live in the animation project where this was run, not in this repository.
