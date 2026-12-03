# Promises & async/await

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Chain .then() and .catch() on a promise

Write `wait(ms)` and `flaky()` (fails 50% of the time). Chain them so that a failure in step 2 is caught, a fallback value is used, step 3 still runs, and a `finally` logs total time. Predict the order of logs when `.catch` is placed in 3 different positions.

## 2. Rewrite the chain with async/await and try/catch

Implement `retry` with exponential backoff + jitter using async/await. It rethrows the LAST error with all previous errors attached (`error.cause` or `AggregateError`). Test it with the flaky function.

```js
async function retry(fn, { attempts = 3, backoff = 200 } = {}) {
  // …
}
```

## 3. Run several requests together with Promise.all

Implement `mapLimit` so it runs at most `limit` promises at once, preserves output order, and rejects fast on the first error. Compare its behavior with `Promise.all`, `allSettled`, `any` and `race` on the same 10 requests.

```js
async function mapLimit(items, limit, asyncFn) {
  // …
}
```
