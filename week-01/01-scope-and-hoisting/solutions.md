# let/const vs var, scope & hoisting

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Exercise: predict the output of 5 scope/hoisting snippets

Synchronous code runs first, then the timers. Output: `function undefined`, then a `ReferenceError: Cannot access 'h' before initialization` (the TDZ). The timers were already scheduled. In a browser they still fire: `3 3 3` (one shared `var i`), then `0 1 2` (a new `j` per iteration). `g` is `undefined` because only the `var` declaration is hoisted, not the assignment.

In Node.js the uncaught error ends the process, so the timer output never appears. You see only `function undefined` and the error.

Three fixes for the `var` loop:

```js
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i));            // 1. let
for (var i = 0; i < 3; i++) ((n) => setTimeout(() => console.log(n)))(i); // 2. IIFE
for (var i = 0; i < 3; i++) setTimeout(console.log, 0, i);                // 3. extra setTimeout arg
```
