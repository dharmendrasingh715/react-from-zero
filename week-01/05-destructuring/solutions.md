# Destructuring

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Destructure objects, incl. renaming and default values

The trap: defaults apply only to `undefined`. Writing `profile: { avatar = '/default.png' } = {}` throws a TypeError, because `profile` is `null`, not `undefined`. Normalize `null` first:

```js
const {
  data: { user: { id: userId, profile } },
  meta: { page = 1 } = {},
} = res;
const { avatar = '/default.png' } = profile ?? {};
```

A single destructuring pattern cannot supply a default for a `null` value, which is why this solution needs a second statement.

## 2. Destructure arrays and skip items

```js
const [date, time] = stamp.split('T');
const [year, , day] = date.split('-');
const [hours, minutes] = time.split(':');

let a = 1, b = 2;
[a, b] = [b, a]; // swap

const [first, ...rest] = []; // first = undefined, rest = []
```

## 3. Destructure nested objects and function parameters

With `{ name: null }`, the default `= {}` doesn't apply, so destructuring `first` from `null` throws. Destructure in two steps:

```js
function renderUser(user = {}) {
  const { name, roles = [] } = user;
  const { first = 'Anonymous', last = '' } = name ?? {};
  const [primary = 'guest', ...others] = roles;
  const extra = others.length ? ` +${others.length}` : '';
  return `${first} ${last}`.trim() + ` (${primary}${extra})`;
}
```
