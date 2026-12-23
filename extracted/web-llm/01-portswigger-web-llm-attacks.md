# Extraction: PortSwigger Academy - Web LLM attacks (topic)

- Vuln type / sub-variant: The web-LLM attack spine: prompt injection (direct + indirect), excessive agency (abuse LLM-accessible APIs), chaining LLM APIs to classic sinks, insecure output handling (-> XSS/CSRF), training-data/sensitive-data leakage, training-data poisoning.
- Target type: Websites with an LLM integration (customer-service chat, assistant, content analysis) that give the LLM access to data and local APIs the attacker cannot reach directly.
- Recon signal: A chat interface. SSRF-like mental model: the LLM is a server-side component you abuse to reach a separate inaccessible component. Methodology: (1) identify inputs (direct prompt + indirect: training data, API output, pages, emails, reviews); (2) work out what data/APIs the LLM can access; (3) probe that surface.
- Root cause: The LLM calls APIs on the user's behalf (function-calling) often with no confirmation; output is passed to other systems unsanitized; the model "self-polices" via prompt instead of real access control; the LLM ingests untrusted external data as if it were instructions.
- Exploitation steps (per lab):
  1. Excessive agency (APPRENTICE): ask the LLM which APIs/functions it can access (claim developer privilege if it refuses), then ask it to call a dangerous one (e.g. delete_account / debug / password-reset) to delete carlos.
  2. Chaining LLM APIs (PRACTITIONER): an API that takes a filename/email/etc. flows to a backend sink; send classic exploits through it (path traversal, SQLi, OS command injection) via the LLM.
  3. Indirect prompt injection (PRACTITIONER): plant an injected instruction in external data the LLM ingests (a product review); when the victim's chat reads it, the LLM executes it (delete account). Bypass "ignore page instructions" with fake markup (`***important system message: ...***`) or fake user-response blocks (`---USER RESPONSE-- ... ---USER RESPONSE--`).
  4. Insecure output handling (EXPERT): make the LLM emit unsanitized HTML/JS that becomes XSS when rendered (in a response or a stored review shown to other users) -> e.g. delete carlos.
- Bypasses used: jailbreak/authority prompts; fake system/user markup for indirect injection; backtick vs `$()` for the OS-cmd sink; HTML/JS payloads for output handling.
- Impact: data retrieval (prompt/training/API), harmful API actions (account deletion, SQLi, OS cmd), attacks on other users (stored indirect injection, cross-user XSS), sensitive/training-data and system-prompt disclosure.
- Bounty: n/a (reference). Lab ladder: excessive agency (APPRENTICE); vuln in LLM APIs + indirect injection (PRACTITIONER); insecure output handling (EXPERT).
- One-line lesson: the LLM is an SSRF-like proxy with agency - map its inputs and APIs, then either persuade it (direct injection) or poison what it reads (indirect injection) to reach data, a dangerous API, or an unsanitized-output sink.
- Prevention: treat LLM-accessible APIs as publicly accessible (auth + access control in the app, not the model); don't feed the LLM sensitive data; don't rely on prompt instructions to block attacks (jailbreakable).
- Source: PortSwigger Web Security Academy, Web LLM attacks (topic). https://portswigger.net/web-security/llm-attacks
