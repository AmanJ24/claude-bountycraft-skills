# Extract: Beyond XSS (aszx87410) - SameSite deep-dive

- **Vuln type / sub-variant:** SameSite bypasses - state-changing GET under Lax, method-override, 2-min default-Lax window, sibling-domain (same-site != same-origin); Grafana CVE-2022-21703.
- **Target type:** Apps relying on SameSite=Lax (default or explicit) as their only CSRF defense; multi-subdomain apps.
- **Recon signal:** Set-Cookie SameSite=Lax/None; a state-changing GET; `_method`/`X-HTTP-Method-Override` honored; a controllable sibling subdomain (XSS/takeover); JSON-only API that dispatches by `strings.Contains(ct,"json")`.
- **Root cause:** SameSite only blocks CROSS-SITE (not same-site/sibling); default-Lax has a ~2-min cross-site-POST window for freshly-set cookies; Lax still allows top-level GET navigation; CORS "simple request" only checks type+subtype, not the MIME parameter.
- **Exploitation steps:** state-change GET -> `location=endpoint`; method-override -> `GET /x?_method=POST`; 2-min window -> auto-submit `<form method=POST>` right after victim login; sibling -> fetch from a same-site subdomain (needs XSS there); Grafana -> `Content-Type: text/plain; application/json` = simple request yet parsed as JSON.
- **Bypasses used:** `_method` override; `text/plain; application/json` (type=text/plain simple request, subtype trick); same-site subdomain foothold; 2-min fresh-cookie window.
- **Impact:** Full CSRF despite SameSite (Grafana: same-site CSRF -> admin actions).
- **Bounty:** n/a (CVE-2022-21703, jub0bs & abrahack).
- **One-line lesson:** SameSite=Lax is partial: state-changing GET, `_method` override, the 2-min window, and any same-site subdomain all defeat it; a `text/plain; <json-param>` content type is a simple request that bypasses the JSON-preflight assumption.
- **Source:** Beyond XSS (Huli/aszx87410) - Same-site cookie, the savior of CSRF? https://aszx87410.github.io/beyond-xss/en/ch4/same-site-cookie/
