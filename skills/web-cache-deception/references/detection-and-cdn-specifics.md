# Detection, safe confirmation, and CDN specifics

## Cache-buster hygiene (do this while mapping)
Every exploratory request must carry a UNIQUE value so you never populate the shared cache entry a real
user would hit: append `?wcd=<random>` or put the random token in the fake filename
(`/my-account;wcd<rand>.js`). Only drop the buster for a final, controlled proof on a lab/authorized
target.

## Detecting cached responses
Read cache-status headers on a SECOND identical request:
- `X-Cache: miss` then `X-Cache: hit`, an `Age:` that increments, `cf-cache-status: HIT`.
- A `max-age`/`Cache-Control` on an authenticated page is a strong tell it will be cached.
If the second request is a HIT and the body is the authenticated page, the cache stored private content.

## The safe two-account confirmation (never cache a real user)
1. Account A (your victim role): authenticate, request the WCD URL ONCE. Confirm the origin returns A's
   private page (200 with A's secret).
2. Cache check: immediately re-request the SAME URL with NO cookies (fresh client / incognito / curl with
   no session). If you receive A's private data, the discrepancy is real and the page is cacheable and
   readable unauthenticated. This proves impact using only accounts you control.
3. In a lab, step 2 is replaced by delivering the URL to the simulated victim (carlos) via the exploit
   server, then reading the cached page.

## Origin-delimiter probe (Doyhenard)
To find which characters the ORIGIN treats as delimiters: request `/home`, then `/home<CHAR>abcd` for each
candidate (e.g. `/home;abcd`, `/home$abcd`). If the origin still serves `/home`, that char is an origin
delimiter. Compare against whether the cache keeps the suffix.

## Cloudflare specifics
- Caches when `Cache-Control: public` and `max-age>0`; does NOT cache HTML by default; caches by FILE
  EXTENSION, not MIME type.
- Default cached extensions (~50): css js jpg jpeg png gif ico svg(z) woff woff2 ttf eot otf pdf doc(x)
  xls(x) ppt(x) zip 7z gz bz2 tar rar mp3 mp4 avi mkv webm webp avif bmp csv txt exe bin class ...
- "Cache Deception Armor" (opt-in, NOT default): verifies the URL extension matches the returned
  Content-Type. Bypasses/exceptions: `application/octet-stream` ignores extension; cross-type allowances
  (.jpg served as image/webp, .gif as video/webm); the `.avif` Cache-Deception-Armor bypass
  (HackerOne #1391635, fixed). If Armor is off, any cached extension on an HTML authenticated page works.

## Tooling
Burp (Repeater/Intruder for delimiter/extension fuzzing with payload-encoding OFF), param-miner; the
PortSwigger WCD delimiter list; two browsers / curl for the authenticated-vs-anonymous pair.
