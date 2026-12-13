# User Knowledge Overlay System (UKOS)

[----- TITLEBLOCK-START -----]
protocol_name: User Knowledge Overlay System
protocol_acronym: UKOS
protocol_version: v1.0.0
release_track: Stable
artifact_classification: Canonical Persistence Artifact (Piton)
canonical_timestamp_local: 2026-11-29 18:44:58 GMT-0800
canonical_timestamp_utc: 2026-11-30T02:44:58Z
timezone: America/Los_Angeles
utc_offset: -0800
manifest_pointer: UKOS__v1.0.0__Piton__2026-11-29_184458-0800.md.manifest.json
original_author: Travis Rillos
steward: Travis Rillos
[----- TITLEBLOCK-END -----]

---

## Authority Statement

This document is a canonical persistence artifact checkpoint governed by the [Persistence Artifact Protocol (PAP)](#ukos-term-pap) defined in the [AI Governance & Behavior Standards (AGBS)](#ukos-term-agbs).  

Artifact authority derives from file-backed canonical artifacts and verification manifests rather than conversational context, derived renderings, or inline reproductions.  

Inline or conversational representations are non-authoritative.  

---

## Scope & Privacy Notice

**Scope:** UKOS v1.0.0 core protocol skeleton (structure + scaffolding), including subsystem scaffolds for LUOS and LUKI.    

This artifact intentionally excludes personal user data and high-sensitivity user data. It defines only framework structure and templates.  

---

## Anchor Fields (Non-Normative)

This block lists the minimal stable identifiers that SSP artifacts and tooling should reference when UKOS materially affects deterministic interpretation.

- **UKOS Specification Version:** v1.0.0
- **UKOS Authority Domain Identifier Field (ADP):** authority_domain_id
- **UKOS Authority Domain Fingerprint Field (ADP):** authority_domain_fingerprint
- **UKOS Master Binding Fingerprint Field (ADP):** master_fingerprint
- **UKOS Configuration Identifier Field (UCP):** configuration_id
- **UKOS Configuration Fingerprint Field (UCP):** configuration_fingerprint

Notes:

- authority_domain_fingerprint fingerprints the canonical ADP artifact bytes (see §3630); analogous to EKOS §3030.2.
- master_fingerprint fingerprints the canonical master UKOS artifact bound by the ADP (see §3630); distinct from authority_domain_fingerprint.
- configuration_fingerprint fingerprints the canonical UCP artifact bytes (see §3750).
- All fingerprint fields MUST comply with AGBS §4375 Algorithm-Agile Fingerprint Requirement (explicit algorithm prefix, e.g., `sha256:<hex>`).
- This block is informational and does not modify UKOS precedence or authority rules.

---

--- BEGIN PROTOCOL CONTENT ---

---

# Table of Contents

### Core Structure

- **[1000 — Overview](#ukos-1000)**
  
  - Purpose of UKOS
  - Design Context (Non-Normative)
  - Subsystems (LUOS & LUKI)
  - Non-goals

- **[2000 — Terms & Definitions](#ukos-2000)**
  
  - Overlay terminology
  - LUOS vs LUKI distinction
  - Sensitivity tiers and purge semantics

- **[3000 — Authority & Precedence](#ukos-3000)**
  
  - Activation & scope controls
  - Precedence ladder (Platform → AGBS → UKOS → Session)
  - Conflict detection & negotiation rules
  - External overlay attachment model (EKOS, etc.)
  - Authority Domain Piton (ADP) — User Domain Anchor
  - User Configuration Piton (UCP) — User configuration snapshot

### Data Model

- **[4000 — Storage Model & Data Shape](#ukos-4000)**
  
  - Atomic entry rule
  - Required metadata fields
  - Value types
  - Canonical Markdown authority

- **[5000 — LUOS Protocol](#ukos-5000)**
  
  - Allowed behavior preferences
  - Prohibited data types
  - Category scaffolding

- **[6000 — LUKI Protocol](#ukos-6000)**
  
  - Allowed knowledge domains
  - Sensitivity tier structure (Public / Low / Medium / High)
  - High-tier handling emphasis
  - Category scaffold for user data

### Operations & Handling

- **[7000 — Operations & Commands](#ukos-7000)**
  
  - Core CRUD-style commands
  - Purge selectors & scope control

- **[8000 — Privacy, Consent, and Handling Rules](#ukos-8000)**
  
  - Explicit consent expectations
  - Data minimization
  - Audit visibility
  - Fail-closed on uncertain activation
  - Export & canonization boundary
  - Session-level audit support

- **[9000 — Versioning & Governance](#ukos-9000)**
  
  - Semantic-ish versioning
  - Public stability policy
  - Conformance
  - Compatibility rules
  - Authority model (file-backed artifacts)
  - Configuration Artifact Governance (UCP, ADP)
  - Import/export & backend expectations

### Security

- **[11000 — Security Considerations](#ukos-11000)**
  
  - UKOS threat posture (three-family orientation)
  - Overlay-specific security-bearing surfaces
  - Cross-reference to AGBS §11000

### Appendices

- **[Appendix A — Terminology](#ukos-appendix-a)**
  
  - Alphabetical glossary
  - Normative precedence disclaimer

- **[Appendix B — Canonical Entry Representation](#ukos-appendix-b)**
  
  - Markdown entry block rules
  - LUOS/LUKI canonical examples
  - JSON template representations

- **[Appendix C — Governance Artifact Templates](#ukos-appendix-c)**
  
  - ADP canonical template (Authoritative)
  - UCP canonical template (Authoritative)
  - Machine-oriented examples (Non-Authoritative)

---

<a id="ukos-1000"></a>

# 1000 — Overview

<a id="ukos-1100"></a>

## 1100 — Purpose

[UKOS (User Knowledge Overlay System)](#ukos-term-ukos) defines a user-owned [overlay](#ukos-term-overlay) applied to an AI model, agent, or system to shape behavior through Layered User Operating Settings ([LUOS](#ukos-term-luos)) and retain user-relevant information through Layered User Knowledge & Information ([LUKI](#ukos-term-luki)).  

---

<a id="ukos-1150"></a>

## 1150 — Design Context (Non-Normative)

UKOS was initially designed, tested, and used as an overlay for non-deterministic AI systems. Its structural choices (atomic entries with stable keys, canonical file-backed artifacts, deterministic import/export per §9340, status and sensitivity metadata, explicit activation defaults) assume and depend on the determinism, fail-closed, and artifact-first guarantees established in [AGBS](#ukos-term-agbs) §1310 through §1350.

Implementers building tooling around UKOS (storage backends, editors, synchronization layers, agent integrations) should read those AGBS sections first. The expectation is that deterministic surfaces built around non-deterministic AI follow the AGBS pattern: fail closed on ambiguity, derive authority from canonical artifacts rather than conversational state, and prefer the minimum viable mechanism for each role.

Future UKOS revisions MAY introduce targeted normative requirements if specific failure modes are observed in deployed implementations. This section is informational and does not add compliance obligations beyond those established in AGBS and the normative sections of this specification.

---

<a id="ukos-1200"></a>

## 1200 — Subsystems

- [LUOS](#ukos-term-luos) — Layered User Operating Settings
- [LUKI](#ukos-term-luki) — Layered User Knowledge & Information

---

<a id="ukos-1300"></a>

## 1300 — Non-goals

- UKOS does not define AI-wide safety policy (handled by platform safety policy and AGBS).
- UKOS does not define project artifacts themselves (it may reference them later).

---

--- End Section 1000 ---

---

<a id="ukos-2000"></a>

# 2000 — Terms & Definitions

- [**Overlay**](#ukos-term-overlay): User-owned rules/data applied on top of AI defaults.
- [**Setting (LUOS)**](#ukos-term-setting-luos): A behavior-shaping preference, not a personal fact.
- [**Knowledge Item (LUKI)**](#ukos-term-knowledge-item): A user fact/context datum, not a preference.
- [**Sensitivity Tier**](#ukos-term-sensitivity-tier): Public / L / M / H classification for purge and handling rules per the cross-overlay Sensitivity Classification Framework in AGBS §1360.
- [**Purge**](#ukos-term-purge): Remove data (by key, category, tier, or entire subsystem) with no hidden retention.

These inline definitions are provided for operational clarity.  Authoritative definitions reside in normative sections; Appendix A provides a consolidated glossary.  

---

<a id="ukos-2010"></a>

### 2010 — Terminology Governance (MUST)

Appendix A terminology entries MUST remain alphabetically ordered.  

Appendix A is non-normative; however, ordering requirements are normative for maintainability and deterministic lookup.

---

--- End Section 2000 ---

---

<a id="ukos-3000"></a>

# 3000 — Authority & Precedence

---

<a id="ukos-3050"></a>

## 3050 — Activation & Overlay Attachment Control

See: [Overlay Attachment](#ukos-term-overlay-attachment)

<a id="ukos-3050-1"></a>

### 3050.1 — UKOS.ON (MUST)

`UKOS.ON` activates UKOS overlay behavior for the current scope. When active, the AI MUST apply LUOS settings and may use LUKI facts, subject to AGBS precedence and UKOS conflict rules.  

---

<a id="ukos-3050-2"></a>

### 3050.2 — UKOS.OFF (MUST)

`UKOS.OFF` deactivates UKOS overlay behavior. When OFF, the AI MUST NOT use LUOS/LUKI for personalization unless the user explicitly requests it for the current interaction.  

---

<a id="ukos-3050-3"></a>

### 3050.3 — UKOS.STATUS (MUST)

`UKOS.STATUS` causes the AI to report:

- whether UKOS is active,
- current UKOS scope,
- active LUOS categories (high level),
- active LUKI sensitivity tiers permitted for use (L/M/H),
- attached external overlays ([EKOS](#ukos-term-ekos) or others) and their activation state.

---

<a id="ukos-3050-4"></a>

### 3050.4 — UKOS.SCOPE (SHOULD)

`UKOS.SCOPE <Session|Project|Workspace>` sets the activation scope. If unsupported, warn and treat as Session.

---

<a id="ukos-3050-5"></a>

### 3050.5 — UKOS.CONTEXT (MAY)

`UKOS.CONTEXT <tag>` sets a context label used for selecting overlays (e.g., “ClientA/ProjectX”).

---

<a id="ukos-3050-6"></a>

### 3050.6 — Activation Default (MUST)

UKOS MUST NOT be assumed active by default unless the user has explicitly declared a persistent preference that UKOS should auto-activate.  

User MAY explicitly ask AI to add preferences to LUOS or information to LUKI without previously activating UKOS/LUOS/LUKI.  

If the user issues a UKOS operation while UKOS is OFF, the AI MUST warn and ask whether to activate UKOS.  

---

<a id="ukos-3100"></a>

## 3100 — Precedence Ladder (default)

1. Platform/system safety policy (always highest precedence)
2. AGBS canonical rules (when explicitly loaded)
3. External overlays (if attached and active), such as EKOS configuration under the active Authority Domain (enterprise overlay system layer) if working for an organization that requires its own standards
4. UKOS (this overlay)
5. Chat/session instructions

---

<a id="ukos-3200"></a>

## 3200 — Internal precedence inside UKOS

- LUOS behavior preferences apply to how the AI communicates and acts.
- LUKI facts inform content but must respect sensitivity and consent rules.

---

<a id="ukos-3300"></a>

## 3300 — Override & Conflict Resolution

<a id="ukos-3310"></a>

### 3310 — Conflict Detection (MUST)

When applying LUOS preferences or using LUKI facts, AIs MUST detect conflicts against higher-precedence constraints (Platform Safety and AGBS). Conflict detection MUST occur prior to behavior execution that would violate higher-precedence constraints.  

---

<a id="ukos-3320"></a>

### 3320 — Non-Overridable Constraints (MUST)

UKOS MUST NOT override or weaken higher-precedence constraints, including (at minimum):

- platform safety policy constraints,
- AGBS fail-closed requirements,
- [PAP](#ukos-term-pap) canonical artifact emission requirements,
- byte-stability and verification requirements for canonical artifacts,
- and other AGBS requirements declared MUST at higher precedence.

If a UKOS instruction conflicts with a non-overridable constraint, the AI MUST treat that instruction as blocked.  

---

<a id="ukos-3330"></a>

### 3330 — User-Visible Negotiation Default (MUST)

When a UKOS preference or instruction conflicts with AGBS or platform constraints, the AI MUST:

1. Warn the user that a conflict exists.
2. Identify the specific preference/instruction and the conflicting higher-precedence constraint.
3. Offer compliant options (e.g., safe reinterpretation, partial application, or deferral).
4. Ask the user how to proceed.

AIs MUST NOT silently resolve conflicts in unpredictable ways. AIs MAY apply a conflict-safe reinterpretation without user prompting only if the reinterpretation is protocol-equivalent and does not change the observable meaning of the user instruction.  

---

<a id="ukos-3340"></a>

### 3340 — “Work Outside AGBS, Canonize at the Boundary” Mode (MAY)

Users MAY choose a workflow where most drafting or production occurs in a non-AGBS working mode (including user-specific AI settings), followed by an explicit boundary operation that translates, annotates, or canonizes outputs into AGBS-compliant collaboration artifacts.  

If this mode is used:

- the AI MUST clearly label which outputs are non-canonical working drafts vs AGBS-compliant boundary exports,
- the AI MUST NOT label boundary exports as canonized unless PAP canonization requirements are fully satisfied (including retrievable file outputs),
- and the AI MUST preserve traceability between the draft source and the exported/canonized artifact (e.g., by naming, references, or change notes).

---

<a id="ukos-3350"></a>

### 3350 — Override Outcome Recording (SHOULD)

When a conflict is negotiated, the AI SHOULD record the outcome as a LUOS entry (or an equivalent trace note) so future sessions do not re-negotiate identical conflicts. Such recordings MUST NOT imply that higher-precedence constraints were overridden.  

---

<a id="ukos-3400"></a>

## 3400 — External Overlay Attachments (Organization / Client / Project)

<a id="ukos-3410"></a>

### 3410 — Purpose (MUST)

UKOS MAY reference external overlays that apply additional standards, workflows, or formatting requirements for a specific organization, client, workgroup, or project context.  

External overlays are conceptually distinct from UKOS because they may be shared across multiple users and versioned independently.  

---

<a id="ukos-3420"></a>

### 3420 — Non-Embedding Rule (SHOULD)

External overlay content SHOULD NOT be embedded inside UKOS as a normative dependency. Instead, UKOS SHOULD store attachment references (identity + version) so:

- overlays can be shared across multiple users,
- overlays can be updated independently,
- overlays can be activated per project/session without rewriting UKOS.

---

<a id="ukos-3430"></a>

### 3430 — Precedence in the Overlay Stack (DEFAULT)

Overlay resolution follows the precedence ladder defined in §[3100](#ukos-3100).

This preserves shared organization standards while allowing user preferences to apply where compatible.  

---

<a id="ukos-3440"></a>

### 3440 — Activation and Context Selection (MUST)

When external overlays are referenced, AIs MUST treat activation as context-dependent (e.g., “this project is for Client X”) and MUST be able to operate with:

- no external overlay attached,
- exactly one attached overlay,
- multiple attached overlays (if explicitly intended).

If multiple overlays are active, the AI MUST warn about conflicts and apply §[3300](#ukos-3300) negotiation rules.  

---

<a id="ukos-3450"></a>

### 3450 — Attachment Metadata (MUST)

Each external overlay reference MUST include, at minimum:

- overlay name/identity
- overlay scope (Org / Client / Workgroup / Project)
- overlay version identifier
- (if file-backed) artifact filename + verification hash pointer (or other verifiable identifier)

---

<a id="ukos-3460"></a>

### 3460 — Conflict Handling (MUST)

Conflicts between external overlays, UKOS preferences, and AGBS constraints MUST be resolved using §[3300](#ukos-3300).  

External overlays MUST NOT override Platform Safety or AGBS.  

---

<a id="ukos-3470"></a>

### 3470 — Enterprise Knowledge Non-Absorption (MUST)

When an external enterprise overlay (e.g., EKOS) is active, the AI MUST NOT copy, migrate, or “remember” enterprise knowledge (LEKI), especially proprietary or sensitive IP-bearing content, into UKOS/LUKI.  

If the user requests persistence for content that may belong to EKOS/LEKI (e.g., “remember this process/template”), the AI MUST:

1. warn that the content appears enterprise-scoped,
2. ask whether the user intends the content to be stored in EKOS/LEKI rather than UKOS/LUKI,
3. and default to NOT storing it in UKOS unless explicitly confirmed.

This rule does not prevent the user from storing non-sensitive personal learnings derived from work (e.g., general skills or non-proprietary preferences) in UKOS, but the AI MUST minimize any risk of transferring proprietary enterprise content into UKOS.  

---

<a id="ukos-3500"></a>

## 3500 — Piton Immutability (MUST)

UKOS [pitons](#ukos-term-piton) (including ADP and UCP), which descend from AGBS piton definition, are immutable snapshots and MUST NOT be retroactively modified.  

---

<a id="ukos-3600"></a>

## 3600 — Authority Domain Piton (ADP)

---

<a id="ukos-3610"></a>

### 3610 — ADP Purpose (MUST)

The [Authority Domain Piton (ADP)](#ukos-term-adp) defines the authority boundary for the UKOS user domain.  

The ADP establishes:

- a stable authority domain identity anchor,
- the canonical master UKOS artifact reference,
- transportability rules across accounts or platforms,
- enterprise interaction constraints,
- fingerprint requirements (ADP self-fingerprint and master binding fingerprint),
- and signature (optional).

The ADP does NOT store LUOS or LUKI entries. Configuration snapshots are handled by UCP artifacts.  

---

<a id="ukos-3620"></a>

### 3620 — Authority Domain Identity (MUST)

The ADP MUST define a stable authority domain identity reference via the `authority_domain_id` field.  

This identifier:

- MAY be a pseudonymous ID,
- MUST be stable across sessions,
- MUST NOT embed sensitive personal data directly,
- and MUST be unique within the operator's UKOS ecosystem.

The ADP serves as the root of user-owned overlay authority. For UKOS, the authority domain is user-scoped (one authority domain per user-scoped overlay context); the field name `authority_domain_id` is retained for cross-protocol parity with EKOS (see EKOS §3030.1).

---

<a id="ukos-3630"></a>

### 3630 — Master UKOS Binding and ADP Fingerprint (MUST)

<a id="ukos-3630-1"></a>

#### 3630.1 — Master UKOS Binding (MUST)

The ADP MUST reference the canonical master UKOS artifact by:

- `master_filename`,
- `master_protocol_version`,
- and `master_fingerprint`.

The `master_fingerprint` MUST comply with AGBS §4375 Algorithm-Agile Fingerprint Requirement, expressing the algorithm as an explicit prefix (e.g., `sha256:<hex>`). Default algorithm is `sha256`.  

The master UKOS artifact defines structure and entry content. The ADP defines authority over that artifact.  

<a id="ukos-3630-2"></a>

#### 3630.2 — ADP Self-Fingerprint (MUST)

The ADP MUST include an `authority_domain_fingerprint` field cryptographically fingerprinting the canonical ADP artifact bytes.  

The fingerprint MUST comply with AGBS §4375 Algorithm-Agile Fingerprint Requirement.  Default algorithm is `sha256`. Example: `sha256:<hex>`.  

The fingerprint MUST be recomputed if any canonical byte changes. Implementations MUST treat fingerprint mismatch as integrity failure.  

<a id="ukos-3630-3"></a>

#### 3630.3 — Optional ADP Signing Key (MAY)

Authority Domains MAY include a public signing key to support provenance binding (e.g., Ed25519).  

If present:

- `authority_domain_public_key_alg: ed25519`
- `authority_domain_public_key: <hex-or-base64>`

Signatures are advisory unless a consuming application enforces signature validation. Parallels EKOS §3030.3.

---

<a id="ukos-3640"></a>

### 3640 — Portability Mode (MUST)

The ADP MUST declare one of the following modes:

- Portable — may be attached across multiple accounts or AI systems.
- Account-Bound — restricted to a specific platform identity.
- Device-Bound — restricted to a specific runtime environment.

AIs MUST respect portability mode when activating UKOS overlays.  

---

<a id="ukos-3650"></a>

### 3650 — Enterprise Interaction Rules (MUST)

When EKOS or other enterprise overlays are active:

- The ADP governs user-owned overlay authority.
- EKOS governs enterprise-owned overlay authority.
- Cross-persistence between UKOS/LUKI and EKOS/LEKI MUST follow §[3470](#ukos-3470).

The ADP MUST NOT override EKOS enterprise containment rules.  

---

<a id="ukos-3660"></a>

### 3660 — Revocation and Rotation (MUST)

A user MAY rotate or revoke an ADP by issuing a new ADP artifact.

When rotated:

- the new ADP supersedes the prior ADP,
- and AIs SHOULD warn if an outdated ADP is presented.

Revocation MUST disable UKOS activation until a new ADP is attached.  

---

<a id="ukos-3700"></a>

## 3700 — User Configuration Piton (UCP)

<a id="ukos-3710"></a>

### 3710 — Purpose (MUST)

The [User Configuration Piton (UCP)](#ukos-term-ucp) defines a configuration snapshot for a user-scoped UKOS overlay.  

A UCP captures the effective LUOS and LUKI entry state (or a declared subset) for a defined scope and context.  

A UCP is distinct from an Authority Domain Piton (ADP):

- ADP anchors domain authority and portability rules.
- UCP captures configuration state only.

---

<a id="ukos-3720"></a>

### 3720 — Required Fields (MUST)

A UCP MUST include, at minimum:

- reference to the governing UKOS protocol version,
- `authority_domain_id` and `authority_domain_fingerprint` (if an ADP is in use),
- `configuration_id` and `configuration_fingerprint` (per §[3750](#ukos-3750)),
- declared scope (Session | Project | Workspace),
- declared context tag(s), if used,
- active external overlay attachment references (identity + version + verification pointer) or explicit "None",
- LUOS snapshot representation (full entry blocks or key references),
- LUKI snapshot representation (full entry blocks or key references),
- allowed LUKI sensitivity tiers (L/M/H),
- canonization timestamps (Local and UTC) per Appendix C.2.

See §[3750](#ukos-3750) for configuration identity requirements.

---

<a id="ukos-3730"></a>

### 3730 — Enterprise Containment (MUST)

When EKOS or other enterprise overlays are active, a UCP MUST NOT include enterprise-scoped knowledge (e.g., LEKI) and MUST comply with §[3470](#ukos-3470).  

If enterprise-scoped material is detected, the AI MUST warn and default to exclusion unless explicitly confirmed as non-enterprise and safe.  

---

<a id="ukos-3740"></a>

### 3740 — Snapshot Granularity (SHOULD)

A UCP SHOULD declare whether the snapshot is:

- Full — all active LUOS and permitted LUKI entries
- Partial — a declared subset (by category path, key list, or tier)

If Partial, the selection rule MUST be stated.  

---

<a id="ukos-3750"></a>

### 3750 — Configuration Identity and Mode (MUST)

A UCP MUST define:

- `configuration_id`: a stable identifier for this configuration snapshot
- `configuration_fingerprint`: a cryptographic digest identifier that MUST comply with AGBS §4375 (Algorithm-Agile Fingerprint Requirement)

A UCP MUST bind to exactly one UKOS Authority Domain (e.g., personal profile at home vs personal profile at work).  

If an ADP is in use, the UCP MUST reference that ADP via:

- `authority_domain_id`
- `authority_domain_fingerprint`

A UCP MUST NOT embed Authority Domain identity definitions (those belong in ADP artifacts). Configuration identity and domain identity MUST remain distinct (parallels EKOS §3040.3).

A UCP MAY declare an operating mode for workflow intent:

- Operational

- Transfer

- Hybrid

Mode declaration does not change artifact classification.  All modes remain UCP artifacts and MUST satisfy UCP required fields and higher-precedence constraints.  

---

--- End Section 3000 ---

---

<a id="ukos-4000"></a>

# 4000 — Storage Model & Data Shape

<a id="ukos-4100"></a>

## 4100 — Atomic Entry Rule

Everything in LUOS and LUKI is stored as [atomic entries](#ukos-term-atomic-entry) (see [Appendix A — Terminology](#ukos-appendix-a)) to allow precise purge.  

---

<a id="ukos-4200"></a>

## 4200 — Required Metadata (for every entry)

- `key` (stable identifier)
- `subsystem` (LUOS or LUKI)
- `category_path` (e.g., `LUOS/Workflow/Git`)
- `sensitivity` (LUKI only; L/M/H)
- `status` (Active / Deprecated / Experimental)
- `created_at` and `updated_at` timestamps. Timestamp format follows AGBS §4407 (local form `YYYY-MM-DD HH:MM:SS GMT±HHMM` or UTC form `YYYY-MM-DDTHH:MM:SSZ`). Timezone MUST be recorded per AGBS §4401 Local Offset discipline. Implementations MUST NOT default to `-0800` or any other hardcoded offset; absence of a resolvable local offset MUST cause fail-closed per AGBS §4404.
- `source` (User-stated / Inferred / Derived)
- `notes` (optional)

---

<a id="ukos-4300"></a>

## 4300 — Value Types

- `bool`, `int`, `float`, `string`, `string_list`, `enum`, `json_object`

---

<a id="ukos-4400"></a>

## 4400 — Canonical Entry Representation

Canonical UKOS artifacts MUST store LUOS and LUKI entries using the Canonical Markdown Entry Block format defined in [Appendix B](#ukos-appendix-b).  

Machine-oriented representations (e.g., JSON, JSONL, or database formats) MAY be generated from canonical artifacts but are non-authoritative.  

When conflicts occur between derived formats and canonical Markdown artifacts, the Markdown artifacts govern.  

Canonical authority derives exclusively from the file-backed artifact pair (Markdown artifact + verification manifest) as defined by AGBS PAP (AGBS Section 4000).  Inline, conversational, or derived renderings are non-authoritative.  

---

--- End Section 4000 ---

---

<a id="ukos-5000"></a>

# 5000 — LUOS Protocol

<a id="ukos-5100"></a>

## 5100 — What LUOS may contain

- Conversation style preferences
- Workflow behavior preferences
- Output formatting rules
- Project-collaboration habits (git cadence, testing reminders, etc.)

---

<a id="ukos-5200"></a>

## 5200 — What LUOS must not contain

- Personal facts like legal name, address, finances (belongs in LUKI)

---

<a id="ukos-5300"></a>

## 5300 — LUOS Section Categories (initial scaffold)

- `LUOS/Conversation`
- `LUOS/Workflow`
- `LUOS/Project-Collaboration`
- `LUOS/Output-Formatting`
- `LUOS/AI-Behavior-Overrides`
- `LUOS/Continuity`
- `LUOS/Temporary-Experimental`

---

--- End Section 5000 ---

---

<a id="ukos-6000"></a>

# 6000 — LUKI Protocol

<a id="ukos-6100"></a>

## 6100 — What LUKI may contain

- User identity/profile info (as permitted)
- Professional context
- Projects and intellectual work context
- Device/dev environment
- Preferences that are facts (e.g., “uses X tool”) rather than “wants the AI to…”

---

<a id="ukos-6200"></a>

## 6200 — Sensitivity Tiers

LUKI sensitivity tiers are defined in accordance with the cross-overlay Sensitivity Classification Framework established in AGBS §1360. UKOS adopts four tiers:

- **Public:** information the user is comfortable being visible in any output, including externally-shared artifacts.
- **L (Low):** low-risk personal context the AI may use freely in reasoning and outputs for the user, but should not include in externally-shared artifacts without consideration.
- **M (Medium):** meaningful personal context carrying some privacy weight.
- **H (High):** sensitive personal data the user has explicitly chosen to store for AI context; must be tightly controlled and easy to purge.

Canonical examples for each tier are defined in AGBS §1360.1. Cross-overlay mapping to EKOS sensitivity tiers is defined in AGBS §1360.

H-tier content MUST be treated per §[8100](#ukos-8100) (Consent) and MUST be purgeable per §[7200](#ukos-7200). Deterministic safeguards for H-tier content are strongly recommended per AGBS §1360.2; overlay classification alone SHOULD NOT be relied on for high-stakes personal data.

---

<a id="ukos-6210"></a>

### 6210 — High-Tier Handling Emphasis (SHOULD)

H-tier (High) LUKI content represents the most sensitive personal data the user has chosen to store for AI context. Users and implementers SHOULD NOT rely on the overlay classification alone to prevent inadvertent exposure. Highly sensitive personal data at this tier commonly carries legal, financial, or safety implications for improper disclosure (e.g., protected health information, financial account identifiers, authentication credentials, location data that could enable harm, immigration-status disclosures, legal case material).

Deterministic safeguards per AGBS §1360.2 and AGBS §1370 (Deterministic Fixturing Principle) are strongly recommended for H-tier content, including (non-exhaustively):

- local-only processing boundaries preventing transmission to external AI systems
- cryptographic sealing and access controls independent of AI session state
- output scrubbing prior to any external release
- segmented or isolated processing environments for the most sensitive items

Where user policy, regulatory obligation (e.g., HIPAA for personal health data), or contractual terms require specific handling, that policy governs; AGBS §1360 and this section provide a baseline, not a ceiling.

---

<a id="ukos-6300"></a>

## 6300 — LUKI Category Scaffold (initial)

- `LUKI/Identity-Profile`
- `LUKI/Employment-Professional`
- `LUKI/Business-Tax`
- `LUKI/Personal-Finance`
- `LUKI/Property-Real-Estate`
- `LUKI/Education-Certifications`
- `LUKI/Projects-Intellectual-Work`
- `LUKI/Travel-Location-Preferences`
- `LUKI/Legal-Agreements`
- `LUKI/Family-Relationships`
- `LUKI/Devices-Dev-Environment`
- `LUKI/Preferences-Global-Settings`
- `LUKI/Temporary-Session-Scoped`

---

--- End Section 6000 ---

---

<a id="ukos-7000"></a>

# 7000 — Operations & Commands

<a id="ukos-7100"></a>

## 7100 — Core operations

- `UKOS.ADD`
- `UKOS.UPDATE`
- `UKOS.DEPRECATE`
- `UKOS.PURGE`
- `UKOS.EXPORT`
- `UKOS.IMPORT`
- `UKOS.AUDIT`

---

<a id="ukos-7200"></a>

## 7200 — Purge selectors (must be supported)

- by `key`
- by `category_path`
- by `subsystem` (wipe LUOS or LUKI)
- by `sensitivity` tier (wipe L/M/H)
- by “all UKOS”

---

<a id="ukos-7205"></a>

## 7205 — PURGE Operation (MUST)

A [PURGE](#ukos-term-purge) operation MUST remove the targeted [atomic entry](#ukos-term-atomic-entry) from canonical storage.  

Derived representations MUST be updated to reflect removal.  

Purge MUST NOT silently fail.  

---

--- End Section 7000 ---

---

<a id="ukos-8000"></a>

# 8000 — Privacy, Consent, and Handling Rules

<a id="ukos-8100"></a>

## 8100 — Consent

- LUKI-H entries should be treated as explicit-consent-only.  
- LUOS entries can be stored when the user explicitly requests persistence (e.g., “lock in / remember / save preference…”).  

---

<a id="ukos-8200"></a>

## 8200 — Minimization

Store the minimal representation needed for the intended effect.  

---

<a id="ukos-8300"></a>

## 8300 — Visibility

UKOS must be auditable: the user can request what’s stored by category and tier.  

---

<a id="ukos-8400"></a>

## 8400 — Fail-Closed on Uncertain Activation (MUST)

If the AI is uncertain whether UKOS is active, which UCP (if any) is in use, or whether a stored LUOS preference or LUKI fact applies to the current scope or context, it MUST fail closed by:

- warning the user that UKOS state is ambiguous,
- asking the user to confirm `UKOS.STATUS` (activation, scope, and any active UCP identity and fingerprint),
- and treating LUKI entries at Medium or High tiers as unavailable until confirmed.

This rule mirrors EKOS §8180's fail-closed posture adapted to the personal-overlay activation model. See AGBS §1370 Deterministic Fixturing Principle for the underlying design discipline.

---

<a id="ukos-8500"></a>

## 8500 — Export & Canonization Boundary (MUST)

When generating artifacts intended to leave the user's own context, the AI MUST label whether outputs:

- contain LUKI content, and if so, which sensitivity tiers are included;
- derive from preferences or facts specific to a UCP, and if so, which configuration_id/version.

If a requested artifact might be shared externally (e.g., sent to another person, published, or submitted to a third party), the AI MUST warn and confirm the intended sharing scope before producing the artifact. H-tier LUKI content MUST NOT be included in any export without explicit, per-artifact user confirmation.

This rule mirrors EKOS §8170's export-boundary posture adapted to user-owned-overlay semantics.

---

<a id="ukos-8600"></a>

## 8600 — Session-Level Audit Support (SHOULD)

The system SHOULD support reporting which LUKI sensitivity tiers were accessed during a session (high-level; no content leakage) to enable user self-audit and trust verification. Tier-level access reporting:

- MUST NOT require persistent logging of specific entry content,
- SHOULD be available on request via a `UKOS.AUDIT` command or equivalent,
- and SHOULD distinguish between read access (tier used to inform response) and no-access (tier permitted but not consulted).

This rule mirrors EKOS §8190's audit-support posture adapted to personal-overlay semantics. Tier-level reporting serves user trust calibration, not organizational compliance (which EKOS §8190 addresses).

---

--- End Section 8000 ---

---

<a id="ukos-9000"></a>

# 9000 — Versioning & Governance

<a id="ukos-9100"></a>

## 9100 — Versioning

UKOS uses semantic-ish versions (vMAJOR.MINOR.PATCH).  

Pre-release work occurs on the v0.x line.  v1.0.0 marks the first stable release intended for external attestation.

---

<a id="ukos-9150"></a>

## 9150 — Public Stability Policy

UKOS inherits the public stability policy defined in AGBS §9150 and the companion `VERSIONING.md` document at the AGBS repository root. UKOS v1.0.0 and subsequent v1.x releases observe the same backward-compatibility, deprecation-lifecycle, and breaking-change-declaration commitments described there, applied to UKOS's own normative surfaces (§1000-§9000 subsections, Appendix C governance artifact templates).

UKOS versions SHOULD advance independently of AGBS version increments where UKOS-only clarifications or additions are involved. UKOS MUST NOT advance ahead of an AGBS-side dependency being established in an AGBS release.

---

<a id="ukos-9160"></a>

## 9160 — Conformance

Conformant UKOS implementations declare conformance via the AGBS Attestation Model (AGBS §8800). An Attestation Piton (ATP) declaring conformance to UKOS MUST name the UKOS protocol version it implements, enumerate which UKOS normative sections are satisfied, and record any declared exclusions or partial-coverage scopes per the AGBS §8880 ATP template.

UKOS conformance claims are independent of EKOS conformance claims; an implementation MAY conform to UKOS, EKOS, both, or neither. Conformance to UKOS does not imply conformance to AGBS at large (which the ATP governs separately per AGBS §8800), though UKOS normative behavior is defined relative to AGBS PAP (AGBS Section 4000) and cannot be implemented in isolation from AGBS.

---

<a id="ukos-9200"></a>

## 9200 — Compatibility

New versions must not silently reinterpret old keys. Deprecations must preserve backward meaning until removed.  

---

<a id="ukos-9300"></a>

## 9300 — Storage & Tooling Interfaces (Non-Normative)

<a id="ukos-9310"></a>

### 9310 — Authority Model

UKOS is designed so that file-backed artifacts (e.g., UKOS `.md` + paired verification manifest) are authoritative.  

Runtime memory systems (including chatbot memory features) SHOULD be treated as a convenience cache rather than a source of truth, because such systems may be lossy, summarized, truncated, or subject to drift.  

Normative behavior is defined in Sections 3000-8000.  

---

<a id="ukos-9315"></a>

### 9315 — Configuration Artifact Governance (MUST)

UCP and ADP artifacts are governance-bound persistence artifacts and are subject to independent lifecycle controls.  

<a id="ukos-9315-1"></a>

#### 9315.1 — UCP Governance (MUST)

Users MAY version, distribute, fork, or deprecate UCP artifacts independently of the UKOS specification version.  

UCP artifacts:

- MUST preserve deterministic canonical structure.
- MUST preserve fingerprint identifiers in compliance with AGBS §4375 (Algorithm-Agile Fingerprint Requirement).
- MAY be packaged inside `.artc`-family containers (see AGBS §4240), including but not limited to the base `.artc`, `.artcx` (extended), `.artcs` (signed), `.artcd` (delta), and future community variants per AGBS §4240.
- MUST remain independently verifiable when extracted from containers (per AGBS §4240 wrapper semantics).

Configuration transfer between users, devices, or AI systems MUST preserve `authority_domain_id`, `authority_domain_fingerprint`, and `configuration_fingerprint` integrity.  

<a id="ukos-9315-2"></a>

#### 9315.2 — ADP Governance (MUST)

Users MAY rotate, revoke, or supersede ADP artifacts per §[3660](#ukos-3660).  

ADP artifacts:

- MUST preserve deterministic canonical structure.
- MUST preserve `authority_domain_fingerprint` in compliance with AGBS §4375.
- MAY be packaged inside `.artc`-family containers; `.artcs` (signed) is RECOMMENDED when provenance binding (§[3630.3](#ukos-3630-3)) is in use.
- MUST remain independently verifiable when extracted from containers.

ADP transfer between accounts, devices, or AI systems MUST preserve `authority_domain_id`, `authority_domain_fingerprint`, and portability mode (§[3640](#ukos-3640)) semantics.  

<a id="ukos-9315-3"></a>

#### 9315.3 — Cross-Artifact Binding Preservation (MUST)

When UCP and ADP artifacts are transferred together (e.g., as a bundle or paired `.artc` containers), the UCP's `authority_domain_id` and `authority_domain_fingerprint` references MUST continue to resolve to the paired ADP after transfer.  

If an ADP is rotated or superseded (§[3660](#ukos-3660)), affected UCPs MUST either:

- be re-canonized with updated `authority_domain_fingerprint` references, or
- be marked deprecated and replaced with new UCP artifacts bound to the new ADP.

Dangling `authority_domain_fingerprint` references MUST NOT be treated as valid for authoritative continuity operations.  

---

<a id="ukos-9320"></a>

### 9320 — Recommended Near-Term Practice

Until dedicated tooling exists, users MAY maintain UKOS as a canonical file artifact and manually reconcile runtime memory into UKOS as part of housekeeping.  

---

<a id="ukos-9330"></a>

### 9330 — Possible Future Backends (Illustrative Only)

Future tooling MAY persist UKOS entries using one or more of the following backends:

- JSONL (one atomic entry per line, easy diffing)
- SQLite (queryable local store)
- Git-tracked flat files (portable and auditable)
- Encrypted vault storage (for higher-sensitivity items, if desired)

Choice of backend is intentionally left non-normative to avoid premature architectural lock-in.  

---

<a id="ukos-9340"></a>

### 9340 — Import/Export Expectations

Future tooling SHOULD support deterministic import/export between:

- canonical UKOS artifacts (human-readable), and
- machine-oriented stores (if used),

while preserving atomic entry identity (`key`), timestamps, and status.  

---

--- End Section 9000 ---

---

<a id="ukos-11000"></a>

# 11000 — Security Considerations

This chapter cross-references the authoritative security model defined in AGBS §11000 and enumerates UKOS-specific security-bearing normative surfaces and threat posture. AGBS §11000 governs; this chapter does not restate or replace it.

---

<a id="ukos-11100"></a>

## 11100 — Authoritative Reference

AGBS §11000 is the authoritative consolidation of security considerations across the AGBS protocol family. It defines seven threat classes (AGBS §11200.1-7) organized across three logical families (Substrate Integrity, Information Flow, Content Trust) per AGBS Decision 1.19, sixteen security-bearing normative surfaces (AGBS §11300.1-16), and explicit out-of-scope deferrals to external frameworks (AGBS §11400).

UKOS implementers and reviewers SHOULD read AGBS §11000 before relying on this chapter; UKOS security posture is understood in the context of the broader AGBS threat model.

---

<a id="ukos-11200"></a>

## 11200 — UKOS-Specific Threat Posture

UKOS inherits the AGBS three-family grouping (Substrate Integrity, Information Flow, Content Trust) as an orientation layer for discussing UKOS-specific risks. The following are UKOS's primary security-relevant exposures, not an exhaustive enumeration:

### Content Trust Risks

- **Preference poisoning:** a LUOS entry injected or manipulated to alter AI behavior in ways the user did not intend. Because LUOS entries directly shape AI output style, workflow handling, and output-formatting decisions, a poisoned LUOS preference can surface in every subsequent session until removed. See §4100 Atomic Entry Rule and §7200 Purge Selectors as UKOS-internal defenses, and AGBS §11200.5 Session-State and Continuity Poisoning for the broader class.
- **Context manipulation via UCP tampering:** a UCP artifact altered outside its canonical bytes, or substituted with a crafted replacement, could cause the AI to apply an unintended preference or knowledge set. See §3750 Configuration Identity and Mode (fingerprint requirements) as the primary defense surface.

### Information Flow Risks

- **Personal-tier (H) exposure:** H-tier LUKI content leaking into externally-shared artifacts. See §6210 High-Tier Handling Emphasis, §8500 Export & Canonization Boundary, and AGBS §11200.3 Scope Leakage for the broader class.
- **Cross-overlay leakage into EKOS context:** personal LUKI content surfacing inside an EKOS-governed session where it does not belong. See §3470 Enterprise Knowledge Non-Absorption and EKOS §8160 UKOS Separation for the paired defense.
- **Enterprise-content capture into UKOS:** the inverse direction (EKOS/LEKI content being stored as user LUKI). See §3470.

### Substrate Integrity Risks

- **ADP tampering:** an Authority Domain Piton altered after mint. Defense: §3630 ADP Self-Fingerprint and §3660 Revocation and Rotation.
- **Fingerprint-binding attacks:** collision or substitution attacks against the sha256 defaults for ADP/UCP fingerprints. Defense: AGBS §4375 Algorithm-Agile Fingerprint Requirement, applied uniformly to all UKOS fingerprint fields.

---

<a id="ukos-11300"></a>

## 11300 — UKOS Security-Bearing Normative Surfaces

The following UKOS normative sections carry direct security weight. This list is a reader's guide; each section's own normative text governs:

- §3050.6 Activation Default (MUST NOT assume active by default)
- §3100 Precedence Ladder (default)
- §3320 Non-Overridable Constraints (platform safety, AGBS, PAP)
- §3330 User-Visible Negotiation Default (warn-and-ask on conflict)
- §3470 Enterprise Knowledge Non-Absorption (cross-overlay containment)
- §3500 Piton Immutability (ADP/UCP MUST NOT be retroactively modified)
- §3630 Master UKOS Binding and ADP Fingerprint (algorithm-agile fingerprints)
- §3640 Portability Mode
- §3660 ADP Revocation and Rotation
- §3730 Enterprise Containment in UCP artifacts
- §3750 Configuration Identity and Mode (UCP binding integrity)
- §6210 High-Tier Handling Emphasis (SHOULD)
- §8100 Consent (LUKI-H explicit-consent-only)
- §8400 Fail-Closed on Uncertain Activation (MUST)
- §8500 Export & Canonization Boundary (MUST)
- §9315 Configuration Artifact Governance
- §9315.3 Cross-Artifact Binding Preservation (dangling fingerprint prohibition)

---

<a id="ukos-11400"></a>

## 11400 — Out of Scope

UKOS does not duplicate AGBS §11400's enumeration of out-of-scope AI-threat classes and deferred external frameworks. Those apply to UKOS by inheritance. In particular, UKOS does not independently address:

- model-level adversarial attacks (defer to NIST AI 100-2e and MITRE ATLAS per AGBS §11400),
- tool-call and action-execution governance (defer to OWASP Top 10 for Agentic Applications per AGBS §11400),
- platform content policy and jailbreaking (defer to platform providers per AGBS §11400),
- organizational and regulatory risk (defer to ISO/IEC 42001, NIST AI RMF, EU AI Act per AGBS §1200).

---

<a id="ukos-11500"></a>

## 11500 — Reporting

UKOS-specific security findings SHOULD be reported through the same channels as AGBS findings per AGBS §11600 Reporting. The UKOS specification repository SHOULD carry a `SECURITY.md` pointing at the same reporting posture.

---

--- End Section 11000 ---

---

<a id="ukos-appendices"></a>

# Appendices

---

<a id="ukos-appendix-a"></a>

## Appendix A — Terminology

This appendix is non-normative and provided for human-readable reference.  

Authoritative definitions are those appearing in normative protocol sections.  

Per AGBS drafting discipline, the first occurrence of any acronym within a section SHOULD include its expanded form followed by the acronym in parentheses.  

In case of conflict between this appendix and normative protocol sections, normative sections prevail.  

This appendix defines terminology used by the User Knowledge Overlay System (UKOS). Terminology entries are maintained in alphabetical order (see §[2010](#ukos-2010)).  

---

<a id="ukos-term-agbs"></a>

### AI Governance & Behavior Standards (AGBS)

The cross-AI protocol defining deterministic collaboration, persistence, workflow control, and interoperability standards across AI systems and sessions. Implemented as a hedge against drift and hallucinations in LLM AI systems. Designed primarily with software development workflows in mind.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ukos-term-atomic-entry"></a>

### Atomic Entry

A single LUOS or LUKI record representing one concept, preference, or fact, stored independently to allow deterministic updates, auditing, and purge operations.  

---

<a id="ukos-term-adp"></a>

### Authority Domain Piton (ADP)

A canonical, file-backed artifact ("[piton](#ukos-term-piton)") defining a UKOS Authority Domain identity and governance metadata.  

See §[3610](#ukos-3610) through §[3660](#ukos-3660) for normative requirements.  

---

<a id="ukos-term-ekos"></a>

### Enterprise Knowledge Overlay System (EKOS)

An overlay system that stores organization-level operational knowledge and shared workflow settings separate from protocol standards and individual user overlays.

EKOS enables deterministic reuse of organizational knowledge across AIs, sessions, and workflows while keeping enterprise knowledge distinct from personal or protocol-level state.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ukos-term-knowledge-item"></a>

### Knowledge Item (LUKI)

A user fact or contextual datum stored in LUKI that informs AI responses but does not directly dictate AI behavior.  

Knowledge items represent facts about the user or their environment rather than behavioral instructions.  

---

<a id="ukos-term-leki"></a>

### Layered Enterprise Knowledge & Information (LEKI)

Organization-owned factual, procedural, or operational knowledge stored for reuse across workflows and AIs.

LEKI entries capture reusable enterprise knowledge such as process rules, operational constraints, or standardized practices that are not specific to a single user.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ukos-term-luki"></a>

### Layered User Knowledge & Information (LUKI)

The UKOS subsystem responsible for storing user facts and contextual knowledge that may inform responses, subject to sensitivity and consent controls.  

---

<a id="ukos-term-luos"></a>

### Layered User Operating Settings (LUOS)

The UKOS subsystem responsible for storing user preferences that shape how an AI behaves, communicates, or formats outputs.  

---

<a id="ukos-term-overlay"></a>

### Overlay

A user-owned set of settings and knowledge applied on top of AI defaults to influence behavior and responses without modifying base AI configuration.  

---

<a id="ukos-term-overlay-attachment"></a>

### Overlay Attachment

The act of activating or associating an overlay with a session, project, or workspace context so that its rules or knowledge apply.

EKOS uses the parallel but stricter "Configuration Attachment" term for its configuration-selection-required activation model; UKOS's overlay-level activation does not require a UCP selection, so the "Overlay Attachment" term is retained in UKOS. See EKOS Appendix A for the companion EKOS term and §3050.4 EKOS.SELECT for the enterprise-overlay selection model.

---

<a id="ukos-term-pap"></a>

### Persistence Artifact Protocol (PAP)

The protocol defined in AGBS Section 4000 governing creation, validation, labeling, and handling of persistence artifacts.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ukos-term-piton"></a>

### Piton

A structured checkpoint artifact representing a stable collaboration operational state from which artifact reconstruction or state rehydration can occur.

Normative immutability for UKOS pitons is defined in §[3500](#ukos-3500). Canonical validity and canonization mechanics are governed by AGBS PAP (AGBS Section 4000).

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ukos-term-purge"></a>

### Purge

A deterministic removal operation that deletes entries by key, category, subsystem, sensitivity tier, or entire overlay without hidden retention.  

See §[7205](#ukos-7205) for normative behavior.  

---

<a id="ukos-term-sensitivity-tier"></a>

### Sensitivity Tier

A classification applied to LUKI entries indicating handling and purge requirements, per the cross-overlay Sensitivity Classification Framework in AGBS §1360:

• Public — information the user is comfortable being visible in any output, including externally-shared artifacts  
• L — Low sensitivity  
• M — Medium sensitivity  
• H — High sensitivity  

Sensitivity tiers govern handling and purge rules but do not change entry structure.  

Canonical examples per tier are defined in AGBS §1360.1. Cross-overlay mapping to EKOS sensitivity tiers is defined in AGBS §1360.

---

<a id="ukos-term-setting-luos"></a>

### Setting (LUOS)

A behavior-shaping preference stored in LUOS that influences how the AI communicates or operates, rather than representing factual information.

---

<a id="ukos-term-ucp"></a>

### User Configuration Piton (UCP)

A canonical, file-backed [piton](#ukos-term-piton) containing LUOS and/or LUKI entries representing a user-scoped UKOS configuration snapshot.  

See §[3710](#ukos-3710), §[3720](#ukos-3720), and §[3750](#ukos-3750) for normative requirements.  

---

<a id="ukos-term-ukos"></a>

### User Knowledge Overlay System (UKOS)

A proposed optional framework for organizing user-specific settings, preferences, and knowledge structures separate from collaboration artifacts governed by AGBS.  

UKOS functions as a local or user-controlled overlay supporting consistent AI behavior across sessions while remaining distinct from collaboration-focused protocol artifacts.  

UKOS implementations may define internal data organization structures such as LUOS and LUKI but remain external to AGBS protocol requirements.  

---

--- End of Appendix A ---

---

<a id="ukos-appendix-b"></a>

## Appendix B — Canonical Entry Representation Templates

<a id="ukos-appendix-b-1"></a>

### B.1 — Canonical Markdown Entry Block Template

#### Purpose

Define a canonical, human-readable Markdown representation of an atomic LUOS/LUKI entry
that is deterministic to parse into machine formats (JSON/JSONL) without ambiguity.  

#### Canonical Entry Block Rules

1. Each entry MUST begin with a level-2 header in the form:
   `## ENTRY — <key>`
2. The entry body MUST contain one field per line in `field: value` form.
3. Field order SHOULD be stable to improve diff readability:
   subsystem, category_path, sensitivity (LUKI only), value_type, value, status,
   created_at, updated_at, source, notes (optional).
4. `notes:` is optional. If present, `notes:` begins a multi-line block:
   - The first line MUST be exactly `notes:`
   - All following lines until the next `## ENTRY —` header (or EOF) are part of notes
   - Notes content MUST be treated as free text and preserved on export

---

### Canonical Example — LUOS

```markdown
## ENTRY — LUOS.Output.Formatting.AsciiDirectoryTrees

subsystem: LUOS
category_path: LUOS/Output-Formatting
value_type: bool
value: true
status: Active
created_at: YYYY-MM-DDTHH:MM:SS±HHMM
updated_at: YYYY-MM-DDTHH:MM:SS±HHMM
source: User-stated

notes:
Repository structures should be shown using ASCII directory tree format.
```

---

### Canonical Example — LUKI

```markdown
## ENTRY — LUKI.IdentityProfile.PreferredName

subsystem: LUKI
category_path: LUKI/Identity-Profile
sensitivity: M
value_type: string
value: <VALUE>
status: Active
created_at: YYYY-MM-DDTHH:MM:SS±HHMM
updated_at: YYYY-MM-DDTHH:MM:SS±HHMM
source: User-stated

notes:
Used for addressing user in conversation.
```

---

<a id="ukos-appendix-b-2"></a>

### B.2 — LUOS Entry Template

```json
{
  "key": "LUOS.Output.CodeInCodeblocks",
  "subsystem": "LUOS",
  "category_path": "LUOS/Output-Formatting",
  "value_type": "bool",
  "value": true,
  "status": "Active",
  "created_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "updated_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "source": "User-stated",
  "notes": "Default: code outputs in fenced code blocks."
}
```

---

<a id="ukos-appendix-b-3"></a>

### B.3 — LUKI Entry Template

```json
{
  "key": "LUKI.IdentityProfile.PreferredName",
  "subsystem": "LUKI",
  "category_path": "LUKI/Identity-Profile",
  "sensitivity": "M",
  "value_type": "string",
  "value": "<VALUE>",
  "status": "Active",
  "created_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "updated_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "source": "User-stated",
  "notes": "Used for addressing user."
}
```

---

--- End of Appendix B ---

---

<a id="ukos-appendix-c"></a>

## Appendix C — Governance Artifact Templates

This appendix defines canonical artifact templates used for UKOS governance structures.

Unless explicitly marked otherwise, templates in this appendix are AUTHORITATIVE for canonical artifact structure.

All governance artifacts defined here:

- MUST be file-backed,
- MUST use UTF-8 encoding,
- MUST use LF newline normalization,
- MUST be paired with a verification manifest,
- MUST be fingerprinted using algorithm-agile identifiers (e.g., `sha256:<hex>`) per AGBS §4375.

Derived machine representations are non-authoritative.

---

<a id="ukos-appendix-c-1"></a>

### C.1 — Authority Domain Piton (ADP) — Canonical Template (Authoritative)

# AUTHORITY DOMAIN PITON (ADP)

## Canonical Domain Snapshot

**Artifact Classification:** Authority Domain Piton (ADP)  
**Protocol:** User Knowledge Overlay System (UKOS)  
**Verification:** Canonical validity governed exclusively by paired `.manifest.json`  

**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±0000  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  

---

## Bound Protocol

User Knowledge Overlay System (UKOS) vX.Y.Z

## Domain Identity

```yaml
authority_domain_id: <stable-identifier>
domain_scope: User
overlay_protocol: UKOS
identity_type: <Pseudonymous | Platform-ID | Other>
```

## Cryptographic Binding

```yaml
authority_domain_fingerprint: sha256:<hex>

# Allowed algorithms (algorithm-agile per AGBS §4375):
# sha256:<hex>      (default)
# sha512:<hex>
# sha512_256:<hex>
# Future algorithms MAY be added; tooling MUST NOT assume a single hash forever.

# Optional provenance binding (recommended for audit-grade governance)
authority_domain_public_key_alg: ed25519
authority_domain_public_key: <hex-or-base64>
authority_domain_signature_alg: ed25519
authority_domain_signature: <hex-or-base64>
```

Signatures are advisory unless enforced by consuming tooling or governance policy.  
The fingerprint MUST be computed over the canonical LF-normalized UTF-8 bytes of this artifact excluding the manifest.  

## Master UKOS Binding

```yaml
master_filename: <UKOS filename>
master_protocol_version: <vX.Y.Z>
master_fingerprint: sha256:<hex>
```

## Portability Mode

```yaml
portability: <Portable | Account-Bound | Device-Bound>
```

## Enterprise Interaction Mode

```yaml
allow_ekos_attachment: <true | false>
enterprise_containment_policy: Refer to §[3470](#ukos-3470)
```

## Revocation Metadata

```yaml
supersedes: <prior-ADP-identifier | none>
status: Active
```

## Domain Scope Declaration

This ADP defines a governance boundary only.  
It does not contain operational LUOS or LUKI entries.  
It defines identity, portability, and governance controls.  

--- END OF ADP ---

---

<a id="ukos-appendix-c-2"></a>

### C.2 — User Configuration Piton (UCP) — Canonical Template (Authoritative)

# USER CONFIGURATION PITON (UCP)

## Canonical Configuration Snapshot

**Artifact Classification:** User Configuration Piton (UCP)  
**Protocol:** User Knowledge Overlay System (UKOS)  
**Verification:** Canonical validity governed exclusively by paired `.manifest.json`  

**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±0000  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  

---

## Bound Protocol

User Knowledge Overlay System (UKOS) vX.Y.Z

## Domain Binding (MUST)

```yaml
authority_domain_id: <stable-identifier>
authority_domain_fingerprint: sha256:<hex>
domain_scope: User
overlay_protocol: UKOS

configuration_id: <string>
configuration_version: <string or semantic version>
configuration_fingerprint: sha256:<hex>
```

The configuration MUST bind to exactly one Authority Domain.  
Configuration identity and domain identity MUST remain distinct.  

## Configuration Scope

```yaml
configuration_label: <optional>
configuration_description: <optional>
scope: <Session | Project | Workspace>
context_tags: <optional list>
```

## External Overlay Attachments

- <Overlay Name> — <Version> — <Verification Pointer>
- (None)

## Snapshot Granularity

```yaml
snapshot_mode: <Full | Partial>
# If Partial, state the selection rule (per §[3740](#ukos-3740))
```

## Operating Mode (Optional)

```yaml
configuration_mode: <Operational | Transfer | Hybrid>
```

Mode does not change artifact classification. All modes remain UCP artifacts and MUST satisfy UCP required fields and higher-precedence constraints (per §[3750](#ukos-3750)).  

## LUOS Snapshot

```yaml
luos_representation: <Full Entry Blocks | Key References>
<LUOS entries or key list>
```

## LUKI Snapshot

```yaml
luki_representation: <Full Entry Blocks | Key References>
allowed_sensitivity_tiers: <Public | L | M | H>
<LUKI entries or key list>
```

## Configuration Notes

This artifact may include user-scoped preferences (LUOS) and user-scoped knowledge (LUKI) subject to sensitivity tiers and UKOS consent rules.  

--- END OF UCP ---

---

<a id="ukos-appendix-c-3"></a>

### C.3 — Machine-Oriented Example (Non-Authoritative)

The following JSON structures are illustrative only.  
Markdown canonical artifacts govern in case of conflict.  

#### Authority Domain (JSON Example)

```json
{
  "authority_domain_id": "user.travis.personal",
  "authority_domain_fingerprint": "sha256:abcdef123456...",
  "master_filename": "UKOS__v1.0.0__Piton__YYYY-MM-DD_HHMMSS-0700.md",
  "master_fingerprint": "sha256:fedcba654321...",
  "portability": "Portable"
}
```

#### Configuration (JSON Example)

```json
{
  "authority_domain_id": "user.travis.personal",
  "authority_domain_fingerprint": "sha256:abcdef123456...",
  "configuration_id": "personal-default-v1",
  "configuration_version": "1.0.0",
  "configuration_fingerprint": "sha256:123456abcdef..."
}
```

Derived formats MUST preserve canonical field semantics.  

---

--- End of Appendix C ---

---

--- END OF PROTOCOL CONTENT ---
