# Controlling the web message source | PortSwigger

Source URL: https://portswigger.net/web-security/dom-based/controlling-the-web-message-source
Scraped: 2026-12-24

---

If a page handles incoming web messages unsafely (notably by not verifying the origin in the message event listener), properties/functions the listener calls become sinks. An attacker hosts a malicious iframe and uses postMessage() to feed data to the vulnerable listener, which forwards it to a sink on the parent page. Web messages thus become a SOURCE for any such sink.

## Attack construction
```
<script>
window.addEventListener('message', function(e) { eval(e.data); });
</script>
```
Exploit iframe (no origin check + targetOrigin "*"):
```
<iframe src="//vulnerable-website" onload="this.contentWindow.postMessage('print()','*')">
```
(Lab: DOM XSS using web messages; and a variant using a JavaScript URL - PRACTITIONER.)

## Flawed origin verification (bypasses)
- `indexOf('normal-website.com') > -1`: substring check, bypass with origin `http://www.normal-website.com.evil.net`.
- `startsWith()` / `endsWith('normal-website.com')`: bypass with `http://www.malicious-websitenormal-website.com`.
(Lab: DOM XSS using web messages and JSON.parse - PRACTITIONER.)

Any sink used by the message listener can lead to a vuln when origin verification is missing or weak. Impact depends on the receiver's handling: if it trusts the sender and passes data to a sink, the two documents jointly compromise the user.
