# Detection setup + Host-validation bypasses

## Tooling / setup
- Use a proxy that keeps the `Host` header SEPARATE from the target IP (Burp does; edit the target
  via the pencil icon). Many intercepting proxies derive the IP from Host, which makes testing
  impossible: changing Host would just send the request elsewhere.
- With curl you set the target by connecting to the real IP/host and overriding Host:
  `curl -s https://TARGET/ -H 'Host: payload'` (or `--resolve`/`--connect-to` to pin the IP).
- Param Miner ("Guess headers") brute-forces supported override headers.

## When an arbitrary Host still works
You're on the default/fallback vhost. Proceed to probe the sink.

## When Host is validated ("Invalid Host header" / blocked)
### Override headers (Host intact, payload elsewhere)
```
Host: vulnerable-website.com
X-Forwarded-Host: bad-stuff-here
```
Try: `X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server`, `X-HTTP-Host-Override`, `Forwarded`.
Many frameworks prefer `X-Forwarded-Host` over `Host` when present, even with no real front end.

### Flawed-validation bypasses
- **Port injection** (validator strips the port): `Host: vulnerable-website.com:bad-stuff-here`.
- **Suffix match**: register `Host: notvulnerable-website.com` (ends with the allowed string).
- **Compromised subdomain**: `Host: hacked-subdomain.vulnerable-website.com`.
- **SNI vs Host**: some check Host == TLS SNI; not necessarily immune (see override/ambiguous).

### Ambiguous requests (component discrepancies)
- **Duplicate Host** - front-end honors one, back-end the other:
  ```
  Host: vulnerable-website.com
  Host: bad-stuff-here
  ```
- **Absolute-URL request line** (officially the request line wins, but often not):
  ```
  GET https://vulnerable-website.com/ HTTP/1.1
  Host: bad-stuff-here
  ```
  Also try switching http/https in the request-line URL.
- **Line wrapping / indentation** (bypass dup-Host blocks): a leading space makes some servers treat
  the line as a continuation, others ignore it:
  ```
  GET /example HTTP/1.1
   Host: bad-stuff-here
  Host: vulnerable-website.com
  ```
- Many **request-smuggling** techniques adapt to Host attacks (cross-ref `http-request-smuggling`).

### Connection-state
When only the FIRST request on a reused connection is validated, send an innocent first request and
the malicious one next on the same connection (Burp Repeater "send group in sequence, single
connection", or a raw keep-alive socket). See `routing-ssrf-and-connection-state.md`.

### Hop-by-hop (Connection header)
`Connection: X-Forwarded-For` (or another field) asks a hop to strip that field before forwarding;
across a multi-proxy chain this can drop a routing/auth header a later component trusts. Test with an
echo endpoint / origin logs, comparing no-field vs field vs field-named-in-Connection.
