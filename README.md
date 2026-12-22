# DIO/ODI ORKG Interoperability Export

A versioned, machine-readable interoperability dataset connecting DIO/ODI research outputs and related records represented in the Open Research Knowledge Graph (ORKG) with external vocabulary and registry records.

This repository is the archival home for the **DIO/ODI ORKG Interoperability Export**. It is distinct from the [DIO/ODI Reference Model](https://github.com/dan-beranek/dio-odi-reference-model): the Reference Model maintains the broader semantic layer; this repository identifies and archives a specific ORKG-derived dataset.

## Current release

**Release:** `2.0.0`  
**Release date:** 2026-12-22  
**Zenodo record (version 2.0.0):** [10.5281/zenodo.25531079](https://doi.org/10.5281/zenodo.25531079)  
**Concept DOI (all versions):** [10.5281/zenodo.25531078](https://doi.org/10.5281/zenodo.25531078)  
**Production registry:** [Knowledge Pixels Nanopublication Registry](https://registry.knowledgepixels.com/)  
**Dataset root:** [Open nanopublication](https://registry.knowledgepixels.com/np/RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs)  
**Resource parent:** [Open nanopublication](https://registry.knowledgepixels.com/np/RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs)  
**Vocabulary:** [DIO/ODI Reference Vocabulary](https://vocab.danielberanek.cz/dio-odi/)

The dataset root lists 186 `dcterms:hasPart` entries: 185 component nanopublications and one resource-parent nanopublication.

### Published record inventory

| Record group | Count | Role |
|---|---:|---|
| Main components | 179 | Primary dataset components |
| Support shards | 6 | Supporting components split into separate nanopublications |
| Resource parent | 1 | Parent ORKG resource representation |
| **Dataset root `hasPart`** | **186** | **185 components + 1 parent** |
| Publication templates | 5 | Registry publication infrastructure; excluded from `hasPart` |

The five templates are separately published infrastructure dependencies. The dataset root itself is the entry point and is not included in its own `hasPart` count. The complete production publication sequence therefore contains 192 nanopublications: five templates, 185 components, one parent, and one root.

## Release contents

The complete versioned package is under [`releases/v2.0.0/`](releases/v2.0.0/README.md). It separates:

- signed nanopublication source files and publication templates;
- publication and preflight manifests;
- availability, signature, template-compliance and publication evidence.

The release README documents each file and its role. The combined `hasPart` collection contains the 185 components plus the resource parent (186 nanopublications); it does not contain the dataset root.

## Public availability audit

On **2026-12-22**, the public production registry was audited:

| Check | Result |
|---|---:|
| Component IDs in the local release source | 185 |
| Resource-parent ID | 1 |
| Public dataset-root `hasPart` entries | 186 |
| Exact inventory match | PASS |
| Individually retrieved nanopublications | 186 / 186 |
| Failed retrievals | 0 |

For each `hasPart` identifier, the audit requested the registry's TriG representation, checked for HTTP 200, checked that the returned content contained the expected nanopublication URI, and performed a basic TriG-content check.

**Scope note:** this is an availability and inventory audit. It does not claim that all 186 retrieved representations were independently re-verified cryptographically by this HTTP audit. The publication workflow separately checked local nanopublication signatures and Trusty URIs before submission.

The CSV, summary and public root snapshot are included under `releases/v2.0.0/audit/availability/`.

## Known validation notices

The nanopub CLI reported non-fatal notices for older creation timestamps and missing nanopublication types on some records. Six support shards additionally lacked explicit assertion/provenance template declarations. The locally checked nanopublications had valid signatures and Trusty URIs; the registry accepted all publication batches. These notices are documented in the release evidence and are not represented as signature failures.

## Identifiers

| Object | Identifier |
|---|---|
| Dataset root | `RAogKyqtOaCk8q-gKTZ2gGWC3He4Q_RgVuAWz0vJbutvs` |
| Resource parent | `RA2wy71rU7U62D6vggAQH5EEijfELnO0gjLCRt6YKDMEs` |
| Creator | [ORCID 0009-0004-0050-0264](https://orcid.org/0009-0004-0050-0264) |
| Dataset export URI | [https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0](https://vocab.danielberanek.cz/exports/orkg-dio-odi-interop/2.0.0) |
| Registry | [https://registry.knowledgepixels.com/](https://registry.knowledgepixels.com/) |

The dataset root is the recommended entry point for navigating the release.

## Relationship to the DIO/ODI Reference Model

The [DIO/ODI Reference Model repository](https://github.com/dan-beranek/dio-odi-reference-model) remains the source for the broader reference model, vocabulary and related application mappings. This repository has a narrower scope: it identifies and archives the ORKG interoperability export as a distinct research dataset. Use of DIO/ODI vocabulary does not make this export identical to the Reference Model or its software archive.

## Metadata and archival

- [`.zenodo.json`](.zenodo.json) supplies the dataset metadata used by Zenodo when archiving a GitHub release.
- [`CITATION.cff`](CITATION.cff) supplies citation metadata for GitHub's citation interface.
- [`metadata/keyword-profile.json`](metadata/keyword-profile.json) documents the release-specific keyword projection derived under the DIO/ODI canonical keyword policy (source registry version 2.13.6). It is explicitly identified as a release-specific profile, not as an already registered canonical surface profile.

When both `.zenodo.json` and `CITATION.cff` are present, Zenodo uses `.zenodo.json` for GitHub/GitLab release archiving and ignores `CITATION.cff` for that ingest. GitHub can still use `CITATION.cff` for repository citation.

## Citation

The v2.0.0 dataset is archived on Zenodo. Cite the version-specific DOI for this release, or the Concept DOI when referring to the dataset across versions.

**Versioned citation (v2.0.0)**

Beránek, D. (2026). *DIO/ODI ORKG Interoperability Export* (Version 2.0.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25531079

**Cite all versions:** https://doi.org/10.5281/zenodo.25531078

## Licence

The Zenodo v2.0.0 deposit is published under **Creative Commons Attribution 4.0 International (CC BY 4.0)** for the original and curated contributions in the deposit. Third-party material, where included or referenced, remains subject to its own applicable rights and licence terms.
