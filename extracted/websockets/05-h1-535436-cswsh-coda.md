# Extraction: HackerOne #535436 - CSWSH via missing Origin check (Coda/Grammarly, REAL)

- Vuln type / sub-variant: Real disclosed CSWSH: the WS handshake did not validate the Origin header.
- Target type: Coda collaborative-docs WS endpoint (wss://coda.io/documentsCollab/<docId>/collab/...).
- Recon signal: open the app's wss URL from a "Simple Websocket Client" extension (different origin) -> it connects and the server sends a message = no Origin check. The params value is base64 of {"documentId":"DOCID"}.
- Root cause: server issued 101 Switching Protocols without checking Origin; WS is not bound by SOP, so an attacker page can open the WS in the victim's cookie session (full-duplex).
- Exploitation steps: an admin invites the attacker to view-only collaborate -> attacker learns the document ID -> attacker embeds a CSWSH payload in a malicious page -> victim opens it -> hijacked connection deletes/alters the document or reads its contents.
- Bypasses used: missing Origin check; no per-message CSRF token.
- Impact: perform any WS operation as the victim (CSRF) + read sensitive data (full-duplex). Rated High.
- Bounty: $800 (Coda / Superhuman-Grammarly, disclosed 2020).
- One-line lesson: a real CSWSH is exactly PortSwigger's model - a cookie-authenticated collaborative-doc handshake with no Origin check and no CSRF token; test by opening the wss URL from a foreign origin and seeing if it connects + returns data.
- Prevention: check Origin on the handshake (allowlist) before 101; send a CSRF token in every WS message.
- Source: HackerOne #535436 (fisher / Coda). https://hackerone.com/reports/535436
