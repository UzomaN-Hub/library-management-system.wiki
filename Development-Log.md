# Development Log

Work was planned with GitHub Issues #1–#7 and each commit closed or progressed one issue.

| Date | Issue | Work done |
|---|---|---|
| [date] | – | Created repository with README and .gitignore |
| [date] | #1 | Project structure, Book class with validation, first tests |
| [date] | #2 | Hash table with separate chaining and automatic resizing |
| [date] | #3 | Merge sort, plus bubble sort as a comparison baseline |
| [date] | #4 | Binary search, plus linear search as a comparison baseline |
| [date] | #5 | Linked-list reservation queue |
| [date] | #6 | Min-heap priority queue for due dates |
| [date] | #7 | Library class joining all structures |
| [date] | #7 | Command-line menu with sample books |
| [date] | #7 | Performance benchmarks and README update |

## Problems found and decisions made
- Two loans with the same due date caused the heap to compare loan records directly, which Python cannot do for all values. Fixed by storing an insertion counter in each heap entry, which also keeps equal dates first-in, first-out.
- Removing a returned loan from the heap would need an O(n) search. Instead, stale entries are skipped when overdue loans are listed (lazy deletion).
- Re-sorting the books for every title search would cost O(n log n) each time. The sorted list is now cached and only rebuilt when the collection changes.