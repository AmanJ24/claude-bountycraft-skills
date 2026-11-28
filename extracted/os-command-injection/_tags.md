# OS command injection extracted notes - tag index

## By sub-variant
- in-band / direct: 01, 02, 03, 05, 07
- blind time-based: 01, 02, 05, 07, 19
- blind output-redirect to webroot: 01, 02, 07
- blind OOB (DNS/HTTP exfil): 01, 02, 04, 05, 07, 19
- second-order / stored: 02, 04
- ARGUMENT / flag injection (CWE-88): 02, 03, 04, 05, 06, 07, 15
- image-processing delegate RCE (content-driven): 16 (ImageMagick/Ghostscript)
- library sink (Kernel#open pipe / exec-vs-execFile / proc_open string): 18, 04
- polyglot: 03

## By separator / primitive
- `& && | ||` (both OS): 01, 03, 07
- `; newline backtick $()` (Unix): 01, 02, 03, 07
- inline substitution `$()`/backticks: 01, 02, 03, 07, 19

## By argument-injection gadget
- gm/ImageMagick convert -write |cmd: 15
- tar --use-compress-program / --checkpoint-action=exec: 05, 07
- curl -o/-K/--output, ssh -oProxyCommand, git --upload-pack, find -exec, wget --use-askpass, zip -T -TT, mvn -Dexec.executable: 07
- ping/tcpdump/curl flags via CGI; ExifTool -if (newline key); JVM -XX:OnOutOfMemoryError: 04
- PHP escapeshellcmd failure (wget --directory-prefix): 06

## By filter / WAF bypass
- $IFS / ${IFS}$9: 03, 05, 07
- brace expansion / wildcards / redirection: 03, 07
- quotes / backslash / case / hex / ANSI-C: 03, 07
- UTF/WorstFit fullwidth quotes: 03
- CVE-2024-4577 PHP-CGI best-fit %AD: 07
- BASH_ENV smuggling: 07

## Windows specifics: 03, 07 (certutil/curl LOLBAS, %COMSPEC%, powershell -enc/iex, timeout, random-case)

## Prevention: 06 (OWASP per-language), 07 (Vulnsy list-form per-language), 02, 05 (avoid shell); `--` sentinel 05/06/07; escapeshellarg not escapeshellcmd 02/05/06

## Blind-proof methodology (proportional time + conditional + DNS exfil): 19, 01, 07

## CVE index
- CVE-2016-10033 ImageTragick context: 15
- CVE-2017-8291 Ghostscript -dSAFER escape: 16
- CVE-2017-17405 Ruby Net::FTP Kernel#open pipe: 18
- CVE-2019-7256 / CVE-2022-31499 eMerge E3: 19
- CVE-2019-25224 WP DB Backup: 02
- CVE-2024-4577 PHP-CGI Windows best-fit: 07
- CVE-2024-3400 PAN GlobalProtect, CVE-2024-23897 Jenkins, CVE-2024-21887 Ivanti, CVE-2024-20399 Cisco NX-OS, CVE-2024-3721 TBK DVR, FG-IR-24-344 Fortinet: 07
- Synology Photos Pwn2Own 2024, PaperCut, TOTOLINK, Savane, NetScaler: 04

## Real-world disclosed reports
- 15 Imgur gm-convert argument injection (Critical)
- 16 Basecamp ImageMagick/Ghostscript upload ($5k)
- 18 Ruby Net::FTP Kernel#open pipe (CVE-2017-17405)
- 19 Synack eMerge blind-RCE-over-DNS methodology
