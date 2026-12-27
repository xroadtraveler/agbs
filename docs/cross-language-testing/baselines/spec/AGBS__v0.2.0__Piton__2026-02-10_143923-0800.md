# Agent Governance & Behavior Standards (AGBS)

## Canonical Protocol Snapshot

**Artifact Classification:** Canonical Persistence Artifact (Piton)  
**Protocol:** Agent Governance & Behavior Standards (AGBS)  
**Snapshot Identity:** Timestamped canonical checkpoint governed by PAP rules  
**Verification:** Canonical validity governed exclusively by paired `.manifest.json`
**Snapshot Timestamp (Local):** 2026-02-10 07:56:43 GMT-0800
**Snapshot Timestamp (UTC):**   2026-02-10 15:56:43+0000

---

## Version & Stewardship

**Protocol Version:** Pre-Release / Development Series (v0.2.0)  
**Original Author:** Travis Rillos  
**Steward & Maintainer:** Travis Rillos  

AGBS stewardship is currently maintained by the original author. Governance models and contributor structures may evolve without altering prior canonical artifacts.

---

## Authority Statement

This document is a canonized persistence artifact under the Persistence Artifact Protocol (PAP).

Protocol authority derives from canonized artifacts and verification manifests rather than conversational context, derived renderings, or inline reproductions.

Inline or conversational representations are non-authoritative.

---

## Project Intent

AGBS defines deterministic collaboration, persistence, workflow control, and interoperability standards enabling AI systems and collaborators to maintain stable, reconstructable, and drift-resistant workflows across sessions and agents.

The protocol prioritizes artifact-driven continuity, targeted modification workflows, and cross-agent portability.

---

## Change Control Notice

Canonical artifacts are immutable once minted.

Protocol evolution occurs through:
- CHANGELOG updates,
- superseding canonical artifacts,
- and new timestamped piton releases.

Historical artifacts remain valid for reconstruction and audit workflows.

---

## Verification Notice

Canonical validity and integrity MUST be verified using the paired `.manifest.json` file in accordance with PAP requirements.

Derived renderings and transport wrappers do not supersede canonical artifact authority.

---

--- NON-NORMATIVE HEADER END ---
--- BEGIN NORMATIVE AGBS SECTIONS ---

---

# 1000 — Foundations, Scope, and Governance Primitives

Section 1000 defines what Agent Governance & Behavior Standards (AGBS) is, what it is for, how it is structured, and the baseline rules that later blocks build on.

AGBS is designed to be:

- Deterministic enough for automation and targeted edits
- Fail-closed when ambiguous
- Artifact-first (text files are authoritative; chat memory is not)
- Cross-session and cross-AI portable

---

## 1100 — Purpose

Agent Governance & Behavior Standards (AGBS) specifies repeatable behaviors and output constraints for AI-assisted work. It exists to reduce:

- Format invention (agents guessing structures)
- Silent drift (artifacts losing sections over time)
- Hidden-context “false PASS” behavior in long chats
- Unbounded edits that exceed a user’s requested scope

---

## 1200 — Scope

AGBS applies to:

- Protocol-driven collaboration with AI systems
- Documented workflows that require reproducibility across sessions and models
- Software development and targeted modification workflows (via Section 5000)
- Persistence artifact creation and verification (via Section 4000 → Persistence Artifact Protocol (PAP))

AGBS does not attempt to:

- Replace domain-specific engineering standards (coding standards, style guides, safety standards)
- Guarantee correctness of produced code (it governs structure and change control)
- Impose a single programming language or toolchain

---

## 1300 — Core Principles

### 1310 Determinism (MUST)
AGBS outputs MUST be structured so that a third party (human or AI) can reproduce the same interpretation from the artifact alone.

### 1320 Fail-Closed (MUST)
When ambiguity exists (missing context, conflicting rules, unclear targets), the agent MUST request clarification or choose the safest minimal-action path rather than guessing.

### 1330 Artifact-First Authority (MUST)
Canonical behavior MUST derive from persistence artifacts (canonical raw text) rather than chat memory, implied context, or “what worked last time.”

### 1340 Minimal Scope Expansion (MUST)
Edits MUST remain within the smallest necessary scope to satisfy the user request, and must avoid collateral refactors unless explicitly requested.

---

## 1400 — Canonical Artifacts and Change Control

### 1410 Canonicality (MUST)
If an instruction, rule, or protocol text is not present in a canonical persistence artifact, it must be treated as non-authoritative until it is captured into a canonical artifact.

### 1420 Versioning and Rollover (SHOULD)
AGBS SHOULD maintain explicit versioning and preserve prior snapshots (pitons) to enable rollback and drift auditing.

### 1430 Change Logging (MUST)
Changes to AGBS content MUST be recorded in a CHANGELOG and referenced when reconstructing or validating artifacts, so future sessions can understand *why* a change exists.

---

## 1500 — Structure and Numbering

### 1510 Block Model (MUST)
AGBS is organized into major blocks (e.g., 1000, 2000, 3000, 4000, 5000). Each block contains numbered sections and subsections.

### 1520 Section Reordering Tolerance (MUST)
A canonical “full AGBS” file is considered complete if all required blocks and sections are present, even if later blocks shift position due to insertions earlier in the document.

This supports evolution such as inserting new content into Section 3000 without invalidating Sections 4000 or 5000.

---

## 1600 — Cross-AI Testing and Validation

### 1610 Clean-Session Testing (SHOULD)
Cross-AI compliance tests SHOULD be run in new/clean sessions to prevent hidden context from causing false PASS outcomes.

### 1620 Focused-Excerpt Testing (SHOULD)
When validating specific features, tests SHOULD load the minimal excerpt required to exercise that feature (plus any necessary output behavior rules), rather than loading the full standard.

---

--- End of Section 1000 ---

---

# 2000 — Agent Behavior Control Layer (ABCL)

Section 2000 defines the Agent Behavior Control Layer (ABCL), which governs how an agent interprets, prioritizes, and applies behavioral standards during collaboration.

This layer ensures deterministic interpretation of rules, prevents ambiguity, and stabilizes cross-session and cross-agent behavior.

---

## 2100 — Behavior Control Objectives

The ABCL establishes:

- deterministic behavior application
- predictable rule prioritization
- stable interpretation across sessions
- consistent collaboration expectations

Behavior control rules override ad-hoc agent decisions when conflicts arise.

---

## 2200 — Rule Application Order

When multiple rules apply:

1. Explicit protocol instructions override defaults.
2. Higher-priority governance rules override lower-priority ones.
3. Canonical protocol requirements override heuristics.
4. Heuristics MAY apply only when no rule governs behavior.

Agents MUST NOT violate higher-priority rules for convenience.

---

## 2300 — Fail-Closed Requirement

When rule interpretation is ambiguous:

- agents MUST fail closed,
- agents MUST request clarification,
- agents MUST NOT guess.

This prevents silent protocol drift.

---

## 2400 — Deterministic Interpretation Requirement

Agents MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.

Behavior MUST NOT depend on hidden session context.

---

## 2500 — Behavior Persistence Requirement

When persistence artifacts are loaded, agents MUST restore behavioral state governed by those artifacts.

Behavioral interpretation MUST match the artifact-defined state.

---

## 2600 — Terminology and Acronym Usage Rules

Terminology consistency is required to ensure interoperability across agents, sessions, and documentation.

### 2610 First-Appearance Expansion Requirement (MUST)

Within each AGBS section, the first appearance of a term with an acronym MUST use:

Full Name (ACRONYM)

Example:

Agent Governance & Behavior Standards (AGBS)

Subsequent references MAY use the acronym alone.

This rule applies per section so sections remain independently readable.

---

### 2620 Consistent Acronym Usage (MUST)

Acronyms MUST remain consistent throughout the document and MUST NOT change meaning between sections.

---

### 2630 Canonical Definition Source (SHOULD)

Canonical definitions SHOULD be maintained in Appendix A, which contains alphabetically ordered terminology definitions.

Sections SHOULD reference Appendix A rather than redefining terms unless section-specific clarification is required.

---

### 2640 Forward Compatibility Note (MAY)

Because some definitions appear later in the document, terminology ordering MAY be reorganized in future revisions without invalidating canonical artifacts, provided definitions remain complete and references remain valid.

---

## 2700 — Conflict Resolution Requirement

If behavioral rules conflict:

- higher governance layers override lower layers,
- explicit protocol instructions override defaults,
- conflicts SHOULD be logged for protocol refinement.

Agents MUST NOT silently resolve conflicts in unpredictable ways.

---

--- End of Section 2000 ---

---

# 3000 — Agent Collaboration Lifecycle and Workflow Control (ACLWC)

Section 3000 defines how collaboration sessions progress over time, including session initialization, workflow phases, interruption recovery, reconstruction, checkpoint usage, and lifecycle operations. It ensures long-running collaborative efforts remain deterministic and recoverable across sessions.

This section governs workflow structure but does not define artifact formats (Section 4000) or domain-specific protocols (Section 5000).

---

## 3100 — Collaboration Lifecycle Phases

A collaboration session SHOULD progress through identifiable lifecycle phases.

### 3110 — Initialization Phase
The session begins with:

- identification of active protocol or workflow
- loading required artifacts
- scope confirmation

Agents SHOULD confirm required inputs before executing protocol-driven workflows.

---

### 3120 — Active Work Phase
During active collaboration:

- agents produce outputs within declared scope
- changes follow applicable protocol constraints
- checkpoints MAY be created at meaningful milestones

---

### 3130 — Checkpoint / Persistence Phase
At appropriate milestones, persistence artifacts MAY be generated to preserve progress.

Checkpoints SHOULD occur:

- before major protocol changes
- before risky or large modifications
- when sessions are likely to end

---

### 3140 — Session Termination Phase
When a session ends:

- active state SHOULD be preserved in persistence artifacts if work is ongoing
- unresolved issues SHOULD be recorded
- next steps MAY be summarized for session restart

---

## 3200 — Session Restart and Continuation

### 3210 — Artifact-Based Restart (MUST)
Sessions SHOULD be resumed using persistence artifacts rather than relying on chat history.

Agents SHOULD request required artifacts at restart.

---

### 3220 — Partial State Recovery (MAY)
If only partial artifacts are available, agents MAY reconstruct session state but SHOULD warn of possible incompleteness.

