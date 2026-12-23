# GraphQL abuse: Bypass account level permissions through parameter smuggling (New Relic, REAL)

Source URL: https://detectify.com/blog/graphql-abuse-bypass-account-level-permissions-through-parameter-smuggling
Author: Jon Bottarini (Detectify Crowdsource), 2018-03-14
Scraped: 2026-12-24

---

Real disclosed privilege-escalation / information-disclosure bug in New Relic (permission to disclose granted). Technique the author calls GraphQL "parameter smuggling": because GraphQL lets one request pull many fields/objects at once, and because developers often fail to map account-level permissions consistently onto GraphQL resolvers, a restricted user can add ("smuggle") an extra field into a query and retrieve data their account should not see.

## The bug
New Relic had a per-user permission where only admins could view the account licenseKey (which allows writing metrics). A restricted user could not see it in the app. A normal restricted-user GraphQL query:
  POST /accounts/REMOVED/graphql
  { currentUser { email currentAccount { name capabilities{name} apmSubscription: subscription(productLine:"apm"){productLine} infraSubscription: subscription(productLine:"infrastructure"){trialEligibility{state} trial{endTime}} } } }
The app did NOT check whether the querying user was an admin at the field level, so adding a licenseKey field inside currentAccount returned it:
  { currentUser { email currentAccount { name licenseKey capabilities{name} ... } } }
Response now included "licenseKey":"95d24ccefada021a6REDACTED" for a restricted user. Full account license key exfiltrated by smuggling one field.

## How it was found
Compare the GraphQL queries the ADMIN account sends with those the restricted user sends; test whether an admin-only query/field is accepted on the restricted account. Field-level authorization gaps show up as fields that return data they shouldn't.

## Part 2: Burp filter to find leaked secrets
Knowing the admin's licenseKey, the author pasted it into Burp's filter, then browsed as the restricted user; Burp flagged a GraphQL logging request that leaked the licenseKey to the restricted user by accident (a stray endpoint). A good technique: put a known secret in a response filter and browse as a lower-priv user to catch accidental disclosure.

## Fix
New Relic made smuggling licenseKey return null for non-admins (proper field-level authz) and removed the stray logging endpoint that disclosed it.

## Generalizable lesson
GraphQL authorization must be enforced per field/resolver, not just per endpoint or per top-level query. The flexibility to request arbitrary fields in one query means any field whose resolver omits an authz check is reachable by anyone who can reach the parent object. Always diff admin vs low-priv queries and try adding sensitive fields (licenseKey, token, email, role, secret) to objects you can already reach.
