# Note: OWASP Hunting DOM-based payloads (101)

- **Vuln type / sub-variant**: Payload/methodology reference spanning every DOM vector incl. CSTI (AngularJS/Vue), client-side prototype pollution, tabnabbing, BroadcastChannel/StorageEvent, Trusted Types detection.
- **Target type**: All client-side JS surfaces.
- **Recon signal**: Marker in each source (`#dom-marker-hash`, `?q=1`, window.name, referrer), search live DOM + JS traces; listener patterns like `innerHTML=e.data` / `eval(e.data)` with weak origin checks.
- **Root cause**: Same source->sink taint; plus CSTI (template eval of user input), client-side PP (gadget to script/HTML sink), reverse tabnabbing (window.opener), storage/broadcast listeners.
- **Exploitation (payload families)**: location.hash/search sink payloads (img onerror / svg onload / document.write script); navigation sinks (javascript:/data:/`java%0ascript:`); eval/Function/setTimeout-string; postMessage sender probes + origin-bypass origins (substring, null); DOM clobbering (config global + script loader + attributes); CSTI `{{constructor.constructor('...')()}}` (Angular/Vue); client PP sources `?__proto__[x]=` + JSON `{"__proto__":{...}}` + gadgets `__proto__[innerHTML]`/`[src]`/`[href]`/`[ALLOWED_ATTR][]`; window.name persistent source; cookie/localStorage injection on parent/sibling domain; tabnabbing `target=_blank` no rel=noopener; open-redirect-to-XSS.
- **Bypasses**: origin substring/endsWith/null; scheme obfuscation `%09`/`%0a`; sanitizer-passthrough clobbering; PP to overwrite sanitizer config (ALLOWED_ATTR).
- **Impact**: DOM XSS/ATO, phishing, token theft, SOP breach, config/sanitizer subversion.
- **Lesson**: Enumerate sources/sinks with DOM Invader/static JS scan; marker-trace; confirm in a real browser; for postMessage test origin+shape validation. Authorized testing only.
- **Source**: OWASP Hunting, DOM-Based Attacks payloads, https://hunting.owasp.org/payloads/dom-based-attacks/, 2026-12-24.
