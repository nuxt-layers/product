# Product — Conceptual design specification

Product defines **what an item is**, independently of whether it is sold, stocked, manufactured or licensed. It owns catalogues, item identities, approved specifications, variants, units, engineering bills of materials, bundle and kit definitions and their revision history. This specification preserves PRO-01–13 (approved 22 November 2026). It defines intended public contracts, not implemented exports or operational readiness.

## 1. Purpose and ownership

Without one product authority, shops, warehouses, factories and finance each keep their own item list, disagree about units and variants, create duplicates and lose what an item looked like when it was ordered or built. Product gives them one catalogue per owner, stable references and immutable approved revisions, natively and without an external product information system.

| User | Outcome |
|---|---|
| Catalogue editor, from a sole trader to a large organisation | Describe items once, with variants, identifiers, units and documents; import many at once; avoid duplicates |
| Engineer | Maintain specifications and engineering bills of materials, see where a component is used and release a change on a date |
| Approver | Review exactly what changed and what it affects before others rely on it |
| Scanner, shop, warehouse or other consuming service | Resolve an identifier or selection to an approved, pinned definition and learn whether it may be used for new work |
| Supplier, seller or inspector | Propose an item or change without gaining control of the catalogue |
| Operator | Recover imports, source deliveries and event relay without reading commercial or design content |

A single person with one catalogue, a few fields and one approval action is a complete use. Categories, attribute definitions, variants, structures, claims, sharing, imports, external masters and presentation appear only when used.

| ID | Requirement |
|---|---|
| PRO-01 | One canonical catalogue covers goods, materials, components, intermediates, consumables, services and digital items, saleable or not |
| PRO-02 | Versioned families, variants, specifications and units |
| PRO-03 | Product is the authority for the engineering bill of materials (eBOM) |
| PRO-04 | Virtual bundles and prepacked kits are distinct definitions; neither creates stock |
| PRO-05 | Matching reports ambiguity and proposals honestly and never merges silently |
| PRO-06 | A native lifecycle with immutable historical revisions |
| PRO-07 | Qualified import and optional external master, without provider dependence |
| PRO-08 | Headless core with optional presentation |
| PRO-09 | Each organisation controls its catalogue; governed sharing uses permissioned, revision-pinned links with local overlays |
| PRO-10 | Product approves engineering changes; Workflow is optional coordination |
| PRO-11 | Compliance claims are attributed evidence; legal interpretation and certification stay with their authorities |
| PRO-12 | Finite and constrained variants with scoped stock-keeping unit (SKU) codes |
| PRO-13 | Canonical meaning, translation workflow and merchandising are separate responsibilities |
| PRO-14 | One operation tells a consumer whether a selection may be used for new work and returns the pinned facts it needs |
| PRO-15 | Product holds, including safety recalls, stop new use without erasing history |
| PRO-16 | External parties contribute through proposals, never direct edits |

| Responsibility outside Product | Owner |
|---|---|
| Stock, lot and serial instances, physical conversions, genealogy, availability | Inventory |
| Execution bill of materials, routings, work orders, production | Manufacturing |
| Inspections, dispositions, physical quarantine | Quality; Inventory |
| Seller offers, condition, listings, marketing copy | Marketplace; Shop |
| Prices, discounts, tax, quotes; cost and valuation | Pricing; Accounting |
| Orders and accepted line obligations; billing and invoices | Order; Billing; Invoice |
| Individually managed equipment and rights | Asset |
| Handling execution and carriage | Warehouse; Logistics |
| Shared vocabularies and semantic reasoning | Metadata |
| File bytes and renditions; translation workflow; publication | Media; Localisation; Publisher |
| Legal interpretation, certification, rights requests | Legal Compliance, qualified issuers, Privacy |
| Identity, sessions, roles, access decisions; approval routing | IAM suite; Workflow |
| Evidence custody, diagnostics, metrics, reports, transport, discovery, external connections | Audit, Logging, Observability, Reporting, Message Queue, Search, Integrations |

Product does not provide price, cost, stock, demand forecasting, computer-aided design, label printing, a barcode allocation authority, a digital product passport registry or a legal compliance verdict. It validates and records identifiers; it does not issue GS1 numbers.

No scope, ownership or interface decision remains open. Rules, records and storage are private to Product. Consumers use only the public contract. Imported data, supplier claims, proposals and caller-supplied scope are untrusted until validated and authorised.

## 2. Functional design and lifecycle

### 2.1 Scope, catalogues and visibility

A **catalogue** belongs to exactly one installation, tenant and owning group, and every Product record belongs to exactly one catalogue. A person uses their personal group; an organisation uses its own group. A group may own several catalogues. The host or caller selects the scope and IAM verifies it; a supplied identifier is never proof of authority. A missing or unverifiable scope is refused; Product never infers a default.

| Context | Rule |
|---|---|
| Public | Only public fields of the effective revision of an item marked public in a public-enabled catalogue may be read without sign-in. The mark is part of revision content and off by default, so publication is approved like any other change |
| Personal | A personal catalogue follows the same rules as any other; its owner may approve their own work |
| Group or organisation | Records need a permission in that exact group. Parent, child and sibling groups inherit nothing |
| Tenant | Records do not cross tenants except through an explicit share or installation publication |
| Platform | Units, identifier schemes and message keys shipped with the release are read-only for all. An operator's reference catalogue is an ordinary catalogue of a designated group. Installation administration grants no access to tenant catalogues |

A catalogue may be **transferred** to another group in the same tenant. A holder of `product.catalogues:manage` in the source offers it and a holder in the target accepts; identifiers and history are unchanged and existing shares are revoked. An offer is `offered`, `accepted`, `declined`, `cancelled` or, after 7 days, `expired`. Moving content between tenants uses export and import. If an owning group or tenant is suspended or closed, writes, new shares and public reads stop, pinned historical reads continue for consumers still authorised by a live link, and authorised export remains available under ADR-0017. When a person leaves a group their records remain the group's.

### 2.2 Catalogue structure

| Element | Rules |
|---|---|
| Category | A tree per catalogue, depth at most 10, no cycles. An item has one primary and up to 10 further categories. A category with items or children cannot be removed, only retired |
| Attribute definition | Stable code, type (text, boolean, integer, decimal, quantity, date, choice, multi-choice, item reference), unit dimension, bounds or choices, classification `public`, `internal` or `engineering`, and optional Metadata term. A used definition's type and dimension never change; narrowing bounds affects only new revisions |
| Item template | A named set of required and optional attribute definitions, defaults and permitted item kinds. Changes apply to later submissions, never to approved revisions |

Categories, definitions and templates are optional. An item without a template carries the core fields and any declared attributes.

### 2.3 Items, variants and configuration (PRO-02, PRO-12)

An **item** is the stable identity that consumers reference. Its kind is `good`, `material`, `component`, `intermediate`, `consumable`, `service` or `digital`, and never changes; a wrong kind is corrected by retiring the item and creating another. Its form is:

- `single`: one definition;
- `family`: shared facts and variant axes (up to 8, for example size and colour); not itself usable for new work unless it has a configuration model;
- `variant`: an item with one parent family and a unique combination of axis values. It inherits the family's facts and may override only fields the family marks as variable.

Variants are created individually or generated from selected axis values with a preview; impossible combinations are never materialised. A family has at most 2,000 variants.

A variant revision pins one family revision. Approving a family revision issues, for the same effective instant, a successor for each active variant; the impact preview lists them. A variant whose overrides no longer validate, or that has its own scheduled revision, is reported and keeps its earlier pin. Open variant drafts are rebased and revalidated.

A **configuration model** on a family describes made-to-order choices: options with typed values, defaults, and rules of the forms *requires*, *excludes* and *allowed combinations*. Evaluation is deterministic and needs no materialised variant. A valid selection has a `configurationKey`, the digest of the revision and the canonically ordered selections. Publication refuses defaults that break a rule and reports any value that cannot appear in a valid configuration; if this cannot be shown within 10,000 evaluated states, the revision records `reachability unverified` and every selection is still checked when used.

Each revision states:

| Group | Content |
|---|---|
| Description | Source locale, name, short and long plain-text description, brand label, optional translations (§2.8) |
| Specification | Attribute values, dimensions, mass, material and handling facts (fragile, hazardous, temperature range) |
| Units and quantity | Base unit, item-specific conversions, minimum, increment, maximum and whether only whole quantities are valid |
| Stock requirements | Tracking requirement `none`, `lot`, `serial` or `lot-and-serial`, expiry tracking and shelf life. These state requirements; Inventory holds instances |
| Packaging | Levels such as each, case and pallet, with contained quantity, gross dimensions and mass, and optional identifier |
| Responsible parties | Manufacturer, importer or responsible person: name, contact and optional Party reference |
| Media and documents | Media references or credential-free HTTPS links with role, order, language and accessible text |

