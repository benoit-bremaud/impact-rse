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

Superseded by the open list in the 2026-12-18 entry.

## 2026-12-18 — Setup merged, skills merged, next steps

Done:

- PR #2 (project readme, rules, log and course map) merged into `main` (`1a1df1c`), without a local
  gate (docs-only repository, owner waiver). `main` is the default branch.
- Global skills merged in the agents-skills repository: `moodle-scorm-capsule` (PR 651, `357c7c5`)
  and `rse-transition` (PR 652, `e85a53d`). Both gates were green and attested.
- Course content reached 11/11 capsules; no quiz is left to play. Quizzes were played as an
  authorised QA run, with the correct answers, and no score was targeted.

Open (nothing is blocked; the owner paused all Ynov work on the weekend of 2026-12-12):

1. ~~Note the full title of capsule 5~~ — done 2026-12-21, see the entry below.
2. Record the disputed quiz pair of capsule 7 (without copying quiz text) and its primary source.
3. Test whether `player.php?id=<cmid>` opens a capsule directly; simplify the workaround if so
   (then update the `moodle-scorm-capsule` skill by brief to an agents-skills session).
4. Optional: tell Ynov about the wrong quiz key and the missing "Entrer" button (draft not written).
5. Check the three TASK activities of the Moodle course, which were still unchecked.
6. Optional: check every `[C]` figure of the `rse-transition` skill at its primary source.

## 2026-12-21 — Full title of capsule 5

- Follow-up 1 of the 2026-12-18 entry is done: capsule 5 (cmid 466153) is titled "La gouvernance à
  l'épreuve des crises systémiques" on Moodle; `docs/course-map.md` is corrected.
- The Moodle session had expired (redirect to `sso.ynov.com`); the owner logged in again by hand.

Still open: follow-ups 2 to 6 of the 2026-12-18 entry.
