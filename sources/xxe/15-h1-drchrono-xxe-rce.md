# HackerOne #55431 - drchrono: XML Parser Bug: XXE which leads to RCE (sasi2103, 2015)
Source: https://hackerone.com/reports/55431
Scraped: 2026-11-29 | Disclosed 2016-06-13 | Weakness: Code Injection | Bounty $500 | Resolved

## Target type
Healthcare EHR app (drchrono). Feature: "Update patient (via C-CDA XML)" - a clinical-document XML import for patient records. Classic hidden surface: a domain-specific XML import (HL7 C-CDA) nobody flags as "an XML endpoint".

## Recon signal
An import feature that downloads a template XML from the site, lets you edit and re-upload it, then shows a "Preview" rendering of the parsed content. Reflected preview = classic in-band XXE channel.

## Steps
1. Login. 2. Patients -> patient. 3. "Update patient (via C-CDA XML)". 4. Download the site's own template C-CDA XML (AXAX000001.xml), add a DOCTYPE + external entity (file:///etc/passwd). 5. Click Preview -> /etc/passwd contents rendered in the preview.

## Root cause
C-CDA XML parsed server-side with external-entity resolution enabled; parsed content reflected into the preview.

## Impact
Arbitrary file read (/etc/passwd shown). Reporter noted "That can be any file on the system or any command" and titled it XXE->RCE (vendor retitled to "XML Parser Bug: XXE ... leads to RCE"). Vendor fixed within a week, re-tested XML uploads in several places.

## Lesson / pattern
Domain-specific XML import formats (HL7 C-CDA here; also GPX, KML, SAML, OOXML) are prime XXE surface. A "Preview" of parsed input is a ready-made in-band reflection channel. Download the app's own template, weaponize it, re-upload.
