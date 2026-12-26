# Python Week 4: Recursion, Trees and a RAG App on a Local Model

Seven days (Sun 20 Dec to Sat 26 Dec 2026). The goal of the week was to start the AI project and to learn recursion and trees properly. The second half of the week was affected by a cold, a day away from home and relatives staying in my room, but LeetCode kept going every day.

## Project of the week

**Ask My Notes**, a small RAG app that answers questions about my own daily notes. It splits the notes into sections, finds the most relevant ones, and sends them with the question to a local model.

- Code: https://github.com/kukganesh/ask-my-notes (Python, FastAPI, Ollama with `llama3.1:8b`)
- It runs on my own machine, so there is no live demo yet. A hosted demo is on the roadmap.

The API has one endpoint, `POST /ask`. It takes a `question` (and an optional `expectation`) and returns an `answer` and a list of `sources`, the note files the answer came from.

## What I covered

- Calling a local model from Python with Ollama, with `temperature` set to 0 so the same question gives the same answer
- Chunking notes by `##` section and keeping the source file name with every chunk
- Keyword retrieval: stop words, a title bonus, and a day bonus when the question names a day (`day\s*(\d+)` in a regex), because ties kept the first files in the folder
- A prompt that tells the model to answer only from the notes it was given
- A function that returns data (`answer_question`) instead of printing, so the command line and the API can share it
- FastAPI request models, `Field(min_length=1)` for validation (an empty question returns 422), and a response with lowercase keys and a list of sources
- pytest without the model: `monkeypatch` replaces `answer_question` with a fake, so three tests run in a moment
- Docker for the expense tracker API (Dockerfile and `.dockerignore`), moved over from last week
- Recursion and binary trees: base case, children, combine; two-node recursion; passing a range down; returning a signal like `-1` up
- Dynamic programming, the first step: keep the last two answers instead of recomputing them
- A resume, a GitHub profile README with an animated header and a contribution snake that updates every 6 hours

## Days

| Day | Date | Focus |
|---|---|---|
| 22 | Sun 20 Dec | #509, #104 and #226: the start of recursion and trees |
| 23 | Mon 21 Dec | #100, #112, #101 and #42; the first working pieces of Ask My Notes (reading notes, chunking, calling the model) |
| 24 | Tue 22 Dec | Cold redo of #739; #111, #543 and #74; `rag.py`, the `/ask` endpoint, the day bonus and the first README |
| 25 | Wed 23 Dec | Cold redo of #560, #110 (one pass), #153, #15 and #98; API polish; the resume and the GitHub profile |
| 26 | Thu 24 Dec | A day with a cold and fever: redo of #496, then #232 and #70 |
| 27 | Fri 25 Dec | Cold redo of #852, then #34 and #150; three tests for the API, run without the model |
| 28 | Sat 26 Dec | Cold redos of #104 and #101, then #56 and #160, away from my setup |

## LeetCode this week

20 new problems and 6 redos. Patterns: tree recursion (depth, balanced, diameter, path sum, symmetric, same tree, validate BST), binary search (a 2D matrix, rotated array, first and last position), sorting with two pointers (3Sum), a stack (queue from two stacks, reverse Polish notation), intervals (merge), a linked list (intersection), and the first dynamic programming idea (climbing stairs).

The tracker lists every problem with its pattern, the date, the difficulty and the next redo. It now has 91 problems: 63 Easy, 27 Medium and 1 Hard. Redos are for patterns worth memorizing, not for every problem.

## What I learned

- A tree problem usually has the same shape: handle the empty node, ask each child, then combine the answers. What changes is what travels with the recursion: a depth going up, a best-so-far in `self.best`, a `-1` as a signal for "unbalanced", or an allowed range `(low, high)` going down.
- Comparing a node only with its parent does not validate a binary search tree. Every node must respect all of its ancestors, so the allowed range is passed down.
- A sliding window only works with positive numbers. For subarray sums with any sign, use prefix sums and a dictionary of counts.
- In binary search, "the first element greater than the target" can be one past the end, so the search range has to go up to `len(nums)`.
- Plain recursion can be correct and still far too slow if it recomputes the same values. Keeping only the last two answers turns the climbing stairs problem from exponential to linear.
- A RAG app is mostly retrieval. When the answer was wrong, the model was not the problem: the right note was not among the top chunks, so the fix was in the scoring.
- A good API test does not call the real model. It replaces the function with a fake, so it is fast and gives the same result every time.

## What went wrong

- #560: I tried a sliding window first and it gave wrong answers with negative numbers. The fix was a prefix sum with a dictionary.
- #543: I computed the depth again at every node, which was O(n²) and failed on a long chain (105 of 106 tests). The fix was one pass that records the best answer as it goes.
- #34: I found one match and walked outward, which is O(n) and went out of range at the ends. The fix was two binary searches, and the second one needs `right = len(nums)`.
- #56: I edited the list while looping and removed items from the front, which removed the wrong intervals. The fix was to build a new list.
- Ask My Notes: a question about "day 23" only found days 17 to 21, because equal scores keep file order. A bonus for chunks from the day named in the question fixed it.

## Next week

- Tree traversals (inorder, preorder, postorder, level order), then the scheduled redos
- Ask My Notes: a Dockerfile, then per-user notes with login and PostgreSQL
- A hosted demo that picks the model provider from an environment variable
- Applying: ask the placement cell about internship drives, and shortlist Python backend and full-stack roles

## Folders

```
python-week4/
    day22 ... day28/   # LeetCode lists per day
    notes/             # daily notes
    README.md
```