# Web Cache Deception - extracted notes tag index

## Discrepancy class -> notes
- path-mapping (origin ignores trailing segment: /account/x.css): 01, 02, 03
- static-extension rule abuse (.css/.js/... suffix): 01, 02, 03, 05
- static-directory rule abuse (/static/ + traversal): 01, 03, 04
- delimiter discrepancies (`;` ? # %23 %0a %0d %00 \ ; raw+encoded): 01, 03, 04, 05, 06
- delimiter-decoding discrepancies (origin decodes %3b before parsing): 01
- normalization discrepancies (origin resolves ..%2f, cache doesn't, and vice versa): 01, 03, 04, 05
- arbitrary WCD + arbitrary cache POISONING (key normalization, Cache-What-Where): 04

## Methodology / detection
- cache-key vs routing-rule model: 01, 03
- cache buster while testing (don't pollute live cache): 01, 03
- detect cached responses (X-Cache/cf-cache-status/Age): 01, 03, 06
- origin-delimiter probe (random suffix /home vs /home$abcd): 04
- safe 2-account confirmation (victim-role + fresh anon client): 03
- Cloudflare cached-extension list + Cache Deception Armor (+ .avif bypass): 05

## Impact / real-world
- PayPal PII + ATO $3k (Omer Gil): 02, 05
- OpenAI/ChatGPT JWT account takeover (Nagli/Shockwave): 05
- API key / session / CSRF-token / PII theft, auth bypass, privesc: all

## Channel / driveability (eval)
- prove discrepancy + caching on OWN account via curl (X-Cache: hit with your data): 06 - driveable
- steal the VICTIM's cached page: needs exploit-server deliver to the victim bot: 01, 06
- cross-ref the existing web-cache-poisoning skill (the twin)

## PortSwigger lab ladder (eval)
- APPRENTICE: Exploiting path mapping for web cache deception
- PRACTITIONER: Exploiting path delimiters; Exploiting origin server normalization; Exploiting cache server normalization
