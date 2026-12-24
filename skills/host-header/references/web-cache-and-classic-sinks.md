# Web cache poisoning via Host, auth bypass, vhost brute-force, classic injection

## Web cache poisoning via the Host header
A reflected Host (in the body, a redirect, or a `<script src>`) is usually not directly exploitable:
you can't make a victim's browser send a malicious Host. A **web cache** fixes that for the attacker:
1. Send a request whose Host reflects an injected payload into a CACHEABLE response.
2. Keep the cache KEY identical to normal users' requests (the trick: inject via something NOT in the
   key - standalone caches usually key on Host, so this works best on integrated/application caches,
   or combine with the ambiguous-request bypasses).
3. The poisoned response is stored and served to everyone hitting that key -> stored XSS, malicious
   script import, or redirect at scale.
(PortSwigger "Web cache poisoning via ambiguous requests". Deep-dive in the `web-cache-poisoning`
skill; this is the Host-specific entry point.)

## Authentication bypass / restricted functionality
Apps that gate "internal only" features on the Host can be bypassed by claiming to be internal:
```
GET /admin HTTP/1.1
Host: localhost
```
Also try `127.0.0.1`, the internal hostname, or an override header. (PortSwigger "Host header
authentication bypass" - APPRENTICE; the /admin panel appears, then delete the target user.) This is
IN-BAND and curl-drivable.

## Virtual-host brute-forcing
Public and private sites sometimes share a server. The internal name may resolve to a private IP (or
have no public DNS). Brute-force candidate Hosts (`intranet`, `internal`, `admin`, `dev`, `staging`,
`192.168.x`) against the server's IP with a wordlist (Burp Intruder) to reach an internal vhost.

## Classic server-side injection via Host
Every header is an injection vector. If the Host value is concatenated into a SQL query, template, or
command, the usual payloads apply via the Host (or `X-Forwarded-Host`):
```
Host: vulnerable-website.com' OR '1'='1
```
Cross-ref `sqli`, `ssti`, `os-command-injection`.

## Driving notes
Auth-bypass, vhost brute-force, and classic injection are IN-BAND (curl-drivable). Cache poisoning
needs the response to be cached and then re-served; drivable when you can observe `X-Cache` miss->hit
on a shared key.
