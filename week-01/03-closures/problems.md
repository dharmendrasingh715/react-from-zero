# Closures & lexical scope

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Write a counter factory using a closure

Build `createCounter` with the API below. `onChange` returns an unsubscribe function, and `value` can't be changed from outside. Create two counters and prove their state is independent, and that unsubscribed listeners stop firing.

```js
function createCounter({ start = 0, step = 1, max = Infinity } = {}) {
  // returns:
  // { inc, dec, reset, value, onChange(fn) => unsubscribe }
}
```
