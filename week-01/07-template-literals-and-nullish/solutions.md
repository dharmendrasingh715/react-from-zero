# Template literals, ?. and ??

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Build strings with template literals and expressions

```js
const ESC = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' };
const escapeHtml = (v) => String(v).replace(/[&<>"']/g, (c) => ESC[c]);

function html(strings, ...values) {
  let out = strings[0];
  values.forEach((value, i) => {
    const safe = Array.isArray(value) ? value.map(escapeHtml).join('') : escapeHtml(value);
    out += safe + strings[i + 1];
  });
  return out;
}
```

The static `strings` are never escaped. One regex with a lookup replaces each character once, so `&` can't be escaped twice.

## 2. Use optional chaining (?.) on a deeply nested object

```js
function get(obj, path, fallback) {
  const keys = path.replace(/\[(\d+)\]/g, '.$1').split('.').filter(Boolean);
  let current = obj;
  for (const key of keys) {
    current = current?.[key];
    if (current === undefined) return fallback;
  }
  return current;
}
```

Compare with `=== undefined`, never with truthiness, so `0` and `''` are returned as real values.
