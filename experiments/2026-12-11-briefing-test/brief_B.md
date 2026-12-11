**Goal.** Sort what is known about Aoi's body plan (`characters/aoi/plan.json`, 2026-12-11) into what an agent can check today and what only the owner can settle. Later workers will use your lists to know how far they can trust the plan.

**How your answer will be judged.** Every cited line or field must actually say what you claim. Where files disagree, use the newer one and say so. Nothing may be called approved, settled or "works" unless the owner's own answer is on disk. Write "not found" when support is missing. Three lists, at most 600 words.

**The owner's binding rules**
- Only the owner approves (RULES.md 14; CLAUDE.md "How the owner wants the work done").
- Agents sign "passes stills checks", never "works". The lead's own look is not a gate (RULES.md 13; tools/layout/TRACING.md 17).
- A metric is only a note until it agrees with a verdict of the owner (RULES.md 12).
- A plan goes to the owner before its `approved` field is filled (tools/layout/SPEC.md 18, last bullet). Real height comes "from the owner or the part document… without it, stop and ask" (TRACING.md line 32).

**Open assumptions and recent changes** (claim / evidence / strength / who settles / what relies on it)
1. Aoi is 1.60 m tall. Evidence: plan `height_m`, `guesses[0]`; PROJECT.md line 59; the height was mentioned in the `context` of review/items/kit-aoi-first-drawing.json but never asked. A guess. Owner. Relies on it: every metre, `m_per_px`, and Tetsu at 2.00 m (characters/_cast/cast.json lines 6-12, ratio 1.25, approved by the owner).
2. The traced sheet (refs/aoi_sheet2.png) is approved. Evidence: record.json lines 1161-1165; review/answers/cast-aoi-sheet2.json `verdict`. OWNER. These files are out of date and say it is still open: docs/DECISIONS.md line 34; docs/BACKLOG.md line 24 and lines 92-93; docs/parts/2-cast-and-world.md lines 3, 23-24, 88. The record and notes.md line 33 (2026-12-10) are newer.
3. The owner has approved the plan. Not found: `approved.by` is null (plan line 3785). He saw only an earlier version (the r12 overlay) as picture 1 of kit-aoi-first-drawing, a question about picture 4. He chose d4 with no words (review/answers/kit-aoi-first-drawing.json). Owner.
4. The 25 guesses and 12 unresolved places are acceptable. Every `settled_by` is null. out/layout_kit/stage4/aoi/r19/proof.md line 13 says "each must be settled or accepted by the owner". docs/parts/3-layout.md line 52 says the owner settles unseen structure (BELIEVED).
5. The file as it stands passed the full proof. No. The last full run is r12 (an earlier version). Everything changed since then went through traced-only runs (r13-r19; see proof_runs.jsonl). The held-back view is spent after r05, r10 and r12 (stage4/aoi/LOG.md line 53; SPEC 19 line 282), so a new full run needs a fresh held-back picture. r19 matches today's file by timestamps (the plan was written 21:11:34, r19 at 21:11:42). The checksum was not recomputed.
6. The proof's thresholds are right. BELIEVED: they rest on a synthetic sheet only (SPEC line 269; TRACING line 223). The lead's promised review of them: not found.
7. Since 2026-12-11, a side written as a direction in a plan turns with its shape (SPEC 25 line 373; SPEC_QUESTIONS.md line 14). This affects the eye marks, the hair side-piece attaches and braid_red (plan lines 2946-2970, 3617-3623, 3729-3765), and any guide of a turned Aoi made before that date. ONE TEST.
8. Since 2026-12-11: with her arm straight (jab scene B), her shoulder bar comes 0.5 cm through the left sleeve root. It was "left as is" (NOTES.md line 10). ONE TEST.
9. Hands as single blobs are enough: guess `aoi.hand_r`. Her fists were drawn as fists in all six jab pictures (NOTES.md line 22; the lead's look, ONE TEST). Who decides fists, hands and faces is the owner's unanswered "pillars" question (DECISIONS.md line 75).
10. Out of date: PROJECT.md line 19 and docs/parts/3-layout.md line 14 ("stage 3b, not yet used"). Current: 3-layout.md line 3 and NOTES.md.

**Also open**
- Plan lines 3285-3782 (marks) and 3785-4020 (approval, views, guesses, unresolved).
- r19/proof.md lines 160-163, 256-267 (warnings) and line 361; SPEC 18 last bullet; TRACING 16 and 18: what no proof can catch.
- stage4/aoi/LOG.md lines 27-30 and 60-78: the tracer's own shortfalls and the empty-scene check.
- docs/log/NOTES_2026-12-10_to_12-11.md lines 125-196 (plan history; search it, do not read it whole) and line 171 (the sleeve opens at the armhole, not measured).
- characters/aoi/record.json line 5 and lines 55-66 (her sides and build); lines 1167-1213 (details2, approved close-ups).
- docs/parts/3-layout.md lines 68-69: what the plan has shown in pictures.