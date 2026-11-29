# Origin validation / allowlist bypasses

When the server does NOT blindly reflect, it validates the Origin somehow. Almost every validation
shortcut is bypassable. Work this list; after each, confirm ACAO reflected your origin AND ACAC is
`true`, then prove a credentialed read.

## 1. Full reflection (test first)
`Origin: https://evil.com` -> `ACAO: https://evil.com`. Done - any origin works.

## 2. Suffix / "ends with" match
Server trusts origins ENDING in `target.com`. Register/use:
- `https://eviltarget.com`, `https://nottarget.com`, `https://attacker-target.com`.
Broken regex tell: `/target\.com$/` (no boundary) matches `eviltarget.com`.

## 3. Prefix / "starts with" match
Server trusts origins STARTING with `https://target.com`. Use a host where it's the prefix:
- `https://target.com.evil.com`, `https://target.com.attacker.net`.
Broken regex: `/^https?:\/\/target\.com/` matches `https://target.com.evil.com`.

## 4. Substring / "contains" match
Server trusts origins CONTAINING `target.com`. Host on `https://target.com.evil.com` or a subdomain
`https://trusted-target.com.attacker.com`.

## 5. Unescaped dot in regex
`.` matches any char, so `/target.com/` matches `targetXcom`, `target-com`, `example.computer`
(contains `example.com`). Register a domain that satisfies the literal-dot-as-wildcard.

## 6. Browser-specific host characters (parser vs string mismatch)
The backend string/regex-checks the host, but the browser treats an attacker suffix as the real
origin boundary. Requires a wildcard DNS `*.attacker.com` so the crafted host resolves to you.
- **Underscore `_` (Chrome & Firefox):** `Origin: https://target.application_.arbitrary.com` passes a
  regex anchored on `target.application`, and the browser's origin is attacker-controlled.
- **Safari splitters:** `https://target.com}.attacker.com`, `https://target.com{.attacker.com`,
  ```https://target.com`.attacker.com```, `https://target.com%60.evil.com` (Kettle's backtick trick -
  URL parsers read the host as `target.com`). Also `https://example.com.{.attacker.com/` family from
  PortSwigger's URL validation bypass cheat sheet.

## 7. localhost / internal names in the allowlist
If `localhost` or an internal host is whitelisted (for dev), try `https://localhostexample.com` or a
host containing it; or reach the real `localhost`/internal via the intranet pivot.

## 8. Whitelisted third-party / dev platforms
Dev platforms are sometimes (temporarily) trusted. Host the PoC ON that platform:
`https://github.io`, `https://stackblitz.com`, `https://codepen.io`, `https://jsfiddle.net`,
`https://fiddle.jshell.net`. Also test any partner/CDN origin you can actually control.

## 9. Protocol downgrade
HTTPS site also trusts `http://sub.target.com`. You can't read it directly, but an active MITM
redirects the victim to the http subdomain and serves a page that fires the credentialed CORS read ->
defeats HTTPS/HSTS/secure-cookies (PortSwigger "trusted insecure protocols" lab; needs network
position, so usually not driveable without a MITM).

## 10. The wildcard+credentials reflect workaround
`ACAO: *` + `ACAC: true` is inert. But developers who "want to allow any origin with credentials"
often reflect the Origin to get around the ban -> `ACAO: https://evil.com` + `ACAC: true` is live.
Seeing a reflect where a `*` was clearly intended is the signal.

## Confirming vs false positive
A real finding = your attacker origin is reflected in ACAO AND ACAC is `true` AND a credentialed
`fetch` actually returns the secret. If ACAC is missing, the browser won't send cookies -> you only
read what you could fetch anyway (unless it's an intranet/network-auth resource). A header probe that
reflects your origin but the endpoint has ACAC `false` or no secret is NOT a reportable CORS bug.
