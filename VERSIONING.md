# AGBS Versioning and Stability Policy

This document sets out the versioning scheme, stability commitments, and deprecation lifecycle for the AGBS protocol suite (AGBS, UKOS, EKOS, SSSC, `.artc` tooling).

The normative protocol-level change-governance rules live in AGBS Section 9000 (Change & Version Governance Framework). This file is the public-facing commitment adopters can rely on; the protocol itself governs the mechanics.

## Versioning Scheme

AGBS uses semantic versioning (MAJOR.MINOR.PATCH), with the version field mapped to the change classifications in AGBS §9300:

- **MAJOR**: breaking changes per §9330. Examples: removing a MUST, renaming a section anchor, changing a normative field name in a schema.
- **MINOR**: additive behavioral changes per §9320. Examples: adding a new section, adding a MAY-level requirement, adding a new `x_*` extension field reservation.
- **PATCH**: non-behavioral changes per §9310. Examples: wording clarifications, prose fixes, cross-reference repairs, non-normative explanatory additions.

Version identifiers are declared on canonical artifacts per §9210. Timestamped persistence artifacts (pitons) serve as authoritative protocol snapshots per §9220.

## Pre-Release Phase (v0.x)

During the v0.x pre-release phase, the protocol suite reserves the right to make breaking changes between any two mints. Breaking changes within v0.x are documented in each mint's manifest notes and in the CHANGELOG, but no cross-mint compatibility is promised.

Canonical evolution during pre-release is tracked by mint timestamp on paired manifests rather than by minor version bumps. v1.0.0 marks the first stable release; the v0.x line does not receive patch releases after v1.0.0 lands.

## Stable Phase (v1.x and beyond)

Once a MAJOR version has shipped stable (first v1.0.0), the following commitments apply to all MINOR and PATCH releases within that MAJOR line:

### Backward Compatibility

Within a v1.x line (and within any subsequent MAJOR line's MINOR and PATCH releases):

- No MUST or SHOULD requirement is removed, weakened, or inverted.
- No section anchor (e.g., `#agbs-4410-3`) is removed or renamed.
- No normative field name (e.g., title block field names defined in §4410.3) is removed or renamed.
- New requirements MAY be added at the MAY level. Promotions to SHOULD or MUST require a MAJOR bump.
- The §4410.3 TITLEBLOCK-SCHEMA field set and its line-grammar regex are frozen. Additions happen via the `x_*` extension prefix defined in §4410.3.5.4.
- The §4410.2 Manifest Schema required field set is frozen. New manifest fields are optional and MAY be added.
- The §4408 canonization pipeline step order is frozen. New steps are additive and MUST preserve the ordering constraints declared in §4408.1.

### Additive Changes (MINOR)

New sections, new MAY-level requirements, and new `x_*` extension field reservations are MINOR changes. A MINOR bump means adopters can safely upgrade without changing existing conformant behavior.

New overlays (parallel in position to UKOS or EKOS) and new piton types (parallel to SSP, ECP, UCP, ADP, PFP, ATP) are MINOR changes to AGBS when they extend the artifact-class landscape without altering the existing classes' normative requirements.

### Documentation and Prose (PATCH)

Wording clarifications, prose fixes, cross-reference repairs, and non-normative explanatory additions are PATCH. Per §9310, patches SHOULD preserve behavioral interpretation. PATCH releases MUST NOT introduce new normative requirements at any level.

## Deprecation Lifecycle

When a MUST or SHOULD requirement must change in a breaking way:

1. The requirement is marked DEPRECATED in a MINOR release. The MINOR release's CHANGELOG MUST describe the deprecation and the migration path.
2. Deprecated requirements remain in force until the next MAJOR release.
3. The MAJOR release removes the deprecated requirement. The MAJOR release's CHANGELOG MUST enumerate every removed deprecation.
4. Grace period: no less than one MINOR release separates a DEPRECATED marker from its removal in the next MAJOR. In practice, expect a longer grace period on items that affect schema shape, manifest structure, or artifact classification.

Deprecated terminology in Appendix A is marked `(DEPRECATED TERM)` with a pointer to the replacement term. See EKOS Appendix A for existing examples (`Enterprise Overlay`, `Overlay Attachment`).

## Breaking-Change Declaration

Per §9330, breaking changes MUST be explicitly identified. The MAJOR release's CHANGELOG MUST enumerate every breaking change, each with:

- the affected section number or anchor,
- what changed,
- a migration path, provided when feasible per §9530.

A MAJOR release SHOULD also ship a dedicated MIGRATION.md walking adopters through each breaking change with concrete before/after examples.

## Supersession and Archival

Per §9400, supersession chains preserve historical protocol states. Superseded canonical artifacts remain reconstructable (§9420) and forward-and-backward traceable (§9430).

Each canonical mint's paired manifest `supersedes` block names the immediately-prior canonical by filename and sha256. The full supersession chain is reconstructable by walking these references.

Published releases (tagged in the Git repository and deposited to Zenodo) preserve the supersession chain across both platforms.

## Reference Tooling Compatibility

Reference tooling (the GUI canonization tool and any future conformance test suite) tracks the current v1.x release. Tooling for superseded MAJOR versions is maintained on a best-effort basis; critical security fixes to prior-MAJOR tooling are backported when feasible.

## Overlay Protocols

UKOS and EKOS inherit this versioning and stability policy by cross-reference from their respective §9150 sections. Overlay-local breaking changes follow the same MAJOR-release discipline as AGBS.

Overlay versions are tracked independently of AGBS versions. UKOS v1.y.z and EKOS v1.y.z may advance on their own schedules. Cross-protocol compatibility is declared in each overlay's §9000-series sections and recorded in each release's CHANGELOG.

## SSSC

SSSC releases on its own version line post-AGBS-v1.0.0 per the release plan. SSSC's stability policy will be published in its own repository's VERSIONING.md alongside its v1.0.0 release.

## .artc Tooling

The `.artc` family container tooling tracks AGBS §4240 and follows the same MAJOR.MINOR.PATCH discipline. Container format breaking changes (e.g., changes to wrapper semantics) are AGBS-MAJOR-level events because they affect the normative artifact wrapper.

## Attestation Across Versions

Implementations may declare conformance with specific AGBS versions via the §8800 Attestation Model. An attestation against AGBS v1.0.0 remains valid for the lifetime of the v1.x line, provided the implementation's `implementation_fingerprint` does not change. An attestation against v1.0.0 does NOT automatically carry forward to v2.0.0; a new attestation is required against each MAJOR line.

## Normative References

- AGBS §9000 — Change & Version Governance Framework
- AGBS §4000 — Persistence Artifact Protocol (artifact lifecycle)
- AGBS §4408 — Canonical Minting and Canonization Procedure
- AGBS §4410.2 — Canonization Manifest Schema
- AGBS §4410.3 — Title Block Schema
- AGBS §8800 — Attestation Model

---

This VERSIONING.md is not a canonical artifact under PAP. It is a public-facing repository document that may be updated independently of AGBS canonical mints. Material changes to VERSIONING.md SHOULD be announced in the CHANGELOG alongside the AGBS canonical release they accompany.
