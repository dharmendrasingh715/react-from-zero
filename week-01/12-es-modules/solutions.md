# ES modules

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Create two files and use named exports/imports

With a cycle (`a.js` imports `b.js`, which imports `a.js`), whichever module evaluates first sees the other's `let`/`const`/`class` exports before they're initialized, giving `ReferenceError: Cannot access 'x' before initialization`. Function declarations are hoisted, so they often work, which hides the bug. Imports are live bindings: importers see later changes to an exported `let`. Fix the cycle by moving the shared code into a third module both can import.

## 2. Use a default export and import it under any name

```js
// cart.js
export default class Cart {}
export const formatPrice = (n) => `₹${n}`;

// usage
import Cart from './cart.js';
import * as cartModule from './cart.js'; // cartModule.default, cartModule.formatPrice
const { default: LazyCart } = await import('./cart.js');
```

Style guides ban default exports because each importer can pick a different name (naming drift), and editor rename and auto-import work less reliably. A default export of a big object of helpers also defeats tree-shaking, because bundlers can't drop the unused properties.
