# Product public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/product` |
| Capability | `Product`, domain capability; owns what an item is |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

Product is the authority for catalogues, item identities, specifications, variants, units, identifiers, engineering bills of materials, bundle and kit definitions, claims, holds, proposals and their revision history. It does not own stock, prices, offers, orders, files, identity, access decisions or legal verdicts.

This document is the whole consumer interface. It states what a host supplies, what Product guarantees and what a consumer receives, in enough detail to implement, consume or substitute Product without its source.

Contents: [Install](#1-install) · [Settings](#2-settings) · [Host passes](#3-host-passes) · [Functions](#4-client-and-server-functions) · [Permissions](#5-permissions) · [Screens](#6-screens) · [Headless surface](#7-headless-surface) · [You will hit this](#8-you-will-hit-this) · [Substitutes, compatibility and acceptance](#9-substitutes-compatibility-and-acceptance)

## 1. Install

Add the package, list its layer once and compose it once on the server.

```json
"@nuxt-layers/product": "github:nuxt-layers/product#master"
```

| Import | Gives | Runs |
|---|---|---|
| `@nuxt-layers/product` | `composeProduct`, `provideProduct`, `migrateProduct`, all types, `PRODUCT_PERMISSIONS`, `PRODUCT_ERROR_CATALOGUE`, `PRODUCT_UNITS` | Server |
| `@nuxt-layers/product/contracts` | Every serialisable type and a strict runtime schema named `<Type>Schema` | Anywhere |
| `@nuxt-layers/product/client` | `createProductClient`, the typed HTTP client | Anywhere |
| `@nuxt-layers/product/adapters` | Adapters from each published provider contract to the ports in §3, and `subscriptionProductFacet`, `pricingProductFacet` | Server |
| `@nuxt-layers/product/testing` | `createProductSubstitute` (§9.1). Refused outside test configuration | Test |
| `#components`, `useProduct()` | Components and the client composable of the Nuxt layer (§6) | Nuxt |

Nothing else is public. The core is TypeScript with no framework dependency; only the layer needs Nuxt. There are no package installation scripts.

| Mode | Needs |
|---|---|
| Headless service | PostgreSQL 18, qualified time and the required ports in §3 |
| HTTP API and public reads | Headless, plus `resolveCaller` |
| Event delivery | Headless, plus `events` (Message Queue); without it events stay in the outbox |
| Unattended due work | Headless, plus Scheduler or a host scheduler calling `tasks` |
| Presentation | HTTP, plus UI and Theme Manager |

### 1.1 Compose in a Nuxt host

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/product'],
  product: { presentation: true, basePath: '/products' }   // presentation: false for headless
})
```

```ts
// server/plugins/product.ts
import { composeProduct, provideProduct } from '@nuxt-layers/product'
import { bindProviders } from '@nuxt-layers/product/adapters'

export default defineNitroPlugin(async (nitro) => {
  const runtime = composeProduct({
    installationId: useRuntimeConfig().installationId,
    database: { pool: usePool('product'), runtimeRole: 'product_runtime' },
    ...bindProviders(useArtefactProviders())     // the host's already composed providers
  })
  await runtime.initialise()
  provideProduct(nitro, runtime)                 // serves /api/product/v1
  nitro.hooks.hook('close', () => runtime.shutdown())
})
```

`usePool` and `useArtefactProviders` are the host's own functions for resources it already holds. Before first start and each upgrade, deployment runs `migrateProduct({ pool, runtimeRole })` with the migration role; it is idempotent, and `initialise` only verifies the schema version and never alters it. All host wiring for Product fits within 50 lines; the host writes no store, relay, fake or domain adapter.

### 1.2 Compose without Nuxt

```ts
import { composeProduct } from '@nuxt-layers/product'
import { bindProviders } from '@nuxt-layers/product/adapters'

const runtime = composeProduct({ installationId, database, ...bindProviders(providers) })
await runtime.initialise()
const made = runtime.contextFor(caller, { ownerGroupId, purpose: 'catalogue-editing' })  // caller: §3.2
if (made.ok) await runtime.service.listCatalogues(made.value, {})
```

### 1.3 Consume over HTTP or in the browser

```ts
import { createProductClient } from '@nuxt-layers/product/client'

const product = createProductClient({ baseUrl: '/api/product/v1', fetch: globalThis.fetch })
const answer = await product.validateSelection({ selections: [
  { item: { itemId }, selections: {}, quantity: '2', unit: 'C62', purpose: 'order' }] })
if (answer.ok && answer.value[0].usable) pin(answer.value[0].pinned)   // revalidate before committing
```

The client has the HTTP-mapped operations of §4.5, under the same names, without the context argument: the server derives it.

## 2. Settings

There are no environment variables. Product declares these settings to Configuration (owner `product`, version 1) and changes are made only there. Precedence is mandatory legal and security floors, installation (Configuration `platform`), tenant, then owning group or catalogue; a narrower scope only tightens. Catalogue and source settings use Configuration resource contexts `{ owner: 'product', type: 'catalogue' | 'source-binding', id }` with group fallback. A missing or invalid setting disables its feature and never loosens a limit. No setting holds a secret.

| Setting key | Type, default | Constraints and scope | Effect |
|---|---|---|---|
| `product.approval-independent` | boolean, no declared default | Tenant may require it everywhere | When absent: `false` for a personal catalogue, otherwise `true`. An approver who edited or submitted the draft is refused `separation-required` |
| `product.approval-procedure-ref` | reference, none | Group, catalogue | Approval also needs a completed Workflow outcome |
| `product.publication-public-allowed` | boolean, `false` | Platform, tenant | Public reads also need the catalogue's `publicEnabled` |
| `product.sharing-cross-tenant-allowed` | boolean, `false` | Platform | Allows shares to another tenant |
| `product.sharing-installation-allowed` | boolean, `false` | Platform | Allows installation publication |
| `product.catalogue-maximum-per-group` | integer, 20 | 1–100; platform, tenant | Catalogue creation limit |
| `product.catalogue-maximum-items` | integer, 100000 | 1–1000000; platform, tenant | Item creation limit |
| `product.catalogue-required-locales` | BCP 47 list, empty | ≤20; catalogue | Approval needs an approved translation for each |
| `product.identifiers-sku-prefix` | text, empty | ≤20 of `A-Z a-z 0-9 . _ -`; catalogue | Enables allocation of `prefix` + next number |
| `product.import-maximum-rows` | integer, 10000 | 100–100000; platform | Rows per import run |
| `product.sources-maximum-staleness-seconds` | integer, 86400 | 60–2592000; source binding | A source not confirmed for longer is shown `stale` |
| `product.sources-auto-approve` | boolean, `false` | Authoritative source binding only | A valid delivery becomes effective without approval |
| `product.public-maximum-age-seconds` | integer, 60 | 0–300; catalogue | `Cache-Control` of public reads |
| `product.retention-retired-days` | integer, 3653 | 365–36525; tenant | Retention after retirement; qualified rules confirm before production |
| `product.retention-working-days` | integer, 365 | 30–2192; tenant | Rejected proposals, quarantined deliveries, discarded-draft evidence |
| `product.evidence-maximum-backlog` | integer, 10000 | 100–1000000; platform | At the limit further audited changes are refused |

Fixed limits, not configurable:

| Limit | Value |
|---|---|
| Name; short description; long description | 200; 1,000; 20,000 characters |
| Revision content; attributes per revision | 1 MiB; 200 |
| Category depth; secondary categories per item | 10; 10 |
| Variant axes; variants per family | 8; 2,000 |
| Identifiers; aliases per item | 50; 100 |
| Structure depth; direct lines; expanded nodes; substitutes per line | 20; 2,000; 50,000; 20 |
| Page size (default 50); batch entries | 200; 200 |
| Import file; export and staging lifetime | 10 MiB; 24 hours |
| Idempotency receipts | At least 7 days, and as long as their job |

A request over a limit is refused whole with `product.limit-exceeded`. Results are never silently truncated.

## 3. Host passes

`composeProduct(bindings, options?)` takes one object. Product owns these port shapes: they state what Product consumes, not what a provider exports. `bindProviders` maps each published provider contract to them (§3.3). A port call that throws, times out, is aborted or returns a malformed answer is `unavailable`, never permission.

| Binding | Required | Provider | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `register` | Yes | The providers in §3.3 that hold definitions | Not ready: `declarations-unregistered` |
| `verifyServiceRef` | For facets | Authorisation, IAM Integration | Both facets answer `refused` |
| `database` | Yes | Application PostgreSQL 18 | Not ready; every operation refuses `storage-unavailable`. No substitute storage |
| `resolveCaller` | HTTP and screens | IAM Integration (Authentication) | Protected HTTP refuses `unauthenticated`; public reads continue |
| `decide`, `accessScope` | Yes | Authorisation | Protected operations refuse `dependency-unavailable`; public reads continue |
| `standing` | Yes | Identity | Changes and new disclosure needing standing refuse |
| `clock` | Yes | Clock, with host time-quality evidence | Writes and as-of-now answers refuse `clock-unavailable`; pinned revision reads continue marked `time-unqualified`; public reads stop |
| `uuid` | Yes | UUID Generator | New records refuse |
| `digests` | Yes | Cryptographic (`sha256-v1`) | New records, approvals and configuration keys refuse |
| `configuration` | Yes | Configuration | Affected features not ready |
| `audit` | Yes | Audit | §4.9 |
| `media` | No | Media | HTTPS links only; stored file references show as unavailable |
| `workflow` | No | Workflow | Approvals that need a procedure are held |
| `integrations` | No | Integrations | Local catalogue continues; deliveries and publications wait |
| `events` | No | Message Queue | Outbox retained; consumers use `changedSince` |
| `scheduler` | No | Scheduler | The host runs `tasks`; effectiveness stays correct |
| `metadata` | No | Metadata | Local categories and attributes continue; new term assignments refuse `mode-unavailable` |
| `localisation` | No | Localisation | Editors enter translations |
| `constraints` | When rules apply | Legal Compliance, Privacy | Affected publication, disclosure or disposal is held |
| `render` | No | Export | No datasheets; JSON, CSV and screens remain |
| `notices` | No | Notifications | Queues show the work |
| `cache` | No | Caching | Reads go to the database |
| `diagnostics`, `signals` | No | Logging, Observability | Product continues |

Error Normalisation and UUID validation are imported libraries, not bindings.

### 3.1 Options

```ts
export interface ProductOptions {
  apiBasePath?: string              // default '/api/product/v1'
  maintenance?: boolean             // true stops writes; reads continue
}
export interface ProductRuntime {
  initialise(): Promise<Readiness>                  // schema, migrations, providers, unit register, settings
  getReadiness(): Readiness
  shutdown(): Promise<void>                         // stop intake, checkpoint jobs, release connections
  contextFor(caller: Caller | null, input: ContextInput): { ok: true; value: Context } | { ok: false; error: ProductError }
  service: ProductService                           // §4.4
  handleHttp(request: Request): Promise<Response>   // used by the layer
  tasks: readonly { name: 'product.run-due-work' | 'product.relay-outbox'; every: number; run(workload: Caller): Promise<void> }[]
  facets: { subscription: SubscriptionProductFacetV1.Service; pricing: ProductPricingFacetV1.Service }
  sources: ProductSources                           // §4.10
  declarations: ProductDeclarations                 // permissions, settings, audit, diagnostics, errors, schedules, help, messages
}
export interface Readiness {
  ready: boolean                                    // dependencies ready, not "catalogue populated"
  modes: Readonly<Record<'commands' | 'reads' | 'public-reads' | 'jobs' | 'events' | 'sources' | 'media' | 'workflow' | 'presentation',
    'ready' | 'degraded' | 'unavailable' | 'not-composed'>>
  reasons: readonly string[]                        // safe codes only
}
```

### 3.2 Port shapes

```ts
export type Id = string            // canonical lower-case UUID
export type Instant = string       // UTC, 'YYYY-MM-DDTHH:mm:ss.sssZ'
export interface PortCall { correlationId: string; deadline: Instant; signal?: AbortSignal }
export type PortResult<T> = { state: 'ok'; value: T } | { state: 'denied' | 'unavailable' | 'unknown'; reference?: string }
export type Call<T> = Promise<PortResult<T>>
export interface SourceRef { owner: string; type: string; id: string; revision?: string }   // grants nothing

export interface Caller {          // the IAM Integration caller, as resolved on the server
  installationId: string; tenantId: string; subjectId: string | null
  kind: 'anonymous' | 'person' | 'guest' | 'service'
  actingGroupId?: string; delegation?: SourceRef; service?: SourceRef; purpose: string
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean; authenticatedAt?: Instant
    phishingResistantAt?: Instant; expiresAt?: Instant }
  correlationId?: string
}
export interface AccessResource { tenantId: string; ownerGroupId: string
  type: string                     // the resource part of the permission, e.g. 'product.items'
  id: string; purpose: string }    // id is the catalogue, or the group where no catalogue exists yet

