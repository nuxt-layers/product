# Product

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Product gives people and organisations one dependable description of each thing they make, hold, sell or serve, from a single sellable service to complex manufactured families. Stock, prices, orders and files belong to other artefacts.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- Catalogues for a person or an organisation, with categories, attributes and templates.
- Goods, materials, components, consumables, services and digital items, as single items, families and variants.
- Versioned specifications with independent approval and scheduled changes.
- Units, packaging, trade identifiers, duplicate detection, merge and split.
- Parts lists, bundles and kits, claims and safety blocks.
- Sharing, linked and copied items, suggestions, import, export and supplier or ERP sources.
- Optional HTTP interface and screens over the same operations.

## Requirements and integration

A host supplies PostgreSQL, qualified time, identity and access, identifiers, content digests, configuration and audit, plus further providers for the features it selects. It composes Product once through `composeProduct` and, for Nuxt, extends the optional layer. Other artefacts consume it only through [CONTRACT.md](CONTRACT.md), which gives the exports, bindings, settings, operations, permissions, errors and events, and says how to build against a test substitute. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
