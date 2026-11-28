# SSTI extracted notes: tag index (normalized)

15 notes. Tags normalized for synthesis.

## By engine
- **Jinja2 / Python (Flask):** 01, 03, 04, 06, 10, 15(concept), 17, 19
- **Mako / Python:** 01, 04, 06
- **Twig / PHP:** 01, 05, 06, 10
- **Smarty / PHP:** 01, 06, 21
- **Blade / PHP (Laravel):** 06
- **FreeMarker / Java:** 01, 06, 07, 14
- **Velocity / Java:** 01, 04
- **Groovy / Java (Grails):** 06
- **ERB / Ruby:** 03, 04, 05
- **Handlebars / Node:** 20
- **lodash _.template / Node (library):** 23
- **EJS / Pug / Jade / Node:** 01 (Jade)
- **Razor / .NET:** 06
- **Tornado / Python:** 07
- **AngularJS CSTI (NOT SSTI):** 24

## By sub-variant / technique
- **Detection (polyglot fuzz, `${{<%[%'"}}%\`):** 03, 05, 07
- **Engine fingerprint (`{{7*7}}`, `{{7*'7'}}`, error messages):** 01, 03, 05, 07, 17, 19
- **Plaintext vs code context:** 01, 03, 07
- **Jinja2 object traversal (`__class__`/`__mro__`/`__subclasses__`):** 19, 06, 17
- **Node prototype traversal (`__proto__.constructor`, mainModule):** 20, 23
- **Sandbox escape / object chaining:** 01, 04, 05, 15
- **Developer-supplied object abuse:** 04, 05, 15
- **Filter / auto-escape / WAF bypass (chr, ?lower_abc, block/map, char-build):** 06, 14, 05
- **Blind SSTI (time-based, error-based, boolean-error-based):** 10
- **Stored / second-order (email/invite/profile):** 14, 17, 19, 20, 21
- **Library/dependency sink:** 23
- **Generic language-agnostic detection (`(1/0).zxy.zxy`):** 10
- **False positive (CSTI vs SSTI, impact gating):** 24

## By impact
- **RCE:** 01, 05, 06, 14, 15(file-delete), 17, 19, 20, 21, 23
- **Arbitrary file read / write:** 01, 04, 05, 15, 21
- **Secret / env / info disclosure:** 05, 23, 01(XWiki SSRF)
- **Destructive (file deletion):** 15
- **None / limited (self-DoS):** 24

## By source type
- **Methodology spine:** 01, 03, 04, 05, 07
- **Engine payload reference:** 06, 14
- **Novel research (blind):** 10
- **Disclosed H1 / real-world:** 17, 19, 20, 21, 23, 24
- **Lab walkthrough:** 15, 04
