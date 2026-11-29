# Extract: InfoSec Write-ups - CSRF in 2025 (partial, member-only intro)

- **Vuln type / sub-variant:** Modern CSRF failure-mode taxonomy (where defenses fail today).
- **Target type:** Modern web APIs, OAuth flows, postMessage handlers, mobile apps.
- **Recon signal:** SameSite=None + permissive CORS; CSRF token echoed in an API response; OAuth without `state` validation; postMessage accepting any origin; mobile endpoint not checking CSRF tokens.
- **Root cause:** Protections exist but are mis-implemented at the seams (SameSite+CORS interaction, token leakage, OAuth state, postMessage trust, mobile).
- **Exploitation steps:** (free intro only) OAuth login hijack via missing `state`; steal leaked token then forge; iframe + postMessage to inject requests.
- **Bypasses used:** SameSite=None+CORS, token-leak, OAuth-state-missing, postMessage-any-origin.
- **Impact:** OAuth login hijack / permission grants; forged state changes.
- **Bounty:** n/a (article; member-only beyond intro - NOT bypassed).
- **One-line lesson:** In 2025 CSRF lives at the seams: SameSite+CORS, leaked tokens, OAuth `state`, postMessage, and mobile - "a protection exists" is not "it's implemented correctly".
- **Source:** InfoSec Write-ups (Vivek PS) - CSRF in 2025: "Solved" But Still Bypassable (member-only; free intro only). https://infosecwriteups.com/csrf-in-2025-solved-but-still-bypassable-942ca382ab77
