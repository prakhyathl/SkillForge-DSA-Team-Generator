# Data structures and complexity notes

Let **n** be the number of student profiles, **s** the maximum skills per student (currently 8), **L** the length of a skill name, and **k** the number of requested clusters. The binary search tree is an ordinary, unbalanced BST. Hash table lookup complexity assumes a reasonable hash distribution unless the worst case is stated.

| Structure / algorithm | Operations used in SkillForge | Time | Extra space / notes |
| --- | --- | --- | --- |
| Singly linked list | Traverse profiles; append at tail; remove by ID | Traverse O(n); append O(1); remove O(n) | O(n) profiles. The list is the owner of student records. |
| Chained hash table | Find a student by ID | Expected O(1); worst O(n) | O(n) entries. The current table is rebuilt after a profile mutation. |
| Binary search tree | Insert profiles during index rebuild; print in ID order | Insert O(log n) average, O(n) worst; traversal O(n) | O(n). This BST is not self-balancing; sorted IDs can make it degenerate. |
| Trie | Insert skill vocabulary; check a skill prefix | O(L) per skill | O(total characters in distinct skill names). The current screen scans profiles to display matching students after checking the trie. |
| Stack | Push a change record; undo the latest add/update/delete | O(1) push/pop | O(h), where h is the number of saved changes. Change records contain a profile snapshot. |
| Queue | Enqueue a team request; dequeue the oldest request | O(1) | O(q), where q is pending requests. FIFO ordering. |
| Compatibility graph | Compute all pairwise student weights | O(n²) | O(n²) adjacency matrix. Edge values use profile-score distance, shared skills, and domain match. |
| Max heap | Push/pop candidate priorities during team creation | O(log n) per push/pop | O(n) temporary candidate storage. Heap is rebuilt as team membership changes. |
| Greedy team assignment | Form teams from the graph and request criteria | O(n² log n) with the current heap rebuild strategy | Does not guarantee a globally optimal assignment. |
| K-means | Cluster the five numeric profile scores using shared C implementation | O(n×k×d×I), where d=5 and I≤100; initialization adds O(n×k×d); silhouette evaluation adds O(n²×d) | O(n + k×d). Deterministic K-means++ initialization; stops when assignments converge and repairs empty clusters. Scores share a 0–10 scale. Reports within-cluster SSE (inertia) and mean silhouette coefficient. |
| Partition comparison (ARI) | Compare K-means labels with greedy graph-team labels | O(n² log n) for graph partitioning plus O(n + k×t) for ARI, where t is the number of teams | O(n² + k×t) temporary storage; the graph partition uses an O(n²) compatibility matrix. ARI is label-invariant and adjusted for chance agreement. |

## Why there are both a list and indexes

The linked list owns records and supports simple dynamic traversal. The hash table is convenient for exact ID lookup. The BST provides sorted output. The trie supports skill-prefix lookup. These are separate indexes over the same student records; after add, update, delete, or undo, SkillForge rebuilds those indexes from the linked list. That keeps the prototype straightforward to explain, but rebuilding costs time proportional to the data and the unbalanced BST can take O(n²) to rebuild in the worst case.

## Sample records

`data/students.csv` contains eight fictional profiles across four domains. It includes a quoted name and a domain containing a comma to demonstrate CSV escaping. It is only demonstration data; replace it with consented, appropriate project data for a real deployment.
