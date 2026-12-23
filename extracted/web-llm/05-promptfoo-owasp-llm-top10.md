# Extraction: Promptfoo - OWASP Top 10 for LLMs 2025 (taxonomy + mitigation map)

- Vuln type / sub-variant: The full OWASP LLM Top 10 2025 taxonomy, situating the web-exploitable classes among all ten.
- Target type: any LLM application.
- The ten: 1 Prompt injection, 2 Sensitive information disclosure, 3 Supply chain, 4 Data and model poisoning, 5 Improper (insecure) output handling, 6 Excessive agency, 7 System prompt leakage, 8 Vector and embedding weaknesses, 9 Misinformation, 10 Unbounded consumption.
- Which are directly bug-bounty-exploitable on a web target: 1 prompt injection (direct/indirect), 5 improper output handling (-> SQLi/XSS downstream), 6 excessive agency (abuse tools/APIs), 2/7 sensitive-info + system-prompt disclosure, 4 data poisoning (incl. RAG poisoning). 8 (embedding/RAG), 9 (misinformation), 10 (DoS/model theft), 3 (supply chain) are broader.
- Exploitation-relevant notes: improper output handling = LLM output passed to another system without processing (think Little Bobby Tables / SQLi, XSS); excessive agency = too much function/permission/autonomy + malicious input = damage; system-prompt leakage can expose API keys/architecture; embedding weakness = craft near-identical vectors to bypass moderation.
- Mitigation map (action -> issues): restrict behavior with system instructions (1,6,7); least-privilege (1,2,6,7); validate+sanitize inputs AND outputs (1,2,5,6); limit permissions (1,6,7); external systems enforce logic/actions (1,6,7); human-in-the-loop (1,6); segregate untrusted content (1); monitor (5,6); rate-limit/size-limit (10); CSP/output constraints (5); encryption/secure storage (2,8); obfuscate system prompts (2,7); restrict external sources + sandboxing (2,4,10); fine-tune/RAG + label AI output (9).
- Bounty: n/a (reference). LLM breaches up ~180% year-over-year.
- One-line lesson: use the Top 10 as a checklist; on a web target focus first on prompt injection, insecure output handling, excessive agency, and sensitive-info/system-prompt disclosure, since those turn into real exploits.
- Source: Promptfoo, OWASP Top 10 LLM Security Risks (2025) TLDR. https://www.promptfoo.dev/blog/owasp-top-10-llms-tldr/