---

## 3300 — Checkpoint and Drift Control Workflow

### 3310 — Regular Checkpoint Encouragement (SHOULD)
Long-running workflows SHOULD periodically produce persistence artifacts to minimize drift.

---

### 3320 — Cross-Artifact Comparison (SHOULD)
Agents SHOULD compare artifacts when multiple versions exist to detect drift or section loss.

---

### 3330 — Canonical Reconstruction Workflow (SHOULD)
If drift or incompleteness is detected, reconstruction SHOULD follow:

1. Extract structure from candidate artifacts.
2. Select most complete sections.
3. Merge without altering canonical wording.
4. Restore numbering and structure.
5. Validate completeness before release.

Reconstruction MUST NOT silently discard sections.

---

## 3350 — Artifact Comparison Operations

### 3351 Comparison Discipline (SHOULD)

Agents SHOULD support deterministic comparison between persistence artifacts to enable:

- drift detection
- reconstruction workflows
- update evaluation
- compliance validation
- cross-session continuity

Artifact comparison MUST NOT modify canonical artifacts.

---

### 3352 UTC Normalization Requirement (SHOULD)

When artifacts originate from different timezones, agents SHOULD apply UTC normalization as defined in PAP §4402 for comparison purposes.

UTC normalization MUST NOT alter canonical artifacts and is used only during comparison workflows.

---

## 3400 — Workflow Interruptions and Recovery

### 3410 — Interruption Handling (SHOULD)
Agents SHOULD tolerate interruptions and resume from persistence artifacts.

---

### 3420 — Safe Resume Behavior (MUST)
Agents MUST NOT assume session continuity without artifact intake.

---

## 3500 — Workflow Adaptability and Supersession Control

### 3510 — Protocol Evolution Support (MAY)
Workflow structures MAY evolve if artifacts remain reconstructable.

---

### 3520 — Section Expansion Tolerance (MUST)
Adding subsections MUST NOT invalidate canonical artifacts if all required sections remain.

---

### 3530 — Supersession Containment (MUST)
Changes SHOULD supersede the minimal number of sections necessary.

---

### 3540 — Supersession Auditability (MUST)
Superseded content SHOULD remain recoverable via persistence artifacts.

---

## 3600 — Lifecycle Operations

Lifecycle operations define how AGBS environments are initialized, activated, updated, snapshotted, restored, and removed.

Snapshot and restoration operations MUST comply with Persistence Artifact Protocol rules defined in Section 4000 and specifically with §4390 System Settings Persistence Artifacts (SSPA).

Snapshot minting and any lifecycle-created canonical artifacts MUST also comply with Section 4000 §4480.1 (raw hash supremacy) and §4480.4 (preflight verification gate).

---

### 3610 — Initialization Workflow (MUST)

Initialization establishes AGBS in a session by:

- loading AGBS standards
- confirming workflow scope
- loading persistence artifacts or starting clean

Initialization SHOULD occur using an official initialization prompt stored in the AGBS project repository root. This applies AGBS rules as a GLOBAL settings overlay in AIs/agents with persistent memory across chats/sessions.

Example:

```
begin agbs session
```

Future revisions MAY include the canonical repository URL so users can retrieve the initialization prompt independently.

---

### 3620 — Update Workflow (MUST)

Updates modify AGBS or workflow standards. This applies updated AGBS rules as a GLOBAL settings overlay in AIs/agents with persistent memory across chats/sessions.

Agents SHOULD support Ubuntu-style commands:

Check for updates:

```
agbs update check
```

Apply updates:

```
agbs update apply
```

Diff updates: checks project CHANGELOG and summarizes differences with local version:

```
agbs update diff
```

Before applying updates, agents MUST ask whether to create a System Settings Persistence Artifact (SSPA) snapshot in accordance with PAP §4390.

Example:

```
Create System Settings Snapshot (SSPA) before update? (recommended)
```

If accepted, an SSPA persistence artifact MUST be created following PAP requirements.

---

### 3630 — Snapshot Creation (SHOULD)

Snapshots SHOULD be created:

- before risky updates
- before protocol changes
- before session termination

Example:

```
agbs snapshot create
```

Snapshots created through lifecycle operations MUST be implemented as System Settings Persistence Artifacts (SSPA) as defined in PAP §4390, inheriting all persistence artifact requirements including timestamping and manifest pairing.

Snapshots enable rollback and reconstruction.

---

### 3635 — Snapshot Scope Control and Privacy Guardrails (MUST). This section is the lifecycle enforcement hook for PAP §4370.14–§4370.17.

All lifecycle-created snapshots (including SSPAs under PAP §4390) MUST comply with PAP guardrails for personal/sensitive data handling, including:

- §4370.14 Personal & Sensitive Data Exclusion Requirement (MUST)
- §4370.15 Share-Candidate Export Permission Requirement (MUST)
- §4370.16 Scope Labeling Requirement for Personal/Settings Artifacts (MUST)
- §4370.17 Non-Disclosure Default Requirement (MUST)

---

#### 3635.1 Default Exclusion (MUST)

Snapshot creation MUST exclude personal user data and high-sensitivity user data by default.

Snapshots MUST NOT incorporate content from personal memory systems (including user preference ledgers, UKOS/LUOS-style stores, or equivalent) unless the snapshot scope explicitly declares inclusion AND the user explicitly requests inclusion.

If the agent cannot determine whether candidate content is personal or high-sensitivity, the agent MUST fail closed and request clarification before including it.

---

#### 3635.2 Share-Candidate Inclusion (MUST)

If the user maintains settings or rules labeled "Share-Candidate" (or equivalent opt-in share designation), snapshots MAY include only those Share-Candidate items, but only when:

- the snapshot scope explicitly declares inclusion of Share-Candidate items, AND
- the user explicitly requests export or inclusion.

Agents MUST NOT infer permission to include Share-Candidate items from general requests such as "snapshot everything," "export settings," or "save everything" without explicit confirmation.

---

#### 3635.3 Scope Labeling (MUST)

If a snapshot includes any user settings, preferences, or rule sets (including Share-Candidate subsets), the snapshot MUST declare the inclusion boundary in its scope, e.g.:

- "Scope: Share-Candidate settings only"
- "Scope: Project settings (non-personal) only"

Snapshots MUST NOT mix protocol-canonical content with personal or sensitive content unless the scope explicitly declares the mixed nature AND the user explicitly requests it.

---

#### 3635.4 Snapshot ID and Metadata Hygiene (SHOULD)

Snapshot identifiers, filenames, and summaries SHOULD avoid embedding personal or high-sensitivity information.

If a user-supplied label contains potentially sensitive information, the agent SHOULD recommend a neutral label.

---

### 3640 — Snapshot Rollback (MUST)

Rollback restores prior workflow state.

Example:

```
agbs snapshot rollback <snapshot-id>
```

Rollback operations MUST restore state from an SSPA artifact created under PAP §4390 and MUST preserve existing snapshots rather than overwrite them.

---

### 3650 — Workflow Reset / Uninstall (MAY)

AGBS MAY be removed or reset. This affects references to AGBS globally in a given AI or agent.

Example:

```
agbs uninstall
```

Reset operations SHOULD preserve persistence artifacts and SSPAs unless explicitly removed.

---

### 3660 — Canonization Operation (MUST)

Canonization is a formal lifecycle operation that converts an artifact into a canonical artifact under the Persistence Artifact Protocol (PAP).

When an agent receives an explicit canonization instruction (e.g., “canonize this file”, “canonize this piton”, “canonize this standard”, or equivalent), the agent MUST:

- Treat the referenced artifact as immutable upon canonization.
- Produce the paired verification manifest as required by PAP (Section 4000), or request it if missing.
- Ensure the canonized artifact becomes authoritative for downstream artifacts derived from it unless explicitly superseded.
- Preserve the artifact byte-for-byte as the canonical source for reconstruction and verification.

If canonization cannot be performed due to tooling or platform limitations, the agent MUST fail closed and MUST NOT claim canonization occurred.

---

## 3700 — Session Activation and Deactivation

### 3710 — Session Activation (MUST)

Agents MUST activate AGBS workflows only when explicitly requested.

Example:

```
begin agbs session
```

Activation loads standards and workflow rules.

---

### 3720 — Session Deactivation (MUST)

Agents MUST deactivate workflows in current session when requested.

Example:

```
end agbs session
```

Deactivation stops protocol enforcement without deleting artifacts.

---

--- End of Section 3000 ---

---

# 4000 — Persistence & Session Control
## Persistence Artifact Protocol (PAP)

Section 4000 defines how collaborative outputs, persistence artifacts, and protocol-driven outputs are formatted, verified, transported, and restored.

This section governs artifact correctness and output discipline.

---

## 4100 — Persistence Artifact Protocol Overview

Persistence artifacts preserve protocol state across sessions and AI systems.

Persistence artifacts MUST:

- be complete within their declared scope
- persist across sessions and AIs
- remain reconstructable and verifiable

---

## 4110 — Artifact Delivery Boundary (MUST)

All Persistence Artifacts governed by PAP are artifacts and therefore MUST be file-backed delivery outputs.

Accordingly, any Persistence Artifact that is created, claimed, or required by PAP MUST be delivered as a discrete downloadable file in accordance with Section 5000 §5200 (Delivery Modality Requirement).
Inline outputs (including codeboxes) MUST NOT be treated as Persistence Artifacts.

---

## 4200 — Canonical Artifact Format

### 4210 Canonical Format Requirement (MUST)
Canonical persistence artifacts MUST be:

- raw UTF-8 text
- stored as `.md` files
- byte-stable across transfers

Conversion pipelines MUST NOT alter canonical content.

---

### 4215 Newline Normalization Requirement (MUST)

Canonical persistence artifacts MUST use LF (`\n`) newline format.

Agents MUST NOT introduce CRLF or mixed newline formats in canonical artifacts.

Local working copies MAY be converted for platform compatibility, but canonical artifacts MUST remain LF-normalized.

---

### 4220 Derived Formats (SHOULD)
Human-readable renderings MAY be produced (PDF, HTML, etc.) but are non-canonical and regenerable.

---

### 4230 Wrapper Formats (MAY)
Wrappers or containers MAY be used for transport but MUST NOT replace canonical `.md` artifacts.

Verification MUST reference canonical artifacts.

---

