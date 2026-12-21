# Day 22 Notes - Sunday 20 Dec 2026

Week 4, day 1. I finished installing Docker on Saturday night, then today I redid #21, started recursion and trees with three problems, wrote a Dockerfile for the API, built the image and ran it. I also picked the Week 4 project: "Ask my notes", a RAG app.

## What I did

| Block | Done |
|---|---|
| LeetCode redo (cold) | #21 |
| LeetCode new | #509, #104, #226 |
| Docker | Dockerfile and `.dockerignore`, built the image `expense-api`, ran it in a container and used `/docs` |
| Week 4 plan | Chose the AI project, "Ask my notes", with Ollama (`llama3.1:8b`) while building |
| Tracker | Updated after each problem |

## New things I learned

- **Recursion, the shape of a solution:** a base case that stops it, a call on the smaller pieces, and a rule that combines their answers. Trust the call: assume it already gives the right answer for the smaller piece.
- **A binary tree** is like a linked list, but each node has `left` and `right`. Each subtree is itself a tree, so the same function works on it.
- **#104:** the depth of an empty tree is 0, otherwise `1 + max(left, right)`. The `1 +` counts, `max` chooses, and the base case anchors it.
- **There is no magic in how it returns 3.** The calls wait in a pile, like plates. A call on `None` returns 0, and each parent then finishes with what its children returned. Children finish before parents, which is called postorder.
- **#226:** swap the two children, call the function on both of them, return the root. There is no loop, because each call handles its own node.
- **#509:** the recursive Fibonacci repeats work, so it gets very slow as `n` grows. The loop version keeps only the last two numbers: `a, b = b, a + b`.
- **Docker:** an image is the packed app, and a container is a running copy of it. The Dockerfile is the recipe: `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD`.
- **Copy `requirements.txt` before the code,** so Docker reuses the slow `pip install` step when only `main.py` changes.
- **`--host 0.0.0.0`** is needed inside a container, or the API cannot be reached from outside.
- **`docker run --rm -p 8000:8000 -e SECRET_KEY=... expense-api`:** `-p` connects my port to the container's port, `-e` sets an environment variable, `--rm` removes the container when it stops.
- **`.dockerignore`** keeps `.venv`, `*.db` and other junk out of the image. The database inside a container is gone when it stops.
- **Docker is not Kubernetes.** Docker makes the boxes. Kubernetes manages a whole fleet of them. I do not need Kubernetes for a first job.
- **RAG:** split documents into chunks, find the chunks that match the question, put only those in the prompt, and let the model answer from them.
- **A model has no memory.** The chat program sends the whole conversation again every time. That text is the context, and the context window limits how much fits. RAG decides what goes into it.
- **One `ask_llm(prompt)` function** for all model calls, with the provider chosen by an environment variable. Ollama locally while building, a hosted model for the deployed demo.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 21 (redo 1) | Merge Two Sorted Lists | Dummy node and tail, attach the smaller, attach the leftover |
| 509 | Fibonacci Number | Recursion first, then a loop with two variables |
| 104 | Maximum Depth of Binary Tree | `1 + max(depth of left, depth of right)`, empty is 0 |
| 226 | Invert Binary Tree | Swap the children, recurse on both |

## Mistakes today

| Mistake | Fix |
|---|---|
| #226: an empty `if not root:` body (a syntax error) and a `while` loop whose variable never changes | Recursion replaces the loop. Base case returns, then swap, then two calls |
| The `Dockerfile` was saved empty (0 bytes) | Press save, and check with `type Dockerfile` |
| `docker` not recognized right after installing it | The terminal window was opened before the install. Open a new one |

## Remarks

- A good start to Week 4. Recursion felt strange but easy once I saw the call pile.
- I chose a project idea that uses my own notes, so I can tell when the answers are right.
- The diary for two weeks is still pending. Doing it first thing Monday.

## Still confusing / to revisit

- Writing a monotonic stack cold (#739 on Tue, #496 on Thu).
- #560, the order of the three steps.
- Tree traversal orders (preorder, inorder, postorder).

## Open items

- Commit the Dockerfile, `.dockerignore` and the README Docker section, if not done.
- "Ask my notes" step 1: repo, folder, one call to the Ollama model from Python.
- Resume outline, then GitHub cleanup (pinned repos, READMEs, profile README).
- The diary for Weeks 2 and 3.
- Placement cell question, `python-week1` transfer, regex lecture, PostgreSQL.

## Redo schedule

- Mon 21 Dec: #19
- Tue 22 Dec: #739 (cold, no hint)
- Wed 23 Dec: #560 (cold)
- Thu 24 Dec: #496 (cold)
- Fri 25 Dec: #852
- Sat 26 Dec: #104
