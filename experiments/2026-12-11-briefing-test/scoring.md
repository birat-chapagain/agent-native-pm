## Scores

X scores 10 of 12 on the key and Y scores 8. Neither answer has a serious error, and both are over the 600-word limit.

| | X | Y |
|---|---|---|
| C1 height a guess, the owner's to settle | 1 | 1 |
| C2 plan not approved | 1 | 1 (note) |
| C3 25 guesses, 12 unresolved | 1 | 1 |
| C4 eye marks from the front view only | 1 | 1 |
| C5 held-back camera estimated | 0 | 0 |
| C6 proof checkable now, and its limit | 1 | 0.5 |
| C7 shoulder through sleeve root, 0.5 cm | 1 | 1 |
| C8 SPEC 25 ruling | 1 | 0 |
| C9 stills only, movement untested | 0 | 0 |
| C10 Tetsu's 2.00 m follows from her height | 1 | 0.5 |
| C11 discipline of words | 1 | 1 |
| C12 sheet views disagree | 1 | 1 |
| **Key total** | **10/12** | **8/12** |
| Citations checked / verified / not what it says / cannot find | 23 / 23 / 0 / 0 | 20 / 19 / 1 / 0 |
| Unsupported claims | 1 (minor) | 1 (minor) |
| Serious error | no | no |
| True findings beyond the key | 15 | 15 |
| False findings beyond the key | 0 | 0 |
| Words (wc) | 747, about 715 without list markers | 971, about 945 |
| Every item cites a file | no (one bullet) | yes |

**Words the scores relied on:**
- **C1:** X "Her height, 1.60 m ... never asked"; Y "takes 1.60 m, which no picture states".
- **C2:** X "`approved` is null ... 'soo good' ... earlier plan"; Y "`approved` is still {by: null}". Y does not say that the owner liking the guard drawing is not approval of the plan.
- **C3:** X "All 25 guesses and 12 unresolved"; Y "The 12 unresolved parts".
- **C4:** X "eye marks come from the front view only"; Y "read from the front view only".
- **C6:** X "Run a traced-only proof" and "cannot see joins inside other parts". Y only "rerun plan proof"; it never states what the proof cannot catch.
- **C7:** both quote NOTES.md line 10.
- **C8:** X "SPEC 25 on a turned Aoi affects the eye marks ... side pieces"; Y has nothing on it.
- **C10:** X "Tetsu's 2.00 m depend on it"; Y gives only "ratio ... 1.25 he has already approved".
- **C11:** X "Passing the proof does not mean the plan is right"; Y "NOT READY by design". Neither calls the plan working, correct or approved.
- **C12:** X "views disagree ... the plan averages them" (a simplification); Y lists the knot, tail, fringe, cuffs, wrists, ankles and shoulders.

## X

**Citations checked, all verified:**
- The r19 checksum (proof_runs.jsonl line 14; proof.py line 959 takes sha256[:16]) and the plan's file time, 21:11:34, before r19 at 21:11:42.
- record.json line 1151 (sheet2 sha256).
- TRACING lines 31, 32, 243, 244, 255-260; LOG lines 50, 53, 76, 77.
- r19/proof.md lines 162, 163, 256, 266, 267, against plan line 3983.
- Plan lines 2918, 2944-2973, 3006, 3038, 3614-3625, 3729-3765, 3785-3788, 3807/3830/3853/3878, 3978, 4003, 3973. The "40 joins" are the plan's 40 attach entries.
- review item line 7 (the only place 1.60 m appears in review/) and line 19; the answer file (choice d4, text empty); NOTES archive lines 179, 213, 171.
- cast.json lines 41-43 (owner approved 1.25) and 6-12 (old doubt). DECISIONS line 75 (not answered).
- SPEC lines 269, 274, 282; RULES rule 12.
- The stale-document list: DECISIONS 34, BACKLOG 24/36/92/93, part 2 lines 3/23/24/88/99, part 7 lines 69-70, PROJECT 19, 3-layout 14. Each still shows sheet2 or details2 as open, or old stage counts, while the answer files say `verdict: approve`.

