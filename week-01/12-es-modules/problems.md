# ES modules

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Create two files and use named exports/imports

Create a `math/` folder with 3 modules and an `index.js` barrel. Introduce a circular import between two modules, observe the `undefined`/TDZ error, explain why ES modules are live bindings, and fix the cycle.

## 2. Use a default export and import it under any name

Export a default class plus named helpers from one file. Import it in 3 ways (default, `* as ns`, dynamic `import()`), and explain why many style guides ban default exports (refactoring, tree-shaking, naming drift).
