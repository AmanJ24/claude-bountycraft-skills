# PortSwigger Research - James Kettle, Practical Web Cache Poisoning (foundational)
Source: https://portswigger.net/research/practical-web-cache-poisoning
Author: James Kettle (@albinowax) | 2018-08-09 (updated 2025)
Scraped: 2026-11-29

## Core concepts
A web cache sits between user and server, saving/serving copies of responses. It decides equivalence
via the **cache key** (a subset of the request - typically the request line + `Host`). Components NOT
in the key are **unkeyed**. Any difference in the response triggered by an unkeyed input may be stored
and served to other users. `Vary` can key extra headers but is used weakly / ignored by CDNs
(Cloudflare ignores it).

**Goal:** send a request that produces a harmful response, get it stored in the cache, served to all.

## Methodology
1. **Identify unkeyed inputs** (Param Miner: guesses header/cookie names, observes response effect).
2. **Assess damage** the input can do.
3. **Get it cached** (depends on file extension, content-type, route, status, response headers).
Always use a **cache-buster** (unique query param, e.g. `?cb=$randomplz`) so you don't poison real
users while testing; verify a hit by re-sending WITHOUT the malicious header / fetching the URL in a
clean browser.

## Key unkeyed headers
`X-Forwarded-Host`, `X-Host`, `X-Forwarded-Scheme`, `X-Forwarded-Server`, `X-Original-URL`,
`X-Rewrite-URL` (override path), plus odd ones (`translate`, `bucket`, `path_info`). X-Original-URL /
X-Rewrite-URL come from Symfony/Zend -> huge number of PHP apps (Drupal) support them unwittingly
(also great for WAF/auth bypass: `X-Original-URL: /admin`).

## Case studies (technique catalogue)
- **Basic poisoning (Red Hat):** `X-Forwarded-Host` reflected into an `og:image` meta URL ->
  `X-Forwarded-Host: a."><script>alert(1)</script>` -> cached XSS (Akamai cached despite `no-cache`).
- **Timed poisoning (Unity):** `X-Host` -> script import; use `Age` + `max-age` headers to send the
  payload the exact second the cache expires so the homepage caches it.
- **Selective poisoning (Fastly):** `Vary: User-Agent` -> poison only targets with a given UA (target
  a specific person / hide from the monitoring team).
- **DOM poisoning (data.gov):** `X-Forwarded-Host` controls a `data-site-root` attr that JS uses to
  fetch i18n data; point it at your server, serve a translation file with `{"Show more":"<svg
  onload=alert(1)>"}` -> stored DOM XSS for anyone who sees "Show more".
- **Hijacking Mozilla SHIELD:** `X-Forwarded-Host` fooled normandy.cdn.mozilla.net into returning
  attacker recipe URLs -> redirect tens of millions of Firefox users.
- **Route poisoning (HubSpot/Ghost):** `X-Forwarded-Server`/`X-Forwarded-Host` used for internal
  routing -> register on the SaaS, host a payload, serve it on the victim domain (cached by CF).
- **Chaining unkeyed inputs:** `X-Forwarded-Host` (overrides cookie domain) + `X-Forwarded-Scheme`
  (triggers a redirect) -> combined into `Location: https://attacker.com/en` -> steal CSRF tokens.
- **Open Graph hijacking:** `X-Forwarded-Host` -> `og:url` override -> social-share content hijack;
  used /cdn-cgi/trace (colo) to find the specific regional CF cache Facebook hits.
- **Internal + nested cache poisoning (Drupal):** `X-Original-URL` swaps paths; Drupal's internal
  cache also keys the query string from X-Original-URL -> override query; + a Drupal open redirect
  (`?destination=https://evil.net\@site/`) -> persistent redirect hijack of JS imports, two-stage
  internal->external cache poisoning -> malware download / stored XSS (CVE-2018-14773 / SA-CORE-2018-005).

## Common pitfall (2021)
Works in Burp but not an unproxied browser = the request differs in a KEYED part. Causes: Param Miner
cachebuster, or `Accept-Encoding` is in the cache key (Burp rewrites it). Match the keys.

## Defense
Disable caching (most robust) / cache only truly-static; don't take input from headers/cookies; audit
every page with Param Miner for unkeyed inputs; strip or key the input; don't accept fat GET; patch
"unexploitable" client-side XSS (cache quirks may make it exploitable).
```
