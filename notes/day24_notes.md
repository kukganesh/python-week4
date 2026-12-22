# Day 24 Notes - Tuesday 22 Dec 2026

Week 4, day 3. A cold redo, three new problems (two trees and a binary search), the `/ask` endpoint for Ask my notes, and the first draft of my resume.

## What I did

| Block | Done |
|---|---|
| LeetCode redo (cold) | #739 (stack version, no hint) |
| LeetCode new | #111, #543, #74 |
| Ask my notes | `rag.py` with `answer_question`, `POST /ask`, a day bonus in retrieval, deduped sources |
| README | Written for `ask-my-notes` |
| Resume | One-page draft as a doc, LinkedIn and GitHub reviewed |
| Diary | Dropped. The daily notes, commits and tracker are the record |

## New things I learned

- **Min depth needs a leaf check.** A missing child is not a path to a leaf, so its depth of 0 must not be taken by `min`. Five cases: `None` is 0, a leaf is 1, only one child is `1 +` that child, both children is `1 + min`.
- **Diameter of a tree.** The longest path through a node is `depth(left) + depth(right)`, and the answer is the biggest of those over all nodes. The first version called a depth helper at every node, which is O(n^2) and got a time limit on a chain. Fix: one pass where `depth` updates `self.best` as it returns `1 + max(left, right)`.
- **Binary search on a matrix.** Treat the matrix as one sorted list of `m * n` positions. Row is `mid // cols` and column is `mid % cols`. Never change `mid` itself, because `mid - 1` and `mid + 1` need the original position.
- **A function that returns data should not print.** `answer_question` returns `{"answer", "sources"}`, so both the command line and the API can use it.
- **Ties go to the first file.** `sorted` keeps equal scores in file order, so a question about day 23 only found days 17 to 21. When the question names a day, chunks from that file get a big bonus.
- **A small regex.** `day\s*(\d+)` matches "day 23" and "day23". `\s*` is any spaces, `(\d+)` is the digits, and `group(1)` gives the digits back.
- **A named inner function can replace a lambda** when the sort key needs a few lines of logic.
- **FastAPI input model.** `AskRequest` has a required `question` and an optional `expectation` with a default. The returned dictionary becomes JSON.
- **Resume.** List only what I can talk about for two minutes. LinkedIn must match the resume: my internship showed "Present" instead of its real end date.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 739 | Daily Temperatures (redo) | Waiting list of indexes. While today is warmer than the last waiting day, pop it and set `ans[prev] = i - prev`. Cold, correct first try |
| 111 | Minimum Depth of Binary Tree | Five cases: `None`, leaf, only left, only right, both. Only the both case uses `min` |
| 543 | Diameter of Binary Tree | `depth` returns the height and records `left + right` in `self.best` |
| 74 | Search a 2D Matrix | Binary search over `0 .. m*n - 1`, row `mid // k`, column `mid % k` |

## Mistakes today

| Mistake | Fix |
|---|---|
| #111: a leaf returned `None`, the both-children case returned 0, and `min` picked the missing child's 0 | Write the five cases down first, then code them |
| #543: calling a depth helper at every node was O(n^2), a time limit on a chain (105 of 106 passed) | Compute depth once and keep the best so far in `self.best` |
| #74: changed `mid` while finding the row and column, then used it for `mid - 1` and `mid + 1` | Use `//` and `%` and leave `mid` alone |
| #74: row and column were swapped | The number of whole rows is the row, the remainder is the column |
| `/ask` on "day 23" said it only had days 17 to 21 | Ties keep file order. Add a bonus for chunks from the day named in the question |
| `rag.py` returned sources as one string with extra new lines | Return a list, and add each file only once |

## Remarks

- Four solves today: one redo and three new. The tracker now has 80 problems: 58 Easy, 21 Medium, 1 Hard.
- #739 came back cold with no hint. The pattern I struggled with last week is sticking.
- #543 is the first problem where I found the idea myself and then had to make it faster. The slow version was correct.
- Ask my notes now answers questions over HTTP, and it cites its source files.

## Still confusing / to revisit

- Tree traversals: inorder, preorder, postorder and level order. Dedicated session on Sat 26 Dec.
- Regex syntax beyond this one pattern.
- When to use a nested function and when a lambda is enough.

## Open items

- API repo: commit the Dockerfile and `.dockerignore` (the resume mentions Docker), and add the "Run it with Docker" and "Run the tests" sections to its README.
- `ask-my-notes`: commit the day bonus, deduped sources, `README.md` and a `requirements.txt` (`pip freeze > requirements.txt`). Polish `api.py`: lowercase keys, sources as a list, `Field(min_length=1)`.
- Delete the unused `import sys` from `llm.py`.
- Resume: decide which two projects to cut so it fits one page, fix the SkillCraft end date and headline on LinkedIn, check the four SkillCraft repo links, and add a README to `project-orbit`.
- Next steps for Ask my notes: tests, Dockerfile, a hosted demo with a free hosted model.
- Ask the placement cell about summer internship drives, then send the first applications.
- Check that commits show `kukganesh`: `git log -1 --format="%an %ae"`.

## Redo schedule

- Wed 23 Dec: #560 (cold)
- Thu 24 Dec: #496 (cold)
- Fri 25 Dec: #852
- Sat 26 Dec: #104, then the tree session
- Sun 27 Dec: #112
- Mon 28 Dec: #101
- Tue 29 Dec: #42
- Wed 30 Dec: #739
- Thu 31 Dec: #543
