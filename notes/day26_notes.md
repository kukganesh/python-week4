# Day 26 Notes - Thursday 24 Dec 2026

Week 4, day 5. A light day because I was sick (stomach, cold and fever). One redo and two new problems, and a plan for the next few days.

## What I did

| Block | Done |
|---|---|
| LeetCode redo | #496 (stack version, with a small clue on how to loop over `nums2`) |
| LeetCode new | #232, #70 |
| Planning | Roadmap order kept as it was; Postgres and per-user notes come after tests, Dockerfile and the plan below. Trip on Monday is not decided yet, so the redos may move |

## New things I learned

- **Monotonic stack with values.** When the numbers are distinct, the waiting list can hold the values themselves. Pop while the current number is bigger and save `nxt[popped] = current`. Whatever is left in the list has no bigger number, so it is `-1`. Use `nxt.get(x, -1)` to look up the answers.
- **A queue from two stacks.** `push` only appends to the `inbox`. `pop` and `peek` use the `outbox`. Only when the `outbox` is empty, move everything over from the `inbox`, which reverses the order so the oldest item is on top. If the `outbox` still has items, do not move anything. `empty` is true only when both are empty. Each item moves once, so each operation is O(1) on average.
- **Plain recursion can be correct and still too slow.** `climbStairs(n-1) + climbStairs(n-2)` recomputes the same steps many times, which is O(2^n). Keeping only the last two answers in two variables does the same work in O(n) time and O(1) space.
- **Start of dynamic programming.** If the answer for step `n` depends on the last few answers, keep those and move forward. Fibonacci (#509) and Climbing Stairs (#70) are the same problem.
- **Do not mix recursion into a loop.** If a loop already carries the earlier answers in variables, the loop body should not call the function again.
- **`a, b = b, a + b`** shifts both variables at once. The right side is worked out first, so no temporary variable is needed.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 496 | Next Greater Element I (redo) | One pass over `nums2` with a waiting list and a dictionary of next greater values, then look up each `nums1` number |
| 232 | Implement Queue using Stacks | Two stacks. Move from `inbox` to `outbox` only when `outbox` is empty |
| 70 | Climbing Stairs | `ways(n) = ways(n-1) + ways(n-2)`. Two variables, loop from 3 to `n` |

## Mistakes today

| Mistake | Fix |
|---|---|
| #232: reversed the whole list on every push, which is O(n), and assigned to a local `rev` instead of `self.rev` | Push only appends. Move items only when the `outbox` is empty |
| #232: used slicing `[::-1]`, which is not a stack operation | Move items with `pop()` and `append()` |
| #70: the first version was recursion and too slow (O(2^n)) | Keep the last two answers in `a` and `b` and loop forward |
| #70: second attempt called `self.climbStairs` inside the loop | The loop only uses plain numbers, no function calls |

## Remarks

- Three problems today while sick, and a clear stop afterwards. The tracker has 86 problems: 61 Easy, 24 Medium, 1 Hard.
- #496 needed only a small clue this time. The next redo (Wed 6 Jan) should be fully cold.
- Both #232 and #70 only worked after I understood the idea. The code was short once the idea was clear.

## Redo schedule coming up

| Date | Problem |
|---|---|
| Fri 25 Dec | #852 (cold) |
| Sat 26 Dec | #104, plus the tree traversal session |
| Sun 27 Dec | #112 |
| Mon 28 Dec | #101 (may move if I travel) |
| Tue 29 Dec | #42 |
| Wed 30 Dec | #739 |
| Thu 31 Dec | #543 |
| Fri 1 Jan | #560 |
| Sat 2 Jan | #110 |
| Mon 4 Jan | #15 |
| Tue 5 Jan | #98 |
| Wed 6 Jan | #496 (cold, no clue) |
| Thu 7 Jan | #232 |
| Fri 8 Jan | #70 |

## Still confusing / to revisit

- Tree traversals: inorder, preorder, postorder and level order. Dedicated session on Sat 26 Dec.
- When to use recursion and when to carry the answers in variables.
- Ask My Notes next steps: tests (3 small ones), then a Dockerfile, then per-user notes with PostgreSQL.
