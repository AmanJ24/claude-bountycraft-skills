# Rocket.Chat: blind NoSQLi -> RCE (CVE-2021-22910, H1 #1130874)

- **Vuln type / sub-variant:** post-auth blind NoSQLi via `$where` oracle; chains to admin ATO -> RCE.
- **Target type:** `users.list` API (`query` URL param), `users.autocomplete` (`selector`); MongoDB `users` collection.
- **Recon signal:** a `query`/`selector` param JSON-decoded into the Mongo filter; restricted output fields but unrestricted query.
- **Root cause:** the custom query is not validated/sanitized (operators not allowlisted) - even though returned fields are restricted, `$where` leaks any field of any doc.
- **Exploitation steps:**
  1. `$where` boolean oracle: `{"$where":"this.roles.includes('admin') && /^A/.test(this.services.password.reset.token)"}` - matching admin returned iff guess correct -> extract reset token char-by-char.
  2. Chain: leak admin email -> request password reset -> leak reset token (+ TOTP/2FA) -> reset admin password = **admin ATO**.
  3. As admin: create an **incoming webhook with a script** (runs server-side, no boundary) -> **RCE as `rocketchat`** (uid 65533).
- **Bypasses used:** blind char-by-char via `$where` + regex; the fix's flawed `/^$/.test(key)` sanitizer (`$`=end-of-input in regex, so only empty keys stripped, `$where` passes) - bypass fixed by `key.startsWith('$')`.
- **Impact:** admin account takeover -> RCE -> full control of instance + DB + stored external creds. High 8.8. CVE-2021-22910.
- **Bounty:** not stated (SonarSource; CVE assigned).
- **Lesson / pattern:** a "restricted-output" API is still fully exploitable via a BLIND `$where` oracle (leak any field). NoSQLi chains to RCE through app features that run server-side scripts (webhooks). Operator-key sanitizers written as regex are a classic bypass - `startsWith('$')`. Error-message leakage was a second exfil channel (generalize DB errors).
- **Source:**
  - Title: Post-Auth Blind NoSQL Injection in users.list leads to RCE
  - Author: SonarSource / Rocket.Chat
  - URL: https://hackerone.com/reports/1130874
  - Date: 2021-03-19 (disclosed 2021-07-31)
  - Disclosed report: https://hackerone.com/reports/1130874 (CVE-2021-22910)
  - Raw file: `sources/nosqli/14-h1-rocketchat-nosqli-rce.md`
