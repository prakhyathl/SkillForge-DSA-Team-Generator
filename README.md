# SkillForge — Student Team Intelligence

SkillForge is a local web application for managing student skill profiles, exploring the class dataset, and forming teams. It was built as a new project alongside last year's reference project. The browser UI is served by a C99 HTTP server; the student store and team algorithms remain in C.

## Run the application

Requires MinGW GCC on Windows. From this project folder, build and run the web server:

```powershell
gcc -std=c99 -Wall -Wextra -O2 src/server.c -lm -lws2_32 -o skillforge-server.exe
.\skillforge-server.exe
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). Keep the server process running while using the app. Press Ctrl+C in that terminal to stop it. A different port can be supplied, for example `.\skillforge-server.exe 8081`.

To build and run the separate console interface:

```powershell
gcc -std=c99 -Wall -Wextra -O2 src/main.c -lm -o skillforge.exe
.\skillforge.exe
```

## Application pages

- **Dashboard:** live counts, skill/domain distribution, score averages, saved team metrics, and shortcuts.
- **Students:** searchable, sortable and filterable profile table with add, edit, view and delete actions. Scores are validated from 0 to 10.
- **Skill Analytics:** individual radar profile, class averages and score comparison.
- **Generate Teams:** DSA Lab can target an academic year, domain and required DSA topics. Main EL can target an academic year and favors domain variety and balanced leadership, teamwork and communication. Both use the C engine.
- **Generated Teams:** browse saved generated teams and open a team detail view with member profiles and team metrics.
- **Team Comparison:** compare saved teams and run the C K-means versus graph-team partition comparison.
- **Reports:** export student/team CSV files or print the report page and choose Save as PDF in the browser's print dialog.
- **Settings:** dark mode, clear project-wide generated-team history, and algorithm notes.

Student profiles persist in `data/students.csv`. The browser uses plain JavaScript, CSS and SVG, with no package install or external font/chart service. Generated-team history is shared through the C server and stored as one JSON record per line in `data/generated-teams.jsonl`; Reports supports JSONL backup and merge import. This file is local runtime data and excluded from version control.

For a presentation walkthrough see [DEMO_SCRIPT.md](DEMO_SCRIPT.md); for the design and algorithm report see [PROJECT_REPORT.md](PROJECT_REPORT.md). CSV parsing and HTTP request handling enforce bounded input and field validation. Generated-team history is saved by the C server in `data/generated-teams.jsonl`, shared across browser profiles using the same local project, and can be imported or exported from Reports.

## C API

- `GET /api/health` — server health.
- `GET /api/students` — `{ "students": [...] }`; each profile contains `id`, `name`, `year`, `domain`, five `scores` (programming, DSA Lab, leadership, teamwork, communication), and `skills`.
- `POST /api/students` — add a profile using URL-encoded `id`, `name`, optional `year`, `domain`, five score fields, and `skills` separated by `|`.
- `PUT /api/students/{id}` — update name, year, domain, scores and skills. The ID is fixed.
- `DELETE /api/students/{id}` — delete a profile.
- `GET /api/history` and `POST /api/undo` — inspect and undo the latest profile mutation using the C stack. Undo history is in server memory and clears on restart.
- `GET /api/generations` — read saved generated-team sessions. `GET /api/generations/export` downloads JSONL. `POST /api/generations/import` accepts chunked JSONL archive import. `DELETE /api/generations` clears saved sessions.
- `POST /api/teams` — C greedy/graph/heap team proposal. Fields: `team_size` (2–8), optional `year`, `mode=dsa|mainel`, optional `domain`, and optional pipe-separated `skills`. The year condition limits the whole generation run to that academic year. DSA Lab honors the requested domain and required-topic constraints for the first team. Main EL favors domain variety and leadership, teamwork and communication while using graph compatibility. Each run is saved to the project JSONL archive and the response includes its ID and UTC creation time, mode, selected year and team size, considered/assigned counts, full member profiles and team summaries.
- `POST /api/clusters` — K-means profile clustering; field `k` (2–8). Returns iteration count, within-cluster SSE, mean silhouette, centroids and members.
- `POST /api/compare` — compare graph team partition against K-means using Adjusted Rand Index; fields `k` (2–8) and `team_size` (2–8).

## Data and algorithms

The local `data/students.csv` currently contains 215 profiles with a 72/72/71 demonstration year balance. These are local working records and are excluded from version control because they contain student profile data. The balancing backup files are excluded too. To run a clone, provide an authorized `data/students.csv` file first. The year labels are demonstration labels, not verified academic-year information. The application offers a fourth-year option for future records.

## How team generation works

1. Filter the profile list by the selected academic year, if one was chosen.
2. Build a weighted compatibility graph from profile scores, shared skills and domain information.
3. Use a max heap to select the best next unused student for each team slot. DSA Lab applies first-team domain/topic conditions. Main EL adds a preference for new domains and stronger leadership, teamwork and communication.
4. Repeat until every student in the selected cohort is assigned, then compute average scores, domain and skill coverage, and compatibility summaries.

This is a greedy, explainable team-building heuristic. The interface describes which requirements are hard filters and which are ranking preferences.

The C implementation demonstrates a linked list, chained hash table, binary search tree, trie, undo stack, FIFO queue, weighted compatibility graph, max heap, and shared K-means clustering. K-means uses deterministic K-means++ initialization, convergence checks, empty-cluster repair, within-cluster SSE and mean silhouette. The Adjusted Rand Index compares two partitions. These are algorithm diagnostics, not predictions of team success. Team assignment is a transparent greedy heuristic, not a globally optimal guarantee. The compatibility percentage shown in the UI is a presentation metric based on normalized score proximity and pairwise skill overlap; it does not alter team formation.

See [DSA_COMPLEXITY.md](DSA_COMPLEXITY.md) for time and space complexity notes.

## Scope and limitations

The HTTP server is single-threaded and binds to loopback for local demonstration. Authentication, multi-user team-history storage and public deployment are not implemented.
