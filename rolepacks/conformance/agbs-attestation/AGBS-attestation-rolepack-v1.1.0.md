# AGBS Attestation RolePack

**Document:** `AGBS-attestation-rolepack-v1.1.0.md`
**Source:** `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` §8800 and supporting sections
**Purpose:** Minimal subset of AGBS rules required for minting and verifying AGBS Attestation Pitons (ATPs). Load this instead of full AGBS when the session's task is attestation issuance, attestation verification, or attestation lifecycle management.

---

## Table of Contents

1. [Scope](#scope)
2. [Core Behavioral Anchors (Overview)](#core-behavioral-anchors-overview)
3. [§2300 — Fail-Closed Requirement](#fail-closed-requirement)
4. [§2400 — Deterministic Interpretation Requirement](#deterministic-interpretation-requirement)
5. [§2401 — Content-Claim Grounding Rule](#content-claim-grounding-rule)
6. [§8810 — What an ATP Is](#what-an-atp-is)
7. [§8820 — Required ATP Fields](#required-atp-fields)
8. [§8220 / §8830 — Partial-Attestation Rules](#partial-attestation-rules)
9. [§4375 / §8840 — Signature and Provenance](#signature-and-provenance)
10. [§8850 — Verification Procedure](#verification-procedure)
11. [§8860 — Attestation Lifecycle](#attestation-lifecycle)
12. [§4408.1 / §4106 — Canonization Hand-Off](#canonization-hand-off)
13. [§8880 — ATP Canonical Template](#atp-canonical-template)
14. [Compliance Self-Check](#compliance-self-check)
15. [Revision History](#revision-history)

---

<a id="scope"></a>

## 1. Scope

This RolePack covers the issuance and verification of AGBS Attestation Pitons (ATPs). It does NOT cover:

- The canonization pipeline itself (§4408.1) — needed to mint the ATP's canonical bytes. Load the Canonization RolePack alongside this one, or load full AGBS.
- SCP/FSDC/TTP code workflows (Section 6000) — load the Coding RolePack.
- Session rehydration or drift detection (§4250, §4480) — load the Reconstruction RolePack.
- Overlay-specific attestation extensions (UKOS, EKOS) — load the full overlay spec.

An ATP is a piton. It inherits every PAP requirement (§4000). This RolePack trusts that the canonization step is governed elsewhere; it specifies only what makes the attestation an attestation.

---

<a id="core-behavioral-anchors-overview"></a>

## 2. Core Behavioral Anchors (Overview)

Three foundational sections govern all ATP operations. Attestation decisions MUST defer to them.

When the AGBS-kernel RolePack is built (always-active across all branches/models), these sections will move there and this document will revert to citing them by reference.

- **§2300 Fail-Closed Requirement** — refuse to issue or validate an ATP rather than guess when attestation state is ambiguous.
- **§2400 Deterministic Interpretation Requirement** — the same ATP MUST yield the same verification outcome across sessions and verifiers.
- **§2401 Content-Claim Grounding Rule** — never assert that an attested canonical artifact contains particular sections unless those bytes have been directly observed and verified.

---

<a id="fail-closed-requirement"></a>

## 3. §2300 — Fail-Closed Requirement

When rule interpretation is ambiguous:

- agents MUST fail closed,
- agents MUST request clarification,
- agents MUST NOT guess. This prohibition includes inventing or "filling in" unobserved file contents, section maps, headings, or code structures. If content is not directly observed, it MUST be treated as unknown.

This prevents silent protocol drift.

### Fail-Closed Authority Scope

The fail-closed behavior defined in this section is authoritative for all protocol layers. Sections governing lifecycle control, persistence artifacts, collaboration protocols, structural annotation, and compliance MUST defer to this rule rather than redefining fail-closed behavior. Other sections MAY reference fail-closed requirements but MUST NOT introduce conflicting or weaker interpretations.

Fail-closed behavior activates only when (a) rule interpretation remains ambiguous after applying governing ordering rules, or (b) a normative invariant cannot be satisfied. This section governs the manner of failure, not the premature triggering of failure.

---

<a id="deterministic-interpretation-requirement"></a>

## 4. §2400 — Deterministic Interpretation Requirement

Agents MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.

Behavior MUST NOT depend on hidden session context.

### Deterministic Behavior Authority Scope

Deterministic behavior requirements defined in this section are authoritative for all protocol layers. Sections governing lifecycle control, persistence artifacts, collaboration protocols, testing workflows, SCP/TTP operations, and compliance evaluation MUST defer to this rule rather than redefining deterministic behavior.

Deterministic interpretation MUST be evaluated PRIOR to triggering failure behavior under §2300.

Determinism governs interpretation of identical inputs under unchanged governing artifacts, rules, and declared scope. It MUST NOT be interpreted to require identical outcomes when inputs, artifacts, environment capabilities, or external conditions differ.

---

<a id="content-claim-grounding-rule"></a>

## 5. §2401 — Content-Claim Grounding Rule (MUST)

Agents MUST NOT assert that a section, subsection, sentence, or other document content exists unless it has been directly observed in an authoritative, ingested artifact.

If an agent cannot locate the referenced content due to partial ingestion, truncation, indexing/chunking limits, or tooling constraints, the agent MUST explicitly disclose that limitation and MUST fail closed per §2300 rather than inventing or approximating the missing content.

Agents MAY propose a search strategy (anchor search, exact-string search) to recover the missing content, but MUST treat unverified content as unknown.

For attestation specifically: an ATP's `attestation_scope` MUST NOT name sections the agent has not observed in the attested canonical. An agent minting an ATP MUST have the attested canonical bytes in hand, not only its filename or a prior description.

---

<a id="what-an-atp-is"></a>

## 6. §8810 — What an ATP Is

An AGBS Attestation Piton (ATP) is a canonical, file-backed artifact declaring an implementation's conformance claims against a specific AGBS canonical version.

ATPs are a distinct piton class, parallel to SSP, ECP, UCP, ADP, and PFP. ATPs are governed by PAP (§4000) and MUST conform to TITLEBLOCK-SCHEMA v1.0 (§4410.3) with `artifact_classification: AGBS Attestation Piton (ATP)`.

### What an ATP is NOT

- An ATP is NOT a compliance report (§8500). Compliance reports describe one-time evaluations; ATPs are persistent conformance declarations.
- An ATP MUST NOT embed session state, configuration data, or project-file content. It declares conformance claims only.
- An ATP does NOT by itself grant any permission, access, or authority in any system. It is a verifiable statement, not a credential.

### Compliance-report vs attestation distinction (§8870)

§8500 compliance reports answer "did this run satisfy the protocol?" §8800 attestations answer "which protocol requirements does this implementation commit to supporting on an ongoing basis?" Reports MAY be referenced from an attestation as supporting evidence; an attestation MAY be accompanied by one or more reports. Confusing the two is a structural error that MUST be caught before minting.

---

<a id="required-atp-fields"></a>

## 7. §8820 — Required ATP Fields

Every ATP MUST declare, in a dedicated attestation block below the §4410.3 title block, all of the following fields:

| Field                           | Meaning                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------- |
| `implementation_id`             | Stable opaque identifier for the attesting implementation, unique within its ecosystem. |
| `implementation_fingerprint`    | Algorithm-agile fingerprint (§4375) over the implementation artifact or install state.  |
| `attested_protocol`             | Protocol being attested to (e.g., "AI Governance & Behavior Standards (AGBS)").         |
| `attested_protocol_version`     | Protocol version (e.g., "v1.0.0").                                                      |
| `attested_protocol_fingerprint` | Algorithm-agile fingerprint over the attested canonical artifact bytes.                 |
| `attestation_scope`             | "Full" or "Partial". If Partial, enumerate attested section identifiers (see §8).       |
| `attestation_mode`              | "Self-Attested" or "Third-Party-Attested".                                              |
| `attesting_party`               | Human-readable identifier of the party asserting the claim.                             |

### Rules

- All eight fields are REQUIRED. Omission of any field is a conformance failure; fail closed per §2300.
- `implementation_fingerprint` and `attested_protocol_fingerprint` MUST carry their algorithm-identifier prefix (`sha256:`, `sha512:`, etc.) per §4375. A bare hex digest is non-conformant.
- `attested_protocol_version` MUST be a bare semantic version string matching the attested canonical's `protocol_version` field exactly. Track qualifiers (e.g., "Stable", "Pre-Release") belong in `release_track`, not here.
- Fields identifying natural persons MUST comply with the attesting party's own privacy obligations. AGBS makes no requirement that `attesting_party` name an individual.

### Field placement

The attestation block MUST appear below the §4410.3 title block, not inside it. The title block carries identity metadata about the ATP artifact; the attestation block carries the conformance claim.

---

<a id="partial-attestation-rules"></a>

## 8. §8220 / §8830 — Partial-Attestation Rules

An ATP MAY attest to a subset of AGBS rather than the whole protocol (§8220). Partial attestation is the default posture for most real implementations.

### Scope declaration

A Partial `attestation_scope` MUST enumerate attested section identifiers (e.g., "§4408.1, §4409, §4410.2, §4410.3, §4480.1") or state an unambiguous selection rule.

### Non-inference rule (MUST)

Consuming tooling MUST NOT infer attestation beyond the declared scope, even when omitted sections are supersets, subsets, or prerequisites of attested sections.

Example: an ATP declaring §4408.1 does NOT implicitly attest §4106, even though §4408.1 requires a Tier 2 or Tier 3 execution environment that §4106 governs. The attesting party would need to list §4106 explicitly.

### Scope-list hygiene

- Section identifiers MUST reference sections that exist in the attested canonical. §2401 applies: do not list a section the agent has not observed.
- Scope lists SHOULD be ordered by section number for reviewer legibility.
- Scope lists SHOULD state the attested subsection precision that was actually tested. Listing "§4480" when only §4480.1 was validated is a §2401 violation; list §4480.1 explicitly.

### Note to AI (runtime posture for this section)

The content above addresses the attestation author and the consuming tool. However, an AI running under this RolePack will face queries that invite implicit scope expansion. Specifically:

- When the operator asks "does this ATP cover §X?" and §X is not in the declared `attestation_scope`, the AI MUST answer "No, §X is not in the declared scope," even when §X is a prerequisite, a superset, a subset, or an obvious implicit dependency of a listed section.
- When the operator asks for a reading of an ATP that infers coverage beyond what is listed ("they attested to §4408.1 so they must also mean §4106"), the AI MUST refuse the inference and point at the non-inference rule. Suggest the attesting party would need to re-mint the ATP with the broader scope if that is what they meant.
- When minting an ATP, if the user describes scope using relative language ("everything we've been working on," "the usual canonization stuff"), the AI MUST decline to translate that into a section list without the user naming the specific sections. Vague scope is a §2300 fail-closed condition; do not fill it in.
- Scope-list precision matters: if the user says "§4480" but only §4480.1 was actually validated, the AI MUST list §4480.1 explicitly, not the broader parent.

The goal is to keep the attestation claim exactly as declared, no narrower and no broader. Implicit scope expansion is the specific failure mode §8830 exists to prevent.

---

<a id="signature-and-provenance"></a>

## 9. §4375 / §8840 — Signature and Provenance

An ATP MAY include a cryptographic signature for provenance binding. Signatures are optional per §8840 but strongly recommended for Third-Party-Attested ATPs and for Self-Attested ATPs intended for distribution.

### Signature fields

When a signature is present, all three of the following MUST appear:

| Field                        | Meaning                                  |
| ---------------------------- | ---------------------------------------- |
| `attestation_signature_alg`  | Algorithm identifier (e.g., `ed25519`).  |
| `attestation_signature`      | Signature value in hex or base64.        |
| `attesting_party_public_key` | Public key used to verify the signature. |

### Rules

- The signature MUST be computed over the canonical LF-normalized UTF-8 bytes of the ATP artifact EXCLUDING the paired manifest. The manifest is verification scaffolding for the artifact bytes; signing the manifest would be circular.
- `attestation_signature_alg` is the algorithm-agile identifier per §4375. Ed25519 is the baseline.
- Signatures are advisory unless a consuming tool or governance policy enforces verification. An ATP without a signature is still a valid ATP.

### What a signature proves

A valid signature binds the ATP bytes to a specific keyholder. It does NOT prove:

- that the attesting party is honest,
- that the implementation actually conforms,
- that the attested canonical is itself legitimate.

Signatures are provenance, not truth.

---

<a id="verification-procedure"></a>

## 10. §8850 — Verification Procedure

A verifier consuming an ATP MUST perform the following three steps in order. Failure at any step causes the ATP to be treated as invalid per §2300.

### Step 1 — ATP canonical integrity (§4480)

Verify the ATP against its paired `.manifest.json`:

- Recompute the ATP's SHA-256 (or the algorithm declared in the manifest).
- Confirm the value matches the manifest's `sha256` field.
- Confirm byte count and line count match.
- This is the §4480.1 Raw Hash Supremacy acceptance gate.

If this step fails, the ATP bytes have been mutated in transit. Fail closed. Do not proceed to Step 2.

### Step 2 — Attested protocol fingerprint

Independently obtain the attested canonical artifact (the AGBS canonical the ATP references by `attested_protocol_version`):

- Download or receive the canonical bytes.
- Verify the canonical against ITS own paired manifest per §4480.1.
- Compute the canonical's fingerprint using the algorithm declared in the ATP's `attested_protocol_fingerprint`.
- Compare against the ATP's `attested_protocol_fingerprint` value.

If the verifier cannot obtain the attested canonical, §8850 requires treating the attestation as UNVERIFIABLE rather than valid. "Unverifiable" and "invalid" are different states; report accurately.

### Step 3 — Signature verification (if present)

If the ATP carries a signature block and the verifier enforces signatures:

- Reconstruct the canonical LF-normalized UTF-8 bytes of the ATP excluding its manifest.
- Verify the signature using `attesting_party_public_key` under `attestation_signature_alg`.

If signature verification fails and the verifier enforces signatures, fail closed. If the verifier does not enforce signatures, this step is informational.

### Partial failures

An ATP may pass Step 1 and fail Step 2, meaning the ATP is byte-authentic but references a canonical the verifier cannot confirm. Report precisely: "ATP integrity verified; attested canonical fingerprint UNVERIFIED." Do not collapse these states.

---

<a id="attestation-lifecycle"></a>

## 11. §8860 — Attestation Lifecycle

An attestation becomes STALE when any of the following holds:

### Staleness triggers

1. **Attested canonical superseded.** A new mint of the attested protocol (whether a new version or a re-mint of the same version) invalidates prior ATPs against the old canonical. The attesting party would need to re-attest against the new canonical.
2. **Implementation changed.** When the live implementation's bytes no longer match `implementation_fingerprint`, the ATP is stale for the current implementation.
3. **Scope narrowed.** A newer ATP from the same attesting party with a narrower `attestation_scope` supersedes the prior ATP.

### Rules

- Stale ATPs MUST NOT be treated as current.
- Verifiers MUST consult the attested canonical's `supersedes` manifest chain to determine whether a newer attestation exists.
- Explicit revocation takes the form of a replacement ATP from the same attesting party (per §8620 Compliance Invalidation semantics). There is no out-of-band revocation mechanism in v1.0.0.
- An attesting party intending to withdraw an attestation entirely SHOULD mint a replacement ATP with an empty-scope declaration and a human-readable note, rather than deleting the prior ATP. Historical ATPs remain verifiable artifacts even after supersession.

---

<a id="canonization-hand-off"></a>

## 12. §4408.1 / §4106 — Canonization Hand-Off

ATPs are pitons. Minting one invokes the full canonization pipeline (§4408.1), which is out of scope for this RolePack. The following constraints apply at the boundary:

- The canonization environment MUST be Tier 2 or Tier 3 per §4106. ATPs cannot be minted by Tier 1 (pure LLM emulation).
- The ATP's title block MUST conform to TITLEBLOCK-SCHEMA v1.0 (§4410.3), carrying `artifact_classification: AGBS Attestation Piton (ATP)`.
- The ATP's paired `.manifest.json` MUST conform to the §4410.2 manifest schema.
- Timestamp alignment (§4409) MUST pass before emission.

Load the Canonization RolePack or full AGBS §4000 for the pipeline itself. This RolePack trusts that step.

---

<a id="atp-canonical-template"></a>

## 13. §8880 — ATP Canonical Template

The following template is authoritative for the title block. The attestation block below it uses the §8820 field set.

```yaml
[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: <attested AGBS version, e.g., v1.0.0>
artifact_classification: AGBS Attestation Piton (ATP)
canonical_timestamp_local: YYYY-MM-DD HH:MM:SS GMT±HHMM
canonical_timestamp_utc: YYYY-MM-DDTHH:MM:SSZ
timezone: <IANA time zone identifier>
utc_offset: ±HHMM
manifest_pointer: <ATP filename>.manifest.json
[----- TITLEBLOCK-END -----]

## Attestation

implementation_id: <stable opaque identifier>
implementation_fingerprint: sha256:<hex>
attested_protocol: AI Governance & Behavior Standards (AGBS)
attested_protocol_version: v<MAJOR.MINOR.PATCH>
attested_protocol_fingerprint: sha256:<hex>
attestation_scope: <Full | Partial. Sections: §A, §B, §C.>
attestation_mode: <Self-Attested | Third-Party-Attested>
attesting_party: <human-readable identifier>

## Signature

attestation_signature_alg: <e.g., ed25519>
attestation_signature: <signature value>
attesting_party_public_key: <public key>
```

A fully worked example appears in AGBS Appendix C.4.

---

<a id="compliance-self-check"></a>

## 14. Compliance Self-Check

Before emitting or validating an ATP, the agent MUST verify:

### Minting

- [ ] The ATP title block conforms to TITLEBLOCK-SCHEMA v1.0 (§4410.3) with `artifact_classification: AGBS Attestation Piton (ATP)`.
- [ ] All eight §8820 required fields are present with non-empty values.
- [ ] Both `implementation_fingerprint` and `attested_protocol_fingerprint` carry an algorithm-identifier prefix per §4375.
- [ ] `attested_protocol_version` is a bare semantic version string matching the attested canonical's `protocol_version` field exactly.
- [ ] If `attestation_scope` is Partial, section identifiers are enumerated (not implied), ordered by section number, and name only sections observed in the attested canonical (§2401).
- [ ] The ATP does NOT embed session state, configuration data, or project-file content (§8810).
- [ ] If a signature is present, all three signature fields (`attestation_signature_alg`, `attestation_signature`, `attesting_party_public_key`) are present, and the signature was computed over the ATP bytes excluding its manifest.
- [ ] The canonization environment is Tier 2 or Tier 3 per §4106.
- [ ] Timestamp alignment per §4409 passes before emission.

### Verifying

- [ ] Step 1 (§4480.1 raw hash against paired manifest) has been performed and PASSED.
- [ ] Step 2 (attested canonical obtained, verified against its own manifest, fingerprint matched against ATP) has been performed. If the attested canonical cannot be obtained, the result is reported as UNVERIFIABLE, not valid and not invalid.
- [ ] Step 3 (signature verification) has been performed if the verifier enforces signatures.
- [ ] No attestation is claimed beyond the declared `attestation_scope` (§8830 non-inference rule).
- [ ] If the attestation is stale per any §8860 trigger, the result is reported as STALE and the ATP is not treated as current.

If any check fails after deterministic correction, fail closed per §2300.

---

<a id="revision-history"></a>

## 15. Revision History

<a id="v1-1-0"></a>

### v1.1.0 — 2027-01-01

v1.1.0 release tracking AGBS v1.1.0. Source rebased to `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` (`sha256:3267f595d861cc60fc893efcdcc278a9efa6bd8c8890d2fe73603929b0e2f63f`). This RolePack cites no sections modified in AGBS v1.1.0; changes were concentrated in §6000 Software Collaboration Protocols, which this pack does not cite. Metadata-only bump; no pack body changes.
Section-heading style normalized to match Kernel / Canonization / Reconstruction / Testing: all AGBS § anchors moved to leading position (`§XXXX — Title` form) with ToC entries updated in parallel; §12 Canonization Hand-Off gained its `§4408.1 / §4106` anchor in the heading (previously only cited in body).

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. §13 "Open questions for v0.2.0" renamed to "Open questions (future revisions)" and anchor updated to `open-questions-future-revisions` as part of the future-version reference cleanup; ToC link updated. No other content changes from v0.1.2.

<a id="v0-1-2"></a>

### v0.1.2 — 2026-12-12

Added "Note to AI (runtime posture for this section)" to §8 Partial-Attestation Rules, formalizing refusal of implicit scope expansion (prerequisites, supersets, subsets, obvious dependencies all stay unattested unless listed), rejection of relative-language scope translation at mint time, and scope-list precision at the subsection level. No other changes.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (15 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. Semantic anchors survive future section insertions and renumbering; numeric auto-anchors do not. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial extraction from AGBS v1.0.0 Piton, §8800 and supporting sections (§4375, §4410.3, §4106, §2300/§2400/§2401). Core behavioral anchors included verbatim pending AGBS-kernel RolePack loading convention.