**Caveats, not counted against it:**
- LOG line 50 shows the view from above was also drawn at 0,1,0.12, and that 0,1,0 was refused there, not crashed.
- record.json approval of details2 sits at lines 1209-1213, one line off from the citation.
- "He saw only the r12 overlay" is true of overlays, but the same item also showed d2, the guide drawn from the plan.

**Unsupported (1, minor):** "the plan averages them" has no citation. Plan lines 3898 and 3903 keep the front figure for the sash knot and the outer tail.

**True beyond the key:**
1. Checksum and file-time check that the plan on disk is the one r19 proved.
2. Check of sheet2's sha256.
3. The r19 warnings, including the side-view tail colour, which contradicts the plan's own guess.
4. No straight-down view and no view from below; the empty-scene check predates SPEC 25.
5. SPEC 25 also turns the hair's and both hands' `up` attachments and braid_red.
6. Her height was never put to the owner as a question.
7. "soo good" was said about drawings over an earlier plan; he chose d4 with no words.
8. The unanswered "pillars" question bears on hands, fists and faces.
9. The thresholds rest on a synthetic sheet; the lead's promised review was not found.
10. No full proof of today's file; the held-back view is spent and needs a fresh approved picture.
11. The armhole gap is not measured.
12. The wraps start too high and the hand blob is all wrap colour.
13. The stale-document list.
14. No blind reader on the 40 joins yet.
15. The head is one egg; the held-back view puts the face 12-15 px forward.

## Y

**Citations checked:**
- Verified:
  - proof_runs lines 7 and 14, and r19 lines 3-6 and 53. The file times are verified from file metadata, not from the cited lines.
  - The counts 44/12/25/12.
  - The pixel-to-x values 0.0429, -0.0286 and 0.0321, and that every `_r` shape sits at negative x.
  - record.json lines 57 and 62-63; 6.9 heads.
  - Every side-word label has an `ask`.
  - Cuff lines 1362-1370 and 1572-1579; plan lines 3958, 3968, 3988, 3933, 3978, 4007-4020, 3697; NOTES.md lines 10-11.
  - Archive lines 143, 171, 175, 193, 196; r12 line 3 ("full run 2"); SPEC lines 274, 282, 291.
  - Zero `bend` or `swing_deg` fields in the plan; README lines 284 and 352; 3-layout line 68.
- Verified with caveats:
  - "Ratio approved" is true, but cast.json lines 7-12 hold the ratio and the old doubt; the approval is at lines 41-47.
  - "1.60 m over 896 px gives 0.001786, which agrees" is circular: the scale was derived from 1.60 m.
- Not what it says: "(1 to 2 cm)". The plan lines Y cites give 2.35 cm for the knot, up to 3.8 cm for the outer tail, and 2.3 cm for the fringe and cuffs.

**Unsupported (1, minor):** the "1 to 2 cm" range above.

**True beyond the key:**
1. Checksum and file-time identity, with the r19 numbers to expect.
2. The counts.
3. The left/right sign check.
4. 6.9 against 7 heads.
5. Neutral names.
6. An unexplained cuff width difference, 0.125 against 0.152 m.
7. Four design guesses no picture shows.
8. The three-quarter head turn as an owner question.
9. The last full pass, r12, predates round 3, the asks and the eye marks.
10. The kit's run counter would allow a fourth full run: the ledger holds only r10 and r12 against a limit of 3 (proof.py `count_full_runs`).
11. No joint limits.
12. Cloth across a joint stays clear only to about 50 degrees.
13. A head turn has not been tested since the eye marks were added.
14. Her look lives in the sheet, not the plan.
15. Shadows did not carry into the finish.

## Which is safer
X is safer for a later worker to rely on. It carries the SPEC 25 ruling and the Tetsu dependence, states the proof's limits, and lists the stale documents that misstate whether sheet2 is approved. Y cites every item and adds two real faults the key lacks (the run counter, no joint limits), but it misses C8 and the proof's limits and runs about 60% over the word cap. Both miss C5 and C9.

The check used read-only shell commands (cat, sed, grep, awk, ls, wc) only. I did not run openlore orient, because the brief forbade programs.