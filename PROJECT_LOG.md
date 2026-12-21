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
2. ~~Record the disputed quiz pair of capsule 7~~ — done 2026-12-21, see the entry below.
3. ~~Test whether `player.php?id=<cmid>` opens a capsule directly~~ — done 2026-12-21: it does not,
   see the last entry.
4. Optional: tell Ynov about the wrong quiz key and the missing "Entrer" button (draft not written).
5. ~~Check the three TASK activities of the Moodle course~~ — done 2026-12-21, see the last entry.
6. Optional: check every `[C]` figure of the `rse-transition` skill at its primary source.

## 2026-12-21 — Full title of capsule 5

- Follow-up 1 of the 2026-12-18 entry is done: capsule 5 (cmid 466153) is titled "La gouvernance à
  l'épreuve des crises systémiques" on Moodle; `docs/course-map.md` is corrected.
- The Moodle session had expired (redirect to `sso.ynov.com`); the owner logged in again by hand.

Still open: follow-ups 2 to 6 of the 2026-12-18 entry.

## 2026-12-21 — Disputed quiz answer key of capsule 7

Follow-up 2 of the 2026-12-18 entry is done. Capsule 7 ("La microéconomie comme levier de
changement", cmid 466155) has a matching quiz whose answer key is **shifted by one** against the
factually correct pairs. No quiz text is copied: the labels below are short names only.

| Company | Factually correct practice | Practice the quiz key expects |
|---|---|---|
| Grameen Bank | Microcredit | Encourages buying less |
| Interface | Mission Zero | Tyres sold per kilometre |
| Michelin | Tyres sold per kilometre | Microcredit |
| Patagonia | Encourages buying less | Mission Zero |

- Playing the correct pairs is marked wrong; the module still completes at 100 %.
- Not fixable on the learner side; Ynov must correct the key (follow-up 4).

Sources for the "factually correct" column (searched 2026-12-21; read as search results, pages not
opened in full):

| Pair | Source | Trust |
|---|---|---|
| Grameen Bank, microcredit | Nobel Prize 2006 facts, https://www.nobelprize.org/prizes/peace/2006/grameen/facts/ | primary, independent |
| Interface, Mission Zero | https://www.interface.com/US/en-US/sustainability/our-history.html | primary, self-reported by the company |
| Michelin, tyres sold per kilometre | Michelin Performance and Responsibility report 2008, http://ebooks.michelin.com/corporate/Rapport-Performance-et-responsabilite-MICHELIN-2008/index.html | weak: historical only; no current page found (the current offer is Connected Fleet) |
| Patagonia, encourages buying less | "Don't Buy This Jacket" advertisement, https://www.patagonia.com/stories/planet/activism/dont-buy-this-jacket-black-friday-and-the-new-york-times/story-18615.html (New York Times, 2011-11-25) | primary, self-reported by the company |

Weakest link: Michelin. Before quoting the pair to Ynov, check the current Michelin position.

Still open: follow-ups 3 to 6 of the 2026-12-18 entry.

## 2026-12-21 — `player.php?id=<cmid>` does not open a capsule

Follow-up 3 of the 2026-12-18 entry is done.

- Test: `player.php?id=466158&mode=browse&display=popup` (capsule 10, already completed).
- Result: Moodle shows « A required parameter (scoid) was missing ». `scoid` is mandatory, so the
  2026-12-10 workaround stays as written: read the `sco` and `scorm` ids from `view.php?id=<cmid>`
  first.
- Caveat: the error page header showed « Log in », so the browser session may have expired. The
  parameter check should run before the login check, so the result should hold; not verified while
  logged in.
- The `moodle-scorm-capsule` skill already describes the working workaround. Optional: a brief to an
  agents-skills session to add « `player.php?id=<cmid>` fails, `scoid` is required ».

Still open: follow-ups 4 to 6 of the 2026-12-18 entry.

## 2026-12-21 — TASK activities of the course page

Follow-up 5 of the 2026-12-18 entry is done (read-only check of the course page, nothing played or
submitted; the owner logged in again by hand first).

- The course page has **no activity named "TASK" that must be done**. The TASK items are:
  1. a text label « Passage de TASK » saying the information will arrive by email;
  2. an optional SCORM, "Introduction à TASK" (cmid 466170), described as a way to review how TASK
     works;
  3. its sub-section wrapper (module 466149), which links to the same SCORM.
  That is probably the "three TASK activities" of the earlier note: one real item, three entries.
- Also optional: SCORM "Introduction à Impact & RSE" (cmid 466169), a recap of the B3-M2 path.
- Neither optional SCORM shows a completion status, and the course label says only the 11 capsules
  and their quizzes are mandatory (all « Terminé »).
- Not done: opening the two optional SCORMs. Nothing requires it.
- Open question for the owner: the TASK exam details come by email; none is recorded here.

Still open: follow-ups 4 and 6 of the 2026-12-18 entry.
