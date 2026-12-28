# Lab 4: User role can be modified in user profile

## Impact
Any authenticated regular user can elevate their own account to administrator (`roleid: 2`) via mass assignment on the profile email-update endpoint, gain access to `/admin`, and delete arbitrary user accounts (demonstrated by deleting `carlos`).

## Steps to reproduce
1. Log in as the standard user `wiener` (`POST /login`) and open **My Account**.
2. Submit an email change normally (e.g., `wiener@example.com`). Inspect the resulting `POST /my-account/change-email` request and response in Burp's HTTP history.
3. Observe that the JSON response returns user profile attributes including `"roleid": 1`.
4. Send `POST /my-account/change-email` to **Repeater** and add `"roleid": 2` to the JSON request body:
   ```json
   {
     "email": "wiener@example.com",
     "roleid": 2
   }
   ```
5. Click **Send**. The response confirms `"roleid": 2` was saved to the user's profile.
6. Refresh the site or request `GET /admin` as `wiener`—the admin panel is now accessible.
7. Delete `carlos` via `GET /admin/delete?username=carlos`.

## Root cause
The `/my-account/change-email` endpoint blindly binds all properties from the client-supplied JSON request body directly to the user record (mass assignment), allowing users to overwrite privileged fields like `roleid` that should never be user-editable.

## Fix
- Explicitly allowlist only the fields a user is permitted to modify on `/my-account/change-email` (i.e., `email` only) and ignore or reject any unexpected fields like `roleid`.
- Separate privileged user-management fields (`roleid`, `isAdmin`, permissions) from profile-update DTOs/schemas.
- Use `POST`/`DELETE` with CSRF protection for destructive admin actions like user deletion.

## What I missed
I used the explanation video on this one. I knew I was looking for a role field to change to `2`, but I didn't think to submit the normal email-update form first to see the `POST /my-account/change-email` JSON traffic, and I wasn't sure of the exact JSON syntax (`"roleid": 2`) to inject into the request body. Takeaway: always exercise every form and button on a page normally first while watching HTTP history, and look for extra fields echoed in JSON responses that can be injected back into requests.
