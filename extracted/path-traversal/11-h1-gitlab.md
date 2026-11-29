# Extracted: H1 #827052 GitLab UploadsRewriter file read -> RCE
Source: 11-h1-gitlab-uploadsrewriter-file-read-rce.md | https://hackerone.com/reports/827052

- Vuln type / sub-variant: path traversal via a file-COPY feature -> arbitrary file read -> RCE.
- Target type: GitLab (Ruby on Rails); UploadsRewriter when moving an issue between projects.
- Recon signal: a feature that copies/moves referenced files; `file` portion of a parsed reference unvalidated.
- Root cause: `UploadsRewriter` matches `/uploads/<secret>/<file>` and calls `retrieve_from_store!(file)` with no validation of `file` -> `../` escapes.
- Exploitation steps: issue description `![a](/uploads/1111...1111/../../../../../../../etc/passwd)`; move issue -> traversal path resolved, file copied into project and readable. Worked on gitlab.com.
- Escalation (the key lesson): read `secret_key_base` from `config/secrets.yml` -> forge a signed `experimentation_subject_id` cookie with a Marshalled `DeprecatedInstanceVariableProxy`+ERB gadget (cookies_serializer :hybrid) -> RCE.
- Bypasses: traversal in a parsed-reference field, not a direct param.
- Impact: arbitrary file read -> secret_key_base -> full RCE. Critical.
- Bounty: $20,000 ($1k triage + $19k).
- Lesson: file-READ is rarely "just" info disclosure - read the framework signing secret and forge a serialized cookie -> RCE (cross-ref insecure-deserialization). Traversal hides in COPY/move/rename features, not only download params.