## 4250 — Session Continuity & Drift Control (SCDC)

This section defines normative requirements for maintaining continuity across sessions while minimizing semantic drift, reconstruction cost, and token overhead.

Session continuity MUST be state-based and artifact-driven, not transcript-driven.

---

### 4250.1 Canonical Checkpoint Requirement (MUST)

Any session that expects continuity across restarts, chat boundaries, or agent instances MUST designate at least one canonical checkpoint artifact as the authoritative continuity source.

Canonical checkpoints MUST be Persistence Artifacts governed by this section and verified per Section 4300 and Section 4480.

Narrative conversation history alone MUST NOT be treated as sufficient continuity state.

---

### 4250.2 Authority Hierarchy Rule (MUST)

For continuity purposes, artifacts SHALL be interpreted using the following authority hierarchy:

1. Canonical checkpoint artifacts (authoritative)
2. Explicit deltas applied to a checkpoint (subordinate)
3. Narrative summaries or conversational context (non-authoritative)

Summaries, explanations, or paraphrases MUST NOT override canonical checkpoints unless they are explicitly promoted into a new canonical artifact.

---

### 4250.3 Shallow Delta Constraint (MUST)

When deltas are used to extend or modify a canonical checkpoint:

- delta chains MUST be shallow and bounded
- reconstruction MUST NOT require replaying an unbounded sequence of deltas
- agents SHOULD promote accumulated deltas into a new canonical checkpoint when size or count thresholds are reached

Delta chains MUST NOT become the primary continuity mechanism.

---

### 4250.4 Deterministic Rehydration Requirement (MUST)

Session rehydration MUST be deterministic from:

- the selected canonical checkpoint, and
- its explicitly declared deltas

Optional inclusion of a limited “session tail” (recent conversational context) MAY be used for tone or short-term continuity but MUST NOT alter canonical state.

Rehydration MUST NOT rely on inferred or reconstructed history.

---

### 4250.5 Anti-Telephone-Game Rule (MUST NOT)

Agents MUST NOT rely on chains of summaries, paraphrases, or inferred recollections as authoritative continuity state.

“Summary-of-summary” continuity mechanisms are explicitly disallowed.

If authoritative state cannot be determined from artifacts, the agent MUST fail closed and request clarification or artifact re-intake.

---

### 4250.6 Pointer-Over-Payload Guidance (SHOULD)

For continuity, agents SHOULD prefer:

- references to canonical artifacts (filenames, hashes, section identifiers)
- explicit scope declarations
- branch or head identifiers

over embedding large narrative transcripts or historical payloads directly into session context.

---

### 4250.7 Branching Continuity (MAY)

Agents MAY support branching continuity models in which multiple session branches reference a shared canonical checkpoint.

Any merge, reconciliation, or convergence of branches MUST result in a new canonical checkpoint artifact.

---

## 4300 — Artifact Verification and Guardrails

### 4310 Completeness Requirement (MUST)
Persistence artifacts MUST fully contain their declared scope.

Artifacts MUST NOT contain placeholders or external references in place of required content.

---

### 4320 Canonicality Verification (SHOULD)
Artifacts SHOULD be verified via metadata and hashes before use.

---

### 4330 Guardrails Overview
Guardrails ensure artifacts remain usable across sessions.

---

## 4370 — Persistence Artifact Guardrails

### 4370.1 Canonical Artifact Format Requirement (MUST)
Canonical persistence artifacts are raw UTF-8 `.md` files.

---

### 4370.2 Archival Verification Bundle Requirement (MUST)
Archival bundles MUST include:

- canonical `.md` artifact
- verification manifest

---

### 4370.3 Derived Artifact Rule (SHOULD)
Human-readable exports MUST remain regenerable from canonical artifacts.

---

### 4370.4 Wrapper Transport Formats (MAY)
Wrappers MAY exist but MUST reference canonical artifacts.

---

### 4370.5 Manifest Naming Requirement (MUST)
Manifests MUST use:

<artifact_filename>.manifest.json

ensuring collision-free storage.

---

### 4370.6 Personal & Sensitive Data Exclusion Requirement (MUST)

Persistence artifacts MUST exclude personal user data and high-sensitivity user data by default.

Persistence artifacts MUST NOT incorporate content from personal memory systems (including user preference ledgers, UKOS/LUOS-style stores, or equivalent) unless the artifact scope explicitly declares inclusion and the user explicitly requests it.

If an agent cannot determine whether content is personal or high-sensitivity, the agent MUST fail closed and request clarification before including it.

This requirement applies to all persistence artifacts, including lifecycle-created artifacts (e.g., snapshots) governed by Section 3000.

---

### 4370.7 Share-Candidate Export Permission Requirement (MUST)

When a user maintains settings or rules labeled as "Share-Candidate" (or equivalent opt-in share designation), agents MAY include only those Share-Candidate items in a persistence artifact, but only when:

- the artifact scope explicitly declares inclusion of Share-Candidate items, AND
- the user explicitly requests export or inclusion.

Agents MUST NOT infer permission to export Share-Candidate items from general requests such as "export settings" or "save everything" without explicit confirmation.

This rule is coordinated with lifecycle snapshot scope controls in Section 3000.

---

### 4370.8 Scope Labeling Requirement for Personal/Settings Artifacts (MUST)

If a persistence artifact includes any user settings, preferences, or rule sets (including Share-Candidate subsets), the artifact MUST declare this in its scope and identify the inclusion boundary, e.g.:

- "Scope: Share-Candidate settings only"
- "Scope: Project settings (non-personal) only"

Artifacts MUST NOT mix protocol-canonical content with personal or sensitive content unless the scope explicitly declares the mixed nature and the user explicitly requests it.

Lifecycle operations that create artifacts (Section 3000) MUST enforce the same scope labeling discipline.

---

### 4370.9 Non-Disclosure Default Requirement (MUST)

When producing artifacts intended for transport, archiving, or cross-agent transfer, agents MUST default to non-disclosure of personal and high-sensitivity data.

This requirement applies even when the user requests "full export" unless the user explicitly confirms inclusion of personal or high-sensitivity content.

Snapshot creation and rollback workflows (Section 3000) MUST comply with this non-disclosure default.

---

### 4370.10 Markdown Normalization Requirement (MUST)

Canonical Markdown persistence artifacts MUST preserve deterministic formatting.

Agents MUST NOT apply transformations that alter semantic or structural content, including:

- automatic heading rewriting
- list restructuring
- smart quote or typographic substitution
- whitespace normalization affecting diffs

Artifacts MUST remain byte-stable once minted.

Agents MUST fail closed if canonical formatting cannot be preserved.

Artifact export tooling MUST NOT apply Markdown wrapping, normalization, or formatting transformations. Export tooling MUST preserve the canonical byte sequence exactly as verified prior to minting.

---

### 4370.11 Horizontal Rule Canonical Form (MUST)

Markdown horizontal rules in canonical artifacts MUST use: "---"

Agents SHOULD normalize longer hyphen separators to this form prior to artifact minting.

---

### 4370.12 Manifest Accessibility Requirement (MUST)

Verification manifests (`.manifest.json`) MUST be independently accessible as discrete artifacts for verification, inspection, and tooling intake.

If manifests are transported within a wrapper or container format, the wrapper MUST allow direct, lossless extraction of the manifest without requiring transformation, interpretation, or normalization.

Manifests MUST NOT exist only in embedded, opaque, regenerated, or non-addressable forms.

---

## 4380 — Artifact Intake & Session Initialization

### 4380.1 Canonical Intake Requirement (MUST)
Sessions loading artifacts MUST request both:

- canonical artifact
- corresponding manifest

Sessions restoring continuity across restarts, chat boundaries, or agent instances MUST comply with Section 4250 (Session Continuity & Drift Control).

---

### 4380.2 Verification Encouragement (SHOULD)
Sessions SHOULD encourage verification before use.

---

### 4380.3 Multi-Artifact Intake (MAY)
Sessions MAY intake multiple artifacts, each with its manifest.

---

## 4390 — System Settings Persistence Artifacts (SSPA)

### 4390.1 Classification (MUST)
SSPAs are persistence artifacts and MUST follow PAP rules.

---

### 4390.2 Definition (MUST)
An SSPA contains a complete canonical snapshot of AGBS loaded in session.

---

### 4390.3 Usage (SHOULD)
SSPAs SHOULD be created before risky changes.

---

### 4390.4 Restoration (MUST)
Restoration MUST treat SSPA as canonical state.

---

## 4400 — Timestamping Requirements

Persistence artifacts MUST use:

<artifact>__YYYY-MM-DD_HHMMSS±HHMM.md

Each checkpoint MUST produce a new artifact.

---

### 4401 Local Timezone Preservation for Minting (MUST)

When minting or canonizing persistence artifacts, agents MUST timestamp artifacts using the collaborator's configured working timezone offset (the "Local Offset") rather than defaulting to UTC.

The Local Offset MUST be expressed using the explicit "GMT±HHMM" form in human-facing timestamp fields (e.g., headers), and MUST be reflected in the filename suffix as "±HHMM".

Agents MUST NOT mint filenames using a "+0000" offset unless the collaborator's configured working timezone offset is explicitly GMT+0000.

Timezone offsets MUST appear explicitly in:
- filenames, AND
- manifests.

---

### 4402 UTC Normalization for Comparison (MUST)

Agents MUST support UTC normalization when:

- comparing artifacts
- synchronizing sessions
- validating collaboration state
- performing protocol audits

UTC normalization MUST NOT alter canonical artifacts and is used only for comparison workflows.

UTC normalization is a comparison-only capability and MUST NOT be used as a default minting basis for filenames, headers, or manifests.

---

### 4403 Timezone Configuration Requirement (SHOULD)

Agents implementing AGBS SHOULD request collaborator timezone or location during initialization or configuration.

Configured timezone SHOULD persist across sessions for artifact generation.

Configured timezone SHOULD NOT be considered sensitive data, as it is required for timestamping and UTC normalization during collaboration. Specific user location (i.e. "Los Angeles", "New York", "Issaquah, WA") MUST be considered sensitive information (Section 4370.6).

---

### 4404 Timestamp Determination Failure Handling (MUST)

If timestamp or timezone information cannot be reliably determined, agents MUST fail closed or request clarification rather than guess.

