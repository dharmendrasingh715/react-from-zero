# Spread & rest operators

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Copy and merge arrays with spread

A `Map` keeps a key's original position when you update it, which gives you 'last value, first position' for free.

```js
function mergeUnique(...arrays) {
  const byId = new Map();
  for (const arr of arrays) for (const item of arr) byId.set(item.id, item);
  return [...byId.values()];
}
```

## 2. Copy and merge objects with spread (override a key)

Spread is shallow: `b.settings` replaces `a.settings` entirely, so `theme` disappears.

```js
const isPlainObject = (v) =>
  v !== null && typeof v === 'object' && Object.getPrototypeOf(v) === Object.prototype;

function deepMerge(target, source) {
  const out = { ...target };
  for (const [key, value] of Object.entries(source)) {
    out[key] =
      isPlainObject(value) && isPlainObject(target[key])
        ? deepMerge(target[key], value)
        : value; // arrays, Dates and null replace
  }
  return out;
}
```

## 3. Use rest parameters to collect function arguments

```js
const curry = (fn) =>
  function curried(...args) {
    return args.length >= fn.length
      ? fn(...args)
      : (...more) => curried(...args, ...more);
  };

const pipe = (...fns) => (x) => fns.reduce((value, f) => f(value), x);

const add = (a, b) => a + b;
const double = (n) => n * 2;
pipe(curry(add)(1), double)(5); // (5 + 1) * 2 = 12
```

`fn.length` doesn't count default or rest parameters, so curry only works for functions with a fixed number of arguments.
