# Spread & rest operators

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Copy and merge arrays with spread

Write `mergeUnique(...arrays)` that merges any number of arrays of objects by `id`, keeping the LAST occurrence but preserving the FIRST position, without mutating inputs. Prove inputs are untouched with Object.freeze.

## 2. Copy and merge objects with spread (override a key)

Write `deepMerge(target, source)` that merges nested plain objects (arrays replaced, not merged) without mutating either argument. Show why plain spread fails for the objects below, and handle `null` and `Date` values correctly.

```js
const a = { settings: { theme: 'dark', font: 14 } };
const b = { settings: { font: 16 } };

{ ...a, ...b } // why is `theme` lost?
```

## 3. Use rest parameters to collect function arguments

Write `pipe(...fns)` and `curry(fn)` (using `fn.length` and rest params) so that every line below works.

```js
const add3 = curry((a, b, c) => a + b + c);
add3(1)(2, 3); // 6
add3(1)(2)(3); // 6

pipe(curry(add)(1), double)(5);
```
