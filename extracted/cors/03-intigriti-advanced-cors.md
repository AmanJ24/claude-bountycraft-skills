# Extract: Intigriti - advanced CORS misconfiguration exploitation

- **Vuln type / sub-variant:** Origin reflection / contains-check, weak regex bypass, null origin (srcdoc), whitelisted dev-platforms, CORS->SSRF (internal read).
- **Target type:** `api.example.com/api/account/billing` and similar credentialed JSON APIs.
- **Recon signal:** Send a likely-trusted Origin; check for CORS reflection AND whether `ACAC: true`. `ACAC: false`/absent -> usually no realistic exploit (get a credentialed PoC before reporting).
- **Root cause:** Dev validates only PART of the origin (contains/regex) instead of an exact allowlist.
- **Exploitation steps:** host PoC on `trusted-origin.attacker.com` (contains-check) or forge null via sandboxed `srcdoc` fetch(credentials:'include') and exfil base64; for internal-only resources, read them via the victim's browser without ACAC (network location = trust).
- **Bypasses used:** regex payload list: `example.com.attacker.com`, `example.computer`, `examplecom` (unescaped `.`), `localhostexample.com`, `subdomain-takeover.example.com`, `example.com%.attacker.com`, `example.com@.attacker.com`, ``example.com`.attacker.com`` (Safari); dev platforms github.io/stackblitz/codepen/jsfiddle.
- **Impact:** Sensitive info disclosure up to ATO; SSRF into internal hosts.
- **Bounty:** n/a (guide).
- **One-line lesson:** `ACAC: true` makes or breaks the attack; a "contains the trusted origin" check is defeated by `trusted.attacker.com`, and a sandboxed `srcdoc` forges `null`.
- **Source:** Intigriti - CORS: complete guide to exploiting advanced CORS misconfiguration. https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-cors-misconfiguration-vulnerabilities
