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

## 2. Exercise: compare block scope and function scope

Predict the output. Explain why `fromVar` is available after the `if` block, but `fromLet` is not.

```js
function inspectBlock() {
  if (true) {
    var fromVar = "var";
    let fromLet = "let";
  }

  console.log(fromVar);
  console.log(typeof fromLet);
}

inspectBlock();
```

## 3. Exercise: function declarations vs. function expressions

Predict the output of each line. Explain what is available before its declaration or assignment.

```js
console.log(makeMessage());
console.log(typeof buildMessage);

function makeMessage() {
  return "declaration";
}

var buildMessage = function () {
  return "expression";
};

console.log(buildMessage());
```

## 4. Exercise: follow lexical scope and shadowing

Predict the output. For each use of `label`, explain which declaration JavaScript resolves it to.

```js
const label = "global";

function showLabel() {
  const label = "function";

  function showNested() {
    const suffix = "nested";
    console.log(label, suffix);
  }

  showNested();
}

showLabel();
console.log(label);
```

## 5. Exercise: understand `const` bindings and block scope

Predict the output. Explain whether changing `user.name` reassigns the `user` binding, and which `user` is logged inside the block.

```js
const user = { name: "Ada" };
user.name = "Grace";
console.log(user.name);

{
  const user = { name: "Lin" };
  console.log(user.name);
}

console.log(user.name);
```
