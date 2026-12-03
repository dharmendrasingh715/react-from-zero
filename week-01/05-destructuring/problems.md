# Destructuring

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Destructure objects, incl. renaming and default values

From the object below, in ONE destructuring statement, extract `userId` (renamed from `id`), `avatar` (from `profile.avatar`, defaulting to `'/default.png'` even though `profile` is `null`) and `page` (default `1`). Explain why a default doesn't apply to `null`, and make it safe.

```js
const res = {
  data: { user: { id: 7, profile: null } },
  meta: { page: 2 },
};
```

## 2. Destructure arrays and skip items

Parse the timestamp below into `[year, , day]` and `[hours, minutes]` using `split` + destructuring only (no indexing). Then swap two variables without a temp variable, and predict both values in the last line.

```js
const stamp = '2026-12-02T15:46:09';

const [first, ...rest] = [];
```

## 3. Destructure nested objects and function parameters

Make this function work when called with nothing, `{}`, `{ name: null }` (decide what happens and guard it) and a full object. Return a formatted string for each case.

```js
function renderUser({
  name: { first, last = '' } = {},
  roles: [primary = 'guest', ...others] = [],
} = {}) {
  // …
}
```
