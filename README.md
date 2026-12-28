# jp-cpcip-2024-oscal

[NIST OSCAL](https://pages.nist.gov/OSCAL/) encoding of the Government of Japan *Cybersecurity Policy for Critical Infrastructure Protection* (March 2024 revision, English translation), published for consumption by GRC tooling, auditors, and compliance automation pipelines.

The policy was issued by the **Cybersecurity Strategic Headquarters** and operationalised by the **National center of Incident readiness and Strategy for Cybersecurity (NISC)** — now operating as the National Cybersecurity Office. It is the framework for public-private cooperation across the 15 Japanese Critical Infrastructure sectors (the March 2024 revision added Ports & Harbours as the 15th sector).

## Contents of this repository

| File | OSCAL kind | Scope |
|---|---|---|
| `catalog.json` / `.yaml` / `.xml` | `catalog` | Every policy item in the 2024 CPCIP as a discrete control. 15 top-level sections (I–VII, Attachment, Annex 1–5), 63 groups, 108 controls. |
| `profile.json` / `.yaml` / `.xml` | `profile` | Full-baseline selection over the catalog (`include-all`). |
| `resolved-catalog.json` / `.yaml` / `.xml` | resolved `catalog` | Profile materialised into a resolved catalog. |
| `cip_policy_2024_eng.pdf` | — | Pinned source document. |
| `validation-report.md` | Markdown report | `oscal-cli validate` output for every artefact. |
| `docs/DECISIONS.md` | Markdown | Substantive transformation decisions and known limitations. |
| `docs/OUTPUT.md` | Markdown | Guide to reading the generated artefacts. |
| `docs/ATTRIBUTION.md` | Markdown | Source attribution, translation notes, licensing detail. |

All nine OSCAL artefacts pass `oscal-cli validate` against OSCAL v1.1.2.

The source policy does not define discrete compliance baselines (it is a strategy / policy instrument, not a graded controls catalog like NIST SP 800-53). A single full-baseline profile is published. Section V of the policy ("Activities Taken by Stakeholders") assigns activity subsets to nine stakeholder roles (Cabinet Secretariat, Responsible Ministries, CI Operators, CEPTOARs, etc.) — these are strong candidates for stakeholder-scoped profiles in a future release. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

## Source document

- Landing page: <https://www.cyber.go.jp/eng/index.html>
- Canonical PDF URL: <https://www.cyber.go.jp/eng/pdf/cip_policy_2024_eng.pdf>
- Retrieval URL (Wayback): <http://web.archive.org/web/20260213223622/https://www.cyber.go.jp/eng/pdf/cip_policy_2024_eng.pdf>
- Local pinned copy: `cip_policy_2024_eng.pdf`
- SHA-256: `5da1c73323c54e9632a52bc36b9d38e002f1b7a7e741ba06d2791290a5eb1408`

The Japanese-language original is authoritative. Where the English translation and the Japanese original disagree, the Japanese original prevails. The pinned PDF in this repository is the exact bytes that were transformed; verify with:

```bash
shasum -a 256 cip_policy_2024_eng.pdf
```

## OSCAL mapping

The catalog targets **OSCAL 1.1.2**.

| CPCIP element | OSCAL element | Notes |
|---|---|---|
| Document | `catalog` | — |
| Top-level section (I–VII, Attachment, Annex 1–5) | `catalog/groups/*` (`class: section`) | `props.source-level = 1` |
| Nested sub-section | `catalog/groups/groups/*` (`class: section`) | `props.source-level = 2–4` |
| Leaf policy item (no further sub-headings) | `control` (`class: policy-item`) | `id` is path-based from the TOC chain (e.g. `cpcip-iv_1_2_p3`) |
| Section narrative (intro paragraph) | `parts[name=overview]` on the group | — |
| Policy item body text | `parts[name=statement]` on the control | — |
| Footnote | `parts[name=footnote, ns=NS]` on the host control / group | `props.number = N`; inline `[^N]` markers preserve the reference point |
| Source PDF | `back-matter/resources/*` | SHA-256 recorded in `remarks` |

### Control ID convention

```
cpcip-{section}[_{subsection}…][_p{n}|_c{n}][_g]
```

- Roman numerals lowercased (`i`, `iv`), arabic numbers joined by `_` (`1_2` for subsection 1.2), `p1` for `(1)`-style, `c1` for `①`-style, `annex1`, `attachment` for the named annexes / attachment.
- Full ID is the `_`-joined chain from the top of the TOC down to the leaf, e.g. `cpcip-iv_1_1_p1_c1` = Section IV → 1 → 1.1 → (1) → ①.
- IDs suffixed `_g` are **synthetic wrapper groups** generated to satisfy OSCAL's requirement that a group not mix child `groups` and child `controls`. They carry no semantic weight — treat them as transparent passthroughs for their single child.

### Custom properties

Non-core OSCAL properties are published under the namespace `https://github.com/badenh/jp-cpcip-2024-oscal`:

| Prop | On | Meaning |
|---|---|---|
| `source-level` | every group & control | Depth in the original PDF TOC (1 = top section, 2 = numbered subsection, …). |
| `source-page`  | every group & control | 1-based PDF page where the section begins. |
| `number`       | footnote parts        | Original footnote number as printed in the PDF. |

Consumers that don't recognise the namespace should (and will, per OSCAL spec) ignore these.

## Using these artefacts

### Pick your starting point

- Need the full set of CPCIP obligations in one flat shape? → `resolved-catalog.json`.
- Need the hierarchical catalog with groups? → `catalog.json`.
- Starting your own tailoring? → import `catalog.json` from your downstream profile and narrow the `include-controls` selector.

### Mapping back to the source PDF

Every control carries `props.source-page` (1-based PDF page number) and `props.source-level` (TOC depth). The PDF ships alongside the catalog in this repository as `cip_policy_2024_eng.pdf` so a reader can jump straight from a control ID to the exact page of the source.

### Tailoring the baseline

The published profile is a full baseline. For stakeholder-scoped overlays, derive from the groups referenced in Section V of the policy:

- **CI Operator overlay** — select controls under Section IV combined with the items listed in Section V.5.
- **Responsible Ministry overlay** — select the items listed in Section V.2.
- **CEPTOAR overlay** — select the items listed in Section V.6 and V.7.

A future release of this repository will publish these as first-class profiles.

## Validation

```bash
# All nine artefacts validate against OSCAL v1.1.2
oscal-cli catalog validate catalog.json
oscal-cli profile validate profile.json
oscal-cli catalog validate resolved-catalog.json

oscal-cli catalog validate catalog.yaml
oscal-cli profile validate profile.yaml
oscal-cli catalog validate resolved-catalog.yaml

oscal-cli catalog validate catalog.xml
oscal-cli profile validate profile.xml
oscal-cli catalog validate resolved-catalog.xml
```

See `validation-report.md` for the latest run.

`oscal-cli` is available from <https://github.com/metaschema-framework/oscal-cli>.

## Reproducibility

The generation pipeline — PDF extraction, catalog construction, profile resolution, format conversion, and the validation harness — is maintained in a separate repository, `jp-cpcip-2024-oscal-builder`. The artefacts in this public repository are regenerated from that pipeline and validated before publication.

PyMuPDF structured-text extraction classifies each span by font size and y-position so that page headers, page numbers, and footnote bodies are segregated from body prose before section slicing. Each TOC title is located on its recorded start page to yield a precise `(page, char-offset)` boundary, preventing section-intro bleed into the first child. See [`docs/DECISIONS.md`](docs/DECISIONS.md) for the full detail.

## Licensing and attribution

### Source document (Government of Japan)

The source document — the *Cybersecurity Policy for Critical Infrastructure Protection* (March 2024 revision, English translation) — is published by the **Cybersecurity Strategic Headquarters, Government of Japan** and remains the work of the Government of Japan. All rights in the underlying policy — text, structure, content — belong to the original publisher. Nothing in this repository grants any licence over that material; it is reproduced in derived form solely to enable machine-readable compliance tooling.

Authoritative sources:

- <https://www.cyber.go.jp/eng/index.html>
- <https://www.cyber.go.jp/eng/pdf/cip_policy_2024_eng.pdf>

The Japanese-language original prevails over the English translation in any conflict.

### OSCAL encoding (this repository)

The OSCAL conversion scripts were written by **Baden Hughes** (<baden.hughes@gmail.com>). The pinned source PDF is included in this repository to make the derivation reproducible.

The OSCAL artefacts in this repository — the catalog / profile / resolved-catalog files, the validation report, this README, and the files under `docs/` — are licensed under the MIT License:

> MIT License
>
> Copyright (c) 2026 Baden Hughes
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

The MIT grant applies **only** to the derived encoding and this documentation; it does **not** extend to the underlying Government of Japan-authored text.

### Status

This representation is **unofficial**. It is not endorsed by, affiliated with, or reviewed by NISC, the Cybersecurity Strategic Headquarters, or any part of the Government of Japan.

### Trademarks

"Cybersecurity Strategic Headquarters", "NISC", and "National Cybersecurity Office" are referenced solely to identify the authoritative source of the policy. No endorsement is implied.
