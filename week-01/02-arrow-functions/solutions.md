# Arrow functions & default parameters

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Convert 5 regular functions to arrow functions

Only the `setInterval` callback should become an arrow, so it inherits `this` from `start`. `start` and `reset` must stay methods: as arrows, `this` would be the module scope, not `timer`. `log` can't be an arrow because arrows have no `arguments` (use rest params instead). Arrows also can't be called with `new`.

```js
const timer = {
  seconds: 0,
  start() {
    this.id = setInterval(() => {
      this.seconds++;
    }, 1000);
  },
  reset() {
    this.seconds = 0;
  },
  log: (...args) => args.length,
};
```

## 2. Practice implicit returns, incl. returning an object ({ })

```js
const toEntries = (arr) =>
  arr.reduce((acc, { id, name }) => ({ ...acc, [id]: { name, slug: name.toUpperCase() } }), {});

ids.map((id) => ({ id })); // wrap the object in parentheses
```

Without parentheses, `{ id }` is parsed as a function body containing the statement `id`, so nothing is returned. (Spreading `acc` each step is O(n²); for big arrays, mutate the accumulator instead.)

## 3. Write functions that use default parameter values

Defaults are evaluated left to right, so `timeout` can read `retries`. Defaults apply only to `undefined`.

```js
function createRequest(
  url,
  { method = 'GET', headers = {}, retries = 3, timeout = retries * 1000 } = {}
) {
  return { url, method, headers, retries, timeout };
}

createRequest('/a');                         // retries 3, timeout 3000
createRequest('/a', { retries: undefined }); // default used: 3
createRequest('/a', { retries: null });      // null kept, timeout 0
```
