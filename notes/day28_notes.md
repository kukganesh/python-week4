# Day 28 Notes - Saturday 26 Dec 2026

Week 4, day 7. A busy day away from my setup (visit to my grandmother's house, and relatives are staying in my room until next Sunday). Two cold redos and two new problems, all done on the small laptop.

## What I did

| Block | Done |
|---|---|
| LeetCode redo (cold) | #104, #101 |
| LeetCode new | #56, #160 |
| Tracker | #217 added as Done (it was solved on Day 1, before the tracker started), #104 marked Redone 1 with no more redos needed |
| Planning | Tree traversals move to Sunday. Postgres and Docker wait until my setup is free again |

## New things I learned

- **Merge intervals.** Sort by start, then sweep once, building a new list. Start `merged` with the first interval. For each next interval, if its start is at most the last merged end, they overlap, so set the last end to `max(last end, end)`. Otherwise append it. Use `<=` so touching intervals like `[1,4]` and `[4,5]` merge.
- **Use `max` when extending.** A new interval can sit completely inside the last one (`[1,10]` and `[2,3]`), and plain assignment would shrink the end.
- **Do not edit a list while you loop over it, and do not pop from the front to clean up.** The merged items are not always at the front. Build a new answer list instead.
- **Two nodes at once.** For a symmetric tree, a helper takes two nodes and compares the left child of one with the right child of the other. Three cases: both empty is true, one empty is false, values differ is false. Then recurse crossed.
- **Max depth in one line.** If the node is empty, return 0. Otherwise `1 + max(left depth, right depth)`.
- **Linked list intersection.** Put every node of list A into a set (the nodes themselves, not their values), then walk list B and return the first node that is already in the set. Optional O(1) space version: two pointers that switch to the other list's head at the end meet at the intersection.
- **Unpacking in a loop.** `for start, end in intervals[1:]` takes each pair apart, and `[1:]` skips the first item.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 104 | Maximum Depth of Binary Tree (redo) | `1 + max(left, right)`, base case 0. Cold in 6 minutes |
| 101 | Symmetric Tree (redo) | Two-node helper with crossed recursion. Cold in 9 minutes |
| 56 | Merge Intervals | Sort, then sweep into a new list. Needed a skeleton with three blanks |
| 160 | Intersection of Two Linked Lists | Set of seen nodes from list A, scan list B |

## Mistakes today

| Mistake | Fix |
|---|---|
| #56: merged in place and used `pop(0)` to clean up, which removed intervals that were not merged | Build a new `merged` list and never pop from the front |
| #56: `intervals[i+1] = intervals[i]` made two slots share the same list object | Avoid sharing lists. Create `[start, end]` for a new interval |
| #56: left `print` lines in the code | Remove debug prints before submitting |
| #101: `isSymmetric` would crash on an empty tree | Add `if not root: return True` in real code (LeetCode guarantees one node) |

## Remarks

- Four problems today on a day with a lot going on. The tracker has 91 problems: 63 Easy, 27 Medium, 1 Hard.
- #104 and #101 both came back cold. Last time on #101 I could not see where to start, and this time the two-node helper came straight away.
- #56 is the first "sort, then sweep" problem. I needed the skeleton, so the redo on 14 Jan must be fully cold.
- My room is occupied until next Sunday, so the plan is shorter sessions with LeetCode as the main task. Postgres and Docker for Ask My Notes wait for my setup.

## Redo schedule coming up

| Date | Problem |
|---|---|
| Sun 27 Dec | #112, #42, #739 (early), plus the tree traversal session |
| Mon 28 to Wed 30 Dec | Trip, if it happens. Nothing required |
| Thu 31 Dec | #543 |
| Fri 1 Jan | #560 |
| Sat 2 Jan | #110 |
| Mon 4 Jan | #15 |
| Tue 5 Jan | #98 |
| Wed 6 Jan | #496 (cold, no clue) |
| Thu 7 Jan | #232 |
| Fri 8 Jan | #70 |
| Sat 9 Jan | #852 |
| Sun 10 Jan | #34 |
| Mon 11 Jan | #150 |
| Wed 13 Jan | #101 |
| Thu 14 Jan | #56 (cold) |

## Still confusing / to revisit

- Tree traversals: inorder, preorder, postorder and level order. Moved to Sunday 27 Dec.
- Checking edge cases early: empty, one element, all equal, the target at an end.
- Ask My Notes: Dockerfile and then PostgreSQL for per-user notes.