Product never fetches a supplied link.

### 2.4 Units and quantities

The release ships a unit register with code, dimension, exact factor to the dimension's reference unit and UN/CEFACT code where one exists. A catalogue may add named count units such as *box*; each item states how many base units they contain. Conversion within a dimension uses the register; conversion between dimensions needs an explicit item conversion, such as mass per litre. Offset scales such as degrees Celsius are attribute values and are never converted as quantities.

Quantities are exact decimals of at most 18 significant digits and 9 fraction digits. Conversion returns an exact result where possible; otherwise the caller states the rounding mode (`up`, `down` or `half-even`) and precision, and the result says it was rounded. Binary floating-point arithmetic is prohibited.

### 2.5 Identifiers and matching (PRO-05)

An item may carry up to 50 scheme-qualified identifiers and 100 aliases. Internal identifiers are opaque and authoritative.

| Scheme | Rule |
|---|---|
| GTIN (8, 12, 13 or 14 digits, including ISBN-13) | Check digit validated and compared in 14-digit form. At most one item or packaging level per catalogue. Never reassigned |
| SKU | Unique in the catalogue's namespace, compared case-insensitively after Unicode normalisation. Never reassigned. Optional pattern-free allocation: prefix and next number |
| MPN | Qualified by manufacturer name or Party reference |
| Source reference | Qualified by source binding; unique per source |
| Catalogue scheme | Declared name, permitted characters, length and whether unique |

Identifiers belong to the item or one of its packaging level codes and are held outside revisions, each with assigned and retired instants. No item needs a GTIN. A catalogue may allow a duplicate only for non-unique schemes; a refused duplicate names the conflicting item only if the caller may view it.

**Matching** compares a description (identifiers, kind, name, manufacturer, key attributes) with catalogues the caller may reference. Strength is `exact` (same unique identifier and kind), `strong` (manufacturer and MPN, or same normalised name, kind and all key attributes) or `possible` (same kind and similar normalised name). The result is one of:

| Result | Meaning |
|---|---|
| confirmed | Exactly one exact candidate and no conflicting key attribute |
| ambiguous | Several plausible candidates, or a strong candidate only |
| conflict | An identifier matches but kind or a key attribute disagrees |
| none | No candidate the caller may see; a new item may be proposed |
| pending-review | Held for a steward |
| refused | Invalid or not permitted, with a safe reason |

Matching is deterministic and uses no learned model. It never changes an item. Creating an item whose unique identifier or strong candidate exists requires an explicit `distinct` reason.

**Merge** keeps one survivor. The other item becomes `merged`, its identifiers become survivor aliases, and resolving it returns the survivor and the fact of merger; its revisions stay resolvable. Merge needs the same kind and base-unit dimension and lists affected structures first. It may be reversed only while neither item has a newer approved revision; otherwise split. **Split** creates new items and records the mapping; resolving the old item returns all successors for the consumer to choose. Product never rewrites another artefact's records.

An item is classified **virtual** when its kind is `service` or `digital` or its revision carries a virtual bundle, and **physical** otherwise. Consumers that account for stock read this classification, unit conversions and kit components from Product rather than deciding them.

### 2.6 Revisions and item lifecycle (PRO-06, PRO-10)

Content changes happen in a **draft**. An item has at most one open draft; concurrent editing uses expected revision numbers and reports conflicts.

| Revision state | Transitions |
|---|---|
| draft | edit, discard, submit |
| submitted | approve; reject or recall to draft. Content is frozen |
| approved | immutable; effective from a stated instant, now or later |
| superseded | a later revision took effect; remains resolvable |
| cancelled | approved but cancelled before taking effect |
| withdrawn | found to be wrong or unlawful after approval; resolvable with a warning; never becomes effective again |

An item has at most one scheduled revision; approving another first needs its cancellation. Effective periods of one item never overlap. Which revision is effective is derived from the clock at the time of the query, so a delayed job never changes the answer. A new effective instant must not precede the current revision's; history is corrected by a new revision that records what it corrects, never by editing. Withdrawing the current revision leaves no effective revision until another is approved.

| Item state | Meaning and transitions |
|---|---|
| proposed | No revision has been approved |
| active | Has an approved revision. May be retired |
| retired | Not usable for new work; history and identifiers remain. May be reactivated through an approved revision. May name a replacement |
| merged, split | §2.5 |
| disposed | Tombstone only (§2.11) |

Discarding the only draft of a proposed item deletes it and releases its identifiers, as nothing may rely on them.

**Approval.** Submission validates the whole revision and returns every finding. Approval shows differences from the current revision and the structures affected. Independent approval (the approver did not edit or submit) is required by default except in personal catalogues. A change to engineering content also needs `product.engineering:approve`. When a procedure is configured, a qualified Workflow outcome is required as well; it never replaces the permission. Approval binds the submitted content digest: any change returns the revision to draft. Components pinned by a revision must be approved, visible and not withdrawn at approval time.

### 2.7 Structures: eBOM, bundles and kits (PRO-03, PRO-04)

A revision may carry at most one structure of each type:

| Type | Meaning |
|---|---|
| eBOM | Design components of a manufactured item. Design intent only |
| virtual bundle | Items presented or sold together; never stocked as one unit |
| prepacked kit | A stockable item whose content is defined; only Inventory records assembly or breakdown |

Each line has a component item and either a pinned revision or `effective` resolution, a positive quantity and unit convertible to the component's base unit, position, optional effective window, reference designators, scrap allowance for design purposes, `optional` flag, and up to 20 ordered substitutes with their own quantity and conditions. eBOM lines are always pinned; bundles and kits may follow the effective revision where the owner accepts that.

A component may not contain itself directly or through any line or substitute. Depth is at most 20, direct lines 2,000 and expanded nodes 50,000. Cycles are checked transactionally at approval, including concurrent approvals; a structure that follows effective revisions is rechecked when a referenced item gains a new revision, and an approval that would create a cycle or exceed a bound is refused.

**Expansion** returns the structure at a revision or instant, optionally with configuration selections, as levels and aggregated totals, and states where content is withheld or unresolved. Lines the caller may not see are reported as `restricted`, never omitted. **Where-used** lists permitted parents, and reports that further uses exist only as `restricted`, without counts.

### 2.8 Claims, holds and translations (PRO-11, PRO-13, PRO-15)

A **claim** records an assertion about an item or revision: declaration, certificate, test report, material declaration, hazard or safety warning; with scheme, number, issuer, jurisdiction, validity dates, evidence reference and provenance. It is `unverified`, `verified` (an authorised person checked the evidence, not the law) or `revoked`; expiry is derived. Verification records who, when and on what basis. A public claim shows its state and never says *compliant*.

A **hold** has a reason (`safety`, `recall`, `legal`, `quality`, `data` or `administrative`), an item or revision, a plain explanation, optional public notice and an authority reference. It takes effect at commit, makes `validateSelection` refuse new use and is carried on every read. Releasing it needs a reason; legal and safety releases need independent approval. A hold on a component is reported by parents' validation and expansion. Product does not recall stock or notify buyers; Inventory, Order and Shop act on the event and their own records.

A **translation** supplies name, descriptions and accessible media text for one revision and locale, with its own `draft`, `approved` or `withdrawn` state and source attribution. Adding one does not create a product revision or change meaning. Where a translation is missing, the source locale is returned and labelled. Localisation may coordinate the work; Product owns the stored factual translation.

### 2.9 Sharing, links and proposals (PRO-09, PRO-16)

