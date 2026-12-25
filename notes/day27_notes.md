# Day 27 Notes - Friday 25 Dec 2026

Week 4, day 6. A cold redo, two new Medium problems, and the first tests for Ask My Notes, written on a small laptop without the local model.

## What I did

| Block | Done |
|---|---|
| LeetCode redo (cold) | #852, correct first try with no hint |
| LeetCode new | #34, #150 |
| Ask My Notes | 3 tests in `test_api.py`: empty question, valid question, response shape. The model is replaced by a fake function, so no Ollama is needed |
| Planning | Trip on Monday is likely (2 to 3 days), so the redos due Mon to Wed are pulled forward to Sat and Sun |

## New things I learned

- **Binary search for the first and last position.** Run two "first true" searches. The first finds the first index with `nums[i] >= target`. If `nums[left] != target`, the answer is `[-1, -1]`. The second finds the first index with `nums[i] > target`, and the last position is that index minus 1.
- **The answer can be one past the end.** "First element greater than the target" does not exist when the target is the biggest value, and then the answer is `len(nums)`. So that search must use `right = len(nums)`, not `len(nums) - 1`. It is safe because `mid` is always below `right`.
- **Walking outward from one match is O(n).** On an array of all equal values it touches every element, and it can also go out of range at the ends. Two binary searches stay O(log n).
- **Reverse Polish Notation with a stack.** Numbers go on the stack. An operator pops two numbers, applies the operation and pushes the result. For `-` and `/` the first pop is the right operand `b`, and the second pop is `a`, so compute `a op b`.
- **Division that truncates toward zero.** Python's `//` rounds down, so `-7 // 2` is `-4`. Adding 1 for negative results breaks exact divisions (`-6 / 3` would give -1). Use `int(float(a) / b)` instead.
- **Test an API without the model.** `monkeypatch.setattr("api.answer_question", fake)` replaces the real function with a fake that returns fixed data, only during that test. The tests run instantly, give the same result every time, and need no Ollama.
- **An empty question is rejected before the model.** Pydantic returns 422 on its own, so `test_empty_question` does not need the model either.
- **Setting up on a new machine.** `git clone`, make a venv with `python -m venv venv`, activate it, `pip install -r requirements.txt`, then install the test tools `pytest httpx`.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 852 | Peak Index in a Mountain Array (redo) | If `arr[mid] > arr[mid+1]`, go left with `right = mid`. Otherwise `left = mid + 1`. Cold and correct |
| 34 | Find First and Last Position | Two first-true binary searches. The second uses `right = len(nums)` |
| 150 | Evaluate Reverse Polish Notation | Stack. Pop `b` then `a`. Divide with `int(float(a) / b)` |

## Mistakes today

| Mistake | Fix |
|---|---|
| #34: found one match, then walked left and right. O(n) on equal values, and out of range at both ends | Use two binary searches |
| #34: second search used `right = len(nums) - 1`, so it could not return "one past the end" (failed on `[2,2]` and `[1]`) | Start with `right = len(nums)` |
| #34: no guard for an empty array | `if not nums: return [-1, -1]` |
| #150: `a // b + 1` for negative results was wrong on exact divisions | `int(float(a) / b)` |
| #150: left `print` lines and an unused `ans` variable in the code | Remove debug prints and unused variables before submitting |

## Remarks

- Three problems today, plus tests. The tracker has 88 problems: 61 Easy, 26 Medium, 1 Hard.
- #852 came back cold and clean. The first-time version had a stray `max(arr)`, and this one has none.
- Both new problems were a pattern I knew with an edge case I missed. The edge cases are where I lose time, so I should test the empty, single-element and all-equal inputs by hand before submitting.
- Ask My Notes now has tests. Next on its roadmap are the Dockerfile and then per-user notes with PostgreSQL.

## Redo schedule coming up

| Date | Problem |
|---|---|
| Sat 26 Dec | #104, #101 (early), plus the tree traversal session |
| Sun 27 Dec | #112, #42 and #739 (early) |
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

## Still confusing / to revisit

- Tree traversals: inorder, preorder, postorder and level order. Dedicated session on Sat 26 Dec.
- Checking edge cases early: empty, one element, all equal, the target at an end.
- Docker for Ask My Notes, then PostgreSQL for per-user notes.