export interface ProductBindings {
  installationId: string
  database: { pool: PgPool; runtimeRole: string }        // `pg`-compatible; schema `product`
  register(c: PortCall, declarations: ProductDeclarations): Call<void>   // idempotent; called by initialise
  verifyServiceRef?: (c: PortCall, i: { actor: SourceRef; authority: SourceRef; scope: Scope }) => Call<{ caller: Caller }>
  resolveCaller?: (event: unknown) => Promise<Caller | null>
  decide: (caller: Caller, action: ProductPermission, resource: AccessResource) =>
    Promise<{ allowed: boolean; reason?: string; decisionRef?: SourceRef; validUntil?: Instant; stepUp?: boolean }>
  accessScope(c: PortCall, i: { caller: Caller; action: ProductPermission }):
    Call<{ catalogueIds: readonly Id[] | 'all-in-group'; validUntil: Instant }>
  standing(c: PortCall, i: { tenantId: string; groupId?: string }):
    Call<{ status: 'active' | 'suspended' | 'closed'; personal: boolean; revision: string }>
  clock: { now(): Instant
    assurance(c: PortCall): Call<{ instant: Instant; quality: 'qualified' | 'degraded' | 'unknown'; validUntil: Instant }> }
  uuid: { generateUuid(version?: 4 | 7): UuidResult }     // UUID Generator's published operation and result
  digests: { sha256(bytes: Uint8Array): Promise<PortResult<string>> }   // 64 lower-case hex characters
  configuration: {
    effective(c: PortCall, i: { scope: Scope; resource?: { type: 'catalogue' | 'source-binding'; id: Id }
      keys: readonly string[] }): Call<{ values: Readonly<Record<string, unknown>>; revision: string; validUntil: Instant }> }
  audit: {
    submit(c: PortCall, fact: ProductAuditFact): Call<{ status: 'accepted' | 'pending' | 'rejected' | 'uncertain'; receiptRef?: string; fingerprint?: string }>
    reconcile(c: PortCall, fact: ProductAuditFact, fingerprint?: string): Call<{ status: 'accepted' | 'pending' | 'rejected' | 'uncertain'; receiptRef?: string }> }
  media?: {
    reserve(c: PortCall, i: { assetId: Id; revisionId?: Id; referenceId: string; audience: 'private' | 'group' | 'public'; operationKey: string }): Call<{ reservationId: Id; expiresAt: Instant }>
    confirm(c: PortCall, i: { reservationId: Id; sourceVersion: string; operationKey: string }): Call<{ state: 'confirmed' }>
    release(c: PortCall, i: { reservationId: Id; operationKey: string }): Call<{ state: 'released' }>
    resolve(c: PortCall, i: { references: readonly { assetId: Id; revisionId?: Id; audience: 'private' | 'group' | 'public' }[] }):
      Call<readonly ({ available: true; url: string; mime: string; width?: number; height?: number; validUntil: Instant } | { available: false })[]> }
  workflow?: {
    request(c: PortCall, i: ProcedureBinding): Call<{ case: SourceRef }>
    outcome(c: PortCall, i: { case: SourceRef; binding: ProcedureBinding }): Call<{ state: 'pending' | 'refused' | 'completed' | 'unknown'; evidence?: SourceRef; validUntil?: Instant }> }
  integrations?: {
    submit(c: PortCall, i: { connection: SourceRef; operation: 'product.publish'; operationKey: string; input: unknown }): Call<ExternalOutcome>
    readBack(c: PortCall, i: { connection: SourceRef; operationKey: string }): Call<ExternalOutcome> }
  events?: {       // Product supplies Message Queue's source-claim callbacks through the adapter
    handoff(c: PortCall, event: ProductEvent): Call<{ outcome: 'accepted' | 'duplicate' | 'refused' | 'unknown'; custodyId?: string }>
    reconcile(c: PortCall, eventId: Id): Call<{ outcome: 'accepted' | 'duplicate' | 'refused' | 'unknown'; custodyId?: string }> }
  scheduler?: { register(c: PortCall, tasks: ProductRuntime['tasks']): Call<void> }
  metadata?: { validate(c: PortCall, i: { terms: readonly TermRef[]; purpose: string }): Call<{ valid: boolean; reasons: readonly string[] }> }
  localisation?: { request(c: PortCall, i: { source: SourceRef; targetLocale: string; operationKey: string }): Call<{ requestRef: SourceRef }> }
  constraints?: { check(c: PortCall, i: { scope: Scope; action: 'publish' | 'disclose' | 'retain' | 'dispose'; subject: SourceRef }):
    Call<{ outcome: 'allow' | 'refuse' | 'held' | 'unknown'; rules: readonly SourceRef[] }> }
  render?: { datasheet(c: PortCall, i: { format: 'pdf' | 'docx'; content: unknown; locale: string }): Call<{ mediaType: string; bytes: Uint8Array }> }
  notices?: { request(c: PortCall, n: { eventId: Id; type: ProductEventType; scope: Scope; subject: SourceRef }): Call<{ accepted: boolean }> }
  cache?: { read(key: string): Promise<unknown>; write(key: string, value: unknown, ttlSeconds: number, tags: readonly string[]): Promise<void>; invalidate(tags: readonly string[]): Promise<void> }
  diagnostics?: { submit(record: ProductDiagnostic): void }      // never awaited by business work
  signals?: { record(name: string, value: number, labels: Readonly<Record<string, string>>): void }
}
export interface ProcedureBinding { operationRef: SourceRef; operationKey: string; revision: string
  digest: string; requirement: SourceRef; participants: readonly SourceRef[] }
export interface ExternalOutcome { disposition: 'verified' | 'refused' | 'pending' | 'unknown'; reference?: string; observedAt: Instant }
```

```ts
export declare function migrateProduct(database: { pool: PgPool; runtimeRole: string }): Promise<{ schemaVersion: number }>
export declare function bindProviders(providers: ProviderSet): Omit<ProductBindings, 'installationId' | 'database'>
export interface ProviderSet {   // each value is that provider's composed public service, as it publishes it
  iamIntegration: unknown; authorisation: unknown; identity: unknown; clock: unknown
  timeAssurance: ProductBindings['clock']['assurance']              // host's qualified UTC evidence
  uuidGenerator: unknown; cryptographic: unknown; configuration: unknown; audit: unknown
  media?: unknown; workflow?: unknown; integrations?: unknown; messageQueue?: unknown; scheduler?: unknown
  metadata?: unknown; localisation?: unknown; legalCompliance?: unknown; privacy?: unknown; export?: unknown
  notifications?: unknown; caching?: unknown; logging?: unknown; observability?: unknown
}
```

`bindProviders` checks each value against the provider's published types (written `unknown` here so that optional providers are not package dependencies) and refuses composition when a required one is missing or incompatible. A host may instead supply any port itself. `PgPool` is the `pg` pool type; `UuidResult` is UUID Generator's published type. `ErrorName`, `ProductPermission`, `ProductDiagnostic` and `ProductDeclarations` are defined in §4.1. Inbound source deliveries do not use a port: the bound service identity calls `submitDelivery`.

### 3.3 Provider bindings

`Product` is the consumer in every row. Each provider owns the information it returns; Product stores only the reference and revision it relied on. Contract versions are those declared in [capability.json](capability.json): the latest published contract of each provider, which for Authentication and Identity is their version 2 target.

| Port | Published provider operation | Mapping and qualification |
|---|---|---|
| `resolveCaller` | IAM Integration `resolveCaller` (`caller-resolution`), built on Authentication's assertion | Used unchanged. `null` is a positively unauthenticated visitor; a provider failure is not anonymity |
| `decide` | Authorisation `requireAuthorisation` / `authorise` | Permission names are Authorisation `resource:action` names (§5). `step-up` sets `stepUp`; `deny` and `unavailable` are never allowed |
| `accessScope` | Authorisation `listAuthorisationVisibleGroups` (`access-scope-query`) | Applied before records are selected, counted or paged |
| `standing` | Identity `getIdentityDirectoryQuery` `group` and `tenant`, `consistency: 'strong'`; `personal` when `personalOf` is set. Actor standing uses the standing query | A suspended or closed tenant or group stops writes, new shares and public reads |
| `clock` | Clock `now()`, plus host evidence from the infrastructure UTC assurance | A reading alone is not assurance; `quality` other than `qualified` refuses time-dependent work |
| `uuid` | UUID Generator `generateUuid(7)` | Accept only a successful result of the requested version; otherwise refuse the allocation and never fabricate an identifier |
| `digests` | Cryptographic digest, profile `sha256-v1` | Over RFC 8785 canonical JSON; lower-case hexadecimal |
| `configuration` | Configuration `resolveScopeEffective` (`atomicRequired: true`) and resource contexts | Settings are declared with `defineConfigurationSetting` from `declarations.settings`; `platform` is the installation |
| `audit` | Audit `submit`, `reconcileReceipt` | `type` is `product.<name>`, `version` 1, `sourceEventId` stable across retries |
| `media` | Media `reserveUse`, `confirmUse`, `releaseUse`, `resolveAssets` | `sourceOwner: 'product'`. Product also supplies Media's `MediaReferenceSource` (§4.10) |
| `workflow` | Workflow `requestApproval`, `getOutcome` | Only an approved, current outcome bound to the same digest is `completed` |
| `integrations` | Integrations `submitProviderOperation`, `getAttempt`, `reconcileAttempt` | An unknown outcome is read back before any repeat. Connections and secrets stay with Integrations |
| `events` | Message Queue `ProducerTransport.handoff`, `reconcileCustody` | `producer: 'product'`, the event as payload; custody is not consumer receipt |
| `scheduler` | Scheduler `registerSchedule` with source-bound handlers | Handlers `product.run-due-work` and `product.relay-outbox` |
| `metadata` | Metadata `validateSelection` | Terms stay with Metadata; Product stores the reference and scheme version |
| `localisation` | Localisation `requestTranslation` | Product also supplies Localisation's `SourceOwnerPort` (§4.10) |
| `constraints` | Legal Compliance `holds`, `qualify`; Privacy disclosure and retention | A current hold refuses disposal; `restricted` is `refuse`; anything unclear is `unknown` |
| `render` | Export `renderDocument` | The content is a Rich Text tree of public or authorised fields |
| `notices` | Notifications `submitNotice` | `idempotencyKey` is the event ID; acceptance is custody, not delivery |
| `cache` | Caching cache read, write and invalidation | Only immutable revision content and public projections; never access decisions |
| `diagnostics`, `signals` | Logging `submit`; Observability signal intake | §4.9 |

Providers that are not yet implemented are consumed through their published target contracts and substitutes. A published target is not proof of an operational dependency. Where a provider publishes an operation only within a facet written for another consumer, Product uses the same operation name and shape; the provider admits Product as a caller.

#### 3.3.1 UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

Identity, sessions, roles, grants and tenancy are never decided by Product, and no provider above calls Product through a port that Product depends on, so there is no runtime cycle.

## 4. Client and server functions

### 4.1 Common types

```ts
export interface Scope { installationId: string; tenantId: string; ownerGroupId: string }
export interface ContextInput { tenantId?: string; ownerGroupId?: string; purpose?: string; correlationId?: string; deadline?: Instant }
export interface Context { readonly scope: Scope; readonly public: boolean; readonly purpose: string
  readonly correlationId: string; readonly deadline: Instant }

export type Decimal = string       // §4.3
export type Locale = string        // BCP 47
export type Code = string          // ^[a-z][a-z0-9-]{0,63}$
export type RecordRevision = string // opaque optimistic-concurrency token of one record; not a content revision

export type ErrorName =
  | 'invalid-request' | 'invalid-identifier' | 'invalid-unit' | 'invalid-quantity' | 'invalid-configuration'
  | 'invalid-structure' | 'structure-cycle' | 'attribute-invalid' | 'import-invalid' | 'limit-exceeded'
  | 'unauthenticated' | 'assurance-required' | 'forbidden' | 'scope-invalid' | 'not-found' | 'stale-revision'
  | 'idempotency-conflict' | 'invalid-transition' | 'separation-required' | 'duplicate-identifier'
  | 'duplicate-candidate' | 'component-unavailable' | 'incompatible-merge' | 'authority-external'
  | 'authority-superseded' | 'no-effective-revision' | 'item-retired' | 'item-held' | 'link-broken'
  | 'share-ended' | 'throttled' | 'dependency-unavailable' | 'clock-unavailable' | 'storage-unavailable'
  | 'audit-required' | 'mode-unavailable' | 'source-unavailable' | 'outcome-unknown' | 'integrity-failed'
  | 'internal-error'
export type ErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal'
export type ProductPermission = `product.${
  | 'catalogues:view' | 'catalogues:manage' | 'items:view' | 'items:edit' | 'items:approve' | 'items:retire'
  | 'engineering:view' | 'engineering:edit' | 'engineering:approve' | 'identifiers:manage'
  | 'translations:edit' | 'translations:approve' | 'claims:record' | 'claims:verify' | 'holds:manage'
  | 'matching:resolve' | 'sharing:manage' | 'links:manage' | 'proposals:submit' | 'proposals:decide'
  | 'exchange:import' | 'exchange:export' | 'sources:manage' | 'operations:view' | 'operations:manage'
  | 'records:dispose' | 'reports:view'}`
export interface ProductDiagnostic { code: `product.${string}`; severity: 'info' | 'warning' | 'error'; at: Instant; operation: string
  outcome: string; errorCode?: ErrorName; durationMs?: number; count?: number; scopeRef?: string; correlationId: string }
export interface ProductDeclarations {          // plain data for each provider's registration operation
  permissions: readonly { name: ProductPermission; description: string; risk: 'low' | 'medium' | 'high' | 'critical'
    effect: 'view' | 'change'; scopes: readonly ['tenant']; publicEligible: false; guestEligible: false
    assurance?: { level: 'aal2'; phishingResistant: boolean; maximumAgeSeconds?: number } }[]
  settings: readonly { key: string; owner: 'product'; version: 1; default?: unknown
    scopes: readonly ('platform' | 'tenant' | 'group' | 'resource')[]; risk: 'low' | 'medium' | 'high' | 'critical' }[]   // with its Zod value schema
  auditTypes: readonly { type: `product.${string}`; version: 1; risk: 'low' | 'medium' | 'high' | 'critical'; captureTier: 'standard' | 'controlled' | 'critical' }[]
  diagnosticCodes: readonly `product.${string}`[]
  errorCatalogue: typeof PRODUCT_ERROR_CATALOGUE
  schedules: readonly { name: 'product.run-due-work' | 'product.relay-outbox'; everySeconds: number }[]   // 60 and 5
  helpTopics: readonly string[]; messageNamespace: 'product'
}

export interface Command { idempotencyKey: string }                 // 1–128 of A-Z a-z 0-9 . _ : -
export interface Change extends Command { expectedRevision: RecordRevision }

export interface ProductError {    // Error Normalisation schema 1 projection
  schemaVersion: 1; source: 'product'; code: `product.${ErrorName}`; category: ErrorCategory
  messageKey: `product.error.${ErrorName}`; retry: 'no' | 'conditional' | 'unknown'
  field?: string; row?: number; correlationId: string
  currentRevision?: RecordRevision                    // stale-revision, to a permitted caller only
  conflictsWith?: Id                                  // duplicates, only if the caller may view it
}

export type ReadResult<T> =
  | { ok: true; value: T; revision: string; asOf: Instant; completeness: 'complete' | 'partial'
      reasons: readonly CompletenessReason[]; source: 'own' | 'linked' | 'external' }
  | { ok: false; completeness: 'unavailable'; error: ProductError }
