# Extraction: HackTricks - WebSocket Attacks (full catalogue + tooling)

- Vuln type / sub-variant: Widest WS catalogue, incl. tunneled-protocol and framework-specific vectors: enumeration/MitM, WS as transport for MQTT/STOMP/AMQP, Socket.IO handshake/heartbeats/events, SERVER-SIDE PROTOTYPE POLLUTION via Socket.IO, WS fuzzing, WS Turbo Intruder (Burp extension), WS RACE CONDITIONS with Turbo Intruder, WS DoS (malformed-frame "Ping of Death"), bridge-WS-behind-HTTP middleware, and CSWSH with concrete code (Gorilla CheckOrigin=true, simple attack, cross-origin+cookie subdomain, stealing data).
- Target type: WS servers, Socket.IO/engine.io apps, MQTT/STOMP/AMQP-over-WS, Gorilla (Go) servers.
- Recon signal: identify the tunneled protocol (STOMP/MQTT frames); Socket.IO handshake (EIO=; transport=websocket); Gorilla servers with CheckOrigin returning true.
- Root cause: as elsewhere, plus framework quirks (Socket.IO merge -> SSPP; Gorilla default-permissive Origin check).
- Exploitation (distinct): CSWSH via Gorilla CheckOrigin always-true; cross-origin + cookie on a different subdomain; stealing data by sending the init command and exfiltrating; SSPP detection via Socket.IO (send a __proto__ payload in a Socket.IO event and observe polluted behavior); WS race conditions (fire many frames in one packet with WS Turbo Intruder); Ping-of-Death malformed frame DoS; bridging a WS behind HTTP to reuse HTTP tooling.
- Bypasses used: Gorilla CheckOrigin; subdomain-cookie; tunneled-protocol framing.
- Impact: CSWSH ATO, SSPP (-> RCE, cross-ref prototype-pollution), race-condition wins, DoS, injection into tunneled protocols.
- Bounty: n/a (reference, many real cases).
- One-line lesson: beyond message/handshake/CSWSH, WS also tunnels MQTT/STOMP/AMQP (inject there), Socket.IO can leak SSPP, Gorilla's default CheckOrigin is often left true (instant CSWSH), and WS Turbo Intruder enables WS race conditions and fuzzing.
- Tools: wscat, Burp WS features, WebSocket Turbo Intruder, Simple Websocket Client, OWASP ZAP.
- Source: HackTricks, WebSocket Attacks. https://hacktricks.wiki/pentesting-web/websocket-attacks.html
