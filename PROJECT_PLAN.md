# SkillForge project plan

## Goal

Build a new skill-based student team generation system from scratch. The backend is C and uses data structures in real project features. Last year's archive remains a reference and is not modified.

## Completed implementation

- C console app and C99 Winsock HTTP server, with local CSV persistence and browser-served frontend.
- Student directory with search, academic-year/domain filters, score sorting, pagination, profile add/edit/view/delete, validation and C-stack undo API.
- Dashboard analytics from the student directory and the C server's saved team history.
- Skill Analytics with student profile radar chart, class averages and profile score comparison.
- DSA Lab team formation with optional year, domain and required-topic conditions; Main EL mode with year filtering, cross-domain preference, and leadership, teamwork and communication balance.
- Generated team cards/details and Team Comparison for saved teams, plus C K-means clustering and Adjusted Rand partition comparison.
- Reports with student/team CSV downloads and browser print-to-PDF; dark mode and responsive layout.
- CSV dataset contains 215 unique profiles, balanced for demonstration across 1st/2nd/3rd year (72/72/71). Original pre-balance records are preserved in `data/students-before-year-balancing.csv`. All four academic year choices are available in profile, filter and team generation forms.
- C data structures: linked list, chained hash table, binary search tree, trie, stack, FIFO queue, weighted graph and max heap. K-means++ clustering with convergence, empty-cluster repair, SSE and silhouette reporting.

Generated-team history is stored in `data/generated-teams.jsonl`, shared across browsers using the same server, and can be exported/imported from Reports. Student profiles persist in `data/students.csv`; undo history is held in server memory and clears when the server stops. The team assignment remains a greedy heuristic. K-means/ARI and compatibility scores are descriptive diagnostics, not measures that guarantee team success.

Team generation filters by academic year when selected, builds a weighted compatibility graph, then uses a max heap to greedily select unused students. DSA Lab applies domain and required-topic constraints to its first team. Main EL favors domain variety and stronger leadership, teamwork and communication. The interface explains these steps and distinguishes hard conditions from ranking preferences.

## Verification notes

- Build the server and console app with GCC using the commands in [README.md](README.md).
- Browser scripts use native JavaScript/CSS/SVG and have no npm dependency.
- Dataset year balance: 72 first-year, 72 second-year and 71 third-year profiles.
- See [DSA_COMPLEXITY.md](DSA_COMPLEXITY.md) for algorithm complexity.

## Remaining work

- No additional features are required for the current local demonstration scope. Potential later work includes authentication and multi-user access, stronger team optimization beyond the greedy heuristic, a balanced search tree, and recording benchmark results on the presentation computer.

## Completion notes

- C CSV parsing and HTTP request handling use bounded parsing and stricter field validation.
- Generated-team sessions now persist in a project JSONL archive with import/export controls.
- Verification passed: JavaScript syntax check, both C builds with GCC, API generation/history/export/clear/import/deduplication, and saved-history reload after server restart.
- DEMO_SCRIPT.md provides the college walkthrough; PROJECT_REPORT.md documents design, DSA concepts, measured scope, and limitations.
