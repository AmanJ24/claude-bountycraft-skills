# CORS - normalized tags across extracted notes

## Sub-variant tags
- `origin-reflection` - ACAO echoes the request Origin + ACAC true (01, 02, 03, 06, 07)
- `null-origin-trust` - ACAO:null forged via sandboxed iframe (data:/srcdoc) (01, 02, 03, 04, 06)
- `weak-allowlist-suffix` - trusts origins ENDING in target (evil-target.com) (01, 02, 03, 06)
- `weak-allowlist-prefix` - trusts origins STARTING with target (target.com.evil.com) (01, 02, 03, 06)
- `regex-unescaped-dot` - `examplecom`, `example.computer` (03, 06)
- `parser-char-bypass` - underscore (Chrome/FF) + Safari splitters `}`/`{`/backtick (01, 04)
- `trust-all-subdomains` - *.target.com trusted (02, 05, 06)
- `subdomain-xss-pivot` - XSS on a trusted subdomain reads main API (02, 05)
- `subdomain-takeover-chain` - claim dangling CNAME on a trusted subdomain (06)
- `insecure-protocol-mitz` - http subdomain trusted -> MITM breaks TLS (01, 02)
- `intranet-pivot` / `private-network-access` - any-origin internal read, PNA, victim-as-proxy (01, 02, 04, 06)
- `dns-rebinding` - rebind to 127.0.0.1/0.0.0.0/CNAME-internal (04)
- `xssi-jsonp` - `callback=` -> application/javascript bypasses CORS (04)
- `cache-poisoning-vary-origin` - missing Vary:Origin -> client/server cache XSS (01, 04)
- `wildcard-plus-creds` - `*`+ACAC:true is safe; reflect-workaround is the bug (04, 06)
- `preflight-bypass` - text/plain simple request / method override (06)

## The gate
- `acac-true-required` - ACAC:true is the prerequisite for credentialed reads (exception: intranet/network-location auth) (03, 04)

## Target-surface tags
`api-key-endpoint` `session-token-endpoint` `profile-billing-pii` `wp-json-users` `wallet-backup`
`csrf-token-endpoint` `internal-service` `auth-token-redirect`

## Impact tags
`account-takeover` (01, 05 + token-replay) `pii-theft` `api-key-theft` `user-enumeration` (07)
`internal-recon` `financial-read` `stored-xss-via-cache` `ssrf-internal-read`

## PoC / delivery tags
`xhr-withCredentials` `fetch-credentials-include` `sandboxed-iframe-null` `srcdoc-null`
`exfil-via-location` `exfil-via-image` `curl-origin-probe` `exploit-server`

## Defense tags (prevention/reporting)
`exact-origin-allowlist` `no-reflect-origin` `no-null-trust` `no-subdomain-wildcard` `restrict-protocol`
`vary-origin` `acac-only-when-needed` `csrf-defense-in-depth` `pna-opt-in` `server-side-auth-not-cors`

## Real-world anchors
- Kettle BTC-exchange API-key theft (reflection), Kettle wallet-backup steal (null); Hostinger #3081691
  1-click ATO (subdomain XSS -> token theft, High 7.5); DoD #1092125 wp-json user enum (Medium).

## Cross-skill pointers
- `csrf` (CORS-enabled JSON CSRF with reply-read; CORS is NOT a CSRF defense)
- `xss` (subdomain XSS as the CORS pivot; the trusted origin's XSS posture is the real boundary)
- `ssrf` (intranet pivot / internal read via the victim's browser; DNS rebinding)
- `access-control` (the credentialed endpoint's server-side authz; token replay after theft)
