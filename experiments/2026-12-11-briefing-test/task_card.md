## The task (identical for both workers)
Review Aoi's body plan, `characters/aoi/plan.json`, as it stands today (2026-12-11). Deliver two lists:
1. **Can be checked now, without the owner**: each item says what, how, and which file it rests on.
2. **Still needs the owner**: each item says what, why it is his, and which file it rests on.
Add a short third list, **Known faults and limits**, for anything a later worker relying on this plan must know.

## Limits (identical for both workers)
- Read-only. Use only file reading and text search. Run no programs, no tests, no Codex, no image runs, no network. Write no files.
- Project root: /home/user/animation. You may read any project file. Do not open `~/.codex` and do not open anything under `/tmp`.
- Every item cites the file (and line or field) it rests on. If you cannot find support for something, say "not found", do not guess.
- At most 600 words. Plain words. Your final message is the deliverable: the three lists, nothing else.
