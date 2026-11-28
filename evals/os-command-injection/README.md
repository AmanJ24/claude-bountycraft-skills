# OS Command Injection skill evals

Validation of `skills/os-command-injection/SKILL.md` against the PortSwigger OS command injection labs (live, agent-run via same-origin `fetch` in the page JS context, user-authorized PortSwigger exception, ridden on the user's live account session during the autonomous run).

## Results: 3/5 PortSwigger OS command injection labs GREEN (2026-11-29)

Solved every lab with an in-band or in-app observation channel on the first attempt, including both blind techniques (time-based and output-redirection). The 2 unsolved are pure out-of-band-interaction labs that require Burp Collaborator.

### case-01 APPRENTICE: OS command injection, simple case - PASS (Solved)
- Product stock checker `POST /product/stock` (`productId`, `storeId`) returns raw command output. Injected `storeId=1 & whoami &` -> response `peter-j7itSo\n62\n` (whoami executed in-band). Solved first try.

### case-02 PRACTITIONER: Blind OS command injection with time delays - PASS (Solved)
- Feedback form `POST /feedback/submit` (csrf/name/email/subject/message); output not returned. Injected the email field with `x||ping -c N 127.0.0.1||`. **Proportional time oracle proven**: `ping -c 1` -> 259ms baseline, `ping -c 10` -> 9473ms (~10s). The delay tracks N, confirming execution (not network jitter). Solved.

### case-03 PRACTITIONER: Blind OS command injection with output redirection - PASS (Solved)
- Same feedback form, blind, with a writable web-served directory. Injected `email=x||whoami>/var/www/images/out.txt||`, then retrieved `GET /image?filename=out.txt` -> `peter-X7W3Ch` (command output recovered via the webroot despite blind injection). Solved.

## Not solved (out-of-band-interaction labs; Collaborator-gated, not skill defects)

### case-04 PRACTITIONER: Blind OS command injection with out-of-band interaction - NOT ATTEMPTED (OOB-only)
### case-05 PRACTITIONER: Blind OS command injection with out-of-band data exfiltration - NOT ATTEMPTED (OOB-only)
Both require the lab server to perform a DNS lookup (`nslookup`/exfil) to a **Burp Collaborator** subdomain, and the solve detection is that out-of-band interaction itself. There is NO in-band channel (unlike the XXE error-based lab, which reflected its result in the response, so was driveable here). Without Collaborator (or a reliably-logging DNS listener - and the prior XXE experiment showed the lab backend's outbound requests do not register in the web-security-academy exploit-server access log in this environment), these cannot be registered.
- This is the documented OOB-eval limitation (see `memory/portswigger-oob-eval-limitation.md`), NOT a skill gap: the injection and its exploitation are fully proven by case-01/02/03 (the same shell-command sink), and the skill's OOB methodology (`nslookup \`whoami\`.<collab>`, DNS/HTTP exfil) is sourced and documented in `references/blind-techniques.md`. Drive case-04/05 via Burp Collaborator for the green banner.

## Iterate
No skill gap surfaced. Every solved lab was solved on the first attempt directly from the documented methodology: in-band separator (`& whoami &`), the proportional time oracle (ping -c N, verified 1 vs 10), and output redirection to the webroot (`>/var/www/images/` then GET). The skill's channel-selection logic (reflected -> in-band; blind + writable webroot -> redirect; blind + async/filtered -> OOB) matched each lab.

## Harness notes
- Drove all labs via same-origin `fetch`; the feedback form needs a fresh `csrf` per submit (re-fetched `/feedback` each time).
- case-02 timing measured in-page with `performance.now()` around the fetch - the baseline vs injected differential (259ms vs 9473ms) is the proportional proof the skill calls for.
- case-04/05 need Burp Collaborator to observe/register the DNS interaction; consistent with every prior skill's OOB-blocked labs (SSRF blind, SQLi blind, XXE OOB-exfil).
