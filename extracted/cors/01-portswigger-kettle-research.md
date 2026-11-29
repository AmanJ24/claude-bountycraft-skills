# Extract: PortSwigger Research - Kettle, CORS for Bitcoins and bounties (foundational)

- **Vuln type / sub-variant:** Origin reflection, null-origin trust, URL-parser breaking, suffix/prefix allowlist, insecure-protocol + subdomain trust (TLS break), intranet pivot, Vary:Origin cache poisoning.
- **Target type:** APIs returning secrets (API keys, wallet backups, CSRF tokens) with `ACAC: true`.
- **Recon signal:** Response has `Access-Control-*` headers but no fixed origin (server generates ACAO from input); CORS headers appear only when the request carries `Origin`.
- **Root cause:** CORS can't express multiple origins or `*.sub` wildcards, and `*`+creds is forbidden -> devs reflect the request Origin programmatically.
- **Exploitation steps:** send a crafted/allowed Origin; if reflected + `ACAC: true`, `fetch`/XHR `withCredentials=true` the secret endpoint and exfiltrate the response to attacker.
- **Bypasses used:** suffix `definitelynotadvisor.com`; prefix `https://btc.net.evil.net`; null via `<iframe sandbox src="data:text/html,...">`; Safari parser `http://example.com%60.hackxor.net` -> Origin host read as `example.com`; underscore `_` works on Chrome/Firefox.
- **Impact:** Steal private API key -> lock user out (enable 2FA) + transfer BTC; steal encrypted wallet backups -> offline brute force. Null MORE dangerous than `*` (wildcard+creds exception doesn't apply to null). Cache poisoning -> stored/client XSS.
- **Bounty:** multiple (bug-bounty sites); one patched in 20 min.
- **One-line lesson:** The single most common CORS vuln is reflecting the request Origin with `ACAC: true`; a response with `Access-Control-*` but no fixed origin is the tell, and `null` is the most dangerous trusted value.
- **Source:** PortSwigger Research - James Kettle, Exploiting CORS misconfigurations for Bitcoins and bounties. https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties
