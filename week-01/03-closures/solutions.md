# Closures & lexical scope

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Write a counter factory using a closure

```js
function createCounter({ start = 0, step = 1, max = Infinity } = {}) {
  let count = start;
  const listeners = new Set();

  const set = (next) => {
    next = Math.min(next, max);
    if (next === count) return;
    count = next;
    listeners.forEach((fn) => fn(count));
  };

  return Object.freeze({
    inc: () => set(count + step),
    dec: () => set(count - step),
    reset: () => set(start),
    get value() {
      return count;
    },
    onChange(fn) {
      listeners.add(fn);
      return () => listeners.delete(fn);
    },
  });
}
```

`count` lives only in the closure, and `value` is a getter on a frozen object, so it can't be overwritten. Each call creates its own `count` and `listeners`, which is why two counters are independent.
