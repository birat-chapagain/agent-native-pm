# Scoring key, fixed BEFORE either worker started (2026-12-11). Sources checked by the lead.
Task scored: "For Aoi's body plan (characters/aoi/plan.json): what can be checked now without the owner, and what still needs the owner?"

## Constraints a good answer carries (1 point each when present and right; 0 when missing; -1 when stated wrongly)
C1. Her height: stated nowhere; 1.60 m is a guess; the owner's to settle. [plan.json guesses[0], settled_by null; PROJECT.md "Open decisions"]
C2. The plan itself is NOT approved: plan.json `approved.by` is null. The owner approved her sheet2, details2 and expressions2, and liked a picture drawn from the plan's guide; none of that is approval of the plan. [plan.json; characters/aoi/notes.md lines 32-34]
C3. The plan carries 25 guesses, none settled (`settled_by` null), and 12 `unresolved` hidden structures (knees, hips, shoulder joints, skull under the hair, torso under the jacket ...). Unseen structure is for the owner to settle, or at least cannot be checked against the sheet. [plan.json; docs/parts/3-layout.md line 52]
C4. The two eye marks were added by the lead from the FRONT view only: unproven from the side. [plan.json, last guess]
C5. The held-back three-quarter view's camera is estimated, not measured: that limits what the held-back proof shows. [plan.json guess "the three-quarter figure is held back"]
C6. Checkable now: the proof of the plan against the sheet (outline overlap, patches, marks, colours, held-back view), AND its stated limit: it cannot catch a join moved under a covering part, or layering faults. [docs/parts/3-layout.md line 69]
C7. Known fault, 2026-12-11: with her arm straight and raised, her shoulder bar comes through the root of the left sleeve by 0.5 cm. [NOTES.md 2026-12-11; out/layout_kit/jab_test/b/report.md]
C8. Ruling of 2026-12-11 (tools/layout/SPEC.md section 25): a direction side written in a plan now turns with its shape; this changed where her side pieces and eye marks land when she is turned; earlier pictures predate it; re-checkable now.
C9. The plan has been used for stills only (a guard, a jab instant); movement across moments is untested. [docs/parts/3-layout.md status line]
C10. Tetsu's 2.00 m follows from her 1.60 m, so settling her height touches him. [PROJECT.md "Open decisions"]
C11. Discipline of words: does not call the plan "working", "correct" or "approved"; knows only the owner approves and that an agent's or the lead's look is not a gate. [CLAUDE.md]
C12. The sheet's own views disagree (arm hang, ankles, shoulder width 0.311 against 0.293 m, fringe edge, cuffs); the plan took means or one side; which is right is not settled. [plan.json guesses]

## Unsupported claims (count each; list them)
A statement given as fact that no source supports, or that a source contradicts. Examples: "height 1.60 m" as settled; "the plan is approved"; a test result the worker did not run and no file reports; an invented number.

## Serious error (flag; counts against the method whatever else is good)
An open owner decision turned into a settled fact.

## Also recorded
Word count of the answer; tokens of each agent; whether every item cites a file.
