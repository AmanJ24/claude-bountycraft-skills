# Extract: PayloadPlayground - modern CSRF bypass techniques

- **Vuln type / sub-variant:** Token-validation bypass, SameSite bypass, Referer bypass, JSON CSRF, multi-step CSRF, clickjacking-assisted CSRF.
- **Target type:** Settings/transfer/admin endpoints; JSON APIs; multi-step confirm flows; framable token-protected forms.
- **Recon signal:** Token validated only if present; token not ownership-checked; token in URL (Referer leak); state-changing GET; SameSite=None without Secure; multi-step action; page framable.
- **Root cause:** Present-only token checks; non-session-bound tokens; predictable tokens; SameSite nuances; Referer substring checks; API accepts text/plain or has CORS misconfig; per-step tokens missing.
- **Exploitation steps:** drop the token; substitute attacker's own; GET state change via `<img>`/`<meta refresh>`; `_method=POST`; fire within the 2-min window; suppress/substring Referer; text/plain JSON smuggle or credentialed `fetch` on a CORS-misconfigured API; chain multi-step forms with timeouts; overlay a framed form for clickjacking.
- **Bypasses used:** remove/substitute/predict token; Lax-GET; method-override; 2-min window; Referer suppress + domain-in-path; text/plain + CORS-fetch; multi-step auto-submit.
- **Impact:** Account/settings change, transfers, admin actions -> up to ATO.
- **Bounty:** n/a (guide; author's directional effectiveness table: XSS-assisted 89%, CORS pivot 62%, JSON-no-token 55%).
- **One-line lesson:** Modern CSRF is a checklist: token (remove/sub/scope), SameSite (GET/override/2-min), Referer (suppress/substring), JSON (text/plain/CORS), plus multi-step and clickjacking fallbacks.
- **Source:** PayloadPlayground - CSRF Bypass Techniques. https://payloadplayground.com/blog/csrf-bypass-techniques-modern-web
