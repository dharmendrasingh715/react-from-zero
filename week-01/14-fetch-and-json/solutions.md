# fetch API & JSON

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Fetch data from a free public API (e.g. JSONPlaceholder)

```js
const API = 'https://jsonplaceholder.typicode.com';
const signal = AbortSignal.timeout(3000);

const [posts, users] = await Promise.all([
  fetch(`${API}/posts`, { signal }).then((r) => r.json()),
  fetch(`${API}/users`, { signal }).then((r) => r.json()),
]);

const usersById = new Map(users.map((u) => [u.id, u]));
const withAuthor = posts.map((p) => ({ ...p, authorName: usersById.get(p.userId)?.name }));

const postsByUser = Object.groupBy(posts, (p) => p.userId);
const top3 = users
  .toSorted((a, b) => (postsByUser[b.id]?.length ?? 0) - (postsByUser[a.id]?.length ?? 0))
  .slice(0, 3);
```

Every JSONPlaceholder user has 10 posts, so it's a tie; the stable sort keeps the original order.

## 2. Parse JSON and handle a non-OK response status

```js
class HttpError extends Error {
  constructor(status, body) {
    super(`HTTP ${status}`);
    this.name = 'HttpError';
    this.status = status;
    this.body = body;
  }
}

async function fetchJSON(url, options) {
  const res = await fetch(url, options);
  const text = await res.text(); // 204 → ''
  let body = null;
  if (text) {
    try {
      body = JSON.parse(text);
    } catch {
      if (res.ok) throw new Error(`Expected JSON from ${url}, got: ${text.slice(0, 80)}`);
      body = text; // error pages are often HTML
    }
  }
  if (!res.ok) throw new HttpError(res.status, body);
  return body;
}
```

`fetch` only rejects on network failure; a 404 or 500 resolves normally, so you must check `res.ok` yourself.

## 3. Send a POST request with a JSON body

```js
let inFlight = null;

function createPost(data) {
  inFlight ??= fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  })
    .then((r) => r.json())
    .finally(() => {
      inFlight = null;
    });
  return inFlight;
}
```

A second click while the first request is pending gets the same promise, so the Network tab shows one request.
