# Lab 5: URL-based access control can be circumvented (Practitioner)

## Impact
Any unauthenticated external user can bypass front-end URL blocking on `/admin`, access the admin panel, and delete arbitrary user accounts (demonstrated by deleting `carlos`).

## Steps to reproduce
1. Request `GET /admin HTTP/2` directly—the front-end blocks it with `403 Forbidden` (`"Access denied"`).
2. Send a normal `GET / HTTP/2` request to **Repeater** and add the `X-Original-URL` header pointing to `/admin`:
   ```http
   GET / HTTP/2
   Host: <lab-host>
   X-Original-URL: /admin
   ```
3. The front-end allows `GET /`, while the back-end routes the request to `/admin` and returns `200 OK` with the admin panel HTML, which includes the delete link `<a href="/admin/delete?username=carlos">Delete</a>`.
4. To delete `carlos`, keep the query parameter on the request line and pass the delete path in `X-Original-URL`:
   ```http
   GET /?username=carlos HTTP/2
   Host: <lab-host>
   X-Original-URL: /admin/delete
   ```
5. The server responds with `302 Found` (`Location: /admin`) and deletes `carlos`.

## Root cause
Access control for `/admin` is enforced only at the front-end proxy based on the request line URL, while the back-end application honors the client-supplied `X-Original-URL` override header to route requests internally—and performs no authentication or authorization check of its own on `/admin` or `/admin/delete`.

## Fix
- Enforce authentication and role-based authorization directly in the back-end application on `/admin` and every sub-endpoint, rather than relying on front-end URL blocking alone.
- Strip or ignore untrusted path-override headers (`X-Original-URL`, `X-Rewrite-URL`) at the front-end proxy and disable support for them in the back-end framework unless strictly required.
- Use `POST`/`DELETE` with CSRF protection for destructive admin actions.

## What I missed
At first I left `/admin` on line 1 (`GET /admin HTTP/2`) while also adding `X-Original-URL: /admin`, so the front-end kept returning `403 Forbidden` before the back-end ever saw the header. I also learned that the exact `/admin/delete?username=carlos` endpoint comes straight from reading the `200 OK` HTML response, and that `X-Original-URL` takes the path while query parameters stay on line 1.
