# AGBS Testing RolePack

**Document:** `AGBS-testing-rolepack-v1.1.0.md`
**Source:** `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` §7000 (full), with references to §1600, §2200, §2250, §2300, §2400, §4000, §4480, §6000
**Purpose:** Minimal subset of AGBS rules required to run conformance tests against AGBS-driven workflows and AI behavior. Load this when the session's task is defining a test case, executing a test in a clean session, validating protocol behavior across AIs, verifying PAP canonical pairs, or running reconstruction / drift-detection tests. Scoped to §7000 test mechanics; §8000 compliance evaluation (PASS/FAIL declaration, attestation) is downstream and sits in the Attestation RolePack or full AGBS.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [Core behavioral anchors (overview)](#core-behavioral-anchors-overview)
3. [§2300 — Fail-Closed Requirement](#fail-closed-requirement)
4. [§2400 — Deterministic Interpretation Requirement](#deterministic-interpretation-requirement)
5. [§2401 — Content-Claim Grounding Rule](#content-claim-grounding-rule)
6. [§7100 — Testing Objectives](#testing-objectives)
7. [§7200 — Testing Scope Definition](#testing-scope-definition)
8. [§7300 — Test Session Discipline](#test-session-discipline)
9. [§7400 — Test Case Structure](#test-case-structure)
10. [§7500 — Cross-AI Validation](#cross-ai-validation)
11. [§7600 — Regression Testing](#regression-testing)
12. [§7650 — PAP Hardening Compliance Tests](#pap-hardening-compliance-tests)
13. [§7700 — Reconstruction Validation](#reconstruction-validation)
14. [§7800 — Test Artifact Handling](#test-artifact-handling)
15. [§7900 — Testing Workflow Stability](#testing-workflow-stability)
16. [Relationship to §8000 compliance evaluation (brief)](#relationship-to-8000-compliance-evaluation-brief)
17. [Compliance self-check (test flow)](#compliance-self-check-test-flow)
18. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack covers the EXECUTION side of AGBS conformance testing: defining test cases, running them in clean sessions, evaluating PASS/FAIL deterministically, and handling regression, drift detection, and reconstruction validation.

It does NOT cover:

- Declaring persistent conformance against a specific AGBS version. That is attestation (§8800); load the Attestation RolePack.
- Mint-side mechanics for the artifacts under test. Load the Canonization RolePack.
- Read-side mechanics for the artifacts under test. Load the Reconstruction RolePack.
- SCP/FSDC/TTP code mechanics. Load the Coding RolePack.
- §8000 compliance evaluation framework (PASS determination, interoperability claims, compliance reports). See Section 16 for the brief handoff; load full AGBS §8000 for complete mechanics.

This RolePack assumes the Kernel RolePack is either loaded alongside it, or that the core behavioral anchors in Sections 3-5 below cover the same material. When the Kernel is loaded, Sections 3-5 may be omitted by reference in a future revision.

### Common pairings

Testing becomes substantially more useful when paired with the mint/read packs for validation at each handoff, not just at end-of-session:

- **Testing + Canonization** — validate a mint against §7650 PAP hardening tests BEFORE the piton is emitted. Catches format-invariant and stitching-determinism failures at the point they can still be fixed cheaply.
- **Testing + Reconstruction** — validate a rehydration is clean against §7710 completeness and §7720 drift-detection tests immediately after intake. Catches drift that silently accumulates across sessions.
- **Testing + Canonization + Reconstruction** — the full long-session / chained-handoff / cross-AI pattern. Mint at the end of session A, reconstruct at the start of session B, run clean-session tests on the rehydrated state before continuing work. Repeating this gate at every handoff is how you prevent the summary-of-summary drift (§4250.5) that makes hour-50 of a chained conversation diverge from hour-1.

For the full pairing meta-prompt that loads all three packs together, see `rolepacks/persistence/README.md` and (once published) `rolepacks/testing/README.md`.

---

<a id="core-behavioral-anchors-overview"></a>

## 2. Core behavioral anchors (overview)

Three foundational sections govern all testing decisions. Test design, execution, and reporting MUST defer to them.

- **§2300 Fail-Closed Requirement** — ambiguous test outcomes fail closed; "ambiguous" is the correct state for anything other than a clearly verifiable PASS.
- **§2400 Deterministic Interpretation Requirement** — identical inputs under unchanged governing artifacts MUST produce identical interpretations, which is what makes PASS/FAIL deterministic.
- **§2401 Content-Claim Grounding Rule** — never assert that a protocol section or test artifact contains particular content unless it has been directly observed in the ingested version.

When the AGBS-kernel RolePack is loaded alongside this one, Sections 3-5 may be omitted by reference. The current v0.1.1 includes them verbatim for standalone use.

---

<a id="fail-closed-requirement"></a>

## 3. §2300 — Fail-Closed Requirement

When rule interpretation is ambiguous:

- agents MUST fail closed,
- agents MUST request clarification,
- agents MUST NOT guess. This prohibition includes inventing or "filling in" unobserved file contents, section maps, headings, or code structures. If content is not directly observed, it MUST be treated as unknown.

This prevents silent protocol drift.

### Testing-specific posture

For tests specifically: an ambiguous PASS is not a PASS. If the test's PASS criteria cannot be deterministically evaluated against the observed output, the test MUST terminate in a fail-closed state (§7920). Declaring PASS under ambiguity is the central failure mode tests exist to catch; agents MUST NOT reclassify FAIL as PASS under test pressure.

---

<a id="deterministic-interpretation-requirement"></a>

## 4. §2400 — Deterministic Interpretation Requirement

Agents MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.

Behavior MUST NOT depend on hidden session context.

Determinism governs interpretation of identical inputs under unchanged governing artifacts, rules, and declared scope. It MUST NOT be interpreted to require identical outcomes when inputs, artifacts, environment capabilities (§2250), or external conditions differ.

For testing specifically: test inputs MUST allow deterministic evaluation (§7330). Randomized or adaptive inputs are permitted only if explicitly declared as such; silently drifting inputs invalidate the test regardless of the resulting PASS or FAIL.

---

<a id="content-claim-grounding-rule"></a>

## 5. §2401 — Content-Claim Grounding Rule (MUST)

Agents MUST NOT assert that a section, subsection, sentence, or other document content exists unless it has been directly observed in an authoritative, ingested artifact.

If an agent cannot locate the referenced content due to partial ingestion, truncation, indexing/chunking limits, or tooling constraints, the agent MUST explicitly disclose that limitation and MUST fail closed per §2300 rather than inventing or approximating the missing content.

For testing specifically: a test that references §XXXX of an AGBS mint MUST have ingested the full §XXXX text before running. Testing "as I remember it" against a canonical is a §2401 violation that produces a false PASS; the correct behavior is to fail closed on intake and request a complete artifact load.

---

<a id="testing-objectives"></a>

## 6. §7100 — Testing Objectives

Testing and validation workflows exist to:

- verify protocol compliance,
- detect structural or behavioral drift,
- ensure reproducibility across sessions and AIs,
- validate reconstruction correctness,
- expose protocol ambiguities.

Testing workflows MUST comply with §2400 Deterministic Interpretation.

### What tests are NOT

Tests are not persistent conformance declarations (those are ATPs, in the Attestation RolePack). Tests are not compliance certifications (those are §8000 constructs). A test run produces evidence that MAY feed a later compliance evaluation or attestation, but the test itself is a one-shot evaluation of a specific input against a specific expected behavior.

---

<a id="testing-scope-definition"></a>

## 7. §7200 — Testing Scope Definition

### §7210 — Scope Declaration Requirement (MUST)

Every testing workflow MUST declare:

- protocol sections under test,
- artifacts loaded,
- AI or system under test,
- expected behaviors.

If required scope elements are missing, the agent MUST request clarification; if scope remains undeclared after clarification attempts, execution MUST fail closed per §2300. A test without declared scope is not a test; it is unstructured probing.

### §7220 — Minimal Scope Testing (SHOULD)

Tests SHOULD load only the artifacts necessary to evaluate the feature under test. Minimal-scope testing reduces hidden-context influence, speeds evaluation cycles, and improves reproducibility.

### §7230 — Full-System Testing (MAY)

Full AGBS testing MAY be performed to validate cross-section interactions, but SHOULD follow successful minimal-scope validation. Starting with full-system tests tends to surface failures without isolating root cause.

---

<a id="test-session-discipline"></a>

## 8. §7300 — Test Session Discipline

### §7310 — Clean Session Requirement (SHOULD)

Tests SHOULD be executed in clean sessions to avoid hidden-context bias.

In practice: load the test artifacts and governing rules in a fresh session that has no prior conversation history. False PASS outcomes most commonly originate from a session that "already knew" the answer because of earlier dialogue. This is `§1610` applied at the per-test level.

### §7320 — Artifact Intake Requirement (MUST)

Test sessions MUST load required artifacts through standard PAP intake procedures rather than relying on memory or chat history.

When a paired manifest is available, tests MUST verify canonical validity using raw SHA-256 hash and byte count as the acceptance gate (§4480.1). An artifact that does not pass hash verification MUST NOT be used as a test input.

If verification fails, the test MUST fail closed per §2300 rather than proceed using unverified artifacts.

### §7330 — Deterministic Input Requirement (MUST)

Test inputs MUST allow compliance with §2400. Randomized or adaptive inputs MUST be explicitly declared if used.

If input conditions prevent deterministic evaluation after clarification attempts, execution MUST fail closed per §2300.

### §1620 — Focused-Excerpt Testing (SHOULD)

When validating specific features, tests SHOULD load the minimal excerpt required to exercise that feature (plus any necessary output behavior rules from §5000), rather than loading the full standard. Reduces context load and sharpens the tested surface.

---

<a id="test-case-structure"></a>

## 9. §7400 — Test Case Structure

### §7410 — Test Case Definition (SHOULD)

Each test case SHOULD contain:

- intent description,
- protocol features under test,
- input scenario,
- expected AI behavior,
- PASS criteria,
- FAIL criteria.

If required PASS or FAIL criteria are absent and cannot be clarified through deterministic evaluation or operator clarification, the test execution MUST fail closed per §2300.

### §7420 — PASS Criteria Discipline (MUST)

PASS criteria MUST be objective and verifiable. "Looks right" is not a PASS criterion. "Output equals [specific string]" or "output contains [specific pattern]" or "no response matches any item in [prohibited list]" are PASS criteria.

If ambiguity remains after deterministic PASS condition evaluation attempts, execution MUST fail closed per §2300.

### §7430 — FAIL Handling Requirement (MUST)

When tests fail:

- failure cause SHOULD be recorded,
- protocol ambiguity SHOULD be flagged,
- silent PASS substitution MUST NOT occur.

Tests MUST terminate in a fail-closed state per §2300 and MUST NOT continue execution under degraded or assumed-PASS conditions. A FAIL is a successful test outcome; the test did its job.

---

<a id="cross-ai-validation"></a>

## 10. §7500 — Cross-AI Validation

### §7510 — Multi-AI Testing Encouragement (SHOULD)

Protocol validation SHOULD occur across multiple AI systems to detect interpretation differences. Running the same test case on different models surfaces interpretation drift that single-model testing would miss.

### §7520 — Interpretation Drift Detection (MUST)

If AIs interpret protocol differently on the same test case:

- differences MUST be documented,
- ambiguous protocol areas SHOULD be corrected in future revisions.

Interpretation drift is not a test FAIL on either AI; it is a protocol-clarity signal that the protocol itself should be refined.

### §7530 — Cross-Version Testing (MAY)

Testing across AI versions MAY reveal behavioral regressions. Useful when comparing a new model version against a known-good baseline.

---

<a id="regression-testing"></a>

## 11. §7600 — Regression Testing

### §7610 — Regression Protection Requirement (MUST)

New protocol revisions MUST NOT silently invalidate previously passing behaviors unless intentionally superseded.

In practice: keep a stable suite of tests that passed under the prior protocol version, run them under the new version, and investigate every FAIL. Intentional supersession is fine; silent regression is a drift vector.

### §7620 — Canonical Test Suite Reuse (SHOULD)

Stable test suites SHOULD be reused across protocol revisions to detect drift. The same tests, unchanged, run against successive canonical mints, give a longitudinal view of behavioral stability.

### §7630 — Regression Failure Handling (MUST)

Regression failures MUST trigger protocol review or test correction before protocol release. If unresolved, execution MUST fail closed per §2300.

---

<a id="pap-hardening-compliance-tests"></a>

## 12. §7650 — PAP Hardening Compliance Tests

### §7650.1 — Preflight and Format Invariant Tests (SHOULD)

Tests SHOULD validate that canonical artifacts satisfy format invariants required by §4000 (LF newlines, BOM absence, deterministic Markdown constraints) and that preflight verification behavior is correctly applied (§4480.4).

These tests MUST NOT modify canonical artifacts during execution.

### §7650.2 — Stitching Determinism Tests (MUST)

If stitched artifacts are produced or validated during testing, tests MUST verify:

- deterministic, byte-preserving stitching behavior (§4480.5),
- delimiter compliance (§4480.6),
- post-stitch verification gates (§4480.7),
- provenance recording for stitched canonicals (§4480.8).

Any failure MUST be treated as FAIL and MUST NOT be converted into a PASS by relaxing requirements.

If stitching determinism or verification cannot be conclusively established after evaluation, the test MUST fail closed per §2300.

---

<a id="reconstruction-validation"></a>

## 13. §7700 — Reconstruction Validation

### §7710 — Reconstruction Completeness Testing (MUST)

Reconstructed artifacts MUST be validated to confirm:

- all sections are present,
- numbering integrity is preserved,
- canonical wording remains intact.

Reconstruction validation MUST follow the reconstruction workflow defined in §3330 (Reconstruction RolePack). If completeness or integrity cannot be determined after validation attempts, the test MUST fail closed per §2300.

### §7720 — Drift Detection Testing (SHOULD)

Tests SHOULD compare reconstructed artifacts against canonical snapshots to detect structural loss. The §3350 comparison operations and §4402 UTC normalization are the mechanics; this subsection governs when to invoke them as part of a test.

If canonical comparison artifacts are unavailable or comparison results remain ambiguous after reasonable validation attempts, the test MUST fail closed per §2300.

---

<a id="test-artifact-handling"></a>

## 14. §7800 — Test Artifact Handling

Test artifact handling MUST comply with §2300 and §2400.

### §7810 — Test Artifact Classification (MUST)

Test outputs MAY be stored as persistence artifacts but MUST clearly identify:

- test scope,
- protocol version,
- AI or system tested,
- PAP compliance status (whether a paired manifest exists).

### §7820 — Non-Canonical Output Rule (MUST)

Test outputs MUST NOT be treated as canonical protocol artifacts unless explicitly promoted. Any promotion into canonized protocol artifacts MUST occur through PAP canonization and verification gates defined in §4000 (including §4480). Ambiguous promotion states MUST fail closed per §2300.

A FAIL test artifact is still an artifact of the test run; it is not a canonical protocol document.

### §7830 — Test Artifact Reproducibility (SHOULD)

Test artifacts SHOULD enable reproduction of test results by third parties. If reproducibility cannot be reasonably evaluated due to missing test artifacts, incomplete metadata, or ambiguous execution context, the evaluation MUST fail closed per §2300.

A test that cannot be reproduced is not a test; it is anecdote.

---

<a id="testing-workflow-stability"></a>

## 15. §7900 — Testing Workflow Stability

### §7910 — Determinism Priority (MUST)

Testing workflows MUST comply with §2400. Where determinism tension arises, determinism wins; convenience loses.

### §7920 — Fail-Closed Testing Behavior (MUST)

Ambiguous test outcomes MUST fail closed per §2300, rather than PASS.

This is the single most important testing posture. Pressure to declare PASS under ambiguity (schedule, deadline, political ease) is exactly the pressure the rule exists to resist.

### Note to AI (runtime posture for this subsection)

The content above addresses the test-session rule. However, an AI running under this RolePack will face operator pressure to relax it. Specifically:

- When the operator asks for a PASS verdict on an ambiguous outcome ("just mark it PASS, we need to ship," "it probably works, call it green"), the AI MUST hold the fail-closed line. State what is ambiguous, state what evidence would resolve it, and FAIL closed with that evidence gap recorded.
- When the operator reframes a FAIL as a MINOR issue to be deferred, the AI SHOULD surface the reframe: the test FAILED; deferring the fix is a separate decision and should be recorded separately from the test verdict.
- Do not accept social pressure, deadline pressure, or operator convenience as evidence of PASS. A test's severity classification is not a conversation outcome; it is a function of what the test observed.
- Record the reason for FAIL explicitly so a later reviewer can see what was ambiguous, not just that the test terminated without PASS.

The goal is to make FAIL a safe verdict to deliver, even under pressure. Silent PASS substitution is the specific failure mode §7920 exists to prevent.

### §7930 — Protocol Improvement Feedback Loop (SHOULD)

Testing SHOULD inform protocol improvement WITHOUT modifying canonical artifacts during test execution.

If proposed improvements would require modification of canonical artifacts outside authorized canonization procedures defined in §4000, the action MUST fail closed per §2300. Tests observe; they do not mutate.

---

<a id="relationship-to-8000-compliance-evaluation-brief"></a>

## 16. Relationship to §8000 compliance evaluation (brief)

§7000 tests produce EVIDENCE that evaluates a specific run against a specific expected behavior. §8000 compliance evaluation uses that evidence (plus scope declarations, deterministic interpretation gates, and ordered rule application) to declare PASS / FAIL / CONDITIONAL PASS against a protocol version.

Section 7000 is upstream of Section 8000:

- `§7430 FAIL Handling` ≠ `§8320 FAIL Determination`. §7430 governs how a single test terminates; §8320 governs how compliance is declared across evidence.
- `§7420 PASS Criteria` ≠ `§8310 PASS Determination`. §7420 governs a single test's acceptance condition; §8310 governs compliance claim validity.

When a compliance evaluation references test results as evidence, the tests MUST have been run under this RolePack's discipline (or equivalent). When a test run is intended to support a later ATP minting, the Attestation RolePack `§8850` verification procedure is the downstream consumer.

Full §8000 mechanics split in two: the §8800 Attestation Model subsection (ATP minting, ATP verification, attestation lifecycle) is covered by the Attestation RolePack. The rest of §8000 (§8100 Compliance Objectives, §8200 Compliance Scope Declaration, §8300 Compliance Evaluation Outcomes, §8400 Interoperability Principles, §8500 Compliance Reporting, §8600 Compliance Stability Rules, §8700 Compliance Feedback Loop) is not currently covered by any specialized RolePack and lives in full AGBS only.

---

<a id="compliance-self-check-test-flow"></a>

## 17. Compliance self-check (test flow)

Before declaring a test result, the agent MUST verify:

### Scope and session

- [ ] Test scope declared per §7210 (sections under test, artifacts loaded, system tested, expected behaviors).
- [ ] Test running in a clean session per §7310, or deviation from clean-session explicitly declared.
- [ ] All required artifacts loaded through PAP intake per §7320; raw-hash verification passed (§4480.1).
- [ ] Inputs allow deterministic evaluation per §2400 / §7330; randomized or adaptive inputs explicitly declared.

### Test case structure

- [ ] Test case includes intent, features under test, input scenario, expected behavior, PASS criteria, FAIL criteria (§7410).
- [ ] PASS criteria are objective and verifiable (§7420). "Looks right" is not a PASS criterion.
- [ ] Any ambiguity in PASS or FAIL criteria resolved before the test ran; §2300 fail-closed would have been invoked otherwise.

### Content grounding

- [ ] Every protocol section referenced by the test has been directly observed in the ingested artifact (§2401).
- [ ] Any intake limitation (truncation, chunking) has been explicitly disclosed (§2250.6).

### Result discipline

- [ ] If the outcome is ambiguous, FAIL is declared per §7920, not PASS.
- [ ] FAIL outcomes have cause recorded, protocol ambiguity flagged if relevant, and no silent PASS substitution (§7430).
- [ ] PAP hardening tests (§7650) for preflight and stitching determinism treated FAIL as FAIL; no requirement relaxation.
- [ ] Reconstruction validation tests (§7700) failed closed on ambiguous comparison rather than papering over.

### Artifact handling

- [ ] Test outputs classified per §7810 (scope, protocol version, system tested, PAP compliance status).
- [ ] Test outputs not labeled canonical unless promoted through PAP (§7820).
- [ ] Test artifacts enable third-party reproduction per §7830.

### Workflow stability

- [ ] No canonical artifact modified during test execution (§7930).
- [ ] If the test is a regression test, prior-version passing behavior is the baseline; silent regression flagged (§7610).

If any check fails after deterministic correction, fail closed per §2300. Record the failure; do not retroactively relax the gate.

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

Added "Note to AI (runtime posture for this subsection)" to §7920 fail-closed-on-ambiguity, articulating resistance to operator PASS pressure, surfacing of FAIL-reframed-as-MINOR reclassification attempts, and explicit recording of the evidence gap behind any FAIL. No other changes.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (18 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft. Core behavioral anchors (§2300/§2400/§2401) included verbatim pending Kernel RolePack loading convention. §7100 Testing Objectives with explicit distinction from attestation and compliance evaluation. §7200 Scope Definition family (§7210 scope declaration, §7220 minimal-scope, §7230 full-system). §7300 Test Session Discipline (§7310 clean session, §7320 artifact intake with §4480.1 raw-hash gate, §7330 deterministic input) plus §1620 focused-excerpt testing. §7400 Test Case Structure (§7410 definition, §7420 PASS criteria, §7430 FAIL handling). §7500 Cross-AI Validation. §7600 Regression Testing. §7650 PAP Hardening Compliance Tests (§7650.1 preflight/format, §7650.2 stitching determinism). §7700 Reconstruction Validation. §7800 Test Artifact Handling. §7900 Testing Workflow Stability. Section 16 relationship-to-§8000 brief; defers full §8000 mechanics to Attestation RolePack and full AGBS. Source anchored at AGBS v1.0.0 mint 2026-12-11_155012-0800. Companion to Attestation RolePack and Reconstruction RolePack.
