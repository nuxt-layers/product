# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Product conceptual design | Requirements, ownership, scope and acceptance scenarios | [Capability record](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/product/capability-record.md) and [artefact descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/product/artefact.json) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Standards | Capability, composition, security, privacy, identity and access, presentation, engineering and Nuxt layer rules | [Standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |
| Installation architecture | Installation, tenant and isolation rules | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| Other accepted decisions | ADR-0003, 0005, 0017, 0018 and 0020 as cited by the conceptual design | [Decisions](https://github.com/nuxt-layers/architecture/tree/master/docs/decisions) |
| Infrastructure connection contract | Database and time resources a host binds | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed contracts

Normative for the operations named in CONTRACT.md §3. A published target contract is not proof that the provider is available.

| Entry | Verified reference |
|---|---|
| Required providers | [IAM Integration](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md), [Authentication](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md), [Authorisation](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md), [Identity](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md), [Clock](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md), [Configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md), [UUID Generator](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md), [Cryptographic](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md), [Error Normalisation](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md), [Audit](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Optional providers | [Media](https://github.com/nuxt-layers/media/blob/master/CONTRACT.md), [Workflow](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md), [Integrations](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md), [Message Queue](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md), [Scheduler](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md), [Metadata](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md), [Localisation](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md), [Legal Compliance](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md), [Privacy](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md), [Export](https://github.com/nuxt-layers/export/blob/master/CONTRACT.md), [Notifications](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md), [Caching](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md), [Logging](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md), [Observability](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Presentation providers | [UI](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md), [Theme Manager](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Source contribution shapes | [Search](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md), [Reporting](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md), [Federation](https://github.com/nuxt-layers/federation/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | Versions recorded in `toolchain.json` | [Catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) and [synchronisation contract](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |

## External standards and libraries

| Resource | Status | Applicability |
|---|---|---|
| [UN/CEFACT Recommendation 20](https://unece.org/trade/uncefact/cl-recommendations) | Normative | Unit codes in CONTRACT.md §4.3 |
| [GS1 General Specifications](https://www.gs1.org/standards/barcodes-epcrfid-id-keys/gs1-general-specifications) | Normative | GTIN lengths and check digit |
| [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) | Normative | Canonical JSON for digests and configuration keys |
| [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) | Normative | HTTP semantics and Problem Details |
| [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) | Normative | CSV import and export |
| [BCP 47](https://www.rfc-editor.org/info/bcp47) | Normative | Locale tags |
| [UAX #15](https://www.unicode.org/reports/tr15/) | Normative | NFKC normalisation |
| [Schema.org Product](https://schema.org/Product) | Normative | JSON-LD export |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative AA | Screens and components |
| [decimal.js](https://mikemcl.github.io/decimal.js/), [Zod](https://zod.dev/), [@dagrejs/graphlib](https://github.com/dagrejs/graphlib) | Informative | Suggested libraries, subject to licence and security review |
| [Nuxt](https://nuxt.com/docs), [Vue](https://vuejs.org/), [TypeScript](https://www.typescriptlang.org/docs/) | Informative | Versions come from the toolchain catalogue |