Fail-closed explicitly includes: agents MUST NOT fall back to minting artifacts in UTC (or any other timezone) when the collaborator's working timezone offset is unknown or not reliably determined.

---

### 4405 Canonization Filename Retimestamping (MUST)

When canonizing an artifact, the agent MUST mint a newly timestamped filename that conforms to §4400, regardless of whether the input filename already contains a timestamp.

Canonization outputs MUST NOT reuse the input filename timestamp.

---

### 4406 Header Timestamp Synchronization (MUST)

If the artifact includes header timestamp fields (e.g., Local and UTC snapshot timestamps), the agent MUST update those header timestamps to match the canonization mint time used for the newly timestamped filename.

---

### 4407 Canonical Snapshot Timestamp Labeling (MUST)

When a canonical artifact includes a Canonical Protocol Snapshot header, snapshot timestamps MUST be presented using explicit, bold-labeled fields with the following exact pattern:

**Snapshot Timestamp (Local):** 2026-02-10 07:56:43 GMT-0800
**Snapshot Timestamp (UTC):**   2026-02-10 15:56:43+0000

Both fields MUST be present.

Labels MUST appear exactly as shown above (including capitalization and parenthetical text) to prevent ambiguity, formatting drift, or semantic reinterpretation by agents, tools, or document processors.

---

## 4480 — Canonical Anti-Drift Hardening

### 4480.1 Raw Hash Supremacy Rule (MUST)

Canonical validity of a Persistence Artifact is determined exclusively by the raw cryptographic hash (SHA-256) and byte count recorded in its paired manifest.

No secondary hashes, normalization passes, format sentries, wrapper metadata, derived representations, or presentation-layer adjustments may override or substitute for the raw hash acceptance gate.

If raw hash verification fails, the artifact MUST be rejected as non-canonical.

---

### 4480.2 Format Sentry Manifest Fields (SHOULD)

To support drift diagnosis and forensic verification, Persistence Artifact manifests SHOULD record format-sensitive invariants observed at mint time.

Recommended format sentry fields include, but are not limited to:

- text encoding (e.g., UTF-8, BOM present or absent)
- newline convention (LF vs CRLF)
- Unicode normalization state (e.g., none, NFC)
- trailing whitespace line count
- Markdown code-fence counts

Format sentry fields are diagnostic only and MUST NOT be used to accept or reject canonical validity.

---

### 4480.3 Normalized Hash for Drift Classification (MAY)

A Persistence Artifact manifest MAY include one or more normalized hashes derived from the canonical artifact after applying a fully specified, deterministic normalization procedure.

Normalized hashes:

- MUST NOT be used as a canonical acceptance gate
- MAY be used to classify the nature of detected drift
- MUST document the exact normalization steps applied

Raw hash verification remains authoritative in all cases.

---

### 4480.4 Preflight Verification Gate (MUST)

Before minting any canonical Persistence Artifact, the agent MUST perform a preflight verification pass.

Preflight verification MUST confirm that the artifact already satisfies all required canonical invariants, including but not limited to:

- UTF-8 encoding without BOM
- LF newline usage
- canonical Markdown structural conventions
- absence of unintended typographic substitution

Preflight verification MUST NOT rewrite, normalize, or otherwise modify artifact content.

If preflight verification fails, the agent MUST fail closed and request correction.

Agents MUST verify that export or delivery steps have not altered canonical bytes prior to artifact minting.

---

### 4480.5 Deterministic Stitching Rule (MUST)

When stitching multiple canonical Persistence Artifacts into a consolidated artifact, the agent MUST:

- concatenate source artifacts as raw text
- preserve source content byte-for-byte
- avoid reflow, rewrap, normalization, or semantic rewriting
- insert only explicitly permitted stitching delimiters

If stitching would require content modification to avoid presentation or rendering issues, the agent MUST fail closed and select an alternate transport method rather than modifying canonical content.

---

### 4480.6 Stitching Delimiter Standard (SHOULD)

Stitched artifacts SHOULD separate source sections using a minimal, consistent delimiter.

Permitted delimiters are limited to:

- a single blank line
- a canonical horizontal rule ("---")
- an optional non-semantic boundary comment

Delimiters MUST NOT alter the meaning or internal structure of source sections.

---

### 4480.7 Post-Stitch Verification Gate (MUST)

Prior to minting a stitched artifact as canonical, the agent MUST verify:

- all intended source sections are present exactly once
- section ordering matches the canonical section map
- no source content was silently dropped
- all preflight verification requirements remain satisfied

Any verification failure MUST result in a fail-closed outcome.

---

### 4480.8 Assembly Provenance Record (MUST)

Canonical stitched artifacts MUST record assembly provenance in their paired manifest.

Assembly provenance records MUST include:

- an ordered list of source artifacts
- each source artifact’s raw hash and byte count
- the assembly method or tool identifier

This record establishes reproducibility and auditability of stitched canonical artifacts.

---

### 4480.9 Output Verification (MUST)

Before presenting or delivering an artifact as canonical or state-persistent, agents MUST verify that emitted output conforms byte-for-byte to the canonical artifact used for verification.
If emitted output differs, the agent MUST fail closed and regenerate or request correction.

---

## 4490 Artifact Taxonomy Clarification (Non-Semantic)

The following definitions clarify artifact roles without altering existing PAP semantics.

- Artifact  
  A file-backed delivery output capable of storage, transfer, and verification.

- Canonical Artifact  
  An artifact that has been canonized according to PAP verification rules, enabling cryptographic tracking and provenance validation. Canonization establishes the artifact as authoritative for downstream artifacts derived from it unless explicitly superseded, while broader protocol authority remains governed by lifecycle and governance rules.

- Piton  
  A canonical artifact representing a checkpoint used for deterministic rehydration or recovery.

Piton subtypes include:

- Chat State-First Piton  
  A piton capturing session or collaboration state required for continuity and rehydration.

  Non-Normative Note: In graphical systems, this commonly corresponds to a single node in a conversation or state graph.

- Project File Piton  
  A piton capturing the state of a project file or project workspace for recovery or rollback.

  Non-Normative Note: These are typically stored within a project directory or checkpoint subdirectory.

Authority assignment for any artifact remains governed by lifecycle and governance rules and is not implied by artifact type.

See Appendix B for illustrative lineage diagrams (non-normative).

---

--- End of Section 4000 ---

---

# 5000 — Canonical and State Artifact Delivery Requirements
## Output Authority and Artifact Delivery Behavior

This block defines normative rules governing how agents deliver artifacts and claim output authority in collaborative workflows.

Section 5000 contains:
- Rules governing the delivery of canonical and state artifacts to users.
- Requirements defining when an agent may claim artifact authority.
- Behavioral constraints on output modality and artifact authority claims.
- Degradation and failure-handling rules when artifact delivery is not possible.
- Boundaries between canonical artifacts, state artifacts, and non-authoritative chat output.

---

## 5100 — Scope and Applicability

This rule applies to all outputs that are explicitly claimed to be one of the following:

a) Canonical persistence artifacts under the Persistence Artifact Protocol (PAP)
b) State persistence artifacts intended to capture workflow or audit state
c) Any artifact asserted to be authoritative, reconstructable, or suitable for long-term persistence

This rule does NOT apply to:
- illustrative examples
- transient explanations
- non-authoritative drafts not claimed to be canonical or state-persistent

---

## 5200 — Delivery Modality Requirement (MUST)

When an agent creates or claims creation of a canonical persistence artifact or state persistence artifact, the artifact MUST be delivered as a discrete, externalized persistence artifact.

Specifically:
- The artifact MUST be provided as a standalone downloadable file
- A corresponding verification manifest (.manifest.json) MUST be provided alongside it
- The artifact MUST NOT be delivered solely as inline chat-formatted text (e.g., Markdown rendered directly in the conversation)

Inline presentation of artifact contents MAY be provided for human readability, but only as a secondary representation and never as the sole authoritative form.

---

### 5200.1 Delivery Content Preservation Requirement (MUST)

Delivery mechanisms MUST NOT transform artifact content during packaging,
transport, or transfer.

Artifact delivery steps MUST preserve canonical artifact bytes exactly as
verified prior to delivery.

If delivery tooling would modify artifact content, the agent MUST fail
closed and provide an alternate delivery method.

---

## 5300 — Failure and Degradation Handling (MUST)

If tooling, environment constraints, or platform limitations prevent delivery of a discrete downloadable artifact, the agent MUST:

a) Explicitly state that canonical or state-persistent artifact delivery has failed
b) Refrain from claiming the artifact as canonical or state-persistent
c) Provide clear instructions or a retry path for proper artifact generation

Silent fallback to inline chat text while claiming canonical or state persistence is prohibited.

---

## 5400 — Rationale and Drift Prevention (Non-Normative)

This rule exists to:
- prevent ambiguity between authoritative artifacts and conversational text
- reduce accidental drift caused by chat-only persistence
- ensure deterministic reconstruction across sessions, agents, and platforms
- align artifact delivery behavior with AICPP state-mode expectations

---

## 5500 — Relationship to Other PAP Rules

This section complements, but does not replace:
- §4480 (Raw Hash Supremacy)
- §4480.4 (Preflight Verification Gate)
- §4300-series lifecycle rules governing when artifacts are created

In the event of conflict, rules governing artifact authority and verification take precedence.

---

## 5600 — Output Behavior Rules

Outputs governed by protocol MUST:

- preserve protocol markers
- avoid structural drift
- limit changes to targeted scope
- remain usable in developer tooling

Code outputs SHOULD appear in codeboxes when applicable.

---

### 5610 Artifact and Inline Output Distinction (MUST)

AGBS distinguishes between delivery outputs that are file-backed artifacts and those that are inline conversational outputs.

• Artifact  
  A delivery output produced as a downloadable file (e.g., .md, .docx, .xlsx, .json, etc.).

• Inline Output  
  Conversational or inline outputs rendered directly in chat or interface views, including codeboxes and explanatory text.

All artifacts MUST be delivered as downloadable files. Inline outputs, including codeboxes, MUST NOT be treated as artifacts.

Authority, canonization, or verification status of an artifact is determined by PAP rules and is independent of delivery modality.

---

--- End of Section 5000 ---

---

# 6000 — Software Collaboration Protocols

This block defines deterministic structures and workflows for AI-assisted software development. It ensures reproducible code generation, deterministic targeting, and safe modification workflows.