export type CompletenessReason = 'restricted' | 'time-unqualified' | 'provider-unavailable' | 'unresolved'

export type CommandResult<T> =
  | { outcome: 'committed'; operationId: Id; value: T; revision: RecordRevision; recordedAt: Instant }
  | { outcome: 'not-committed'; operationId: Id; error: ProductError; recordedAt: Instant }
  | { outcome: 'pending' | 'unknown'; operationId: Id; error?: ProductError; recordedAt: Instant }

export interface PageInput { limit?: number; cursor?: string }      // 1–200, default 50
export interface Page<T> { items: readonly T[]; next: string | null }
export type Sort = { by: 'name' | 'sku' | 'updated' | 'effective'; direction: 'asc' | 'desc' }  // then by identifier
```

**Trusted context.** `contextFor` is the only way to make a `Context`; the service keeps the association and refuses any other object, including a copy, with `scope-invalid`. For a signed-in or service caller the tenant is the caller's and `ownerGroupId` defaults to `actingGroupId`; a missing or unverifiable scope is refused and never defaulted. For `caller: null` or `anonymous`, `tenantId` and `ownerGroupId` select whose public catalogues are read, and the context is `public`. `deadline` defaults to now plus 5 seconds. Guests are public callers. Request content never supplies identity, assurance or authority.

**Results.** `not-committed` and `ok: false` mean no effect and no verified value. `pending` is durably accepted; `unknown` means an effect may exist. For both, call `getOperation`, or repeat the same call with the same key. Never use a new key to retry. A deadline, abort or lost connection does not imply rollback. No operation throws for an expected failure.

**Commands.** A key is bound to scope, actor, operation and canonical input. The same key and input returns the original result after a current access check; different input returns `idempotency-conflict`. The record, receipt, audit assertion and outbox entry commit together or not at all. A stale `expectedRevision` returns `stale-revision`. Bulk operations report each entry and are not atomic across entries.

**Cursors** are opaque, bound to caller, scope, filters, sort and access, and expire after 15 minutes; an invalid or expired cursor is `invalid-request`.

### 4.2 Records

Every record carries `id`, `scope`, `catalogueId` (except catalogues and transfers), `revision`, `createdAt`, `updatedAt` and change provenance (`createdBy`, `updatedBy`: opaque subject references). Text is plain text. Unknown fields are refused. `Stored` denotes those common fields.

```ts
export interface Stored { id: Id; scope: Scope; revision: RecordRevision; createdAt: Instant; updatedAt: Instant; createdBy: string; updatedBy: string }
export interface InCatalogue extends Stored { catalogueId: Id }

export interface CatalogueHeader { code: Code; name: string; description?: string; defaultLocale: Locale; publicEnabled: boolean }
export interface Catalogue extends Stored, CatalogueHeader { state: 'active' | 'frozen' | 'archived'; personal: boolean }
export interface Transfer extends Stored { catalogueId: Id; targetGroupId: string; expiresAt: Instant
  state: 'offered' | 'accepted' | 'declined' | 'cancelled' | 'expired' }

export interface Category extends InCatalogue { code: Code; name: string; parentId: Id | null; state: 'active' | 'retired' }
export type AttributeType = 'text' | 'boolean' | 'integer' | 'decimal' | 'quantity' | 'date' | 'choice' | 'multi-choice' | 'item-reference'
export type Classification = 'public' | 'internal' | 'engineering'
export interface AttributeDefinition extends InCatalogue { code: Code; name: string; type: AttributeType
  dimension?: UnitDimension; choices?: readonly { code: Code; label: string }[]; minimum?: Decimal; maximum?: Decimal
  maximumLength?: number; classification: Classification; matchKey: boolean; term?: TermRef; state: 'active' | 'retired' }
export interface ItemTemplate extends InCatalogue { code: Code; name: string; kinds: readonly ItemKind[]
  attributes: readonly { code: Code; required: boolean; default?: AttributeValue }[]; state: 'active' | 'retired' }
export interface TermRef { vocabularyId: Id; termId: Id; schemeVersion: number }

export type ItemKind = 'good' | 'material' | 'component' | 'intermediate' | 'consumable' | 'service' | 'digital'
export type ItemForm = 'single' | 'family' | 'variant'
export type ItemState = 'proposed' | 'active' | 'retired' | 'merged' | 'split' | 'disposed'
export interface Item extends InCatalogue {
  kind: ItemKind; form: ItemForm; state: ItemState
  familyId?: Id; axisValues?: Readonly<Record<Code, string>>
  categoryId?: Id; categoryIds: readonly Id[]; templateId?: Id
  replacementItemId?: Id; mergedInto?: Id; mergeId?: Id; splitInto?: readonly Id[]
  linkId?: Id                                     // present for a linked item
}

export type AttributeValue =
  | { type: 'text' | 'date' | 'choice'; value: string } | { type: 'boolean'; value: boolean }
  | { type: 'integer' | 'decimal'; value: Decimal } | { type: 'quantity'; value: Decimal; unit: string }
  | { type: 'multi-choice'; value: readonly string[] } | { type: 'item-reference'; value: Id }

export interface PackagingLevel { code: Code; contains: Decimal; of: Code | 'base'; identifier?: string
  dimensionsMm?: Dimensions; grossMassKg?: Decimal }
export interface Dimensions { length: Decimal; width: Decimal; height: Decimal }
export interface ResponsibleParty { role: 'manufacturer' | 'importer' | 'responsible-person'; name: string; contact?: string; party?: SourceRef }
export interface MediaItem { role: 'main' | 'image' | 'document' | 'safety' | 'specification'; order: number; language?: Locale
  alternativeText?: string; source: { assetId: Id; revisionId?: Id } | { url: string } }   // url: credential-free https

export interface RevisionContent {
  public?: boolean                               // marks the item public from this revision; default false
  sourceLocale: Locale; name: string; shortDescription?: string; longDescription?: string; brand?: string
  attributes: Readonly<Record<Code, AttributeValue>>
  variableFields?: readonly string[]              // family: paths a variant may override, e.g. 'attributes.colour', 'massKg'
  dimensionsMm?: Dimensions; massKg?: Decimal
  handling?: { fragile?: boolean; hazardous?: boolean; temperatureCelsius?: { minimum?: Decimal; maximum?: Decimal } }
  units: { base: string; conversions: readonly { unit: string; factor: Decimal }[]   // factor: base units in one `unit`
    minimum?: Decimal; increment: Decimal; maximum?: Decimal; wholeOnly: boolean }
  stock?: { tracking: 'none' | 'lot' | 'serial' | 'lot-and-serial'; expiryTracked: boolean; shelfLifeDays?: number }
  packaging: readonly PackagingLevel[]; responsibleParties: readonly ResponsibleParty[]; media: readonly MediaItem[]
  configuration?: ConfigurationModel              // family only
  structures?: { ebom?: Structure; virtualBundle?: Structure; prepackedKit?: Structure }
}

export interface ConfigurationModel {
  options: readonly { code: Code; label: string; type: 'choice' | 'boolean' | 'integer' | 'decimal' | 'quantity' | 'text'
    values?: readonly { code: Code; label: string }[]; minimum?: Decimal; maximum?: Decimal; step?: Decimal
    unit?: string; required: boolean; default?: string }[]
  rules: readonly ConfigurationRule[]
}
export type ConfigurationRule =
  | { id: Code; kind: 'requires' | 'excludes'; when: Condition; then: Condition; message?: string }
  | { id: Code; kind: 'allowed-combinations'; options: readonly Code[]; combinations: readonly (readonly string[])[]; message?: string }
export interface Condition { option: Code; values: readonly string[] }

export type ComponentPin = { mode: 'pinned'; revisionId: Id } | { mode: 'effective' }
export interface Structure { lines: readonly StructureLine[] }
export interface StructureLine {
  lineId: Id; position: number; itemId: Id; pin: ComponentPin     // eBOM lines are always 'pinned'
  quantity: Decimal; unit: string; optional: boolean
  effectiveFrom?: Instant; effectiveUntil?: Instant; referenceDesignators?: readonly string[]
  scrapPercent?: Decimal; appliesWhen?: readonly Condition[]      // all must hold for the selections given
  substitutes: readonly { itemId: Id; pin: ComponentPin; quantity: Decimal; unit: string; condition?: string }[]  // preference order
}

export type RevisionState = 'draft' | 'submitted' | 'approved' | 'superseded' | 'cancelled' | 'withdrawn'
export interface ContentRevision extends InCatalogue {
  itemId: Id; number: number; state: RevisionState; content: RevisionContent
  effectiveFrom?: Instant; effectiveUntil?: Instant           // half-open
  contentDigest?: string; familyRevisionId?: Id; correctsRevisionId?: Id
  approval?: { approvedBy: string; approvedAt: Instant; independent: boolean; procedure?: SourceRef }
  withdrawal?: { reason: string; at: Instant }
  reachabilityUnverified?: boolean
}
export interface Finding { path: string; code: ErrorName; severity: 'error' | 'warning' }
export interface Draft { item: Item; revision: ContentRevision; findings: readonly Finding[] }

export type IdentifierScheme = 'gtin' | 'sku' | 'mpn' | 'source' | 'internal' | `catalogue:${string}`
export interface Identifier extends InCatalogue { itemId: Id; packagingCode?: Code; scheme: IdentifierScheme; value: string
  normalisedValue: string; qualifier?: string; assignedAt: Instant; retiredAt?: Instant; alias: boolean }
export interface CatalogueScheme extends InCatalogue { code: Code; name: string; characters: 'digits' | 'alphanumeric' | 'printable'; length: number; unique: boolean }

export interface Translation extends InCatalogue { revisionId: Id; locale: Locale; name: string; shortDescription?: string
  longDescription?: string; alternativeText?: Readonly<Record<string, string>>   // keyed by media order
  state: 'draft' | 'approved' | 'withdrawn'; attribution: string }

export interface Claim extends InCatalogue { itemId: Id; revisionId?: Id
  type: 'declaration' | 'certificate' | 'test-report' | 'material-declaration' | 'hazard' | 'safety-warning'
  scheme?: string; number?: string; issuer: string; jurisdiction?: string; validFrom?: string; validTo?: string
  evidence?: SourceRef | { url: string }; provenance: string; public: boolean
  state: 'unverified' | 'verified' | 'revoked'; expired: boolean          // expired is derived
  verification?: { by: string; at: Instant; basis: string } }

export type HoldReason = 'safety' | 'recall' | 'legal' | 'quality' | 'data' | 'administrative'
export interface Hold extends InCatalogue { itemId: Id; revisionId?: Id; reason: HoldReason; explanation: string
  publicNotice?: string; authority?: string; state: 'active' | 'released'; releasedBy?: string; releasedAt?: Instant; releaseReason?: string }

export type ShareLevel = 'reference' | 'propose' | 'copy'
export interface Share extends InCatalogue {
  recipient: { tenantId: string; groupId: string } | { installation: true }
  selection: { catalogue: true } | { categoryId: Id } | { itemIds: readonly Id[] }
  level: ShareLevel; includesEngineering: boolean; expiresAt?: Instant
  state: 'offered' | 'active' | 'declined' | 'revoked' | 'expired' }
export interface LinkSnapshot { identifiers: readonly { scheme: IdentifierScheme; value: string }[]; revisionNumber: number
  name: string; kind: ItemKind; baseUnit: string }
export interface Link extends InCatalogue { shareId: Id; itemId: Id; source: { catalogueId: Id; itemId: Id; revisionId: Id }
  state: 'active' | 'update-available' | 'broken'; snapshot: LinkSnapshot; overlayRevisionId?: Id }
export interface Overlay { name?: string; description?: string; sku?: string; categoryIds?: readonly Id[]
  attributes?: Readonly<Record<Code, AttributeValue>>; media?: readonly MediaItem[] }   // internal attributes only

export interface Proposal extends InCatalogue { requestReference: string; type: 'new-item' | 'change' | 'concern'
  itemId?: Id; content?: Partial<RevisionContent> & { kind?: ItemKind }; identifiers?: readonly IdentifierInput[]; comment?: string
  state: 'submitted' | 'needs-information' | 'accepted' | 'matched' | 'rejected' | 'withdrawn'
  submitter: string; reason?: string; resultItemId?: Id }
export interface ItemDescription { kind: ItemKind; name: string; identifiers?: readonly IdentifierInput[]
  manufacturer?: string; attributes?: Readonly<Record<Code, AttributeValue>> }
export type MatchOutcome = 'confirmed' | 'ambiguous' | 'conflict' | 'none' | 'pending-review' | 'refused'
export interface MatchResult { outcome: MatchOutcome; candidates: readonly { itemId: Id; catalogueId: Id; name: string
  strength: 'exact' | 'strong' | 'possible'; conflicts: readonly string[] }[]; caseId?: Id; reason?: string }
export interface MatchCase extends InCatalogue { description: ItemDescription; result: MatchResult
  state: 'open' | 'resolved'; resolution?: 'linked' | 'distinct' | 'refused'; itemId?: Id }

export interface SourceBinding extends InCatalogue { name: string; connection: SourceRef; categoryId?: Id
  mode: 'advisory' | 'authoritative'; authorityNumber: number; state: 'active' | 'revoked'
  mapping: Readonly<Record<string, string>>        // source field → Product content path
  licence: { name: string; permittedUses: readonly ('store' | 'display' | 'publish' | 'share')[]; removeOnRevocation: boolean }
  origin: string; lastConfirmedAt?: Instant; stale: boolean }
export interface Publication extends InCatalogue { sourceId: Id; itemId: Id; revisionId: Id
  state: 'pending' | 'confirmed' | 'failed' | 'unknown' }

export interface Job extends InCatalogue { kind: 'import' | 'export' | 'expansion' | 'disposition'
  state: 'queued' | 'running' | 'succeeded' | 'partially-succeeded' | 'failed' | 'cancelled' | 'uncertain'
  progress: { done: number; total: number | null }; manifest?: JobManifest; expiresAt?: Instant }
export interface JobManifest { accepted: number; rejected: number; uncertain: number
  entries: readonly { row?: number; itemId?: Id; outcome: 'accepted' | 'rejected' | 'uncertain'; error?: ProductError }[] }
