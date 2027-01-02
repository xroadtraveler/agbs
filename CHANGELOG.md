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

- **RolePack directory reorganization.** The twelve reference RolePacks under `rolepacks/` are now grouped into five family subdirectories: `foundation/`, `persistence/`, `conformance/`, `software-dev/`, and `safety/`. Prior layout was flat, with each pack directly under `rolepacks/`. No pack content changed behaviorally; `Source:` headers, section citations, and version numbers are unaffected. Sibling-path prose inside per-pack READMEs and a handful of spec-file lines were updated to match the new layout (hygiene only, no revision-history notes). Standalone packs (`git-workflow/`, `software-intake/`, `project-scaffold/`, `incremental-build/`) live under `software-dev/` without the `agbs-` prefix; AGBS-coupled packs keep the prefix (`software-dev/agbs-coding/`, `foundation/agbs-kernel/`, etc.) as a differentiator for future auto-version-bump tooling. Canonized pitons containing flat-path references to rolepacks (`agbs.md`, `spec/agbs/AGBS_v1.1.0_Piton__*.md`, `docs/philosophy/mvm-engineering-philosophy-v1.0.0.md`) are unchanged in this pass and will be corrected at the next AGBS re-mint.
- **Eight AGBS-coupled RolePacks bumped to v1.1.0.** Six rebased as metadata-only (Kernel, Canonization, Reconstruction, Testing, Attestation, Agentic Action Guard): `Source:` headers repointed to the AGBS v1.1.0 canonical pair, version numbers incremented, revision-history entries added; affected packs cite sections (§1000, §2000, §3000, §4000, §7000, §8000, §11000) that are byte-exact from v1.0.0 under the v1.1.0 mint, so no content regeneration was required. Two packs (Coding, Code-Critique) regenerated against AGBS v1.1.0 §6000 deltas: new §6410.2.2 (lexically restricted marker payloads), §6410.7.2 (separated declaration/implementation intervals), §6410.12.1 (lexical carrier regions and embedded source), and §6410.14.6 (FSDC ownership across separated declaration/implementation) coverage; updated §6410.2/4/5/6/7/8/11/12/13/14 and §6510/6540/6550 rule references; new reference examples §6410.10.2–6 (Clojure, Kubernetes YAML, XML + Vue, PL/SQL package, PyQt6) fully embedded in the Coding pack §6410.10 canonical-reference section. Section headings retrofitted across both regenerated packs to cite their AGBS § anchors in leading position (`§XXXX — Title` form) for tooling traceability. Follow-up heading-consistency passes on Attestation and Agentic Action Guard (both kept at v1.1.0): Attestation §6–§13 normalized from trailing-parenthetical style to leading-position style (matching Kernel / Canonization / Reconstruction / Testing); §12 Canonization Hand-Off gained its `§4408.1 / §4106` anchor; Agentic Action Guard §8 Design guidance heading gained its `§1370` DFP anchor (body already anchored there). Prior v1.0.0 mints of all eight packs moved to each pack's `superseded/` subdirectory. The three remaining standalone RolePacks under `rolepacks/software-dev/` (software-intake, project-scaffold, incremental-build) do not cite AGBS sections and remain at v1.0.0 unchanged; git-workflow sees an independent v1.1.0 release in a separate entry below.
- **Git Workflow RolePack bumped to v1.1.0 (independent release).** Added §7.2 Release tagging discipline: annotated tags (`git tag -a`) after release-landing commits, component-prefixed naming for repos with multiple independently-versioned components (`agbs-v1.1.0`, `ukos-v1.0.0`), two-line suggestion pattern (`git tag -a ... / git push origin ...`) parallel to §5's three-line add/commit/push pattern, safety rail against retagging pushed tags (cut a new patch version instead of moving the existing tag), and a "when NOT to suggest" list that explicitly skips per-file / per-RolePack tags when the filename already encodes the version. §7 renamed from "Final wrap-up commit" to "Final wrap-up and release tagging"; original §7 content moved to §7.1 verbatim; main §7 anchor renamed from `final-wrap-up-commit` to `final-wrap-up-and-release-tagging`; TOC updated accordingly. §8–§10 unchanged in content and numbering. Pack has no AGBS version binding (`Source:` line points to the author's external coding-workflow docs), so this release is independent of the AGBS v1.1.0 cycle. Prior v1.0.0 mint moved to `rolepacks/software-dev/git-workflow/superseded/`.

### Deprecated

_(nothing yet)_

### Removed

_(nothing yet)_

### Fixed

_(nothing yet)_

### Security

_(nothing yet)_

---

## [1.1.0] — 2026-12-30

MINOR release of AGBS per §9320. Content changes concentrated in §6000 (Software Collaboration Protocols); other sections unchanged byte-exact from v1.0.0 except for title-block field updates per §4408.1.1 and a document-wide heading-nesting consistency pass by the steward.

UKOS and EKOS remain at v1.0.0; both continue to attach to AGBS under the v1.x backward-compatibility commitments in [`VERSIONING.md`](VERSIONING.md).

### AGBS v1.1.0

Canonical mint: [`spec/agbs/AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md`](spec/agbs/AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md)
Paired manifest: [`spec/agbs/AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md.manifest.json`](spec/agbs/AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md.manifest.json)
sha256: `3267f595d861cc60fc893efcdcc278a9efa6bd8c8890d2fe73603929b0e2f63f`
Supersedes: AGBS v1.0.0 (`eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87`)
Mirror: [`agbs.md`](agbs.md) (byte-identical copy at repo root)

