# DOM events

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Add a click listener and read the event object

Build a page with nested divs and log `target`, `currentTarget` and `eventPhase` for every listener when you click the innermost one. Add the two listeners below and predict the exact log order.

```js
outer.addEventListener('click', log, { capture: true });
middle.addEventListener('click', log, { once: true });
```

## 2. Use preventDefault on a form submit

Build a vanilla form that validates on submit with preventDefault, but still lets the native browser validation (required, type=email) run first. Explain the difference between `submit` event, `button click`, and `form.requestSubmit()` vs `form.submit()`.

## 3. Implement event delegation on a list

Build a 1,000-item list with edit/delete/move-up buttons using ONE listener on the `<ul>`, handling clicks on icons inside buttons (use `closest`). Items added later must work without re-binding.
