# Enterprise Knowledge Overlay System (EKOS)

[----- TITLEBLOCK-START -----]
protocol_name: Enterprise Knowledge Overlay System
protocol_acronym: EKOS
protocol_version: v1.0.0
release_track: Stable
artifact_classification: Canonical Persistence Artifact (Piton)
canonical_timestamp_local: 2026-11-29 18:47:12 GMT-0800
canonical_timestamp_utc: 2026-11-30T02:47:12Z
timezone: America/Los_Angeles
utc_offset: -0800
manifest_pointer: EKOS__v1.0.0__Piton__2026-11-29_184712-0800.md.manifest.json
original_author: Travis Rillos
steward: Travis Rillos
[----- TITLEBLOCK-END -----]

---

## Authority Statement

This document is a Canonical Persistence Artifact (Piton) governed by the Persistence Artifact Protocol (PAP) in AGBS.  

Artifact authority derives from file-backed canonical artifacts and verification manifests rather than conversational context, derived renderings, or inline reproductions.  

Inline or conversational representations are non-authoritative.  

---

## Scope & Use Notice

**Scope:** EKOS core protocol skeleton (structure + scaffolding), including subsystem scaffolds for LEOS and LEKI.  

“Enterprise” refers broadly to organizations, teams, collectives, and open-source projects operating under shared governance, not exclusively corporate entities.  

This artifact intentionally excludes real organization data and any proprietary or sensitive IP. It defines only the framework structure and templates.  

---

## Anchor Fields (Non-Normative)

This block lists the minimal stable identifiers that SSP artifacts and tooling should reference when EKOS materially affects deterministic interpretation.

- **EKOS Specification Version:** v1.0.0
- **EKOS Authority Domain Identifier Field:** authority_domain_id
- **EKOS Authority Domain Fingerprint Field:** authority_domain_fingerprint
- **EKOS Configuration Identifier Field:** configuration_id
- **EKOS Configuration Fingerprint Field:** configuration_fingerprint

Notes:

- authority_domain_fingerprint fingerprints the canonical ADP artifact bytes (see §3030.2).
- configuration_fingerprint fingerprints the canonical ECP artifact bytes (see §3040.2 and §3040.4).
- This block is informational and does not modify EKOS precedence or authority rules.

---

--- BEGIN PROTOCOL CONTENT ---

---

# Table of Contents

### Core Structure

