---
name: csrf
description: Use when a state-changing action is authenticated by an automatically-sent credential (a session cookie, HTTP Basic, or a client certificate) rather than by a value the caller must prove it knows - changing an email/password, disabling 2FA, changing a role or permission, transferring funds/points, deleting an account, a profile/settings update, a signup/invite endpoint, a GraphQL mutation, or a login form. Covers classic GET/POST CSRF, anti-CSRF token flaws (missing, present-only check, not session-bound, predictable/leaked, array/type-confusion, naive double-submit), SameSite bypasses (state-changing GET under Lax, _method override, the 2-minute default-Lax window, Strict defeated by a same-site client-side redirect, sibling/same-site subdomain), HTTP method/verb confusion (GET/HEAD skips a POST-only token check), content-type tricks (form-urlencoded or text/plain JSON smuggling, CORS simple requests), GraphQL CSRF, login CSRF, stored CSRF, and the change-email -> password-reset -> account-takeover chain. Research/methodology only: it does not fire requests at live targets.
---

# Cross-Site Request Forgery (CSRF)

Synthesized from ~15 writeups and references (the PortSwigger CSRF topic and its 12-lab ladder, the YesWeHack and Intigriti exploitation guides, Doyensec's and Checkmarx's GraphQL-CSRF research, Huli/aszx87410's SameSite deep-dive, PayloadPlayground's bypass matrix, the OWASP Prevention Cheat Sheet, and disclosed findings: DoD #410099 and Khan Academy #419891 change-email/signup CSRF to account takeover, GitLab #1122408 GraphQL GET CSRF $3,370, HackerOne #834366 login CSRF, and Grafana CVE-2022-21703 SameSite-Lax bypass). Every pattern traces to `sources.md`.

**The one idea:** a request that **changes state** is authenticated **only by a credential the browser attaches automatically** (a session cookie, HTTP Basic, a TLS client cert), and it carries **no value the attacker cannot predict or reproduce**. If all three hold, an attacker page can make the victim's browser send that request. Exploitation is always: **find the state-changing action -> confirm it is cookie-authenticated with no unguessable parameter -> defeat whatever anti-CSRF defense stands (token / SameSite / Referer) -> deliver a PoC that fires it in the victim's session -> prove impact (usually change-email -> password-reset -> account takeover).**

The same-origin policy does **not** stop this: it stops a site from *reading* another origin's *response*, not from *sending* a cross-site *request* that carries cookies. Almost every real finding is one of: **no token at all**, a **token that isn't actually validated** (present-only, not session-bound, array-confusion), a **SameSite assumption** that a GET / `_method` / the 2-minute window / a same-site subdomain defeats, a **method or content-type** the CSRF filter doesn't guard, or a **Referer check** that is suppressible or substring-matchable.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. A CSRF PoC acts as the victim and performs a real state change, so prove it only against a sanctioned lab/target, change only your own test accounts, use a benign marker (set the email to an address you control), and never deliver a PoC to a real third party. See `../../CLAUDE.md`.

**Scope boundary:** this skill is the "forge a cross-site state-changing request" primitive. The **CORS misconfiguration** that lets a credentialed `fetch` read the response (and thus enables JSON CSRF with reply-reading, or steal a token) is the `cors` skill - here CORS is only the *route in* for the request. **XSS** defeats CSRF tokens entirely (same-origin JS reads the token), so a token-protected action that has an XSS is an XSS finding, not a CSRF one; the **login-CSRF + stored-XSS** chain lives across both. **OAuth `state` / redirect_uri** CSRF is covered more deeply in `access-control`. The **server-side authorization** of the action itself (should this caller be allowed at all) is `access-control`. CSRF **+ race condition** is `business-logic`/`race-conditions`.

## 1. Recognize it

A CSRF candidate is any request that (a) **changes state** and (b) is **authenticated by an auto-sent credential** with (c) **no unpredictable parameter**. Tells:
- **A sensitive action** whose request shows only `Cookie: session=...` for auth (no `Authorization`, no custom header, no CSRF token in body/header). Highest-value: change email, change/reset password, disable 2FA, add an email/recovery method, change role/permissions, transfer money or points, delete account, OAuth/app authorization, add an API key or webhook.
- **A token that looks present but may not be enforced**: a `csrf`/`authenticity_token`/`_token`/`__RequestVerificationToken` field whose value you can empty, drop, swap for your own, or send as an array.
- **A state-changing GET** (`/account/delete?id=...`, `/email/change?email=...`) - CSRF-able even under default SameSite=Lax, and self-contained in an `<img>`/URL.
- **A JSON API** believed CSRF-safe "because JSON needs a preflight" - test form-urlencoded and `text/plain` bodies.
- **A GraphQL endpoint** (`/graphql`) - test GET, form-urlencoded, and `text/plain`; any mutation becomes CSRF-able if one of those skips the token check.
- **A login form** with no (or a bypassable) token - login CSRF.
- **User-generated HTML / image embeds** - a stored `<img src=<get-csrf-endpoint>>` is stored CSRF.

If the action needs the current password, an unpredictable server value you can't read, or a non-auto-sent credential (bearer token in a header), it is **not** CSRF-able - see false positives.

See `references/recognizing-and-surfaces.md`.

## 2. Where it hides

Account/security settings (email, password, 2FA, recovery, linked accounts), role/permission changes, money/points/credit transfers, subscription/plan changes, deletes, invites and team membership, signup/profile APIs, GraphQL mutations, exposed GraphiQL, `_method`-override routes, login/logout, and anything that moved from a classic form to a "JSON API" or a new HTTP method on the assumption that made it safe. The richest single target is the **email-change** endpoint, because changing the email pivots directly into the password-reset flow -> account takeover (DoD #410099, Khan Academy #419891).

## 3. Test methodology

1. **Pick a state-changing request** and capture it. Ask the three questions: is the action worth forging? is it authenticated solely by an auto-sent cookie (strip the `Authorization`/custom headers - does it still work)? does it carry any value you cannot predict/reproduce?
2. **Attack the token** (if one exists), in order of cheapness: remove the parameter entirely; send it blank; send a random value; send a value of the same length; send **your own account's valid token** (tests session-binding); send it as an **array** (`token[]=x`); check if it is **predictable** (sequential/time/session-derived) or **leaked** (in a prior response or a URL that leaks via Referer). See `references/token-validation-bypasses.md`.
3. **Attack the method** if a token blocks POST: retry as **GET** and **HEAD** (method/verb confusion often skips a POST-scoped check - GitLab #1122408); try `_method`/`X-HTTP-Method-Override` to turn a GET navigation into a POST/PUT/DELETE.
4. **Attack the content-type** if it is a JSON API: resend as `application/x-www-form-urlencoded`; resend as `text/plain` with the JSON smuggled across an input `name`/`value`; if a same-site foothold exists, `text/plain; application/json` is a CORS simple request that many servers still parse as JSON (Grafana CVE-2022-21703). See `references/content-type-json-and-graphql-csrf.md`.
5. **Attack SameSite** if cookies are Lax/None: is there a state-changing **GET**? a `_method` override? can you fire within the **2-minute** fresh-cookie window after login? is there a **same-site subdomain** you control (XSS/takeover) or a **same-site client-side redirect** gadget to launder a cross-site request into a same-site one (Strict bypass)? See `references/samesite-and-method-bypasses.md`.
6. **Attack the Referer check** if that is the defense: suppress it (`<meta name="referrer" content="no-referrer">`); or exploit a substring match (host the PoC where the target domain appears in your Referer, e.g. `target.com.evil.com` or `evil.com/target.com/`).
7. **Build and deliver the PoC**: auto-submitting `<form>` (use `history.pushState('','','/')` to hide the attacker URL); `<img>`/`<meta refresh>`/`<iframe>` for GET; credentialed `XHR`/`fetch` only where CORS allows the send. On PortSwigger, host it on the exploit server and "Deliver to victim".
8. **Prove impact**: chain change-email (or add-email) -> password reset -> account takeover; or demonstrate the privileged action's effect. Confirm before claiming - show the state actually changed in the victim account.

## 4. Known bypass / evasion patterns (summary)

- **Token:** absent / blank / random / same-length / **not-session-bound (reuse attacker's token)** / **array type-confusion `token[]=`** / predictable / leaked-in-response-or-Referer / naive-double-submit (cookie-injected via subdomain or CRLF).
- **Method/verb:** GET or HEAD skips a POST-only check; `_method` / `X-HTTP-Method-Override` override.
- **Content-type:** `application/x-www-form-urlencoded`; `text/plain` JSON smuggle across input name/value; `text/plain; application/json` simple-request (same-site).
- **SameSite:** state-changing GET under Lax; `_method` override; 2-minute fresh-default-Lax cross-site POST window; same-site **client-side redirect** gadget (Strict); same-site **sibling subdomain** foothold.
- **Referer:** suppress with `no-referrer`; substring/whitelist weakness (domain-in-path or as a subdomain of attacker).
- **GraphQL:** GET-for-mutation; form-urlencoded/text-plain POST; exposed GraphiQL; state-changing operation implemented as a `query`.
- **Delivery escalators:** stored CSRF (`<img>` in UGC), multi-step auto-submit, clickjacking-assisted (when a real token is present but the page is framable).

Full detail and payloads in `references/token-validation-bypasses.md`, `references/samesite-and-method-bypasses.md`, `references/content-type-json-and-graphql-csrf.md`.

## 5. Common false positives

- **No unpredictable value is actually missing.** The request already contains the current password, a one-time server value the attacker can't read, or a bearer/JWT in a header the browser does NOT auto-send - not CSRF.
- **Non-sensitive or self-only action** (logout with no impact, a public contact form, changing a setting that affects nobody) - usually informative, not a vulnerability, unless it chains (logout CSRF enabling login CSRF, etc.).
- **Token IS validated** - your "bypass" (blank/removed) actually got rejected; re-check the response really performed the action (a 200 that returns the form again is not success).
- **Reflected content that needs same-origin reading** is an XSS/CORS issue, not CSRF (CSRF is blind: you can send but not read).
- **SameSite=Strict with no GET/override/subdomain/redirect path** genuinely blocks it; don't claim a bypass you can't demonstrate end-to-end.
- **Source-disclosure of a token** on the same page the victim already controls is not a CSRF bypass by itself.

## 6. Reporting

Lead with the **state-changing request + the exact defense that failed** (no token / present-only / not-session-bound / method-skipped / SameSite-bypassed / Referer-suppressed), then the **working PoC**, then the **impact chain** (ideally change-email -> password-reset -> ATO) demonstrated on a test account. Include: the raw vulnerable request, the PoC HTML, the precondition (logged-in victim; any narrowing like "unconfirmed email"), and the concrete outcome. Give the specific fix: a **session-bound synchronizer token** or **signed double-submit**, applied to **all methods/content-types** (not just POST+JSON), plus `SameSite` as defense-in-depth and re-auth on the most sensitive actions; for login, a **pre-session token** and session rotation. See `references/prevention-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (13 sources, 13 extracted notes) with links.
