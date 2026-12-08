# SkillForge — Project report

## Abstract

SkillForge is a local student-profile and team-proposal application. Its web interface supports profile management, search, analytics, team generation, team comparison and CSV/PDF-oriented reporting. A C99 backend loads and saves student profiles and implements the core data structures and algorithms. The goal is to make team formation conditions and selection behavior understandable to students and evaluators.

## Problem and objectives

Manual grouping can overlook profile skills, academic year, domain and people-related strengths. SkillForge lets an operator select a cohort and team size, then produces a heuristic proposal. DSA Lab supports a target domain and required topics for the first team. Main EL ranks candidates with preferences for domain diversity and leadership, teamwork and communication. The system also provides profile analytics and compares graph-team labels with K-means clusters.

## System design

- **Frontend:** browser-native JavaScript, CSS and SVG; served locally by the C HTTP server.
- **Backend:** C99, with the Windows build using Winsock.
- **Profile storage:** CSV file at `data/students.csv`; records are validated and profile edits can be undone during the server session.
- **Team history:** project-wide JSON Lines archive maintained by the C server, with browser migration and Reports import/export controls.
- **Dataset:** 215 profiles. Year labels are assigned in row order for demonstration: 72 first-year, 72 second-year and 71 third-year. These labels are a balanced demo distribution, not verified academic-year data. The exact pre-balance CSV is preserved separately.

## Data structures used

| Structure | Use in the project |
| --- | --- |
| Singly linked list | Owns profiles and supports traversal. |
| Chained hash table | Looks up profiles by ID. |
| Binary search tree | Provides profiles in ID order. |
| Trie | Stores skill vocabulary and supports prefix lookup. |
| Stack | Records profile mutations for last-in, first-out undo. |
| FIFO queue | Holds team requests in the console workflow. |
| Weighted graph | Represents pairwise profile compatibility. |
| Max heap | Ranks candidate profiles during greedy team construction. |

Indexes are rebuilt from the linked list after profile mutations. This keeps ownership simple, with a rebuild cost and an unbalanced BST worst case described in [DSA_COMPLEXITY.md](DSA_COMPLEXITY.md).

## Algorithms

1. Filter profiles to the chosen academic year, if selected.
2. Compute pairwise compatibility weights using score distance, shared skills and domain information.
3. Repeatedly rank unused candidates in a max heap and greedily add the next candidate to a team.
4. Apply DSA Lab's first-team domain/topic requirements, or Main EL's ranking preferences.
5. Report team score averages, represented domains, skill coverage and a presentation compatibility metric.
6. Run deterministic K-means++ over the five numeric profile scores when clustering is requested. The implementation reports convergence-related details, within-cluster SSE and silhouette summary.
7. Calculate Adjusted Rand Index to compare K-means and graph-team partitions.

The generator is a greedy heuristic, so it does not guarantee a globally optimal assignment. Compatibility and clustering metrics are descriptive diagnostics, not predictors of project success.

## Validation and safeguards

The C backend checks CSV field structure, quote placement, row bounds, profile field lengths, score ranges, academic-year values, duplicate IDs and form input values. HTTP parsing enforces request/header/body limits, rejects malformed content length and transfer-encoding, and reports invalid requests. Builds use C99 with compiler warnings enabled; the server and console application compiled successfully during this project update. The local API was also checked for team generation, saved history, JSONL export/import, duplicate merge handling, clear, and history persistence after server restart.

## Evaluation and measured results

The checked-in dataset contains 215 profiles with a 72/72/71 demonstration year balance. The application can report student counts, score averages, domain/skill summaries, team metrics, K-means SSE/silhouette and ARI for a run. No benchmark timings or team-outcome study are claimed in this report. For an evaluated submission, record the selected cohort, team size, conditions, run outputs and timings observed on the presentation machine; do not compare results without recording the same inputs and environment.

## Limitations and future work

- The greedy team assignment may not find a globally best partition.
- The compatibility percentage is a presentation metric; it is not a statistically validated quality measure.
- Dataset quality depends on accurate and appropriate source records.
- The server is single-threaded, local-only and has no authentication or multi-user access.
- Generated-team history is shared by browser profiles using the same local server. It is stored on that machine in `data/generated-teams.jsonl`; it is not synchronized across different machines.
- Undo history is held in memory and is cleared when the server restarts.
- An unbalanced BST may degenerate for ordered IDs; balancing it is a possible improvement.

## How to run

Follow the build and startup commands in [README.md](README.md). The web interface is available at `http://127.0.0.1:8080` while the C server is running.

## References within this project

- [README.md](README.md) — build/run instructions, feature guide and API.
- [DSA_COMPLEXITY.md](DSA_COMPLEXITY.md) — operation complexity and structure tradeoffs.
- [DEMO_SCRIPT.md](DEMO_SCRIPT.md) — presentation flow and likely questions.
