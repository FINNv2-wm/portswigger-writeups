# Lab 1: Unprotected admin functionality

## Impact
Any unauthenticated user can access the admin panel and delete arbitrary user accounts (demonstrated by deleting `carlos`).

## Steps to reproduce
1. Request `GET /robots.txt` on the lab host. The response discloses the admin path:
   `Disallow: /administrator-panel`
2. Request `GET /administrator-panel` directly without logging in. The admin panel loads with user management controls.
3. Click Delete next to `carlos`, which sends:
   `GET /administrator-panel/delete?username=carlos`
4. The account is deleted without any authentication or authorization check.

## Root cause
The application relies on hiding the admin link from the normal UI instead of enforcing server-side access control on `/administrator-panel` and its sub-endpoints. On top of that, `/robots.txt` publicly discloses the hidden path.

## Fix
- Enforce server-side authentication and role-based authorization (e.g., verify the session belongs to an admin role) on `/administrator-panel` and every action under it, returning `401` or `403` otherwise.
- Change destructive actions like user deletion from `GET` to `POST` (or `DELETE`) with CSRF protection.
- Remove sensitive routes from `/robots.txt`—`robots.txt` is public and never a security control.

## What I missed
I jumped straight into the lab before reading the PortSwigger Access Control section, so I didn't know to check `/robots.txt` first and walked through this one with guidance to learn the Burp + PortSwigger workflow.
