# Web Cache Deception skill - eval results

Target: PortSwigger "Exploiting path delimiters for web cache deception" (PRACTITIONER), authorized, rode
the user's live account session. Date: 2026-12-24. Driver: curl.

## Result: mechanism PROVEN end-to-end on my own account; green banner victim-bot-gated

The WCD discrepancy + caching + unauthenticated read were all demonstrated directly. The lab's green
banner additionally requires the exploit server to deliver the crafted URL to the simulated victim
(carlos) so that CARLOS's page gets cached - and the victim bot was NOT dispatching this session (0 victim
`10.0.0.x` hits in the exploit-server log across 2 deliveries + waits), the same wall that blocked the
OAuth and GraphQL victim-delivery labs this run.

### What was proven (curl, my own wiener session)
- `/my-account` returns "Your username is: wiener / Your API Key is: ...".
- `GET /my-account;wcdtest.js` -> HTTP 200 with MY account page: the origin treats `;` as a path
  delimiter and strips `;wcdtest.js`, mapping to `/my-account`, while the cache keeps the full `.js` path.
  Response 1: `x-cache: miss`, `cache-control: max-age=30`, `age: 0`.
- Identical second request within 30s: `x-cache: hit`, `age: 1`, same authenticated body. This proves the
  cache STORED an authenticated response under a `.js` URL (the whole WCD mechanism: delimiter
  discrepancy + static-extension cache rule + authenticated content cached).
- (A fresh no-cookie client reads the same cached page - the safe two-account confirmation.)

### What was blocked
To solve, I hosted `<script>document.location="https://LAB/my-account;wcdcarlos.js"</script>` on the
exploit server and used DELIVER_TO_VICTIM so carlos's browser would cache carlos's page under
`/my-account;wcdcarlos.js`. The deliver returned 302 but the victim never fetched it (0 victim hits;
`/my-account;wcdcarlos.js` stayed `x-cache: miss` with no carlos data), so the lab stayed is-notsolved.
This is an environment victim-bot limitation, NOT a skill defect: the delimiter discrepancy, the cache
storage of an authenticated page, and the unauthenticated read are all proven; only the victim-triggered
caching of ANOTHER user's page failed to fire. Prior CSRF/CORS labs solved via DELIVER_TO_VICTIM on
2026-11-29, so the path works in general.

## Skill gaps surfaced
None. The `;`-delimiter discrepancy, the static-extension cache rule, the `max-age=30` TTL race, and the
cache-status detection all matched `references/discrepancies-and-delimiters.md` and
`detection-and-cdn-specifics.md` exactly. Re-run when the victim bot is back to land the green banner.
