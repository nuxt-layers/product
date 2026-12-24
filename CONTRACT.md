# Product — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/product/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Subscription consumption facet v1

Scope: product-query. Normative source: [Product conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/product/capability-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionProductFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Selection { item:Ref; selections:Readonly<Record<string,string>>; quantity:Decimal; unit:string; purpose:string }
export interface ValidatedSelection { usable:boolean; reasons:readonly string[]; pinned:Ref|null; configurationKey:string|null; unit:string; increment:Decimal; tracking:string|null; holds:readonly string[] }
export interface Service {
 validateSelection(ctx:Context,input:{selections:readonly Selection[]}):Promise<Result<readonly ValidatedSelection[]>>
 evaluateConfiguration(ctx:Context,input:{item:Ref;selections:Readonly<Record<string,string>>}):Promise<Result<{allowed:Readonly<Record<string,readonly string[]>>;errors:readonly string[];configurationKey:string|null}>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

At most 200 selections; results in input order. Requires items:view except authorised public catalogue facts; never disclose restricted descriptors or holds to public callers. Pin exact product revision/configuration and permitted unit; unusable or unknown selection cannot be sold. No price, agreement or entitlement inference.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.



## Pricing catalogue reference validation — product-query v1 (additive target)

This is a server-only projection of the approved Product getItem/getRevision and validateSelection operations; no separate route, permission or product price authority. Preserve SubscriptionProductFacetV1 unchanged. Pricing only needs a current item/variant/unit reference, its allowed increment and usable status; it does not buy stock or configure Product. Use items:view or an actually public projection, and independently verify authority, precise item/variant, tenant, owner group, purpose and current Product revision. The receiving projection of this approved surface is:

```ts
export namespace ProductPricingFacetV1 {
 type Scope = {installationId:string;tenantId:string;ownerGroupId:string}
type Ref = {owner:string;type:string;id:string;scope:Scope;revision?:string}
type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:string}
type Result<T> = {status:'verified';value:T;revision:string;observedAt:string;validUntil:string}|{status:'refused'|'unknown'|'unavailable';code:string}
 export type Offer = {ownerKind:string;id:string;offerKey?:string;revision?:string}
 export interface Service {
  validateOffer(c:Context,input:{offer:Offer;unit:string;quantity?:string}):Promise<Result<{
   offer:Offer; unit:string; increment:string; valid:boolean; reasons:readonly string[]
  }>>
 }
}
```

Resolve the actual Product-owned item or variant and requested published revision with getItem/getRevision; do not treat the seller offerKey as a Product identifier (retain it only as caller correlation). A unit must be a declared item unit with exact positive increment; a requested quantity is validated using validateSelection, never rounded or silently converted. Omit quantity for reference-only administration: validate the unit descriptor from Product's published definition without inventing a quantity or configured options; if a selectable variant needs more information, return a verified negative. A currently usable result includes the pinned Product revision in offer.revision, exact input unit and increment. A verified negative is not unavailable; on missing, private, stale, mismatched, retired, held, invalid or unverified reference do not establish a usable fact. Never disclose another tenant's item or internal product rules. Existing Pricing records and accepted terms are not rewritten by Product. Product does not call Pricing and no circular runtime dependency is introduced. Independent substitutes reproduce positive, negative, expired, cross-scope and outage results; production acceptance remains separate.