export interface OperationException extends InCatalogue { type: 'delivery-quarantined' | 'publication-unknown' | 'audit-backlog' | 'relay-delayed' | 'integrity-failed' | 'media-unconfirmed'
  subject: SourceRef; actions: readonly ('retry' | 'reconcile' | 'discard' | 'release')[]; openedAt: Instant; resolvedAt?: Instant }
export interface Health { ready: boolean; jobBacklog: number; outboxBacklog: number; oldestPendingAt: Instant | null
  quarantined: number; sources: readonly { sourceId: Id; ageSeconds: number | null; stale: boolean }[] }
```

### 4.3 Quantities, units and identifiers

**Decimal.** Canonical strings matching `^-?(0|[1-9][0-9]*)(\.[0-9]*[1-9])?$`, at most 18 significant and 9 fraction digits; no exponent, sign on zero, or binary floating point. Quantities of items are greater than zero.

**Units.** `PRODUCT_UNITS` is the read-only register, returned by `listUnits` as `{ code, dimension, factor, name, system }`, where `code` is the UN/CEFACT Recommendation 20 code and `factor` is exact units of the reference unit. A factor never changes under the same code; a release may add codes.

| Dimension (reference) | Codes and factors |
|---|---|
| count (one) | `C62` 1, `DZN` 12, `GRO` 144 |
| mass (gram) | `MGM` 0.001, `GRM` 1, `KGM` 1000, `TNE` 1000000, `ONZ` 28.349523125, `LBR` 453.59237 |
| length (millimetre) | `MMT` 1, `CMT` 10, `MTR` 1000, `KMT` 1000000, `INH` 25.4, `FOT` 304.8, `YRD` 914.4, `SMI` 1609344 |
| area (square millimetre) | `MMK` 1, `CMK` 100, `MTK` 1000000, `INK` 645.16, `FTK` 92903.04 |
| volume (millilitre) | `MLT` 1, `CLT` 10, `LTR` 1000, `MTQ` 1000000, `PTI` 568.26125, `GLI` 4546.09, `GLL` 3785.411784 |
| time (second) | `SEC` 1, `MIN` 60, `HUR` 3600, `DAY` 86400, `WEE` 604800 |
| energy (joule) | `JOU` 1, `KWH` 3600000 |
| power (watt) | `WTT` 1, `KWT` 1000 |

A catalogue adds named count units with codes `x-<code>`; each item states in `units.conversions` how many base units they contain. Conversion within a dimension uses the register; across dimensions it needs an item conversion. Temperature and other offset scales are attribute values, never quantities.

`convertQuantity` returns an exact result where one exists. Otherwise, without `rounding`, it returns `invalid-quantity`; with `rounding: { mode: 'up' | 'down' | 'half-even'; precision: 0..9 }` it rounds and sets `rounded: true`. `up` is away from zero and `down` towards zero.

**Identifiers** belong to an item or packaging level and are held outside revisions.

| Scheme | Accepted and compared as |
|---|---|
| `gtin` | 8, 12, 13 or 14 digits with a valid check digit; compared zero-padded to 14. One item or packaging level per catalogue; never reassigned |
| `sku` | 1–64 printable characters; compared after Unicode NFKC and case folding. Unique per catalogue; never reassigned |
| `mpn` | 1–70 characters with `qualifier` the manufacturer name or Party reference |
| `source` | Qualified by source binding; unique per source |
| `internal` | The item UUID; authoritative and not assignable |
| `catalogue:<code>` | As the declared `CatalogueScheme` |

Product validates and records identifiers; it issues no GS1 numbers. No item needs a GTIN.

**Matching** is deterministic, never learned, and never changes an item. A normalised name is NFKC, case-folded, punctuation replaced by spaces and collapsed. `exact`: same unique identifier and same kind. `strong`: same manufacturer and MPN, or same normalised name, kind and every `matchKey` attribute supplied by both. `possible`: same kind and normalised-name word sets sharing at least half of their union. Outcome: `confirmed` for exactly one exact candidate with no differing key attribute; `conflict` when an identifier matches but kind or a key attribute differs; `ambiguous` for several candidates or only strong or possible ones; `pending-review` when a match case already holds it; `none` when nothing visible matches; `refused` when invalid or not permitted.

### 4.4 Service

`ProductService` is the whole typed surface. Every method takes a `Context` and one input. `R<T>` is `Promise<ReadResult<T>>`; `W<T>` is `Promise<CommandResult<T>>`. Where an input is `Change & …`, `expectedRevision` is that of the named record.

```ts
type R<T> = Promise<ReadResult<T>>
type W<T> = Promise<CommandResult<T>>

export interface ProductReference { catalogueId: Id; itemId: Id; revisionId: Id
  selections?: Readonly<Record<string, string>>; configurationKey?: string; overlayRevisionId?: Id }
export type ItemSelector = { itemId: Id; revisionId?: Id; overlayRevisionId?: Id }
  | { identifier: { scheme: IdentifierScheme; value: string; qualifier?: string }; catalogueId?: Id }

export interface IdentifierInput { scheme: IdentifierScheme; value: string; qualifier?: string; packagingCode?: Code; alias?: boolean }
export interface ItemFilter {
  catalogueId?: Id; codeOrName?: string /* prefix, ≤200 */; identifier?: string /* prefix */; categoryId?: Id
  kind?: ItemKind; form?: ItemForm; state?: ItemState; templateId?: Id
  attributes?: readonly { code: Code; operator: 'equals' | 'at-least' | 'at-most'; value: string }[]  // ≤10
  held?: boolean; claimState?: Claim['state'] | 'expired'; sourceId?: Id; changedSince?: Instant
}
export interface ItemSummary { item: Item; revisionId: Id | null; name: string; locale: Locale; sku?: string
  thumbnail?: MediaItem; holds: readonly HoldReason[]; source: 'own' | 'linked' | 'external'; restricted: readonly string[] }
export interface ItemView extends ItemSummary { revision: ContentRevision | null; identifiers: readonly Identifier[]
  overlay?: Overlay; warnings: readonly ('withdrawn' | 'retired' | 'merged' | 'split' | 'link-broken' | 'translation-missing')[] }

export interface ResolveInput { entries: readonly ItemSelector[]; asOf?: Instant; locale?: Locale }    // ≤200
export type Resolution =
  | { status: 'resolved'; view: ItemView; reference: ProductReference | null }
  | { status: 'merged'; survivorItemId: Id; view: ItemView }
  | { status: 'split'; successorItemIds: readonly Id[] }
  | { status: 'retired'; replacementItemId?: Id; view: ItemView }
  | { status: 'ambiguous'; itemIds: readonly Id[] }
  | { status: 'not-found' }                                   // absent and hidden are identical

export interface SelectionInput { item: ItemSelector; selections: Readonly<Record<string, string>>
  quantity: Decimal; unit: string; purpose: string }          // purpose: a Code, e.g. 'order', 'basket'
export interface Descriptor {
  kind: ItemKind; form: ItemForm; name: string; locale: Locale; sku?: string
  tradeIdentifiers: readonly { scheme: 'gtin' | 'mpn'; value: string; packagingCode?: Code }[]
  baseUnit: string; unitConversions: readonly { unit: string; factor: Decimal }[]
  minimum: Decimal | null; increment: Decimal; maximum: Decimal | null; wholeOnly: boolean
  tracking: 'none' | 'lot' | 'serial' | 'lot-and-serial'; expiryTracked: boolean; shelfLifeDays?: number
  classification: 'physical' | 'virtual'                      // §8
  packaging: readonly PackagingLevel[]; dimensionsMm?: Dimensions; massKg?: Decimal; handling?: RevisionContent['handling']
  bundle?: { type: 'virtual-bundle' | 'prepacked-kit'
    components: readonly { reference: ProductReference | null; itemId: Id; quantity: Decimal; unit: string; optional: boolean; restricted: boolean }[] }
}
export type UnusableReason = 'not-found' | 'retired' | 'merged' | 'split' | 'held' | 'withdrawn' | 'not-yet-effective'
  | 'no-effective-revision' | 'link-broken' | 'share-ended' | 'catalogue-archived' | 'variant-required'
  | 'invalid-configuration' | 'invalid-unit' | 'invalid-quantity' | 'unverified'
export interface SelectionAnswer {
  usable: boolean; reasons: readonly UnusableReason[]; pinned: ProductReference | null; descriptor: Descriptor | null
  quantity: Decimal; unit: string; baseQuantity: Decimal | null
  holds: readonly { reason: HoldReason; publicNotice?: string; componentItemId?: Id }[]
  validUntil: Instant
}
export interface ConfigurationAnswer {
  revisionId: Id; complete: boolean; configurationKey: string | null
  allowed: Readonly<Record<string, readonly string[]>>          // remaining values per enumerable option
  errors: readonly { option?: Code; ruleId?: Code; code: 'required' | 'not-allowed' | 'out-of-range' | 'unknown-option'; message?: string }[]
}
export interface ExpansionNode { level: number; lineId: Id; itemId: Id | null; revisionId: Id | null; name: string | null
  quantity: Decimal; unit: string; optional: boolean; status: 'resolved' | 'restricted' | 'unresolved'
  substitutes: readonly { itemId: Id | null; quantity: Decimal; unit: string }[]; children: readonly ExpansionNode[] }
export interface Expansion { nodes: readonly ExpansionNode[]; totals: readonly { itemId: Id; quantity: Decimal; unit: string }[]; complete: boolean }
export interface WhereUsedEntry { itemId: Id | null; revisionId: Id | null; structure: 'ebom' | 'virtual-bundle' | 'prepacked-kit'; restricted: boolean }
export interface Impact { differences: readonly Difference[]; parents: readonly WhereUsedEntry[]; variants: readonly { itemId: Id; problem?: ErrorName }[]; links: number | 'restricted'; holds: readonly Hold[] }
export interface Difference { path: string; change: 'added' | 'removed' | 'changed'; before?: unknown; after?: unknown }

export interface ImportInput extends Command { catalogueId: Id; format: 'csv' | 'json' | 'native'; file: Uint8Array
  mapping: Readonly<Record<string, string>>; as: 'draft' | 'proposal' }
export interface ImportPreview { importId: Id; expiresAt: Instant; counts: Readonly<Record<'create' | 'change' | 'unchanged' | 'ambiguous' | 'rejected', number>>
  rows: Page<{ row: number; classification: 'create' | 'change' | 'unchanged' | 'ambiguous' | 'rejected'; errors: readonly ProductError[] }> }
export interface ExportInput extends Command { catalogueId: Id; itemIds?: readonly Id[]; includeHistory: boolean
  format: 'native-json' | 'csv' | 'ebom-csv' | 'jsonld'; datasheet?: { itemId: Id; format: 'pdf' | 'docx'; locale: Locale } }
export interface DeliveryRecord { sourceKey: string; content: Partial<RevisionContent> & { kind: ItemKind }; identifiers: readonly IdentifierInput[]; deleted?: boolean }

export interface ProductService {
  // catalogues and schema
  listCatalogues(c: Context, i: PageInput & { state?: Catalogue['state'] }): R<Page<Catalogue>>
  getCatalogue(c: Context, i: { catalogueId: Id }): R<Catalogue>
  createCatalogue(c: Context, i: Command & CatalogueHeader): W<Catalogue>
  updateCatalogue(c: Context, i: Change & { catalogueId: Id } & Partial<CatalogueHeader>): W<Catalogue>
  setCatalogueState(c: Context, i: Change & { catalogueId: Id; state: Catalogue['state'] }): W<Catalogue>
  offerTransfer(c: Context, i: Change & { catalogueId: Id; targetGroupId: string }): W<Transfer>
  acceptTransfer(c: Context, i: Change & { transferId: Id }): W<Transfer>
  declineTransfer(c: Context, i: Change & { transferId: Id }): W<Transfer>
  cancelTransfer(c: Context, i: Change & { transferId: Id }): W<Transfer>
  listTransfers(c: Context, i: PageInput): R<Page<Transfer>>
  listStructureElements(c: Context, i: { catalogueId: Id }): R<{ categories: readonly Category[]; attributes: readonly AttributeDefinition[]; templates: readonly ItemTemplate[]; schemes: readonly CatalogueScheme[] }>
  saveCategory(c: Context, i: Command & { catalogueId: Id; categoryId: Id | null; expectedRevision?: RecordRevision; code: Code; name: string; parentId: Id | null }): W<Category>
  saveAttributeDefinition(c: Context, i: Command & { catalogueId: Id; attributeId: Id | null; expectedRevision?: RecordRevision; definition: Omit<AttributeDefinition, keyof InCatalogue | 'state'> }): W<AttributeDefinition>
  saveItemTemplate(c: Context, i: Command & { catalogueId: Id; templateId: Id | null; expectedRevision?: RecordRevision; template: Omit<ItemTemplate, keyof InCatalogue | 'state'> }): W<ItemTemplate>
  saveIdentifierScheme(c: Context, i: Command & { catalogueId: Id; schemeId: Id | null; expectedRevision?: RecordRevision; scheme: Omit<CatalogueScheme, keyof InCatalogue> }): W<CatalogueScheme>
  retireElement(c: Context, i: Change & { catalogueId: Id; elementId: Id }): W<{ elementId: Id }>

