# DOM events

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Add a click listener and read the event object

Order for a click on the innermost div: capture listeners from the outside in (`eventPhase` 1), then the target's own listeners (phase 2), then bubbling listeners from the inside out (phase 3). `target` is always the innermost div; `currentTarget` is the element whose listener is running. The `{ once: true }` listener fires on the first click only.

## 2. Use preventDefault on a form submit

Native validation runs before the `submit` event, so an invalid form never fires it.

```js
form.addEventListener('submit', (e) => {
  e.preventDefault(); // stop the page reload
  const data = new FormData(form);
  if (!customRulesPass(data)) return showErrors();
  send(data);
});
```

A submit-button click and `form.requestSubmit()` both run validation and fire `submit`. `form.submit()` skips validation AND the `submit` event.

## 3. Implement event delegation on a list

```js
list.addEventListener('click', (e) => {
  const button = e.target.closest('button[data-action]');
  if (!button || !list.contains(button)) return;

  const li = button.closest('li');
  const { action } = button.dataset;

  if (action === 'delete') li.remove();
  if (action === 'up') li.previousElementSibling?.before(li);
  if (action === 'edit') startEditing(li);
});
```

`closest` handles clicks on the icon inside the button. Items added later work automatically because the listener is on the `<ul>`.
