# Core array methods

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Practice map: transform an array of users into names

```js
const names = users
  .map(({ first, last, middle }) => ({
    last,
    display: [first, middle && `${middle[0]}.`, last].filter(Boolean).join(' '),
  }))
  .filter((u, i, all) =>
    all.findIndex((x) => x.display.toLowerCase() === u.display.toLowerCase()) === i
  )
  .toSorted((a, b) => a.last.localeCompare(b.last, undefined, { sensitivity: 'base' }))
  .map((u) => u.display);
```

The `findIndex` dedupe is O(n²); for large lists, track lower-cased names in a `Set`.

## 2. Practice filter and find on a product list

```js
const inStock = products.filter((p) => p.stock > 0);
const categories = [...new Set(inStock.map((p) => p.category))];

const cheapestPerCategory = categories.map(
  (c) => inStock.filter((p) => p.category === c).toSorted((a, b) => a.price - b.price)[0]
);

const bigDrop = products.find(
  (p) => p.oldPrice && (p.oldPrice - p.price) / p.oldPrice > 0.2
);

const ecoSale = products.filter((p) => ['eco', 'sale'].every((t) => p.tags.includes(t)));
```

## 3. Practice reduce: sum prices and group items by category

Work in paise: `0.1 + 0.2` is `0.30000000000000004`, but `10 + 20` is exactly `30`.

```js
const summary = orders.reduce((acc, { category, name, price }) => {
  const g = (acc[category] ??= { count: 0, totalPaise: 0, items: [] });
  g.count += 1;
  g.totalPaise += Math.round(price * 100);
  g.items.push(name);
  return acc;
}, {});

for (const g of Object.values(summary)) {
  g.total = g.totalPaise / 100;
  g.avg = g.total / g.count;
}

const byCategory = Object.groupBy(orders, (o) => o.category); // groups only; totals come after
```

## 4. Practice some, every and includes

```js
const CLASSES = [/[a-z]/, /[A-Z]/, /\d/, /[^A-Za-z0-9]/];

function validatePassword(pw, banned = []) {
  const failed = [];
  if (pw.length < 12) failed.push('min-length');
  if (!CLASSES.every((re) => re.test(pw))) failed.push('char-classes');
  if (/(.)\1\1/.test(pw)) failed.push('3-repeated');
  if (banned.some((b) => b.toLowerCase() === pw.toLowerCase())) failed.push('banned');
  return failed;
}
```

`includes` uses SameValueZero, where `NaN` equals `NaN`. `indexOf` uses `===`, where `NaN !== NaN`.
