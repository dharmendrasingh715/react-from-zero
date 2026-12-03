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

## 2. Exercise: compare block scope and function scope

Output:

```text
var
undefined
```

`var` is scoped to the containing function, so `fromVar` is available after the `if` block. `let` is block-scoped, so `fromLet` cannot be accessed there. `typeof` on an out-of-scope identifier returns `"undefined"` without throwing.

## 3. Exercise: function declarations vs. function expressions

Output:

```text
declaration
undefined
expression
```

The function declaration is available before its position in the code, so `makeMessage()` works on the first line. The `var` declaration for `buildMessage` is hoisted, but its assignment happens in order; before that assignment, its value is `undefined`. After the assignment, it holds a function and can be called.

## 4. Exercise: follow lexical scope and shadowing

Output:

```text
function nested
global
```

`showNested` is defined inside `showLabel`, so its `label` lookup finds the `label` in `showLabel` first. That inner declaration shadows the outer one while inside the function. The final `console.log` is outside `showLabel`, so it uses the outer `label`.

## 5. Exercise: understand `const` bindings and block scope

Output:

```text
Grace
Lin
Grace
```

`const` prevents reassigning the `user` binding, but it does not make the object immutable, so changing its `name` property is allowed. The block declares a separate, block-scoped `user` that shadows the outer binding only inside the braces. After the block, the outer object is still used.