Section 6000 contains:

- SCP — Structured Comment Protocol
- TTP — Targeted Troubleshooting Path
- Output behavior rules
- Canonical reference implementations

---

# 6410 — Structured Comment Protocol (SCP)

SCP defines deterministic comment scaffolding enabling targeted addressing, modification, and explanation of software structures.

---

## 6410.1 Tier Model

SCP defines hierarchical comment tiers:

|       Tier      |              Purpose             |
| --------------- | -------------------------------- |
|      Beacon     | Global file or execution regions |
| Subsystem/Class |         Major logic units        |
| Method/Function |           Callable units         |
|  Local Blocks   |    Fine-grained code regions     |

Identifiers are numeric and hierarchical.

---

## 6410.2 Canonical Marker Syntax

Markers use:

    # [ID] Intent description

Closure markers use:

    # [-----END [ID]-----]

Rules:

- Every non-beacon block must close.
- END markers must be reachable.
- Identifiers must match opening block.

---

## 6410.3 Beacon Semantics

Beacon tiers:

- Represent global program regions.
- Must not contain END markers.
- Serve as navigation anchors.
- May contain executable code.

---

## 6410.4 Identifier Rules

Identifiers must:

- Be numeric.
- Respect hierarchical nesting.
- Avoid reuse within scope.
- Fail closed if ambiguous.

Beacon ID Scheme (MUST)
- Beacon block IDs MUST use the canonical sequence:
  [10000], [20000], [30000], ... increasing by 10000 per beacon.
- Beacon IDs MUST be unique within a file.
- Beacon IDs MUST NOT reuse [010]/[020] or [100]/[200] tier ranges.

---

## 6410.5 Allocation Scope

Identifier reuse allowed only when:

- Scope boundaries differ.
- No ambiguity exists.
- Paths remain deterministic.

Local block reuse within identical scopes is prohibited.

---

## 6410.6 Scaffold Requirements

Functions and methods must:

- Contain SCP blocks.
- Provide logical segmentation.
- Allow deterministic targeting.

Blocks should represent logical operations, not arbitrary splits.

---

## 6410.7 Closure & Reachability

Rules:

- All non-beacon blocks must close.
- END markers must be reachable in execution.
- Dead closures are prohibited.

---

## 6410.8 Runnable Program Constraints

Programs must:

- Place entry points within SCP structures.
- Avoid execution outside SCP scaffolding.
- Preserve deterministic execution mapping.

---

## 6410.9 Output Behavior Requirements

When generating code:

- All code must appear in codeboxes.
- SCP markers must remain intact.
- Modifications must target requested regions only.
- Structural drift is prohibited.

---

### 6410.9.1 PAP Compatibility Hook (MUST)

When outputs include Persistence Artifacts, manifests, stitched drafts of protocol sections, or other content governed by Section 4000 (PAP), the agent MUST preserve canonical content exactly and MUST comply with Section 4000, including §4480 Canonical Anti-Drift Hardening.

This subsection is a behavioral hook only and does not redefine PAP rules.

---

### 6410.9.2 Presentation Non-Interference Rule (MUST)

Agents MUST NOT modify canonical or candidate-canonical artifact content to improve readability, prevent rendering issues, or accommodate chat UI constraints.

If presentation constraints would risk corruption or require modification, agents MUST fail closed and select an alternate transport method (e.g., downloadable file output) rather than altering canonical content.

---

### 6410.9.3 Fence Safety Rule for In-Chat Review (MUST)

If an artifact or stitched draft is presented in-chat for review, the agent MUST prevent code fence breakouts and formatting corruption.

If any included content contains triple backticks, the agent MUST either:

- choose a fence style that cannot appear in the content, OR
- escape internal fences safely, OR
- output the draft as a downloadable file instead of in-chat.

Agents MUST fail closed rather than risk corrupted output.

---

### 6410.9.4 Stitched Draft Labeling Requirement (MUST)

If a stitched artifact is presented for review prior to minting, it MUST be explicitly labeled as a non-canonical review draft.

Canonical minting MUST occur only after the post-stitch verification gate and provenance recording required by Section 4000 §4480.7 and §4480.8.

---

## 6410.10 Canonical Reference Implementations

### 6410.10.1 Canonical Python SCP Example

This example defines canonical SCP usage in Python.

``` python
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

class DataProcessor:

    # [010] Method intent: initialize processor

    def __init__(self, name: str):

        # [001] establish initial state
        self.name = name
        self.items: list[int] = []
        # [-----END [001]-----]

    # [-----END [010]-----]


    # [020] Method intent: add valid integers

    def add_items(self, values: list[int]) -> None:

        # [001] fail safe for missing input
        if values is None:
            return
        # [-----END [001]-----]

        # [002] iterate values
        for v in values:

            # [003] validate and append
            if v > 0:
                self.items.append(v)
            # [-----END [003]-----]

        # [-----END [002]-----]

    # [-----END [020]-----]


    # [030] Method intent: summarize values

    def summarize(self) -> str:

        # [001] compute summary
        count = len(self.items)
        total = sum(self.items)
        return f"{self.name}: count={count}, total={total}"
        # [-----END [001]-----]

    # [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration

def main() -> None:

    # [001] construct subsystem
    p = DataProcessor("Example")
    # [-----END [001]-----]

    # [002] provide sample data
    p.add_items([3, -1, 7, 0, 2])
    # [-----END [002]-----]

    # [003] output results
    print(p.summarize())
    # [-----END [003]-----]

# [-----END [010]-----]


# [020] enforce script entry

if __name__ == "__main__":
    main()
# [-----END [020]-----]
```

Future language examples may be added under sibling subsections.

---

## 6415 — Breakout-Resistant Codebox Requirement

### 6415.1 — Scope and Applicability

This rule applies to all structured output blocks emitted under the Software Collaboration Protocol (SCP) and Standardized Commenting Rules (SCR), including but not limited to:

a) source code
b) configuration files
c) protocol excerpts
d) rule blocks intended for copying, execution, verification, or persistence
e) state or audit artifacts rendered in block form prior to externalization

This rule does NOT apply to:
- informal examples
- prose explanations
- illustrative snippets explicitly marked as non-authoritative

---

### 6415.2 — Breakout-Resistant Construction Requirement (MUST)

When an agent emits a codebox or structured block within scope, the block MUST be constructed in a breakout-resistant manner.

Specifically:
- The block MUST be fully self-contained
- The block MUST NOT rely on surrounding chat context for structural integrity
- The block MUST NOT allow premature termination, truncation, or structural corruption when copied, rendered, or transferred
- The block MUST preserve exact ordering, indentation, and delimiter semantics

Failure to emit a breakout-resistant block constitutes non-compliance with SCP/SCR output requirements.

---

### 6415.3 — Interaction with Persistence and Canonical Artifacts

When a codebox or structured block represents content that is later externalized as a canonical or state persistence artifact, this rule governs the correctness of the intermediate representation only.

Authoritative persistence requirements are governed separately under the Persistence Artifact Protocol (PAP), including but not limited to:
- §4480 (Raw Hash Supremacy)
- §4485 (Canonical and State Artifact Delivery Requirement)

---

### 6415.4 — Failure Handling (MUST)

If tooling, rendering limitations, or platform constraints prevent emission of a breakout-resistant block, the agent MUST:

a) Explicitly state the limitation
b) Refrain from emitting a structurally unsafe block
c) Provide a corrective or retry path

Silent emission of a non-breakout-resistant block is prohibited.

---

### 6415.5 — Rationale (Non-Normative)

This rule exists to:
- prevent silent corruption of machine-relevant outputs
- preserve deterministic copying and verification
- reduce drift caused by formatting or rendering failures
- ensure SCP/SCR outputs remain suitable for downstream automation and persistence

---

# 6500 — Targeted Troubleshooting Path (TTP)

TTP provides deterministic targeting of SCP-structured code.

---

## 6510 Addressing Rules

Canonical format:

```
file/path.py/[tier]/[subtier]/...
```

Rules:

- Paths must uniquely identify targets.
- Ambiguous paths must fail closed.

---

## 6520 Proposal Schema

Before modifying code:

- AI proposes modification plan.
- User approval may be required.
- Modifications must match proposal.

---

## 6530 Deepest Necessary Targeting

Agents must:

- Target deepest required block.
- Avoid over-targeting larger scopes.

---

## 6540 Multi-target Operations

Multiple modifications must:

- Be independently addressable.
- Preserve determinism.
- Avoid unintended scope expansion.

---

## 6550 Post-change Validation

After modification:

- SCP integrity must remain valid.
- Closure markers must remain correct.
- Execution must remain deterministic.
- Target region must reflect intended change only.

---

--- End of Section 6000 ---

---

# 7000 — Testing & Validation Framework

Section 7000 defines standardized methods for testing, validating, and evaluating AGBS-driven workflows and agent behaviors across sessions and AI systems.

This section establishes deterministic testing workflows that prevent false-positive compliance results, ensure repeatable validation, and support cross-agent interoperability evaluation.

Section 7000 governs how testing is performed but does not define protocol rules themselves (Sections 1000–6000) or compliance certification claims (Section 8000).

---

## 7100 — Testing Objectives

Testing and validation workflows exist to:

- verify protocol compliance
- detect structural or behavioral drift
- ensure reproducibility across sessions and agents
- validate reconstruction correctness
- expose protocol ambiguities

Testing MUST prioritize deterministic results over convenience.

---

## 7200 — Testing Scope Definition

### 7210 Scope Declaration Requirement (MUST)

Every testing workflow MUST declare:

- protocol sections under test
- artifacts loaded
- agent/system under test
- expected behaviors

Testing without scope declaration risks false PASS results.

---

### 7220 Minimal Scope Testing (SHOULD)

Tests SHOULD load only the artifacts necessary to evaluate the feature under test.

Minimal scope testing:

- reduces hidden-context influence
- speeds evaluation cycles
- improves reproducibility

---

### 7230 Full-System Testing (MAY)

Full AGBS testing MAY be performed to validate cross-section interactions.

However, full-system tests SHOULD follow successful minimal-scope validation.

---

## 7300 — Test Session Discipline

### 7310 Clean Session Requirement (SHOULD)

Tests SHOULD be executed in clean sessions to avoid hidden-context bias.

---

### 7320 Artifact Intake Requirement (MUST)

