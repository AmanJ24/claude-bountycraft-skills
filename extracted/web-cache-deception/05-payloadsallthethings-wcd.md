# Extraction: PayloadsAllTheThings - Web Cache Deception (payload reference)

- Vuln type / sub-variant: WCD payload/detection reference + Cloudflare specifics + real cases.
- Target type: cache/CDN-fronted apps; Cloudflare in particular.
- Recon signal: probe URL formats /app/conversation/.js?test, /app/conversation/;.js, /home.php/non-existent.css for caching; detect delimiter discrepancies (/settings/profile;script.js) and normalization (/wcd/..%2fprofile).
- Root cause / technique: the home.php/non-existent.css flow (origin serves home.php, cache stores .css). Delimiter discrepancy and normalization discrepancy are the two detection classes (uses the PortSwigger WCD delimiter list).
- Exploitation steps: lure victim -> cache stores their private page under an attacker URL -> attacker reads it. OpenAI example: craft a .css path of /api/auth/session, distribute, victim visits, response cached, attacker harvests JWT (ChatGPT ATO).
- Cloudflare specifics: caches when Cache-Control:public and max-age>0; does NOT cache HTML by default; caches by FILE EXTENSION not MIME; default cached extensions list (css/js/jpg/png/pdf/woff/... ~50); "Cache Deception Armor" (opt-in) checks extension matches Content-Type; bypasses: application/octet-stream ignores extension, cross-type allowances, the .avif Cache-Deception-Armor bypass (HackerOne #1391635).
- Bypasses used: Cloudflare extension list; Cache Deception Armor bypasses; delimiter/normalization.
- Impact: steal JWT/session/PII of cached users; real OpenAI/ChatGPT account takeover.
- Bounty: OpenAI (Nagli/Shockwave), PayPal (Omer Gil $3k).
- One-line lesson: know the CDN's cached-extension list and its (optional) Cache-Deception-Armor, then find an extension/delimiter the origin ignores but the CDN caches; a .css on an auth/session endpoint is the classic high-value target.
- Prevention: Cache Deception Armor / cache by content type; no-store on authenticated endpoints.
- Source: PayloadsAllTheThings, Web Cache Deception. https://swisskyrepo.github.io/PayloadsAllTheThings/Web%20Cache%20Deception/