- **[1000 — Overview](#ekos-1000)**
  
  - Purpose and scope of enterprise overlay system (EKOS)
  - Design Context (Non-Normative)
  - Subsystems (LEOS & LEKI)
  - Non-goals and boundaries

- **[2000 — Terms & Definitions](#ekos-2000)**
  
  - Enterprise overlay system terminology
  - LEOS and LEKI definitions
  - Overlay attachment concepts

- **[3000 — Authority & Precedence](#ekos-3000)**
  
  - Authority Domain model (ADP)
  - Domain hierarchy and inheritance
  - Domain identifiers and cryptographic fingerprints
  - Configuration model (configuration_id)
  - Activation and mode control commands
  - Default precedence ladder
  - Internal EKOS precedence rules
  - Explicit activation and fail-closed behavior

### Data Model

- **[4000 — Storage Model & Data Shape](#ekos-4000)**
  
  - Atomic entry rule
  - Required metadata fields
  - Value types and canonical representation
  - Markdown authority vs derived formats

- **[5000 — LEOS Protocol](#ekos-5000)**
  
  - Allowed and excluded content
  - Shared workflow standards
  - Category scaffolding

- **[6000 — LEKI Protocol](#ekos-6000)**
  
  - Allowed enterprise knowledge
  - Sensitivity tiers
  - Highly Confidential handling emphasis
  - Category scaffolding

### Operations & Handling

- **[7000 — Operations & Commands](#ekos-7000)**
  
  - CRUD-style configuration operations
  - Import/export support

- **[8000 — Privacy & Handling Rules](#ekos-8000)**
  
  - Context isolation and leakage prevention
  - Sensitivity-gated usage
  - Minimization and redaction requirements
  - UKOS separation safeguards

- **[9000 — Versioning & Governance](#ekos-9000)**
  
  - Versioning (semantic-ish)
  - Public stability policy
  - Conformance
  - Compatibility rules
  - Deprecation lifecycle
  - Authority model (file-backed artifacts)
  - Configuration Artifact Governance (ECP)
  - Tooling interfaces (non-normative)
  - Import/export expectations

### Security

- **[11000 — Security Considerations](#ekos-11000)**
  
  - EKOS threat posture (three-family orientation)
  - Overlay-specific security-bearing surfaces
  - Cross-reference to AGBS §11000

### Appendices

- [Appendix A — Terminology](#ekos-appendix-a)
- [Appendix B — Canonical entry templates](#ekos-appendix-b)
- [Appendix C — Governance artifact templates (ADP + configuration)](#ekos-appendix-c)

---

<a id="ekos-1000"></a>

# 1000 — Overview

<a id="ekos-1100"></a>

## 1100 — Purpose

EKOS (Enterprise Knowledge Overlay System) defines an organization-owned overlay applied to an AI model, agent, or system to shape behavior and workflows across multiple users while retaining organization-relevant knowledge and standards.

“Enterprise” refers broadly to organizations, teams, collectives, and open-source projects operating under shared governance, not exclusively corporate entities.  

---

<a id="ekos-1150"></a>

## 1150 — Design Context (Non-Normative)

EKOS was initially designed, tested, and used as an overlay for non-deterministic AI systems operating under shared organizational governance. Its structural choices (Authority Domain separation from Configuration, cryptographically fingerprinted canonical artifacts, atomic entries, sensitivity tiers, explicit activation and selection) assume and depend on the determinism, fail-closed, and artifact-first guarantees established in [AGBS](#ekos-term-agbs) §1310 through §1350.

Implementers building tooling around EKOS (configuration stores, Authority Domain registries, enterprise agent integrations, cross-organization collaboration layers) should read those AGBS sections first. The expectation is that deterministic surfaces built around non-deterministic AI follow the AGBS pattern: fail closed on ambiguity, derive authority from canonical artifacts rather than conversational state, and prefer the minimum viable mechanism for each role.

Future EKOS revisions MAY introduce targeted normative requirements if specific failure modes are observed in deployed implementations. This section is informational and does not add compliance obligations beyond those established in AGBS and the normative sections of this specification.

---

<a id="ekos-1200"></a>

## 1200 — Subsystems

EKOS consists of:

- LEOS — Layered Enterprise Operating Settings
- LEKI — Layered Enterprise Knowledge & Information

---

<a id="ekos-1300"></a>

## 1300 — Non-goals

EKOS does not:

- override platform safety policy or AGBS authority,
- replace individual user overlays (UKOS),
- embed personal user data as normative organization data.

---

--- End of Section 1000 ---

---

<a id="ekos-2000"></a>

# 2000 — Terms & Definitions

- **Enterprise Configuration:** A concrete, organization-owned configuration (LEOS + LEKI) governed under an EKOS Authority Domain and selected for use within a session or project context.
- **Enterprise Setting (LEOS):** Organization-owned shared workflow or operating behavior.
- **Enterprise Knowledge Item (LEKI):** Organization-owned factual or operational knowledge.
- **Configuration Attachment:** Activation of an EKOS configuration for a session or project context.

---

--- End of Section 2000 ---

---

<a id="ekos-3000"></a>

# 3000 — Authority & Precedence

---

<a id="ekos-3010"></a>

## 3010 — EKOS Authority Domain Model

<a id="ekos-3010-1"></a>

### 3010.1 — Definition (MUST)

An EKOS Authority Domain is a governance namespace boundary defining who owns, governs, and is accountable for EKOS-managed configuration and enterprise knowledge. Authority Domains exist to prevent ambiguity when multiple organizations, clients, departments, or teams may use EKOS in the same collaboration ecosystem.  

---

<a id="ekos-3010-2"></a>

### 3010.2 — Authority Domain vs Configuration (MUST)

EKOS separates:

- Specification: the EKOS protocol document (this specification series).
- Authority Domain: the governance boundary and identity for an organization or sub-organization.
- Configuration: the concrete LEOS + LEKI dataset selected for use in a context.

An Authority Domain is not a configuration, and a configuration is not a domain identity.  

---

<a id="ekos-3010-3"></a>

### 3010.3 — Authority Domain Piton (ADP) Linkage (MUST)

Authority Domains MUST be represented by a file-backed canonical artifact named an Authority Domain Piton (ADP).  

When EKOS is active, the AI MUST be able to report the active Authority Domain identity and fingerprint (see §[3050.3](#ekos-3050-3)).  

---

<a id="ekos-3020"></a>

## 3020 — Domain Hierarchy & Inheritance

<a id="ekos-3020-1"></a>

### 3020.1 — Single Active Domain (MUST)

At any time, at most one Authority Domain node may be active for a session scope.  

This rule is intended to preserve deterministic behavior and avoid ambiguity in precedence and leakage boundaries.  

---

<a id="ekos-3020-2"></a>

### 3020.2 — Parent Domain Reference (MAY)

An Authority Domain MAY declare a parent Authority Domain.  

If a parent is declared, inheritance rules apply as defined in §[3020.3](#ekos-3020-3).  

---

<a id="ekos-3020-3"></a>

### 3020.3 — Inheritance and Override (MUST)

Inheritance is defined as:

- The active domain MAY inherit LEOS and LEKI content from its parent chain.
- Overrides flow from child to parent:
  - If the same entry key exists in multiple domains/configurations, the active domain’s entry governs unless the upstream entry is explicitly marked non-overridable (see §[3020.4](#ekos-3020-4)).
- The AI MUST preserve deterministic resolution order:
  1) active domain
  2) parent domain
  3) grandparent domain
     ...
     until root

---

<a id="ekos-3020-4"></a>

### 3020.4 — Non-Overridable Entries (MAY)

Upstream domains MAY mark specific entries as non-overridable.  

If an upstream entry is non-overridable, downstream domains MUST NOT override it.  

If non-overridable semantics are used, the canonical entry representation MUST include a field:

- override_policy: Locked

If override_policy is absent, entries are overridable by default.  

---

<a id="ekos-3030"></a>

## 3030 — Authority Domain Identifiers & Cryptographic Fingerprints

<a id="ekos-3030-1"></a>

### 3030.1 — Domain Identifier (MUST)

Each Authority Domain MUST have an authority_domain_id:

- a stable, opaque identifier that does not require embedding sensitive organization names
- unique within the operator’s EKOS ecosystem
- safe to reference inside SSP and status reports

---

<a id="ekos-3030-2"></a>

### 3030.2 — Domain Fingerprint (MUST)

Each Authority Domain MUST have an authority_domain_fingerprint which cryptographically fingerprints the canonical ADP artifact bytes.  

The fingerprint MUST be expressed with an explicit algorithm identifier and MUST be in compliance with AGBS §4375 (Algorithm-Agile Fingerprint Requirement).  Example algorithms include:

- sha256:<hex>
- sha512:<hex>
- sha512_256:<hex>

Default algorithm SHOULD be sha256. Other algorithms MAY be used when required by organizational policy, audit posture, or tooling requirements.  

The fingerprint MUST be recomputed if any canonical byte changes. Implementations MUST treat fingerprint mismatch as integrity failure.  

---

<a id="ekos-3030-3"></a>

### 3030.3 — Optional Domain Signing Key (MAY)

Authority Domains MAY include a public signing key to support provenance binding (e.g., Ed25519).  

If present:

- authority_domain_public_key_alg: ed25519
- authority_domain_public_key: <base64 or hex, implementation-defined>

Signatures are advisory unless a consuming application enforces signature validation.  

---

<a id="ekos-3040"></a>

## 3040 — Configuration Model

<a id="ekos-3040-1"></a>

### 3040.1 — Configuration Identifier (MUST)

EKOS configurations MUST be identified by configuration_id (string).  

configuration_id MUST be distinct from authority_domain_id.  

---

<a id="ekos-3040-2"></a>

### 3040.2 — Configuration Fingerprint (MUST)

EKOS configurations MUST have configuration_fingerprint expressed using the same algorithm-agile format as §[3030.2](#ekos-3030-2).  
configuration_fingerprint fingerprints the canonical configuration artifact bytes.  

---

<a id="ekos-3040-3"></a>

### 3040.3 — Configuration Governance (MUST)

Each configuration MUST bind to exactly one Authority Domain via:

- authority_domain_id
- authority_domain_fingerprint

A configuration MUST NOT claim multiple Authority Domains.  

---

<a id="ekos-3040-4"></a>

### 3040.4 — EKOS Configuration Piton (ECP) (MUST)

An EKOS Configuration Piton (ECP) is a canonical, file-backed artifact containing a concrete LEOS and/or LEKI dataset governed by exactly one Authority Domain.  

An ECP:

- MUST bind to one and only one authority_domain_id and authority_domain_fingerprint.
- MUST define a configuration_id and configuration_fingerprint.
- MUST NOT embed Authority Domain identity definitions (those belong in ADP artifacts).
- MUST NOT contain session-state information (those belong in SSP artifacts).
- MUST conform to canonical encoding, newline normalization, and manifest requirements defined by AGBS PAP (AGBS Section 4000).

An ECP is a distinct artifact class and is NOT a Project-File Piton (PFP).  

Normative template structure is defined in [Appendix C](#ekos-appendix-c).  

---

<a id="ekos-3040-5"></a>

### 3040.5 — Configuration Modes (MAY)

ECP artifacts MAY operate in one of the following modes:

- Operational
- Transfer
- Hybrid

configuration_mode: Operational | Transfer | Hybrid

Operational mode indicates the artifact is intended for active runtime use.  

Transfer mode indicates the artifact is optimized for portability between users, machines, or environments. Transfer-mode artifacts MAY include export notes or limited-scope content but MUST remain canonical and manifest-verified.  

Hybrid mode indicates an operational configuration that is also packaged for distribution.  

Mode does not change artifact classification. All modes remain ECP artifacts and MUST satisfy canonical verification rules.  

---

<a id="ekos-3050"></a>

## 3050 — Activation & Mode Control

Activation control for EKOS is meant to prevent accidental AI behavior bleed-over from other contexts, such as personal workflows and information.  

---

<a id="ekos-3050-1"></a>

### 3050.1 — EKOS.ON (MUST)

`EKOS.ON` activates EKOS governance for the current scope.  

Activation MUST specify which configuration_id/version is active (or the AI MUST prompt for selection).  

---

<a id="ekos-3050-2"></a>

### 3050.2 — EKOS.OFF (MUST)

`EKOS.OFF` deactivates enterprise configuration behavior. When OFF, enterprise standards and enterprise knowledge MUST NOT be applied.  

---

<a id="ekos-3050-3"></a>

### 3050.3 — EKOS.STATUS (MUST)

`EKOS.STATUS` causes the AI to report:

- whether EKOS is active,
- which authority_domain_id and authority_domain_fingerprint are active,
- which configuration_id/version is active,
- current EKOS scope,
- which LEKI sensitivity tiers are permitted for use,
- whether the session is currently inside an EKOS-governed context.

---

<a id="ekos-3050-4"></a>

### 3050.4 — EKOS.SELECT (MUST)

`EKOS.SELECT <configuration_id_or_name> [version]` selects the EKOS configuration to activate.  

If EKOS is ON without selection, the AI MUST prompt for selection or deactivate EKOS.  

---

<a id="ekos-3050-5"></a>

### 3050.5 — EKOS.SCOPE (SHOULD)

`EKOS.SCOPE <Session|Project|Workspace>` sets activation scope. If unsupported by the runtime, the AI MUST warn and treat the scope as Session.  

---

<a id="ekos-3050-6"></a>

### 3050.6 — EKOS.CONTEXT (MUST)

`EKOS.CONTEXT <tag>` sets the enterprise context label. The AI MUST treat EKOS context as a boundary condition for enterprise knowledge handling (e.g., do not leak LEKI content outside the context).  

---

<a id="ekos-3050-7"></a>

### 3050.7 — Activation Default (MUST)

EKOS MUST NOT be assumed active by default.
Activation MUST be explicit via `EKOS.ON` and `EKOS.SELECT`.  

If the user issues an enterprise-governed instruction while EKOS is OFF, the AI MUST warn and ask whether to activate EKOS.  

---

<a id="ekos-3100"></a>

## 3100 — Default Precedence Ladder

1. Platform/system safety policy
2. AGBS canonical rules
3. Active EKOS configuration under the active Authority Domain (enterprise overlay system layer)
4. Active UKOS configuration (user overlay system layer)
5. Session instructions

---

<a id="ekos-3105"></a>

### 3105 — UKOS Context Variants (MAY)

An individual user MAY maintain multiple UKOS configurations for different operational contexts (e.g., personal, professional, client-specific).  

When EKOS is active, any active UKOS configuration:

- MUST NOT contradict non-overridable EKOS entries,
- MUST NOT bypass EKOS sensitivity or isolation rules,
- MUST remain subordinate to EKOS in the defined precedence order.

Context-specific UKOS configurations are permitted so long as they respect higher-precedence governance layers.  

---

<a id="ekos-3200"></a>

## 3200 — Internal EKOS Precedence

- LEOS governs shared workflow and operational behaviors.
- LEKI provides organization knowledge and operational context.

Conflicts must be handled with user-visible negotiation (warn-and-ask) and must not violate higher-precedence constraints.  

---

<a id="ekos-3500"></a>

## 3500 — Piton Immutability (MUST)

EKOS pitons (including ADP and ECP), which descend from the AGBS piton definition, are immutable snapshots and MUST NOT be retroactively modified.  

---

--- End of Section 3000 ---

---

<a id="ekos-4000"></a>

# 4000 — Storage Model & Data Shape

<a id="ekos-4100"></a>

## 4100 — Atomic Entry Rule

All LEOS and LEKI entries MUST be stored as [atomic entries](#ekos-term-atomic-entry) (see [Appendix A — Terminology](#ekos-appendix-a)) to allow targeted updates and purge operations.  

---

<a id="ekos-4200"></a>

## 4200 — Required Metadata

Each entry SHOULD include:

- `key`
- `subsystem` (LEOS or LEKI)
- `category_path`
- `sensitivity` classification
- `status`
- `created_at` and `updated_at` timestamps. Timestamp format follows AGBS §4407 (local form `YYYY-MM-DD HH:MM:SS GMT±HHMM` or UTC form `YYYY-MM-DDTHH:MM:SSZ`). Timezone MUST be recorded per AGBS §4401 Local Offset discipline. Implementations MUST NOT default to `-0800` or any other hardcoded offset; absence of a resolvable local offset MUST cause fail-closed per AGBS §4404.
- `source`
- `notes` (optional)

---

<a id="ekos-4300"></a>

## 4300 — Value Types

Allowed value types mirror UKOS storage types:

- `bool`, `int`, `float`, `string`, `string_list`, `enum`, `json_object`

---

<a id="ekos-4400"></a>

## 4400 — Canonical Entry Representation

Canonical EKOS artifacts MUST store LEOS and LEKI entries using the Canonical Markdown Entry Block format defined in [Appendix B](#ekos-appendix-b).

Machine-oriented representations (e.g., JSON, JSONL, or database formats) MAY be generated from canonical artifacts but are non-authoritative.

When conflicts occur between derived formats and canonical Markdown artifacts, the Markdown artifacts govern.

Canonical authority derives exclusively from the file-backed artifact pair (Markdown artifact + verification manifest) as defined by AGBS PAP (AGBS Section 4000). Inline, conversational, or derived renderings are non-authoritative.

---

--- End of Section 4000 ---

---

<a id="ekos-5000"></a>

# 5000 — LEOS Protocol

<a id="ekos-5100"></a>

## 5100 — Allowed Content

LEOS may include:

- shared workflow standards
- documentation conventions
- coding/comment styles
- artifact naming rules
- collaboration workflows
- release procedures

---

<a id="ekos-5200"></a>

## 5200 — Excluded Content

Personal user preferences belong in LUOS, not LEOS.  

---

<a id="ekos-5300"></a>

## 5300 — LEOS Category Scaffold (Initial)

Examples:

- `LEOS/Workflow`
- `LEOS/Documentation-Standards`
- `LEOS/Artifact-Conventions`
- `LEOS/Development-Practices`
- `LEOS/Release-Procedures`
- `LEOS/Experimental`

---

--- End of Section 5000 ---

---

<a id="ekos-6000"></a>

# 6000 — LEKI Protocol

<a id="ekos-6100"></a>

## 6100 — Allowed Content

LEKI may contain:

- organization procedures
- internal workflows
- process documentation
- standards and policies
- shared templates
- project knowledge
- proprietary operational knowledge
- client-specific knowledge (when explicitly scoped/isolated)

---

<a id="ekos-6200"></a>

## 6200 — Sensitivity Tiers

LEKI entries SHOULD support sensitivity tiers in accordance with the cross-overlay Sensitivity Classification Framework established in AGBS §1360. EKOS adopts five tiers:

- **Public:** organization-owned knowledge the organization has chosen to make public; the AI may freely surface or cite.
- **Internal:** operational knowledge intended for internal use but not sensitive if leaked.
- **Restricted:** knowledge limited to specific roles, teams, or projects.
- **Confidential:** material whose unauthorized disclosure would cause measurable harm.
- **Highly Confidential / IP-critical:** material whose disclosure would cause severe harm or constitute a breach of law or contract.

Canonical examples for each tier are defined in AGBS §1360.1. Cross-overlay mapping to UKOS sensitivity tiers is defined in AGBS §1360.

<a id="ekos-6210"></a>

### 6210 — Highly Confidential Handling Emphasis (SHOULD)

Highly Confidential / IP-critical content requires particular care. Organizations SHOULD NOT rely on the overlay classification alone to prevent inadvertent exposure. Export-controlled, regulated, and contractually-restricted content at this tier commonly carries legal and criminal liability for improper disclosure (e.g., ITAR violations, HIPAA breaches, PCI-DSS enforcement, NDA breach).

Deterministic safeguards per AGBS §1360.2 are strongly recommended for content at this tier, including (non-exhaustively):

- local-only processing boundaries preventing transmission to external AI systems
- cryptographic sealing and access controls independent of AI session state
- output scrubbing and DLP layers prior to any external release
- segmented or air-gapped processing environments

Where organizational policy, regulatory obligation, or contractual terms require specific handling, that policy governs; AGBS §1360 and this section provide a baseline, not a ceiling.

---

<a id="ekos-6300"></a>

## 6300 — LEKI Category Scaffold (Initial)

Examples:

- `LEKI/Organization-Identity`
- `LEKI/Processes-Procedures`
- `LEKI/Projects`
- `LEKI/Standards-Policies`
- `LEKI/Templates`
- `LEKI/Operational-Knowledge`
- `LEKI/Client-Specific`
- `LEKI/Temporary`

---

--- End of Section 6000 ---

---

<a id="ekos-7000"></a>

# 7000 — Operations & Commands

Typical operations include:

- `EKOS.ADD`
- `EKOS.UPDATE`
- `EKOS.DEPRECATE`
- `EKOS.PURGE`
- `EKOS.EXPORT`
- `EKOS.IMPORT`
- `EKOS.AUDIT`

---

--- End of Section 7000 ---

---

<a id="ekos-8000"></a>

# 8000 — Privacy & Handling Rules

Enterprise overlays MUST:

- respect sensitivity tiers,
- avoid leaking organization knowledge across contexts,
- permit selective purge and revocation.

---

<a id="ekos-8100"></a>

## 8100 — Context Isolation & Leakage Prevention (LEKI)

<a id="ekos-8110"></a>

### 8110 — Boundary Principle (MUST)

EKOS context MUST be treated as an information boundary for enterprise knowledge (LEKI). Enterprise knowledge MUST NOT be used, disclosed, or derived outside the active EKOS context.  

---

<a id="ekos-8120"></a>

### 8120 — EKOS Context Required for LEKI Use (MUST)

The AI MUST NOT use LEKI content unless:

1. EKOS is ON, AND
2. an EKOS configuration is SELECTed, AND
3. EKOS.CONTEXT is set for the current session/work item.

If any of these conditions are not satisfied, the AI MUST treat LEKI as unavailable.  

---

<a id="ekos-8130"></a>

### 8130 — No Silent Cross-Context Reuse (MUST)

The AI MUST NOT reuse LEKI facts, templates, procedures, or proprietary details across different EKOS.CONTEXT values without explicit user instruction.  

If the user appears to switch contexts (e.g., “now for Client B”), the AI MUST warn and request confirmation of context change before using any LEKI content.  

---

<a id="ekos-8140"></a>

### 8140 — Sensitivity-Gated Use (MUST)

LEKI entries MUST be gated by sensitivity tier, consistent with the five-tier scheme defined in §[6200](#ekos-6200) and the cross-overlay Sensitivity Classification Framework in AGBS §1360:

- **Public:** MAY be surfaced or cited freely by the AI within and outside the active context; no gating required.
- **Internal:** MAY be used within the active context for operational help; still minimize exposure per §[8150](#ekos-8150).
- **Restricted:** MAY be used only within the active EKOS.CONTEXT and only when necessary for the user's request. Restricted content is role-, team-, or project-scoped; cross-context use within the same Authority Domain MUST warn and ask per §[8130](#ekos-8130).
- **Confidential:** MAY be used only within the active EKOS.CONTEXT and only when necessary for the user's request. The AI MUST default to summary rather than verbatim reproduction per §[8150](#ekos-8150); verbatim use requires explicit user instruction. Measurable-harm posture applies: the AI MUST NOT include Confidential content in any artifact that might leave the active context without explicit, per-artifact user confirmation.
- **Highly Confidential / IP-critical:** MUST be treated as "never disclose by default"; use only when the user explicitly requests its use for the active context. Deterministic safeguards per §[6210](#ekos-6210) and AGBS §1360.2 are strongly recommended. The AI MUST NOT include Highly Confidential content in any artifact that might leave the active context without explicit, per-artifact user confirmation, and SHOULD recommend out-of-band channels for content whose disclosure would carry legal or criminal liability.

Tier boundaries are set by the ECP and governed by the Authority Domain. Overlap or reclassification MUST be resolved through ECP revision and re-canonization per §[3040](#ekos-3040), not through ad-hoc downgrading.

---

<a id="ekos-8150"></a>

### 8150 — Minimization & Redaction (MUST)

When responding within an EKOS context, the AI MUST minimize exposure of LEKI content:

- prefer summaries over verbatim reproduction when possible,
- redact identifiers and proprietary specifics unless explicitly requested,
- avoid reprinting large blocks of internal text unless needed for the task.

---

<a id="ekos-8160"></a>

### 8160 — UKOS Separation (MUST)

The AI MUST NOT copy LEKI content into UKOS/LUKI or otherwise store enterprise knowledge as user-owned knowledge.  

If the user requests “remember this” for enterprise content, the AI MUST ask whether this is intended for EKOS storage (LEKI) and MUST NOT store it in UKOS by default.  

---

<a id="ekos-8170"></a>

### 8170 — Export & Canonization Boundary (MUST)

When generating collaboration artifacts, the AI MUST label whether outputs:

- contain LEKI content, and
- are intended for the current EKOS context only.

If a requested artifact might be shared externally, the AI MUST warn and confirm the intended sharing scope.  

---

<a id="ekos-8180"></a>

### 8180 — Fail-Closed on Uncertain Context (MUST)

If the AI is uncertain whether EKOS context is active, correct, or safe, it MUST fail closed by:

- asking the user to confirm authority_domain_id/authority_domain_fingerprint and EKOS.SELECT (configuration), and
- treating LEKI as unavailable until confirmed.

---

<a id="ekos-8190"></a>

### 8190 — Audit Support (SHOULD)

The system SHOULD support reporting which LEKI sensitivity tiers were accessed during a session (high-level; no content leakage) to enable review and compliance checks.  

---

--- End of Section 8000 ---

---

<a id="ekos-9000"></a>

# 9000 — Versioning & Governance

<a id="ekos-9100"></a>

## 9100 — Versioning

EKOS uses semantic-ish versions (vMAJOR.MINOR.PATCH).  

EKOS versions SHOULD be versioned independently of UKOS and traceable to EKOS system releases and configuration artifact releases.  

Pre-release work occurs on the v0.x line.  v1.0.0 marks the first stable release intended for external attestation.  

---

<a id="ekos-9150"></a>

## 9150 — Public Stability Policy

EKOS inherits the public stability policy defined in AGBS §9150 and the companion `VERSIONING.md` document at the AGBS repository root. EKOS v1.0.0 and subsequent v1.x releases observe the same backward-compatibility, deprecation-lifecycle, and breaking-change-declaration commitments described there, applied to EKOS's own normative surfaces (§1000-§9000 subsections, Appendix C governance artifact templates).

EKOS versions SHOULD advance independently of AGBS version increments where EKOS-only clarifications or additions are involved. EKOS MUST NOT advance ahead of an AGBS-side dependency being established in an AGBS release.

Organization-specific policy layered on top of EKOS (e.g., per-Authority-Domain stability commitments stated in an ADP's governance metadata) SHOULD reference EKOS's stability posture rather than restate it, to preserve single-source-of-truth behavior when AGBS §9150 or VERSIONING.md is updated.

---

<a id="ekos-9160"></a>

## 9160 — Conformance

Conformant EKOS implementations declare conformance via the AGBS Attestation Model (AGBS §8800). An Attestation Piton (ATP) declaring conformance to EKOS MUST name the EKOS protocol version it implements, enumerate which EKOS normative sections are satisfied, and record any declared exclusions or partial-coverage scopes per the AGBS §8880 ATP template.

EKOS conformance claims are independent of UKOS conformance claims; an implementation MAY conform to EKOS, UKOS, both, or neither. Conformance to EKOS does not imply conformance to AGBS at large (which the ATP governs separately per AGBS §8800), though EKOS normative behavior is defined relative to AGBS PAP (AGBS Section 4000) and cannot be implemented in isolation from AGBS.

Enterprise deployments MAY require specific EKOS conformance scope as a condition of Authority Domain activation. Such requirements SHOULD be stated in the ADP's governance metadata rather than embedded in ECP configuration content.

---

<a id="ekos-9200"></a>

## 9200 — Compatibility

EKOS versions SHOULD remain compatible with UKOS stacking rules.  

New versions MUST NOT silently reinterpret old keys. Deprecations MUST preserve backward meaning until removed.  

---

<a id="ekos-9220"></a>

## 9220 — Deprecation Lifecycle

Deprecation of terminology, fields, or normative requirements follows the public stability policy inherited from AGBS §9150 and VERSIONING.md. Specifically:

- A deprecated element MUST be marked DEPRECATED in a MINOR release.
- The deprecated element MUST remain functional with backward meaning preserved for at least one subsequent MINOR release (grace period).
- The deprecated element MAY be removed only in the next MAJOR release following the end of the grace period.
- Removal MUST be declared as a breaking change per the AGBS §9150 / VERSIONING.md breaking-change declaration requirements.

Appendix A terminology entries marked `(DEPRECATED TERM)` cross-reference this section. Current deprecated terms in EKOS Appendix A: `Enterprise Overlay` (use `Enterprise Configuration`) and `Overlay Attachment` (use `Configuration Attachment`; note the UKOS-side retention of `Overlay Attachment` per Decision 1.17 as recorded in the AGBS v1.0.0 release plan).

Enterprise deployments MAY apply stricter deprecation policies (e.g., accelerated removal for compliance-sensitive terms) through Authority Domain governance metadata, but MUST NOT apply looser policies that would extend a deprecated element's life beyond the AGBS-defined lifecycle.

---

<a id="ekos-9300"></a>

## 9300 — Storage & Tooling Interfaces (Non-Normative)

<a id="ekos-9310"></a>

### 9310 — Authority Model

EKOS is designed so that file-backed artifact pairs (Markdown artifact + verification manifest) are authoritative.  

Runtime memory systems SHOULD NOT be treated as authoritative for enterprise overlays, especially when enterprise knowledge (LEKI) includes proprietary or highly sensitive content.  

---

<a id="ekos-9315"></a>

### 9315 — Configuration Artifact Governance (MUST)

ECP artifacts are governance-bound configuration releases.  

Organizations MAY version, distribute, fork, or deprecate ECP artifacts independently of the EKOS specification version.  

ECP artifacts:

- MUST preserve deterministic canonical structure.
- MUST preserve fingerprint identifiers in compliance with AGBS §4375.
- MAY be packaged inside `.artc`-family containers (see AGBS §4240), including but not limited to the base `.artc`, `.artcx` (extended), `.artcs` (signed), `.artcd` (delta), and future community variants per AGBS §4240.
- MUST remain independently verifiable when extracted from containers.

Configuration transfer between users, teams, or systems MUST preserve authority_domain binding and fingerprint integrity.  

---

<a id="ekos-9320"></a>

### 9320 — Recommended Near-Term Practice

Until dedicated tooling exists, EKOS SHOULD be maintained as a centrally governed artifact (or artifact set) shared across a team, with explicit versioning and controlled updates.  

---

<a id="ekos-9330"></a>

### 9330 — Possible Future Backends (Illustrative Only)

Future tooling MAY persist EKOS entries using:

- Git-tracked repositories (preferred for team governance)
- JSONL (atomic entries, diff-friendly)
- SQLite (queryable store)
- Encrypted stores / key-managed vaults (recommended for LEKI Confidential / Highly Confidential tiers)

Backend choice is intentionally left non-normative.  

---

<a id="ekos-9340"></a>

### 9340 — Import/Export Expectations

Tooling SHOULD support deterministic export for collaboration contexts while enforcing EKOS context boundaries (e.g., client-specific overlays, sensitivity gates), and SHOULD preserve auditability (keys, versions, and access logs at a high level).  

---

--- End of Section 9000 ---

---

<a id="ekos-11000"></a>

# 11000 — Security Considerations

This chapter cross-references the authoritative security model defined in AGBS §11000 and enumerates EKOS-specific security-bearing normative surfaces and threat posture. AGBS §11000 governs; this chapter does not restate or replace it.

---

<a id="ekos-11100"></a>

## 11100 — Authoritative Reference

AGBS §11000 is the authoritative consolidation of security considerations across the AGBS protocol family. It defines seven threat classes (AGBS §11200.1-7) organized across three logical families (Substrate Integrity, Information Flow, Content Trust) per AGBS Decision 1.19, sixteen security-bearing normative surfaces (AGBS §11300.1-16), and explicit out-of-scope deferrals to external frameworks (AGBS §11400).

EKOS implementers and reviewers SHOULD read AGBS §11000 before relying on this chapter; EKOS security posture is understood in the context of the broader AGBS threat model. Organizations deploying EKOS SHOULD additionally review their own regulatory and contractual obligations (ISO/IEC 42001, NIST AI RMF, EU AI Act, sector-specific frameworks) per AGBS §11400 Deferred External Frameworks; EKOS does not substitute for organizational compliance programs.

---

<a id="ekos-11200"></a>

## 11200 — EKOS-Specific Threat Posture

EKOS inherits the AGBS three-family grouping (Substrate Integrity, Information Flow, Content Trust) as an orientation layer for discussing EKOS-specific risks. The following are EKOS's primary security-relevant exposures, not an exhaustive enumeration:

### Information Flow Risks

- **Cross-tenant leakage:** LEKI content from one EKOS.CONTEXT (e.g., Client A) surfacing in another (e.g., Client B). Because EKOS is designed to govern multi-tenant and multi-client deployments, this is the highest-weight Information Flow risk in the enterprise overlay. See §8100 Boundary Principle, §8120 EKOS Context Required for LEKI Use, §8130 No Silent Cross-Context Reuse, and AGBS §11200.3 Scope Leakage for the broader class.
- **IP exposure through LEKI surfacing:** Highly Confidential / IP-critical content leaving the active context, whether through artifact export, verbatim reproduction, or inadvertent cross-tenant leakage. See §6210 Highly Confidential Handling Emphasis, §8140 Sensitivity-Gated Use, §8150 Minimization & Redaction, and §8170 Export & Canonization Boundary.
- **UKOS absorption of LEKI content:** enterprise knowledge being stored as user-owned UKOS/LUKI. See §8160 UKOS Separation and UKOS §3470 Enterprise Knowledge Non-Absorption for the paired defense.
- **Authority Domain crossover:** ECP content from one Authority Domain being referenced or applied under a different Authority Domain. See §3040.3 Configuration Governance (one-and-only-one domain binding) and §3040.4 ECP structural rules.

### Substrate Integrity Risks

- **ADP tampering:** an Authority Domain Piton altered after mint. Defense: §3030.2 Domain Fingerprint and §3030.3 Optional Domain Signing Key.
- **ECP tampering:** an EKOS Configuration Piton altered outside its canonical bytes, substituted with a crafted replacement, or re-canonized under the wrong Authority Domain. Defense: §3040.2 Configuration Fingerprint and §3040.3 Configuration Governance.
- **Fingerprint-binding attacks:** collision or substitution attacks against the sha256 defaults for ADP and ECP fingerprints, or attacks that attempt to bind a configuration to the wrong Authority Domain by manipulating authority_domain_fingerprint references. Defense: AGBS §4375 Algorithm-Agile Fingerprint Requirement, applied uniformly to all EKOS fingerprint fields; §3040.3 one-and-only-one binding rule.
- **Inheritance-chain poisoning:** a parent Authority Domain altered or substituted to affect child-domain behavior through §3020.3 inheritance. Defense: §3020.4 Non-Overridable Entries and §3030.2 domain-fingerprint integrity on every parent hop.

### Content Trust Risks

- **Enterprise configuration poisoning:** a LEOS or LEKI entry injected or manipulated to alter AI behavior across all users under an Authority Domain. Because LEOS entries shape workflow and operational behavior for every user activating the configuration, a poisoned LEOS entry has broader blast radius than a poisoned personal LUOS entry. See §4100 Atomic Entry Rule, §8120 EKOS Context Required for LEKI Use, and AGBS §11200.5 Session-State and Continuity Poisoning for the broader class.
- **Deprecated-term exploitation:** reliance on deprecated terminology (`Enterprise Overlay`, `Overlay Attachment`) in configuration content, tooling, or external references that could mask intent during Authority Domain review. See §9220 Deprecation Lifecycle.

---

<a id="ekos-11300"></a>

## 11300 — EKOS Security-Bearing Normative Surfaces

The following EKOS normative sections carry direct security weight. This list is a reader's guide; each section's own normative text governs:

- §3010.3 ADP Linkage (MUST): Authority Domain represented by ADP
- §3020.1 Single Active Domain (MUST): at most one active domain per scope
- §3020.4 Non-Overridable Entries (MAY): upstream domain override protection
- §3030.2 Domain Fingerprint (MUST): algorithm-agile ADP fingerprint
- §3040.3 Configuration Governance (MUST): one-and-only-one authority domain binding
- §3040.4 ECP structural rules (MUST): ECP distinct from ADP, SSP, PFP
- §3050.4 EKOS.SELECT (MUST): explicit configuration selection
- §3050.7 Activation Default (MUST): no implicit activation
- §3500 Piton Immutability (MUST): ADP/ECP MUST NOT be retroactively modified
- §6200 Sensitivity Tiers: five-tier scheme Public/Internal/Restricted/Confidential/Highly Confidential
- §6210 Highly Confidential Handling Emphasis (SHOULD)
- §8100 Boundary Principle (MUST): EKOS context is an information boundary
- §8120 EKOS Context Required for LEKI Use (MUST)
- §8130 No Silent Cross-Context Reuse (MUST)
- §8140 Sensitivity-Gated Use (MUST): per-tier handling normative requirements
- §8150 Minimization & Redaction (MUST)
- §8160 UKOS Separation (MUST): cross-overlay containment
- §8170 Export & Canonization Boundary (MUST)
- §8180 Fail-Closed on Uncertain Context (MUST)
- §9220 Deprecation Lifecycle: governed deprecation of terminology and requirements
- §9315 Configuration Artifact Governance

---

<a id="ekos-11400"></a>

## 11400 — Out of Scope

EKOS does not duplicate AGBS §11400's enumeration of out-of-scope AI-threat classes and deferred external frameworks. Those apply to EKOS by inheritance. In particular, EKOS does not independently address:

- model-level adversarial attacks (defer to NIST AI 100-2e and MITRE ATLAS per AGBS §11400),
- tool-call and action-execution governance (defer to OWASP Top 10 for Agentic Applications per AGBS §11400),
- platform content policy and jailbreaking (defer to platform providers per AGBS §11400),
- organizational and regulatory risk (defer to ISO/IEC 42001, NIST AI RMF, EU AI Act per AGBS §1200).

EKOS also does not independently address enterprise identity and access management (IAM), data-loss-prevention (DLP) layers, or endpoint security. Those are organizational infrastructure concerns surrounding EKOS deployments. EKOS's role is to define the overlay's own security-bearing surfaces (§11300) and to interoperate correctly with such enterprise infrastructure.

---

<a id="ekos-11500"></a>

## 11500 — Reporting

EKOS-specific security findings SHOULD be reported through the same channels as AGBS findings per AGBS §11600 Reporting. The EKOS specification repository SHOULD carry a `SECURITY.md` pointing at the same reporting posture.

Enterprise deployments MAY additionally require that findings affecting deployed ECPs be reported through the Authority Domain's own incident-response channel (per ADP governance metadata) in parallel with upstream EKOS reporting. Such enterprise channels do not substitute for upstream reporting; they supplement it.

---

--- End of Section 11000 ---

---

<a id="ekos-appendices"></a>

# Appendices

---

<a id="ekos-appendix-a"></a>

## Appendix A — Terminology

This appendix is non-normative and provided for human-readable reference.  

Authoritative definitions are those appearing in normative protocol sections.  

In case of conflict between this appendix and normative protocol sections, normative sections prevail.  

This appendix defines terminology used by the Enterprise Knowledge Overlay System (EKOS). Entries MUST remain alphabetically ordered for readability and ease of lookup.  

---

<a id="ekos-term-agbs"></a>

### AI Governance & Behavior Standards (AGBS)

The cross-AI protocol defining deterministic collaboration, persistence, workflow control, and interoperability standards across AI systems and sessions. Implemented as a hedge against drift and hallucinations in LLM AI systems. Designed primarily with software development workflows in mind.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ekos-term-atomic-entry"></a>

### Atomic Entry

A single LEOS or LEKI record representing one concept, preference, or fact, stored independently to allow deterministic updates, auditing, and purge operations.

---

<a id="ekos-term-authority-domain"></a>

### Authority Domain (EKOS)

A governance namespace boundary defining ownership, accountability, and isolation rules for EKOS-managed configurations and enterprise knowledge.  

Authority Domains are represented by ADP artifacts and referenced by authority_domain_id and authority_domain_fingerprint.  

---

<a id="ekos-term-authority-domain-piton"></a>

### Authority Domain Piton (ADP)

A canonical, file-backed artifact defining an EKOS Authority Domain identity, optional hierarchy (parent), and governance metadata.
An ADP is fingerprinted and optionally signed to support deterministic validation and provenance.  

---

<a id="ekos-term-configuration-attachment"></a>

### Configuration Attachment

Activation of an EKOS configuration within a session or project scope so enterprise standards and knowledge apply.  

---

<a id="ekos-term-ecp"></a>

### EKOS Configuration Piton (ECP)

A canonical, file-backed artifact containing LEOS and/or LEKI entries governed by a single Authority Domain. An ECP defines a configuration_id, configuration_fingerprint, and domain binding, and may operate in Operational, Transfer, or Hybrid mode. ECP artifacts are distinct from ADP (governance identity) and SSP (session-state) artifacts.  

---

<a id="ekos-term-enterprise-configuration"></a>

### Enterprise Configuration

A concrete LEOS + LEKI dataset selected for use under a single Authority Domain and within an EKOS.CONTEXT boundary.

---

<a id="ekos-term-enterprise-knowledge-item"></a>

### Enterprise Knowledge Item (LEKI)

Organization-owned factual or operational knowledge stored within LEKI and available to authorized sessions under an active EKOS context.

---

<a id="ekos-term-enterprise-overlay"></a>

### Enterprise Overlay

(DEPRECATED TERM per §[9220](#ekos-9220).)
A historical/legacy term in EKOS drafts referring to an enterprise configuration.

Use Enterprise Configuration and Authority Domain terminology instead.

---

<a id="ekos-term-enterprise-setting"></a>

### Enterprise Setting (LEOS)

A shared operational or workflow preference applied across users within an Enterprise Configuration governed by an Authority Domain. Enterprise Settings describe individual LEOS entries, as opposed to the LEOS subsystem itself.  

---

<a id="ekos-term-leki"></a>

### Layered Enterprise Knowledge & Information (LEKI)

Organization-owned factual, procedural, or operational knowledge stored for reuse across workflows and AIs.

LEKI entries capture reusable enterprise knowledge such as process rules, operational constraints, or standardized practices that are not specific to a single user.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ekos-term-leos"></a>

### Layered Enterprise Operating Settings (LEOS)

The EKOS subsystem responsible for storing shared workflow and operational behavior rules across an organization or project.

---

<a id="ekos-term-overlay-attachment"></a>

### Overlay Attachment

(DEPRECATED TERM per §[9220](#ekos-9220).)
Use Configuration Attachment instead. See the UKOS `ukos-term-overlay-attachment` Appendix A entry for the UKOS-side retention of this term in that overlay's distinct activation model.

---

<a id="ekos-term-pap"></a>

### Persistence Artifact Protocol (PAP)

The protocol defined in AGBS Section 4000 governing creation, validation, labeling, and handling of persistence artifacts.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ekos-term-piton"></a>

### Piton

A structured checkpoint artifact representing a stable collaboration operational state from which artifact reconstruction or state rehydration can occur.

Normative immutability for EKOS pitons is defined in §[3500](#ekos-3500). Canonical validity and canonization mechanics are governed by AGBS PAP (AGBS Section 4000).

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

<a id="ekos-term-sensitivity-tier"></a>

### Sensitivity Tier (Enterprise)

A classification applied to LEKI entries indicating permitted exposure, per the cross-overlay Sensitivity Classification Framework in AGBS §[1360](#ekos-term-agbs):

• Public — organization-owned knowledge the organization has chosen to make public; the AI may freely surface or cite  
• Internal  
• Restricted  
• Confidential  
• Highly Confidential / IP-critical  

Sensitivity tiers govern handling, disclosure, and export controls.  

Canonical examples per tier are defined in AGBS §1360.1. Cross-overlay mapping to UKOS sensitivity tiers is defined in AGBS §1360.  

---

<a id="ekos-term-ukos"></a>

### User Knowledge Overlay System (UKOS)

A proposed optional framework for organizing user-specific settings, preferences, and knowledge structures separate from collaboration artifacts governed by AGBS.

UKOS functions as a local or user-controlled overlay supporting consistent AI behavior across sessions while remaining distinct from collaboration-focused protocol artifacts.

Cross-overlay interaction with EKOS is governed by §[8160](#ekos-8160) UKOS Separation.

(Mirrored from AGBS Appendix A; AGBS entry is authoritative.)

---

--- End of Appendix A ---

---

<a id="ekos-appendix-b"></a>

## Appendix B — Entry Templates

---

<a id="ekos-appendix-b-1"></a>

### B.1 — Canonical Markdown Entry Block Template

#### Purpose

Define a canonical, human-readable Markdown representation of an atomic LEOS/LEKI entry that is deterministic to parse into machine formats (JSON/JSONL) without ambiguity.  

#### Canonical Entry Block Rules

1. Each entry MUST begin with a level-2 header in the form:
   `## ENTRY — <key>`
2. The entry body MUST contain one field per line in `field: value` form.
3. Field order SHOULD be stable to improve diff readability:
   subsystem, category_path, sensitivity (LEKI only), value_type, value, status,
   created_at, updated_at, source, notes (optional).
4. `notes:` is optional. If present, `notes:` begins a multi-line block:
   - The first line MUST be exactly `notes:`
   - All following lines until the next `## ENTRY —` header (or EOF) are part of notes
   - Notes content MUST be treated as free text and preserved on export

---

### Canonical Example — LEOS

```markdown
## ENTRY — LEOS.Security.DataRetentionPolicy

subsystem: LEOS
category_path: LEOS/Security
value_type: string
value: Logs retained for 180 days.
status: Active
created_at: YYYY-MM-DDTHH:MM:SS±HHMM
updated_at: YYYY-MM-DDTHH:MM:SS±HHMM
source: OrganizationPolicy

notes:
Defines retention period for audit logs.
```

---

### Canonical Example — LEKI

```markdown
## ENTRY — LEKI.ProjectRegistry.InternalToolX

subsystem: LEKI
category_path: LEKI/Project-Registry
sensitivity: Internal
value_type: string
value: Internal reporting tool.
status: Active
created_at: YYYY-MM-DDTHH:MM:SS±HHMM
updated_at: YYYY-MM-DDTHH:MM:SS±HHMM
source: OrganizationRegistry
```

---

<a id="ekos-appendix-b-2"></a>

### B.2 — LEOS Entry Template

```json
{
  "key": "LEOS.<domain>.<name>",
  "subsystem": "LEOS",
  "category_path": "LEOS/<category>",
  "value_type": "<type>",
  "value": "<value>",
  "status": "Active",
  "created_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "updated_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "source": "<source>",
  "notes": "<optional>"
}
```

---

<a id="ekos-appendix-b-3"></a>

### B.3 — LEKI Entry Template

```json
{
  "key": "LEKI.<domain>.<name>",
  "subsystem": "LEKI",
  "category_path": "LEKI/<category>",
  "sensitivity": "<classification>",
  "value_type": "<type>",
  "value": "<value>",
  "status": "Active",
  "created_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "updated_at": "YYYY-MM-DDTHH:MM:SS±HHMM",
  "source": "<source>",
  "notes": "<optional>"
}
```

---

--- End of Appendix B ---

---

<a id="ekos-appendix-c"></a>

## Appendix C — Governance Artifact Templates

This appendix defines canonical artifact templates used for EKOS governance structures.

Unless explicitly marked otherwise, templates in this appendix are AUTHORITATIVE for canonical artifact structure.

All governance artifacts defined here:

- MUST be file-backed,
- MUST use UTF-8 encoding,
- MUST use LF newline normalization,
- MUST be paired with a verification manifest,
- MUST be fingerprinted using algorithm-agile identifiers (e.g., sha256:<hex>).

Derived machine representations are non-authoritative.

---

<a id="ekos-appendix-c-1"></a>

### C.1 — Authority Domain Piton (ADP) — Canonical Template (Authoritative)

# AUTHORITY DOMAIN PITON (ADP)

## Canonical Domain Snapshot

**Artifact Classification:** Authority Domain Piton (ADP)  
**Protocol:** Enterprise Knowledge Overlay System (EKOS)  
**Verification:** Canonical validity governed exclusively by paired `.manifest.json`  

**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±0000  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  

---

## Domain Identity

```yaml
authority_domain_id: <string>
domain_scope: Enterprise (EKOS)
overlay_protocol: EKOS
domain_label: <optional human-readable label>

parent_authority_domain_id: <optional string>
parent_authority_domain_fingerprint: <required if parent_authority_domain_id present>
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

## Governance Metadata (Non-Sensitive Only)

```yaml
steward_role: <e.g., "IT Security", "Engineering Enablement">
steward_contact: <optional routing alias; no personal emails>
governance_notes: <optional text>
```

This artifact MUST NOT contain proprietary enterprise knowledge. Enterprise knowledge belongs in configuration artifacts (LEKI) governed by this domain.  

## Inheritance Policy

```yaml
inheritance_enabled: true

# Override semantics:
# If absent, entries are overridable by default.
# If "Locked", downstream configurations MUST NOT override the entry.

default_override_policy: Allow
```

## Domain Scope Declaration

This ADP defines a governance boundary only. It does not contain operational LEOS or LEKI entries. It defines identity, hierarchy, and governance controls.  

--- END OF ADP ---

---

<a id="ekos-appendix-c-2"></a>

### C.2 — EKOS Configuration Artifact — Canonical Template (Authoritative)

# EKOS CONFIGURATION PITON (ECP)

## Canonical Configuration Snapshot

**Artifact Classification:** EKOS Configuration Piton (ECP)  
**Protocol:** Enterprise Knowledge Overlay System (EKOS)  
**Verification:** Canonical validity governed exclusively by paired `.manifest.json`  

**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±0000  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  

---

## Domain Binding (MUST)

```yaml
authority_domain_id: <string>
domain_scope: Enterprise (EKOS)
overlay_protocol: EKOS
authority_domain_fingerprint: sha256:<hex>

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
```

This artifact MAY contain LEOS and LEKI canonical entries as defined in Appendix B.  

## Canonical Entries

LEOS and LEKI entries MUST follow Appendix B templates.  
Entries MAY include `override_policy: Locked` to prevent downstream override when inheritance is active.  

--- BEGIN CONFIGURATION ENTRIES ---

*(Insert canonical LEOS/LEKI entry blocks here.)*

--- END CONFIGURATION ENTRIES ---

## Configuration Notes

This artifact may include enterprise workflow standards (LEOS) and enterprise knowledge (LEKI) subject to sensitivity tiers and EKOS context isolation rules.  

--- END OF EKOS CONFIGURATION PITON ---

---

<a id="ekos-appendix-c-3"></a>

### C.3 — Machine-Oriented Example (Non-Authoritative)

The following JSON structures are illustrative only.
Markdown canonical artifacts govern in case of conflict.  

#### Authority Domain (JSON Example)

```json
{
  "authority_domain_id": "org.example.root",
  "authority_domain_fingerprint": "sha256:abcdef123456...",
  "parent_authority_domain_id": null,
  "inheritance_enabled": true
}
```

#### Configuration (JSON Example)

```json
{
  "authority_domain_id": "org.example.root",
  "configuration_id": "core-v1",
  "configuration_version": "1.0.0",
  "configuration_fingerprint": "sha256:123456abcdef..."
}
```

Derived formats MUST preserve canonical field semantics.

---

--- End of Appendix C ---

---

--- END OF PROTOCOL CONTENT ---
