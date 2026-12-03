# Non-mutating array methods

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Use toSorted, toReversed and with instead of mutating

Given a frozen leaderboard array, return a new array with player #3's score updated (`with`), sorted by score desc then name asc (`toSorted`), top 5 only — and prove the original is unchanged. Then show the bug when you use `.sort()` on React state.
