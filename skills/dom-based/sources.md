# DOM-based vulnerabilities - sources

8 public sources + 1 paywalled (listed, not used). Each public source has a note in
`extracted/dom-based/`. Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## Reference / methodology (PortSwigger Web Security Academy)
1. DOM-based vulnerabilities (taint flow, sources, sink map, DOM clobbering intro). https://portswigger.net/web-security/dom-based - note 01
2. DOM-based XSS (sinks, testing, jQuery/AngularJS, reflected/stored). https://portswigger.net/web-security/cross-site-scripting/dom-based - note 02
3. Web message manipulation (postMessage sink). https://portswigger.net/web-security/dom-based/web-message-manipulation - note 03
4. DOM clobbering (global/attributes clobbering, DOMPurify). https://portswigger.net/web-security/dom-based/dom-clobbering - note 04
5. Controlling the web message source (origin-verification bypasses). https://portswigger.net/web-security/dom-based/controlling-the-web-message-source - note 05
6. DOM-based open redirection (navigation sinks, javascript: escalation, OAuth token theft). https://portswigger.net/web-security/dom-based/open-redirection - note 05
7. DOM-based cookie manipulation (session fixation, parent-domain reach). https://portswigger.net/web-security/dom-based/cookie-manipulation - note 05

## Payloads / community
8. OWASP Hunting, DOM-Based Attacks (101 payloads: all DOM vectors incl. CSTI, client-side prototype pollution, tabnabbing, BroadcastChannel/StorageEvent, Trusted Types). https://hunting.owasp.org/payloads/dom-based-attacks/ - note 06

## Referenced within the sources
- Burp DOM Invader; OWASP DOM-based XSS Prevention Cheat Sheet; MDN Window.postMessage; DOMPurify.
- Cross-reference skills: `xss`, `prototype-pollution`, `cors`, `oauth`, `websockets`, `csrf`.

## Paywalled / skipped
- JPablo13, "DOM-Based Vulnerabilities: A Technical Guide to Exploitation and Mitigation", MeetCyber/Medium (member-only; only the free preview intro + impact table were read, not used as a full source). https://medium.com/meetcyber/dom-based-vulnerabilities-a-technical-guide-to-exploitation-and-mitigation-29e4807ba852 - give the user the link; do not bypass the paywall.
