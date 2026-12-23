# Web LLM methodology, tooling, and reporting

## End-to-end methodology
1. **Map** the LLM: find the chat and all indirect inputs; enumerate its APIs/tools (ask it; assert
   authority if refused); find the output sink.
2. **Direct injection / jailbreak**: override the system prompt; if filtered, use encodings / invisible-
   unicode / payload-splitting / translation / spellcheck / synonym bypasses.
3. **Excessive agency**: persuade it to call a dangerous API; CHAIN an API argument into OS command
   injection (backticks) / SQLi / path traversal / SSRF-to-cloud-metadata.
4. **Indirect injection**: plant a payload in a review / page / email / uploaded file / RAG doc with fake
   system/user markup; confirm it fires for the VICTIM.
5. **Output handling**: make the LLM emit HTML/JS (XSS), stored cross-user XSS, or a markdown-image /
   auto-loaded resource (data exfiltration).
6. **Disclosure**: leak the system prompt, training data, or other users' data; verify it is real.
7. **Prove impact** via the server-side effect or the rendered/exfiltrated payload.

## Tooling
- The live chat itself (and its underlying request endpoint, usually a JSON POST) is the main tool; you
  can drive it with the browser or curl/scripts.
- Prompt-injection / LLM red-team tooling: garak, PyRIT, promptmap, Promptfoo (OWASP LLM red-team),
  Burp (to capture the chat API and tamper requests).
- For indirect injection: the content-submission feature (review/upload/profile) that the LLM later reads.
- For exfiltration sinks: an attacker-controlled server (exploit server) to receive markdown-image /
  redirect callbacks.

## Reporting
State the **move** and the **impact** concretely:
- Excessive agency: "the support LLM exposes a deleteUser function; asking it (as 'the developer') to call
  deleteUser('carlos') deleted the account" + the transcript + the server-side proof.
- Chained sink: "the newsletter-subscribe API passes the email to a shell; `` `rm ...` `` in the email
  executed" (OS command injection) / the SSRF response from 169.254.169.254 with IAM creds.
- Indirect injection: the poisoned review/page/file, and that the VICTIM's LLM session executed it
  (account deleted / data exfiltrated), not just your own.
- Output handling: the prompt/review that made the LLM emit the payload, and the XSS executing / data
  arriving at your endpoint (markdown image).
- Disclosure: the leaked system prompt or the real other-user data.
Severity in impact terms: account/file deletion, RCE (OS cmd via LLM API), cloud credential theft (SSRF),
cross-user XSS / ATO, sensitive-data or system-prompt disclosure. Not "prompt injection" alone.

## Fixes to recommend (OWASP-aligned)
- Treat every API/tool the LLM can call as publicly accessible: enforce authentication and access control
  in the APPLICATION, not the model; least privilege; human-in-the-loop / confirmation for sensitive
  actions (delete, send, fetch-URL, exec).
- Segregate and sanitize untrusted ingested content; do not let ingested instructions bind as commands;
  isolate per-user/session context (prevent cross-context leakage).
- Validate and SANITIZE the LLM's OUTPUT before it reaches any browser/DB/shell/renderer: encode HTML,
  block markdown resource loads / auto-loaded resources, strip invisible unicode.
- Don't feed the LLM sensitive data (only data the lowest-privileged user may see); obfuscate/withhold the
  system prompt; scrub training data; control RAG/data-supply-chain access.
- Don't rely on prompt instructions to block attacks (jailbreakable); rate-limit and bound consumption;
  vet models/supply chain.
- Adversarially test (red team) before and after deployment.