  // items and revisions
  listItems(c: Context, i: PageInput & { filter?: ItemFilter; sort?: Sort; locale?: Locale }): R<Page<ItemSummary>>
  getItem(c: Context, i: { itemId: Id; asOf?: Instant; locale?: Locale }): R<ItemView>
  getRevision(c: Context, i: { itemId: Id; revisionId: Id; locale?: Locale }): R<ItemView>
  getHistory(c: Context, i: PageInput & { itemId: Id; from?: Instant; until?: Instant }): R<Page<{ revision: Omit<ContentRevision, 'content'> }>>
  compareRevisions(c: Context, i: { itemId: Id; from: Id; to: Id }): R<readonly Difference[]>
  getDraft(c: Context, i: { itemId: Id }): R<Draft>
  listPendingDrafts(c: Context, i: PageInput & { catalogueId?: Id }): R<Page<Draft>>
  createItem(c: Context, i: Command & { catalogueId: Id; kind: ItemKind; form: 'single' | 'family'; content: Partial<RevisionContent> & { name: string; units: RevisionContent['units'] }
    identifiers?: readonly IdentifierInput[]; categoryId?: Id; categoryIds?: readonly Id[]; templateId?: Id; distinctReason?: string }): W<Draft>
  createDraft(c: Context, i: Change & { itemId: Id; correctsRevisionId?: Id }): W<Draft>
  editDraft(c: Context, i: Change & { itemId: Id; content: Partial<RevisionContent> }): W<Draft>   // replaces each member supplied
  discardDraft(c: Context, i: Change & { itemId: Id }): W<{ itemId: Id; itemDeleted: boolean }>
  generateVariants(c: Context, i: Command & { itemId: Id; axes: Readonly<Record<Code, readonly string[]>>; preview: boolean }): W<{ variants: readonly { axisValues: Readonly<Record<Code, string>>; itemId?: Id; skipped?: ErrorName }[] }>
  bulkEdit(c: Context, i: Command & { changes: readonly { itemId: Id; expectedRevision: RecordRevision; content: Partial<RevisionContent> }[] }): W<{ entries: readonly ({ itemId: Id; draft: Draft } | { itemId: Id; error: ProductError })[] }>
  submitRevision(c: Context, i: Change & { itemId: Id }): W<Draft>
  recallRevision(c: Context, i: Change & { itemId: Id }): W<Draft>
  decideRevision(c: Context, i: Change & { itemId: Id } & ({ decision: 'approve'; effectiveFrom?: Instant; contentDigest: string } | { decision: 'reject'; reason: string })): W<ContentRevision>
  previewImpact(c: Context, i: { itemId: Id }): R<Impact>
  cancelScheduledRevision(c: Context, i: Change & { revisionId: Id; reason: string }): W<ContentRevision>
  withdrawRevision(c: Context, i: Change & { revisionId: Id; reason: string }): W<ContentRevision>
  retireItem(c: Context, i: Change & { itemId: Id; reason: string; replacementItemId?: Id }): W<Item>
  reactivateItem(c: Context, i: Change & { itemId: Id; reason: string }): W<Item>
  copyItem(c: Context, i: Command & { itemId: Id; targetCatalogueId: Id; ownsIdentifiers?: readonly Id[] }): W<Draft>

  // structures, identifiers, matching
  expandStructure(c: Context, i: { itemId: Id; structure: 'ebom' | 'virtual-bundle' | 'prepacked-kit'; revisionId?: Id; asOf?: Instant; selections?: Readonly<Record<string, string>>; depth?: number }): R<Expansion | { job: Job }>
  whereUsed(c: Context, i: PageInput & { itemId: Id }): R<Page<WhereUsedEntry>>
  assignIdentifier(c: Context, i: Command & { itemId: Id; identifier: IdentifierInput | { scheme: 'sku'; allocate: true } }): W<Identifier>
  retireIdentifier(c: Context, i: Change & { itemId: Id; identifierId: Id }): W<Identifier>
  matchItem(c: Context, i: { description: ItemDescription; catalogueIds?: readonly Id[] }): R<MatchResult>
  listMatchCases(c: Context, i: PageInput & { state?: MatchCase['state'] }): R<Page<MatchCase>>
  resolveMatchCase(c: Context, i: Change & { caseId: Id; resolution: 'link' | 'distinct' | 'refuse'; itemId?: Id; reason: string }): W<MatchCase>
  previewMerge(c: Context, i: { survivorItemId: Id; mergedItemId: Id }): R<{ allowed: boolean; reasons: readonly ErrorName[]; parents: readonly WhereUsedEntry[]; identifiers: readonly Identifier[] }>
  mergeItems(c: Context, i: Change & { survivorItemId: Id; mergedItemId: Id; reason: string }): W<{ mergeId: Id; survivor: Item }>
  reverseMerge(c: Context, i: Change & { mergeId: Id; reason: string }): W<{ items: readonly Item[] }>
  splitItem(c: Context, i: Change & { itemId: Id; successors: readonly { content: Partial<RevisionContent> & { name: string; units: RevisionContent['units'] }; identifierIds: readonly Id[] }[]; reason: string }): W<{ successors: readonly Draft[] }>

  // consumer queries
  resolveReferences(c: Context, i: ResolveInput): R<readonly Resolution[]>
  validateSelection(c: Context, i: { selections: readonly SelectionInput[]; asOf?: never; locale?: Locale }): R<readonly SelectionAnswer[]>
  evaluateConfiguration(c: Context, i: { item: ItemSelector; selections: Readonly<Record<string, string>> }): R<ConfigurationAnswer>
  convertQuantity(c: Context, i: { quantity: Decimal; from: string; to: string; item?: ItemSelector; rounding?: { mode: 'up' | 'down' | 'half-even'; precision: number } }): R<{ quantity: Decimal; unit: string; rounded: boolean }>
  listUnits(c: Context, i: {}): R<readonly { code: string; dimension: UnitDimension; factor: Decimal; name: string; system: 'si' | 'imperial' | 'us' | 'count' }[]>

  // translations, claims, holds
  listTranslations(c: Context, i: { revisionId: Id }): R<readonly Translation[]>
  saveTranslation(c: Context, i: Command & { revisionId: Id; locale: Locale; expectedRevision?: RecordRevision; name: string; shortDescription?: string; longDescription?: string; alternativeText?: Readonly<Record<string, string>>; attribution: string }): W<Translation>
  decideTranslation(c: Context, i: Change & { revisionId: Id; locale: Locale; decision: 'approve' | 'withdraw'; reason?: string }): W<Translation>
  listClaims(c: Context, i: PageInput & { itemId: Id }): R<Page<Claim>>
  listAllClaims(c: Context, i: PageInput & { catalogueId?: Id; state?: Claim['state'] | 'expired'; expiringBefore?: string }): R<Page<Claim>>
  recordClaim(c: Context, i: Command & { itemId: Id; claim: Omit<Claim, keyof InCatalogue | 'itemId' | 'state' | 'expired' | 'verification'> }): W<Claim>
  verifyClaim(c: Context, i: Change & { claimId: Id; basis: string }): W<Claim>
  revokeClaim(c: Context, i: Change & { claimId: Id; basis: string }): W<Claim>
  listHolds(c: Context, i: PageInput & { itemId?: Id; state?: Hold['state'] }): R<Page<Hold>>
  placeHold(c: Context, i: Command & { itemId: Id; revisionId?: Id; reason: HoldReason; explanation: string; publicNotice?: string; authority?: string }): W<Hold>
  releaseHold(c: Context, i: Change & { holdId: Id; reason: string }): W<Hold>

  // sharing, links, proposals
  listShares(c: Context, i: PageInput & { catalogueId: Id }): R<Page<Share>>
  setShare(c: Context, i: Command & { catalogueId: Id; shareId: Id | null; expectedRevision?: RecordRevision; share: Pick<Share, 'recipient' | 'selection' | 'level' | 'includesEngineering' | 'expiresAt'> }): W<Share>
  revokeShare(c: Context, i: Change & { shareId: Id }): W<Share>
  acceptShare(c: Context, i: Change & { shareId: Id }): W<Share>
  declineShare(c: Context, i: Change & { shareId: Id }): W<Share>
  listIncomingShares(c: Context, i: PageInput): R<Page<Share>>
  listLinks(c: Context, i: PageInput & { catalogueId?: Id; state?: Link['state'] }): R<Page<Link>>
  createLink(c: Context, i: Command & { shareId: Id; sourceItemId: Id; catalogueId: Id }): W<Link>
  saveOverlay(c: Context, i: Change & { linkId: Id; overlay: Overlay }): W<Link>
  previewUpdate(c: Context, i: { linkId: Id }): R<{ toRevisionId: Id | null; differences: readonly Difference[] }>
  adoptUpdate(c: Context, i: Change & { linkId: Id; toRevisionId: Id }): W<Link>
  removeLink(c: Context, i: Change & { linkId: Id }): W<{ linkId: Id }>
  submitProposal(c: Context, i: Command & { catalogueId: Id } & Pick<Proposal, 'requestReference' | 'type' | 'itemId' | 'content' | 'identifiers' | 'comment'>): W<Proposal>
  amendProposal(c: Context, i: Change & { proposalId: Id } & Pick<Proposal, 'content' | 'identifiers' | 'comment'>): W<Proposal>
  withdrawProposal(c: Context, i: Change & { proposalId: Id }): W<Proposal>
  listProposals(c: Context, i: PageInput & { catalogueId?: Id; state?: Proposal['state']; mine?: boolean }): R<Page<Proposal>>
  getProposal(c: Context, i: { proposalId: Id }): R<Proposal>
  decideProposal(c: Context, i: Change & { proposalId: Id } & ({ decision: 'accept' } | { decision: 'match'; itemId: Id } | { decision: 'request-information' | 'reject'; reason: string })): W<Proposal>

  // exchange and external sources
  previewImport(c: Context, i: ImportInput): W<ImportPreview>
  getImport(c: Context, i: PageInput & { importId: Id }): R<ImportPreview>
  applyImport(c: Context, i: Command & { importId: Id }): W<Job>
  startExport(c: Context, i: ExportInput): W<Job>
  downloadExport(c: Context, i: { jobId: Id }): R<{ mediaType: string; filename: string; bytes: Uint8Array; digest: string }>
  listSources(c: Context, i: PageInput & { catalogueId?: Id }): R<Page<SourceBinding>>
  saveSource(c: Context, i: Command & { sourceId: Id | null; expectedRevision?: RecordRevision; catalogueId: Id; source: Pick<SourceBinding, 'name' | 'connection' | 'categoryId' | 'mapping' | 'licence' | 'origin'>; state: 'active' | 'revoked' }): W<SourceBinding>   // a new binding is advisory
  changeAuthority(c: Context, i: Change & { sourceId: Id; mode: SourceBinding['mode']; preview: boolean }): W<{ source: SourceBinding; affected: number; unmapped: readonly string[] }>
  submitDelivery(c: Context, i: { sourceId: Id; authorityNumber: number; sequence: number; records: readonly DeliveryRecord[] }): W<{ status: 'accepted' | 'duplicate' | 'stale' | 'quarantined'; jobId?: Id }>
  publishToSource(c: Context, i: Command & { sourceId: Id; itemId: Id; revisionId: Id }): W<Publication>

  // operations, records, reporting
  listJobs(c: Context, i: PageInput & { kind?: Job['kind']; state?: Job['state'] }): R<Page<Job>>
  getJob(c: Context, i: { jobId: Id }): R<Job>
  cancelJob(c: Context, i: Change & { jobId: Id }): W<Job>
  getOperation(c: Context, i: { operationId: Id } | { idempotencyKey: string; operation: keyof ProductService }): R<CommandResult<unknown>>
  listExceptions(c: Context, i: PageInput): R<Page<OperationException>>
  resolveException(c: Context, i: Change & { exceptionId: Id; action: OperationException['actions'][number]; reason: string }): W<OperationException>
  getHealth(c: Context, i: {}): R<Health>
  previewDisposition(c: Context, i: { subject: { itemIds: readonly Id[] } | { catalogueId: Id } | { subjectRef: SourceRef }; authority: SourceRef }): R<{ previewId: Id; records: number; pinnedUses: readonly SourceRef[]; holds: number; blocked: boolean }>
  executeDisposition(c: Context, i: Command & { previewId: Id; authority: SourceRef }): W<Job>
  queryReportSource(c: Context, i: ReportQuery): R<ReportAnswer>

  // server only (no HTTP route)
  runDueWork(c: Context, i: { limit?: number; checkpoint?: string }): W<{ processed: number; checkpoint: string | null; complete: boolean }>
  relayOutbox(c: Context, i: { limit?: number }): W<{ delivered: number; pending: number; unknown: number }>
  readDiscoverySnapshot(c: Context, i: { catalogueId?: Id; continuation?: string; limit?: number }): R<{ records: readonly DiscoveryRecord[]; continuation: string | null; cursor: string }>
  readDiscoveryChanges(c: Context, i: { after: string; limit?: number }): R<{ changes: readonly ({ type: 'upsert'; record: DiscoveryRecord } | { type: 'withdraw'; itemId: Id; revision: string })[]; cursor: string; gap: boolean }>
  readCustodyDeclaration(c: Context, i: {}): R<{ categories: readonly { code: string; description: string; retention: string; rights: readonly ('access' | 'portability' | 'restriction' | 'erasure')[] }[] }>
  applyRightsAction(c: Context, i: Command & { subjectRef: SourceRef; action: 'access' | 'portability' | 'restrict' | 'erase'; instruction: SourceRef }): W<{ state: 'completed' | 'held' | 'partial' | 'unknown'; limitations: readonly string[]; jobId?: Id }>
}

export type UnitDimension = 'count' | 'mass' | 'length' | 'area' | 'volume' | 'time' | 'energy' | 'power'
export type ReportMeasure = 'items' | 'pending-approvals' | 'approval-duration' | 'missing-data' | 'duplicate-candidates'
  | 'active-holds' | 'claims-near-expiry' | 'import-outcomes' | 'source-outcomes'
export interface ReportQuery { measures: readonly ReportMeasure[]; from: Instant; to: Instant
  groupBy?: readonly ('catalogue' | 'category' | 'kind' | 'state' | 'source' | 'day')[]; checkpoint?: string }
export interface ReportAnswer { rows: readonly { measure: ReportMeasure; group: Readonly<Record<string, string>>; value: Decimal | null }[]
  cutoff: Instant; checkpoint: string }            // figures are at most five minutes behind commitment
export interface DiscoveryRecord { itemId: Id; catalogueId: Id; revision: string; locale: Locale; kind: ItemKind
  title: string; summary?: string; keywords: readonly string[]; identifiers: readonly { scheme: 'gtin' | 'sku' | 'mpn'; value: string }[]
  audience: 'public' | 'group'; scope: Scope; changedAt: Instant }   // approved, effective, permitted fields only
