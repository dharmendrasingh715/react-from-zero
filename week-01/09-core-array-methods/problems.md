# Core array methods

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Practice map: transform an array of users into names

Given users with `{first, last, middle?}`, map to display names like 'Ada L. Lovelace' (middle initial only if present), deduplicate case-insensitively, and sort by last name with `localeCompare` for accented names like 'Émile'. One chain, no mutation.

## 2. Practice filter and find on a product list

Given 50 products, return: cheapest in-stock product per category, the first product whose price drops more than 20% vs `oldPrice`, and products matching ALL tags in `['eco','sale']`. Use filter/find/every only — no for loops.

## 3. Practice reduce: sum prices and group items by category

With one `reduce`, turn an orders array into the shape below, handling floating-point money correctly (work in paise/cents). Then reimplement it with `Object.groupBy` and compare.

```js
{
  [category]: { count, total, avg, items: [names] }
}
```

## 4. Practice some, every and includes

Write `validatePassword(pw)` returning a list of failed rules using some/every/includes: min 12 chars, at least one of each class, no 3 repeated chars in a row, not in a banned list (case-insensitive). Explain why `[NaN].includes(NaN)` is true but `indexOf` returns -1.
