# Non-mutating array methods

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Use toSorted, toReversed and with instead of mutating

```js
const next = board
  .with(2, { ...board[2], score: 990 }) // player #3 is index 2
  .toSorted((a, b) => b.score - a.score || a.name.localeCompare(b.name))
  .slice(0, 5);
```

The React bug: `items.sort()` sorts the state array in place and returns the same reference. `setItems(items.sort())` then passes the same array, so React sees no change and skips the re-render, and the previous state has been mutated too.
