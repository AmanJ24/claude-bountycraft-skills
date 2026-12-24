# Web Cache Deception Attack (Omer Gil, foundational 2017)

Source URL: http://omergil.blogspot.com/2017/02/web-cache-deception-attack.html
Author: Omer Gil, 2017-02-27 (original disclosure; PayPal $3,000)
Scraped: 2026-12-24

---

The attack that defined the class. Accessing a URL like https://www.paypal.com/myaccount/home/stylesheet.css could expose another user's sensitive data and allow account takeover.

## Caching background
Sites use web cache (CDN, load balancer, reverse proxy) to store frequently-retrieved files and cut latency. Dynamic per-user pages (e.g. /home.php) are not cached; static public files (css/js/txt/png/bmp/gif) are, and best-practice guides often say to cache all static files BY EXTENSION, disregarding their HTTP caching headers.

## The RPO-like server reaction
Request http://www.example.com/home.php/non-existent.css. Depending on the server's tech/config, the server returns the content of /home.php, while the URL stays /home.php/non-existent.css, with the same caching headers and content type (text/html) as /home.php. (Related to the RPO attack, thespanner/innerht.ml 2014.)

## The attack
With web-cache-by-extension set on the proxy (ignoring caching headers):
1. Browser requests /home.php/non-existent.css.
2. Server returns /home.php content (with no-cache headers).
3. Response passes the proxy.
4. Proxy sees the .css extension.
5. Proxy creates a cache dir named home.php and caches the imposter "CSS" (non-existent.css) inside - the victim's personal content.
An attacker who lures a logged-on user to /home.php/logo.png caches that user's personal page publicly; the attacker then requests the same URL and reads the data. Worse if the body contains the session id, security answers, or CSRF tokens - leading to account takeover.

## Conditions (two)
1. Web cache caches files by EXTENSION, disregarding caching headers.
2. The server returns the content of home.php for /home.php/non-existent.css.

Cached files are typically public (no auth for static files), so the cached private page is publicly accessible.

## Mitigation
1. Cache only if the HTTP caching headers allow (fixes the root cause).
2. Cache by CONTENT TYPE, not extension.
3. Make the server respond 404/302 for /home.php/non-existent.css instead of returning home.php.

## Real impact
- PayPal PII exposure (disclosed, fixed): leaked first/last name, account balance, last 4 card digits, transactions, full passport number, email, home address, phone. >40 static extensions worked (aif, css, js, txt, png, zip, ...). Cached ~5h, extended on re-access. Reward $3,000.
- User hijacking (undisclosed apps): full account takeover because the session id or password-recovery security answers were in the HTML of vulnerable pages.
- IIS ARR demo: login redirects to welcome.php (personal content); LB caches all CSS; accessing /welcome.php/stylesheet.css makes the LB treat welcome.php as a directory and cache the private content.