The v1.0.0 pair moves to [`spec/agbs/superseded/`](spec/agbs/superseded/).

#### Added (§6000)

- **§6410.2.2** — Lexically Restricted Marker Payloads. Approved restricted payload profile (equals-sign form) for host comment grammars that forbid consecutive hyphens (XML, XHTML, SGML family). Narrow scope; default payload applies elsewhere.
- **§6410.7.2** — Separated Declaration and Implementation Intervals. Language-independent rule for Ada/SPARK spec/body, PL/SQL spec/body, ABAP definition/implementation, Delphi interface/implementation, Objective-C `.h`/`.m`, C/C++ header/translation-unit patterns.
- **§6410.12.1** — Lexical Carrier Regions and Embedded Source. Per-region carrier consistency for multi-grammar artifacts (HTML with `<script>`/`<style>` islands, Vue SFCs, JSX regions, PL/pgSQL dollar-quoted executable bodies).
- **§6410.14.6** — FSDC Ownership Across Separated Declaration and Implementation. Single-owner designation for FSDC contracts across declaration and implementation sites.
- **§6410.10.2** through **§6410.10.6** — new canonical reference examples: parenthesis-heavy (Clojure), declarative (Kubernetes YAML), XML + mixed-language (Vue), separated declaration/implementation (PL/SQL package), framework hook + persistent I/O (PyQt6).

#### Changed (§6000)

- **§6410.2 / §6410.7** — closure discipline and END-marker placement clarified. Beacon delimitation semantics tightened for multi-beacon files. Proper-nesting rule made explicit.
- **§6410.4 / §6410.5** — nested-local identifier allocation resolved at the strict immediate-parent-restart interpretation. Every new local scope restarts at `[001]`; identifier reuse across sibling scopes and across files is permitted and unambiguous under full TTP paths.
- **§6410.6 / §6410.8** — scaffold minimum relaxed (trivial callable bodies are fully scaffolded by their method-tier markers alone); required language prologues (shebang, XML declaration, JOB card, source-format headers) preserved at mandated positions; no-synthesis rule for entry points and wrapper constructs.
- **§6410.11 / §6410.12** — native carrier grammar and complete payload validity. Compound introducers, column-sensitive carriers, statement-form carriers (SAS) all addressed. Documentation strings, reader-discard forms, and executable no-ops explicitly forbidden as carrier substitutes.
- **§6410.13** — ASCII marker discipline extended to cover the native carrier as well as the payload. No-ASCII-carrier fail-closed rule added. §2850 PUA prohibition locked cross-profile.
- **§6410.14 family** — FSDC eligibility clarified (actual callable vs tier-name; framework-invoked callables as explicit criterion; no-callable-synthesis rule). Rich-variant triggers refined (heap allocation and transient stdout are not persistent storage; framework hooks require established invocation contract). Family-mixing prohibition promoted to its own anti-slop subsection. §6410.14.5 constructor-vs-factory boundary clarified; Rust `new`, Go `New*`, Lua `.new` explicitly named as factories excluded from the trivial-constructor exclusion.
- **§6410.10.1** — Python canonical reference example repaired: trivial `__init__` carries no FSDC; qualifying methods carry simple `[SCOPE]` blocks; nested-local block inside the `[002]` loop correctly restarts at `[001]`.
- **§6510 / §6540 / §6550** — TTP addressing rules strengthened. Full-path resolution required; zero or multiple matches fail closed. Multi-target operations explicit for separated declaration/implementation sites. Post-change validation rejects crossed intervals, unclosed scopes at beacon boundaries or EOF, duplicate full paths, and overlapping non-nested intervals.

#### Fixed

- §6410.14 FSDC example closure payload corrected from `[-----END 010-----]` to `[-----END [010]-----]`.
- Missing `<a id="agbs-6410-5-1"></a>` anchor added before §6410.5.1.
- Document-wide heading-nesting consistency pass (Scope / Rule / Rationale sub-blocks nested one level below their parent subsection).

#### Not changed

Sections §1000 through §5000, §7000 through §9000, §10000 through §12000, and Appendix A/B/C/D are byte-exact from v1.0.0 except for mechanical heading-nesting consistency fixes.

### UKOS v1.0.0

Unchanged. Continues to attach to AGBS v1.1.0 per overlay-attachment pattern. Manifest, mint, and mirror unchanged.

### EKOS v1.0.0

Unchanged. Continues to attach to AGBS v1.1.0 per overlay-attachment pattern. Manifest, mint, and mirror unchanged.

### RolePacks

No RolePack re-release bundled with this mint. The twelve v1.0.0 RolePacks remain compatible against AGBS v1.0.0 (now in `spec/agbs/superseded/`). RolePack regeneration against AGBS v1.1.0, with the §6000 revisions reflected in the Coding and Code-Critique packs in particular, is scheduled as a separate downstream release.

### Companion documents

No companion-document changes.

### Deprecations

None at v1.1.0.

### Breaking changes

None. v1.1.0 is a MINOR release per §9320 and preserves full backward compatibility with v1.0.0 per the v1.x commitments in [`VERSIONING.md`](VERSIONING.md).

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
