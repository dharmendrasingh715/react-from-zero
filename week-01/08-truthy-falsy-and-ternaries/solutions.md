# Truthy/falsy, &&, || and ternaries

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Practice short-circuit && and || on 5 examples

- `0 || null || 'a'` → `'a'` (returns the first truthy value)
- `0 && 'x'` → `0` (returns the first falsy value)
- `'' ?? 'd'` → `''` (`??` only skips `null` and `undefined`)
- `null?.x ?? 0 || 5` → **SyntaxError**: you can't mix `??` with `||` without parentheses. `(null?.x ?? 0) || 5` is `5`.
- With `a = 0`: `a ||= b` sets `a` to `b`; `a ??= b` leaves `a` as `0`.

The port bug: `0 || 3000` is `3000`, so port 0 can never be chosen. Fix: `config.port ?? 3000`.

## 2. Rewrite 3 if/else blocks as ternaries

```js
const grade = (s) => (s >= 90 ? 'A' : s >= 75 ? 'B' : s >= 60 ? 'C' : 'F');

const BANDS = [[90, 'A'], [75, 'B'], [60, 'C'], [-Infinity, 'F']];
const gradeFromTable = (s) => BANDS.find(([min]) => s >= min)[1];
```

A flat chain that only nests in the 'else' branch, one condition per line, is readable. It becomes a smell when both branches nest, when conditions have side effects, or when the thresholds are data that will change (use the table).
