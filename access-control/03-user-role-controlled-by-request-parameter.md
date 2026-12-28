# Lab 3: User role controlled by request parameter

## Impact
Any authenticated regular user can escalate their privileges to administrator by modifying a client-side cookie, gain access to `/admin`, and delete arbitrary user accounts (demonstrated by deleting `carlos`).

## Steps to reproduce
1. Log in as the standard user `wiener` (`POST /login`). The server sets both a `session` cookie and an `Admin=false` cookie.
2. Inspect an authenticated request in Burp's HTTP history (such as `GET /my-account?id=wiener`) or open browser DevTools → **Application → Cookies**:
   `Cookie: Admin=false; session=<session-token>`
3. Change `Admin=false` to `Admin=true` (either in Burp Repeater or in browser DevTools followed by a page refresh).
4. Request `GET /admin` with `Cookie: Admin=true; session=<session-token>` (or click the newly visible **Admin panel** link). The admin panel loads.
5. Delete `carlos` by requesting:
   `GET /admin/delete?username=carlos` with `Cookie: Admin=true; session=<session-token>`.

## Root cause
The server trusts a user-controllable cookie (`Admin=true`) to make authorization decisions instead of looking up the user's role server-side from their authenticated session.

## Fix
- Store and verify user roles strictly server-side (tied to the authenticated session ID in the backend store or a cryptographically signed, server-verified token—never a plain boolean cookie).
- Enforce server-side role checks on `/admin` and every administrative endpoint, returning `403 Forbidden` for non-admin sessions.
- Use `POST`/`DELETE` with CSRF protection for destructive actions like deleting users.

## What I missed
At first I sent the pre-login `GET /my-account` request to Repeater instead of a post-login request (`GET /my-account?id=wiener`), so the `Admin=false` cookie wasn't present yet. Once I grabbed the post-login request (and expanded Cookies in DevTools), changing `Admin=false` to `Admin=true` unlocked `/admin` immediately.
