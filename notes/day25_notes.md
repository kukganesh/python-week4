# Day 25 Notes - Wednesday 23 Dec 2026

Week 4, day 4. A cold redo, two redos of tree and prefix-sum problems, three new problems, API polish for Ask my notes, and a GitHub profile with an animated header and a contribution snake.

## What I did

| Block | Done |
|---|---|
| LeetCode redo | #560 (cold), #110 (second try, one pass) |
| LeetCode new | #153, #15, #98 |
| Ask my notes | Lowercase response keys, sources as a list, `Field(min_length=1)` validation, requirements.txt, README with roadmap, `import sys` removed |
| GitHub profile | Animated terminal header, project table, contribution snake that regenerates every 6 hours |
| Resume | Finished the one-page version, removed projects I cannot demo |
| LeetCode tracker | Added a Difficulty column and a Difficulty sheet |

## New things I learned

- **Subarray sum equals K needs prefix sums, not a sliding window.** A window only works when numbers are positive, because then adding moves the sum up and removing moves it down. With negatives the sum can go either way. Keep a dictionary of how many times each prefix sum has appeared. At each step, add `d[total - k]` to the count first, then record `total`. Start with `{0: 1}` so subarrays that begin at index 0 count.
- **Balanced tree in one pass.** Computing the height at every node is slow. Instead, one function returns the height, or `-1` if that subtree is unbalanced. Any `-1` from a child, or a height difference above 1, returns `-1` upward.
- **Rotated sorted array.** Compare `nums[mid]` with `nums[right]`. If mid is bigger, the minimum is to the right, so `left = mid + 1`. Otherwise it is at mid or to the left, so `right = mid`. When the loop ends, `nums[left]` is the answer, and no separate `min` variable is needed.
- **3Sum.** Sort, fix the first number, then run two pointers on the rest. Skip repeated values for the first number and for the pair, so duplicate triplets never appear. Brute force with three loops is O(n^3).
- **Validate BST.** Comparing a node only with its parent is wrong, because a node must respect every ancestor. Pass an allowed range `(low, high)` down. Going left, `high` becomes the node's value. Going right, `low` becomes the node's value. Use strict `<` so duplicates are invalid.
- **Pass information down or up.** #543 used `self.best`, #110 used `-1` as a signal, and #98 passes a range down. All three avoid redoing work at every node.
- **API response shape.** `/ask` returns `answer` as a string and `sources` as a list. Rename keys in one place and let the function's own dictionary pass through, instead of reformatting it.
- **Pydantic validation.** `Field(min_length=1)` rejects an empty question with a 422 automatically, so the manual check and its error message could be deleted.
- **GitHub profile.** A repo named after the username shows its README on the profile. A GitHub Actions workflow with a schedule can generate files and push them to a separate `output` branch. Running at an odd minute (minute 17 every 6 hours) avoids the busiest times.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 560 | Subarray Sum Equals K (redo) | Prefix sum plus a dictionary of counts. Tried a sliding window first, which fails with negatives |
| 110 | Balanced Binary Tree (redo) | One pass: return the height, or `-1` for unbalanced |
| 153 | Find Minimum in Rotated Sorted Array | Binary search, compare `mid` with `right`, answer is `nums[left]` |
| 15 | 3Sum | Sort, fix one number, two pointers, skip duplicates. Brute force first, then the approach |
| 98 | Validate Binary Search Tree | Recurse with `(low, high)` limits. Correct on the first try |

## Mistakes today

| Mistake | Fix |
|---|---|
| #560: used a sliding window, which gives wrong answers when the array has negatives | Sliding windows need positive numbers. For any sign, use prefix sums and a dictionary |
| #110: first version computed height at every node and was very slow | Return `-1` as a signal and check once per node |
| #153: used `min` instead of the variable `minm`, and the variable was not needed | Return `nums[left]` after the loop |
| `/ask` still returned `sources` as a joined string after the rename | Remove the `join` so the list passes through |

## Remarks

- Five problems today: two redos and three new ones. The tracker has 84 problems: 59 Easy, 24 Medium, 1 Hard. (The Hard is #42.)
- #98 was correct on the first try, and the idea of passing something down the tree is starting to feel natural.
- Ask my notes now has lowercase keys, a list of sources, input validation, a requirements file and a README with a roadmap. Next on the roadmap is tests.
- My GitHub profile now has a header, a project table and a snake. Pinned repos are set.

## Redo schedule coming up

| Date | Problem |
|---|---|
| Thu 24 Dec | #496 (cold) |
| Fri 25 Dec | #852 |
| Sat 26 Dec | #104, plus the tree traversal session |
| Sun 27 Dec | #112 |
| Mon 28 Dec | #101 |
| Tue 29 Dec | #42 |
| Wed 30 Dec | #739 |
| Thu 31 Dec | #543 |
| Fri 1 Jan | #560 |
| Sat 2 Jan | #110 |
| Mon 4 Jan | #15 |
| Tue 5 Jan | #98 |

## Still confusing / to revisit

- Tree traversals: inorder, preorder, postorder and level order. Dedicated session on Sat 26 Dec.
- Regex syntax beyond the one pattern I used.
- Tests for Ask my notes, then the Dockerfile.
