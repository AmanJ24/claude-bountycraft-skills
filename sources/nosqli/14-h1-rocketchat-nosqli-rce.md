---
title: "Post-Auth Blind NoSQL Injection in the users.list API leads to Remote Code Execution"
author: SonarSource / Rocket.Chat
url: https://hackerone.com/reports/1130874
date_published: 2021-03-19 (disclosed 2021-07-31)
date_scraped: 2026-11-28
platform: hackerone
disclosed_report: https://hackerone.com/reports/1130874
bounty: not stated (CVE-2021-22910, High 8.8)
vuln_class: nosqli
---

<!-- Raw scraped text below (trimmed to report + key comments; disclosure logistics removed). Candidate #14. The canonical NoSQLi->RCE chain + the flawed-regex sanitizer bypass. -->

# Rocket.Chat users.list blind NoSQLi -> RCE (CVE-2021-22910, High 8.8)

**Sink:** the `users.list` API endpoint takes a custom query via the `query` URL parameter. Returned FIELDS are restricted, but the query itself is not validated/sanitized -> blind NoSQLi that can leak any field of any document in the `users` collection.

**Technique - `$where` boolean oracle:** check if the admin's reset token starts with 'A':
```json
{"$where":"this.roles.includes('admin') && /^A/.test(this.services.password.reset.token)"}
```
Response contains the matching admin user when the guess is correct, else no users. Repeat for all chars + positions to extract the full token. (Post-auth: needs a normal non-admin account.)

**Full chain -> RCE:**
1. Leak the target (admin) user's email address.
2. Request a password reset for the admin.
3. Leak the password reset token (char-by-char via the `$where` oracle).
4. Leak the TOTP 2FA secret / email 2FA token hash if present.
5. Reset the admin's password using the leaked token (+ 2FA) -> **admin account takeover**.
6. As admin, create an **incoming webhook with a script** - the script runs on the server with no security boundary -> **RCE as the `rocketchat` user** (`whoami` -> rocketchat, uid=65533).

Impact: admin ATO -> RCE -> full control of the instance + DB + any external systems whose creds are in settings (confidentiality/integrity/availability).

**A second sink + error-based variant:** `users.autocomplete` takes a `selector` param, JSON-decoded, whose `conditions` property is merged into the query allowing full override -> same `$where` abuse. Also an error-based exfil variant: DB error messages leaked in API responses expose values (fix: replace with generalized errors).

**The flawed-regex sanitizer bypass (lesson):** the `clean()` function stripping forbidden operators used `/^$/.test(key)` to reject keys starting with `$`. BUG: in a regex `$` means END OF INPUT, not a literal `$`. So `/^$/` only matches EMPTY keys - keys starting with `$` (like `$where`) pass through. Fix: use `key.startsWith('$')`, not a regex.

**Suggested mitigation:** allowlist MongoDB operators (especially top-level `$where`); allowlist query-able fields; audit every endpoint using `parseJsonQuery()`; generalized error messages.

**Generalizable lesson:** a "restricted output" API is still fully exploitable via a BLIND `$where` oracle (leak any field char-by-char), and NoSQLi chains to RCE through app features that run server-side scripts (webhooks). Operator-key sanitizers written with regex (`/^$/`, naive `$` checks) are a classic bypass - use `startsWith('$')`.
