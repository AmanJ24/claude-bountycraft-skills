# Extraction: Doyhenard - Gotta cache 'em all (DEF CON 32 research)

- Vuln type / sub-variant: Systematic URL-parsing discrepancies (delimiters + normalization) yielding ARBITRARY web cache deception AND arbitrary web cache poisoning, incl. "Cache-What-Where".
- Target type: HTTP servers/proxies with differing URL parsing (Tomcat, Azure, Fastly, various origins/caches).
- Recon signal: detect origin delimiters by appending a random suffix (/home vs /home$abcd etc.) and watching whether the origin still serves /home; detect cache normalization separately.
- Root cause: RFC ambiguities let proxies and origins disagree on where a path ends (delimiters) and on normalization (decoding %2f, resolving ..). 
- Exploitation steps:
  - Delimiters: find a char that is a delimiter on one side but not the other; detect origin delimiters via the random-suffix probe (/home$abcd). A delimiter used only by the origin (not the cache) stores the response to /myAccount under an attacker URL (WCD). Useful when the origin decodes a delimiter before parsing or the path is rewritten by the cache.
  - Normalization + static extensions/directories/files: abuse cache rules that store by extension/prefix with a traversal the origin resolves back to a dynamic route (arbitrary WCD).
  - Arbitrary cache POISONING via key normalization + front-end/back-end delimiters: because poisoning needs no user interaction, delimiters like `#` (hash) that the cache normalizes/treats as a delimiter (e.g. Azure) can modify the cache key of a stored resource; requirement = the key is normalized and the path is forwarded with the suffix after the delimiter. "Cache-What-Where": a poisoned path without a static extension -> arbitrary cache poisoning / full defacement.
- Bypasses used: $ and other origin-only delimiters; hash on Azure; encoded delimiters; traversal normalization.
- Impact: arbitrary WCD (steal any user's private page) and arbitrary cache poisoning (defacement, redirect, XSS to all users).
- Bounty: n/a (research; real stacks named: Tomcat, Azure, Fastly).
- One-line lesson: delimiters and normalization are a SYSTEMATIC cache-vs-origin discrepancy surface; probe origin delimiters with a random-suffix test, then use an origin-only delimiter (for WCD) or a cache-normalized delimiter like `#` (for poisoning) to control the cache key.
- Prevention: identical URL parsing/normalization across cache and origin; cache by content type; reject ambiguous URLs.
- Source: Martin Doyhenard, Gotta cache 'em all (PortSwigger Research / DEF CON 32). https://portswigger.net/research/gotta-cache-em-all
