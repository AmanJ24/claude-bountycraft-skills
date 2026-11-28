# HackerOne #365271 - Basecamp: RCE via profile image upload (ImageMagick/Ghostscript, CVE-2017-8291) (gammarex/Jens, 2018)
Source: https://hackerone.com/reports/365271
Scraped: 2026-11-29 | Disclosed 2020-11-26 | Weakness: Command Injection - Generic | Severity Critical (9-10) | Bounty $5,000 | Resolved

## Target type
Basecamp profile image upload -> server-side image conversion.

## Recon signal / root cause
Upload accepts not just image files but PostScript/EPS files (renamed to .gif). ImageMagick/GraphicsMagick, when the input file starts with `%!`, invokes the PostScript interpreter Ghostscript. The deployed Ghostscript had CVE-2017-8291 (a `-dSAFER` sandbox escape via a crafted PostScript `.eps` using the `%pipe%` / setpagedevice OutputFile trick) -> remote command execution. Format-based detection (extension) is bypassed because ImageMagick dispatches on file MAGIC/content (`%!` -> PS coder), not the .gif extension.

## Exploitation
Upload a crafted `rce.gif` (actually PostScript starting with `%!`) as the profile image; it contains a shell command (PoC `ping -c1 attacker.com`, swap for any command). Server's ImageMagick -> Ghostscript executes it. Gain a remote shell -> privesc.

## Impact
RCE on Basecamp infrastructure. Critical. $5,000 ("one of the most serious vulnerabilities possible").

## Fix
Disallow the libgs-based PS and PDF coders in the ImageMagick security policy (`policy.xml` <policy domain="coder" rights="none" pattern="PS/EPS/PDF/XPS"/>). Also verify real image files by magic header before processing; upgrade Ghostscript.

## Lesson / pattern
Any server-side image conversion (profile avatars, thumbnails) with ImageMagick/GraphicsMagick is an RCE surface via delegate coders: Ghostscript (PS/EPS/PDF, CVE-2017-8291, "ImageTragick" CVE-2016-3714), and MVG/MSL. Extension checks don't help - ImageMagick dispatches on content magic. Distinct from argument injection (cf. Imgur #212696): here the malicious FILE CONTENT drives a vulnerable delegate, not injected command-line flags. Fix = ImageMagick policy.xml coder restrictions + magic-byte validation + patched delegates.
