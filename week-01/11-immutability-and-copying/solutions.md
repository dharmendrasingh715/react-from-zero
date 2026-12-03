# Immutability & copying

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Update a nested object without mutating it

```js
const updateUser = (state, id, fn) => ({
  ...state,
  users: {
    ...state.users,
    byId: { ...state.users.byId, [id]: fn(state.users.byId[id]) },
  },
});

const setTheme = (s, id, theme) =>
  updateUser(s, id, (u) => ({ ...u, settings: { ...u.settings, theme } }));

const addTag = (s, id, tag) =>
  updateUser(s, id, (u) => ({
    ...u,
    settings: { ...u.settings, tags: [...u.settings.tags, tag] },
  }));
```

Check: after `setTheme`, `next.users.byId.u1 !== state.users.byId.u1`, but `next.users.byId.u1.settings.tags === state.users.byId.u1.settings.tags`.

## 2. Try structuredClone for a deep copy

| Value | structuredClone | JSON round-trip | Spread |
|---|---|---|---|
| Date | Copied as a Date | Becomes an ISO string | Same reference |
| Map / Set | Copied | Become `{}` | Same reference |
| `undefined` property | Kept | Dropped | Kept |
| Circular reference | Supported | Throws TypeError | Fine (shared reference) |
| Function | Throws DataCloneError | Dropped | Same reference |
