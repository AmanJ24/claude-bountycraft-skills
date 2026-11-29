# Recognizing CORS misconfigurations and their surfaces

## The two headers that decide everything
- **`Access-Control-Allow-Origin` (ACAO)** - which single origin may READ the response. Valid values:
  an exact origin, `null`, or `*`. NOT a list, NOT `*.site.com` (no browser supports those - which is
  exactly why devs reflect the Origin instead).
- **`Access-Control-Allow-Credentials` (ACAC)** - `true` lets the cross-origin read carry the victim's
  cookies / `Authorization` header / TLS client cert. **This is the exploit gate.** `ACAO: *` +
  `ACAC: true` is forbidden by browsers (credentials never sent), so a dangerous config always names a
  specific origin - usually the reflected one.

## The decision tree (what to read off a probe)
Send `Origin: https://evil.com` to a secret-returning endpoint and look at the response:
- ACAO == `https://evil.com` and ACAC `true` -> **origin reflection**, immediately exploitable.
- ACAO == `null` (after sending `Origin: null`) and ACAC `true` -> **trusted null**.
- ACAO reflects a crafted origin that only *contains/ends-with/starts-with* the real domain ->
  **weak allowlist** (go to origin-validation-bypasses).
- ACAO fixed to the real site regardless of input -> likely safe for reflection; check subdomain trust
  and `null`.
- `ACAO: *` with NO ACAC -> only interesting for **intranet / network-auth** resources.
- CORS headers present ONLY when you send `Origin` (gone without it) -> server generates ACAO from
  input (strong reflection signal even if it currently echoes the real site).

## Fast probe set (curl)
```
for o in "https://evil.com" "null" "https://target.com.evil.com" "https://eviltarget.com" \
         "https://sub.target.com" "http://target.com" "https://target.com%60.evil.com"; do
  echo "== $o"; curl -sI -H "Origin: $o" https://target/api/sensitive | grep -i 'access-control'
done
```
In Burp, use the CORS scanner / add the `Origin` header to any request and watch ACAO/ACAC in the
response.

## Where sensitive, credentialed endpoints live
- JSON/REST/GraphQL APIs returning per-user data: `/api/user/profile`, `/api/account/billing`,
  `/api/requestApiKey`, `/me`, `/settings`, `/api/keys`, `/graphql`.
- WordPress `/wp-json/wp/v2/users` (user enumeration), other framework default APIs.
- SSO/OAuth token endpoints; "export my data"; anything returning an API key, session token, or CSRF
  token (reading the CSRF token cross-origin then feeds a CSRF attack).
- Internal/admin dashboards reachable from an employee browser (intranet pivot).

## Prioritize by what's readable
The value is the secret you can read and REPLAY:
- long-lived **API key / auth token** -> account takeover (replay it) - highest.
- **session blob / CSRF token** -> ATO / CSRF chain.
- **PII** (email/address/phone/payment) -> data theft.
- **public-but-enumerable** data (usernames) -> recon (Medium).

## Trust surfaces beyond the API itself
CORS is one of several "which origin do we trust" lists. The same subdomain often appears in the
**CORS allowlist, the OAuth/redirect allowlist, and postMessage origin checks**. Enumerate the app's
subdomains; a weak (third-party-hosted, XSS-able, or takeover-able) one is the lever for the
subdomain-trust variant (null-and-subdomain-trust.md).
