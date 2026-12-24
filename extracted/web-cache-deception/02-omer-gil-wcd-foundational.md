# Extraction: Omer Gil - Web Cache Deception Attack (foundational 2017)

- Vuln type / sub-variant: The original WCD: path-mapping discrepancy (origin returns /home.php for /home.php/non-existent.css) + cache-by-extension.
- Target type: apps behind a CDN/LB/reverse-proxy that caches static files by extension, disregarding caching headers.
- Recon signal: static files cached publicly (no auth); server returns a dynamic page's content for /page/non-existent.css.
- Root cause: two conditions - (1) cache stores by EXTENSION ignoring caching headers; (2) origin returns /home.php content for /home.php/non-existent.css (RPO-like reaction). Cached static files are public, so the cached private page is publicly readable.
- Exploitation steps: lure a logged-in victim to /home.php/logo.png; origin serves their personal /home.php (no-cache headers), cache sees .png and stores the private content under a home.php dir; attacker requests the same URL and reads it. Worse if the body holds the session id / security answers / CSRF token -> account takeover.
- Bypasses used: >40 static extensions worked on PayPal (css, js, txt, png, zip, ...).
- Impact: PII exposure and full account takeover. Cached ~5h, extended on re-access.
- Bounty: PayPal $3,000 (disclosed); undisclosed apps -> full account takeover via session id / password-recovery answers in HTML.
- One-line lesson: if the origin serves a dynamic page's body for /page/fake.ext and the cache stores by extension, a victim-triggered request caches their private page publicly - the founding WCD pattern.
- Prevention: cache only when caching headers allow; cache by content type not extension; origin returns 404/302 for /page/fake.ext.
- Source: Omer Gil, Web Cache Deception Attack (2017). http://omergil.blogspot.com/2017/02/web-cache-deception-attack.html