```

### 4.5 HTTP mapping

Paths are relative to `/api/product/v1`. Direct and HTTP calls enforce identical rules. Permissions omit the `product.` prefix.

| Operations | Method and path | Permission |
|---|---|---|
| `listCatalogues`; `getCatalogue` | GET `/catalogues`; `/catalogues/:catalogueId` | `catalogues:view` |
| `createCatalogue`; `updateCatalogue`; `setCatalogueState` | POST `/catalogues`; PATCH `/catalogues/:catalogueId`; POST `…/state` | `catalogues:manage` |
| `offerTransfer`; `acceptTransfer` | POST `/catalogues/:catalogueId/transfers`; POST `/transfers/:transferId/acceptance` | `catalogues:manage` in source; in target |
| `listTransfers`; `declineTransfer`; `cancelTransfer` | GET `/transfers`; POST `/transfers/:transferId/decline`; `…/cancellation` | `catalogues:manage` |
| `listStructureElements` | GET `/catalogues/:catalogueId/schema` | `catalogues:view` |
| `saveCategory`; `saveAttributeDefinition`; `saveItemTemplate`; `saveIdentifierScheme`; `retireElement` | PUT `/catalogues/:catalogueId/categories/:categoryId`, `…/attributes/:attributeId`, `…/templates/:templateId`, `…/identifier-schemes/:schemeId`; POST `…/schema/:elementId/retirement`. `:…Id` of `new` creates | `catalogues:manage` |
| `getDraft`; `listPendingDrafts` | GET `/items/:itemId/draft`; `/reviews` | `items:view`; engineering content also `engineering:view` |
| `listItems` | GET `/items` | `items:view`; none for public |
| `getItem`; `getRevision` | GET `/items/:itemId`; `/items/:itemId/revisions/:revisionId` | `items:view`; none for public |
| `getHistory`; `compareRevisions` | GET `/items/:itemId/history`; `/items/:itemId/comparison` | `items:view` |
| `resolveReferences` | POST `/resolutions` | `items:view`; none for public |
| `validateSelection` | POST `/selections/validation` | `items:view`; none for public |
| `convertQuantity`; `listUnits` | POST `/conversions`; GET `/units` | `items:view`; sign-in only |
| `evaluateConfiguration` | POST `/items/:itemId/configurations` | `items:view`; none for public |
| `createItem`; `createDraft`; `editDraft`; `discardDraft` | POST `/items`; POST `/items/:itemId/drafts`; PATCH, DELETE `/items/:itemId/draft` | `items:edit`; engineering content also `engineering:edit` |
| `generateVariants`; `bulkEdit` | POST `/items/:itemId/variants`; POST `/items/bulk-changes` | `items:edit` |
| `submitRevision`; `recallRevision` | POST `/items/:itemId/draft/submission`; `…/recall` | `items:edit` |
| `decideRevision` | POST `/items/:itemId/draft/decision` | `items:approve`; engineering content also `engineering:approve` |
| `previewImpact` | POST `/items/:itemId/draft/impact` | `items:view`; `engineering:view` for structures |
| `cancelScheduledRevision`; `withdrawRevision` | POST `/revisions/:revisionId/cancellation`; `…/withdrawal` | `items:approve` |
| `retireItem`; `reactivateItem` | POST `/items/:itemId/retirement`; `…/reactivation` | `items:retire` |
| `copyItem` | POST `/items/:itemId/copies` | `items:edit` and a `copy` share |
| `expandStructure`; `whereUsed` | GET `/items/:itemId/structure`; `/items/:itemId/where-used` | `engineering:view` for eBOM; `items:view` for bundles and kits |
| `assignIdentifier`; `retireIdentifier` | POST `/items/:itemId/identifiers`; `…/:identifierId/retirement` | `identifiers:manage` |
| `matchItem` | POST `/matches` | `items:view` |
| `listMatchCases`; `resolveMatchCase` | GET `/matches`; POST `/matches/:caseId/resolution` | `matching:resolve` |
| `previewMerge`; `mergeItems`; `reverseMerge`; `splitItem` | POST `/merges/preview`; POST `/merges`; POST `/merges/:mergeId/reversal`; POST `/items/:itemId/split` | `matching:resolve` and `items:approve` |
| `listTranslations`; `saveTranslation`; `decideTranslation` | GET `/revisions/:revisionId/translations`; PUT `…/:locale`; POST `…/:locale/decision` | `items:view`; `translations:edit`; `translations:approve` |
| `listClaims`; `recordClaim` | GET, POST `/items/:itemId/claims` | `items:view`; `claims:record` |
| `listAllClaims` | GET `/claims` | `items:view` |
| `verifyClaim`; `revokeClaim` | POST `/claims/:claimId/verification`; `…/revocation` | `claims:verify` |
| `listHolds`; `placeHold`; `releaseHold` | GET `/holds`; POST `/holds`; POST `/holds/:holdId/release` | `items:view`; `holds:manage` |
| `listShares`; `setShare`; `revokeShare`; `acceptShare` | GET, POST `/catalogues/:catalogueId/shares`; POST `/shares/:shareId/revocation`; `…/acceptance` | `sharing:manage` |
| `listIncomingShares`; `declineShare`; `listLinks` | GET `/shares/incoming`; POST `/shares/:shareId/decline`; GET `/links` | `sharing:manage`; `links:manage` |
| `createLink`; `saveOverlay`; `previewUpdate`; `adoptUpdate`; `removeLink` | POST `/links`; PUT `/links/:linkId/overlay`; GET `/links/:linkId/update`; POST `/links/:linkId/adoption`; DELETE `/links/:linkId` | `links:manage` |
| `submitProposal`; `amendProposal`; `withdrawProposal` | POST `/proposals`; PATCH `/proposals/:proposalId`; POST `…/withdrawal` | `proposals:submit` |
| `listProposals`; `getProposal` | GET `/proposals`; `/proposals/:proposalId` | `proposals:decide`, or own with `proposals:submit` |
| `decideProposal` | POST `/proposals/:proposalId/decision` | `proposals:decide` |
| `previewImport`; `applyImport` | POST `/imports` (multipart: `file`, `request` JSON); POST `/imports/:importId/application` | `exchange:import` and `items:edit` |
| `getImport` | GET `/imports/:importId` | `exchange:import` |
| `startExport`; `downloadExport` | POST `/exports`; GET `/exports/:jobId/content` | `exchange:export` and view of each selected content |
| `listJobs`; `getJob`; `cancelJob` | GET `/jobs`; `/jobs/:jobId`; POST `/jobs/:jobId/cancellation` | The originating permission |
| `listSources`; `saveSource`; `changeAuthority`; `publishToSource` | GET `/sources`; PUT `/sources/:sourceId` (`new` creates); POST `…/authority`; `…/publications` | `sources:manage`; authority also `items:approve` |
| `submitDelivery` | POST `/sources/:sourceId/deliveries` | The bound service identity |
| `getOperation` | GET `/operations/:operationId`; GET `/operations?operation=&idempotencyKey=` | Permission of the original operation |
| `listExceptions`; `resolveException` | GET `/exceptions`; POST `/exceptions/:exceptionId/resolution` | `operations:view`; `operations:manage` and the underlying permission |
| `getHealth` | GET `/health` | `operations:view` |
| `previewDisposition`; `executeDisposition` | POST `/dispositions/preview`; POST `/dispositions` | `records:dispose` |
| `queryReportSource` | GET `/report-source` | `reports:view` |

**Transport rules.**

- The body is the operation input as JSON (`application/json`), less path parameters; `expectedRevision` travels as `If-Match` and `idempotencyKey` as `Idempotency-Key`. GET inputs are query parameters; repeated names form arrays; `attributes` is `code:operator:value`. Unknown, duplicated or conflicting fields are refused. Request bodies are at most 2 MiB (10 MiB for imports).
- The response body is the same `ReadResult` or `CommandResult`; bytes fields are base64 in JSON, and `downloadExport` returns the file itself with `Content-Disposition` and a `Digest` header. Single-record reads carry `ETag` equal to `revision`.
- A request without sign-in names whose public catalogues it reads with the query parameters `tenantId` and `ownerGroupId`, on GET and POST alike. They select and confer nothing; without both the answer is `scope-invalid`. A signed-in caller who sends a pair other than their own scope is refused.
- Status: 200 reads and committed changes, 201 committed creation, 202 jobs and `pending`, 503 `unknown`, otherwise the status in §4.8. Failures carry Problem Details (`application/problem+json`) from Error Normalisation with the `ProductError` members.
- Responses are `Cache-Control: no-store`, except public reads, which use `public, max-age=<product.public-maximum-age-seconds>`.
- Public routes return only public fields: kind, form, name, descriptions, brand, `public` attributes, units, packaging, dimensions, mass, handling, GTIN, MPN and SKU, media admitted for a public audience, public claims with their state, public hold notices, and bundle or kit components that are themselves public. Scope is reduced to the opaque identifiers needed to form a reference; change provenance, internal and engineering attributes, eBOMs, responsible-party contacts, sources and links are never returned. Protected routes derive the caller and scope on the server; the host selects the acting group, and no header or body supplies authority. Cross-site requests that change state are refused.

```ts
export type ServerOnlyOperation = 'runDueWork' | 'relayOutbox' | 'readDiscoverySnapshot' | 'readDiscoveryChanges' | 'readCustodyDeclaration' | 'applyRightsAction'
export type ProductClient = {
  [K in Exclude<keyof ProductService, ServerOnlyOperation>]: ProductService[K] extends (c: Context, i: infer I) => infer O ? (i: I) => O : never
}
export declare function createProductClient(o: { baseUrl: string; fetch: typeof fetch; headers?: () => Record<string, string>
  publicScope?: { tenantId: string; ownerGroupId: string } }): ProductClient
export declare function useProduct(): ProductClient
```

The client exposes the HTTP-mapped operations with the same inputs and outputs; `publicScope` sends the public query parameters. A transport failure returns `dependency-unavailable` for a read and `outcome: 'unknown'` for a command, which keeps its key for reconciliation.

### 4.6 Behaviour

**Item and revision states.**

| From | Operation | To |
|---|---|---|
| — | `createItem` | item `proposed`, revision `draft` |
| `draft` | `editDraft` | `draft` |
| `draft` | `discardDraft` | removed; a `proposed` item is deleted and its identifiers released |
| `draft` | `submitRevision` | `submitted`; content frozen. All findings are returned; any `error` finding keeps it `draft` |
| `submitted` | `recallRevision`, or reject | `draft` |
| `submitted` | approve | `approved`, effective from `effectiveFrom` (default now); a `proposed` item becomes `active` |
| `approved` | a later revision takes effect | `superseded` |
| `approved`, not yet effective | `cancelScheduledRevision` | `cancelled` |
| `approved` or `superseded` | `withdrawRevision` | `withdrawn`; never effective again |
| item `active` | `retireItem` | `retired` |
| item `retired` | `reactivateItem`, then approval | `active` |
| item | merge, split, disposition | `merged`, `split`, `disposed` |

Any other transition returns `invalid-transition`.

- An item has at most one open draft and one scheduled revision. Effective periods never overlap. Which revision is effective is derived from qualified time at the query, so a late job changes no answer.
- `effectiveFrom` must not precede the current revision's. History is corrected by a new revision naming `correctsRevisionId`.
- Withdrawing the current revision leaves no effective revision until another is approved.
- `decideRevision` approves exactly the `contentDigest` reviewed; a change returns the revision to `draft`. It needs the independence, assurance, engineering permission and procedure that apply, and every pinned component approved, visible and not withdrawn.
- Required translations, units, identifiers, template attributes and structure rules are validated at submission and again at approval.

**Match cases.** `matchItem` only reads. A case is opened when a proposal, import row or source delivery matches ambiguously, conflicts or finds only strong or possible candidates; `resolveMatchCase` closes it. A merged item carries `mergeId`, which `reverseMerge` takes.

**Variants and configuration.** A `family` is not usable without a configuration model. A variant has one family and a unique axis combination, pins one family revision, inherits its facts and overrides only `variableFields`. Approving a family revision issues a successor for each active variant for the same instant; one whose overrides no longer validate, or with its own scheduled revision, is reported in `Impact.variants` and keeps its pin. Open variant drafts are rebased and revalidated. Configuration evaluation is deterministic. `configurationKey` is the SHA-256 digest of the RFC 8785 canonical JSON `{"revisionId":…,"selections":{…}}` with defaults applied; identical effective selections give the same key. Publication refuses defaults that break a rule and reports unreachable values; beyond 10,000 evaluated states the revision is `reachabilityUnverified` and each selection is still checked when used.

**Structures.** eBOM is design intent only; a virtual bundle is never stocked; a prepacked kit is stockable and only Inventory records assembly. Direct, indirect, substitute and concurrent cycles are refused transactionally with `structure-cycle`; depth, line and node bounds apply. A structure following `effective` components is rechecked when a referenced item gains a revision. Expansion multiplies quantities exactly, applies line effectivity and `appliesWhen` against the selections, and reports hidden lines as `restricted` and unavailable ones as `unresolved`; it never omits them. Expansion over 5,000 nodes runs as a job. `whereUsed` reports further uses only as `restricted`, without counts.

**Holds and claims.** A hold takes effect at commit, makes new use unusable (including parents of a held component) and appears on reads. Releasing a `legal` or `safety` hold needs a person other than the one who placed it. A claim is attributed evidence; `verified` means an authorised person checked the evidence, not the law. Public claims show their state and never say *compliant*. Product recalls no stock and notifies no buyer.

**Catalogues.** `frozen` refuses content changes, approvals, proposals and new shares; holds, withdrawals, revocations, export, reads and validation continue. `archived` additionally makes new use unusable (`catalogue-archived`) and stops public reads; pinned history remains. A transfer keeps identifiers and history and revokes shares; an offer expires after 7 days. A suspended or closed tenant or group stops writes, new shares and public reads; live links keep pinned historical reads and authorised export remains.

**Sharing, links and copies.** A share grants nothing alone: the recipient actor also needs permission in the recipient group. It cannot be passed on. Cross-tenant shares need installation permission and acceptance. A linked item has its own identifier in the recipient catalogue; its reference pins source revision and overlay revision. An overlay changes only local name, description, SKU, categories, internal attributes and media; responses distinguish local from source values. Local aliases take precedence over source aliases. A newer source revision is offered, not adopted. Source holds and withdrawals apply at once. A revoked, expired or disposed source makes the link `broken`: new use refused, snapshot kept for display. A copy is an independent item with provenance and no source GTIN unless the recipient claims it.

**Proposals.** Identified by submitter and `requestReference`; repeating the same pair returns the original. `needs-information` returns to `submitted` on amendment. Accepting creates a draft or link and approves nothing. Submitters see only their own proposal, outcome and safe reason.

**Import and export.** Accepts UTF-8 CSV, JSON or the native package. Preview writes nothing to the catalogue and classifies each row; apply creates drafts or proposals in resumable batches, each row once; cancellation stops between rows and keeps committed drafts. The file is discarded after staging. CSV import columns are `externalKey`, `kind`, `name`, `baseUnit`, `increment`, `shortDescription`, `longDescription`, `brand`, `categoryCode`, `gtin`, `sku`, `mpn`, `manufacturer` and `attribute:<code>`; `mapping` maps source headings to them. The native package is `{ format: 'nuxt-layers.product', version: 1, exportedAt, catalogue, categories, attributes, templates, items: [{ item, identifiers, revisions, translations, claims }], digest }`; importing it creates drafts and never imports approval. CSV cells beginning `=`, `+`, `-`, `@`, tab or carriage return are prefixed with `'`. `jsonld` is Schema.org `Product` or `ProductGroup` of public fields.

