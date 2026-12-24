# The four discrepancy classes and their payloads

WCD comes from the cache and origin interpreting one URL differently. Four classes.

## 1. Path-mapping discrepancy (static-extension rule)
The origin ignores a trailing segment, so an appended fake static file maps to the dynamic route:
```
GET /my-account/wcd<rand>.css   -> origin serves /my-account, cache stores .css
GET /account/settings/x.js      -> origin /account/settings
```
The original Omer Gil vector (`/home.php/non-existent.css`). Test a range of extensions
(`.css .js .ico .png .exe .txt .woff2 ...`) because the cache's list is wide and the origin may ignore
the suffix for some but not others.

## 2. Delimiter discrepancy (static-extension rule)
The origin treats a character as a path TERMINATOR (strips the rest) while the cache keeps the full path
(including the `.js` it will cache on):
```
GET /my-account;wcd<rand>.js    -> Tomcat/Java: origin /my-account ; cache keys /my-account;...js
GET /api/account?;%0aignored.css
```
Delimiters to fuzz, RAW and PERCENT-ENCODED (test every ASCII char; use the PortSwigger WCD delimiter
list, and turn OFF Burp Intruder payload encoding):
- `;` (matrix params; Tomcat, many Java stacks)
- `?` and `%3f` (query separator)
- `#` and `%23` (fragment)
- `%0a` / `%0d` (newline / CR - truncate the origin's path view)
- `%00` (null byte - older parsers)
- `\` / `%5c` (backslash separator on some Windows origins)
Pair each with a cached extension (`;x.js`, `?x.css`, `#x.css`).

## 3. Delimiter-decoding discrepancy
The origin DECODES an encoded delimiter before routing while the cache does not (or vice versa): send the
encoded form (`%3b`, `%23`, `%2f`) and see whether only one side treats it as special. Useful when a raw
delimiter is blocked/normalized by one layer but the encoded form slips past.

## 4. Normalization discrepancy (static-directory rule)
The cache caches everything under a static prefix; a traversal routes the origin back to a dynamic route:
```
GET /static/..%2f..%2fmy-account   -> cache sees /static/ (cacheable); origin normalizes to /my-account
GET /assets/%2e%2e/account
```
Two sub-variants, detect each side separately:
- Origin normalizes the traversal, cache does not (cache keys the literal /static/... path).
- Cache normalizes, origin does not.
PortSwigger has separate labs for origin-server and cache-server normalization.

## Choosing
Path-mapping and delimiters pair with the static-EXTENSION rule (append a cached extension). Normalization
pairs with the static-DIRECTORY rule (traverse out of /static/). Probe which rule the cache uses first,
then pick the matching discrepancy. Always map with a unique cache-buster so you do not pollute the live
cache.
