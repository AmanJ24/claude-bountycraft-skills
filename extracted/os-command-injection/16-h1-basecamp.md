# Extracted: H1 #365271 Basecamp ImageMagick/Ghostscript RCE
Source: 16-h1-basecamp-imagemagick-ghostscript-rce.md | https://hackerone.com/reports/365271

- Vuln type / sub-variant: RCE via malicious FILE CONTENT driving a vulnerable image-processing delegate (not argument injection).
- Target type: Basecamp profile image upload -> server-side ImageMagick/GraphicsMagick conversion.
- Recon signal: upload accepts PostScript/EPS renamed to .gif (extension check bypassed; ImageMagick dispatches on magic `%!`).
- Root cause: ImageMagick invokes Ghostscript (PS/EPS/PDF coder) on `%!`-prefixed files; deployed Ghostscript had CVE-2017-8291 (-dSAFER escape via crafted EPS OutputFile/%pipe%) -> RCE.
- Exploitation steps: upload crafted rce.gif (PostScript starting `%!`) containing a shell command (`ping -c1 attacker.com`); server converts -> executes.
- Bypasses: extension-based upload filtering (content magic drives dispatch).
- Impact: remote shell -> privesc. Critical, $5,000.
- Bounty: $5,000.
- Lesson: server-side image conversion (avatars/thumbnails) with ImageMagick/GraphicsMagick = RCE surface via delegate coders (Ghostscript CVE-2017-8291, ImageTragick CVE-2016-3714, MVG/MSL). Extension checks useless. Fix = policy.xml coder restrictions (disable PS/EPS/PDF/MVG/MSL) + magic-byte validation + patched delegates. Distinct from argument injection (content-driven delegate vs injected flags).
