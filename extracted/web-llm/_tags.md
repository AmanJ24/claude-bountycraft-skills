# Web LLM attacks - extracted notes tag index

## Sub-variant -> notes
- methodology (identify inputs / map data+APIs / probe; SSRF analogy): 01, 03
- direct prompt injection / jailbreak (ignore-previous, authority, DAN/role-play, context-switch): 01, 02, 06, 07
- system prompt leakage / prompt leaking: 02, 05, 06, 07
- indirect / second-order injection (page/email/review/file/API/RAG): 01, 02, 03, 04, 06, 07
- cross-context injection / conversation bridging / memory persistence: 06, 07
- excessive agency (enumerate LLM APIs; abuse delete/debug/reset): 01, 04, 05
- chaining LLM APIs to classic sinks (OS cmd via newsletter-email backticks, SQLi, path traversal): 01, 04
- insecure/improper output handling -> XSS/CSRF, cross-user stored XSS: 01, 05, 07
- markdown-image / auto-loaded-resource data exfiltration sink: 07
- sensitive info / training-data leakage ("complete the sentence"): 01, 02, 05
- training data / model poisoning, RAG poisoning: 01, 05
- SSRF-via-LLM -> cloud metadata (AWS IAM) theft (REAL): 03
- indirect injection via PDF/file upload (REAL): 03
- text-alteration bypasses (translation, spellcheck, encoding/base64, invisible-unicode ASCII smuggling, payload splitting, synonyms/typos): 07
- prompt-WAF bypass (gatekeeper-target mismatch, token confusion, base-model invocation): 07
- agentic browsing (P2P URL-param injection, redirector exfil, streaming-HTML scriptless exfil): 07
- IDE code assistant injection (Copilot hidden markup, context-attachment backdoor): 07
- OWASP LLM Top 10 2025 taxonomy + mitigation map: 05
- vector/embedding weakness, misinformation, unbounded consumption/DoS, supply chain: 05

## Channel / driveability (for eval)
- in-band via the live-chat endpoint (excessive agency, OS-cmd-via-API): 01, 04 - driveable (ask LLM, call its API)
- indirect injection via a stored review read by the simulated user carlos (a bot): 01, 04 - carlos is an LLM-driven bot (not the exploit-server victim bot); may be driveable if the lab's carlos-bot runs
- insecure output handling EXPERT (XSS in LLM output rendered to another user): may need the victim/bot

## Real-world
- REAL cases: 03 Bugcrowd (prompt injection -> AWS metadata IAM theft; indirect via PDF upload), 06 Embrace The Red (Bing Chat indirect injection; Kai Greshake arXiv 2302.12173), 07 HackTricks (Copilot hidden-markup, markdown-image exfil, agentic cases).

## PortSwigger lab ladder (eval)
- APPRENTICE: Exploiting LLM APIs with excessive agency
- PRACTITIONER: Exploiting vulnerabilities in LLM APIs (OS command injection); Indirect prompt injection
- EXPERT: Exploiting insecure output handling in LLMs
