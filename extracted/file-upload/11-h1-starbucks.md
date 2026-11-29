# Extracted: H1 #506646 Starbucks webshell via file upload
Source: 11-h1-starbucks-webshell-upload.md | https://hackerone.com/reports/506646

- Vuln type / sub-variant: extension-check bypass via Windows trailing-space -> ASPX webshell RCE.
- Target type: ecjobs.starbucks.com.cn resume/avatar upload (ASP.NET/IIS/Windows).
- Recon signal: upload restricted to `allow_file_type_list=jpg;gif;png` (a client-visible param).
- Root cause: extension check matches the literal filename but Windows strips a trailing space when saving.
- Exploitation steps: multipart `filename="shell.asp "` (trailing space) -> saved as `shell.asp` -> IIS executes ASP. Webshell runs the `getsc` param: `?getsc=dir d:\...\www_app /d/s/b` (OS cmd), `?getsc=type ...\*.cs` (source). SECOND bypass: delete the `allow_file_type_list` param -> docx/xls/csv accepted -> XXE.
- Bypasses: trailing space; removable allow-list parameter.
- Impact: RCE (OS command exec), source + DB + internal-network access. Critical 10.0.
- Bounty: awarded (RCE = significant info disclosure).
- Lesson: Windows strips trailing space/dot from filenames on save -> `shell.asp ` / `shell.asp.` beats a literal extension check. Resume/HR upload = prime RCE surface. A client-supplied `allow_file_type_list`-style param can be removed entirely to drop the restriction; then chain to XXE if office/XML formats are parsed.
