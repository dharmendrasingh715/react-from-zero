# Template literals, ?. and ??

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Build strings with template literals and expressions

Write a tagged template `html` that escapes every interpolated value (`<`, `>`, `&`, `"`, `'`) but NOT the static parts, and joins arrays. The call below must output escaped text.

```js
const user = '<b>x</b>';

html`<p>${user}</p>`;
// → '<p>&lt;b&gt;x&lt;/b&gt;</p>'
```

## 2. Use optional chaining (?.) on a deeply nested object

Write `get` using only optional chaining + a loop (no try/catch, no libraries). It must handle arrays, missing keys, and values that are legitimately `0` or `''` without returning the fallback.

```js
get(obj, 'a.b[0].c', fallback);
```