**External sources.** An `advisory` delivery becomes proposals. An `authoritative` one creates attributed revisions of mapped fields, effective automatically only when `product.sources-auto-approve` and every validation pass; local users then change only overlay fields. Changing mode increments `authorityNumber`; deliveries under an old number are refused `authority-superseded`. A repeated sequence returns the first receipt, an older one is `stale`, a conflicting one is quarantined. Revocation stops deliveries and publication and holds content whose licence requires removal. Publication is `pending`, `confirmed`, `failed` or `unknown`; unknown is reconciled before any repeat.

**Due work, retention and recovery.** `runDueWork` and `relayOutbox` are bounded, resumable and safe to overlap; missed runs catch up without changing effective results. Jobs recheck authority at start and at download. Approved, superseded and withdrawn revisions live while the item exists, then `product.retention-retired-days` after retirement. Disposition needs authority, a preview and no hold; it leaves identifier, kind, disposal time and reserved unique codes. Rights actions redact actor references and business contacts while keeping design history where lawful. After restore, writes and public reads stay closed until holds, withdrawals, revocations and erasures are reapplied. An integrity failure holds the affected item with reason `data`. Recovery objectives are at most 15 minutes of data loss and 4 hours to restore, supplied and evidenced by the host.

**Performance targets** (p95, accepted reference environment, providers excluded): one resolution ≤150 ms; one selection ≤200 ms; 200 entries ≤500 ms; filtered page of 100 ≤500 ms; expansion to 5,000 nodes ≤2 s; 10,000-row import ≤10 minutes; event available to relay ≤5 s; public staleness ≤60 s by default. Design workload: 1,000,000 items, 5,000,000 revisions, 100,000 items in a catalogue, 200 concurrent users and 200 resolutions a second.

### 4.7 Consumer facets and mappings

Consumers call Product; Product calls no consumer and gains no dependency on one. A returned pinned reference resolves to the same content until disposal. `validateSelection` is a current observation, not a reservation or saleability promise: pin the reference and revalidate before committing. When Product is unavailable or an answer is unverified, do not treat the selection as usable. Consumers never copy Product's rules; they decide what happens to their existing commitments.

| Consumer | Uses | Mapping into the consumer's own receiving port |
|---|---|---|
| Shopping Basket (`ProductPort.validate`) | `validateSelection` | `status` `current` when usable and verified, `changed` or `withdrawn` from reasons, `unavailable`/`unknown` from failures; `configurationKey` and `increment`, `maximum` from `pinned` and `descriptor`; `label` from `descriptor.name`; `sourceRevision` from `pinned.revisionId`. Basket chooses `availabilitySource` from `descriptor.kind` and `classification`; Product states no availability |
| Inventory (`products.describe`) | `resolveReferences`, `validateSelection` with quantity `1` in the base unit | `product`, `baseUnit`, `unitConversions` (factor, source = the pinned reference), `tracking` (`none` → `bulk`), `classification`, `expiryTracked` → `expiryRequired`, `bundle.components`, `holds`, `validUntil`. Inventory accepts at most 6 fraction digits where Product allows 9: an item whose increment or factor needs more is unsupported there and is refused, never rounded |
| Pricing (`product`) | `facets.pricing` | §4.7.2 |
| Subscription (`product`) | `facets.subscription` | §4.7.1 |
| Checkout (`eligibility`, kind `item`) | `validateSelection` | `eligible` = `usable`; evidence = `pinned`; `validUntil` |
| Reviews (`SubjectSource`) | `getItem` | `exists`, visibility from public catalogue, `retired` state, `owningGroupId` = `scope.ownerGroupId`, label = name; `experienceKinds` `service` for services, otherwise `purchase` and `use`; representation = `items:edit` in the owning group |
| Order, Billing, Invoice, Accounting, Asset, Logistics, Warehouse | Pinned descriptors, identifiers, packaging and handling through `resolveReferences` | Keep your own lawful snapshot; Product never rewrites it |
| Manufacturing, Quality | `getRevision`, `expandStructure`, `submitProposal` | Running work keeps its pinned revision; findings and change requests are proposals |
| Marketplace | `matchItem`, `submitProposal`, `getItem` | Offers, condition and listings stay with Marketplace |
| Shop, SEO, Publisher | Public reads, `jsonld` export | Display and publication are theirs |

These mappings are the consumer's to implement in its own adapter. Where a consumer declares Product unpublished or names an interface Product does not publish, its owner reconciles its declaration with this contract.

#### 4.7.1 Subscription consumption facet v1

Scope: product-query. This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

`runtime.facets.subscription` implements it over §4.4.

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

Projection of the service: a `Ref` for an item is `{ owner: 'product', type: 'item', id: itemId, scope, revision? }`; `revision` is an opaque pin token standing for `revisionId` (and `overlayRevisionId`), never parsed by the consumer. A facet `Context` is verified on every call: `actor` and `authority` must resolve to a current service caller permitted `items:view` in the item's group, otherwise `refused`. Item scopes without both `tenantId` and `ownerGroupId` are `refused` (`product.scope-invalid`). `ValidatedSelection` projects `SelectionAnswer`: `reasons` are the `UnusableReason` codes, `pinned` the pinned `Ref`, `increment` and `tracking` from the descriptor, `holds` the hold reasons (empty for public callers). `validUntil` is the earliest of the authority expiry, the next effectivity boundary and 60 seconds after `observedAt`. `evaluateConfiguration` projects `ConfigurationAnswer.allowed`, the error codes and `configurationKey`.

#### 4.7.2 Pricing catalogue reference validation: `product-query` v1

This is a server-only projection of the approved Product getItem/getRevision and validateSelection operations; no separate route, permission or product price authority. Preserve SubscriptionProductFacetV1 unchanged. Pricing only needs a current item/variant/unit reference, its allowed increment and usable status; it does not buy stock or configure Product. Use items:view or an actually public projection, and independently verify authority, precise item/variant, tenant, owner group, purpose and current Product revision. The receiving projection of this approved surface is:

`runtime.facets.pricing` implements it.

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

`offer.ownerKind` is `product` and `offer.id` the item or variant identifier; `offerKey` is returned unchanged.

### 4.8 Errors

`PRODUCT_ERROR_CATALOGUE` is an Error Normalisation schema 1 catalogue with `source: 'product'`. Each `code` is `product.<name>` with message key `product.error.<name>`. `retry` is `no` unless shown. Failures are known not committed unless stated.

| `ErrorName` | Category; HTTP; retry | Meaning and recovery |
|---|---|---|
| `invalid-request`, `invalid-identifier`, `invalid-unit`, `invalid-quantity`, `invalid-configuration`, `invalid-structure`, `structure-cycle`, `attribute-invalid`, `import-invalid` | `invalid`; 400 | Correct the named field or row |
| `limit-exceeded` | `invalid`; 413 | Reduce the request |
| `unauthenticated`, `assurance-required` | `unauthenticated`; 401; `conditional` | Sign in or reauthenticate |
| `forbidden`, `scope-invalid` | `forbidden`; 403 | Not permitted in this context |
| `not-found` | `not_found`; 404 | Absent and hidden records answer alike |
| `stale-revision` | `conflict`; 412 | Reload and reapply |
| `idempotency-conflict`, `invalid-transition`, `separation-required`, `duplicate-identifier`, `duplicate-candidate`, `component-unavailable`, `incompatible-merge`, `authority-external`, `authority-superseded` | `conflict`; 409 | Reload, compare, choose or use another approver |
| `no-effective-revision`, `item-retired`, `item-held`, `link-broken`, `share-ended` | `conflict`; 409 | New use refused; history remains |
| `throttled` | `throttled`; 429; `conditional` | Wait for `Retry-After` |
| `dependency-unavailable`, `clock-unavailable`, `storage-unavailable`, `audit-required`, `mode-unavailable`, `source-unavailable` | `unavailable`; 503; `conditional` | No effect; repeat the same request after recovery |
| `outcome-unknown` | `unavailable`; 503 | Read the operation; do not use a new key |
| `integrity-failed` | `internal`; 500 | Item held for operator review |
| `internal-error` | `internal`; 500; `unknown` | Quote the correlation reference |

Missing permission and invisible records on reads answer `not-found`. Malformed or unexpected provider errors become `dependency-unavailable` or `internal-error`. Errors never carry another tenant's data, candidate names the caller cannot see, design content, provider text or stack traces. Quotas apply per tenant.

### 4.9 Events, audit and diagnostics

Events are `product.<name>`, schema version 1, committed to Product's outbox with the change and delivered at least once, in order per aggregate only. Consumers deduplicate by `eventId`, tolerate unknown types and gaps, reread current state through §4.4 and treat no event as permission.

```ts
export type ProductEventType = `product.${'item-created' | 'revision-submitted' | 'revision-approved' | 'revision-effective'
  | 'revision-cancelled' | 'revision-withdrawn' | 'item-retired' | 'item-reactivated' | 'items-merged' | 'item-split'
  | 'structure-changed' | 'identifier-changed' | 'hold-placed' | 'hold-released' | 'claim-changed' | 'translation-changed'
  | 'share-changed' | 'link-changed' | 'proposal-changed' | 'match-resolved' | 'delivery-quarantined'
  | 'publication-changed' | 'job-completed' | 'disposition-completed'}`
export interface ProductEvent {
  eventId: Id; type: ProductEventType; version: 1; scope: Scope; catalogueId: Id
  aggregate: { type: 'item' | 'share' | 'link' | 'proposal' | 'match-case' | 'source' | 'job'; id: Id }
  revision: RecordRevision; sequence: number; effectiveAt: Instant; recordedAt: Instant
  correlationId: string; causationId?: string
  data: { itemId?: Id; revisionId?: Id; relatedIds?: readonly Id[]; state?: string }   // references and states only
}
```

Events carry no description, design content, claim text or contact detail. Replay is authorised, bounded by scope and retention and repeats no effect. Product consumes no inbound event as authority.

**Audit.** Types are `product.` catalogue-created, catalogue-changed, catalogue-transferred, schema-changed, revision-approved, revision-rejected, revision-cancelled, revision-withdrawn, item-retired, item-reactivated, identifier-changed, items-merged, merge-reversed, item-split, claim-verified, claim-revoked, hold-placed, hold-released, share-changed, link-changed, engineering-read, data-imported, data-exported, source-changed, authority-changed, publication-requested, disposition-executed, access-denied and separation-refused. `engineering-read` covers eBOM expansion and engineering export, not field display.

```ts
export interface ProductAuditFact { sourceEventId: Id; type: `product.${string}`; version: 1
  actor: { kind: 'person' | 'service'; ref: string; assurance: string | null }; scope: Scope; catalogueId?: Id
  target: { type: string; id: Id; revision?: string }; outcome: 'committed' | 'denied' | 'failed' | 'unconfirmed'
  reason?: Code; occurredAt: Instant; correlationId: string }
```

High and critical changes are refused (`audit-required`) when evidence cannot be accepted or durably queued. Other changes commit the assertion with the change and retry; at `product.evidence-maximum-backlog` further audited changes are refused.

**Diagnostics** are `{ code: 'product.<name>', severity, at, operation, outcome, errorCode?, durationMs?, count?, scopeRef?, correlationId }` with names request-refused, validation-failed, conflict, dependency-failed, delivery-quarantined, import-failed, job-failed, relay-delayed, source-stale, integrity-failed, settings-invalid, throttled and internal-error. Expected refusals are `info`, degradation and suspicious refusals `warning`, failed work and integrity faults `error`. Never request bodies, names, descriptions, identifier values, design content or contacts. **Signals:** rate, latency and errors by operation, job and outbox backlog, source age, quarantine count and dependency state. A diagnostic failure never changes an outcome.

### 4.10 Source contributions

`runtime.sources` supplies the provider-owned source interfaces below. They add no runtime dependency: each is used only when that provider is composed, and each applies Product's permissions, holds and classification.

```ts
export interface ProductSources {
  discovery: SearchSourceProvider        // describe, snapshot, changes, current, disclose; collection 'items'
  report: ReportSource                   // declaration, readSnapshot, readBatch, verifyCurrent
  privacy: PrivacySourceOwnerPort        // coverage, request, outcome, reconcile
  mediaReferences: MediaReferenceSource  // verify: present | absent | unknown for a reservation
  translations: LocalisationSourceOwnerPort   // authoriseSource, readSource, acceptCandidate (as a draft translation)
  federation(collection: Code): FederationExchangeV1.SourceContribution   // below
  eventClaims: { verifyCommitted(eventId: Id): Promise<boolean>; checkpoint(eventId: Id, custodyRef: string): Promise<'confirmed' | 'unknown'> }
}
```

`SearchSourceProvider`, `ReportSource`, `MediaReferenceSource` and the two `SourceOwnerPort` shapes are those published by Search, Reporting, Media, Privacy and Localisation. Product declares structurally identical types of its own, so none of these providers is a package dependency. Discovery publishes only approved, effective, explicitly permitted fields; withdrawals, holds, retirement and narrowed access are published at once, and opening a result rechecks Product. Drafts and engineering content are never contributed. `DiscoveryRecord` is also the publication projection a host may supply to Federation. A source that cannot answer reports unavailable or partial, never empty.

