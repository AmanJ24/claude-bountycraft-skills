# DOM-based - technique tags across sources

- taint-flow (source->sink model): 01,02,06
- sources (location/hash/search, referrer, window.name, cookie, storage, web-message): 01,02,03,05,06
- dom-xss (document.write/innerHTML/eval; jQuery attr/$()/hashchange; AngularJS): 01,02,06
- reflected-dom-xss / stored-dom-xss: 02
- web-message-postMessage (unsafe listener, origin-check bypass): 01,03,06
- dom-clobbering (global overwrite, attributes filter bypass, DOMPurify): 01,04,06
- open-redirection (location sinks, javascript:-escalation, OAuth token theft): 01,05,06
- cookie-manipulation (document.cookie, session fixation, parent-domain): 01,05,06
- client-side-template-injection (AngularJS/Vue): 06
- client-side-prototype-pollution (sources + gadgets): 06 (cross-ref prototype-pollution)
- tabnabbing / window.opener: 06
- link / ajax-header / storage / document-domain / websocket-url / json / xpath / dom-data / DoS sinks: 01
- prevention (avoid source->sink, allowlist, encode, Trusted Types, DOMPurify): 01,02,03,04,05,06
