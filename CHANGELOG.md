# Changelog

This file tracks public-facing releases of the AGBS protocol suite (AGBS, UKOS, EKOS, and bundled RolePacks). Per-canonical mint `notes` blocks in each manifest JSON record mint-level detail; this file records release-level user-visible change.

The format is adapted from [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) per the mapping in [`VERSIONING.md`](VERSIONING.md).

Change classification follows AGBS §9300:

- **PATCH** (§9310): non-behavioral; wording, cross-refs, prose.
- **MINOR** (§9320): additive; new sections, new MAY requirements, new `x_*` reservations.
- **MAJOR** (§9330): breaking; removal, weakening, or inversion of a MUST or SHOULD, section-anchor rename, normative field rename.

## [Unreleased]

### Added

_(nothing yet)_

### Changed

_(nothing yet)_

### Deprecated

_(nothing yet)_

### Removed

_(nothing yet)_

### Fixed

_(nothing yet)_

### Security

_(nothing yet)_

---

## [1.0.0] — 2026-12-13

First stable release of the AGBS protocol suite. Establishes the baseline stability commitments in [`VERSIONING.md`](VERSIONING.md).

### AGBS v1.0.0

Canonical mint: [`spec/agbs/AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md`](spec/agbs/AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md)
Paired manifest: [`spec/agbs/AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md.manifest.json`](spec/agbs/AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md.manifest.json)
sha256: `eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87`
Mirror: [`agbs.md`](agbs.md) (byte-identical copy at repo root)

Supersedes the pre-release v0.6.0 line. Full pre-release history is archived outside this repository; the manifest's `supersedes` chain preserves provenance back through the AGBS v1.0.0 mint sequence.

Highlights:

- **Foundations** (§1000): governance primitives, scope, Document Formatting Principle (DFP, §1370), Sensitivity Classification Framework (§1360), Minimum Viable Means (MVM, §1350) with MVRS, MVA, MVS, MVCtx, MVSu sub-framings.
- **Agent Behavior Control Layer** (§2000, ABCL), including Fail-Closed (§2300), Deterministic Interpretation (§2400), Content-Claim Grounding (§2401), Capability Detection Layer (§2250), PUA exclusion (§2850).
- **Agent Collaboration Lifecycle and Workflow Control** (§3000, ACLWC).
- **Collaboration & Output Behavior + Persistence Artifact Protocol** (§4000, PAP), including §4408 Canonical Minting pipeline, §4410.2 Manifest Schema, §4410.3 Title Block Schema (TITLEBLOCK-SCHEMA v1.0), §4414.1 SSP-SCHEMA, §4106 Tier-aware canonization gating.
- **Software Collaboration Protocols** (§5000).
- **SCP, FSDC, TTP** (§6000): Structured Comment Protocol, Function Scope Declaration Convention (with simple and rich variants, constructor/initializer scope at §6410.14.5), Targeted Troubleshooting Path with evidence requirement (§6410.5.1), breakout-resistant codeboxes (§6415).
- **Compliance, Interoperability, and Conformance** (§7000).
- **Attestation Model** (§8800), with pointer at §9150.
- **Change & Version Governance Framework** (§9000), including stability policy at §9150.
- **Efficiency, Resource Usage & Environmental Considerations** (§10000-series).
- **Security Considerations** (§11000), with normative security reporting pointer at §11600.
- **IANA Considerations** (§12000).
- **Appendix A**: Canonical Terminology, including MVRS and RolePack entries.
- **Appendix C**: Worked Examples (retained at v0.6.0 as historical illustrative material; see VERSIONING.md).
- **Appendix D**: References & Bibliography.

### UKOS v1.0.0

Canonical mint: [`spec/ukos/UKOS_v1.0.0_Piton__2026-11-29_184458-0800.md`](spec/ukos/UKOS_v1.0.0_Piton__2026-11-29_184458-0800.md)
Paired manifest: [`spec/ukos/UKOS_v1.0.0_Piton__2026-11-29_184458-0800.md.manifest.json`](spec/ukos/UKOS_v1.0.0_Piton__2026-11-29_184458-0800.md.manifest.json)
sha256: `a2d1a219662612526dc90ee0fd8a325170cd97372b2ef0df4134421ed50f994f`
Mirror: [`ukos.md`](ukos.md)

