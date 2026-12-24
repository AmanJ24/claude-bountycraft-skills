# Arbitrary WCD and arbitrary cache poisoning (Doyhenard, Gotta cache 'em all)

Delimiters and normalization are a SYSTEMATIC cache-vs-origin discrepancy surface. Beyond stealing one
user's page, they escalate to arbitrary web cache deception and arbitrary cache poisoning.

## Arbitrary web cache deception
Using an origin-only delimiter (a char the ORIGIN treats as a terminator but the cache keeps), you can
store the response to an arbitrary sensitive path (e.g. `/myAccount`) under an attacker-chosen cacheable
URL. This is especially useful when the origin DECODES a delimiter before parsing, or when the cache
REWRITES the path before forwarding. Combined with static-extension / static-directory / static-file
cache rules and normalization, most authenticated endpoints become cacheable under an attacker URL.

## Arbitrary web cache POISONING (no user interaction)
Poisoning needs no victim, so delimiters the CACHE normalizes/treats as a delimiter can modify the cache
KEY of a stored resource. Example: Microsoft Azure normalizes the path and treats `#` (hash) as a
delimiter, so a request can change the cache key of a stored resource. Requirement: the key is normalized
and the path is forwarded with the suffix AFTER the delimiter. Exploit front-end vs back-end delimiter
disagreement to control what gets cached where.

## Cache-What-Where
When the poisoned path does NOT need a static extension, the discrepancy can be leveraged into arbitrary
cache poisoning and full website defacement ("cache what you want, where you want") - store attacker
content (redirect, script, defacement) against a victim-facing URL.

## Detection
- Origin delimiters: the random-suffix probe (`/home` vs `/home$abcd`, `/home;abcd`, `/home#abcd`).
- Cache normalization: send an encoded traversal/delimiter and see whether the cache KEY collapses it
  (two different URLs returning the same cached object = the cache normalized the key).
- Named stacks in the research: Tomcat (`;`), Azure (`#` normalized), Fastly.

## Why it matters
This turns WCD from "steal one page" into a general cache-control primitive: pick an origin-only delimiter
for deception, or a cache-normalized delimiter for poisoning, and you control the cache key. Cross-ref the
`web-cache-poisoning` skill for the poisoning side and `http-request-smuggling` for the same URL-parsing
seams.

## Prevention
Identical URL parsing and normalization (including delimiters and encoded forms) across cache and origin;
cache by content type; reject ambiguous URLs; never forward a suffix after a delimiter into the cache key.
