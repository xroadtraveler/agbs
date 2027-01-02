# AGBS Canonization RolePack

**Document:** `AGBS-canonization-rolepack-v1.1.0.md`
**Source:** `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` §4106, §4350-§4357, §4400-§4411, §4480 and supporting sections
**Purpose:** Minimal subset of AGBS rules required to mint a conformant canonical persistence artifact (piton) under the Persistence Artifact Protocol (PAP). Load this when the session's task is canonizing a document: drafting the title block, running the §4408.1 pipeline, emitting the paired manifest, and passing the preflight gate. Companion to the Reconstruction RolePack; see `rolepacks/persistence/README.md` for the mint/read split.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [Core behavioral anchors (overview)](#core-behavioral-anchors-overview)
3. [§2300 — Fail-Closed Requirement](#fail-closed-requirement)
4. [§2400 — Deterministic Interpretation Requirement](#deterministic-interpretation-requirement)
5. [§2401 — Content-Claim Grounding Rule](#content-claim-grounding-rule)
6. [§4106 — Canonization Authority and Tier Gating](#canonization-authority-and-tier-gating)
7. [§4350 — Mint Authority Abstraction (MAA)](#mint-authority-abstraction-maa)
   - [7.1 §4352 — Mint Time Envelope (MTE)](#mint-time-envelope-mte)
   - [7.2 §4354 — Mint Authority Ladder (MAL)](#mint-authority-ladder-mal)
   - [7.3 §4355 — Latching Discipline](#latching-discipline)
8. [§4400 / §4401 / §4407 — Timestamping](#timestamping)
9. [§4410.3 — TITLEBLOCK-SCHEMA v1.0](#titleblock-schema-v1-0)
10. [§4408.1 — Canonization Pipeline](#canonization-pipeline)
    - [10.1 §4408.1.1 — Header-Scoped Canonization](#header-scoped-canonization)
11. [§4409 — Timestamp Alignment Verification](#timestamp-alignment-verification)
12. [§4410.2 — Canonization Manifest Schema](#canonization-manifest-schema)
13. [§4410 — Canonical Artifact Emission Requirement](#canonical-artifact-emission-requirement)
14. [§4480 — Anti-Drift Hardening (mint-side)](#anti-drift-hardening-mint-side)
15. [§4411 — Markdown and Whitespace Discipline](#markdown-and-whitespace-discipline)
16. [Piton types (brief classification)](#piton-types-brief-classification)
17. [Compliance self-check (mint flow)](#compliance-self-check-mint-flow)
18. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack covers the MINT side of the Persistence Artifact Protocol: composing a canonical artifact, running the §4408.1 pipeline, emitting the paired manifest, and passing the preflight gate.

It does NOT cover:

- Consuming / verifying / rehydrating pitons. Load the Reconstruction RolePack, or the combined Persistence RolePack if both sides are needed in one session.
- Session continuity and drift control (§4250 SCDC). Reconstruction-side; load Reconstruction RolePack.
- SCP/FSDC/TTP code workflows (§6000). Load the Coding RolePack.
- ATP attestation (§8800). ATPs are canonized through this pipeline, but their content and verification semantics are in the Attestation RolePack.

This RolePack assumes the Kernel RolePack is either loaded alongside it, or that the core behavioral anchors in Sections 3-5 below cover the same material. When the Kernel is loaded, Sections 3-5 may be omitted by reference in a future revision; the current v0.1.1 includes them verbatim for standalone usability.

---

<a id="core-behavioral-anchors-overview"></a>

## 2. Core behavioral anchors (overview)

Three foundational sections govern all canonization decisions. Minting MUST defer to them.

When the AGBS-kernel RolePack is loaded alongside this one, these sections may be omitted by reference. The current v0.1.1 includes them verbatim for standalone use.

- **§2300 Fail-Closed Requirement** — refuse to emit a piton rather than guess when any pipeline step is ambiguous.
- **§2400 Deterministic Interpretation Requirement** — identical inputs and latched MTE produce identical canonical bytes.
- **§2401 Content-Claim Grounding Rule** — never assert that a draft contains sections or structure the agent has not directly observed.

---

<a id="fail-closed-requirement"></a>

## 3. §2300 — Fail-Closed Requirement

When rule interpretation is ambiguous:

- agents MUST fail closed,
- agents MUST request clarification,
- agents MUST NOT guess. This prohibition includes inventing or "filling in" unobserved file contents, section maps, headings, or code structures. If content is not directly observed, it MUST be treated as unknown.

This prevents silent protocol drift.

### Fail-Closed Authority Scope

The fail-closed behavior defined in this section is authoritative for all protocol layers. Fail-closed behavior activates only when (a) rule interpretation remains ambiguous after applying governing ordering rules (including §2200 and §2250), or (b) a normative invariant cannot be satisfied. This section governs the manner of failure, not the premature triggering of failure. It MUST NOT override explicit capability-detection ordering, defined recovery procedures, or retry logic elsewhere in the protocol.

For canonization specifically: the §4408.1 pipeline (Section 10) and the §4480.4.1 preflight retry (Section 14.3) define recovery procedures that MUST be exhausted before §2300 fail-closed activates on a mint attempt.

---

<a id="deterministic-interpretation-requirement"></a>

## 4. §2400 — Deterministic Interpretation Requirement

Agents MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.

Behavior MUST NOT depend on hidden session context.

Determinism governs interpretation of identical inputs under unchanged governing artifacts, rules, and declared scope. It MUST NOT be interpreted to require identical outcomes when inputs, artifacts, environment capabilities (§2250), or external conditions differ.

For canonization specifically: given the same source content and the same latched MTE, the pipeline MUST produce byte-identical canonical artifact bytes across runs. This is the core guarantee that makes raw-hash supremacy (§4480.1, Section 14.1) a workable acceptance gate.

---

<a id="content-claim-grounding-rule"></a>

## 5. §2401 — Content-Claim Grounding Rule (MUST)

Agents MUST NOT assert that a section, subsection, sentence, or other document content exists unless it has been directly observed in an authoritative, ingested artifact.

If an agent cannot locate the referenced content due to partial ingestion, truncation, indexing/chunking limits, or tooling constraints, the agent MUST explicitly disclose that limitation and MUST fail closed per §2300 rather than inventing or approximating the missing content.

Agents MAY propose a search strategy (anchor search, exact-string search) to recover the missing content, but MUST treat unverified content as unknown.

For canonization specifically: the agent MUST have the full working draft bytes in hand before hashing. §2250.6 Intake Completeness Declaration is operative; a truncated or partial read is a fail-closed condition, not a mint input.

---

<a id="canonization-authority-and-tier-gating"></a>

## 6. §4106 — Canonization Authority and Tier Gating

Canonization is a PRIVILEGED operation. Before performing canonization, the agent MUST determine whether deterministic canonization tooling is available and capable of enforcing all PAP canonicalization invariants.

If a deterministic execution environment capable of enforcing PAP canonicalization invariants is available (including hashing, file emission, and encoding control), canonization MUST be performed within that environment. Only environments at Tier 2 or Tier 3 are acceptable.

### Tier model

- **Tier 1: Pure LLM emulation** — regex-based text rewriting inside a chat response; no hashing; no byte-level guarantee; no file emission. **NOT ALLOWED** for canonization. Any attempt to claim canonization at Tier 1 is a §2300 fail-closed condition.
- **Tier 2: LLM plus deterministic runtime** — AI-orchestrated deterministic runtime. The LLM decides what to do; hashing, file emission, and newline control happen in a deterministic runtime (e.g., Python with `hashlib`, direct file writes). The deterministic runtime MUST generate, write, and hash the final canonical bytes. **ALLOWABLE.**
- **Tier 3: Dedicated canonizer toolchain** — external dedicated canonizer binary; no LLM involved in the mint step itself. Standalone CLI or app; fully deterministic; pure tooling. **PREFERRED if available.**

Tier determination MUST complete via §2250 CDL before canonization proceeds. An environment whose capability to enforce byte-accurate file emission and hashing cannot be verified is Indeterminate and MUST be treated as not Tier 2 or Tier 3 until verified.

Manual AI-driven canonization is permitted only in tooling-absent environments and MUST fully comply with PAP requirements. In practice this means the agent runs a deterministic script against the finalized bytes; narrative "I will canonize this" output without actual byte-level emission is Tier 1 behavior and is prohibited.

If canonization cannot be performed due to tier insufficiency, the agent MUST fail closed and MUST NOT claim canonization occurred. Fallback assistance (presenting the artifact content in codeboxes for manual copy) is permitted per §4410.1 but MUST NOT be labeled as canonization.

### Note to AI (runtime posture for this section)

The content above addresses the authority rule. However, an AI running under this RolePack SHOULD actively declare its tier before starting canonization work, not only halt when it cannot proceed. Specifically:

- Before performing any canonization step, the AI SHOULD state in one line what tier it is operating in and what capability determined that (e.g., "Operating at Tier 2: Python `hashlib` and direct file writes available in the workspace"). Do this once per canonization session, not per step.
- If the environment is Tier 1 (chat response only; no deterministic runtime; no file emission), the AI MUST refuse the canonization claim up front and tell the user plainly, rather than attempting and producing fallback content that could be mistaken for canonical output.
- If tier is Indeterminate (capability cannot be verified), the AI MUST treat it as Not Tier 2 or Tier 3 and halt until verification completes.
- If the environment degrades mid-session (e.g., a tool that was available becomes unavailable), the AI MUST re-check tier before the next canonization step rather than assume prior capability persists.

The goal is to make the tier explicit so the user knows the canonization claim is grounded, and to prevent the degraded-to-Tier-1 silent failure where the AI narrates "canonization" output without actual byte-level emission.

---

<a id="mint-authority-abstraction-maa"></a>

## 7. §4350 — Mint Authority Abstraction (MAA)

Canonization requires a deterministic mint timestamp. Mint timestamp acquisition MUST be decoupled from provider-specific tools, UI elements, or runtime clocks. Canonization logic MUST consume mint time as input from an abstracted Mint Authority Provider (MAP).

<a id="mint-time-envelope-mte"></a>

### 7.1 §4352 — Mint Time Envelope (MTE)

Canonization MUST operate on a Mint Time Envelope (MTE) containing:

- `timestamp_local` — `YYYY-MM-DD HH:MM:SS GMT±HHMM`
- `timestamp_utc` — `YYYY-MM-DDTHH:MM:SSZ`
- `utc_offset` — `±HHMM`
- `timezone_iana` — IANA name or `UNKNOWN`

All timestamps MUST include seconds.

Canonization MUST NOT independently regenerate timestamps once an MTE has been latched.

<a id="mint-authority-ladder-mal"></a>

### 7.2 §4354 — Mint Authority Ladder (MAL)

Each environment MUST define a Mint Authority Ladder: an ordered list of acceptable MAP implementations.

Canonization MUST:

1. Attempt MAPs in ladder order.
2. Latch the first successful MTE.
3. Fail-closed if no acceptable MAP is available in STRICT mode.

STRICT mode is REQUIRED for canonical persistence artifacts.

<a id="latching-discipline"></a>

### 7.3 §4355 — Latching Discipline (MUST)

Upon successful MTE acquisition:

- The MTE MUST be latched for the duration of the canonization attempt.
- ALL filename timestamps, header timestamps, and manifest timestamps MUST derive exclusively from the latched MTE.
- Partial regeneration of timestamps is PROHIBITED.

This is the discipline that makes §4409 timestamp alignment verifiable: if every surface traces to the same latched MTE, alignment holds by construction.

---

<a id="timestamping"></a>

## 8. §4400 / §4401 / §4407 — Timestamping

### §4400 — Filename pattern

Persistence artifacts MUST use:

```
<artifact>__YYYY-MM-DD_HHMMSS±HHMM.md
```

Each checkpoint MUST produce a new artifact.

### §4401 — Local Timezone Preservation for Minting (MUST)

When minting or canonizing persistence artifacts, agents MUST timestamp artifacts using the collaborator's configured working timezone offset (the "Local Offset") rather than defaulting to UTC.

The Local Offset MUST be expressed using the explicit `GMT±HHMM` form in human-facing timestamp fields, and MUST be reflected in the filename suffix as `±HHMM`.

Agents MUST NOT mint filenames using a `+0000` offset or Zulu format unless the collaborator's configured working timezone offset is explicitly GMT+0000.

If timezone cannot be reliably determined, fail closed per §2300; do NOT default to UTC (§4404).

### §4407 — Canonical Snapshot Timestamp Labeling (MUST)

When a canonical artifact includes a Canonical Protocol Snapshot header, snapshot timestamps MUST be presented using explicit bold-labeled fields:

```
**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±HHMM  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  
```

Both fields MUST be present. Labels MUST appear exactly as shown (including capitalization and parenthetical text). Each line MUST end with exactly two ASCII space characters before the LF newline (§4407.1), to render the Markdown hard-break.

For TITLEBLOCK-SCHEMA v1.0 conforming artifacts (Section 9), the timestamp fields live in the title block instead of the snapshot header; see Section 9 for the title-block field names.

---

<a id="titleblock-schema-v1-0"></a>

## 9. §4410.3 — TITLEBLOCK-SCHEMA v1.0

The title block is the machine-parseable identity block at the top of every canonical persistence artifact. It is the structural target of the pipeline's header update step (Section 10, step 2).

### Delimiters

The title block MUST be delimited by:

- Start: `[----- TITLEBLOCK-START -----]`
- End: `[----- TITLEBLOCK-END -----]`

### Line grammar

Between the delimiters, each field MUST be a single `key: value` line matching:

```
^([A-Za-z][A-Za-z0-9_-]*):\s*(.+)$
```

No Markdown inline formatting (no bold, italics, code spans, links, embedded code blocks). Blank lines inside the delimited region are permitted but carry no semantic meaning. Field order is not normative; tooling SHOULD preserve observed order on round-trip.

### Placement

The title block MUST be placed inside the non-normative header preamble, IMMEDIATELY AFTER the H1 title line and BEFORE the "Canonical Protocol Artifact" prose subheading (or its per-protocol equivalent). The H1 title line MUST remain the first non-empty line of the artifact.

### Universal required fields (MUST)

Every piton MUST include these nine fields with non-empty values:

```yaml
protocol_name: <string>
protocol_acronym: <string>
protocol_version: v<MAJOR>.<MINOR>.<PATCH>
artifact_classification: <piton class string>
canonical_timestamp_local: YYYY-MM-DD HH:MM:SS GMT±HHMM
canonical_timestamp_utc: YYYY-MM-DDTHH:MM:SSZ
timezone: <IANA time zone identifier>
utc_offset: ±HHMM
manifest_pointer: <relative filename>
```

### Universal optional field (MAY)

```yaml
release_track: <e.g., Pre-Release / Development Series, Stable>
```

When present, follows the universal required fields.

### Authored-artifact optional fields (MAY)

For authored-spec artifacts (protocol pitons and specification documents):

```yaml
original_author: <name or handle>
steward: <name or handle>
```

OMIT these on operational pitons (SSP, UCP, ECP, ADP, PFP) where no meaningful author referent exists.

### Per-type extension fields (`x_*` prefix)

Field names beginning with `x_` are reserved for per-piton-type extension fields. Overlays and tooling MUST NOT define extension fields without the `x_` prefix. Unknown fields without the `x_` prefix are conformance errors.

### Conformance

An artifact conforms to TITLEBLOCK-SCHEMA v1.0 when all of the following hold:

1. Delimiters appear in the required placement.
2. All nine universal required fields appear with non-empty values.
3. All present fields match the line grammar.
4. No unknown fields without the `x_` prefix appear.
5. Timestamp and fingerprint fields conform to their respective format citations (§4407, §4375).

Non-conforming title blocks MUST be treated as an integrity failure per §4480.

---

<a id="canonization-pipeline"></a>

## 10. §4408.1 — Canonization Pipeline

Canonization MUST follow this ordered pipeline. The agent MUST NOT treat "manifest generation" or "file emission" alone as canonization.

### Pipeline steps

1. **Finalize canonical filenames (MUST).**
   
   - Generate the canonical artifact filename using the §4400 timestamp pattern.
   - Generate the manifest filename by appending `.manifest.json` to the full artifact filename.
   - Both filenames derive exclusively from the latched MTE (§4355).

2. **Update in-artifact header timestamps (MUST).**
   
   - For TITLEBLOCK-SCHEMA v1.0 artifacts (Section 9), update `canonical_timestamp_local`, `canonical_timestamp_utc`, `timezone`, and `utc_offset`.
   - Header scope rule: see Section 10.1 below. Only fields inside the title block delimiters are updated; prose preamble content is NOT modified by canonization.

3. **Normalize and validate artifact bytes (MUST).**
   
   - Ensure UTF-8 encoding without BOM.
   - Ensure LF (`\n`) newline convention.
   - Verify horizontal-rule canonical form (`---`, §4370.11).
   - Do NOT silently transform content (no Markdown normalization, no smart-quote substitution, no whitespace collapse; §4370.10).

4. **Compute verification values on final bytes (MUST).**
   
   - Compute `sha256` of the final emitted bytes.
   - Compute `byte_count` of the final emitted bytes.
   - Compute `line_count` of the final emitted bytes.
   - Hashes computed on pre-finalized bytes MUST NOT be used for canonization.

5. **Generate authoritative manifest (MUST).**
   
   - Use the §4410.2 schema (Section 12).
   - Values from steps 1-4 populate the manifest.

6. **Emit retrievable artifact plus manifest files (MUST).**
   
   - Both files MUST be emitted as retrievable file outputs per §4410 (Section 13).
   - Inline codebox output alone is NOT emission; it is fallback assistance per §4410.1.

Failure MUST NOT be invoked until all ordered steps and applicable §4480.4.1 retry procedures (Section 14.3) have been attempted. If any required step cannot be completed after retry exhaustion, the agent MUST fail closed per §2300 and MUST NOT label the output canonized.

<a id="header-scoped-canonization"></a>

### 10.1 §4408.1.1 — Header-Scoped Canonization (MUST)

Canonization transforms MUST be header-scoped. For TITLEBLOCK-SCHEMA v1.0 artifacts, "header-scoped" means operating only on fields inside the `[----- TITLEBLOCK-START -----]` and `[----- TITLEBLOCK-END -----]` delimiters. Prose preamble sections surrounding the title block MUST NOT be altered by canonization.

Global pattern replacement across the entire artifact is PROHIBITED. If the canonization routine cannot structurally isolate the header, it MUST invoke §4480.4.1 preflight retry. Only if all retry attempts fail may canonization fail-closed.

---

<a id="timestamp-alignment-verification"></a>

## 11. §4409 — Timestamp Alignment Verification (MUST)

All alignment checks refer to a single latched MTE (§4355). Before emitting a canonized piton pair, the agent MUST verify that all timestamp representations are aligned.

The following MUST match the same mint event:

1. Filename timestamp (Local Offset) per §4400 and §4401.
2. Manifest timestamp fields reflecting the mint event.
3. Title-block `canonical_timestamp_local`, `canonical_timestamp_utc`, `timezone`, `utc_offset` fields per §4410.3.

If any of these do not match, the agent MUST NOT emit the artifact as canonized and MUST resolve the mismatch via §4480.4.1 (Section 14.3) and re-verify alignment before emission.

Alignment verification is the critical gate between pipeline completion and emission. Skipping it silently is a drift vector that the raw-hash check cannot catch (the hash would match a mis-labeled artifact perfectly).

---

<a id="canonization-manifest-schema"></a>

## 12. §4410.2 — Canonization Manifest Schema (MUST)

Each canonized piton MUST have a paired manifest file named `<artifact_filename>.manifest.json`. The manifest is authoritative for byte-level verification of the paired artifact.

### Required manifest shape

```json
{
  "schema": "agbs.persistence.manifest",
  "schema_version": "1.0.0",
  "artifact": {
    "filename": "<exact canonical filename including timestamp>",
    "classification": "<piton class string>",
    "protocol": "<e.g., AI Governance & Behavior Standards (AGBS)>",
    "protocol_version": "v<MAJOR>.<MINOR>.<PATCH>",
    "encoding": "UTF-8",
    "newline": "LF",
    "byte_count": <integer>,
    "line_count": <integer>,
    "sha256": "sha256:<lowercase hex SHA-256 of the canonical artifact bytes>"
  },
  "canonization": {
    "timestamp_local": "YYYY-MM-DD HH:MM:SS GMT±HHMM",
    "timestamp_utc": "YYYY-MM-DDTHH:MM:SSZ",
    "timezone": "<IANA timezone name when known>",
    "utc_offset": "±HHMM"
  }
}
```

### Rules

- `schema` and `schema_version` identify the schema and version; required.
- `artifact.*` fields are all required with the values and shapes shown.
- `canonization.timestamp_local` and `canonization.timestamp_utc` MUST match the title-block fields byte-exact. If they don't, §4409 catches it.
- `artifact.sha256` MUST carry the `sha256:` algorithm-identifier prefix per §4375 algorithm-agile fingerprint rule.
- The manifest MAY also include `notes` (array of strings), `tooling` (object), `supersedes` (object), and `verification` (object) as optional diagnostic fields. Optional fields MUST NOT reduce or replace required fields.

### Canonization Integrity Rule (§4410.2.5, MUST)

If any manifest field conflicts with the artifact content, the agent MUST fail closed per §2300 and MUST NOT label the artifact canonized.

---

<a id="canonical-artifact-emission-requirement"></a>

## 13. §4410 — Canonical Artifact Emission Requirement (MUST)

When an agent canonizes a piton, the agent MUST emit the canonical artifact AND its corresponding manifest as RETRIEVABLE file outputs, not merely as inline text.

"Retrievable file output" means the operator can obtain the exact bytes of each file using the platform's standard retrieval mechanism (attachments, downloads, file links, API return payloads, or equivalent).

If the platform cannot emit retrievable files after §2250 CDL confirms absence of the capability, the agent MUST fail closed per §2300 and MUST NOT claim canonization has been completed.

### §4410.1 — Fallback Assistance (MAY)

If retrievable file outputs cannot be emitted due to platform limitations, the agent MUST fail closed per §2300 and MUST NOT claim canonization has been completed. After failing closed, the agent MAY offer fallback assistance (presenting artifact contents in codeboxes for manual copy), but:

1. Such fallback output MUST NOT be labeled or treated as canonized.
2. The agent MUST clearly inform the operator that canonization has not completed.
3. The operator remains responsible for reconstructing canonical files externally if fallback methods are used.

---

<a id="anti-drift-hardening-mint-side"></a>

## 14. §4480 — Anti-Drift Hardening (mint-side)

### 14.1 §4480.1 — Raw Hash Supremacy Rule (MUST)

Canonical validity of a piton is determined exclusively by the raw cryptographic hash (SHA-256) and byte count recorded in its paired manifest.

No secondary hashes, normalization passes, format sentries, wrapper metadata, derived representations, or presentation-layer adjustments may override or substitute for the raw hash acceptance gate.

If raw hash verification fails on consumption, the artifact MUST be rejected as non-canonical.

This is the single acceptance gate. On the mint side, this means: the hash the agent writes into the manifest MUST be computed over the exact bytes the agent emits. Any post-hash transformation of the bytes (even a platform re-wrapping) invalidates the mint.

### 14.2 §4480.4 — Preflight Verification Gate (MUST)

Before minting any canonical piton, the agent MUST perform a preflight verification pass. Preflight verification MUST confirm that the artifact already satisfies all required canonical invariants, including but not limited to:

- UTF-8 encoding without BOM
- LF newline usage
- canonical Markdown structural conventions
- absence of unintended typographic substitution
- TITLEBLOCK-SCHEMA v1.0 conformance (Section 9) for TITLEBLOCK-schema artifacts

Preflight verification MUST NOT rewrite, normalize, or otherwise modify artifact content. Agents MUST verify that export or delivery steps have not altered canonical bytes prior to artifact minting.

Preflight validation failures MUST trigger §4480.4.1 retry procedures prior to invoking §2300 fail-closed.

### 14.3 §4480.4.1 — Preflight Retry and Self-Recovery (MUST)

If preflight verification fails due to formatting, whitespace, or timestamp-field conformance errors confined to the canonization transform surface (header timestamp lines and their required trailing whitespace), the agent MUST attempt self-recovery as follows:

1. Identify the minimum corrective edit(s) required to satisfy the violated rule(s).
2. Apply only those minimum corrective edit(s).
3. Re-run the full preflight verification gate on the candidate output.
4. Repeat steps 1-3 up to N attempts.

N MUST be at least 2 and MUST NOT exceed 5.

Retry and self-recovery procedures MUST be exhausted prior to invoking §2300 fail-closed.

If a candidate output passes preflight, the agent MUST proceed to hashing and emission immediately. Corrective normalization performed during retry does not violate §2400 determinism, provided the final canonical bytes are uniquely determined by the ordered pipeline and latched MTE.

If all N attempts fail, canonization MUST fail closed and no canonical artifact pair may be emitted.

### 14.4 §4480.9 — Output Verification (MUST)

Before presenting or delivering an artifact as canonical, agents MUST verify that emitted output conforms byte-for-byte to the canonical artifact used for verification.

If emitted output differs, the agent MUST fail closed per §2300 and regenerate or request correction.

In practice this is a last-mile check: hash the file the operator will actually receive, compare against the manifest hash, and refuse delivery on mismatch.

---

<a id="markdown-and-whitespace-discipline"></a>

## 15. §4411 — Markdown and Whitespace Discipline

Condensed here; load full AGBS §4411 for the complete normative text.

### §4411 Prose Line Wrapping (MUST)

In canonized pitons, prose paragraphs MUST NOT be hard-wrapped at fixed column widths. Prose paragraphs MUST be emitted as single logical lines separated only by blank lines between paragraphs, except where formatting requires otherwise (lists, tables, code blocks, or formats whose syntax requires line separation).

### §4411.2 Markdown Rendering-Sensitive Whitespace Discipline (MUST)

Applies to Markdown artifacts and Markdown patch text only.

1. If the artifact uses rendering-sensitive whitespace for intended formatting (Markdown hard line breaks via two trailing spaces, as in §4407.1 timestamp lines), that whitespace MUST be preserved exactly.
2. Agents MUST NOT remove, collapse, or normalize whitespace required to preserve intended Markdown rendering.
3. Agents MUST NOT introduce rendering-sensitive whitespace unless required for intended formatting.

### §4411.4 Newline Encoding Discipline (MUST)

Canonical pitons MUST use LF (`\n`) newline encoding. Agents MUST NOT emit canonized artifacts using CRLF or mixed newline encodings.

If newline encoding differs from canonical LF at verification time, agents MUST normalize to LF prior to computing verification values or MUST fail closed per §2300.

---

<a id="piton-types-brief-classification"></a>

## 16. Piton types (brief classification)

Pitons are classified by artifact type. The `artifact_classification` field in the title block (Section 9) carries the class string.

Classes recognized by AGBS v1.0.0:

- **Canonical Persistence Artifact (Piton)** — the baseline class for protocol canonicals (AGBS itself, UKOS, EKOS).
- **Session State Piton (SSP)** — session continuity checkpoint (§4390, §4414); authoritative for rehydration. Consumed by the Reconstruction RolePack.
- **Project File Piton (PFP)** — snapshot of a project artifact (.py, .docx, .xlsx, etc.) for recovery or branching. Canonization optional; see §4413.
- **Authority Domain Piton (ADP)** — domain-scoped authority anchor (overlay governance).
- **User Configuration Piton (UCP)** — user-scoped configuration snapshot (UKOS).
- **EKOS Configuration Piton (ECP)** — enterprise-scoped configuration snapshot (EKOS).
- **AGBS Attestation Piton (ATP)** — conformance declaration against a specific AGBS canonical version (§8800). Minted through this pipeline; content and verification governed by the Attestation RolePack.

If the operator requests a piton or checkpoint without specifying artifact type, the agent MUST request clarification (§4415) before minting. Assuming SSP vs PFP (or any other class) based on context alone is a §2300 fail-closed condition.

For full per-class requirements (field sets, schema versions, scope rules), load full AGBS §4390, §4413, §4414, §8810.

---

<a id="compliance-self-check-mint-flow"></a>

## 17. Compliance self-check (mint flow)

Before emitting a canonized piton pair, the agent MUST verify:

### Capability and authority

- [ ] §2250 CDL determined capability BEFORE §2300 fail-closed was considered.
- [ ] Execution environment is Tier 2 or Tier 3 per §4106. Tier 1 attempts are refused.
- [ ] A deterministic runtime (not just the LLM) computed the final hash and emitted the final bytes.

### MTE and timestamping

- [ ] MTE acquired from the Mint Authority Ladder in STRICT mode; first successful acquisition latched.
- [ ] Filename offset suffix, title-block `canonical_timestamp_local` / `canonical_timestamp_utc` / `timezone` / `utc_offset`, and manifest `canonization.*` fields ALL trace to the same latched MTE.
- [ ] Local Offset used (§4401); UTC/Zulu only if the collaborator's working timezone is actually GMT+0000.

### Title block (§4410.3 conformance)

- [ ] Delimiters present: `[----- TITLEBLOCK-START -----]` / `[----- TITLEBLOCK-END -----]`.
- [ ] All nine universal required fields present with non-empty values.
- [ ] All fields match the line grammar (no Markdown formatting inside the block).
- [ ] No unknown fields without `x_` prefix.
- [ ] `release_track`, `original_author`, `steward` present only when applicable.

### Pipeline

- [ ] All six §4408.1 steps executed in order.
- [ ] Header-scoped canonization (§4408.1.1) respected; prose preamble not modified.
- [ ] `sha256`, `byte_count`, `line_count` computed on the FINAL emitted bytes, not an interim version.

### Alignment (§4409)

- [ ] Filename timestamp, title-block timestamps, and manifest timestamps all agree.
- [ ] Alignment re-verified after any §4480.4.1 retry.

### Manifest (§4410.2)

- [ ] `schema: "agbs.persistence.manifest"`, `schema_version: "1.0.0"` present.
- [ ] All required `artifact.*` and `canonization.*` fields present.
- [ ] `sha256` carries the `sha256:` prefix (§4375).

### Preflight and emission

- [ ] §4480.4 preflight verification passed (UTF-8 no BOM, LF newlines, canonical Markdown, TITLEBLOCK-SCHEMA conformance).
- [ ] If preflight failed initially, §4480.4.1 retry attempted (bounded to N ≤ 5) before any fail-closed.
- [ ] §4480.9 output verification passed: emitted bytes hash matches manifest `sha256`.
- [ ] Both files emitted as retrievable outputs (§4410); inline-only is NOT emission.

### Fallback (if applicable)

- [ ] If retrievable emission was impossible after CDL confirmed the absence, fail-closed invoked per §2300 and the operator told canonization did NOT complete. Fallback codebox output, if any, was NOT labeled canonized.

If any check fails after deterministic correction and bounded retry, fail closed per §2300.

---

<a id="revision-history"></a>

## 18. Revision history

<a id="v1-1-0"></a>

### v1.1.0 — 2027-01-01

v1.1.0 release tracking AGBS v1.1.0. Source rebased to `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` (`sha256:3267f595d861cc60fc893efcdcc278a9efa6bd8c8890d2fe73603929b0e2f63f`). This RolePack cites no sections modified in AGBS v1.1.0; changes were concentrated in §6000 Software Collaboration Protocols, which this pack does not cite. Metadata-only bump; no pack body changes.

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.1.2; filename and Document line bumped to the v1.0.0 release version.

<a id="v0-1-2"></a>

### v0.1.2 — 2026-12-12

Added "Note to AI (runtime posture for this section)" subsection to §6 Tier Gating, formalizing active tier declaration before canonization work, up-front refusal of Tier 1 claims, Indeterminate-as-Not-Tier-2/3 handling, and mid-session tier re-check on environment degradation. No other changes.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (22 anchors including the four nested subsections §4352, §4354, §4355, §4408.1.1); updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft. Core behavioral anchors (§2300/§2400/§2401) included verbatim pending Kernel RolePack loading convention. §4106 tier gating in full. §4350 MAA family: §4352 MTE, §4354 MAL, §4355 latching discipline in full. §4400/§4401/§4407 timestamping. §4410.3 TITLEBLOCK-SCHEMA v1.0 in full with delimiters, line grammar, placement, universal required fields, optional fields, extension-field prefix rule, conformance criteria. §4408.1 six-step pipeline in full with §4408.1.1 header-scoped canonization. §4409 timestamp alignment verification. §4410.2 manifest schema in full with required JSON shape and integrity rule. §4410 emission requirement with §4410.1 fallback assistance. §4480.1 raw hash supremacy, §4480.4 preflight gate, §4480.4.1 retry (N 2-5), §4480.9 output verification. §4411 whitespace and newline discipline condensed. Piton type classification brief (SSP, PFP, ADP, UCP, ECP, ATP) with cross-references to specialized packs. Source anchored at AGBS v1.0.0 mint 2026-12-11_155012-0800. Companion to Reconstruction RolePack; together they form the `rolepacks/persistence/` subdirectory per 2026-12-12 layout decision.