Personal / consumer overlay. Attaches to AGBS v1.0.0 per the overlay-attachment pattern. Supersedes the pre-release v0.4.0 line. Inherits the AGBS §9150 stability policy by cross-reference.

### EKOS v1.0.0

Canonical mint: [`spec/ekos/EKOS_v1.0.0_Piton__2026-11-29_184712-0800.md`](spec/ekos/EKOS_v1.0.0_Piton__2026-11-29_184712-0800.md)
Paired manifest: [`spec/ekos/EKOS_v1.0.0_Piton__2026-11-29_184712-0800.md.manifest.json`](spec/ekos/EKOS_v1.0.0_Piton__2026-11-29_184712-0800.md.manifest.json)
sha256: `7135bf53b9d8a7e4c6679f2250b96f5418decdfd7cc9897c07afaeba5c6fddb1`
Mirror: [`ekos.md`](ekos.md)

Enterprise overlay. Attaches to AGBS v1.0.0 on the same non-altering basis. Supersedes the pre-release v0.4.0 line. Inherits the AGBS §9150 stability policy by cross-reference.

### RolePacks v1.0.0

Twelve reference RolePacks released alongside the protocol suite, all at v1.0.0, all anchored to AGBS v1.0.0. See [`rolepacks/README.md`](rolepacks/README.md) for the full catalog and [`rolepacks/DEPENDENCIES.md`](rolepacks/DEPENDENCIES.md) for the AGBS-section-to-RolePack dependency map.

Foundation and persistence:

- [`rolepacks/agbs-kernel/`](rolepacks/agbs-kernel/) — AGBS Kernel RolePack. Always-active floor for AGBS-conformant sessions.
- [`rolepacks/agbs-canonization-reconstruction/`](rolepacks/agbs-canonization-reconstruction/) — AGBS Canonization and AGBS Reconstruction RolePacks (share a directory and README; cover piton minting and rehydration respectively).

Conformance:

- [`rolepacks/agbs-testing/`](rolepacks/agbs-testing/) — AGBS Testing RolePack.
- [`rolepacks/agbs-attestation/`](rolepacks/agbs-attestation/) — AGBS Attestation RolePack.

Coding:

- [`rolepacks/agbs-coding/`](rolepacks/agbs-coding/) — AGBS Coding RolePack. SCP, FSDC, and TTP applied to code generation and modification.
- [`rolepacks/agbs-code-critique/`](rolepacks/agbs-code-critique/) — AGBS Code-Critique RolePack.
- [`rolepacks/git-workflow/`](rolepacks/git-workflow/) — Git Workflow RolePack. Standalone; optional AGBS interaction.
- [`rolepacks/software-intake/`](rolepacks/software-intake/) — Software Intake RolePack. Standalone.
- [`rolepacks/project-scaffold/`](rolepacks/project-scaffold/) — Project Scaffold RolePack. Standalone.
- [`rolepacks/incremental-build/`](rolepacks/incremental-build/) — Incremental Build RolePack. Standalone.

Safety:

- [`rolepacks/agbs-agentic-action-guard/`](rolepacks/agbs-agentic-action-guard/) — AGBS Agentic Action Guard RolePack.

### Companion documents

Reference material released alongside the protocol suite, under [`docs/`](docs/):

- [`docs/mvm-engineering-philosophy_v1.0.0.md`](docs/mvm-engineering-philosophy_v1.0.0.md) — developer-facing articulation of the Minimum Viable Means engineering philosophy that underlies AGBS §1350 and much of the suite's design stance.

### Deprecations

None at v1.0.0.

### Breaking changes from pre-release

Pre-release versions (v0.x) made no backward-compatibility promises. v1.0.0 establishes the first stable baseline; v0.x artifacts are not supported post-v1.0.0 per [`VERSIONING.md`](VERSIONING.md).

---

<!--
Entry template for future releases:

## [X.Y.Z] — YYYY-MM-DD

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
-->