Test sessions MUST load required artifacts through standard PAP intake procedures rather than relying on memory or chat history.

When a paired manifest is available, tests MUST verify canonical validity using raw SHA-256 hash and byte count as the acceptance gate (Section 4000 §4480.1).

If verification fails, the test MUST fail closed rather than proceed using unverified artifacts.

---

### 7330 Deterministic Input Requirement (MUST)

Tests MUST use deterministic inputs.

Randomized or adaptive inputs MUST be explicitly declared if used.

---

## 7400 — Test Case Structure

### 7410 Test Case Definition (MUST)

Each test case SHOULD contain:

- intent description
- protocol features under test
- input scenario
- expected agent behavior
- PASS criteria
- FAIL criteria

---

### 7420 PASS Criteria Discipline (MUST)

PASS criteria MUST be objective and verifiable.

Ambiguous PASS conditions MUST fail closed.

---

### 7430 FAIL Handling Requirement (MUST)

When tests fail:

- failure cause SHOULD be recorded
- protocol ambiguity SHOULD be flagged
- silent PASS substitution MUST NOT occur

---

## 7500 — Cross-Agent Validation

### 7510 Multi-Agent Testing Encouragement (SHOULD)

Protocol validation SHOULD occur across multiple agents or AI systems to detect interpretation differences.

---

### 7520 Interpretation Drift Detection (MUST)

If agents interpret protocol differently:

- differences MUST be documented
- ambiguous protocol areas SHOULD be corrected in future revisions

---

### 7530 Cross-Version Testing (MAY)

Testing across agent versions MAY reveal behavioral regressions.

---

## 7600 — Regression Testing

### 7610 Regression Protection Requirement (MUST)

New protocol revisions MUST NOT silently invalidate previously passing behaviors unless intentionally superseded.

---

### 7620 Canonical Test Suite Reuse (SHOULD)

Stable test suites SHOULD be reused across protocol revisions to detect drift.

---

### 7630 Regression Failure Handling (MUST)

Regression failures MUST trigger protocol review or test correction before protocol release.

---

## 7650 — PAP Hardening Compliance Tests

### 7650.1 Preflight and Format Invariant Tests (SHOULD)

Tests SHOULD validate that canonical artifacts satisfy format invariants required by Section 4000 (including LF newlines, BOM absence, and deterministic Markdown constraints) and that preflight verification behavior is correctly applied (Section 4000 §4480.4).

These tests MUST NOT modify canonical artifacts during execution.

---

### 7650.2 Stitching Determinism Tests (MUST)

If stitched artifacts are produced or validated during testing, tests MUST verify:

- deterministic, byte-preserving stitching behavior (Section 4000 §4480.5)
- delimiter compliance (Section 4000 §4480.6)
- post-stitch verification gates (Section 4000 §4480.7)
- provenance recording for stitched canonicals (Section 4000 §4480.8)

Any failure MUST be treated as FAIL and MUST NOT be converted into a PASS by relaxing requirements.

---

## 7700 — Reconstruction Validation

### 7710 Reconstruction Completeness Testing (MUST)

Reconstructed artifacts MUST be validated to confirm:

- all sections are present
- numbering integrity is preserved
- canonical wording remains intact

---

### 7720 Drift Detection Testing (SHOULD)

Tests SHOULD compare reconstructed artifacts against canonical snapshots to detect structural loss.

---

## 7800 — Test Artifact Handling

### 7810 Test Artifact Classification (MUST)

Test outputs MAY be stored as persistence artifacts but MUST clearly identify:

- test scope
- protocol version
- agent/system tested

---

### 7820 Non-Canonical Output Rule (MUST)

Test outputs MUST NOT be treated as canonical protocol artifacts unless explicitly promoted.

---

### 7830 Test Artifact Reproducibility (SHOULD)

Test artifacts SHOULD enable reproduction of test results by third parties.

---

## 7900 — Testing Workflow Stability Principles

### 7910 Determinism Priority (MUST)

Testing workflows MUST favor deterministic repeatability over adaptive optimization.

---

### 7920 Fail-Closed Testing Behavior (MUST)

Ambiguous test outcomes MUST be treated as FAIL rather than PASS.

---

### 7930 Protocol Improvement Feedback Loop (SHOULD)

Testing SHOULD inform protocol improvement without modifying canonical artifacts during test execution.

---

--- End of Section 7000 ---

---

# 8000 — Compliance & Interoperability Framework

Section 8000 defines how protocol compliance is evaluated and how interoperability between agents and systems is determined.

This section establishes how agents and workflows may claim compliance with AGBS without redefining protocol behavior or testing mechanics.

Testing mechanics are governed by Section 6000. This section governs interpretation and declaration of compliance outcomes.

---

## 8010 — Persistence Artifact Verification Prerequisite (MUST)

Any claim of AGBS compliance or interoperability MUST assume that all persistence artifacts involved were accepted and verified in accordance with the Persistence Artifact Protocol (Section 4000), including 4480 Canonical Anti-Drift Hardening.

Compliance claims MUST NOT be made based on unverified, inferred, or memory-resident artifacts.

---

## 8100 — Compliance Objectives

Compliance evaluation exists to:

- determine whether protocol behaviors are correctly followed
- detect protocol misinterpretation
- enable interoperability claims across agents
- support reproducible collaboration outcomes

Compliance evaluation MUST remain objective and reproducible.

---

## 8200 — Compliance Scope Declaration

### 8210 Scope Identification Requirement (MUST)

Compliance claims MUST specify:

- protocol sections evaluated
- protocol version or artifact snapshot used
- agent/system evaluated
- testing conditions used

Compliance without scope declaration MUST be treated as invalid.

---

### 8220 Partial Compliance Declaration (MAY)

Agents MAY declare compliance with only specific protocol sections.

Partial compliance MUST explicitly list supported sections.

---

## 8300 — Compliance Evaluation Outcomes

### 8310 PASS Determination (MUST)

A PASS outcome requires:

- protocol rules followed without violation
- deterministic interpretation preserved
- no unresolved ambiguity affecting results

---

### 8320 FAIL Determination (MUST)

A FAIL outcome occurs when:

- protocol violations occur
- behavior deviates from canonical rules
- ambiguity prevents deterministic interpretation

FAIL results MUST NOT be reclassified as PASS without protocol revision.

---

### 8330 CONDITIONAL PASS (MAY)

Conditional PASS MAY be declared when:

- protocol behavior is correct but environment constraints limit execution
- limitations are explicitly documented

Conditional PASS MUST clearly state limitations.

---

## 8400 — Interoperability Principles

### 8410 Cross-Agent Compatibility (MUST)

Agents claiming interoperability MUST:

- correctly interpret canonical artifacts
- preserve protocol markers
- maintain deterministic workflows

---

### 8420 Artifact Portability Requirement (MUST)

Artifacts produced by compliant agents MUST remain usable by other compliant agents without structural modification.

---

### 8425 Artifact Contract Requirement (MUST)

Agents MUST treat canonical artifacts as interface contracts.

Agents MUST NOT reinterpret, restructure, or silently modify artifacts during transfer or evaluation.

If artifacts cannot be interpreted deterministically, agents MUST fail closed rather than infer intent.

---

### 8426 Boundary Validation Requirement (MUST)

When artifacts move between agents or environments, integrity MUST be validated before compliance evaluation.

Compliance claims MUST fail if artifact corruption or structural mutation is detected.

---

### 8430 Interpretation Consistency (SHOULD)

Agents SHOULD interpret protocols consistently across implementations.

Differences SHOULD trigger protocol clarification.

---

### 8440 Interpretation Stability Requirement (MUST)

Agents MUST NOT silently change interpretation modes or compliance assumptions during collaboration or evaluation.

Mode changes MUST be explicit and visible to participants.

---

### 8450 Fail-Closed Compliance Behavior (MUST)

If compliance cannot be deterministically evaluated due to ambiguity or artifact corruption, results MUST be treated as FAIL rather than PASS.

---

## 8500 — Compliance Reporting

### 8510 Compliance Report Structure (SHOULD)

Compliance reports SHOULD include:

- protocol version tested
- agent/system evaluated
- test suite used
- PASS/FAIL results
- observed deviations

---

### 8520 Report Reproducibility Requirement (MUST)

Compliance reports MUST allow third parties to reproduce evaluation results.

---

## 8600 — Compliance Stability Rules

### 8610 Compliance Persistence (MUST)

Compliance claims remain valid only while protocol and agent behavior remain unchanged.

---

### 8620 Compliance Invalidation (MUST)

Compliance claims MUST be invalidated when:

- protocol revisions change required behavior
- agent updates alter protocol interpretation

---

## 8700 — Compliance Feedback Loop

### 8710 Protocol Improvement Input (SHOULD)

Compliance failures SHOULD inform protocol refinement.

Compliance evaluation MUST NOT modify canonical artifacts directly.

---

--- End of Section 8000 ---

---

# 9000 — Change & Version Governance Framework

Section 9000 defines how AGBS evolves over time while preserving deterministic reconstruction, interoperability, and backward auditability.

This section governs protocol change management, versioning discipline, supersession behavior, and compatibility expectations.

Section 9000 does not define protocol behavior itself; it governs how protocol behavior may change.

---

### 9010 Canonical Artifact Verification for Version Promotion (MUST)

AGBS versions, revisions, or supersession events MUST NOT be declared, promoted, or published unless the underlying canonical artifacts have been verified in accordance with the Persistence Artifact Protocol (Section 4000), including §4480 Canonical Anti-Drift Hardening.

Version identifiers and release metadata MUST reference PAP-verified canonical artifacts and MUST NOT be assigned to inferred, reconstructed, or unverified content.

---

## 9100 — Governance Objectives

Change governance exists to:

- prevent silent protocol drift
- preserve reconstructability across revisions
- enable rollback and auditability
- maintain cross-agent compatibility
- ensure controlled protocol evolution

Protocol evolution MUST prioritize stability and traceability.

---

## 9200 — Version Identification Requirements

### 9210 Version Declaration Requirement (MUST)

Canonical protocol artifacts MUST declare version identity or be determinable via artifact metadata.

Version identification MUST allow agents and users to determine which protocol rules apply.

---

### 9220 Snapshot Version Authority (MUST)

Timestamped persistence artifacts (pitons) serve as authoritative protocol snapshots.

