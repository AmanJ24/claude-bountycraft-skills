---
title: "SSTI: From Sandbox Escape to Remote Code Execution (PortSwigger custom-exploit lab)"
author: Daksh Dhamija (Cyber Security Write-ups / Medium)
url: https://cybersecuritywriteups.com/server-side-template-injection-ssti-from-sandbox-escape-to-remote-code-execution-82ead6cdc95c
date_published: 2026-09-22
date_scraped: 2026-11-28
platform: medium
disclosed_report: none
bounty: not stated (lab walkthrough)
vuln_class: ssti
---

<!-- Raw scraped text below (public, not member-only; trimmed). Candidate #15. Sandbox-escape mental model + the PortSwigger "SSTI with a custom exploit" lab via a developer-supplied object (user.setAvatar/gdprDelete). -->

# Sandbox escape to RCE via developer-supplied object (PortSwigger EXPERT lab)

## Sandbox mental model
A template sandbox restricts untrusted template code from: OS commands, filesystem, sensitive app objects, dangerous modules/classes, arbitrary method calls, network functionality. It does NOT remove the SSTI; it limits what you can do after achieving template execution.

- Unsandboxed path: `SSTI -> template execution -> dangerous function -> RCE`.
- Sandboxed path (blocked): `SSTI -> restricted execution -> dangerous functionality blocked`.
- Escape path: `SSTI -> restricted env -> explore accessible objects -> find unexpected capability -> chain objects/methods -> reach dangerous functionality -> RCE`.

**Core idea: a sandbox is only as strong as its attack surface.** It's a fence around connected objects. Templates MUST touch certain objects to do their job. If any allowed object - or a chain of properties/methods reachable from it - leads back to the runtime, the fence breaks. A sandbox can block 99% of dangerous imports/syscalls, but if the remaining 1% of reachable object surface routes back to the runtime, it fails. Security is defined by the ultimate REACHABILITY of what it allows, not what it forbids.

## The lab (SSTI with a custom exploit)
Objective: delete `/home/carlos/.ssh/id_rsa`. Creds wiener:peter.

**Step 1 - map the app via errors:** The avatar-upload feature errors when no image is supplied; the error discloses a method `user.setAvatar()` and the path `/home/carlos/User.php`. (Error messages leak the developer object + source path.)

**Step 2 - find the injection point:** The "preferred name" feature -> the `blog-post-author-display` POST parameter is the SSTI sink.

**Step 3 - exploit via the developer-supplied `user` object:**
- `user.setAvatar('/home/carlos/User.php')` -> errors (needs a second arg).
- `user.setAvatar('/home/carlos/User.php','image/jpg')` -> sets avatar to an arbitrary file.
- Render the template (post a comment, load the page), then read the file via `GET /avatar?avatar=wiener`. This discloses `User.php` source, revealing a `gdprDelete()` method that deletes the user's avatar file.

**Step 4 - solve:** `user.setAvatar('/home/carlos/.ssh/id_rsa','image/jpg')`, render, then send `user.gdprDelete()` -> deletes Carlos's SSH key.

## Root cause & lesson
Not merely "SSTI exists": the app exposed a POWERFUL developer-supplied object (`user` with `setAvatar`/`gdprDelete`) into an attacker-controlled template context without restricting what those methods could touch. Even when direct RCE is unavailable, developer-supplied objects massively expand the SSTI attack surface -> arbitrary file read, source disclosure, and destructive actions (file deletion). Chain legitimate app methods to reach impact.

## Prevention
Don't let users control templates; pass input as data. Minimize the template context (expose only required vars/objects); never expose objects with file/DB/admin methods; use a logic-less engine (Mustache); sandbox as defense-in-depth only; least privilege on the app process; isolate high-risk template processing in a locked-down container.
