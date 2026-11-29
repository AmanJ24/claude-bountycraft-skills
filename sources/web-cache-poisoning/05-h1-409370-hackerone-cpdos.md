# HackerOne #409370 - DoS via cache poisoning (CPDoS)
Source: https://hackerone.com/reports/409370
Reporter: albinowax (James Kettle) | Bounty $2,500
Scraped: 2026-11-29 (from search excerpt)

## Bug (cache-poisoned DoS)
An attacker can persistently block access to any/all redirects on www.hackerone.com by poisoning the
cache with `X-Forwarded-Port` or `X-Forwarded-Host` headers that make the server redirect users to an
invalid port:
```
curl -H 'X-Forwarded-Host: www.hackerone.com:123' https://www.hackerone.com/index.php?dontpoisoneveryone=1
```
The `X-Forwarded-Port`/`X-Forwarded-Host` value is reflected into the redirect `Location` (an invalid
port), the response is cached, and subsequent visitors are redirected to the dead port -> the page is
effectively down until the cache entry expires (and re-poisonable indefinitely).

## Pattern / lesson
- **Cache-Poisoned DoS (CPDoS)** is a first-class impact even without XSS: an unkeyed header reflected
  into a redirect/resource URL, cached, makes the page unusable for everyone (dud port, broken
  redirect, oversized header -> error page cached).
- `dontpoisoneveryone=1` cache-buster in the query keeps the PoC off real users while proving it.
- Fix: don't reflect `X-Forwarded-*` into redirects; key or strip these headers; validate the port.
```
