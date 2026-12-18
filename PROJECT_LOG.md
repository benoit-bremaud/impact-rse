# Project log — Impact & RSE M2

Chronological record of what was done and found. Newest entry last.

## 2026-12-10 — All 11 capsules completed on Moodle

- All 11 capsules were played and verified "Terminé" by a Moodle QA session (list, `cmid` and status
  in `docs/course-map.md`).
- Project folder created (`M2/impact-rse`, standalone git repository).

### QA defects found

1. **Disputed quiz answer.** In the matching quiz of "La microéconomie comme levier de changement",
   the answer the QA session judged factually correct is marked wrong. The disputed pair and the
   source backing "factually correct" are still to be recorded (see follow-ups). Not fixable on the
   learner side.
2. **Missing "Entrer" button.** Some SCORM view pages do not show the "Entrer" button.
   Workaround:
   1. fetch `view.php?id=<cmid>` and extract the `sco` and `scorm` ids from the page;
   2. open `player.php?a=<scorm>&currentorg=articulate_rise&scoid=<sco>&display=popup&mode=normal`.

   Untested: `player.php?id=<cmid>` may make step 1 unnecessary, and
   `currentorg=articulate_rise` may not hold for every package.

### Follow-ups

- Note the full title of capsule 5 ("La gouvernance…") from Moodle.
- Record the disputed quiz pair (without copying quiz text) and the primary source.
- Test whether `player.php?id=<cmid>` opens the capsule directly; simplify the workaround if so.
- Global skills `rse-transition` and `moodle-scorm-capsule` are planned in agents-skills (not merged
  yet); update `docs/course-map.md` once they are.
