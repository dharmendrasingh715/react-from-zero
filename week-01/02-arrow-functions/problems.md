# Arrow functions & default parameters

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Convert 5 regular functions to arrow functions

Convert this object to arrow functions where it's safe. Some must NOT become arrows: identify which ones and explain why (`this`, `arguments`, `new`). Then make the timer actually work.

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(function () {
      this.seconds++;
    }, 1000);
  },
  reset: function () {
    this.seconds = 0;
  },
  log() {
    return arguments.length;
  },
};
```

## 2. Practice implicit returns, incl. returning an object ({ })

Write a one-expression arrow `toEntries` that uses `reduce` with an implicit object return to turn the input below into the output shape. Then explain why the last line returns `undefined` values, and fix it without adding a `return` statement.

```js
// input
[{ id: 1, name: 'a' }, /* … */]

// expected output
{ 1: { name: 'a', slug: 'A' }, /* … */ }

// why is every item undefined?
ids.map(id => { id })
```

## 3. Write functions that use default parameter values

Implement this signature, where `timeout` defaults based on `retries`. Show that passing `undefined` triggers a default but `null` doesn't, and that calling it with no second argument doesn't crash.

```js
function createRequest(
  url,
  { method = 'GET', headers = {}, retries = 3, timeout = retries * 1000 } = {}
) {
  // …
}
```

## 4. Use lexical `this` in a callback

Rewrite the `forEach` callback as an arrow function and remove the explicit `thisArg`. Explain why `add` should remain a method, and predict the final output.

```js
const counter = {
  total: 0,
  add(values) {
    values.forEach(function (value) {
      this.total += value;
    }, this);
  },
};

counter.add([2, 3]);
console.log(counter.total);
```

## 5. Fix an arrow function that returns `undefined`

Predict the output, then fix `labelScore` so it returns `"pass"` for scores of 50 or more and `"retry"` otherwise. Use either an expression body or explicit `return` statements.

```js
const labelScore = (score) => {
  score >= 50 ? "pass" : "retry";
};

console.log(labelScore(72));
console.log(labelScore(30));
```

## 6. Use a default arrow callback

Complete `transformAll` so it applies `transform` to every value. By default, trim each string. Predict the output for each call.

```js
const transformAll = (values, transform = (value) => value.trim()) => {
  // …
};

console.log(transformAll(["  red ", " blue  "]));
console.log(transformAll(["red", "blue"], (value) => value.toUpperCase()));
console.log(transformAll([" red "], undefined));
```
