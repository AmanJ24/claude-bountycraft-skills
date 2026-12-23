# Extraction: Detectify / Jon Bottarini - GraphQL parameter smuggling (New Relic, REAL)

- Vuln type / sub-variant: Field-level authorization bypass via "parameter smuggling" - adding a sensitive field to an object you can already query, where the resolver omits a per-field admin check. Plus a secret-hunting technique (Burp response filter for a known secret).
- Target type: New Relic GraphQL API (/accounts/.../graphql); restricted vs admin user roles.
- Recon signal: Diff the GraphQL queries an ADMIN sends vs a restricted user; test whether an admin-only field/query is accepted on the restricted account.
- Root cause: The app enforced the admin-only restriction for viewing the account licenseKey at the UI/endpoint level but NOT at the field resolver, so a restricted user could request currentAccount.licenseKey inside an otherwise-allowed currentUser{currentAccount{...}} query and receive it.
- Exploitation steps:
  1. As a restricted user, send the normal currentUser{email currentAccount{name capabilities{name} ...}} query (works).
  2. Add the licenseKey field inside currentAccount.
  3. Response now includes licenseKey (admin-only secret) for the restricted user -> full account key exfiltrated.
  4. Part 2: knowing the admin's licenseKey, paste it into Burp's response filter, browse as the restricted user; Burp flags a stray GraphQL logging request that also leaks the key.
- Bypasses used: field smuggling (adding a field the resolver does not authz-check).
- Impact: privilege escalation / information disclosure (account license key -> write metrics to the account). Disclosed, fixed (smuggled field now returns null for non-admins; stray endpoint removed).
- Bounty: not stated (New Relic program; disclosure permitted).
- One-line lesson: GraphQL authz must be per field/resolver, not per endpoint - add sensitive fields (licenseKey/token/email/role/secret) to objects you can already reach, and diff admin-vs-lowpriv queries; also filter traffic for a known secret to catch accidental disclosure.
- Prevention: enforce field-level authorization; remove endpoints that log/return secrets.
- Source: Detectify / Jon Bottarini, GraphQL abuse: bypass account-level permissions through parameter smuggling. https://detectify.com/blog/graphql-abuse-bypass-account-level-permissions-through-parameter-smuggling
