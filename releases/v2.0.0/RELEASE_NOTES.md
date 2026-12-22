# DIO/ODI ORKG Interoperability Export — v2.0.0

**Release date:** 2026-12-22  
**Release type:** Stable dataset release  
**Production registry:** https://registry.knowledgepixels.com/

## Public entry points

- Dataset root: https://registry.knowledgepixels.com/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs
- Resource parent: https://registry.knowledgepixels.com/np/RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs
- Dataset export URI: https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0

## Published inventory

The dataset root lists 186 `dcterms:hasPart` items:

- 179 main components;
- 6 supporting shards;
- 1 resource-parent nanopublication.

Five publication templates were separately published as registry infrastructure dependencies and are not counted in `hasPart`. Including the templates, 185 components, resource parent and dataset root, the planned production publication comprises 192 nanopublications.

## Release package

The versioned package contains:

- the 185-component TriG collection, resource parent and dataset root;
- the combined 186-item `hasPart` collection;
- five separately published publication templates;
- publication and preflight manifests;
- availability, signature, template-compliance and publication evidence.

## Public availability and inventory audit

An audit run on 2026-12-22 compared the 185 local component identifiers and the local resource-parent identifier against the public dataset root's `dcterms:hasPart` list. The sets matched exactly: 186 expected items and 186 listed items.

Each item was then retrieved separately from the production registry:

- inventory comparison: **PASS**;
- individual retrievals: **186/186 PASS**;
- failed retrievals: **0**.

The HTTP audit checked successful retrieval, presence of the expected nanopublication URI and basic TriG-like content. It is an availability and inventory audit, not a fresh cryptographic verification of all 186 retrieved representations. The publication workflow separately checked local nanopublication signatures and Trusty URIs before submission.

## Known validation notices

The Nanopub CLI reported non-fatal notices for older creation timestamps and missing nanopublication types on some records. Six supporting shards additionally lacked explicit assertion/provenance template declarations. These notices were not signature failures; the production registry accepted all 192 planned records.

## Immutability and versioning

The published nanopublication identifiers in this release are immutable. Do not regenerate or modify these published records under the same release label. Structural or semantic corrections requiring new nanopublication identifiers must be published as a separately documented release.

## Licence

The intended licence for original and curated contributions is Creative Commons Attribution 4.0 International (CC BY 4.0). Third-party material, where included or referenced, remains subject to its own applicable rights and licence terms.
