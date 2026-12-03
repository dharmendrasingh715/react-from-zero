# let/const vs var, scope & hoisting

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Exercise: predict the output of 5 scope/hoisting snippets

Without running it, predict the output of the code below. Explain every line, including which one throws and why, then fix the `var` loop in 3 different ways.

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));
}

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j));
}

console.log(typeof f, typeof g);
function f() {}
var g = function () {};

{
  console.log(h);
  let h = 1;
}
```
