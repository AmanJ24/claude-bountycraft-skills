# Web Cache Poisoning - normalized tags across extracted notes

## Design-flaw tags (unkeyed inputs)
- `unkeyed-header` - X-Forwarded-Host / X-Host / X-Forwarded-Scheme / X-Forwarded-Server / X-Forwarded-Port (01, 04, 05)
- `unkeyed-path-override` - X-Original-URL / X-Rewrite-URL (Symfony/Zend/Drupal) (01)
- `unkeyed-cookie` (01, 02)
- `chained-unkeyed-inputs` - combine two unkeyed inputs for an exploitable result (01)
- `header-reflected-into-url` - og:image/og:url/canonical/script-src built from the header (01, 04)
- `route-poisoning` / `hidden-route-poisoning` - header used for internal routing (SaaS) (01)
- `dom-based-cache-poisoning` - header controls a JS-read attribute -> poison a fetched resource (01)

## Implementation-flaw tags (cache-key transformations)
- `unkeyed-port` - Host:site:1337 excluded from key -> DoS/XSS (03)
- `unkeyed-query-string` [PRACTITIONER] - whole query excluded (03)
- `unkeyed-query-parameter` [PRACTITIONER] - utm_/analytics param excluded (03)
- `parameter-cloaking` [PRACTITIONER] - `?x=1?excluded=PAYLOAD`; Rails `;` delimiter + last-dup precedence; JSONP callback override (03)
- `fat-get` [PRACTITIONER] - body param overrides query; X-HTTP-Method-Override (03)
- `normalized-cache-key` [PRACTITIONER] - URL-encode normalization makes unencoded-XSS poison match the victim's encoded request (03)
- `cache-key-injection` [EXPERT] - unescaped key delimiter lets a keyed-header client-side vuln be stored (03)
- `internal-fragment-cache` [EXPERT] - app-level keyless fragment cache; one request poisons every page (03)
- `underscore-header-cachekey-bypass` - X_Forwarded_Host collapses to same backend var but unkeyed (04)
- `dynamic-resource-import` - .css/.js reflects query into @import -> CSS exfil / static-CSS poison (03)

## Methodology / tooling tags
`param-miner` `cache-buster` `cache-oracle` `hit-miss-header` (X-Cache/Cache-Status/Age/CF-Cache-Status)
`akamai-x-get-cache-key` `path-normalization-cachebuster` `vary-header` `timed-poison` (Age+max-age)
`regional-cache-targeting` (cdn-cgi/trace colo)

## Impact tags
`stored-xss-mass` `open-redirect` `redirect-to-malware-phishing` `csrf-token-theft` `og-social-hijack`
`cpdos` (DoS) `resource-import-hijack` `every-page-every-user` (internal cache)

## Cross-skill pointers
- `xss` (the reflected payload that WCP distributes; reflected->stored escalation)
- `access-control` / host-header attacks (X-Forwarded-Host also enables password-reset poisoning, routing)
- `ssrf` (X-Forwarded-Host -> server-side fetch to attacker; SHIELD recipe hijack)
- Web Cache DECEPTION = the twin (trick the cache into storing a VICTIM's authenticated page via path
  confusion `/account/wcd.css`); distinct class, noted not covered in depth here.

## Real-world anchors
- Kettle: Red Hat og:image XSS, Unity X-Host import, data.gov DOM-XSS, Mozilla SHIELD redirect,
  HubSpot/Ghost route poisoning, Drupal CVE-2018-14773 nested poisoning; HackerOne #409370 CPDoS $2,500.