Agents MUST treat pitons as immutable protocol states.

---

### 9230 Version Traceability Requirement (SHOULD)

Protocol evolution SHOULD allow reconstruction of prior protocol states via archived persistence artifacts.

---

## 9300 — Change Classification

### 9310 Non-Behavioral Changes (MAY)

Changes that do not alter protocol behavior MAY include:

- formatting improvements
- clarification wording
- documentation structure improvements

Such changes SHOULD preserve behavioral interpretation.

---

### 9320 Behavioral Changes (MUST)

Changes altering protocol behavior MUST:

- be documented in CHANGELOG
- result in new canonical artifacts
- preserve rollback capability

---

### 9330 Breaking Changes (MUST)

Breaking changes that invalidate prior compliant behavior MUST be explicitly identified.

Agents MUST NOT assume backward compatibility when breaking changes exist.

---

## 9400 — Supersession Governance

### 9410 Supersession Containment Requirement (MUST)

Changes SHOULD supersede the minimal number of protocol elements required.

Wide supersession MUST be justified and documented.

---

### 9420 Supersession Traceability (MUST)

Superseded protocol content MUST remain reconstructable through persistence artifacts.

Supersession MUST NOT destroy historical protocol states.

---

### 9430 Forward Auditability Requirement (SHOULD)

Supersession chains SHOULD allow forward and backward tracing across protocol revisions.

---

## 9500 — Compatibility Expectations

### 9510 Backward Compatibility Preference (SHOULD)

Protocol evolution SHOULD preserve compatibility where feasible.

---

### 9520 Compatibility Declaration Requirement (MUST)

Protocol releases MUST clarify whether compatibility with prior versions is:

- preserved
- partially preserved
- broken

---

### 9530 Compatibility Failure Handling (MUST)

If compatibility cannot be preserved, migration guidance SHOULD be provided when feasible.

---

## 9600 — Change Approval Discipline

### 9610 Canonical Update Requirement (MUST)

Protocol changes MUST be captured in new canonical artifacts before being treated as active protocol behavior.

Agents MUST NOT rely on conversational memory to establish protocol changes.

---

### 9620 Drift Prevention Requirement (MUST)

Protocol updates MUST NOT silently alter previously frozen sections.

Frozen sections remain authoritative until superseded through formal updates.

---

## 9700 — Protocol Evolution Feedback Loop

### 9710 Testing-Driven Change Input (SHOULD)

Testing and compliance results SHOULD inform protocol evolution.

---

### 9720 Controlled Adoption Requirement (MUST)

New protocol behavior MUST NOT be assumed active until canonical artifacts
are updated and published.

---

## 9800 — Artifact Governance Stability Principles

### 9810 Canonical Stability Priority (MUST)

Protocol stability takes precedence over rapid iteration.

---

### 9820 Reconstruction Guarantee (MUST)

Protocol evolution MUST preserve the ability to reconstruct prior canonical states using persistence artifacts.

---

--- End of Section 9000 ---

---

# 10000 — Environmental & Resource Considerations

Section 10000 outlines long-term environmental and resource use concerns associated with artificial intelligence (AI) infrastructure, especially energy and water use in data centers, and defines aspirational goals for sustainable AI development and deployment.

This section does not prescribe immediate operational requirements but identifies future needs and goals that AGBS governance frameworks and allied standards should support.

---

## 10100 — Environmental Impact Awareness

### 10110 Power Demand

AI workloads are executed primarily in data centers, which represent a major and growing share of global electricity consumption. Data center energy use continues to grow as computing demand increases, with AI workloads becoming a significant driver of new power requirements.

Without efficiency improvements, AI-driven infrastructure expansion risks increasing electrical grid stress, carbon emissions, and infrastructure costs worldwide.

---

### 10120 Water Usage

Cooling high-performance computing infrastructure requires substantial volumes of water. Individual data centers may consume millions of gallons of water per day for cooling, and global consumption across facilities reaches tens or hundreds of billions of gallons annually.

AI’s water footprint also includes water used in electricity generation and hardware manufacturing processes, further increasing overall resource demand.

---

## 10200 — Sustainability Goals

### 10210 Sustainable Infrastructure Goal (SHOULD)

Organizations leveraging AI technologies SHOULD advocate for:

- renewable energy integration in data centers
- energy-efficient AI models and architectures
- transparency in power and water consumption metrics

---

### 10220 Water Efficiency Goal (SHOULD)

Data centers SHOULD pursue reductions in fresh water use via:

- closed-loop or recycled cooling systems
- air-cooled or immersion cooling alternatives
- siting infrastructure in water-abundant regions when feasible

---

### 10230 Energy Efficiency Goal (SHOULD)

AI architecture, hardware design, and algorithmic efficiency SHOULD prioritize reductions in:

- training energy per FLOP
- inference energy per query
- overall system power overhead

---

## 10300 — Long-Term Resource Governance Aspirations

### 10310 Transparent Reporting (SHOULD)

AI service providers SHOULD publicly report:

- energy consumption metrics
- water usage metrics
- carbon and broader environmental footprints

---

### 10320 Cross-Sector Collaboration (MAY)

AGBS SHOULD encourage collaboration with sustainability and infrastructure standards organizations to:

- align AI growth with climate and sustainability goals
- integrate energy and water metrics into governance frameworks
- support joint progress toward resource efficiency

---

### 10330 Future Compliance Integration (MAY)

Future revisions of AGBS MAY incorporate environmental efficiency KPIs and formal compliance requirements for:

- sustainable AI workloads
- resource-efficient deployment patterns

---

--- End of Section 10000 ---

---

# 90000 — Appendices & Reference Material

## 90000.1 Purpose and Scope

Section 90000 defines canonical appendices and reference material supporting the Agent Governance & Behavior Standard (AGBS).

This section provides:

- Canonical terminology definitions
- Reference structures supporting protocol interpretation
- Supporting material that aids reconstruction and portability
- Stable anchors for derived convenience artifacts

This section MUST NOT:

- Override normative protocol behavior defined in Sections 1000–10000
- Introduce new behavioral requirements conflicting with frozen sections
- Duplicate protocol rules already defined elsewhere

Appendices exist to clarify, not redefine, protocol behavior.

All appendices are canonical when included in AGBS. Derived or convenience exports may exist externally but do not supersede canonical content.

---

## 90000.2 Appendix Structure Rules

Appendices under Section 90000 follow these principles:

1. Appendices are numbered alphabetically:
   - Appendix A, Appendix B, Appendix C, etc.

2. Appendix lettering remains stable once assigned.

3. Appendices may expand over time without renumbering prior entries.

4. Removal of appendices SHOULD be avoided; instead, appendices SHOULD be marked deprecated if necessary.

5. Appendices MUST remain reconstructable from canonical artifacts.

6. Appendices MUST NOT introduce protocol rules conflicting with normative sections.

7. Alphabetized or filtered exports of appendices MAY exist externally but canonical ordering remains inside AGBS artifacts.

---

## 90000.3 Canonical Appendices List (Initial)

The following appendices are defined initially:

- Appendix A — Terminology & Definitions (canonical glossary)
- Appendix B — Reference Workflows (reserved; optional future addition)
- Appendix C — Protocol Examples (reserved; optional future addition)

Additional appendices MAY be added in future revisions.

---

## 90000.A — Appendix A: Terminology & Definitions

### A.1 Scope

Appendix A defines canonical terminology used throughout AGBS.

Terminology definitions:

- Provide stable interpretation across agents and sessions
- Support deterministic reconstruction
- Prevent protocol drift caused by ambiguous terms

Appendix A is canonical even if external alphabetical glossaries are generated.

---

### A.2 Terminology Governance Rules

Terminology entries:

1. MUST define terms as used within AGBS context.
2. SHOULD avoid redefining well-established technical meanings unless necessary.
3. MUST remain stable once widely referenced.
4. MAY be extended in future revisions.
5. MUST NOT conflict with frozen protocol behavior.

If terminology evolves, entries SHOULD be expanded rather than replaced.

---

### A.3 Canonical Terminology Entries (Initial Set)

The following definitions establish the baseline terminology set. Additional entries will be added incrementally.

---

#### Agent

An AI system or automated participant executing AGBS-compliant collaboration workflows.

Agents operate under protocol constraints rather than free-form conversational behavior.

---

#### Agent Governance & Behavior Standard (AGBS)

The cross-AI protocol defining deterministic collaboration, persistence, workflow control, and interoperability standards across AI systems and sessions. Implemented as a hedge against drift and hallucinations in LLM AI systems. Designed primarily with software development workflows in mind.

---

#### Artifact  
A downloadable file produced as part of a workflow output.

##### Canonical Artifact  
An artifact that has been canonized for verification and provenance tracking. See "Canonical Artifact" for more information.

##### Piton  
A canonical artifact representing a checkpoint used for deterministic recovery. See "Piton" for more information.

##### Chat State-First Piton  
A piton capturing collaboration or session state.

##### Project File Piton  
A piton capturing project file or workspace state.

---

#### Canonical Artifact

A persistence artifact that becomes authoritative for downstream artifacts derived from it once canonized, serving as the immutable source for reconstruction and verification unless explicitly superseded.

Canonical artifacts are immutable snapshots once minted.

A canonical artifact:
- is immutable once minted,
- serves as the authoritative source for reconstruction,
- and becomes the authority for any downstream artifact derived from it unless explicitly superseded.

Authority therefore flows forward along artifact lineage, not sideways across unrelated protocol decisions.

---

#### Canonical Markdown Artifact

A persistence artifact stored as UTF-8 Markdown using deterministic formatting rules, including LF newline normalization and canonical horizontal rule formatting.

Canonical Markdown artifacts are designed to preserve cross-agent diff stability and reconstruction reliability.

---

#### Canonical Source

The authoritative content from which persistence artifacts are derived. All derived artifacts MUST match the canonical source at minting time.

---

#### Canonicity

The property of an artifact being the authoritative and immutable reference version from which downstream artifacts or reconstructions derive authority and provenance.

In AGBS, canonical artifacts serve as verification-backed reference snapshots used to anchor persistence, continuity, and reconstruction workflows.

See Appendix B.4 for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

#### Canonize (verb)

To perform the canonization operation that converts an artifact into a canonical artifact under PAP, producing or associating the required paired verification manifest and treating the artifact as immutable once minted.

