# PortSwigger Web Security Academy - XXE injection (topic)
Source: https://portswigger.net/web-security/xxe
Scraped: 2026-11-29

## What XXE is
XML external entity injection: an attacker interferes with an app's processing of XML data. Often allows viewing files on the server filesystem and interacting with back-end/external systems the app can reach. Can escalate to SSRF, and in some situations to compromise of the underlying server.

## How XXE arises
Apps use XML to transmit data; they use a standard library/platform API to parse it server-side. XXE arises because the XML spec contains dangerous features (external entities, DTDs) and standard parsers support them even if the app doesn't use them. External entities load values from outside the DTD, based on a file path or URL.

## Types of XXE
- Retrieve files: external entity contains the contents of a file, returned in response.
- SSRF: external entity based on a URL to a back-end system.
- Blind XXE exfiltrate OOB: data transmitted to attacker-controlled system.
- Blind XXE via error messages: trigger parsing error containing sensitive data.

## Exploiting XXE to retrieve files
Modify submitted XML two ways: (1) introduce/edit a DOCTYPE defining an external entity with the file path; (2) edit a data value returned in the response to use the entity.

Normal:
```
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck><productId>381</productId></stockCheck>
```
Payload:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck><productId>&xxe;</productId></stockCheck>
```
Response includes `Invalid product ID: root:x:0:0:root:/root:/bin/bash ...`.

NOTE: real-world XML has many data values; any one might be reflected. Test each data node individually by placing the entity reference in it and checking the response.

LAB (APPRENTICE): Exploiting XXE using external entities to retrieve files.

## Exploiting XXE to perform SSRF
Define an external entity with the target URL, use it in a data value. If the entity value is reflected in the response -> two-way interaction (read response from URL). If not -> blind SSRF (still critical).
```
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "http://internal.vulnerable-website.com/"> ]>
```
LAB (APPRENTICE): Exploiting XXE to perform SSRF attacks.

## Blind XXE
App does not return defined external entity values. Direct file retrieval impossible; need OOB or error-based techniques. (See blind page.)

## Finding hidden attack surface
### XInclude attacks
App embeds client-submitted data into a server-side XML document (e.g. into a back-end SOAP request) then parses it. You don't control the whole document, so cannot define a DOCTYPE. Use XInclude instead - part of the XML spec that builds a document from sub-documents. Can be placed in any single data value.
```
<foo xmlns:xi="http://www.w3.org/2001/XInclude">
<xi:include parse="text" href="file:///etc/passwd"/></foo>
```
LAB (PRACTITIONER): Exploiting XInclude to retrieve files.

### XXE via file upload
Apps process uploaded files server-side. XML-based formats: DOCX (office), SVG (images). Even if app expects PNG/JPEG, the image library may support SVG (XML). Submit a malicious SVG -> hidden XXE surface.
LAB (PRACTITIONER): Exploiting XXE via image file upload.

### XXE via modified content type
Most POST uses application/x-www-form-urlencoded. Some sites tolerate other content types incl. XML. Reformat `foo=bar` to `Content-Type: text/xml` with `<?xml version="1.0"?><foo>bar</foo>`. If the body is parsed as XML -> reach hidden XXE surface.

## How to find/test
- File retrieval: external entity on a well-known OS file, used in reflected data.
- Blind: external entity to a system you control; monitor for interactions (Burp Collaborator).
- XInclude: when user data is placed into a server-side XML doc; try to retrieve a well-known file.
NOTE: XML is a data format - also test XML functionality for XSS and SQLi. May need XML escape sequences; can also use XML encoding to obfuscate/bypass weak defenses.

## Prevention
XXE arises because the parser supports dangerous features the app doesn't need. Disable them: disable resolution of external entities and disable XInclude support. Via config options or programmatic overrides; consult the parser/API docs.
