# Extracted: H1 #1427086 Grafana CVE-2021-43798
Source: 12-h1-grafana-cve-2021-43798-plugin-traversal.md | https://hackerone.com/reports/1427086

- Vuln type / sub-variant: unauthenticated path traversal in a static-asset route.
- Target type: Grafana 8.0.0-8.3.0, route `/public/plugins/<pluginId>/<file>`.
- Recon signal: a `/path/<segment>/<file>` asset route; `<pluginId>` just needs to be an installed plugin (`mysql`, `prometheus`, `graphite`, ...).
- Root cause: `<file>` served from the plugin dir without canonicalization -> `../` escapes; unauth.
- Exploitation steps: `curl TARGET:3000/public/plugins/mysql/..%2F..%2F..%2F..%2F..%2Fetc%2Fpasswd` (URL-encoded `../` because a proxy/router would collapse raw `/`). Read `/etc/passwd`, `conf/defaults.ini` (DB creds/secret_key), `data/grafana.db` (hashed creds + data-source secrets).
- Bypasses: `..%2f` (URL-encoded) to pass the router.
- Impact: unauth arbitrary file read -> config/DB secrets -> lateral movement. Mass-exploited Dec 2021 0-day. Fixed 8.3.1/8.2.7/8.1.8/8.0.7.
- Bounty: n/a (disclosed, no reward listed).
- Lesson: static-asset routes scoped by a path segment are classic traversal sinks; the segment just needs a valid prefix. Pivot the read to the app's OWN secrets (defaults.ini, grafana.db), not just /etc/passwd. Unauth traversal in a widely-deployed product = 0-day.
