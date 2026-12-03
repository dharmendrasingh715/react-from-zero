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

## 4. Use lexical `this` in a callback

Output:

```text
5
```

Keep `add` as a method so its `this` refers to `counter`. The arrow callback inherits that `this`, so the explicit `thisArg` is no longer needed.

```js
const counter = {
  total: 0,
  add(values) {
    values.forEach((value) => {
      this.total += value;
    });
  },
};

counter.add([2, 3]);
console.log(counter.total);
```

## 5. Fix an arrow function that returns `undefined`

As written, both calls log `undefined`: the braces make this a block-bodied arrow, and the conditional's result is not returned.

Use an expression body:

```js
const labelScore = (score) => (score >= 50 ? "pass" : "retry");
```

Or keep the block body and return from each branch:

```js
const labelScore = (score) => {
  if (score >= 50) {
    return "pass";
  }
  return "retry";
};
```

The calls then log `pass` and `retry`.

## 6. Use a default arrow callback

```js
const transformAll = (values, transform = (value) => value.trim()) =>
  values.map(transform);

console.log(transformAll(["  red ", " blue  "])); // ["red", "blue"]
console.log(transformAll(["red", "blue"], (value) => value.toUpperCase())); // ["RED", "BLUE"]
console.log(transformAll([" red "], undefined)); // ["red"]
```

The default callback trims each string. A supplied callback replaces that default, while explicitly passing `undefined` uses the default as well.
