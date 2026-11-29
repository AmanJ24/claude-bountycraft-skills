# Extract: H1 #1092125 - DoD WordPress wp-json CORS -> user enumeration

- **Vuln type / sub-variant:** Origin reflection / any-origin CORS on a WordPress REST API -> info disclosure.
- **Target type:** WordPress `/wp-json/wp/v2/users/` on a DoD site.
- **Recon signal:** `/wp-json/` returns user data; the API reflects/allows arbitrary origins (two-way cross-origin read).
- **Root cause:** CORS misconfig allowing any third-party origin to fetch the response (no allowlist).
- **Exploitation steps:** host an HTML page that `XHR withCredentials` GETs `/wp-json/wp/v2/users/` and displays the response -> any site reads the WordPress user IDs/usernames in-session.
- **Bypasses used:** none (any origin allowed).
- **Impact:** User enumeration (IDs, names, login usernames) -> feeds credential attacks. Severity Medium (low-sensitivity data; same misconfig on a token/PII endpoint = High/Critical).
- **Bounty:** hidden (DoD VDP).
- **One-line lesson:** WordPress `wp-json/wp/v2/users` + any-origin CORS is a reliable user-enumeration finding; severity scales with the sensitivity of the readable endpoint. Fix = exact-domain allowlist, never wildcard/reflect.
- **Source:** HackerOne #1092125 (whoisbinit / U.S. Dept of Defense). https://hackerone.com/reports/1092125
