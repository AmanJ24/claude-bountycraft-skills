# Schema discovery: introspection, defenses, and recovery without it

The schema is the map: every query, mutation, type, field, argument, and (often) description. Get it first.

## Introspection
Probe: `{"query":"{__schema{queryType{name}}}"}`. If it returns query names, introspection is on.
Full query (returns all queries/mutations/subscriptions/types/fragments):
```
query IntrospectionQuery { __schema { queryType{name} mutationType{name} subscriptionType{name}
  types{...FullType} directives{name description args{...InputValue} onOperation onFragment onField} } }
fragment FullType on __Type { kind name description fields(includeDeprecated:true){name description
  args{...InputValue} type{...TypeRef} isDeprecated deprecationReason} inputFields{...InputValue}
  interfaces{...TypeRef} enumValues(includeDeprecated:true){name description isDeprecated
  deprecationReason} possibleTypes{...TypeRef} }
fragment InputValue on __InputValue { name description type{...TypeRef} defaultValue }
fragment TypeRef on __Type { kind name ofType{kind name ofType{kind name ofType{kind name}}} }
```
If it fails, remove the `onOperation`/`onFragment`/`onField` directives (many engines reject them).
Visualize with GraphQL Voyager, the nathanrandal visualizer, or InQL (which also generates query
templates and can save queries to Burp's site map).

## Bypassing introspection defenses
Developers often "disable" introspection with a regex that blocks the literal `__schema{`. GraphQL ignores
insignificant whitespace, so insert a space, newline, comma, or tab AFTER `__schema`:
```
{"query":"query{__schema\n{queryType{name}}}"}
```
Also try a different transport: the defense may only apply to POST, so send the probe as GET
(`/graphql?query=query%7B__schema%0A%7BqueryType%7Bname%7D%7D%7D`) or as `x-www-form-urlencoded`. InQL
v6.1+ can do error-based schema reconstruction + engine fingerprinting.

## Recovering the schema when introspection is truly off
- **Apollo field suggestions** (enabled by default pre-Apollo-Server-v4, controlled later by
  `hideSchemaDetailsFromClientErrors`): a near-miss field name triggers "Did you mean 'X'?" errors that
  leak valid field names. `Clairvoyance` automates full/partial schema recovery from suggestions.
- **Error oracles**: malformed or type-mismatched queries produce errors that reveal type/field/argument
  names and expected types; iterate to rebuild the schema.
- **Passive capture**: observe the app's own queries in traffic; they reveal real query/mutation names and
  shapes to extend.
- **Source / JS review**: client bundles often embed query strings and type names.
- **graphql-cop / graphw00f**: audit and fingerprint.

## Why this matters
Once you have the schema you can see fields and operations the UI never calls, which is where the access-
control bugs live (private fields, admin mutations, hidden objects). Even a partial recovery (a single
sensitive type/field) is often enough to drive the exploit.
