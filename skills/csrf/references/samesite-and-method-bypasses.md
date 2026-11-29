# SameSite, method, and Referer bypasses

## SameSite semantics (what each value actually allows)
- **None** - cookie sent on all cross-site requests. Requires `Secure`; without it modern browsers
  drop the cookie (legacy may keep it).
- **Lax** (the modern default when no attribute is set) - cookie sent only on **top-level navigation
  that uses a safe method**: `<a href>`, `window.location=`, `<form method="GET">`, `<meta refresh>`.
  NOT sent on cross-site POST forms, `<img>`, iframes, or `fetch`/XHR.
- **Strict** - cookie sent ONLY on same-site requests; even a cross-site top-level link to the target
  omits it.

## Bypassing SameSite=Lax (default or explicit)
1. **State-changing GET.** If the action works over GET (`/delete?id=3`, `/email/change?email=x`),
   Lax sends the cookie on top-level navigation. Fire with `window.location`, `<img src>` (note: img
   is not top-level, so prefer a top-level nav like `location=` or `<meta refresh>` / a link the
   victim clicks), or `<a>`. This is the most common Lax bypass.
2. **Method override.** `GET /api/x?_method=POST` (or `X-HTTP-Method-Override` header via a form the
   framework honors) is a top-level GET navigation (Lax sends the cookie) that the server treats as
   POST/PUT/DELETE. Frameworks with this on by default: various Laravel/Symfony/Rails/Express setups.
3. **The 2-minute window (default-Lax ONLY, not explicit `SameSite=Lax`).** Browsers send cookies
   that have **no explicit SameSite attribute** on top-level cross-site **POST** for ~2 minutes after
   they are set (to not break login flows). If you can get the victim to (re)authenticate and then
   fire an auto-submit `<form method=POST>` within ~2 min, it works. Does not apply if the site
   explicitly sets `SameSite=Lax`.

## Bypassing SameSite=Strict
Strict blocks cross-site sends outright, so you must make the final request **same-site**:
1. **Client-side redirect gadget.** Find an on-site endpoint that redirects based on
   attacker-controlled input to another on-site path (an open-ish internal redirect, a
   `?returnUrl=`/`?next=` that lands same-site, a JS `location=` driven by a URL param). Navigate the
   victim cross-site to that gadget; the gadget's redirect to the target is a SAME-SITE request, so
   the Strict cookie rides along (PortSwigger "SameSite Strict bypass via client-side redirect").
   The gadget must perform the sensitive request itself or land on a GET that does.
2. **Sibling / same-site subdomain foothold.** `www.target.com` and `sandbox.target.com` are
   same-site. An XSS or full control on ANY same-site subdomain lets you issue same-site requests the
   Strict cookie is sent on. (Grafana CVE-2022-21703 is this shape: same-site request defeats a
   SameSite-only defense.)

## HTTP method / verb confusion (independent of SameSite)
If a token blocks POST, retry the SAME operation as:
- **GET** - the CSRF filter is often scoped to POST, so GET skips the token check entirely (GitLab
  GraphQL #1122408: GET mutation skips `X-CSRF-Token`). A plain `<form method="GET">` delivers it.
- **HEAD** - some frameworks route HEAD to the POST handler but skip CSRF (GitHub 2019 OAuth bypass).
- **`_method` override** - turn a form's GET/POST into PUT/PATCH/DELETE.

## Referer-based defense bypasses
If the only defense is a `Referer` (or `Origin`) check:
- **Present-only check:** suppress the Referer so the check has nothing to validate and (if there's
  no fallback-deny) the request passes: `<meta name="referrer" content="no-referrer">` (or `never`).
- **Substring / weak whitelist:** if it just checks the target domain appears anywhere in the
  Referer, host the PoC where it does - `https://target.com.evil.com/poc.html` or
  `https://evil.com/target.com/poc.html`.

## Delivery recipes
```html
<!-- POST auto-submit (hide attacker URL) -->
<form id=f action="https://target.com/email/change" method="POST">
  <input name="email" value="attacker@evil.com">
</form>
<script>history.pushState('','','/');f.submit()</script>

<!-- GET via top-level navigation (Lax-friendly) -->
<meta http-equiv="refresh" content="0; url=https://target.com/email/change?email=attacker@evil.com">

<!-- Suppress Referer -->
<meta name="referrer" content="no-referrer">

<!-- _method override under Lax -->
<form action="https://target.com/users/delete" method="POST">
  <input name="username" value="victim"><input type="hidden" name="_method" value="DELETE">
</form><script>document.forms[0].submit()</script>
```
On PortSwigger, paste the PoC into the exploit server body and "Store" then "Deliver to victim".
