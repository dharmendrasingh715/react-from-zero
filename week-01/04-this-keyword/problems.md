# The this keyword

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Practice bind, call and apply once each

Implement your own `myBind` that supports partial arguments AND works when the bound function is called with `new` (the new instance should be `this`). Test it against native `bind` with 4 cases.

```js
Function.prototype.myBind = function (thisArg, ...boundArgs) {
  // …
};
```
