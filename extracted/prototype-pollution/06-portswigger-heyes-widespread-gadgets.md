# Extract: Heyes - Widespread prototype pollution gadgets

- **Vuln type / sub-variant:** Reusable CSPP gadgets in browser APIs and ubiquitous analytics/tag libraries -> DOM XSS.
- **Target type:** Any site with a CSPP source that also loads Google Analytics / Google Tag Manager / Adobe DTM, or that reads localStorage via a getter.
- **Recon signal:** DOM Invader flags a gadget property reaching a sink (setTimeout/eval/innerHTML/script.src).
- **Root cause:** Library/API option objects read undefined properties off `Object.prototype`.
- **Exploitation steps:**
  1. fetch `Object.prototype.body="foo=bar"`; Object.defineProperty `value`/`configurable`; localStorage `Object.prototype.foo` read via `localStorage.foo`.
  2. Google Analytics gadget `hitCallback` -> `setTimeout` sink -> DOM XSS.
  3. Google Tag Manager gadget `sequence` -> `eval`; `event_callback` -> `setTimeout`. PoC: `.../patterns/?__proto__[sequence]=alert(document.domain)-` (trailing `-` for the JS expression context).
  4. Adobe DTM gadgets `cspNonce`/`bodyHiddenStyle` -> `innerHTML`; `trackingServerSecure` -> `script.src` (host controllable).
- **Bypasses used:** Trailing `-` to keep the eval expression valid; host-only control of script.src still yields XSS.
- **Impact:** DOM XSS on any site combining these common scripts with a CSPP source (exploited on real game/WordPress sites).
- **Bounty:** n/a (research; vendor declined to fix - "customer responsibility").
- **Lesson / pattern:** You often don't need an app-specific gadget - the analytics/tag scripts nearly every site ships (GA/GTM/Adobe DTM) ARE the gadget. Find a CSPP source and reach for these known gadget names. Keep a gadget catalogue (BlackFan repo).
- **Source:**
  - Title: Widespread prototype pollution gadgets
  - Author: Gareth Heyes (PortSwigger Research)
  - URL: https://portswigger.net/research/widespread-prototype-pollution-gadgets
  - Date: 2022-06-22
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/06-portswigger-heyes-widespread-gadgets.md`
