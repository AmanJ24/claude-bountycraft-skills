# Extraction: Vaadata - GraphQL API Vulnerabilities, Common Attacks and Security Tips

- Vuln type / sub-variant: Structured pentest methodology + the downstream sinks GraphQL resolvers reach: DoS, batched queries/aliases, broken auth/authz, and classic web vulns via GraphQL (stored XSS, arbitrary file upload + path traversal, RCE).
- Target type: GraphQL APIs; schema/types/queries/mutations explained.
- Recon signal: discover endpoints; fingerprint with graphw00f; enumerate with introspection/Clairvoyance/Voyager/InQL/graphql-cop/Postman.
- Root cause: resolver args reach dangerous sinks; missing authz; resource amplification.
- Exploitation steps:
  - DoS: deeply nested/circular queries, aliases.
  - Batched queries/aliases: brute force / rate-limit bypass.
  - Broken auth/authz: IDOR and privilege issues in resolvers.
  - Downstream sinks: a resolver argument that lands in HTML -> STORED XSS; in a file path/upload -> arbitrary file upload + path traversal; in a shell/eval -> RCE. GraphQL is the delivery vector; the sink is the classic bug.
- Bypasses used: aliases/batching.
- Impact: DoS, auth/authz break, stored XSS, file upload/path traversal, RCE.
- Bounty: n/a (reference).
- One-line lesson: treat GraphQL resolver arguments like any other untrusted input: they can carry XSS, file-upload/path-traversal, injection and RCE into the backend; the GraphQL layer just changes how the payload is delivered.
- Tools: graphw00f (fingerprint), graphql-cop (audit), Clairvoyance, Voyager, InQL, Postman.
- Prevention: input validation, depth/complexity limits, batching limits, authz, disable introspection.
- Source: Vaadata, GraphQL API Vulnerabilities, Common Attacks and Security Tips. https://www.vaadata.com/en/blog/graphql-api-vulnerabilities-common-attacks-and-security-tips/
