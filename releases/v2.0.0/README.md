# Release 2.0.0

**Release date:** 2026-12-22  
**Status:** Published to the production Knowledge Pixels Nanopublication Registry.

## Entry points

- Dataset root: https://registry.knowledgepixels.com/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs
- Resource parent: https://registry.knowledgepixels.com/np/RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs
- Dataset export URI: https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0

## Published inventory

The dataset root lists 186 `dcterms:hasPart` items:

- 179 main components;
- 6 supporting shards;
- 1 resource parent.

Five publication templates were also published as registry infrastructure dependencies. They are not counted among the 186 dataset `hasPart` items.

## Publication sequence

1. Five publication templates.
2. 185 component nanopublications (179 main components and 6 supporting shards).
3. Updated resource parent.
4. Dataset root.

The dataset root was published after its resource parent.

## Public availability and inventory audit

An audit run on 2026-12-22 compared the 185 local component identifiers and the local resource-parent identifier against the public dataset root's `dcterms:hasPart` list. The sets matched exactly: 186 expected items and 186 listed items.

The audit then retrieved every `hasPart` nanopublication separately from the production registry using its TriG endpoint:

- HTTP retrieval and basic content check: 186/186 PASS;
- failed retrievals: 0;
- inventory comparison: PASS.

The audit checked HTTP 200, presence of the expected nanopublication URI in the response, and basic TriG-like content. It was an availability and inventory audit, not a fresh cryptographic verification of all 186 retrieved representations.

## Audit evidence files

The local release process generated these files under the production release bundle:

- `availability-audit-186.csv`
- `availability-audit-summary.txt`
- `dataset-root-audit-copy.trig`

They still need to be copied into this repository from the local release bundle. Their absence here does not invalidate the recorded audit result, but they are required to make the audit independently reproducible from this repository.

## Known validation notices

During nanopublication checking and publication, non-fatal notices were reported for:

- creation timestamps older than one hour;
- missing nanopublication types on some records;
- missing assertion/provenance template declarations on six support shards.

The CLI reported valid signatures and Trusty URIs for the checked local records. The publication commands returned success for all submitted batches. The notices above were not treated as signature failures.

## Immutable identifiers

- Dataset root: `RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs`
- Resource parent: `RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs`

Do not regenerate or modify these published nanopublications under the same release identifier. Semantic or structural corrections that require new nanopublication identifiers must be published as a separately documented release.