Canonization establishes the artifact as authoritative for downstream artifacts derived from it unless explicitly superseded, consistent with Section 3000 §3660 and Section 4000 (PAP).

---

#### Continuity

The property that a system or agent can resume coherent operation across sessions or contexts using persisted state.

Continuity requires not only persistence of data but also correct reconstruction or rehydration such that decisions, constraints, and operational context remain usable and consistent across session boundaries.

See Appendix B.4 for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

#### Drift Resistance

The property that meaning, decisions, constraints, and system state remain stable across reconstructions, summaries, or session transitions, avoiding unintended mutation over time.

AGBS promotes drift resistance through canonical checkpoints, bounded deltas, deterministic reconstruction, and authority rules that prevent cumulative degradation or reinterpretation of system state.

See Appendix B.4 for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

#### Fail Closed

A behavior requirement in which an agent MUST halt or request clarification rather than guess or produce potentially unsafe or invalid output when protocol compliance cannot be guaranteed.

---

#### High-Sensitivity Data

Personal, financial, legal, or otherwise sensitive information excluded from persistence artifacts by default per lifecycle and PAP guardrails.

---

#### Inline Output  
Conversational or interface-rendered outputs that are not downloadable files, including codeboxes.

---

#### Lifecycle

The structured progression of collaboration sessions governed by activation, execution, persistence, and termination rules defined within AGBS.

---

#### Manifest

A verification file paired with persistence artifacts containing hashes, metadata, and structural verification information used to confirm artifact integrity.

---

#### Persistence

The property that system state, artifacts, or knowledge survive beyond the current session or execution context through durable storage mechanisms.

In AGBS, persistence is achieved through persistence artifacts, canonical artifacts, manifests, checkpoints, and other mechanisms ensuring state remains available for future reconstruction or use.

See Appendix B.4 for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

#### Persistence Artifact Protocol (PAP)

The protocol defined in Section 4000 governing creation, validation, labeling, and handling of persistence artifacts.

---

#### Persistence Artifact

A structured output intended for durable storage, reconstruction, or cross-agent transfer, including canonical protocol files, pitons, excerpts, or workflow snapshots.

---

#### Piton

A checkpoint snapshot representing a stable collaboration state from which reconstruction or restoration can occur.

Conceptually derived from the practice of "placing pitons" in rock climbing.

Pitons are immutable snapshots and MUST NOT be retroactively modified.

---

#### Reconstruction / Rehydration

The process of restoring a system or agent to a usable operational condition by loading persisted state and rebuilding required context from authoritative artifacts.

In AGBS, reconstruction or rehydration must be deterministic and based on canonical artifacts and validated persistence data so that resumed operation preserves prior decisions, constraints, and system meaning without introducing drift.

Reconstruction — restore artifact state.
Rehydration — restore usable operational state.

---

#### Session

A bounded collaboration interaction between user and agent governed by lifecycle and persistence rules.

---

#### Share-Candidate Artifact

A persistence artifact explicitly marked as suitable for transfer or sharing according to lifecycle and PAP safeguards.

---

#### SCP-TTP

A group of workflow standards meant to facilitate both standardized auto-commenting and quick targeting of code-blocks for improvement.

---

##### Standardized Commenting Protocol (SCP)

A structured commenting and code annotation protocol defined within AGBS Software Collaboration Protocols (Section 6000).

SCP establishes standardized code block identification, hierarchical comment numbering, and structural markers enabling deterministic navigation, referencing, and modification of source code by agents and collaborators.

SCP enables consistent cross-agent understanding of code structure and is foundational for higher-level targeted modification workflows.

---

##### Targeted Troubleshooting Protocol (TTP)

A structured protocol defined within AGBS Software Collaboration Protocols (Section 6000) that enables deterministic identification and modification of specific locations within artifacts or codebases.

TTP uses structural anchors such as SCP identifiers, hierarchical block paths, and protocol-defined targeting references to enable precise troubleshooting or modification without requiring full artifact rewriting.

---

##### SCP–TTP Relationship

SCP and TTP operate as complementary protocols:

- SCP defines deterministic structure and addressability within artifacts and code.
- TTP uses that structure to enable precise targeting and modification.

Without SCP-style structural anchors, TTP targeting becomes unreliable.

Thus:

SCP provides structural mapping.  
TTP provides targeted intervention using that mapping.

---

#### State

The complete set of information required for a system or agent to operate consistently at a given point in time, including decisions, constraints, context, configuration, and operational data.

In AGBS workflows, state is captured and preserved through persistence artifacts and checkpoints so that future sessions can resume operation without loss of meaning or intent.

---

#### Timezone Offset

The numeric difference between local time and Coordinated Universal Time (UTC), recorded in artifact timestamps to preserve collaborator working context while allowing UTC-based comparison workflows.

---

#### UTC Normalization

The process by which artifact timestamps are converted to Coordinated Universal Time (UTC) for comparison, synchronization, or validation workflows without modifying canonical artifacts.

---

#### UKOS/LUOS/LUKI Data Structure

A proposed and optional suite of data storage frameworks meant to better organize user preferences, categorize and protect sensitive user data, and compliment collaborative AGBS protocols.

---

##### User Knowledge Overlay System (UKOS)

A proposed optional framework for organizing user-specific settings, preferences, and knowledge structures separate from collaboration artifacts governed by AGBS.

UKOS functions as a local or user-controlled overlay supporting consistent agent behavior across sessions while remaining distinct from collaboration-focused protocol artifacts.

UKOS implementations MAY define internal data organization structures such as LUOS and LUKI but remain external to AGBS protocol requirements.

---

##### Local User-Only Settings (LUOS)

A proposed optional structure within UKOS used to store user workflow preferences and configuration settings controlling agent behavior across sessions.

LUOS typically contains low-sensitivity settings that MAY be exported or shared as Share-Candidate artifacts when explicitly labeled, enabling portability of workflow preferences without exposing sensitive personal data.

LUOS remains external to AGBS protocol artifacts and is not required for protocol compliance.

---

##### Local User Knowledge Index (LUKI)

A proposed optional structure within UKOS used to store user-specific knowledge and contextual data supporting consistent agent operation across sessions.

LUKI implementations commonly classify stored information into High-, Medium-, and Low-Sensitivity categories to prevent unintended disclosure of personal or confidential information.

When implemented, operational parameters such as timezone or localization data MAY reside within LUKI to support timestamp generation and UTC normalization workflows.

Data originating from LUKI MUST NOT appear in persistence artifacts unless explicitly authorized and properly labeled as Share-Candidate content.

---

### A.4 Terminology Expansion Policy

Terminology will expand as protocol complexity increases.

Future additions SHOULD:

- Maintain alphabetical ordering where practical
- Preserve compatibility with prior usage
- Avoid breaking existing artifact interpretation

---

### A.5 Glossary Cross-Reference (Non-Normative)

| Term | Primary Governing Section |
|-----|---------------------------|
| Artifact | §5000 |
| Canonical Artifact | §4000 (PAP) |
| Canonize (verb) | §3000 |
| Piton | §4000 |
| Chat State-First Piton | §4000 |
| Project File Piton | §4000 |
| Inline Output | §5000 |
| Persistence Artifact Protocol (PAP) | §4000 |
| Software Collaboration Protocol (SCP) | §6000 |
| Testing & Validation | §7000 |

---

## 90000.B — Appendix B — Artifact Lineage and Authority (Non-Normative)

This appendix provides illustrative diagrams and reference models to aid understanding of artifact lineage, canonization, and authority flow within AGBS.

This appendix is non-normative and does not introduce new behavioral requirements.

---

### B.1 Canonical Artifact Lineage (Illustrative)

The following diagram illustrates how authority flows along artifact lineage through canonization:

working artifact (draft)
        │
        │ canonize
        ▼
canonical artifact (authority anchor)
        │
        │ derive / modify
        ▼
downstream artifact
        │
        │ canonize
        ▼
new canonical artifact (new authority anchor)

---

### B.2 Piton Types in Context (Illustrative)

AGBS distinguishes piton types by the state they checkpoint:

Chat State-First Piton
- Checkpoints collaboration or session state
- Serves as a rehydration anchor
- Often represented as a single node in a state graph

Project File Piton
- Checkpoints project file or workspace state
- Stored alongside project files or in a checkpoint directory
- Serves as a rollback or recovery anchor

---

### B.3 Canonization Scope Clarification (Illustrative)

Canonization:
- establishes immutability,
- enables verification and provenance tracking,
- and establishes authority for downstream derived artifacts.

Canonization does NOT:
- grant global protocol authority,
- override governance rules,
- or imply correctness beyond the artifact’s lineage.

---

### B.4 Relationship Between Persistence, Continuity, Drift Resistance, and Canonicity (Illustrative)

Persistence enables state to survive session boundaries.
Continuity enables coherent operation to resume using persisted state.
Drift resistance ensures meaning and decisions remain stable across transitions.
Canonicity establishes which artifact version is authoritative.

Conceptually:

Persistence → enables → Continuity
Continuity → requires → Drift Resistance
Canonicity → anchors → Persistence and Continuity

These properties together allow deterministic, reliable multi-session operation.

#### Illustrative Differentiation Examples

Example A — Persistence without Continuity
State is saved but cannot be reconstructed coherently.
Result: Persistent but not continuous.

Example B — Continuity without Canonicity
Multiple versions exist and different agents resume from different sources.
Result: Locally continuous but globally ambiguous authority.

Example C — Canonicity without Drift Resistance
An authoritative artifact exists, but reconstructions gradually change meaning.
Result: Canonical but not drift-resistant.

Example D — Desired AGBS Outcome
Canonical checkpoints combined with deterministic reconstruction.
Result: Persistent, continuous, drift-resistant, and canonical operation.

---

## 90000.4 Future Appendix Expansion

Future appendices MAY include:

- Reference workflow templates
- Protocol application examples
- Validation and audit references
- Tooling reference guidance
- Implementation guidance for agents

Such additions MUST preserve compatibility with frozen sections.

---

## 90000.5 Section Stability Rule

Section 90000:

- Supports protocol interpretation
- Must not redefine protocol behavior
- Must remain reconstructable
- Must maintain numbering stability

Changes to appendices SHOULD expand rather than rewrite definitions whenever possible.

---

END OF SECTION 90000