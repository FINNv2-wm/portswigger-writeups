# Lab 2: Unprotected admin functionality with unpredictable URL

## Impact
Any unauthenticated user can discover the obfuscated admin panel URL from client-side JavaScript, access the admin panel directly, and delete arbitrary user accounts (`carlos`).

## Steps to reproduce
1. Load the lab homepage (`GET /`) and view the page source (`Ctrl + U`, or inspect the `GET /` response in Burp's HTTP history).
2. In the inline `<script>` block, locate the hardcoded admin panel path (e.g., `/admin-<random-id>`).
3. Request `GET /admin-<random-id>` directly without logging in. The admin panel loads.
4. Click Delete next to `carlos`, sending:
   `GET /admin-<random-id>/delete?username=carlos`
5. The user account is deleted with no authentication or authorization check.

## Root cause
The application relies on security by obscurity (an unpredictable URL) instead of server-side access control, and leaks that URL in client-side JavaScript delivered to every visitor—even when `isAdmin` is `false`.

## Fix
- Enforce server-side authentication and admin role checks on the admin panel and all admin endpoints; never rely on an unguessable URL for access control.
- Do not render or send admin routes, logic, or UI construction scripts to non-admin users.
- Use `POST`/`DELETE` with CSRF protection for destructive admin actions instead of `GET`.

## What I missed
I knew to look in the JavaScript right away, but I used the browser's View Page Source instead of finding the `GET /` response in Burp's HTTP history. Next lab I'll add the lab host to Burp's Target Scope and filter HTTP history to in-scope items first so Burp is easier to read.
