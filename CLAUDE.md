# CLAUDE.md

Rules for AI-assisted work in this folder. The owner's private global rules also apply; this file
only adds what is specific to the project.

## Project

Working folder for the Ynov M2 course "Impact & RSE" (course id in `docs/course-map.md`). It holds
notes, a course map and a log — no application code.

Language: course content = fr

- Course content documents (`docs/course-map.md` and any future course notes) are in French.
- `README.md`, `CLAUDE.md`, `PROJECT_LOG.md`, commits, branches and PR/issue text stay in English.

## Rules

- Do not commit course PDFs, SCORM archives or Moodle credentials (git-ignored). Unpack SCORM
  packages only under `scorm/`.
- Course text belongs to Ynov: notes are paraphrased in the owner's own words, never copied.
- Every figure taken from a capsule is a course claim until checked at its primary source; say which.
- Global skills `rse-transition` and `moodle-scorm-capsule` belong to the owner's agents-skills
  repository (merged; status in `docs/course-map.md`): never edit them from here, send a brief to a session
  working in that repository instead.
- Moodle SCORM quirks (missing "Entrer" button, `player.php` workaround, disputed quiz answer): see
  `PROJECT_LOG.md`, entry 2026-12-10.
- Start a session by reading the latest entry of `PROJECT_LOG.md`: it lists what is done and what remains.
- Add an entry to `PROJECT_LOG.md` after every meaningful step.
