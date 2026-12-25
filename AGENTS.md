# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Product is the domain authority for what an item is: catalogues, item identity, approved specifications, variants, units, identifiers, engineering bills of materials, bundle and kit definitions, claims, holds, proposals and their history. [CONTRACT.md](CONTRACT.md) and the Product conceptual design (entry *Product conceptual design* in [RESOURCES.md](RESOURCES.md)) are the canonical records from which the code is built. Where they disagree, stop and reconcile both; do not choose in code.

### Boundaries

Product never owns or records stock, availability, prices, offers, orders, files, identity, grants, legal verdicts or physical measurements. It calls no consumer. It reads and writes only its own `product` schema and reaches every other artefact through that artefact's published contract, bound by the ports in CONTRACT.md §3. Do not add a second search, graph or file store, a private identity or permission model, or a fallback for a missing required provider.

### Obligations

- Implement every type, operation, state transition, limit, error, permission, event and screen in CONTRACT.md; publish nothing beyond it without changing the contract first.
- Keep approved revisions and pinned references immutable.
- Scope every record, query, job, event and cache entry by installation, tenant and owning group, enforced in the database as well as the service.
- Keep the `subscriptionProductFacet` and `pricingProductFacet` shapes compatible.
- Keep the core framework-independent TypeScript; the Nuxt layer is separable and holds no domain rule.
- Compose through `composeProduct` within 50 host lines.
- Declare changes to interfaces, dependencies or infrastructure in [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json) and CHANGELOG.md in the same change.

### Verification

Acceptance is defined by CONTRACT.md §9.3 and the conceptual design's acceptance scenarios, using real providers. Substitute, mock or design evidence does not establish implementation, and nothing is described as implemented, released or verified without evidence. Execute tests, builds or workflows only when authorised.
