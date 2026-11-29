# Extracted: infosecwriteups file inclusion -> RCE
Source: 05-infosecwriteups-sessions-logpoisoning-wrapperchain.md

- Vuln type / sub-variant: traversal -> LFI -> RCE via PHP sessions / log / wrapper chaining.
- Target type: PHP `?file=` include.
- Recon signal: `../../etc/passwd` read; PHPSESSID cookie present.
- Root cause: include sink + server-writable, attacker-controlled locations.
- Exploitation steps: (1) session poisoning - get a controlled value into `$_SESSION`, include `/var/lib/php/sessions/sess_<PHPSESSID>&c=id`; (2) log poisoning (UA/request-line -> access.log); (3) wrapper chaining (php://filter source leak -> data://input/filter-chain exec).
- Bypasses: n/a (escalation focus).
- Impact: RCE.
- Bounty: n/a.
- Lesson: PHP session file is the most reliable write-then-include target (deterministic path from the cookie, every PHP app has one). Chain: read source -> find controllable session field -> poison -> include.
