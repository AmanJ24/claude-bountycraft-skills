# Sandbox escape via developer-supplied object (PortSwigger custom-exploit lab)

- **Vuln type / sub-variant:** SSTI in a restricted environment; escalation via a developer-supplied object (no direct RCE) -> arbitrary file read + destructive action.
- **Target type:** "preferred name" field (PHP app); developer `user` object exposed to the template.
- **Recon signal:** avatar-upload error with no image discloses `user.setAvatar()` and path `/home/carlos/User.php`; "preferred name" POST param `blog-post-author-display` is the sink.
- **Root cause:** a powerful developer object (`user` with `setAvatar`/`gdprDelete`) exposed to an attacker-controlled template context without restricting what its methods can touch.
- **Exploitation steps:**
  1. `user.setAvatar('/home/carlos/User.php','image/jpg')` sets avatar to an arbitrary file.
  2. Render template (post + load comment), read via `GET /avatar?avatar=wiener` -> source discloses `gdprDelete()`.
  3. `user.setAvatar('/home/carlos/.ssh/id_rsa','image/jpg')` then `user.gdprDelete()` deletes Carlos's SSH key.
- **Bypasses used:** chain legitimate app methods (setAvatar -> read source -> gdprDelete) when direct code execution is unavailable.
- **Impact:** arbitrary file read, source disclosure, deletion of another user's file.
- **Bounty:** n/a (lab).
- **Lesson / pattern:** a sandbox is only as strong as the reachability of what it allows; developer-supplied objects massively expand the attack surface even without RCE. Error messages leak the object + source path.
- **Source:**
  - Title: SSTI: From Sandbox Escape to RCE (PortSwigger custom-exploit lab)
  - Author: Daksh Dhamija (Cyber Security Write-ups)
  - URL: https://cybersecuritywriteups.com/server-side-template-injection-ssti-from-sandbox-escape-to-remote-code-execution-82ead6cdc95c
  - Date: 2026-09-22
  - Disclosed report: none (lab)
  - Raw file: `sources/ssti/15-sandbox-escape-custom-object.md`
