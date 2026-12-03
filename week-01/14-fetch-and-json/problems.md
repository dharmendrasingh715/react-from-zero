# fetch API & JSON

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Fetch data from a free public API (e.g. JSONPlaceholder)

Fetch all posts AND all users from JSONPlaceholder in parallel, join them so each post has `authorName`, and return the 3 users with the most posts. Add a 3-second timeout using AbortSignal.timeout.

## 2. Parse JSON and handle a non-OK response status

Write `fetchJSON(url)` that throws a custom `HttpError` with `status` and parsed body for non-2xx, handles empty 204 responses, and handles a server returning invalid JSON with a clear message. Test against 200, 204, 404 and a text/html response.

## 3. Send a POST request with a JSON body

POST a new post to JSONPlaceholder with correct headers, then implement 'idempotent submit': double-clicking the submit button must send only ONE request (in-flight dedupe). Show both requests' timings in the Network tab.
