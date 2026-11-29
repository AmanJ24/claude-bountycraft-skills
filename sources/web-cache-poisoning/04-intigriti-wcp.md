# Intigriti - Exploiting web cache poisoning vulnerabilities
Source: https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-web-cache-poisoning-vulnerabilities
Scraped: 2026-11-29 (captured from rich search excerpt; full page over size limit)

## Core
An unkeyed input that influences the response -> inject malicious content; since the cache key
ignores it, the poisoned response is served to every user with the same key. Devs add custom request
headers (`X-Forwarded-Host`, `X-Original-URL`) for load balancing / URL generation / routing without
accounting for how the cache treats them.

## Identifying
1. Identify cache keys - e.g. send `X-Forwarded-Host` with a malicious value; a `500 Internal Server
   Error` (or any response change) signals the header reaches the app.

## Host-header-injection vector (X-Forwarded-Host)
If `X-Forwarded-Host` is reflected without output encoding into dynamically generated URLs (script
imports, canonical links), the poisoned response can be cached and served to others. The real `Host`
header is usually IN the cache key by default, so `X-Forwarded-Host` is the more practical vector.
```
X-Forwarded-Host: attacker.com   -> canonical/script URLs resolve to attacker.com
```

## Underscore/dash internal-mapping cache-key BYPASS (important)
Many environments expose request headers internally by uppercasing and replacing `-` with `_`
(sometimes with an `HTTP_` prefix), so `X-Forwarded-Host` becomes `X_FORWARDED_HOST` /
`HTTP_X_FORWARDED_HOST`. This mapping is MANY-TO-ONE: both `X-Forwarded-Host` and `X_Forwarded_Host`
(underscores) collapse to the same internal variable. So if the cache key was built around the DASHED
`X-Forwarded-Host`, inject the UNDERSCORE form `X_Forwarded_Host` - the cache treats it as a
different, unkeyed header while the backend still honors it -> cache-key bypass with the value still
applied.

## Regex-validation bypass on X-Forwarded-Host
When XFH validation uses a weak/poorly-designed regex, bypass with domain-structure tricks:
```
X-Forwarded-Host: www.example.com.attacker.com
X-Forwarded-Host: non-existent.example.com
```

## Lesson
Thorough enumeration of unkeyed inputs is non-negotiable; also test the underscore-variant of any
header the cache appears to key, since the backend collapses it to the same variable.
```
