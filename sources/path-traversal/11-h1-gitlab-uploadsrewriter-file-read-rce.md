# HackerOne #827052 - GitLab: Arbitrary file read via UploadsRewriter -> RCE (vakzz/William Bowling)
Source: https://hackerone.com/reports/827052
Scraped: 2026-11-29 | Disclosed 2020-04-27 | Weakness Path Traversal | Critical (9-10) | **$20,000 total**

## Target / root cause
GitLab (Ruby on Rails). When MOVING an issue between projects, `UploadsRewriter` copies referenced upload files. It finds references with the regex `/uploads/(?<secret>[0-9a-f]{32})/(?<file>.*?)` and calls `FileUploader.retrieve_from_store!(file)` with NO validation of `file`. So `file` can contain `../` -> path traversal -> any file on the server is copied into the destination project and becomes readable.

## Exploitation (file read)
Create an issue whose description embeds a crafted upload reference:
`![a](/uploads/11111111111111111111111111111111/../../../../../../../../../../../../../../etc/passwd)`
Move the issue to a second project -> the traversal path is resolved, `/etc/passwd` is copied into the project and readable. Worked on gitlab.com (leaked real /etc/passwd lines).

## Escalation to RCE (the key lesson: file read is the ENABLER)
Rails `cookies_serializer` was `:hybrid` (accepts Marshal). Chain:
1. Use the arbitrary file read to grab `secret_key_base` from `/opt/gitlab/embedded/service/gitlab-rails/config/secrets.yml`.
2. With the signing secret, forge a signed `experimentation_subject_id` cookie containing a Marshalled `ActiveSupport::Deprecation::DeprecatedInstanceVariableProxy` gadget wrapping an ERB that runs ``echo vakzz was here > /tmp/vakzz``.
3. Send the cookie -> deserialized -> command executed. (cross-ref insecure-deserialization skill: leaked-secret_key_base -> Rails Marshal cookie RCE, same class as the Instagram bug.)

## Impact / bounty
Arbitrary file read (tokens, configs, private data) -> secret_key_base -> full RCE. $1,000 on triage, $19,000 on resolution ($20k total). Patched 12.9.1.

## Lesson / pattern
A path-traversal arbitrary-file-READ is rarely "just" info disclosure: on a Rails/Django/etc app, read the framework signing secret (secret_key_base / secrets.yml / settings) and forge a serialized cookie -> RCE. Traversal sinks hide in file-COPY/move/rename features (not only direct download params); an unvalidated `file` portion of a parsed reference is the bug. Validate/canonicalize the filename before any filesystem op.
