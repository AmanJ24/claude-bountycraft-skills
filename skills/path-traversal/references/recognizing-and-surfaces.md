# Recognizing path sinks, surfaces, and impact tiers

Distilled from notes 01, 02, 04, 06, 11, 12, 16. Paraphrased.

## The three behaviors of a path sink (decide which you have)
1. **READ** - the path is read and contents returned -> directory traversal -> arbitrary file read.
2. **INCLUDE/EXECUTE** - the path reaches `include()/require()` (PHP) and the file is RUN -> LFI -> route to RCE.
3. **EXTRACT (write)** - an archive is extracted and each entry's name becomes an output path -> Zip-Slip -> arbitrary file write.

## Path-shaped parameters (fuzz these; HackTricks top-25)
`?file= ?page= ?include= ?inc= ?path= ?dir= ?view= ?template= ?doc= ?document= ?download= ?content= ?lang= ?folder= ?root= ?pg= ?cat= ?action= ?board= ?show= ?site= ?type= ?layout= ?conf= ?locate= ?prefix= ?date= ?detail=`. SecLists Fuzzing/LFI wordlist. A value that already looks like a file/path (`home.html`, `en.php`, `/img/logo.png`) is the strongest tell.

## Surfaces
- Image/avatar/document loaders; PDF/report/export/invoice/download endpoints.
- Template / theme / skin / language selectors.
- Static-asset routes scoped by a path segment: `/public/plugins/<id>/<file>`, `/static/<...>`, `/assets/`, `/theme/<name>/<file>`, `/download?file=` - the `<id>`/prefix only needs to be VALID (Grafana: any installed plugin id like `mysql`,`prometheus`).
- File copy/move/rename/import where part of a PARSED reference is a filename (GitLab UploadsRewriter matched `/uploads/<secret>/<file>` and used `<file>` unvalidated).
- Archive-upload-and-extract (backup/theme/plugin/import) -> Zip-Slip.
- CMS plugin/theme source: grep for `include`/`require`/`file_get_contents`/`readfile`/`fopen` with a `$_GET/$_POST/$_REQUEST` component (Wordfence); AJAX `admin-ajax.php?action=...&file=`.
- Cross-surface: URL fetchers with `file://` (ssrf skill), XML parsers with `file://` (xxe skill).

## Impact tiers (highest first)
1. **LFI -> RCE** - included file executes (PHP). Via wrappers / filter-chain / poisoning. (notes 02,03,04,05)
2. **Read -> RCE pivot** - read a framework signing secret (`secret_key_base`/`secrets.yml`/Django `SECRET_KEY`/machineKey) and forge a serialized cookie -> RCE (GitLab $20k, note 11; cross-ref insecure-deserialization).
3. **Zip-Slip write -> RCE** - overwrite a web-shell / cron / `authorized_keys` / app binary (note 16).
4. **Unauth arbitrary file read** - config/DB secrets, `grafana.db`, `.env`, `wp-config.php` -> credential reuse / lateral movement (Grafana CVE-2021-43798, note 12). Unauthenticated = higher severity, mass-exploitable.
5. **Authed arbitrary file read** - source disclosure, back-end creds, SSH keys.
6. **Access-log token theft** - read access log via LFI, grep a URL-logged `?token=`, replay -> auth bypass (note 02).

## Key principle
Confirm you left the intended directory (read a known OS file), then make the read COUNT by targeting the app's own secrets - that's the difference between a low "info disclosure" and a critical ATO/RCE. For LFI, remember the file EXECUTES, so the ceiling is RCE.
