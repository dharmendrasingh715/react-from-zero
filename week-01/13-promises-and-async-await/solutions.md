# Promises & async/await

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Chain .then() and .catch() on a promise

```js
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
const flaky = () =>
  Math.random() < 0.5 ? Promise.reject(new Error('boom')) : Promise.resolve('ok');

const t0 = performance.now();
wait(100)
  .then(() => flaky())
  .catch((err) => {
    console.warn(err.message);
    return 'fallback'; // recover: the chain continues
  })
  .then((value) => console.log('step 3 got', value))
  .finally(() => console.log('took', performance.now() - t0));
```

`.catch` placed before step 2 doesn't see step 2's error. Placed right after step 2, it recovers and step 3 runs. Placed at the end, step 3 is skipped when step 2 fails.

## 2. Rewrite the chain with async/await and try/catch

```js
async function retry(fn, { attempts = 3, backoff = 200 } = {}) {
  const errors = [];
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      errors.push(err);
      if (i < attempts - 1) {
        const delay = backoff * 2 ** i * (0.5 + Math.random()); // backoff + jitter
        await new Promise((resolve) => setTimeout(resolve, delay));
      }
    }
  }
  throw new AggregateError(errors, `Failed after ${attempts} attempts`, {
    cause: errors.at(-1),
  });
}
```

`return await` matters here: without `await`, a rejected promise escapes the `try` block.

## 3. Run several requests together with Promise.all

```js
async function mapLimit(items, limit, asyncFn) {
  const results = new Array(items.length);
  let next = 0;
  let failed = false;

  async function worker() {
    while (!failed && next < items.length) {
      const i = next++;
      try {
        results[i] = await asyncFn(items[i], i);
      } catch (err) {
        failed = true; // stop the other workers from starting new calls
        throw err;
      }
    }
  }

  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}
```

`mapLimit` rejects on the first error and starts no new calls, but calls already running still finish. `Promise.all` rejects on the first error (other work keeps running). `allSettled` never rejects and gives every outcome. `any` resolves with the first success. `race` settles with whichever finishes first, success or failure.
