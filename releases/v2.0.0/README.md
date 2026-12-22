# DIO/ODI ORKG Interoperability Export — Release 2.0.0

**Release date:** 2026-12-22  
**Status:** Published to the production Knowledge Pixels Nanopublication Registry.  
**Zenodo version 2.0.0:** [10.5281/zenodo.25531079](https://doi.org/10.5281/zenodo.25531079)  
**Concept DOI (all versions):** [10.5281/zenodo.25531078](https://doi.org/10.5281/zenodo.25531078)

## 1. Public entry points

- Dataset root: https://registry.knowledgepixels.com/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs
- Resource parent: https://registry.knowledgepixels.com/np/RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs
- Dataset export URI: https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0
- Production registry: https://registry.knowledgepixels.com/

## 2. Published inventory

The dataset root lists 186 `dcterms:hasPart` items:

- 179 main components;
- 6 supporting shards;
- 1 resource parent.

Five publication templates were separately published as registry infrastructure dependencies. They are not counted among the 186 `hasPart` items. Including the five templates and the dataset root itself, the full production publication sequence contains 192 nanopublications.

## 3. File map

### `nanopublications/`

- `components-185.trig` — original 185-component collection.
- `resource-parent.trig` — updated ORKG resource parent.
- `dataset-root.trig` — dataset root.
- `haspart-collection-186.trig` — combined collection of the 185 components and resource parent; excludes the dataset root.
- `templates/` — five published assertion, provenance and custom Pubinfo templates.

### `manifests/`

- `production-release-manifest.csv` — inventory of the 192 published nanopublications, with Trusty identifiers, triple counts, statuses and publication batches.
- `preflight-manifest.csv` — pre-publication signature, size, triple-count and source-file inventory. Local absolute paths have been reduced to source filenames.

### `audit/availability/`

- `availability-audit-186.csv` — one row per `hasPart` nanopublication and its public retrieval result.
- `availability-audit-summary.txt` — audit parameters and aggregate result.
- `dataset-root-public-snapshot.trig` — TriG snapshot retrieved from the public registry during the audit.

### `audit/preflight/`

- `production-preflight-details.txt` — detailed CLI preflight output for the 192 publication records; machine-local source paths have been reduced to filenames.
- `template-compliance-components.txt` — template-compliance results for the 185 components.
- `template-compliance-root.txt` — template-compliance result for the dataset root.

### `audit/signatures/`

- `components-resumed-90-signature-check.txt` — verbose signature and Trusty URI check for the 90 records resumed after registry key approval.

### `audit/publication/`

- `initial-production-publish-sequence.log` — initial publication sequence: all five templates were published, followed by the first component-batch attempt. That attempt published 95 components before the registry rejected the next nanopublication because the signing key had not yet been approved. The remaining 90 components were subsequently published in a separate successful batch. Local machine paths have been reduced to filenames.
- `components-resumed-90.stdout` and `components-resumed-90.stderr` — output and warnings for the successful resumed component batch.
- `resource-parent.stdout` and `resource-parent.stderr` — resource-parent publication output.
- `dataset-root.stdout` and `dataset-root.stderr` — dataset-root publication output.

## 4. Public availability and inventory audit

An audit run on 2026-12-22 compared the 185 local component identifiers and the local resource-parent identifier against the public dataset root's `dcterms:hasPart` list. The sets matched exactly: 186 expected items and 186 listed items.

The audit then retrieved every `hasPart` nanopublication separately from the production registry using its TriG endpoint:

- HTTP retrieval and basic content check: **186/186 PASS**;
- failed retrievals: **0**;
- inventory comparison: **PASS**.

The audit checked HTTP 200, presence of the expected nanopublication URI in the response, and basic TriG-like content. It was an availability and inventory audit, not a fresh cryptographic verification of all 186 retrieved representations.

## 5. Known validation notices

The CLI reported non-fatal notices for:

- creation timestamps older than one hour;
- missing nanopublication types on some records;
- missing assertion/provenance template declarations on six supporting shards.

These notices were not signature failures. The locally checked records had valid signatures and Trusty URIs, and the registry accepted the publication batches.

## 6. Immutable identifiers

- Dataset root: `RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs`
- Resource parent: `RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs`

Do not regenerate or modify these published nanopublications under the same release label. Semantic or structural corrections that require new nanopublication identifiers must be published as a separately documented release.