### 4.11 Federation projection

`FederationExchangeV1` is the facet namespace Federation publishes; Product declares a structurally identical type.

Federation is optional and never a runtime dependency of Product. `runtime.sources.federation(collection)` implements Federation's source contribution (`readReleasedProjection`, `readSourceSnapshot`) from current authority, and `relayFederation` in `./adapters` publishes changes. Only discovery records whose audience is `public` are released.

```ts
export declare const PRODUCT_FEDERATION_SCHEMA: {
  typeId: 'product.item'; owner: 'product'; schemaDigest: string
  fields: readonly ['kind', 'title', 'summary', 'keywords', 'identifiers']
}
export declare function relayFederation(runtime: ProductRuntime, federation: FederationExchangeV1.SourceService,
  i: { context: FederationExchangeV1.Context; collection: Code; after: string
    canonicalUri(itemId: Id): string }): Promise<{ cursor: string; published: number; complete: boolean }>
```

| Federation member | Product value |
|---|---|
| `item`; `sourceRevision`; `language` | Item identifier; `DiscoveryRecord.revision`; its locale |
| `fields` | `kind`, `title`, `summary`, `keywords`, `identifiers`, as in `DiscoveryRecord` |
| `canonicalUri` | Supplied by the host, which owns public pages |
| `expiresAt` | 24 hours after the answer was qualified |
| `provenance` | `[{ owner: 'product', type: 'item', id, revision }]` |
| Withdrawal `reason` | `withdrawn` |

`sourceChangeId` is derived from the item and revision, so a repeated relay is idempotent. The host runs `relayFederation` as a task and keeps the returned cursor. A record that cannot be confirmed as currently released is not published.

## 5. Permissions

All are scoped to the owning group and, where stated in a grant, one catalogue. `PRODUCT_PERMISSIONS` declares them to Authorisation; the resource is the part before the colon. No permission is public or guest-eligible: public reads are a separate, field-limited path. Only own-proposal access is self-scoped. Permissions are not roles.

| Permission | Allows | Risk |
|---|---|---|
| `product.catalogues:view`; `product.catalogues:manage` | Read; create, configure, transfer and archive catalogues and schema | low; high |
| `product.items:view`; `product.items:edit` | Read non-engineering content, match and validate; draft and submit | low; medium |
| `product.items:approve`; `product.items:retire` | Approve, cancel, withdraw; retire and reactivate | high; high |
| `product.engineering:view`; `product.engineering:edit`; `product.engineering:approve` | Read, draft and approve engineering attributes and eBOMs | medium; medium; high |
| `product.identifiers:manage` | Assign and retire identifiers | medium |
| `product.translations:edit`; `product.translations:approve` | Draft; approve or withdraw translations | low; medium |
| `product.claims:record`; `product.claims:verify` | Record; verify or revoke | medium; high |
| `product.holds:manage` | Place and release holds | high |
| `product.matching:resolve` | Resolve candidates, merge and split | high |
| `product.sharing:manage`; `product.links:manage` | Share out; link and overlay | high; medium |
| `product.proposals:submit`; `product.proposals:decide` | Submit and follow own; decide | low; medium |
| `product.exchange:import`; `product.exchange:export` | Import; export. View does not imply export | high; high |
| `product.sources:manage` | External bindings and authority | critical |
| `product.operations:view`; `product.operations:manage` | Health and exceptions; recovery | low; high |
| `product.records:dispose` | Disposition | critical |
| `product.reports:view` | Report source | medium |

High-risk actions need at least AAL2; critical actions need phishing-resistant authentication within 900 seconds (`assurance-required`). Authority is rechecked at commit, job execution and download. Losing membership, a grant or a share ends access at the next decision. Service identities get only the operations and catalogues they need and can never approve revisions. Engineering content needs its own permission even inside a shared catalogue. Lists and searches apply the access scope before selection, never after. `ProductPermission` is the union of these names.

## 6. Screens

Presentation is optional and uses only §4. Hiding a control never replaces server enforcement. The host owns shell, sign-in, group selection, navigation and public storefronts. `product: { presentation: false }` omits pages and components; `basePath` moves the pages (the API path is `ProductOptions.apiBasePath`).

| Screen | Route | Content and actions | Permissions |
|---|---|---|---|
| Overview | `/products` | Approvals, suggestions, duplicates, holds, expiring claims, failed imports, stale sources; start guide when empty | `items:view`; each row its own |
| Items | `/products/items` | Table or cards, filters and sort kept in the link, identifier or scan box, bulk edit, *New item* | `items:view`; `items:edit` |
| New item | `/products/items/new` | Kind, name and unit first; duplicate check; then template fields | `items:edit` |
| Item | `/products/items/:itemId` | Header with state, version and blocks; tabs Overview, Variants, Parts, Identifiers, Claims, Languages, Used in, Versions | Per tab; `engineering:view` for eBOM |
| Draft editor | `/products/items/:itemId/draft` | Grouped form, findings, variant grid, configuration tester, parts editor; *Send for approval* | `items:edit`; `engineering:edit` |
| Review | `/products/reviews[/:itemId]` | Queue, differences, affected parents and links, date; approve or request changes | `items:approve`; `engineering:approve` |
| Suggestions and duplicates | `/products/proposals[/:proposalId]` | Compare; accept, link, merge, request information, reject | `proposals:decide`; `matching:resolve` |
| My suggestions | `/products/my-proposals` | Submit, amend, withdraw, track | `proposals:submit` |
| Blocks and claims | `/products/assurance` | Place and release blocks; verify claims; expiry list | `holds:manage`; `claims:verify` |
| Sharing and links | `/products/sharing` | Shares, linked items, updates, overlays, transfer | `sharing:manage`; `links:manage`; `catalogues:manage` |
| Import and export | `/products/exchange` | Mapping, row preview, progress, download, sources and authority | `exchange:*`; `sources:manage` |
| Set-up | `/products/setup` | Catalogues, categories, attributes, templates, public visibility; link to Configuration | `catalogues:manage` |
| Operations | `/products/operations` | Health, exceptions, jobs, data requests | `operations:*`; `records:dispose` |

Tabs and actions that do not apply or are not permitted are omitted; a read-only user sees plain values. A new item needs only name, kind and unit. Each view has at most one primary action (*Publish*, *Send for approval*, *Review* or *Edit*). Drafts save as the user types and show *Saved* or *Not saved*; nothing is stored in the browser beyond the open page. Publishing, merging, holding and sharing state their effect before confirmation. Conflicts show newer values and keep the user's edits; unknown outcomes offer *Check status*, never a blind retry. Screens use these words for design terms: *version*, *goes live on*, *parts list* and *contents*, *block*, *suggestion*, *possible duplicate*, *your local details*, *managed by*.

**Components.** Each takes `service` (a `useProduct()` client by default), emits selections and holds no Product rule.

| Component | Properties | Events | Slots |
|---|---|---|---|
| `ProductItemFinder` | `catalogueId?`, `filter?: ItemFilter`, `modelValue?: Id`, `allowCreate?: boolean`, `scanner?: () => Promise<string>`, `locale?` | `update:modelValue(itemId)`, `select(ItemSummary)`, `create(text)` | `result({ item })`, `empty({ text })` |
| `ProductItemSummary` | `reference: ProductReference` or `itemId`, `compact?` | `open(itemId)` | `actions({ view })` |
| `ProductSelector` | `itemId`, `purpose: Code`, `quantity?: Decimal`, `unit?: string`, `modelValue?: Record<string,string>`, `disabled?` | `update:modelValue`, `answer(SelectionAnswer)`, `unavailable(ProductError)` | `unusable({ reasons })` |
| `ProductPartsView` | `itemId`, `structure`, `revisionId?`, `selections?` | `select(itemId)` | `line({ node })` |
| `ProductHoldNotice` | `itemId` or `holds` | `release(holdId)` when permitted | `default({ holds })` |

A component shows loading, nothing-yet, no-matches, denied, unavailable and partial states distinctly and never presents old data as current. Theme Manager tokens and UI primitives only; no private colours, fonts or spacing. Layouts follow container width down to 320 CSS pixels, meet WCAG 2.2 AA, work by keyboard and screen reader, never require dragging, give structures an equivalent table, support reduced motion and right-to-left text.

**Help and messages.** Product ships `help/` topics `product.<context>` (getting started, kinds and forms, variants and configuration, units, identifiers and matching, versions and approval, structures, claims and blocks, sharing and links, suggestions, import, export and sources, retention, recovery, errors) and `i18n/` namespace `product` (`screen.*`, `action.*`, `field.*`, `state.*`, `reason.*`, `unit.*`, `validation.*`, `feedback.*`, `error.*`, `help.*`, `a11y.*`), complete in `en-GB`, with host overrides and fallback by language then `en-GB`. Catalogue content language is independent of interface language; codes and identifiers are never translated. Essential instructions stay on screen without Help.

## 7. Headless surface

A consumer replacing the screens must:

- Resolve the caller and scope on the server and pass no authority from the browser.
- Show partial, restricted, unavailable and time-unqualified answers as such, never as empty or current.
- Keep drafts and live content visibly distinct, and submit the `contentDigest` that was reviewed when approving.
- Reuse the idempotency key after a lost response and offer a status check for `pending` and `unknown`.
- Revalidate before committing anything that depends on an item.
- State the effect before publishing, merging, holding, retiring, sharing or disposing.

Every screen action has a §4 operation; there is no screen-only behaviour.

## 8. You will hit this

- **Identifiers** are canonical lower-case UUIDs, opaque to consumers. A GTIN, SKU or MPN is not a Product identifier: resolve it.
- **Drafts are not consumable.** `getItem` returns only approved content outside `getDraft`; a `proposed` item has `revision: null`.
- **Second person.** Approval is independent by default except in personal catalogues; legal and safety hold release always is.
- **Step-up.** High risk needs AAL2; `sources:manage` and `records:dispose` need recent phishing-resistant authentication.
- **A family is not usable** without a configuration model: select a variant (`variant-required`).
- **Classification.** An item is `virtual` when its kind is `service` or `digital`, or its revision carries a virtual bundle; otherwise `physical`.
- **Hidden means absent.** A private item and a missing one answer alike, including in batches and duplicate errors.
- **Units.** Cross-dimension conversion needs an item conversion; an inexact conversion needs an explicit rounding mode.
- **Public reads** need all of: `product.publication-public-allowed`, the catalogue's `publicEnabled`, and an effective revision with `public: true`. Marking an item public is therefore a content change that is approved like any other.
- **Pinned is not usable.** A pin always reads back until disposal; whether new work may use it is answered only by `validateSelection`.
- **Retry** with the same key and input. A new key after an unknown outcome can duplicate the effect.
- **No configuration, no default.** Settings unavailable disables the affected feature.

## 9. Substitutes, compatibility and acceptance

### 9.1 Substitutes

`createProductSubstitute(options)` returns the `ProductRuntime` surface in memory, for consumer development before the implementation exists. It requires `environment: 'test'` and refuses any operational configuration.

```ts
export declare function createProductSubstitute(options: {
  environment: 'test'; now?: () => Instant; newId?: () => Id
  grants: (caller: Caller, permission: ProductPermission, resource: AccessResource) => boolean
  seed?: { catalogues: readonly Catalogue[]; items: readonly { item: Item; revisions: readonly ContentRevision[]; identifiers: readonly Identifier[] }[]; holds?: readonly Hold[] }
  faults?: (operation: keyof ProductService) => 'none' | 'unavailable' | 'unknown' | 'throttled' | 'time-unqualified'
}): ProductRuntime & { events: readonly ProductEvent[] }
```

A substitute, supplied or written by a consumer, implements the same types, validation, limits, permissions, scope isolation, states and transitions, effectivity by its clock, idempotency, stale revisions, holds, hidden-equals-absent, error codes, `pending`/`unknown` outcomes and expiry. It denies by default, never fabricates identity or assurance, and may simplify matching candidates' order, performance and persistence only. It establishes no other contract, and its results are never evidence of real behaviour. An operation it does not support answers `mode-unavailable`.

```ts
import { createProductSubstitute } from '@nuxt-layers/product/testing'

const product = createProductSubstitute({ environment: 'test', grants: () => false, seed })
const made = product.contextFor(caller, { ownerGroupId })
if (made.ok) {
  const answer = await product.service.validateSelection(made.value, { selections: [
    { item: { itemId }, selections: {}, quantity: '1', unit: 'C62', purpose: 'order' }] })
  // denied: ok, usable false, reasons ['not-found']
}
```

### 9.2 Compatibility

Types, operations, HTTP routes, permissions, error codes, events, export packages, the unit register and schema are versioned together. Adding optional fields, operations, events, codes, reasons or units is compatible; consumers tolerate unknown events and treat unrecognised states and reasons as not usable. Removing, renaming, narrowing or changing meaning needs a new major contract version, a migration note and at least one minor release of deprecation. Migrations preserve identifiers, digests, history and open drafts and jobs, and tolerate the previous version during rolling deployment. The facets of §4.7.1 and §4.7.2 keep their published shapes.

### 9.3 Verification of conformance

An implementation is verified through this contract alone, with real providers:

1. A minimal consumer creates a catalogue, approves a service, a material and a digital item and resolves them after restart.
2. Cross-tenant, parent, child and sibling callers gain nothing through any operation, conflict, match, where-used, cursor, cache, job, export, event replay or error; HTTP refuses as direct calls do.
3. Every operation succeeds only with its permission and assurance; independence holds; public reads expose only public fields of effective public items.
4. Approved content never changes; schedules take effect without a job; pins resolve after supersession, retirement, merge and upgrade.
5. Variant, configuration, unit, identifier, structure, hold, claim, sharing, proposal, import and delivery rules in §4 behave as stated, including concurrent and repeated requests.
6. Each provider absent or failing behaves as §3; lost responses produce one effect; restore keeps holds, withdrawals and erasures.
7. §4.6 targets and limits are measured at the design workload without truncation.
8. Screens pass keyboard, screen-reader, reflow, state and theme checks and owner visual review; headless operation is unaffected when they are absent.
9. One composition, at most 50 host lines, unchanged host source across a compatible upgrade.

No item above has been verified; this is a target contract.
