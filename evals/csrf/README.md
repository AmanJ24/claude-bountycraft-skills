# CSRF skill - Eval

Validated against the **hardest** PortSwigger CSRF labs on 2026-11-29 (per instruction: skip the
easy no-defenses/token-present labs, drive only the hard ones). CSRF has no EXPERT-tier labs, so the
three hardest PRACTITIONER labs were chosen, each exercising a distinct advanced technique class the
skill is really judged on.
**Result: 3/3 GREEN.**

Method: driven live on the user's authorized PortSwigger session. For each lab: launched the
instance, logged in as the published fixture user `wiener:peter` via a same-origin `fetch` POST to
`/login`, validated the exact bypass mechanism against my own account first (change the email to a
probe value), then hosted the real PoC on the lab's **exploit server** and used `DELIVER_TO_VICTIM`
so the simulated logged-in victim fired it. Confirmed each solve by the lab banner flipping to
`is-solved` (fresh instances start `is-notsolved`, and the grader watches the victim's email change).

| Lab (difficulty) | Technique class | What solved it | Skill ref | Result |
|------------------|-----------------|----------------|-----------|--------|
| SameSite Lax bypass via method override (PRACTITIONER) | SameSite Lax bypass | change-email is POST-only + no token (SameSite is the only defense). A cross-site POST won't carry the Lax cookie, so deliver a **top-level GET navigation** to `/my-account/change-email?email=...&_method=POST` - Lax sends the cookie on top-level GET nav, and `_method=POST` makes the server treat it as POST. Validated `_method` override on my own account first. | samesite-and-method-bypasses §Lax-method-override | GREEN |
| SameSite Strict bypass via client-side redirect (PRACTITIONER, hardest) | SameSite Strict bypass | change-email reachable via GET with `email`+`submit=1`; session cookie is Strict (no cross-site send at all). Found the on-site gadget `redirectOnConfirmation('/post')` that concatenates the URL `postId` into `window.location`. Delivered a top-level nav to `/post/comment/confirmation?postId=1/../../my-account/change-email?email=...%26submit=1`; the gadget's **same-site** redirect (path-traversal normalizes `/post/1/../../my-account/...` -> `/my-account/change-email`) carries the Strict cookie. Validated the full gadget end-to-end on my own account. | samesite-and-method-bypasses §Strict-client-redirect | GREEN |
| CSRF where token is duplicated in cookie (PRACTITIONER) | Token-validation bypass | change-email has a `csrf` body token AND a `csrf` cookie; server only checks they match (not session-bound). Used the search endpoint's `Set-Cookie` reflection with a **CRLF injection** (`/?search=x%0d%0aSet-Cookie:%20csrf=fake%3b%20SameSite=None%3b%20Secure`) to plant a known csrf cookie, then auto-submitted the form with `csrf=fake`. PoC sequences cookie-set-then-submit via `<img ... onerror="forms[0].submit()">`. Validated the inject-then-submit chain on my own account first. | token-validation-bypasses §8 (double-submit / cookie injection) | GREEN |

## Key technique notes (surfaced by the eval)
- **Exploit-server + simulated-victim delivery is fully driveable in-agent.** Store the PoC via a
  same-origin `fetch` POST to the exploit server (`formAction=DELIVER_TO_VICTIM`) once the tab is on
  the exploit-server origin; the lab's headless victim browser then fires it and the grader records
  the solve. (Same delivery shape that solved the XSS web-message and XXE exploit-server labs.)
- **Validate the mechanism on your own account before delivering.** Each bypass was first proven by
  changing `wiener`'s own email to a probe value via a same-origin request, so the PoC that goes to
  the victim is known-good. This isolates "did the technique work" from "did victim delivery fire".
- **`_method` override** really is honored here: a GET with `_method=POST` performed the POST-only
  change-email. The top-level GET navigation is what lets the Lax cookie ride.
- **Client-side-redirect gadget via path traversal**: the gadget concatenates the raw `postId` into
  `window.location`, so a traversal `postId` (`1/../../my-account/change-email?...`) relocates the
  same-site navigation to the sensitive endpoint; `%26` keeps `submit=1` as a separate param after
  the browser decodes the final URL. The change-email endpoint had to accept **GET + `submit=1`**
  (GET alone without `submit` did nothing - found by testing).
- **CRLF cookie injection** beats naive double-submit: because the `csrf` token is only compared to
  the `csrf` cookie (not the session), planting both halves to the same attacker value passes. The
  injected cookie needs `SameSite=None; Secure` so it also rides the cross-site form POST.

## Scope / honesty notes
- CSRF has **no EXPERT labs**; the three above are the hardest in the class and span the three
  advanced technique families (SameSite-Lax bypass, SameSite-Strict bypass, token-validation bypass).
- Not run (by instruction, easy): no-defenses, token-validation-depends-on-method, token-present,
  token-not-tied-to-session. The skill covers them; they were skipped to focus eval effort on the
  hard cases.
- Not run (hard but redundant/very involved): SameSite Strict sibling-domain (WebSocket-XSS chain),
  SameSite Lax cookie-refresh (forced OAuth re-auth into the 2-min window),
  token-tied-to-non-session-cookie (same CRLF-cookie-injection family already proven here). The skill
  documents all of them; the three run cover their distinct mechanics.

## Why this class was driveable (vs the harness walls)
The exploit is delivered to a simulated victim via the exploit server, and the solve is a
server-side email change the grader watches - no `document.cookie` tampering of the victim and no
out-of-band Collaborator callback needed. The one place `document.cookie` is walled in this harness
(reading the victim's cookie) is irrelevant here, because the bypasses set cookies via a server
`Set-Cookie` (CRLF injection) and rely on the browser's own SameSite handling, not JS cookie access.

**Bottom line:** 3/3 green on the hardest CSRF labs, each a different advanced bypass, all driven end
to end in-agent with the methodology in the skill (no skill gap surfaced).
