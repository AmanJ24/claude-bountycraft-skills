# Lack of Origin check leads to CSWSH - HackerOne #535436 (Coda / Grammarly, REAL)

Source URL: https://hackerone.com/reports/535436
Researcher: fisher; program Coda (Superhuman/Grammarly); disclosed 2020-01-04; $800 bounty; High
Scraped: 2026-12-24

---

Real disclosed CSWSH. Coda docs' WebSocket endpoint did not check the Origin header on the handshake, so a malicious page could open a cross-site WS in the victim's session (CSRF on the handshake).

## Root cause
When opening a WebSocket channel the server did NOT check the Origin header before the 101 Switching Protocols. WebSockets are NOT restricted by the browser Same-Origin Policy, so with no defense an attacker page can open a WS to the vulnerable wss endpoint and get two-way communication in the victim's session. (First dubbed by Christian Schneider.)

## The two standard defenses (absent here)
- Check the Origin header on the first/handshake request (where the Cookie is sent) before issuing 101.
- Send a CSRF token in every WS message.

## Steps to reproduce
1. Log in to coda.io, open/create a document while proxying through Burp.
2. Burp Proxy WebSockets history: pick a URL like wss://coda.io/documentsCollab/<docId>/collab/?params=PARAMS&connectionId=...&EIO=3&transport=websocket.
3. In a "Simple Websocket Client" extension, open that wss URL -> immediately connects and receives a server message, confirming no Origin check. The params value is base64 of {"documentId":"DOCID"}.
Attack scenario: an admin invites the attacker to view-only collaborate -> attacker learns the document ID -> attacker embeds a CSWSH payload in a malicious page -> victim opens it and is hijacked -> the payload deletes/alters the document (or reads its contents, since WS is full-duplex).

## Impact
Force the victim to do any operation available over the WS (CSRF-style), and READ sensitive info (full-duplex). Rated High, $800.

## Generalizable lesson
A real-world CSWSH: a collaborative-doc WS handshake authenticated only by cookies, no Origin check and no CSRF token. Find the handshake, open it cross-site from a page you control, and you inherit the victim's session with two-way access. Fix = Origin allowlist + per-message CSRF token.
