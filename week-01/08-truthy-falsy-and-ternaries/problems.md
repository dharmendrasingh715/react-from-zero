# Truthy/falsy, &&, || and ternaries

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Practice short-circuit && and || on 5 examples

Predict and explain each result below (assume `a` is `0`). Then find the bug in the last line when the port is `0`, and fix it.

```js
0 || null || 'a'
0 && 'x'
'' ?? 'd'
null?.x ?? 0 || 5
a ||= b   // vs:
a ??= b

const port = config.port || 3000;
```

## 2. Rewrite 3 if/else blocks as ternaries

Rewrite a 4-branch grade function (A/B/C/F) as a single nested ternary, then refactor it into a lookup-table version. Argue in 3 sentences which is more readable and when nested ternaries become a code smell.
