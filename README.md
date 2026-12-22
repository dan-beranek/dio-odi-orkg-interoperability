# DIO/ODI ORKG Interoperability Export

A versioned, machine-readable interoperability dataset connecting DIO/ODI research outputs and related records represented in the Open Research Knowledge Graph (ORKG) with external vocabulary and registry records.

This repository is the project and release landing page for the **DIO/ODI ORKG Interoperability Export**. It is separate from the [DIO/ODI Reference Model](https://github.com/dan-beranek/dio-odi-reference-model): the Reference Model defines and maintains the broader semantic layer; this repository describes and archives a specific ORKG-derived interoperability dataset.

## Current release

**Release:** `2.0.0`  
**Production registry:** [Knowledge Pixels Nanopublication Registry](https://registry.knowledgepixels.com/)  
**Dataset root:** [Open nanopublication](https://registry.knowledgepixels.com/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs)  
**Resource parent:** [Open nanopublication](https://registry.knowledgepixels.com/np/RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs)  
**Vocabulary:** [DIO/ODI Reference Vocabulary](https://vocab.danielberanek.cz/dio-odi/)

The dataset root identifies the export as `DIO/ODI ORKG Interoperability Export v2.0.0` and lists 186 `dcterms:hasPart` entries: 185 component nanopublications and one resource-parent nanopublication.

### Published record inventory

| Record group | Count | Role |
|---|---:|---|
| Main components | 179 | Primary dataset components |
| Support shards | 6 | Supporting components split into separate nanopublications |
| Resource parent | 1 | Parent ORKG resource representation |
| **Dataset root `hasPart`** | **186** | **185 components + 1 parent** |
| Publication templates | 5 | Registry publication infrastructure; not counted as dataset `hasPart` entries |

The five publication templates are published separately as infrastructure dependencies. They are intentionally excluded from the dataset root's 186 `hasPart` items.

## Availability audit

On **2026-12-22**, a public retrieval and inventory audit was run against the production registry.

| Check | Result |
|---|---:|
| Component IDs in the local release source | 185 |
| Resource-parent ID | 1 |
| Public dataset-root `hasPart` entries | 186 |
| Exact inventory match | PASS |
| Individually retrieved nanopublications | 186 / 186 |
| Failed retrievals | 0 |

For each `hasPart` identifier, the audit requested the registry's TriG representation, checked for HTTP 200, checked that the returned content contained the expected nanopublication URI, and performed a basic TriG-content check.

**Scope note:** this is an availability and inventory audit. It does not claim that the 186 retrieved representations were all independently re-verified cryptographically by this HTTP audit. The publication workflow separately checked local nanopublication signatures and Trusty URIs before submission.

The generated audit evidence is intended to be included in the versioned release package:

- `availability-audit-186.csv` — per-record retrieval results.
- `availability-audit-summary.txt` — audit summary.
- `dataset-root-audit-copy.trig` — snapshot of the publicly retrieved dataset root.

These files are not yet committed in this repository. Until they are added, the audit totals above are a recorded release result rather than downloadable evidence from this repository.

## Identifiers

| Object | Identifier |
|---|---|
| Dataset root | `RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs` |
| Resource parent | `RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs` |
| Creator | [ORCID 0009-0004-0050-0264](https://orcid.org/0009-0004-0050-0264) |
| Dataset export URI | [https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0](https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0) |
| Registry | [https://registry.knowledgepixels.com/](https://registry.knowledgepixels.com/) |

The nanopublications are individually addressable through the registry. The dataset root is the recommended entry point for navigating the release.

## Repository contents

The repository is being initialized as the archival and documentation home for this dataset. The versioned release package should preserve, at minimum:

- the signed TriG nanopublications that make up the release;
- the dataset root and resource-parent source files;
- the release manifest and checksums;
- the public availability audit report and the retrieved root snapshot;
- concise release notes and citation metadata.

Do not replace immutable published nanopublications with newly generated records under the same release label. Any semantic or structural change that requires new nanopublication identifiers should be documented as a new dataset release.

## Relationship to the DIO/ODI Reference Model

The [DIO/ODI Reference Model repository](https://github.com/dan-beranek/dio-odi-reference-model) remains the source for the broader reference model, vocabulary and related application mappings. This repository has a narrower scope: it identifies and archives the ORKG interoperability export as a distinct research dataset.

The dataset's use of DIO/ODI vocabulary does not make the export identical to the Reference Model or its software archive.

## Citation

Until a Zenodo record is created, cite the versioned dataset root and this repository. A Zenodo DOI and Concept DOI will be added to the release metadata after archival publication.

**Suggested provisional citation**

Beránek, D. (2026). *DIO/ODI ORKG Interoperability Export* (Version 2.0.0) [Dataset]. Knowledge Pixels Nanopublication Registry. Dataset root: https://w3id.org/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs

## License

The intended dataset licence is **Creative Commons Attribution 4.0 International (CC BY 4.0)**, subject to the licensing and attribution terms applicable to each included source record. A repository-level licence file will be added with the archived package after the final file inventory and rights review.
