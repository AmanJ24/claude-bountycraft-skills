# Web Cache Deception - PayloadsAllTheThings

Source URL: https://swisskyrepo.github.io/PayloadsAllTheThings/Web%20Cache%20Deception/
Scraped: 2026-12-24

---

WCD: a cache/proxy misinterprets a request and caches a different, more sensitive resource.

## Methodology (the home.php/non-existent.css flow)
Lure a logged-in victim to /home.php/non-existent.css: browser requests it; cache miss -> forwarded to origin; origin returns /home.php content (with no-cache headers); response passes the cache; cache sees the .css extension; cache stores the "CSS" (the victim's private home.php) under a home.php dir; attacker requests the same URL and gets the cached private data.

## Real examples
- PayPal home page (Omer Gil): visit /myaccount/home/, open /myaccount/home/malicious.css (page renders as /home and is cached), then open the same URL in a private tab -> cached content shown.
- OpenAI: craft a .css path of the /api/auth/session endpoint, distribute the link, victim visits legit link, response cached, attacker harvests JWT credentials (ChatGPT account takeover, Nagli/Shockwave 2023-2024).

## Caching custom JavaScript (WCD + cache poisoning overlap)
Find an unkeyed input (User-Agent, Cookie, X-Forwarded-Host, X-Host, X-Forwarded-Server, X-Forwarded-Scheme, X-Original-URL/X-Rewrite-URL for Symfony) and poison a static-looking URL with a cache buster, e.g. X-Forwarded-Host: test"><script>alert(1)</script> reflected into og:image.

## Starting-point URL formats to probe for caching
- https://example.com/app/conversation/.js?test
- https://example.com/app/conversation/;.js
- https://example.com/home.php/non-existent.css

## Detecting WCD (two discrepancy classes)
- Delimiter discrepancies: /path/<dynamic>;<static>, e.g. /settings/profile;script.js. If the origin uses ; as a delimiter but the cache doesn't: cache sees /settings/profile;script.js, origin sees /settings/profile. (PortSwigger has a WCD lab delimiter list.)
- Normalization: /wcd/..%2fprofile. If the origin resolves the traversal but the cache doesn't: cache sees /wcd/..%2fprofile, origin sees /profile.

## Cloudflare caching specifics
Caches when Cache-Control: public and max-age>0. Does NOT cache HTML by default. Caches based on FILE EXTENSION not MIME type. "Cache Deception Armor" (not default) verifies the extension matches the returned Content-Type. Cloudflare default cached extensions: 7z, css, csv, doc(x), gif, ico, jpg/jpeg, js, mp3/mp4, pdf, png, svg(z), ttf, woff(2), zip, etc. Bypass/exceptions: application/octet-stream ignores extension; some cross-type allowances (.jpg as image/webp); the .avif Cache-Deception-Armor bypass (HackerOne #1391635, fixed).

## Labs / tools
PortSwigger WCD labs; param-miner Burp extension.
References incl. Omer Gil 2017, Kettle practical cache poisoning / web cache entanglement, OpenAI ATO (Nagli).
