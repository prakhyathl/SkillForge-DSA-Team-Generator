# SkillForge college demo script

## Before presenting

1. Open PowerShell in the SkillForge project folder.
2. Build and start the C web server using the commands in [README.md](README.md).
3. Open `http://127.0.0.1:8080` and confirm the backend status says **C backend live**.
4. Keep the server terminal visible for the explanation, but do not expose private student data during a public presentation.

## Suggested 8–10 minute walkthrough

### 1. Introduce the problem (1 minute)

“SkillForge stores student profiles and proposes balanced project teams from skills, academic year, domain, and five score dimensions. The browser is the interface; the team logic and data structures are implemented in C.”

### 2. Show the dashboard and student directory (2 minutes)

- Point out live student counts and skill/domain summaries.
- Search for a profile, then open its details.
- Add or edit a demonstration profile with scores from 0 to 10; show the saved profile in the directory.
- Explain that profile records are persisted in `data/students.csv`, while undo history lasts only until the server stops.

### 3. Demonstrate DSA Lab team generation (2 minutes)

- Choose an academic year, team size, target domain and required topics.
- Generate teams and inspect the first team’s members and coverage.
- Explain that year/domain/topic requirements are filters or constraints for the first team, and a max heap ranks eligible candidates using profile criteria and graph relationships.

### 4. Demonstrate Main EL generation (1 minute)

- Choose an academic year and team size in Main EL mode.
- Explain that domain variety and leadership, teamwork and communication are ranking preferences, rather than guaranteed hard constraints.

### 5. Explain the DSA implementation (2 minutes)

- Linked list owns the student records; a chained hash table supports ID lookup.
- A binary search tree supports ordered records; a trie supports skill-prefix lookup.
- A stack stores profile changes for undo; a FIFO queue stores team requests in the console workflow.
- Team formation builds a weighted compatibility graph and uses a max heap to choose candidates.
- K-means clusters the five profile scores; Adjusted Rand Index compares its partition with the graph-based team partition.

### 6. Close with limitations (1 minute)

“The generator is an explainable greedy heuristic, not a proof of globally optimal teams or future team success. Compatibility is a descriptive score. The local server is single-threaded and has no login or multi-user access. Generated-team history is stored in the current browser; student records are saved by the C server.”

## Likely questions

- **Why use several structures?** Each serves a different operation: ownership/traversal, lookup, ordered output, prefix lookup, undo, FIFO processing, pair compatibility, and priority selection.
- **Is a graph necessary?** It makes pairwise compatibility explicit and reusable when ranking a candidate against the current team.
- **Is the result optimal?** No. Greedy selection is understandable and practical for this project, but can miss a better global arrangement.
- **What does the clustering comparison prove?** It measures agreement between two partitions; it does not measure student satisfaction or project outcomes.
- **Can every year generate teams now?** All four year choices exist. A year with fewer than the requested team size cannot produce a team until profiles are added for that year.
