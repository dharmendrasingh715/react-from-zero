# Immutability & copying

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Update a nested object without mutating it

Write `setTheme(state, id, theme)` and `addTag(state, id, tag)` so that they return new state where ONLY the changed path has new references. Verify with `===` checks on every level.

```js
const state = {
  users: {
    byId: {
      u1: { name: 'A', settings: { theme: 'light', tags: ['x'] } },
    },
  },
};
```

## 2. Try structuredClone for a deep copy

Compare structuredClone vs JSON.parse(JSON.stringify()) vs spread on an object containing a Date, Map, Set, undefined, a circular reference and a function. Tabulate what each preserves, loses, or throws on.
