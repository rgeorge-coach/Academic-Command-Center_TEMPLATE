# Teacher Setup — Academic Command Center

## Recommended delivery: Google Classroom + GitHub template

- Post the assignment PDF, rubric PDF, due date, and template link in Google Classroom.
- Upload the *contents* of this folder to a GitHub repository and enable **Template repository** in GitHub repository settings.
- Students choose **Use this template**, create private repositories, and submit links to Google Classroom.
- Have students grant you access to their private repos using school-approved collaboration settings.
- Have students commit code throughout the project and demonstrate the working program and password persistence live.
- Do not use GitHub Classroom as a dependency; it was retired in 2026.

## Safety and data-handling

The two CSVs contain **fictional** sample records and demo plaintext passwords. They are classroom-only. Do not replace with actual student records or actual account credentials. Because the starter template contains example credentials, do not treat the public/template repo as a secure authentication service. All password modifications occur in `working_data/`, which is gitignored. The student repo must not commit real or changed passwords.

## Environment

Students use Chrome on school laptops without access to a local terminal. Use a browser IDE that supports Python file read/write and a GitHub repo, such as Codespaces if school policies and quotas permit. The `scripts/prepare_data.py` file can run from an IDE's Run button.

## Recommended pacing (45-minute periods)

| Day | Focus |
|---|---|
| 1 | Review schema, data relationships, program flow, plan functions |
| 2 | Read CSVs, create lookup helpers, inspect roles |
| 3 | Authenticate, restrict access, create main menus |
| 4 | Student views and grade calculations |
| 5 | Reusable teacher gradebook and subject reports |
| 6 | Advisor and administrator reports |
| 7 | Study plan and remaining core view functions |
| 8 | Password change and CSV write persistence |
| 9 | Edge cases, permission tests, documentation |
| 10 | Final demonstrations and grading |

**Scope:** 35 individual console mockups plus one shared login are a substantial reference library for beginners. Prioritize correctness and understanding over pixel-perfect reproduction. The function map shows one row per required view function; some shared views have multiple row references.

## Files to post

1. `docs/Project_Requirements.pdf` and `docs/Project_Requirements.md`
2. `docs/Teacher_Grading_Rubric_100_Points.pdf` (student-visible criteria)
3. A link to the GitHub template
4. Optional: relevant role-view PDFs from `docs/role_views/`

## Teacher-only materials

See the delivery package's `03_Teacher_Materials/` for the dataset audit, spot-check notes, and grading checklist; these are outside the student starter repository.
