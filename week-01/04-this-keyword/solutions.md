# The this keyword

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Practice bind, call and apply once each

```js
Function.prototype.myBind = function (thisArg, ...boundArgs) {
  const fn = this;
  function boundFn(...args) {
    const allArgs = [...boundArgs, ...args];
    return new.target
      ? Reflect.construct(fn, allArgs, new.target) // called with new: ignore thisArg
      : fn.apply(thisArg, allArgs);                // normal call
  }
  if (fn.prototype) boundFn.prototype = Object.create(fn.prototype); // arrows have none
  return boundFn;
};
```

Test cases: `this` binding, partial args, `new` creating an instance of the original function, and `instanceof` working for both the original and the bound function. Also try it on an arrow function, which has no `prototype`.
