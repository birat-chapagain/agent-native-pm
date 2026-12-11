**1. Can be checked now, without the owner**
1. Same file as r19: compare the first 16 hex of plan.json's sha256 with `a87d1dec7b5516f1` (proof_runs.jsonl, last line; tools/layout/lib/proof.py line 959 computes it that way). The file time (2026-12-10 21:11:34 +0545) matches r19. Nothing has edited the file since.
2. The source is the approved sheet: compare the sha256 of refs/aoi_sheet2.png with record.json line 1151.
3. Run a traced-only proof and the empty-scene check (TRACING.md line 244) with today's code. r19 and the last empty-scene check (stage4/aoi/LOG.md line 77) ran before the 2026-12-11 code change (SPEC.md line 373). View from below (TRACING line 243): not found. From above: only at 0,1,0.05, because 0,1,0 crashed (LOG lines 50, 76).
4. The r19 warnings:
   - Side view: tail A shows where the picture is dark (r19/proof.md line 162), but plan line 3983 says that view shows no tail.
   - Back view: the neck colour is wrong (line 266).
   - Weak seams (lines 163, 267).
   - Side view: eye_r shows but has no `seen_at` (line 256). Look at sheet px 833,101.
5. A blind reader on the 40 numbered joins (SPEC line 274; TRACING line 260): not found.
6. SPEC 25 on a turned Aoi affects the eye marks (plan lines 3729-3765), the side pieces (2944-2973) and braid_red (3614-3625). It also affects `up` places your list leaves out: the hair (2918) and both hands (3006, 3038). Re-project any guide of a posed Aoi made before 2026-12-11 and compare.

**2. Still needs the owner**
1. Her height, 1.60 m (plan lines 4 and 3883). It was never asked. It appears only in the context text of kit-aoi-first-drawing (review/items line 7) and is not among the waiting items (PROJECT.md line 59). TRACING line 32 says to stop and ask. Every metre, every `m_per_px` (3807, 3830, 3853, 3878) and Tetsu's 2.00 m depend on it. Correction: the owner's approval of the 1.25 ratio is in cast.json lines 41-43; lines 6-12 hold an older "doubt".
2. The plan itself: `approved` is null (3785-3788), and SPEC line 274 says the plan goes to him before that field is filled. He saw only the r12 overlay (review item line 19). The item asked about picture 4. He chose d4 and wrote nothing. His chat words "the new aoi pictures looks soo good" (docs/log/NOTES_2026-12-10_to_12-11.md line 213) are about drawings made from an earlier plan (line 179).
3. All 25 guesses and 12 unresolved places (`settled_by` null; r19/proof.md line 13). This covers the hidden structure (3-layout.md line 52, BELIEVED) and which sheet view is right where the views disagree (plan 3896-3930).
4. Hands, fists and faces as blobs (plan 3943) wait on his unanswered "pillars" question (DECISIONS.md line 75).
5. A new full proof needs a fresh held-back picture (SPEC line 282). It must be a picture he has approved (TRACING line 31), which means an image run.
6. The thresholds rest on a synthetic sheet only (SPEC line 269). They stay a note until they agree with a verdict of his (RULES.md 12). The lead's promised review of them: not found.

**3. Known faults and limits**
- No full proof of today's file. The last full run is r12; r13-r19 were traced-only (proof_runs.jsonl). The held-back view is spent (LOG line 53).
- Passing the proof does not mean the plan is right. It cannot see joins inside other parts, a round part turned round, or depth along a view's own direction (TRACING lines 255-260).
- The head is one egg. The held-back view puts her face 12-15 px further forward (plan 3978). The eye marks come from the front view only (4003).
- The sleeves are not joined to the jacket, and the gap at the armhole when the arm swings is not measured (old log line 171). With her arm straight, her shoulder bar comes 0.5 cm through the left sleeve root, and it was left as is (NOTES.md line 10).
- The wraps start 1-2 cm too high. The hand blob is all wrap colour, though her fingers are bare (plan 3973).
- The sheet's views disagree by 1-2 cm in places; the plan averages them.
- Out of date (the newer files win): DECISIONS line 34; BACKLOG lines 24, 92-93, and 36 (its "passes the proof" is about an earlier version); 2-cast-and-world.md lines 3, 23-24, 88, 99; 7-owner-review.md lines 69-70; PROJECT.md line 19; 3-layout.md line 14. Newer: record.json lines 1161-1165 and 1208-1212; the answer files (`verdict: approve`); notes.md lines 33-34; 3-layout.md line 3; NOTES.md line 8.