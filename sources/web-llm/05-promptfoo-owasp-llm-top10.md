# OWASP Top 10 LLM Security Risks (2025) - TLDR

Source URL: https://www.promptfoo.dev/blog/owasp-top-10-llms-tldr/
Author: Tabs Fakier (Promptfoo), 2025-07-14
Scraped: 2026-12-24

---

The OWASP Top 10 for LLM Applications (2025) taxonomy with a mitigation map.

## The 10 risks
1. Prompt injection - instructions that make the LLM act outside intent; direct (user text) or indirect (external input like a file/page/email). Leads to info disclosure, unauthorized function access.
2. Sensitive information disclosure - the LLM leaks PII/financial/health/legal/source data (often user-supplied in transcripts then trained on).
3. Supply chain vulnerabilities - outdated unpatched models, vulnerable third-party components, model merging, exploited devices running models.
4. Data and model poisoning - training/retraining data deliberately tainted (e.g. public feedback flooded with malicious content; RAG poisoning).
5. Improper output handling - LLM output passed to other systems without processing -> SQLi/XSS/etc. (the "insecure output handling" class).
6. Excessive agency - the LLM has too much agency (functions, permissions, autonomy); combined with malicious input -> damage. Limit to least privilege.
7. System prompt leakage - the system prompt (behavior instructions) leaks, revealing restrictions/architecture/API keys.
8. Vector and embedding weaknesses - weaknesses in embedding creation/storage/retrieval (RAG); craft near-identical vectors to bypass moderation.
9. Misinformation - confident wrong output trusted by users (hallucination).
10. Unbounded consumption - resource exhaustion / DoS; also model theft via unlimited queries.

## Mitigation map (action -> issues)
- Restrict model behavior with system instructions: 1,6,7
- Enforce least-privilege / privilege control: 1,2,6,7
- Validate and sanitize inputs AND outputs: 1,2,5,6
- Limit LLM permissions/capabilities: 1,6,7
- Use external systems to enforce logic / perform actions: 1,6,7
- Require human-in-the-loop / approvals: 1,6
- Segregate/isolate untrusted or external content: 1
- Track/monitor usage and behavior: 5,6
- Adversarial testing / red teaming: 1
- Limit input/output/data sizes and resource usage; rate-limit: 10
- Content security policies / output constraints: 5
- Encryption / secure storage: 2,8
- Review/classify/audit data and models; vet suppliers, verify models, maintain inventories: 3,4,8
- Hide/obfuscate system prompts; modify outputs to prevent leakage/injection: 2,5,7
- Restrict access to external sources/services; sandboxing: 2,4,10
- Fine-tune / RAG + label AI content: 9

## Note
LLM breaches jumped ~180% in the prior year. The 2026 list keeps the same shape with refinements. For bug bounty, the directly exploitable classes are prompt injection (1), insecure output handling (5), excessive agency (6), sensitive info / system-prompt disclosure (2,7), and data poisoning (4).
