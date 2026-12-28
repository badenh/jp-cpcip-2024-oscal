# Transformation Decisions

Substantive decisions made while converting the JP CPCIP 2024 English PDF into OSCAL. Each decision has a rationale; alternatives considered are noted where relevant.

## D1. OSCAL version: 1.1.2

Target OSCAL v1.1.2. Reason: current stable release at build time; broadest tool support.

## D2. Policy items modelled as `control`

The source is a policy/strategy document, not a graded controls catalog. Nonetheless, each leaf TOC item (a numbered subsection with no further subheadings) is modelled as an OSCAL `control`.

- **Pro**: each policy commitment gets a stable ID, is addressable from SSPs/assessments, and can be tailored via a profile.
- **Con**: "control" semantically implies a graded safeguard. Here it means "policy commitment / activity item". The `class="policy-item"` property disambiguates.

Alternative considered: use only `group` hierarchy with prose parts. Rejected — downstream OSCAL tools expect controls as the addressable unit.

## D3. Group / control split

OSCAL JSON schema forbids a group from containing **both** child groups and child controls. Where the source hierarchy mixes leaf items with further-subdivided siblings (e.g. the Attachment section), leaf items are wrapped in a synthetic single-control subgroup with `class="wrapper"` and ID suffix `_g`.

The wrapper is a schema-driven artifact, not a semantic layer. Consumers can collapse it.

## D4. Full baseline only (v1)

The source document does not define discrete compliance baselines. One profile (`profile.json`) is produced, selecting every control via `include-all`.

**Follow-on work**: Section V ("Activities Taken by Stakeholders") assigns activity subsets to nine stakeholder roles:
1. Cabinet Secretariat
2. Responsible Ministries for CIP
3. Cybersecurity Related Ministries
4. Crisis Management & Disaster Prevention Ministries
5. CI Operators
6. CEPTOARs & CEPTOAR Secretariat
7. CEPTOAR Council
8. Cybersecurity Related Agencies
9. Cyberspace-related Operators

A future release should emit one profile per role, selecting the controls referenced in that stakeholder's Section V listing.

## D5. Control IDs

IDs are path-based from the TOC hierarchy:

- `cpcip-` prefix
- Roman numerals lowercased (`i`, `iv`)
- Arabic numbers joined by `_` (`1_2` for subsection 1.2)
- `p1` for `(1)`-style numbering
- `c1` for `①`-style circle numbering
- `annex1`, `annex4_1`, `attachment` for the named annexes/attachment
- Full chain joined by `_` (e.g. `cpcip-iv-1_2-p3`)

IDs are stable against re-generation **as long as the source TOC is unchanged**.

## D6. Prose extraction

Prose is extracted from the PDF via PyMuPDF structured output (`page.get_text("dict")`). For each TOC entry:

- Each page is parsed into typed spans (bbox + font size).
- Page headers (size ≤ 9 at y < 60), page numbers (y ≥ 790), and footnote bodies (size ≤ 9 at y ≥ 700) are **segregated from the body text** before any section slicing.
- Each TOC title is located on its recorded start page to determine precise char-offset boundaries; the first child's title acts as the boundary for the parent group's "overview" prose, preventing section-intro bleed into the first child.
- Whitespace is normalized to single spaces.

**Known limitation**: minor trailing residue (e.g. the next sibling's numeric prefix) may remain where the TOC title-locator cannot match the on-page rendering exactly (typically at the end of a section that wraps across pages). Tables, diagrams (notably ANNEX 4-1/2/3 flowcharts), and figure captions may be partially linearized. Where a leaf produces no text, the control's statement reads "(No prose extracted; refer to source document.)" — **currently zero controls fall into this case**. Consumers should treat the PDF as authoritative for detailed interpretation.

Alternative considered: OCR via `pdftotext --layout` or AWS Textract for better table fidelity. Deferred — current fidelity is sufficient for addressability; annex 4-1/2/3 are flowcharts that will not translate to OSCAL prose regardless.

## D6a. Footnotes

The source document contains numbered footnotes (9 across the policy body, covering mission-assurance definition, PoC, CEPTOAR charter references, information-sharing categories, etc.). These are modelled as follows:

- **Each footnote body** is extracted separately from the body text by font size + y-position heuristics and emitted as a dedicated `part` on the host control (or group, where the reference occurs in overview prose):

  ```json
  {
    "id": "<host-id>_fn-N",
    "name": "footnote",
    "ns": "https://github.com/badenh/jp-cpcip-2024-oscal",
    "props": [{"name":"number","ns":"…","value":"N"}],
    "prose": "<footnote text>"
  }
  ```

- **Inline markers** in the body prose are replaced with markdown-style `[^N]` so that consumers can locate the reference point. Marker position is approximate: it is spliced at the x-sorted position within the body line nearest to the superscript's y-coordinate, which may place the marker a few words off from the exact word it annotates in the source PDF.

All 9 footnotes are captured and attached. This is reported in [MAPPING.md § Footnotes](../../private/docs/MAPPING.md).

## D7. Custom props namespace

Non-standard properties (`source-level`, `source-page`) use `ns="https://github.com/badenh/jp-cpcip-2024-oscal"` to satisfy the OSCAL requirement that non-core property names be namespaced.

## D8. Source hash in `remarks`, not `hashes`

The source PDF's SHA-256 is recorded in `back-matter/resources/*/remarks`, not in `rlinks/hashes`, because the oscal-cli validator applied an unexpected pattern constraint to the `hashes` field. Provenance is preserved; schema conformance is unimpeded.

## D9. Retrieval from Wayback

At build time the canonical URL `https://www.cyber.go.jp/eng/pdf/cip_policy_2024_eng.pdf` returned HTTP 404. Retrieval used the Wayback Machine snapshot dated `20260213223622`. The SHA-256 in the catalog metadata pins the exact bytes transformed.

If the canonical URL is restored, consumers should re-fetch and compare against the recorded SHA-256 before trusting bit-for-bit equivalence.

## D10. Translation caveat

The source is an English translation published by NISC. The Japanese original is authoritative. Any ambiguity in the English text is preserved verbatim in the OSCAL prose; it is not re-interpreted.

## Known limitations

- Annexes 4-1 through 4-3 are flowchart diagrams; OSCAL representation of their content is minimal (title + any rendered text).
- The Glossary (Annex 5) is represented as a single control. A richer representation would break it into one control per term.
- No cross-references between controls are modelled (e.g. Section V references Section IV's themes). A graph of these references could be added as `links` in a future release.