An owner may **share** a catalogue, a category or listed items with a named group at level `reference` (read approved revisions and link), `propose` (also submit proposals) or `copy` (also copy content into the recipient's catalogue). Engineering content is included only when stated. A share may expire and is revocable. It grants nothing by itself: the recipient's actor also needs the permission in the recipient group. It cannot be passed on. A share to another tenant needs installation permission and the recipient's acceptance. It is `offered` (awaiting acceptance), `active`, `declined`, `revoked` or `expired`. A catalogue may instead be published to the whole installation for `reference`, when the installation permits.

A **link** places a source item in the recipient catalogue at a pinned revision. A local **overlay** may add names, descriptions, SKU, categories, internal attributes and media, never changing specification, units, structure, claims or holds; responses distinguish source and local values. A linked item has its own identifier in the recipient catalogue; a reference to it pins both the source revision and the overlay revision. Local aliases take precedence over source aliases when matching in that catalogue. A newer source revision is offered as an update to review and adopt. Source holds and withdrawals apply immediately. After revocation or retention disposal the link is `broken`: new use is refused, and only the snapshot kept at linking (identifiers, revision, name, kind and base unit) remains for historical display.

A **copy** is a new, independent item with provenance to the source revision, without the source's unique GTIN assignments unless the recipient confirms them as theirs.

A **proposal** is a new item, change or concern submitted by a seller, supplier, inspector, sharee or consuming service, identified by the submitter's request reference. It is `submitted`, `needs-information`, `accepted` (creating a draft or link), `matched`, `rejected` or `withdrawn`. Acceptance never approves a revision. Submitters see their own proposal, its outcome and safe reasons only.

### 2.10 Exchange and external sources (PRO-07)

**Import** accepts UTF-8 CSV or JSON up to 10 MiB and 10,000 rows per run. Stages are upload, mapping, preview, apply. Preview classifies each row as create, change, unchanged, ambiguous or rejected, with reasons, and writes nothing to the catalogue. Apply creates drafts or proposals in resumable batches; each row commits once and the manifest reports accepted, rejected and uncertain rows. Cancelling stops between rows and keeps committed drafts. The uploaded file is discarded after staging.

**Export** produces the native versioned JSON package (complete authorised catalogue, including history if selected, with digests), flat CSV, expanded eBOM CSV and Schema.org `Product`/`ProductGroup` JSON-LD of public fields. CSV cells that a spreadsheet could execute are escaped. The native package imports into another installation as drafts or external-source deliveries; approval is never imported.

A **source binding** connects a catalogue, or a category of it, to a supplier, ERP or product information system through Integrations. It is `advisory` (deliveries become proposals) or `authoritative` (the external system is master for mapped fields). Authoritative deliveries create attributed revisions, made effective automatically only if the binding allows it and the change passes every validation; local users may change only overlay fields. Changing authority is an explicit cut-over with mapping preview and new authority number; deliveries under an old number are refused. Deliveries carry source identity and sequence: repeats return the first receipt, stale ones are ignored and conflicts are quarantined. A binding records the data licence and permitted uses, field mapping, origin, authority number and last confirmed exchange. Revoking it stops deliveries and publication; content whose licence requires removal is held for disposition. A silent source is shown as stale after its freshness limit; local records stay readable. Outbound publication of approved revisions is `pending`, `confirmed`, `failed` or `unknown`; unknown outcomes are reconciled with the provider before any repeat.

### 2.11 Concurrency, scheduled work, retention and recovery

Every command carries an idempotency key; a change also carries the expected revision. The record, idempotency receipt and outbox entry commit together. Identical repetition returns the original receipt; reuse with different content is refused. Identifier, SKU and structure invariants are enforced atomically, so competing writers cannot both succeed. Bulk commands report each item and are not atomic across items.

`runDueWork` emits effectiveness and claim-expiry events, advances jobs, expires shares and staging data and applies retention. `relayOutbox` delivers events. Both are bounded, resumable and safe to overlap; missed runs catch up without altering effective results. Jobs are `queued`, `running`, `succeeded`, `partially-succeeded`, `failed`, `cancelled` or `uncertain`, with progress and a manifest. They recheck authority when started and when results are downloaded.

| Record | Retention |
|---|---|
| Approved, superseded and withdrawn revisions | While the item exists, then `product.retention-retired-days` after retirement |
| Rejected proposals, quarantined deliveries, discarded-draft evidence | `product.retention-working-days` |
| Import staging and export files | 24 hours |
| Idempotency receipts | At least 7 days, and as long as their job |

Disposal needs authority, a preview of pinned uses known to Product and no applicable hold. It removes content and leaves identifier, kind, disposal time and reserved unique codes. Consumers keep their own lawful snapshots. Personal data requests redact actor references and personal contact details while preserving design history where law permits. Restore keeps writes and public reads closed until current holds, withdrawals, revocations and erasures are reapplied; derived indexes and projections are rebuilt. An integrity check detects broken references, digest mismatches and overlapping periods, holds affected items with reason `data` and requires operator resolution. The design recovery objectives are at most 15 minutes of data loss and 4 hours to restore service; the host supplies and evidences them.

### 2.12 Capacity and performance

Design workload per installation: 1,000,000 items, 5,000,000 revisions, 100,000 items in one catalogue, 200 concurrent users and 200 resolutions a second. Targets are p95 on the accepted reference environment, excluding external providers.

| Operation | Target or limit |
|---|---|
| Resolve by identifier; validate one selection | ≤150 ms; ≤200 ms |
| Batch of 200 resolutions or validations | ≤500 ms |
| Filtered list page of 100 | ≤500 ms |
| Expansion up to 5,000 nodes | ≤2 s; larger runs as a job |
| Import of 10,000 rows | ≤10 minutes |
| Event available to relay; public cache staleness | ≤5 s after commit; ≤60 s by default |
| Revision size; page size; batch commands | 1 MiB; 200; 200 |

At a limit the request is refused whole with `limit-exceeded` or `throttled`; results are never silently truncated. Quotas apply per tenant so one tenant cannot exhaust shared workers or connections.

### 2.13 Logical information model

Product owns the logical namespace `product`. Every record carries installation, tenant, owning group, catalogue, opaque UUID, revision number, creator and change provenance and UTC instants; effective periods are half-open. Unknown fields are rejected. Name is at most 200 characters, short description 1,000, long description 20,000, attributes 200 per revision.

| Model | Principal fields and integrity |
|---|---|
| Catalogue | code and name unique per group, default locale, public enabled, state `active`, `frozen` or `archived` |
| Category, AttributeDefinition, ItemTemplate | §2.2; codes unique per catalogue |
| Item | kind, form, parent family, axis values, state, replacement, merge or split mapping; axis combination unique per family |
| Revision | item, number, state, effective from, content of §2.3, configuration model, structures, content digest, approval facts, corrected revision |
| Identifier | scheme, normalised value, item or packaging level, assigned and retired instants; uniqueness as §2.5 |
| StructureLine, Substitute | §2.7; pinned component revision belongs to the component |
| Translation, Claim, Hold | §2.8; reference an existing item or revision |
| Share, Link, Overlay | §2.9; link stores source identity, pinned revision and minimal snapshot, with no cross-tenant foreign key |
| Proposal, MatchCase | submitter, request reference, payload, candidates, state, decision; unique per submitter and reference |
| SourceBinding, Delivery, Publication | §2.10; no credentials |
| ImportRun, ExportRun, Job | requester, selection, mapping, manifest, state |
| Receipt, OutboxEntry | operation key and request digest; committed event |

Effective state, expiry, where-used indexes and counts are derived and rebuildable. Media bytes, party facts, vocabulary terms, standing and grants are externally owned references.

## 3. Public interfaces

Interfaces: `item-definition`, `product-revision`, `variant-configuration`, `engineering-bom`, `product-query`, `catalogue-management`, `product-proposals`, `product-exchange`, `product-events`, `product-report-source`, `product-discovery-source`, `product-privacy-custodian`, `product-settings`, `product-operations`, `product-http`, `product-errors`, `product-presentation`, `help-resources`, `internationalisation-resources`. The root `CONTRACT.md` publishes versioned serialisable types, validation schemas, a framework-independent typed service and the HTTP mapping.

### 3.1 Common rules

Each protected call receives a server-established caller context (actor or service, installation, tenant, group, assurance, correlation); clients cannot supply it. Commands take an idempotency key (1–128 safe characters) and, for changes, an expected revision (`If-Match` over HTTP).

A command returns operation identifier, outcome `committed`, `not-committed`, `pending` or `unknown`, value or error, recorded time and retry advice. Reads return value, revision used, `asOf`, completeness (`complete`, `partial` or `unavailable`, with reasons) and source (`own`, `linked` or `external`). Fields are filtered by classification and permission; withheld groups are named as `restricted`.

A **reference** given to consumers is catalogue, item and revision identifiers, plus configuration selections, and for a linked item the overlay revision, where used. Lists use opaque cursors bound to filters, scope and access, valid for 15 minutes. Allowed filters: code, name and identifier prefix, category, kind, form, state, template, up to 10 typed attribute conditions, hold, claim state, source and changed-since. Sorting is by name, SKU, updated or effective time, then identifier. Free-text relevance search uses Search.

HTTP: 200 reads and changes, 201 creation, 202 jobs and pending, 400 invalid, 401, 403, 404 including hidden records, 409 conflict, 412 stale revision, 413 too large, 429 throttled, 503 unavailable. Errors are Problem Details from Error Normalisation.

### 3.2 Typed operations and HTTP

Paths are relative to `/api/product/v1`; permissions omit the `product.` prefix. Direct and HTTP calls enforce identical rules.

| Operations | HTTP | Permission | Input → Output |
|---|---|---|---|
| listCatalogues; getCatalogue | GET /catalogues; /catalogues/:id | catalogues:view | filters → page; catalogue |
| createCatalogue; updateCatalogue; setCatalogueState | POST /catalogues; PATCH /catalogues/:id; POST …/state | catalogues:manage | header or state → catalogue |
| offerTransfer; acceptTransfer | POST /catalogues/:id/transfers; POST /transfers/:tid/acceptance | catalogues:manage in each group | target → transfer |
| listTransfers; declineTransfer; cancelTransfer | GET /transfers; POST /transfers/:tid/decline; …/cancellation | catalogues:manage | → page; state |
| listStructureElements; saveCategory; saveAttributeDefinition; saveItemTemplate; saveIdentifierScheme; retireElement | GET /catalogues/:id/schema; PUT …/categories/:x, …/attributes/:x, …/templates/:x, …/identifier-schemes/:x; POST …/schema/:x/retirement | catalogues:view; catalogues:manage | definition → element |
| getDraft; listPendingDrafts | GET /items/:id/draft; /reviews | items:view; engineering content also engineering:view | → draft and findings; review queue page |
| listItems | GET /items | items:view; none for public | §3.1 filters → page |
| getItem; getRevision | GET /items/:id; /items/:id/revisions/:rid | items:view; none for public | optional asOf → item or revision |
| getHistory; compareRevisions | GET /items/:id/history; /items/:id/comparison | items:view | range or two revisions → timeline; differences |
| resolveReferences | POST /resolutions | items:view; none for public | up to 200 IDs or identifiers, asOf → per-entry result, including merged, split, retired |
| validateSelection | POST /selections/validation | items:view; none for public | up to 200 of reference or item, selections, quantity, unit, purpose → per entry: usable, reasons, pinned reference, descriptor and trade identifiers, unit, increments and unit conversions, physical or virtual classification, tracking and expiry requirement, packaging, kit or bundle components, holds |
| convertQuantity; listUnits | POST /conversions; GET /units | items:view; units need sign-in only | quantity, units, item, rounding → exact result; register |
| evaluateConfiguration | POST /items/:id/configurations | items:view; none for public | partial selections → allowed values, errors, configurationKey |
| createItem; createDraft; editDraft; discardDraft | POST /items; POST /items/:id/drafts; PATCH, DELETE /items/:id/draft | items:edit; engineering content also engineering:edit | content, distinct reason → item or draft with findings |
| generateVariants | POST /items/:id/variants | items:edit | axis values, preview flag → preview or drafts |
| bulkEdit | POST /items/bulk-changes | items:edit | up to 200 items and changes → per-item drafts |
| submitRevision; recallRevision | POST /items/:id/draft/submission; …/recall | items:edit | → state, findings |
| decideRevision | POST /items/:id/draft/decision | items:approve; engineering also engineering:approve | approve with effective instant, or reject with reason → revision |
| previewImpact | POST /items/:id/draft/impact | items:view; engineering:view for structures | → differences, permitted parents, links, holds |
| cancelScheduledRevision; withdrawRevision | POST /revisions/:rid/cancellation; …/withdrawal | items:approve | reason → state |
| retireItem; reactivateItem | POST /items/:id/retirement; …/reactivation | items:retire | reason, replacement → state; reactivation needs an approved revision |
| expandStructure; whereUsed | GET /items/:id/structure; /items/:id/where-used | engineering:view for eBOM; items:view for bundles and kits | revision or asOf, selections, depth → tree and totals, or job; page |
| assignIdentifier; retireIdentifier | POST /items/:id/identifiers; …/:iid/retirement | identifiers:manage | scheme and value → identifier |
| matchItem | POST /matches | items:view | description → §2.5 result |
| listMatchCases; resolveMatchCase | GET /matches; POST /matches/:id/resolution | matching:resolve | → page; link, distinct or refusal |
| previewMerge; mergeItems; reverseMerge; splitItem | POST /merges/preview; POST /merges; POST /merges/:id/reversal; POST /items/:id/split | matching:resolve and items:approve | items and mapping → impact or result |
| listTranslations; saveTranslation; decideTranslation | GET, PUT /revisions/:rid/translations/:locale; POST …/decision | items:view; translations:edit; translations:approve | content → translation |
| listClaims; recordClaim | GET, POST /items/:id/claims | items:view; claims:record | claim → record |
| listAllClaims | GET /claims | items:view | catalogue, state, expiry window → page |
| verifyClaim; revokeClaim | POST /claims/:id/verification; …/revocation | claims:verify | basis → state |
| listHolds; placeHold; releaseHold | GET /holds; POST /holds; POST /holds/:id/release | items:view; holds:manage | scope, reason → hold |
| listShares; setShare; revokeShare; acceptShare | GET, POST /catalogues/:id/shares; POST /shares/:id/revocation; …/acceptance | sharing:manage | recipient, selection, level, expiry → share |
| listIncomingShares; declineShare; listLinks | GET /shares/incoming; POST /shares/:id/decline; GET /links | sharing:manage; links:manage | → page; state |
| createLink; saveOverlay; previewUpdate; adoptUpdate; removeLink | POST /links; PUT /links/:id/overlay; GET /links/:id/update; POST …/adoption; DELETE /links/:id | links:manage | share and item → link |
| copyItem | POST /items/:id/copies | items:edit and a `copy` share | target catalogue → draft item |
| submitProposal; amendProposal; withdrawProposal | POST /proposals; PATCH /proposals/:id; POST …/withdrawal | proposals:submit | request reference and content → proposal |
| listProposals; getProposal | GET /proposals; /proposals/:id | proposals:decide, or own with proposals:submit | → page; status |
| decideProposal | POST /proposals/:id/decision | proposals:decide | accept, match, request information or reject → result |
| previewImport; getImport; applyImport | POST /imports; GET /imports/:id; POST /imports/:id/application | exchange:import and items:edit | file, mapping → report; job |
| startExport; downloadExport | POST /exports; GET /exports/:id/content | exchange:export and view of each selected content | selection, format → job; file |
| listJobs; getJob; cancelJob | GET /jobs; /jobs/:id; POST /jobs/:id/cancellation | originating permission | → progress, manifest |
| listSources; saveSource; changeAuthority; publishToSource | GET, PUT /sources/:id; POST …/authority; …/publications | sources:manage; authority also items:approve | binding or selection → state |
| submitDelivery | POST /sources/:id/deliveries | bound service identity | sequence and records → accepted, duplicate or quarantined |
| getOperation | GET /operations/:id | permission of original operation | → receipt |
| listExceptions; resolveException | GET /exceptions; POST /exceptions/:id/resolution | operations:view; operations:manage and underlying permission | → evidence; safe action |
| getHealth | GET /health | operations:view | → readiness, backlog, source age |
| previewDisposition; executeDisposition | POST /dispositions/preview; POST /dispositions | records:dispose | subject or records, authority → impact; job |
| queryReportSource | GET /report-source | reports:view | measures, period, checkpoint → aggregates or changes |

Server-only, with no HTTP route: `runDueWork` and `relayOutbox` (host or Scheduler workload identity); `getReadiness` and `shutdown` (host); `readDiscoverySnapshot` and `readDiscoveryChanges` (authenticated Search or Federation service); `readCustodyDeclaration` and `applyRightsAction` (authenticated Privacy service). Settings are managed through Configuration only.

**Consumer guarantees.** A returned reference resolves to the same content until disposal. `validateSelection` is a current observation, not a reservation or saleability promise: consumers pin the reference and revalidate before committing. `usable` is false for retired, merged, split, held, withdrawn or not-yet-effective items, broken links, invalid selections or quantities, and whenever a required fact cannot be established. The consumer decides what to do with existing commitments. Consumers never copy Product rules.

### 3.3 Events

Events are `product.<name>`, version 1: item-created, revision-submitted, revision-approved, revision-effective, revision-cancelled, revision-withdrawn, item-retired, item-reactivated, items-merged, item-split, structure-changed, identifier-changed, hold-placed, hold-released, claim-changed, translation-changed, share-changed, link-changed, proposal-changed, match-resolved, delivery-quarantined, publication-changed, job-completed, disposition-completed.

The envelope follows the common event contract: event identifier, type, version, tenant and owning group, aggregate identifier, revision and sequence, effective and recorded times, correlation and causation. Payloads carry references and states only, never descriptions, design content, claims text or contact details. Events are committed to Product's outbox with the change and delivered at least once. Order holds per aggregate. Consumers deduplicate, reread current state and treat no event as permission. Authorised replay is bounded by scope and retention and repeats no effect. Without Message Queue the outbox is retained and consumers use changed-since queries.

Product treats no inbound event as authority. Group closure, source changes and hold instructions are checked through their owners when used.

### 3.4 Errors

Product publishes an Error Normalisation schema 1 catalogue with source `product`; each code is `product.<code>` with message key `product.error.<code>`. Retry is `no` unless shown; failures are known not committed unless the code says otherwise.

| Codes | Category; retry | Meaning, recovery and disclosure |
|---|---|---|
| invalid-request, invalid-identifier, invalid-unit, invalid-quantity, invalid-configuration, invalid-structure, structure-cycle, attribute-invalid, limit-exceeded, import-invalid | invalid | Correct the named safe field or row |
| unauthenticated, assurance-required | unauthenticated; conditional | Sign in or reauthenticate |
| forbidden, scope-invalid | forbidden | Not permitted in this context |
| not-found | not_found | Absent and hidden records give the same response |
| stale-revision, idempotency-conflict, invalid-transition, separation-required, duplicate-identifier, duplicate-candidate, component-unavailable, incompatible-merge, authority-external, authority-superseded | conflict | Reload, compare, choose or use another approver |
| no-effective-revision, item-retired, item-held, link-broken, share-ended | conflict | New use refused; history remains |
| throttled | throttled; conditional | Wait as advised |
| dependency-unavailable, clock-unavailable, storage-unavailable, audit-required, mode-unavailable, source-unavailable | unavailable; conditional | No effect; retry the same request after recovery |
| outcome-unknown | unavailable; no | Read the operation; do not use a new key |
| integrity-failed | internal | Affected item held for operator review |
| internal-error | internal; unknown | Safe correlation reference only |

Batch operations return errors per entry. Unexpected and malformed provider errors map to `dependency-unavailable` or `internal-error` at the adapter. Errors never carry another tenant's data, candidate names the caller cannot see, design content, provider text or stack traces.

## 4. Roles, permissions and data protection

Apply ADR-0003, ADR-0005, ADR-0017, ADR-0018 and ADR-0020, the Identity and Access, Security and Privacy Standards and Installation Architecture. IAM establishes identity, session, assurance, membership and decisions; Product enforces them on every operation, job, export, event replay and disclosure and also checks its own facts (catalogue owner, share, link, classification, state). If identity or a decision cannot be established, refuse; only public reads continue. Lists and searches use Authorisation's access scope before selecting records, never after.

### 4.1 Permissions

All are prefixed `product.`, scoped to the owning group and, where stated, one catalogue, and declared to Authorisation.

| Permission | Allows | Risk |
|---|---|---|
| catalogues:view; catalogues:manage | Read; create, configure, transfer and archive catalogues and schema | low; high |
| items:view; items:edit | Read non-engineering content, match and validate; draft and submit | low; medium |
| items:approve; items:retire | Approve, cancel, withdraw; retire and reactivate | high; high |
| engineering:view; engineering:edit; engineering:approve | Read, draft and approve engineering attributes and eBOMs | medium; medium; high |
| identifiers:manage | Assign and retire identifiers | medium |
| translations:edit; translations:approve | Draft; approve or withdraw translations | low; medium |
| claims:record; claims:verify | Record; verify or revoke | medium; high |
| holds:manage | Place and release holds | high |
| matching:resolve | Resolve candidates, merge and split | high |
| sharing:manage; links:manage | Share out; link and overlay | high; medium |
| proposals:submit; proposals:decide | Submit own; decide | low; medium |
| exchange:import; exchange:export | Import; export | high; high |
| sources:manage | External bindings and authority | critical |
| operations:view; operations:manage | Health and exceptions; recovery | low; high |
| records:dispose | Disposition | critical |
| reports:view | Report source | medium |

Settings use Configuration's permissions for the `product` namespace. Permissions are not roles; organisations assign them. Typical bundles are viewer, editor, engineer, approver, data steward, safety officer, contributor, operator and consuming service. Only own-proposal access is self-scoped. No permission is guest-eligible: public reads are a separate, field-limited path. Delegation follows Authorisation and never crosses tenants. Service identities receive only the operations and catalogues they need and cannot approve revisions.

High-risk actions require at least AAL2; critical actions require phishing-resistant authentication within 900 seconds. Authority is rechecked at commit, job execution and download. Losing membership, a grant or a share ends access at the next decision.

### 4.2 Disclosure, privacy and security

- Treat unpublished designs, eBOMs, supplier references and source mappings as confidential. Engineering content needs its own permission even inside a shared catalogue.
- Prevent inference across catalogues and tenants through search, matching, identifier conflicts, where-used, counts, timings, cursors, caches and errors.
- Personal data is limited to actor references and business contact details of responsible parties; advise business contacts. Do not build behaviour profiles. Privacy supplies rights and purpose instructions, Legal Compliance retention and holds; Product reports the actual result.
- Validate all input with closed schemas and size, depth and rate limits; store text as plain text and encode on output; parse CSV and JSON safely; never evaluate formulae, scripts or caller regular expressions; fetch no caller-supplied URL.
- Protect public reads against scraping and enumeration with unguessable identifiers, quotas and short public caching.
- Encrypt in transit and at rest; use Cryptographic digest profiles. Secrets come from the host and never appear in records, settings, events, errors or logs.
- Apply OWASP ASVS 5.0 Level 2 and relevant Level 3 controls to approval, sharing, source authority and disposal. No certification is claimed.

### 4.3 Audit, logging and measures

**Audit.** Evidence types are `product.` catalogue-created, catalogue-changed, catalogue-transferred, schema-changed, revision-approved, revision-rejected, revision-cancelled, revision-withdrawn, item-retired, item-reactivated, identifier-changed, items-merged, merge-reversed, item-split, claim-verified, claim-revoked, hold-placed, hold-released, share-changed, link-changed, engineering-read, data-imported, data-exported, source-changed, authority-changed, publication-requested, disposition-executed, access-denied and separation-refused. Each records producer, actor or service and assurance, tenant, group and catalogue, action, target and revision, outcome, reason code, time and correlation, without design content or contact details. `engineering-read` covers eBOM expansion and engineering export, not ordinary field display. High and critical changes are refused when evidence cannot be accepted or durably queued; other events commit an outbox assertion and retry, refusing further audited changes at the backlog limit. Audit owns custody and access to evidence.

**Logging.** Codes are `product.` request-refused, validation-failed, conflict, dependency-failed, delivery-quarantined, import-failed, job-failed, relay-delayed, source-stale, integrity-failed, settings-invalid, throttled and internal-error. Expected refusals are info, degradation and suspicious refusals warning, failed work and integrity faults error. Fields are operation, outcome, error code, duration, counts, opaque scope reference and correlation. Never log request bodies, names, descriptions, identifier values, design content or contacts. Logging failure never changes an outcome or reports itself recursively.

**Signals** for Observability: rate, latency and errors by operation; job and outbox backlog; source age; quarantine count; dependency state. No catalogue content.

**Report source.** Items by kind and state; pending approvals and their age; change and approval times; missing required data, translations and identifiers; duplicate candidates; active holds; claims near expiry; import and source outcomes. Dimensions are period, catalogue, category, kind and source within one owning group. Figures state cut-off and completeness and are at most five minutes behind commitment. Reporting owns report definitions, presentation and export.

**Discovery source.** For Search, publish approved, effective, explicitly permitted fields with source revision, locale, audience and change cursor. Withdrawals, holds, retirement and access narrowing are published immediately; opening a result rechecks Product. Drafts and engineering content are never contributed.

## 5. Dependencies and composition

| Dependency | Public contract | Applicability | Behaviour when missing or failing |
|---|---|---|---|
| IAM Integration | caller-resolution, access-decision-port | Protected operations | Refuse; public reads continue |
| Authentication; Authorisation | authentication-assertion; access-decision, access-scope-query | Protected operations | Refuse; public reads continue |
| Identity | standing-query | Scope, sharing, transfer | Refuse changes and new disclosure that need standing |
| Clock | current-time, temporal-validation | All modes | Refuse writes and as-of-now answers; reads of a pinned revision continue with `time unqualified`, public reads stop |
| Configuration | setting-declaration, effective-settings | All modes | Affected features not ready |
| UUID Generator; Cryptographic | generate-uuid, validate-uuid; content-digests | All modes | Refuse new records and approvals |
| Error Normalisation | normalise-error | All modes | Safe internal fallback |
| Audit | evidence-intake | Durable modes | As §4.3 |
| Persistence | Transactional PostgreSQL-compatible store with separate migration and runtime roles, supplied by the host | All modes | Not ready; never substitute temporary storage |
| Media | media-reference-admission, media-delivery | Stored files | HTTPS links only; existing references shown as unavailable |
| Workflow | approval-outcome | Configured procedures | Affected approval held |
| Integrations | connection-management, provider-operation | External sources | Local catalogue continues; deliveries and publications wait |
| Message Queue | message-handoff | Event delivery | Outbox retained |
| Scheduler | schedule-registration | Unattended due work | Host invokes due work; derived effectiveness stays correct |
| Metadata | classification-assignment | Shared vocabulary terms | Local categories and attributes continue; new term assignments unavailable |
| Localisation | translation-request | Coordinated translation | Editors enter translations directly |
| Legal Compliance | qualified-constraint, hold-instruction | Regulated publication, retention, holds | Affected publication or disposal held |
| Privacy | disclosure-constraint, retention-coordination | Coordinated rights handling | Native authorised disposition; coordination pending |
| Export | render-document | Datasheets | JSON, CSV and on-screen views remain |
| Notifications | notice-intake | Review, proposal and update notices | Queues show the work |
| Caching | cache-read, cache-write, cache-invalidation | Acceleration | Read the store |
| Logging; Observability | diagnostic-intake; signal-intake | Diagnostics | Product continues |
| UI; Theme Manager | component-library; effective-theme | Presentation | Headless unaffected |

No commercial entitlement or usage charge applies: limits are technical, and a host that restricts features does so through its own governed policy. Search, Reporting, Federation and Help consume Product contributions and are not runtime dependencies. Caches are keyed by installation, scope and audience; only immutable revision content and public projections are cached, never access decisions. Holds, withdrawals, revocations and state are read authoritatively or invalidated at commit, and unreliable invalidation disables caching.

**Consumers.** Product calls none of them; all use public contracts and pinned references.

| Consumer | Uses and boundary |
|---|---|
| Inventory, Warehouse, Logistics | Identifier resolution, units, tracking requirements, packaging, handling, kit structures. They own stock and execution |
| Manufacturing | Pinned revisions and eBOM expansion; proposals for design change. Running work keeps its pinned revision |
| Quality | Specifications, tolerances and revisions; findings arrive as proposals. Dispositions stay with Quality |
| Marketplace | matchItem, proposals and approved references. Offers, condition and listings stay with Marketplace |
| Shopping Basket, Checkout, Order, Subscription | validateSelection, evaluateConfiguration, pinned descriptors. Product never imports their lines or obligations; a stale or unknown answer cannot be treated as sellable |
| Pricing | Item, variant, unit and bundle facts, never amounts |
| Shop, Publisher, SEO | Public fields, approved media and structured data. Publication and price display are theirs |
| Asset, Accounting, Billing, Invoice | Model and historical descriptor references; no financial or unit-specific state |
| Reviews | Item identity, visibility and lifecycle; ratings never enter Product |

Cooperation that would make a dependency cycle is resolved by the consumer calling Product or a host subscribing to events; Product gains no reverse dependency.

Composition follows ADR-0012 and the Composition Standard: one documented operation and no more than 50 host lines. The host supplies persistence, trusted context, provider ports, workload identities and route placement. Product contributes migrations, permission, setting, error, evidence and log definitions, events, routes, screens, help and messages declaratively. Initialisation validates schema version, migrations, providers, unit register and settings and reports readiness per mode; `dependencies ready` is not `catalogue populated`. Shutdown stops intake, checkpoints work and releases connections. Restart recovers jobs and outbox. Maintenance may stop writes while reads continue.

The core is framework-independent TypeScript; Nuxt integration is separable. Required source code must be public and free for commercial use under MIT, Apache-2.0, BSD-3-Clause or the PostgreSQL Licence; open-core or restricted editions are excluded. Minimum suggested libraries, subject to current licence, security and compatibility review: [decimal.js](../../../RESOURCES.md#decimaljs) for quantities, [Zod](../../../RESOURCES.md#zod) for validation, [@dagrejs/graphlib](../../../RESOURCES.md#dagrejsgraphlib) for bounded graph checks. No second product, graph or search store is required.

**Compatibility.** Contracts, events, export packages, unit register and schema are versioned. Additive optional fields are compatible; consumers tolerate unknown event types. Changed meaning needs a new major version, a documented transition and at least one minor release of deprecation. Migrations preserve identifiers, digests, history and outstanding drafts and jobs, and tolerate the previous version during rolling deployment. A unit factor never changes under the same code.

### 5.1 Configuration

Product declares these settings under `product.` to Configuration. Precedence is mandatory legal and security floors, installation limits, tenant, then owning group or catalogue; a narrower scope may only tighten. Changes are authorised, validated together, versioned and audited by Configuration and apply to new operations. Approved revisions and pinned references never change. A missing or invalid setting disables its feature and never loosens a limit. No setting holds a secret; connections belong to Integrations.

Each key is `product.` followed by the name below, in the form Configuration accepts.

| Setting | Type and default | Constraints and scope |
|---|---|---|
| approval-independent | boolean, no declared default; absent means false for a personal catalogue, otherwise true | Tenant may require it everywhere; safety and legal hold release always independent |
| approval-procedure-ref | reference, none | Group or catalogue; needs Workflow |
| publication-public-allowed | boolean, false | Installation, tenant; catalogue must also enable it |
| sharing-cross-tenant-allowed; sharing-installation-allowed | boolean, false | Installation |
| catalogue-maximum-per-group | integer, 20 | 1–100; installation, tenant |
| catalogue-maximum-items | integer, 100,000 | 1–1,000,000; installation, tenant |
| catalogue-required-locales | BCP 47 list, empty | At most 20; catalogue; checked at approval |
| identifiers-sku-prefix | text, empty | ≤20 safe characters; catalogue |
| import-maximum-rows | integer, 10,000 | 100–100,000; installation |
| sources-maximum-staleness-seconds | integer, 86,400 | 60–2,592,000; binding |
| sources-auto-approve | boolean, false | Authoritative binding only |
| public-maximum-age-seconds | integer, 60 | 0–300; catalogue |
| retention-retired-days | integer, 3,653 | 365–36,525; tenant; qualified rules must confirm before production |
| retention-working-days | integer, 365 | 30–2,192; tenant |
| evidence-maximum-backlog | integer, 10,000 | 100–1,000,000; installation |

### Quality cooperation

Provide the approved revision and explicit source-owned technical specification/criterion, unit, limits and binding floor evidence for the exact item and revision. Use getRevision and validateSelection; the Quality-specific projection is additive when the selected evidence is not already exposed. Quality alone owns the inspection method, sampling and verdict. The canonical minimum exchange shape, source mapping, failure semantics and independent acceptance obligations are in [Quality — qualified cross-owner exchange](../quality/capability-record.md#qualified-cross-owner-exchange-compatibility-1). This is conditional information exchange under the existing ownership and public interface families, not a required runtime dependency, new permission or change to an existing consumer contract.

## 6. Presentation, help and internationalisation

Presentation is optional and uses only the public operations; hiding a control never replaces server enforcement. The host owns shell, sign-in, group selection, navigation placement and public storefronts. Suggested base route `/products`, configurable.

### 6.1 Experience principles

- **Start small.** A new item needs a name, kind and unit. Everything else appears when the user adds it or a template requires it.
- **One obvious next step.** Each view has at most one primary action, chosen by state and permission: *Publish*, *Send for approval*, *Review* or *Edit*.
- **Say what will happen.** Publishing, merging, holding and sharing state their effect in a sentence before confirmation.
- **Never lose work.** Drafts save as the user types, show *Saved* or *Not saved*, and resume where left.
- **Familiar words.** Screens, messages and Help use the same everyday terms, with specialist terms as secondary text where the trade uses them:

  | Design term | On screen |
  |---|---|
  | revision; effective instant | version; *goes live on* |
  | eBOM; structure | parts list; *contents* for bundles and kits |
  | hold | block |
  | proposal | suggestion |
  | match case | possible duplicate |
  | overlay | your local details |
  | external-source authority | *managed by* (source name) |
- **Explain in place.** Unfamiliar fields carry one line of guidance and an example; a disabled action says why.

### 6.2 Visual design

Apply UX-01–12 and the [shared visual language](../../standards/presentation-standard.md#22-shared-visual-language), with the accepted Configuration workspace as the reference for forms and Logging for lists. Use Theme Manager tokens and shared UI primitives only; define no private colours, fonts or spacing. Every screen has one rounded workspace:

```text
Products › Catalogue › Trail jacket                      [host group switcher]
Trail jacket   SKU TJ-100 · Good · family          (Active) (Draft: 3 changes)
Overview | Variants | Parts | Identifiers | Claims | Languages | Used in | Versions
[section tools: search, filter]                              [Primary action]
------------------------------------------------------------------------------
main content (form, table or tree)        | context panel: image, warnings,
                                          | checklist, scheduled change
------------------------------------------------------------------------------
Saved just now                                        [Discard]  [Send for approval]
```

| Element | Treatment |
|---|---|
| Hierarchy | One page title, one metadata line, plain section headings; cards only group related content and are never nested |
| Navigation | Section list: Overview, Items, Reviews, Suggestions, Blocks and claims, Sharing, Import and export, Set-up, Operations; only permitted sections; icon and label with a current-page indicator |
| Density | Comfortable for forms; compact for catalogue, parts and import tables, following the user's preference |
| Images | A fixed square thumbnail that never crops content; a neutral kind icon when there is none, so rows do not move |
| Numbers | Tabular figures aligned on the decimal point, each with its unit |
| Actions | One filled primary; secondary outlined; tertiary as text; destructive in danger style, worded with its effect (*Retire item*) |
| Differences | Old and new side by side, marked *Added*, *Removed* or *Changed* in words as well as tone |
| Motion | Brief, only to show where content came from; none under reduced motion |
| Empty states | Icon, one sentence on what belongs here and the first permitted action |

| Status badge | Tone and icon |
|---|---|
| Draft, Proposed | neutral, pencil |
| Waiting for approval, Scheduled, Offered | information, clock |
| Active, Verified, Healthy | success, tick |
| Expiring, Update available, Out of date, Needs information | warning, triangle |
| Blocked, Withdrawn, Failed, Link broken, Conflict | danger, stop |
| Retired, Merged, Superseded, Expired | muted, archive |
| Unknown outcome | warning, question mark, with *Check status* |

The catalogue, and a single item in a narrow container:

```text
Items                                                              [New item]
[Find by name, code or scan        ] [Filters (2)] [Saved views] [Columns]
Kind: Good ×   State: Draft ×                                      Clear all
[ ] image  Name              SKU      Kind   State            Updated
[ ] ▢      Trail jacket      TJ-100   Good   Active · Draft   today
[ ] ▢      Jacket zip 60 cm  ZIP-60   Part   Blocked          2 days ago
2 selected: [Edit fields] [Export]                               [Load more]
```

```text
‹ Items                    ⋯
▢  Trail jacket
   TJ-100 · Active · Draft
[Section: Overview      ▾]
Needs: 1 translation        ›
Name  ______________________
Description  _______________
Saved just now
[Send for approval]
```

Forms are a single readable column in labelled groups: labels above fields, optional fields marked *(optional)*, units shown inside quantity fields, guidance below the label and errors below the field. Long names and codes wrap or are shown in full on focus, never cut without access to the whole value.

Badges are passive. Light, dark and high-contrast modes come from the theme. Layout follows container width: wide has the context panel beside the content; medium moves it below the header; narrow has one column, tables become cards led by image, name and state, filters open in a drawer, section navigation becomes a labelled menu and the save bar stays reachable without covering the focused field.

### 6.3 Screens

| Screen and route | Content and actions | Permissions |
|---|---|---|
| Overview `/products` | Work needing attention: approvals, proposals, duplicates, holds, expiring claims, failed imports and stale sources; start guide when empty | items:view; each row its own |
| Items `/products/items` | Table or cards with image, name, SKU, kind, state, revision, warnings; §3.1 filters, sort, saved in the link; identifier or scan box; bulk edit; *New item* | items:view; items:edit |
| New item `/products/items/new` | Kind, name and unit first; match check before saving; then template fields | items:edit |
| Item `/products/items/:id` | Header with state, revision and holds. Tabs: Overview (description, attributes, images, packaging), Variants, Parts, Identifiers, Claims, Languages, Used in, Versions (timeline and comparison) | Per tab; engineering:view for eBOM |
| Draft editor `…/:id/draft` | Grouped form, findings linked to fields, variant grid, configuration tester, parts editor with keyboard reordering and item finder; *Send for approval* | items:edit; engineering:edit |
| Review `/products/reviews[/:id]` | Queue; before-and-after differences, affected parents and links, scheduled date; approve or request changes | items:approve; engineering:approve |
| Suggestions and duplicates `/products/proposals[/:id]` | Candidates side by side with the deciding facts; accept, link, merge, request information, reject | proposals:decide; matching:resolve |
| My suggestions `/products/my-proposals` | Submit, amend, withdraw and track | proposals:submit |
| Blocks and claims `/products/assurance` | Place and release blocks; verify claims; expiry list | holds:manage; claims:verify |
| Sharing and links `/products/sharing` | Outgoing and incoming shares, linked items, available updates, overlays, transfer | sharing:manage; links:manage; catalogues:manage |
| Import and export `/products/exchange` | Import mapping and row preview, progress, export selection and download, sources and authority | exchange:*; sources:manage |
| Set-up `/products/setup` | Catalogues, categories, attributes, templates, public visibility; settings link to Configuration | catalogues:manage |
| Operations `/products/operations` | Health, exceptions, jobs, data requests | operations:*; records:dispose |

Tabs that do not apply to an item's kind or form, or that the user may not see, are omitted. Someone who may only read sees the same layout with plain values, not disabled fields.

### 6.4 Key components

| Component | Behaviour |
|---|---|
| Item finder | One box that accepts a name, code or typed or scanner-entered identifier; results show thumbnail, name, SKU, kind and state; an exact identifier opens the item; no result offers *New item* with the text carried over. Camera scanning appears only where the host supplies it |
| New item | Three fields, then live *Possible duplicates* beside the form; choosing to continue asks why it is different |
| Variant grid | Pick axes and values, see the count before generating; a two-axis matrix or a list for more; bulk fill down and paste, with each rejected cell explained |
| Configuration tester | Choices in order; impossible values stay visible, disabled, with the rule that excludes them |
| Parts editor | Indented tree and table in one: add by item finder, type quantity and unit, move with buttons or keys; totals beneath; substitutes expand under their line; restricted and unresolved lines are labelled |
| Readiness checklist | In the context panel: missing fields, translations and approvals, each linking to its field; publishing is available when complete |
| Review view | Plain summary of changes, then differences; affected parents, variants, links and holds; *Approve* or *Request changes* with a comment |
| Block notice | A persistent banner giving reason, date, public wording and who can release it |
| Images and documents | On Overview: choose or drag files where Media is composed, using its upload experience, otherwise add an HTTPS link; set the main image and order with buttons or dragging; prompt for alternative text beside each image |
| Bulk edit | Select items, choose fields, see current and new values and which items will be skipped and why, then create drafts; results link to each draft |
| Saved views | Named filter, sort and column choices held in the link; kept as a user preference only where the host supplies one |
| Help panel | Opens beside the task at the current screen or field without losing entries |
| Import mapper | Column-to-field matching with suggestions and sample values; row results filterable by create, change, ambiguous and rejected, with a downloadable error file |

Embeddable components are item finder, item summary, variant and configuration selector, parts view and block notice. Each uses an authorised service binding, emits selection events and contains no Product rules.

### 6.5 Journeys

| Journey | Steps and operations |
|---|---|
| First item | Empty overview explains three steps: name the catalogue (createCatalogue), add the item (matchItem, createItem), *Publish* (submitRevision, decideRevision, confirmed once where self-approval applies) |
| Variants | Choose axes, preview, generate, fill the grid, send (generateVariants, editDraft, submitRevision) |
| Engineering change | Edit item, change parts, see impact, send; approver picks a date (createDraft, editDraft, previewImpact, decideRevision) |
| Block and release | State reason and wording, see affected parents, confirm; release with independent approval (placeHold, releaseHold) |
| Resolve a suggestion or duplicate | Compare side by side, then accept, link, merge or reject (decideProposal, resolveMatchCase, previewMerge, mergeItems) |
| Share and adopt | Choose items, recipient and level; recipient links and later reviews updates (setShare, createLink, previewUpdate, adoptUpdate) |
| Import | Choose file, map, preview, apply, review drafts (previewImport, applyImport, getJob) |

**Efficient repeat work.** *Copy as new item* opens the new-item form prefilled, without identifiers, SKU, claims or approvals. *Save and add another* keeps kind, unit and category. After review or duplicate decisions the next queued entry opens. Typing changes can be undone before sending, and *Discard draft* names what will be lost. Keyboard shortcuts cover find, new item, save and next or previous queue entry; they are listed in Help, can be turned off and never override browser or assistive-technology keys.

Journeys longer than one step show progress, keep entries on moving back and resume from the draft. Lists keep search, filters, sort and position on return.

**States and feedback.** An action acknowledges input within 100 ms; loading longer than 300 ms shows placeholders in the final layout. Distinguish *nothing yet* from *no matches* (with *Clear filters*), denied, unavailable and partial, and say what still works; never present old figures as current. Validation appears on leaving a field and on submit, beside the field, with how to fix it and a linked summary. Saving and publishing show progress and cannot be repeated; success says what changed and when it takes effect. Conflicts show the newer values and keep the user's edits. Unknown outcomes offer *Check status*, never blind retry. Irreversible actions confirm the named item, effect and what will not change, with focus on the safe choice. Draft and live content are visibly distinct. If the connection drops, entries stay on the open page marked *Not saved* and are saved against the expected revision when it returns; if sign-in expires, they are kept on the page, hidden until the same person signs in again. Nothing is stored in the browser beyond the open page. Scope or access changes clear protected content and explain why.

Meet WCAG 2.2 AA: every journey works by keyboard and screen reader, structures have an equivalent accessible table, reordering never requires dragging, results are announced without moving focus, targets are at least 44 × 44 CSS pixels where possible and layouts reflow to one column without horizontal page scrolling. Unsaved changes prompt before leaving. Layouts accommodate text a third longer than English and right-to-left direction. No design content or contact appears in page titles or URLs.

### 6.6 Help and internationalisation

**Help.** Product owns native help under ADR-0011, contextual to screens, fields and error codes and filtered by permission: getting started, kinds and forms, variants and configuration, units, identifiers and matching, revisions and approval, structures, claims and holds, sharing and links, proposals, import, export and sources, retention, recovery and errors. The root `CONTRACT.md` and developer documentation give independent examples for resolution, selection validation, proposals, events, idempotency and uncertainty. Essential instructions remain on screen without Help.

**Internationalisation.** The `product` message namespace supplies all labels, statuses, reasons, confirmations, errors and accessible announcements, initially `en-GB`, in families `screen.*`, `action.*`, `field.*`, `state.*`, `reason.*`, `unit.*`, `validation.*`, `feedback.*`, `error.*`, `help.*` and `a11y.*`, with typed bounded parameters and whole translatable patterns. Negotiate BCP 47 locales with language then `en-GB` fallback, host overrides and right-to-left layout. Format numbers, quantities and dates with CLDR without changing stored values or units. Catalogue content language and interface language are chosen independently; identifiers and codes are never translated.

### 6.7 Standards and legal constraints

Use [GS1 GTIN](../../../RESOURCES.md#gs1-global-trade-item-number) rules for trade identifiers where applicable, [UN/CEFACT Recommendation 20](../../../RESOURCES.md#uncefact-recommendation-20) unit codes for exchange, [Schema.org Product](../../../RESOURCES.md#schemaorg-product) and [ProductGroup](../../../RESOURCES.md#schemaorg-productgroup) for structured export, [BCP 47](../../../RESOURCES.md#bcp-47-2) locales and ISO 8601 time. ISO 80000 quantities, ISO/IEC 11179 attribute definitions, ISO 8000 data quality and ISO 10007 configuration management inform the design. GS1 Global Data Synchronisation Network and Digital Link, ISO 10303 (STEP), IEC 61360 and IEC 82474 are conditional exchange profiles, not native formats. Sector profiles (for example food, medical, chemical, construction or batteries) are activated by qualified configuration, never assumed. No conformance is claimed without evidence.

Applicability depends on product, market and role and is determined by Legal Compliance and qualified advisers. Relevant examples are the [EU General Product Safety Regulation](../../../RESOURCES.md#eu-general-product-safety-regulation-eu-2023988) (identification, responsible operators, traceability and recall), the [EU Ecodesign for Sustainable Products Regulation](../../../RESOURCES.md#eu-ecodesign-for-sustainable-products-regulation-eu-20241781) (product-specific digital passports), the [EU Product Liability Directive 2024/2853](../../../RESOURCES.md#eu-product-liability-directive-20242853) (software is a product) and the [UK Product Regulation and Metrology Act 2025](../../../RESOURCES.md#uk-product-regulation-and-metrology-act-2025) with its secondary legislation; Great Britain and Northern Ireland may differ. Product supplies attributable identity, operator, claim, hold and history facts so that the responsible party can comply. Data protection duties apply as in §4.2.

## 7. Acceptance criteria

| ID | Gate | Outcome | Acceptance condition |
|---|---|---|---|
| A01 | G2 | Complete contract | Every operation, model, permission, error, event, evidence type, setting, screen, help topic and message family exists and agrees with the root contract; no placeholder or private dependency |
| A02 | G3 | Independent use | A minimal consumer, from `CONTRACT.md` alone and without optional providers, creates a catalogue, approves a service, a material and a digital item and resolves them after restart |
| A03 | G3 | Isolation | Cross-tenant, parent, child and sibling callers gain nothing through any operation, identifier conflict, match, where-used, cursor, cache, job, export, event replay or error; direct HTTP calls are refused identically |
| A04 | G3 | Permissions | Every operation succeeds only with its declared permission and assurance; editors cannot approve their own work where independence applies; public reads expose only public fields of effective public items |
| A05 | G3 | Revisions | Approved content cannot change; scheduled revisions take effect at the stated instant without a job; pinned references resolve after supersession, retirement, merge and upgrade |
| A06 | G3 | Variants and configuration | Duplicate axis combinations and rule-breaking selections are refused; identical selections give the same key; a 2,000-variant family meets its limits |
| A07 | G3 | Units and identifiers | Exact conversions, explicit rounding, refused cross-dimension conversion, GTIN check-digit and concurrent duplicate SKU cases behave as specified |
| A08 | G3 | Structures | Direct, indirect, substitute and concurrent cycles are refused; expansion totals are exact; restricted lines are labelled |
| A09 | G3 | Holds and claims | A component hold makes parents' validation refuse; release needs authority; expired and revoked claims are never shown as current |
| A10 | G3 | Sharing and proposals | Links stay pinned until adoption; revocation breaks new use and keeps only the snapshot; a proposal never changes approved content |
| A11 | G3 | Exchange | Repeated, stale, conflicting and interrupted imports and deliveries give truthful manifests without duplicate effect; a native export imports as unapproved drafts |
| A12 | G3 | Failure and recovery | Each dependency absent or failing behaves as §5; lost responses yield one effect; restore keeps holds, withdrawals and erasures applied |
| A13 | G3 | Performance | §2.12 targets and limits are measured at the design workload without truncation |
| A14 | G3 | Accessible presentation | Every §6 journey passes keyboard, screen-reader, reflow, state and theme checks with visual approval; headless mode is unaffected when presentation is absent |
| A15 | G4 | Real integration | With real IAM, store and Audit, and each selected provider, an engineering change and a catalogue-to-order journey complete; consumers hold pinned references and private access is absent |
| A16 | G4 | Composition | One composition operation, at most 50 host lines, unchanged host source across a compatible upgrade |
| A17 | G3 | Usability and visual quality | In moderated tasks with at least five people new to the product, at least four complete *first item*, *find and change an item*, *approve a change* and *block an item* without Help or prompting, the first within 5 minutes; *find and change an item* also succeeds by touch at 390 CSS pixels. Screens use the §6.1 terms throughout and pass recorded owner visual review against the §6.2 references at 320, 768 and 1440 CSS pixels in light and dark modes. Failures are corrected and retested |
