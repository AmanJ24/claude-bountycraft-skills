# Recognizing WCD and mapping the surface

## Precondition: a shared cache in front of authenticated pages
WCD needs (a) a shared cache/CDN that stores responses by a syntactic rule, and (b) an origin that routes
some crafted URL to a per-user authenticated page. Confirm the cache from response headers:
`X-Cache: hit/miss`, `cf-cache-status: HIT/MISS/DYNAMIC/BYPASS`, `Age`, `X-Served-By`, `X-Cache-Hits`,
vendor markers (Cloudflare `CF-RAY`/`Server: cloudflare`, Fastly `X-Timer`, Akamai, Varnish `X-Varnish`).

## What the cache stores (cache rules)
- Static EXTENSION rules: anything ending `.css .js .jpg .png .gif .ico .svg .woff .woff2 .ttf .map .txt
  .pdf .exe ...` is cached, often overriding `Cache-Control`.
- Static DIRECTORY/prefix rules: everything under `/static/`, `/assets/`, `/resources/` cached.
- `Cache-Control: public` + `max-age>0` (Cloudflare caches on this + extension; NOT HTML by default).

## What is worth stealing (origin)
Authenticated pages that print a per-user secret in the body:
- `/my-account`, `/account/settings`, `/billing`, `/profile`
- API-key / OAuth-client / settings pages
- password-reset confirmation pages that echo a token
- anti-CSRF-token-bearing HTML (caching it bypasses CSRF for the victim)
- JSON endpoints: `/api/me`, `/api/account`, `/api/auth/session` (OpenAI/ChatGPT JWT case)

## Origins that route loosely (prime targets)
- Express: ignores some trailing path segments.
- Spring: suffix-pattern matching sensitive.
- Tomcat / Java: `;` introduces matrix parameters, so `/x;jsessionid=..` routes to `/x`.
- PHP: `PATH_INFO` resolves `/page.php/extra` to `page.php`.
- Any origin that resolves `..%2f` traversal or decodes a delimiter before routing.

## The model to hold
Cache KEY (syntactic: extension/prefix/Cache-Control) vs origin ROUTING (normalization). WCD = one URL
the cache keys as a static asset but the origin resolves to a dynamic authenticated page. Find the SEAM.

## Quick triage
- Is there a cache (status headers)?
- Is there an authenticated page with a secret?
- Does a crafted suffix/delimiter/traversal still return that page (200, not 404)?
- Does the cache store it (second request `X-Cache: hit` + `Age`)?
- Can a no-cookie client read it back?
All five yes = WCD.
