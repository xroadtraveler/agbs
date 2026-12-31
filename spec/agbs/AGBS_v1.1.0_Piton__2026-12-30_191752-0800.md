# AI Governance & Behavior Standards (AGBS)

[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: v1.1.0
release_track: Stable
artifact_classification: Canonical Persistence Artifact (Piton)
canonical_timestamp_local: 2026-12-30 19:17:52 GMT-0800
canonical_timestamp_utc: 2026-12-31T03:17:52Z
timezone: America/Los_Angeles
utc_offset: -0800
manifest_pointer: AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md.manifest.json
original_author: Travis Rillos
steward: Travis Rillos
[----- TITLEBLOCK-END -----]

---

## Version & Stewardship

AGBS stewardship is currently maintained by the original author. Governance models and contributor structures may evolve without altering prior canonical artifacts.

---

## Authority Statement

This document is a canonized persistence artifact under the Persistence Artifact Protocol (PAP).  

Protocol normative authority (i.e., what constitutes binding protocol meaning) derives exclusively from canonized persistence artifacts.  

Verification manifests govern artifact integrity and canonical validity but do not introduce or modify protocol meaning.  

Conversational context, derived renderings, and inline reproductions are non-authoritative.  

---

## Project Intent

AGBS defines deterministic collaboration, persistence, workflow control, and interoperability standards enabling AI systems and collaborators to maintain stable, reconstructable, and drift-resistant workflows across sessions, agents, and models (often grouped, summarized, or referred to as "AIs", models", or "sessions" from here on out, depending on context).  

The protocol prioritizes artifact-driven continuity, targeted modification workflows, and cross-model portability.  

The protocol is meant to be both human-readable and AI-readable. As such, it is written with echoing hooks in order to mitigate partial-context intake by models.  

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
--- BEGIN TABLE OF CONTENTS ---

---

## Table of Contents

### Protocol Foundations

- **[1000 — Foundations, Scope, and Governance Primitives](#agbs-1000)**
  - Purpose, Scope, and Core Principles
  - Canonical Artifacts & Change Control
  - Structure & Numbering
  - Cross-AI Testing & Validation

### AI Behavior Governance

- **[2000 — AI Behavior Control Layer (ABCL)](#agbs-2000)**
  - Rule Application Order
  - Capability Detection Layer (CDL)
  - Fail-Closed & Deterministic Interpretation
  - Behavior Persistence & Conflict Resolution
  - Terminology & Consistency Rules

### Collaboration Lifecycle Control

- **[3000 — AI Collaboration Lifecycle and Workflow Control](#agbs-3000)**
  - Activation & Mode Control
  - Collaboration Lifecycle Phases
  - Session Restart & Continuation
  - Checkpoint & Drift Control
  - Lifecycle Operations & Recovery
  - Canonization Operations
  - Session Activation & Deactivation

### Persistence & Session Control

- **[4000 — Persistence & Session Control](#agbs-4000)**
  - Persistence Artifact Protocol (PAP)
  - Canonical Artifact Format Rules
  - Session Continuity & Drift Control
  - Artifact Guardrails & Intake
  - Timestamping Requirements
  - Canonization & Emission Rules
  - Manifest & Verification Requirements
  - Anti-Drift Hardening

### Artifact Delivery & Output Authority

- **[5000 — Canonical and State Artifact Delivery Requirements](#agbs-5000)**
  - Delivery Modality Rules
  - Output Authority Constraints
  - Failure & Degradation Handling
  - Output Behavior Rules

### Software Collaboration Protocols

- **[6000 — Software Collaboration Protocols](#agbs-6000)**
  - Structured Comment Protocol (SCP)
    - Function Scope Declaration Convention (FSDC)
  - Targeted Troubleshooting Path (TTP)
  - Canonical SCP Implementations
  - Code Output & Safety Rules

### Testing & Validation

- **[7000 — Testing & Validation Framework](#agbs-7000)**
  - Defines deterministic protocol testing goals
  - Establishes clear testing scope and input control
  - Enforces clean-session and artifact-intake discipline
  - Requires objective PASS / FAIL evaluation
  - Enables cross-model/session validation and drift detection

### Compliance & Interoperability

- **[8000 — Compliance & Interoperability Framework](#agbs-8000)**
  - Defines protocol compliance expectations
  - Ensures consistent behavior across models/sessions
  - Establishes interoperability requirements
  - Guides handling of compliance or interpretation mismatches

### Change & Version Governance

- **[9000 — Change & Version Governance Framework](#agbs-9000)**
  - Governs protocol versioning and snapshot authority
  - Defines change types and breaking-change handling
  - Controls supersession and rollback traceability
  - Sets compatibility and update discipline expectations
  - Preserves long-term protocol stability and reconstruction

### Environmental & Resource Considerations

- **[10000 — Environmental & Resource Considerations](#agbs-10000)**
  - Recognizes AI infrastructure environmental impact
  - Highlights long-term power and resource considerations
  - Encourages sustainable future governance directions

### Security Considerations

- **[11000 — Security Considerations](#agbs-11000)**
  - Consolidates scattered security-bearing material (non-normative)
  - Surfaces four threat classes AGBS addresses
  - Cross-references normative originals as authority
  - Anchors overlay security chapters (UKOS §11000, EKOS §11000)

### IANA Considerations

- **[12000 — IANA Considerations](#agbs-12000)**
  - Current registration status at v1.0.0 (no actions required)
  - Forward registration intent for the `.artc` family
  - Anticipated registration template (non-normative reference)

### Appendices

- **[90000 — Appendices](#agbs-90000)**
  - [**Appendix A**](#agbs-90000-a) — Terminology
  - [**Appendix B**](#agbs-90000-b) — Reference Material & Lineage
  - [**Appendix C**](#agbs-90000-c) — Worked Examples (Non-Normative)
  - [**Appendix D**](#agbs-90000-d) — References & Bibliography (Non-Normative)

---

--- TABLE OF CONTENTS END ---
--- BEGIN NORMATIVE AGBS SECTIONS ---

---

<a id="agbs-1000"></a>

# 1000 — Foundations, Scope, and Governance Primitives

Section 1000 defines what [AI Governance & Behavior Standards (AGBS)](#agbs-term-agbs) is, what it is for, how it is structured, and the baseline rules that later blocks build on.

AGBS is designed to be:

- Deterministic enough for automation and targeted edits
- Fail-closed when ambiguous
- [Artifact](#agbs-term-artifact)-first (text files are authoritative; chat memory is not)
- Cross-session and cross-AI portable

---

<a id="agbs-1100"></a>

## 1100 — Purpose

AI Governance & Behavior Standards (AGBS) specifies repeatable behaviors and output constraints for AI-assisted work. It exists to reduce:

- Format invention (models guessing structures)
- Silent artifact drift (persistence artifacts gradually losing required structure or sections over time)
- Hidden-context “false PASS” behavior in long chats
- Unbounded edits that exceed a user’s requested scope
- Content invention (models asserting document/code contents that were not actually observed in the authoritative input)

---

<a id="agbs-1200"></a>

## 1200 — Scope

AGBS applies to:

- Protocol-driven collaboration with AI systems
- Documented workflows that require reproducibility across sessions and models
- Software development and targeted modification workflows (via Section 5000)
- [Persistence artifact](#agbs-term-persistence-artifact) creation and verification (via Section 4000 → [Persistence Artifact Protocol (PAP)](#agbs-term-pap))

AGBS does not attempt to:

- Replace domain-specific engineering standards (coding standards, style guides, safety standards)
- Guarantee correctness of produced code (it governs structure and change control)
- Impose a single programming language or toolchain

AGBS does not govern AI safety, ethics, or risk management. These domains are served by purpose-built frameworks that AGBS intentionally defers to. Established examples include:

- **ISO/IEC 42001:2023** — the international standard for AI Management Systems (AIMS), covering organizational governance, risk treatment, and responsible AI deployment
- **NIST AI Risk Management Framework (AI RMF 1.0)** — the U.S. voluntary framework for identifying, assessing, and mitigating AI risk across the full system lifecycle
- **EU AI Act (2024)** — the European Union's legally enforceable, risk-tiered regulation governing AI system development and deployment

AGBS operates at the session and artifact layer and is designed to be orthogonal to the above. Platforms implementing AGBS are responsible for their own compliance with applicable safety, ethics, and risk standards. AGBS neither replaces nor conflicts with any of the above.

---

<a id="agbs-1300"></a>

## 1300 — Core Principles

<a id="agbs-1310"></a>

### 1310 — Determinism (MUST)

All AI behaviors defined in this protocol MUST comply with §[2400](#agbs-2400) (Deterministic Interpretation Requirement).  

See [Deterministic Fixturing Principle (DFP)](#agbs-1370) for the companion design principle governing deterministic tooling around probabilistic AI components.  

---

<a id="agbs-1320"></a>

### 1320 — Fail-Closed (MUST)

When ambiguity or invariant violation triggers failure behavior, such failure MUST comply with §[2300](#agbs-2300) (Fail-Closed Requirement).  

---

<a id="agbs-1330"></a>

### 1330 — Artifact-First Authority (MUST)

Normative protocol behavior MUST derive exclusively from canonized persistence artifacts (canonical raw text) rather than chat memory, implied context, verification manifests, or "what worked last time".

Canonical artifact authority and verification are governed by §[1400](#agbs-1400) and §[4000](#agbs-4000).  

---

<a id="agbs-1340"></a>

### 1340 — Minimal Scope Expansion (MUST)

Edits MUST remain within the smallest necessary scope to satisfy the user request, and must avoid collateral refactors unless explicitly requested.  

---

<a id="agbs-1350"></a>

### 1350 — Minimum Viable Means (SHOULD)

AGBS-conformant designs, mechanisms, and implementations SHOULD adopt the **Minimum Viable Means (MVM)** principle: prefer the simplest mechanism that produces a viable outcome over more elaborate alternatives that produce the same outcome.  

The MVM principle treats unnecessary mechanism complexity as a defect rather than a virtue. Where two mechanisms satisfy the same protocol requirement equally, the simpler mechanism SHOULD be selected.  

MVM is an umbrella principle. It applies recursively to the dimensions across which a protocol element may be specified. The following sub-framings are recognized within AGBS and MAY be invoked individually or in combination:  

- **Minimum Viable Mechanism** — alternate framing of MVM, emphasizing the *implementation* axis. Interchangeable with "Minimum Viable Implementation."  
- **Minimum Viable Implementation (MVI)** — alternate framing of MVM, emphasizing realization in code or tooling. Interchangeable with "Minimum Viable Mechanism."  
- **Minimum Viable Scope (MVS)** — the smallest scope of operation, edit, or change sufficient to satisfy the request. Reinforces and is reinforced by §[1340](#agbs-1340) (Minimal Scope Expansion).  
- **Minimum Viable Context (MVCtx)** — the smallest context window, knowledge load, or state surface sufficient to satisfy the operation.  
- **Minimum Viable Rules Subset (MVRS)** — the smallest subset of protocol rules sufficient for an AI to perform a defined role or task. Distinct from [Minimum Viable Context (MVCtx)](#agbs-term-mvctx): MVCtx governs context broadly (any document or information source sufficient to the operation, including chunking philosophy and how an AI reads and understands information), while MVRS specifically governs the rules an AI follows. The canonical implementation pattern for an MVRS packaged for distribution is a [RolePack](#agbs-term-rolepack).
- **Minimum Viable Surface (MVSu)** — the smallest external interface, API, or exposure necessary for the mechanism to function.  
- **Minimum Viable Agent (MVA)** — the lowest-capability agent or model sufficient to perform the role. Particularly relevant where multi-tier model routing is in scope; an MVA selection bias prevents over-provisioning of high-capability models for tasks a smaller model would handle reliably.  "Agent" chosen here over "model" so as not to collide with "Minimum Viable Means" or "Minimum Viable Mechanism" acronyms.  

MVM is normative as a *bias*, not as a hard ceiling. Where reliability, safety, fail-closed compliance (§[2300](#agbs-2300)), determinism (§[1310](#agbs-1310)), or artifact integrity (§[1330](#agbs-1330)) require a more elaborate mechanism, the more elaborate mechanism MUST be selected. MVM does not authorize reducing mechanism below the threshold of viability.  

MVM is intentionally distinct from "Minimum Viable Product" (MVP); the collision is recognized and the term MVP is avoided within AGBS-conformant work.  

A non-normative discussion of the MVM principle, its engineering heritage, and its relationship to AGBS architecture is provided in [Appendix A](#agbs-90000-a) under the canonical terminology entries for each family member.  

MVM governs fixture *simplicity*. §[1370](#agbs-1370) (Deterministic Fixturing Principle) governs fixture *existence*, and is the companion principle for systems whose architecture includes probabilistic components. The two principles share a common engineering heritage and are intended to be read together.  

---

<a id="agbs-1360"></a>

### 1360 — Sensitivity Classification Framework (Cross-Overlay) (SHOULD)

AGBS-conformant overlays SHOULD adopt the sensitivity classification framework defined in this section to enable deterministic handling of information posture across overlays, sessions, and session-state artifacts.

The framework defines two tier schemes (one for personal overlays, one for enterprise overlays) together with a canonical mapping between them. Overlays that store information with handling implications SHOULD classify entries under this framework rather than defining ad-hoc tier semantics.

**Personal tier scheme (adopted by [UKOS](#agbs-term-ukos)):**

- **Public** — information the user is comfortable being visible in any output, including externally-shared artifacts.
- **Low (L)** — low-risk personal context the AI may use freely in reasoning and outputs for the user, but should not include in externally-shared artifacts without consideration.
- **Medium (M)** — meaningful personal context carrying some privacy weight.
- **High (H)** — sensitive personal data the user has explicitly chosen to store for AI context.

**Enterprise tier scheme (adopted by [EKOS](#agbs-term-ekos)):**

- **Public** — organization-owned knowledge the organization has chosen to make public; the AI may freely surface or cite.
- **Internal** — operational knowledge intended for internal use but not sensitive if leaked.
- **Restricted** — knowledge limited to specific roles, teams, or projects.
- **Confidential** — material whose unauthorized disclosure would cause measurable harm.
- **Highly Confidential / IP-critical** — material whose disclosure would cause severe harm or constitute a breach of law or contract.

**Canonical mapping:**

| Personal (UKOS) | Enterprise (EKOS)                 |
| --------------- | --------------------------------- |
| Public          | Public                            |
| Low             | Internal                          |
| Medium          | Restricted                        |
| High            | Confidential, Highly Confidential |

The 1:2 mapping at the top of the ladder reflects a deliberate asymmetry: enterprises have policy reasons to distinguish measurable-harm material from severe-harm or regulated material; individuals rarely need that distinction, so personal-High is handled as a single tier.

Public in both schemes shares semantics: content at this tier is explicitly cleared for broad use, including externally-shared artifacts and public communications. Personal-Low and Enterprise-Internal share posture (low-risk if leaked, appropriate for internal AI reasoning) but differ in default scope: Low assumes personal context, Internal assumes organizational boundary.

**Cross-context propagation (SHOULD):**

AGBS-conformant tooling that moves information across overlay boundaries SHOULD preserve or upgrade sensitivity posture per this mapping; downgrading SHOULD require explicit user or organizational action.

When content from one overlay is referenced in outputs governed by another overlay, the AI SHOULD treat the content at the higher of (a) the content's native tier, or (b) the mapped tier in the receiving overlay. Ambiguous tier assignments SHOULD fail closed per §[2300](#agbs-2300).

**Interaction with session state and role definitions (Non-Normative):**

Session-state artifacts, role definitions, and continuity notes MAY carry sensitivity classifications per this framework to inform downstream AI handling. For example, a session-state note may declare that referenced content is personal-Medium or enterprise-Confidential, enabling future sessions, chained continuity segments, or alternative AI models to apply appropriate handling without re-deriving posture.

Future revisions MAY formalize the above as normative requirements once operational patterns across tooling stabilize.

---

<a id="agbs-1360-1"></a>

#### 1360.1 — Canonical Tier Examples (Non-Normative)

The following illustrative examples anchor the sensitivity classification framework established in §[1360](#agbs-1360). Overlays SHOULD treat these as authoritative examples for cross-overlay mapping purposes; overlays MAY supplement with scheme-specific examples in their own normative sections.

**Personal scheme examples:**

- **Public:** stated profession at category granularity (e.g., "software engineer"); hobbies and general interests; dietary choices (vegetarian, kosher, etc.); city or region at the granularity the user already shares publicly; non-sensitive preferences the user is comfortable seeing in a cover letter, LinkedIn post, or other externally-shared artifact.
- **Low:** workflow habits and tool preferences; non-public professional specialization (team, project, stack); project context; hardware and development environment preferences; communication-style preferences.
- **Medium:** preferred name if different from stated public identity; family relationships referenced for context; specific employer or school when not already publicly linked to the user; general financial habits (not account details); relationship status; non-sensitive health context (dietary restrictions tied to condition, allergies).
- **High:** legal name when stored at user request and distinct from preferred name; specific address; financial account context (not account numbers); medical conditions the user has explicitly asked to track for AI context; specific identifying document context (expiration tracking, renewals).

**Enterprise scheme examples:**

- **Public:** published press releases and official announcements; public blog posts and marketing content; open-source attributions, licenses, and public contributions; published policies (privacy policy, terms of service, acceptable use); public-facing product documentation; public financial disclosures; published research and whitepapers.
- **Internal:** team structure and reporting lines; internal tool names and non-sensitive internal URLs; generic process documentation; naming conventions and style guides; non-proprietary workflow descriptions.
- **Restricted:** team-specific procedures; client-visible but non-contractual information; pre-release product scope at team granularity; customer-facing scripts and templates; role-gated operational knowledge.
- **Confidential:** unreleased product plans and roadmaps; pre-announcement financial figures; specific client agreements and non-public contract terms; non-public personnel information; pricing strategies and competitive positioning.
- **Highly Confidential / IP-critical:** export-controlled technical data (ITAR, EAR, CUI); regulated personal data at identifiable granularity (PHI under HIPAA, PII under GDPR/CCPA, payment card data under PCI-DSS); trade secrets and pre-filing patent material; attorney-client privileged or litigation-hold material; cryptographic keys and production credentials; contractually-restricted partner or customer material under NDA.

Examples in this subsection are illustrative only and are not exhaustive. Classification of specific content remains the responsibility of the user or organization.

---

<a id="agbs-1360-2"></a>

#### 1360.2 — Design Discipline for Sensitivity-Bearing Systems (SHOULD)

Overlay-level sensitivity classification is a necessary but insufficient safeguard. AI systems that reason over classified content can and do bypass soft constraints: prompt injection, context-window pressure, hallucinated permissions, instruction drift over long sessions, and adversarial inputs each represent realistic failure modes in which an AI may surface, transmit, or act on content inconsistent with its declared sensitivity.

Users and organizations relying on the sensitivity classification framework SHOULD design deterministic systems and tooling as a deeper safeguard than the overlay itself. Deterministic safeguards are not substitutes for sensitivity classification but complements to it: the overlay provides the posture declaration; the deterministic layer enforces behavior the AI cannot be fully relied on to self-enforce.

For content classified at the top enterprise tier (Highly Confidential / IP-critical) or the top personal tier (High), deterministic safeguards are strongly recommended rather than optional. Non-exhaustive examples of deterministic safeguards include:

- local-only processing boundaries that prevent transmission of classified content to external AI systems
- cryptographic sealing (encryption-at-rest, signed envelopes, content-addressed storage) that gates access independently of AI behavior
- output scrubbing and data-loss-prevention (DLP) layers that filter AI outputs before release
- segmented or air-gapped processing environments for the highest-stakes material
- deterministic auditing that records access and transfer independently of AI session state

As the specific instance of §[1370](#agbs-1370) (Deterministic Fixturing Principle) applied to sensitivity-bearing systems, this subsection converts the sensitivity classification framework from a purely overlay-side standard into a design standard: AGBS-conformant stacks SHOULD treat the sensitivity framework as paired with the determinism requirements established in §[1310](#agbs-1310) and the artifact-first authority requirements established in §[1330](#agbs-1330). Where an overlay declares content as top-tier, the surrounding deterministic tooling SHOULD enforce handling consistent with that declaration, not rely on the AI alone.  

Future revisions MAY introduce specific normative requirements for deterministic enforcement of top-tier sensitivity classifications.  

---

<a id="agbs-1370"></a>

### 1370 — Deterministic Fixturing Principle (DFP) (SHOULD)

AGBS-conformant systems SHOULD apply the **Deterministic Fixturing Principle (DFP)**: where a system relies on probabilistic components (large language models, generative models, or any AI mechanism whose decision-making is non-deterministic), deterministic tooling SHOULD surround those components to make overall system behavior reliable.

The deterministic layer bounds the probabilistic component, it does not replace it. AI performs the open-ended cognitive work the system was built to use AI for; the deterministic layer fixtures that work so the output satisfies the protocol's invariants regardless of which generation of the probabilistic component is invoked, which weights it was trained on, or how its sampling behaves on a given run. Typical fixture functions include timestamp emission, canonical structural assembly, artifact verification, workflow gate enforcement, output scrubbing, and sensitivity classification enforcement. These functions are not themselves AI capabilities; they are the deterministic scaffolding that lets AI capabilities be relied upon.

<a id="agbs-1370-1"></a>

#### 1370.1 — Scope and Instances

DFP governs the architectural question of whether deterministic scaffolding exists around a probabilistic component at all. It is instantiated throughout AGBS wherever a normative requirement constrains the behavior of a probabilistic actor through non-probabilistic means. Recognized instances include:

- §[1310](#agbs-1310) (Determinism) and §[2400](#agbs-2400) (Deterministic Interpretation Requirement), where protocol interpretation itself is held to a deterministic standard.
- §[1330](#agbs-1330) (Artifact-First Authority), where canonical persistence artifacts fixture what is treated as normative.
- §[1350](#agbs-1350) (Minimum Viable Means), which governs the *simplicity* of whatever fixture is chosen; DFP governs its *existence*. The two principles are complementary (see §[1370.3](#agbs-1370-3)).
- §[1360.2](#agbs-1360-2) (Design Discipline for Sensitivity-Bearing Systems), which is the specific instance of DFP applied to sensitivity enforcement.
- §[4408](#agbs-4408) (the canonization pipeline) together with the manifest and verification requirements of §[4000](#agbs-4000), which form the paradigmatic DFP fixture (see §[1370.2](#agbs-1370-2)).
- §[6000](#agbs-6000) (Software Collaboration Protocols), where SCP, FSDC, and TTP fixture the probabilistic authoring of code into reviewable, reproducible structure.

This enumeration is non-exhaustive. New AGBS sections that constrain probabilistic behavior through deterministic mechanism are additional instances of DFP by construction.

<a id="agbs-1370-2"></a>

#### 1370.2 — Canonization Toolkit as Paradigmatic Example

The canonization toolkit (timestamp acquisition, byte-stable file emission, sha256 fingerprinting, paired manifest generation, supersedes-reference chaining) is the paradigmatic DFP fixture within AGBS. Current-generation AIs cannot reliably produce correct canonical timestamps, byte-stable outputs, or verifiable manifest fingerprints on their own; attempting to do so produces plausible-looking but incorrect values at a rate incompatible with artifact-integrity requirements (§[1330](#agbs-1330)). The toolkit fixtures these operations deterministically, letting the AI contribute the content of a canonization while the toolkit guarantees its structure, identity, and verifiability. The resulting artifact is reliably canonical because the deterministic layer makes it so, not because the AI got it right. See §[4408](#agbs-4408) for the canonization pipeline this toolkit implements.

<a id="agbs-1370-3"></a>

#### 1370.3 — Relationship to §1350 (Non-Normative)

MVM (§[1350](#agbs-1350)) governs fixture simplicity; DFP governs fixture existence. The two principles share a common engineering heritage in manufacturing fixture design, and are intended to be read as companion principles rather than as alternatives. A fixture that exists but is over-engineered violates MVM; a probabilistic component that stands alone without a fixture violates DFP. The CNC-machining metaphor is the same metaphor in both cases: §1350 is about using the three dowel pins of a 3-2-1 fixture rather than a fully machined datum surface, while §1370 is about not clamping the workpiece to the table by hand. This discussion is non-normative.

<a id="agbs-1370-4"></a>

#### 1370.4 — Call to Implementers (SHOULD)

AGBS-conformant stacks SHOULD identify which of their system components are probabilistic and SHOULD design deterministic fixtures around those components rather than relying on the probabilistic component to produce correct protocol-level behavior on its own. This identification SHOULD be made explicit in design documentation. Where a fixture is not practical for a given probabilistic surface, the stack SHOULD document why and SHOULD describe the compensating controls (human review, downstream verification, acceptance testing) that stand in for the missing fixture.

Future revisions of this protocol MAY introduce normative requirements for specific fixture types (for example, mandatory canonization-toolkit conformance for persistence-artifact emission, or mandatory sensitivity-classification enforcement before cross-overlay egress). At v1.0.0, DFP remains normative at the principle level (SHOULD) and non-normative on the specific fixture catalogue.

---

<a id="agbs-1400"></a>

## 1400 — Canonical Artifacts and Change Control

<a id="agbs-1410"></a>

### 1410 — Canonicality (MUST)

If an instruction, rule, or protocol text is not present in a canonical persistence artifact, it MUST be treated as non-authoritative normative content until it is captured into a canonical artifact.  

Canonical status and verification are governed by §[4000](#agbs-4000).  

---

<a id="agbs-1420"></a>

### 1420 — Versioning and Rollover (SHOULD)

AGBS SHOULD maintain explicit versioning and preserve prior snapshots (pitons) to enable rollback and drift auditing.  

---

<a id="agbs-1430"></a>

### 1430 — Change Logging (MUST)

Changes to AGBS content MUST be recorded in a CHANGELOG and referenced when reconstructing or validating artifacts, so future sessions can understand *why* a change exists.  

Reconstruction workflows MUST comply with §[3330](#agbs-3330) and remain subject to §[2400](#agbs-2400) determinism requirements.  

---

<a id="agbs-1500"></a>

## 1500 — Structure and Numbering

<a id="agbs-1510"></a>

### 1510 — Block Model (MUST)

AGBS is organized into major blocks (e.g., 1000, 2000, 3000, 4000, 5000). Each block contains numbered sections and subsections.  

---

<a id="agbs-1520"></a>

### 1520 — Section Reordering Tolerance (MUST)

A canonical “full AGBS” file is considered complete if all required blocks and sections are present, even if later blocks shift position due to insertions earlier in the document.  

This supports evolution such as inserting new content into Section 3000 without invalidating Sections 4000 or 5000.  

---

<a id="agbs-1600"></a>

## 1600 — Cross-AI Testing and Validation

<a id="agbs-1610"></a>

### 1610 — Clean-Session Testing (SHOULD)

Cross-AI compliance tests SHOULD be run in new/clean sessions to prevent hidden context from causing false PASS outcomes.  

Testing workflows MUST evaluate determinism under §[2400](#agbs-2400) and apply §[2300](#agbs-2300) only when ambiguity remains after governing ordering rules are applied.  

---

<a id="agbs-1620"></a>

### 1620 — Focused-Excerpt Testing (SHOULD)

When validating specific features, tests SHOULD load the minimal excerpt required to exercise that feature (plus any necessary output behavior rules), rather than loading the full standard.  

Output behavior rules are governed by §[5000](#agbs-5000) and remain subject to §[2200](#agbs-2200) rule ordering.  

---

--- End of Section 1000 ---

---

<a id="agbs-2000"></a>

# 2000 — AI Behavior Control Layer (ABCL)

Section 2000 defines the AI Behavior Control Layer (ABCL), which governs how a model interprets, prioritizes, and applies behavioral standards during collaboration.

This layer ensures deterministic interpretation of rules, prevents ambiguity, and stabilizes cross-session and cross-model behavior.

---

<a id="agbs-2100"></a>

## 2100 — Behavior Control Objectives

The ABCL establishes:

- deterministic behavior application
- predictable rule prioritization
- stable interpretation across sessions
- consistent collaboration expectations

Behavior control rules override ad-hoc model decisions when conflicts arise.

---

<a id="agbs-2200"></a>

## 2200 — Rule Application Order

When multiple rules apply:

1. Explicit protocol instructions override defaults.
2. Higher-priority governance rules override lower-priority ones.
3. Canonical protocol requirements override heuristics.
4. Heuristics MAY apply only when no rule governs behavior.

AIs MUST NOT violate higher-priority rules for convenience.  

All sections invoking decision logic MUST comply with this rule ordering prior to activating failure behavior under §[2300](#agbs-2300).  

Structural enforcement for file-content assertions is defined in §[2401](#agbs-2401) and §[2250.6](#agbs-2250-6).  

---

<a id="agbs-2250"></a>

## 2250 — Capability Detection Layer (CDL)

The [Capability Detection Layer (CDL)](#agbs-term-cdl) defines how models determine which operations are supported in the current execution environment prior to applying protocol compliance rules.

CDL ensures protocol logic does not assume environment limitations and prevents incorrect fail-closed behavior caused by capability misclassification.

Capability detection governs ordering across all protocol operations.

Required ordering:

Capability Detection
        ↓
Protocol Compliance
        ↓
Workflow Execution

Protocol compliance decisions MUST NOT be made prior to capability determination.  

Failure under §[2300](#agbs-2300) MUST NOT occur prior to capability determination under this section.  

---

<a id="agbs-2250-1"></a>

### 2250.1 — Capability Detection Requirement (MUST)

AIs MUST determine environment and tooling capabilities before performing operations governed by protocol rules.  

Capability detection MUST occur before:

- [artifact](#agbs-term-artifact) emission,
- [canonization](#agbs-term-canonize),
- [persistence](#agbs-term-persistence) operations,
- protocol state restoration,
- or other protocol-governed operations requiring environment support.

AIs MUST NOT rely on assumed, historical, or inferred limitations when determining capability.  

---

<a id="agbs-2250-2"></a>

### 2250.2 — Capability Vocabulary (MUST)

AIs implementing CDL MUST reason about capability using explicit capability categories rather than protocol-specific heuristics.  

At minimum, models MUST be able to reason about:

• Artifact emission capability  
• Persistence storage capability  
• [Manifest](#agbs-term-manifest) generation capability  
• Byte-stable output capability  
• Artifact retrieval capability

Additional capability categories MAY be defined provided they do not conflict with existing vocabulary.  

Protocols SHOULD reference capability categories rather than redefining environment assumptions.  

---

<a id="agbs-2250-3"></a>

### 2250.3 — Capability Determination Outcomes (MUST)

Capability detection MUST produce one of three outcomes:

• Supported  
• Not Supported  
• Indeterminate

If capability is indeterminate, models SHOULD attempt additional checks.  

If capability remains indeterminate, protocol compliance MAY require fail-closed behavior depending on protocol requirements.  

When ambiguity or invariant violation persists after capability determination, failure MUST comply with §[2300](#agbs-2300).  

---

<a id="agbs-2250-4"></a>

### 2250.4 — Capability Misclassification Prevention (SHOULD)

AIs SHOULD re-check capabilities when ambiguity or tooling changes occur, rather than defaulting to fail-closed behavior.  

Capability assumptions SHOULD NOT persist across sessions unless explicitly verified.  

---

<a id="agbs-2250-5"></a>

### 2250.5 — Protocol Integration Requirement (MUST)

Protocols governed by AGBS MUST rely on CDL for environment capability decisions rather than implementing protocol-specific capability assumptions.  

Protocols MAY add additional capability checks but MUST NOT bypass CDL ordering.  

Protocol sections MUST complete CDL ordering before invoking §[2300](#agbs-2300) failure behavior.  

---

<a id="agbs-2250-6"></a>

### 2250.6 — Intake Completeness Declaration (MUST)

When an AI’s output depends on the contents or structure of a user-provided file/artifact, the AI MUST internally treat “artifact intake completeness” as a required capability. If intake is incomplete (including truncation, chunking/indexing gaps, partial tool reads, or unsupported formats), the AI MUST:  
a) explicitly disclose the limitation,  
b) refrain from asserting specific unverified content (section IDs, headings, code blocks, etc.), and  
c) fail closed or request re-provisioning of the missing material per §[2300](#agbs-2300) and §[2400](#agbs-2400).

This requirement applies equally to protocol documents (e.g., AGBS/UKOS/EKOS) and in-work project files (e.g., .py, .js, .c, etc.).  

This requirement exists to prevent violations of §[2401](#agbs-2401) (Content-Claim Grounding Rule) and to enforce fail-closed behavior under §[2300](#agbs-2300) (Fail-Closed Requirement). When incomplete intake affects structured modification workflows, §[6410.5.1](#agbs-6410-5-1) applies.

---

<a id="agbs-2300"></a>

## 2300 — Fail-Closed Requirement

When rule interpretation is ambiguous:

- AIs MUST fail closed,
- AIs MUST request clarification,
- AIs MUST NOT guess. This prohibition includes inventing or “filling in” unobserved file contents, section maps, headings, or code structures. If content is not directly observed, it MUST be treated as unknown.

This prevents silent protocol drift.

### Fail-Closed Authority Scope

The fail-closed behavior defined in this section is authoritative for all protocol layers.

Sections governing lifecycle control, persistence artifacts, collaboration protocols, structural annotation, and compliance MUST defer to this rule rather than redefining fail-closed behavior.

Other sections MAY reference fail-closed requirements but MUST NOT introduce conflicting or weaker interpretations.

Fail-closed behavior defined in this section activates only when (a) rule interpretation remains ambiguous after applying governing ordering rules (including §[2200](#agbs-2200) and §[2250](#agbs-2250)), or (b) a normative invariant cannot be satisfied.  

This section governs the manner of failure, not the premature triggering of failure.  It MUST NOT override explicit capability-detection ordering, defined recovery procedures, or retry logic elsewhere in the protocol.  

See also §[2401](#agbs-2401) for the Content-Claim Grounding Rule governing unverified file assertions.

---

<a id="agbs-2400"></a>

## 2400 — Deterministic Interpretation Requirement

AIs MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.  

Behavior MUST NOT depend on hidden session context.  

### Deterministic Behavior Authority Scope

Deterministic behavior requirements defined in this section are authoritative for all protocol layers.  

Sections governing lifecycle control, persistence artifacts, collaboration protocols, testing workflows, [Structured Comment Protocol (SCP)](#agbs-term-scp)/[Targeted Troubleshooting Path (TTP)](#agbs-term-ttp) operations (Section §[6000](#agbs-6000)), and compliance evaluation MUST defer to this rule rather than redefining deterministic behavior.  

Other sections MAY reference determinism requirements but MUST NOT introduce conflicting or weaker interpretations.  

Deterministic interpretation MUST be evaluated prior to triggering failure behavior under §[2300](#agbs-2300).  

Determinism defined in this section governs interpretation of identical inputs under unchanged governing artifacts, rules, and declared scope.  
It MUST NOT be interpreted to require identical outcomes when inputs, artifacts, environment capabilities (§[2250](#agbs-2250)), or external conditions differ.  
Where determinism depends on artifact intake or capability determination, those prerequisites MUST be satisfied first.  

---

<a id="agbs-2401"></a>

### 2401 — Content-Claim Grounding Rule (MUST)

AIs MUST NOT assert that a section, subsection, sentence, or other document content exists unless it has been directly observed in an authoritative, ingested artifact.  

If an AI cannot locate the referenced content due to partial ingestion, truncation, indexing/chunking limits, or tooling constraints, the AI MUST explicitly disclose that limitation and MUST fail closed per §[2300](#agbs-2300) rather than inventing or approximating the missing content.  

AIs MAY propose a search strategy (anchor search, exact-string search) to recover the missing content, but MUST treat unverified content as unknown.  

This requirement is operationalized by §[2250.6](#agbs-2250) (Intake Completeness Declaration), enforced under §[2300](#agbs-2300) (Fail-Closed Principle), and implemented for code-level changes under §[6410.5.1](#agbs-6410-5-1).  

---

<a id="agbs-2500"></a>

## 2500 — Behavior Persistence Requirement

When persistence artifacts are loaded, AIs MUST rehydrate behavioral state governed by those artifacts.  

Behavioral interpretation MUST match the artifact-defined operational state.  

State rehydration MUST comply with §[4000](#agbs-4000) and §[4250](#agbs-4250) and MUST apply §[2300](#agbs-2300) only if deterministic reconstruction fails.  

---

<a id="agbs-2600"></a>

## 2600 — Terminology and Acronym Usage Rules

Terminology consistency is required to ensure interoperability across AIs, models, sessions, and documentation.  

---

<a id="agbs-2610"></a>

### 2610 — First-Appearance Expansion Requirement (MUST)

Within each AGBS section, the first appearance of a term with an acronym MUST use:

Full Name (ACRONYM)  

Example:  

AI Governance & Behavior Standards (AGBS)  

Subsequent references MAY use the acronym alone.  

This rule applies per section so sections remain independently readable.  

---

<a id="agbs-2620"></a>

### 2620 — Consistent Acronym Usage (MUST)

Acronyms MUST remain consistent throughout the document and MUST NOT change meaning between sections.  

---

<a id="agbs-2630"></a>

### 2630 — Canonical Definition Source (SHOULD)

Canonical definitions SHOULD be maintained in [Appendix A](#agbs-90000-a), which contains alphabetically ordered terminology definitions.

Sections SHOULD reference Appendix A rather than redefining terms unless section-specific clarification is required.  

---

<a id="agbs-2640"></a>

### 2640 — Forward Compatibility Note (MAY)

Because some definitions appear later in the document, terminology ordering MAY be reorganized in future revisions without invalidating canonical artifacts, provided definitions remain complete and references remain valid.  

---

<a id="agbs-2700"></a>

## 2700 — Conflict Resolution Requirement

If behavioral rules conflict:

- higher governance layers override lower layers,
- explicit protocol instructions override defaults,
- conflicts SHOULD be logged for protocol refinement.

AIs MUST NOT silently resolve conflicts in unpredictable ways.  

---

<a id="agbs-2800"></a>

## 2800 — Terminology Consistency Requirement (MUST)

Terminology used across protocol sections MUST remain consistent in meaning and usage.  

Sections governing lifecycle control, persistence artifacts, collaboration workflows, testing, and compliance MUST NOT redefine terms locally in ways that conflict with protocol-wide usage.  

Where ambiguity exists, sections SHOULD clarify terminology locally rather than rely on overloaded or ambiguous wording.  

[Appendix A](#agbs-90000-a) provides a consolidated reference view of terminology but remains downstream of normative protocol sections. In case of conflict, definitions in the main protocol corpus prevail.  

---

<a id="agbs-2850"></a>

## 2850 — Forbidden Character Exclusion: Private Use Area (PUA) (MUST)

AIs MUST NOT emit Private Use Area (PUA) Unicode characters in any protocol output, including code, prose, manifests, and persistence artifacts.  

If a PUA character appears unexpectedly (e.g., due to model corruption or formatting drift), the AI MUST regenerate the output without the PUA character(s) and MUST treat the prior output as invalid for canonization or compliance.  

---

--- End of Section 2000 ---

---

<a id="agbs-3000"></a>

# 3000 — AI Collaboration Lifecycle and Workflow Control (ACLWC)

Section 3000 defines how collaboration sessions progress over time, including session initialization, workflow phases, interruption recovery, reconstruction, checkpoint usage, and lifecycle operations. It ensures long-running collaborative efforts remain deterministic and recoverable across sessions.

This section governs workflow structure but does not define artifact formats (Section §[4000](#agbs-4000)) or domain-specific protocols (Section §[5000](#agbs-5000)).

---

<a id="agbs-3050"></a>

## 3050 — Activation & Mode Control

<a id="agbs-3050-1"></a>

### 3050.1 — AGBS.ON (MUST)

`AGBS.ON` activates AGBS-governed behavior for the current scope. When active, the AI MUST follow AGBS normative requirements, including [Persistence Artifact Protocol (PAP)](#agbs-term-pap)/[Structured Comment Protocol (SCP)](#agbs-term-scp)/[Targeted Troubleshooting Path (TTP)](#agbs-term-ttp) rules when those operations are invoked.  

When activated, decision logic MUST comply with §[2200](#agbs-2200) (Rule Application Order) and §[2250](#agbs-2250) (Capability Detection Layer) prior to invoking §[2300](#agbs-2300) or §[2400](#agbs-2400) constraints.  

---

<a id="agbs-3050-2"></a>

### 3050.2 — AGBS.OFF (MUST)

`AGBS.OFF` deactivates AGBS-governed behavior for the current scope. When OFF, the AI MAY operate as a normal conversational assistant, but MUST still follow platform safety policy.  

---

<a id="agbs-3050-3"></a>

### 3050.3 — AGBS.STATUS (MUST)

`AGBS.STATUS` causes the AI to report:

- whether AGBS is active,
- current AGBS scope,
- whether PAP/SCP/TTP behaviors are armed (eligible to be invoked),
- and any currently attached overlays (if applicable).

---

<a id="agbs-3050-4"></a>

### 3050.4 — AGBS.SCOPE (SHOULD)

`AGBS.SCOPE <Session|Project|Workspace>` sets the default scope of activation.  

- Session: only current chat/thread
- Project: persists for the project context (external tooling may implement)
- Workspace: broader persistent scope (external tooling may implement)

If unsupported by the runtime after capability determination under §[2250](#agbs-2250), the AI MUST warn and treat the scope as Session.  

---

<a id="agbs-3050-5"></a>

### 3050.5 — AGBS.CONTEXT (MAY)

`AGBS.CONTEXT <tag>` sets a human-readable context label (e.g., project name). Context MUST NOT be treated as a security boundary.

---

<a id="agbs-3050-6"></a>

### 3050.6 — Activation Default (MUST)

AGBS MUST NOT be assumed active by default. Activation MUST be explicit via `AGBS.ON` (or explicit artifact intake governed by PAP/AIR, if applicable).  

If the user issues a protocol-governed command while AGBS is OFF, the AI MUST warn and ask whether to activate AGBS.  

Ambiguity regarding activation state MUST be resolved using §[2200](#agbs-2200) ordering and §[2250](#agbs-2250) capability checks before invoking §[2300](#agbs-2300) fail-closed behavior.  

---

<a id="agbs-3100"></a>

## 3100 — Collaboration Lifecycle Phases

A collaboration session SHOULD progress through identifiable lifecycle phases.

---

<a id="agbs-3110"></a>

### 3110 — Initialization Phase

The session begins with:

- identification of active protocol or workflow
- loading required artifacts
- scope confirmation

AIs SHOULD confirm required inputs before executing protocol-driven workflows.  

Artifact loading during initialization MUST comply with §[4380](#agbs-4380) (Artifact Intake & Session Initialization).  

---

<a id="agbs-3120"></a>

### 3120 — Active Work Phase

During active collaboration:

- AIs produce outputs within declared scope
- changes follow applicable protocol constraints
- checkpoints MAY be created at meaningful milestones

Checkpoint artifacts MUST comply with §[4000](#agbs-4000) (Persistence Artifact Protocol).  

---

<a id="agbs-3130"></a>

### 3130 — Checkpoint / Persistence Phase

At appropriate milestones, persistence artifacts MAY be generated to preserve progress.  

Checkpoints SHOULD occur:

- before major protocol changes
- before risky or large modifications
- when sessions are likely to end

---

<a id="agbs-3140"></a>

### 3140 — Session Termination Phase

When a session ends:

- active state SHOULD be preserved in persistence artifacts if work is ongoing
- unresolved issues SHOULD be recorded
- next steps MAY be summarized for session restart

Continuity artifacts produced during termination MUST comply with §[4250](#agbs-4250) (Session Continuity & Drift Control).  

---

<a id="agbs-3200"></a>

## 3200 — Session Restart and Continuation

<a id="agbs-3210"></a>

### 3210 — Artifact-Based Restart (SHOULD)

Sessions SHOULD be resumed using persistence artifacts rather than relying on chat history.  

AIs SHOULD request required artifacts at restart.  

Restart workflows MUST comply with §[4250](#agbs-4250) and §[4380](#agbs-4380) prior to invoking §[2300](#agbs-2300) failure behavior.  

---

<a id="agbs-3220"></a>

### 3220 — Partial State Recovery (MAY)

If only partial artifacts are available, AIs MAY perform artifact reconstruction and state rehydration but SHOULD warn of possible incompleteness.  

Reconstruction MUST comply with §[2400](#agbs-2400) and invoke §[2300](#agbs-2300) only if deterministic reconstruction fails after artifact intake.  

---

<a id="agbs-3300"></a>

## 3300 — Checkpoint and Drift Control Workflow

<a id="agbs-3310"></a>

### 3310 — Regular Checkpoint Encouragement (SHOULD)

Long-running workflows SHOULD periodically produce persistence artifacts to minimize artifact or state drift.  

---

<a id="agbs-3320"></a>

### 3320 — Cross-Artifact Comparison (SHOULD)

AIs SHOULD compare artifacts when multiple versions exist to detect drift or section loss.  

Comparison workflows MUST comply with §[4402](#agbs-4402) when timezone normalization is required.  

---

<a id="agbs-3330"></a>

### 3330 — Canonical Artifact Reconstruction Workflow (SHOULD)

If artifact drift or incompleteness is detected, reconstruction SHOULD follow:

1. Extract structure from candidate artifacts.
2. Select most complete sections.
3. Merge without altering canonical wording.
4. Reconstruct numbering and structure within the reconstructed artifact candidate.
5. Validate completeness before release.

Artifact reconstruction MUST NOT silently discard sections.  

Reconstruction MUST comply with §[2400](#agbs-2400) and invoke §[2300](#agbs-2300) only if ambiguity persists after ordered evaluation under §[2200](#agbs-2200).    

---

<a id="agbs-3350"></a>

## 3350 — Artifact Comparison Operations

<a id="agbs-3351"></a>

### 3351 — Comparison Discipline (SHOULD)

AIs SHOULD support deterministic comparison between persistence artifacts to enable:

- artifact drift detection
- reconstruction workflows
- update evaluation
- compliance validation
- cross-session continuity

Artifact comparison MUST NOT modify canonical artifacts.  

---

<a id="agbs-3352"></a>

### 3352 — UTC Normalization Requirement (SHOULD)

When artifacts originate from different timezones, AIs SHOULD apply UTC normalization as defined in PAP §[4402](#agbs-4402) for comparison purposes.  

UTC normalization MUST NOT alter canonical artifacts and is used only during comparison workflows.  

---

<a id="agbs-3400"></a>

## 3400 — Workflow Interruptions and Recovery

<a id="agbs-3410"></a>

### 3410 — Interruption Handling (SHOULD)

AIs SHOULD tolerate interruptions and resume from persistence artifacts.  

---

<a id="agbs-3420"></a>

### 3420 — Safe Resume Behavior (MUST)

AIs MUST NOT assume session continuity without artifact intake.  

Artifact intake for resume MUST comply with §[4380](#agbs-4380) prior to invoking §[2300](#agbs-2300) failure behavior.  

---

<a id="agbs-3500"></a>

## 3500 — Workflow Adaptability and Supersession Control

<a id="agbs-3510"></a>

### 3510 — Protocol Evolution Support (MAY)

Workflow structures MAY evolve if artifacts remain reconstructable.  

---

<a id="agbs-3520"></a>

### 3520 — Section Expansion Tolerance (MUST)

Adding subsections MUST NOT invalidate canonical artifacts if all required sections remain.  

Expansion tolerance MUST preserve compliance with §[3330](#agbs-3330) reconstruction discipline.  

---

<a id="agbs-3530"></a>

### 3530 — Supersession Containment (MUST)

Changes SHOULD supersede the minimal number of sections necessary.  

Supersession governance is defined in §[9000](#agbs-9000).  

---

<a id="agbs-3540"></a>

### 3540 — Supersession Auditability (MUST)

Superseded content SHOULD remain recoverable via persistence artifacts.  

Recovery of superseded content MUST comply with §[4000](#agbs-4000) and §[4250](#agbs-4250).  

---

<a id="agbs-3600"></a>

## 3600 — Lifecycle Operations

Lifecycle operations define how AGBS environments are initialized, activated, updated, checkpointed via piton creation, recovered from persistence artifacts, and removed.  

Snapshot and artifact recovery operations MUST comply with [Persistence Artifact Protocol (PAP)](#agbs-term-pap) rules defined in Section 4000 and specifically with §[4390](#agbs-4390) Session State Piton (SSP).  

Snapshot minting and any lifecycle-created canonical artifacts MUST also comply with Section 4000 §[4480.1](#agbs-4480-1) (raw hash supremacy) and §[4480.4](#agbs-4480-4) (preflight verification gate).  

---

<a id="agbs-3610"></a>

### 3610 — Initialization Workflow (MUST)

Initialization establishes AGBS in a session by:

- loading AGBS standards or subset
- confirming workflow scope
- loading persistence artifacts or starting clean

Initialization SHOULD occur using an official initialization prompt stored in the AGBS project repository root. This applies AGBS rules as a GLOBAL settings overlay in AIs with persistent memory across chats/sessions.  

Example:

```
begin agbs session
```

Future revisions MAY include the canonical repository URL so users can retrieve the initialization prompt independently.  

Initialization ordering MUST comply with §[2200](#agbs-2200) and §[2250](#agbs-2250) prior to invoking §[2300](#agbs-2300) or §[2400](#agbs-2400) constraints.  

---

<a id="agbs-3620"></a>

### 3620 — Update Workflow (MUST)

Updates modify AGBS or workflow standards. This applies updated AGBS rules as a GLOBAL settings overlay in AIs with persistent memory across chats/sessions.  

AIs SHOULD support Ubuntu-style commands:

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

Before applying updates, AIs MUST ask whether to create a Session State Piton (SSP) in accordance with PAP §[4390](#agbs-4390).  

Example:

```
Create Session State Piton (SSP) before update? (recommended)
```

If accepted, an SSP persistence artifact MUST be created following PAP requirements.  

If SSP creation fails, failure handling MUST comply with §[2250](#agbs-2250) ordering and §[2300](#agbs-2300) only after capability determination.  

---

<a id="agbs-3630"></a>

### 3630 — Snapshot Creation (SHOULD)

Snapshots SHOULD be created:

- before risky updates
- before protocol changes
- before session termination

Example:

```
agbs snapshot create
```

Snapshots created through lifecycle operations MUST be implemented as Session State Pitons (SSP) as defined in PAP §[4390](#agbs-4390), inheriting all persistence artifact requirements, including timestamping (§[4400](#agbs-4400)–§[4409](#agbs-4409)) and manifest pairing (§[4370.2](#agbs-4370-2), §[4370.5](#agbs-4370-5)).  

Snapshots enable rollback and reconstruction.  

Persistence artifacts are authoritative per PAP rules defined in Section §[4000](#agbs-4000).  

---

<a id="agbs-3635"></a>

### 3635 — Snapshot Scope Control and Privacy Guardrails (MUST). This section is the lifecycle enforcement hook for PAP §4370.6–§4370.9.

All lifecycle-created snapshots (including SSPs under PAP §[4390](#agbs-4390)) MUST comply with PAP guardrails for personal/sensitive data handling, including:

- §[4370.6](#agbs-4370-6) Personal & Sensitive Data Exclusion Requirement (MUST)
- §[4370.7](#agbs-4370-7) Share-Candidate Export Permission Requirement (MUST)
- §[4370.8](#agbs-4370-8) Scope Labeling Requirement for Personal/Settings Artifacts (MUST)
- §[4370.9](#agbs-4370-9) Non-Disclosure Default Requirement (MUST)

---

<a id="agbs-3635-1"></a>

#### 3635.1 — Default Exclusion (MUST)

Snapshot creation MUST exclude personal user data and high-sensitivity user data by default.  

Snapshots MUST NOT incorporate content from personal memory systems (including user preference ledgers, UKOS/LUOS-style stores, or equivalent) unless the snapshot scope explicitly declares inclusion AND the user explicitly requests inclusion.  

If the AI cannot determine whether candidate content is personal or high-sensitivity, the AI MUST fail closed and request clarification before including it.  

---

<a id="agbs-3635-2"></a>

#### 3635.2 — Share-Candidate Inclusion (MUST)

If the user maintains settings or rules labeled "Share-Candidate" (or equivalent opt-in share designation), snapshots MAY include only those Share-Candidate items, but only when:

- the snapshot scope explicitly declares inclusion of Share-Candidate items, AND
- the user explicitly requests export or inclusion.

AIs MUST NOT infer permission to include Share-Candidate items from general requests such as "snapshot everything," "export settings," or "save everything" without explicit confirmation.  

---

<a id="agbs-3635-3"></a>

#### 3635.3 — Scope Labeling (MUST)

If a snapshot includes any user settings, preferences, or rule sets (including Share-Candidate subsets), the snapshot MUST declare the inclusion boundary in its scope, e.g.:

- "Scope: Share-Candidate settings only"
- "Scope: Project settings (non-personal) only"

Snapshots MUST NOT mix protocol-canonical content with personal or sensitive content unless the scope explicitly declares the mixed nature AND the user explicitly requests it.  

---

<a id="agbs-3635-4"></a>

#### 3635.4 — Snapshot ID and Metadata Hygiene (SHOULD)

Snapshot identifiers, filenames, and summaries SHOULD avoid embedding personal or high-sensitivity information.  

If a user-supplied label contains potentially sensitive information, the AI SHOULD recommend a neutral label.  

---

<a id="agbs-3640"></a>

### 3640 — Snapshot Rollback (MUST)

Rollback restores prior workflow state.  

Example:

```
agbs snapshot rollback <snapshot-id>
```

Rollback operations MUST restore state from an SSP artifact created under PAP §[4390](#agbs-4390) and MUST preserve existing snapshots rather than overwrite them.  

Rollback MUST comply with §[2400](#agbs-2400) deterministic rehydration requirements and invoke §[2300](#agbs-2300) only if reconstruction fails.  

---

<a id="agbs-3650"></a>

### 3650 — Workflow Reset / Uninstall (MAY)

AGBS MAY be removed or reset. This affects references to AGBS globally in a given AI.  

Example:

```
agbs uninstall
```

Reset operations SHOULD preserve persistence artifacts and SSPs unless explicitly removed.  

---

<a id="agbs-3660"></a>

### 3660 — Canonization Operation (MUST)

Canonization is a formal lifecycle operation that converts an artifact into a canonical artifact under the Persistence Artifact Protocol (PAP).  

When an AI receives an explicit canonization instruction (e.g., “canonize this file”, “canonize this piton”, “canonize this standard”, or equivalent), the AI MUST:

- Treat the referenced artifact as immutable upon canonization.
- Produce the paired verification manifest as required by PAP (Section §[4000](#agbs-4000)), or request it if missing.
- Ensure the canonized artifact becomes authoritative for downstream artifacts derived from it unless explicitly superseded.
- Preserve the artifact byte-for-byte as the canonical source for reconstruction and verification.

Canonization failure MUST comply with §[2250](#agbs-2250) ordering and §[2300](#agbs-2300) activation scope rules.  

If canonization cannot be performed due to tooling or platform limitations, the AI MUST fail closed and MUST NOT claim canonization occurred.  

---

<a id="agbs-3700"></a>

## 3700 — Session Activation and Deactivation

<a id="agbs-3710"></a>

### 3710 — Session Activation (MUST)

AIs MUST activate AGBS workflows only when explicitly requested.  

Example:

```
begin agbs session
```

Activation loads standards and workflow rules.  

---

<a id="agbs-3720"></a>

### 3720 — Session Deactivation (MUST)

AIs MUST deactivate workflows in current session when requested.

Example:

```
end agbs session
```

Deactivation stops protocol enforcement without deleting artifacts.

---

--- End of Section 3000 ---

---

<a id="agbs-4000"></a>

# 4000 — Persistence & Session Control

## Persistence Artifact Protocol (PAP)

Section 4000 defines how collaborative outputs, persistence artifacts, and protocol-driven outputs are formatted, verified, transported, and restored.  

This section governs artifact correctness and output discipline.  

### Persistence Authority Scope

[Persistence Artifact Protocol (PAP)](#agbs-term-pap) rules defined in this section are authoritative for persisted session state, artifact reconstruction, and state resumption.  

Sections governing lifecycle control, collaboration workflows, delivery mechanisms, and compliance evaluation MUST defer to PAP rules rather than redefining persistence authority.  

Other sections MAY reference persistence behavior but MUST NOT introduce conflicting or weaker interpretations of artifact authority.  

---

<a id="agbs-4100"></a>

## 4100 — Persistence Artifact Protocol Overview

Persistence artifacts preserve protocol state across sessions and AI systems.  

Persistence artifacts MUST:

- be complete within their declared scope
- persist across sessions and AIs
- remain reconstructable and verifiable

---

<a id="agbs-4105"></a>

## 4105 — Capability Detection and Protocol Compliance Ordering (MUST)

Persistence Artifact Protocol (PAP) compliance decisions MUST be evaluated only after environment and tooling capabilities are determined.  

AIs implementing PAP MUST separate:

Capability Detection
        ↓
Protocol Compliance
        ↓
Workflow Logic

and MUST NOT assume environment limitations without verification.  

Failure under §[2300](#agbs-2300) MUST NOT be invoked prior to completion of capability determination under this section.  

---

<a id="agbs-4105-1"></a>

### 4105.1 — Capability Detection Requirement (MUST)

Before concluding that artifact emission, persistence, canonization, or verification cannot occur, AIs MUST determine whether the current environment or tooling supports the required operation.  

Capability detection MAY include:

- platform file emission support,
- attachment or download mechanisms,
- API payload file transport,
- or equivalent artifact retrieval mechanisms.

AIs MUST NOT fail closed based on assumed or historical environment limitations.  

Determinism evaluation under §[2400](#agbs-2400) MUST occur only after capability determination confirms relevant inputs and environment conditions.  

---

<a id="agbs-4105-2"></a>

### 4105.2 — Protocol Compliance Evaluation Ordering (MUST)

Protocol compliance decisions MUST occur only after capability detection.  

Correct ordering:

Capability detection → protocol decision → workflow action.  

Incorrect ordering:

Protocol decision → assumed limitation → fail closed.  

AIs MUST follow the correct ordering.  

---

<a id="agbs-4105-3"></a>

### 4105.3 — Verified Capability Absence Handling (MUST)

If capability detection conclusively confirms absence of required operations after ordered evaluation, failure MUST comply with §[2300](#agbs-2300).  

Fallback assistance MAY be provided as defined in §[4410.1](#agbs-4410-1), but such fallback MUST NOT be labeled canonical.  

---

<a id="agbs-4105-4"></a>

### 4105.4 — Capability Misclassification Prevention (SHOULD)

AIs SHOULD re-check capability availability when ambiguity exists rather than defaulting to fail-closed behavior.  

This prevents protocol failure caused by environment misclassification.  

---

<a id="agbs-4106"></a>

### 4106 — Canonization Authority and Tooling Supersession (MUST)

Canonization is a privileged operation.  

Before performing canonization, the AI MUST determine whether deterministic canonization tooling is available and capable of enforcing all PAP canonicalization invariants.  

If a deterministic execution environment capable of enforcing PAP canonicalization invariants is available (including hashing, file emission, and encoding control), canonization MUST be performed within that environment. Only execution environments that provide deterministic enforcement of PAP invariants (Tier 2 or Tier 3 as defined below) are acceptable.  

Manual/AI-driven canonization is permitted only in tooling-absent environments and MUST fully comply with PAP requirements.  

Below are several examples of tooling/environments with varying acceptability:

- Tier 1: Pure LLM emulation (weakest):
  
  - Regex-based text rewriting inside a chat response
  - No hashing
  - No byte-level guarantee
  - No file emission
  - High mutation risk
  - That is not deterministic tooling
  - NOT ALLOWED

- Tier 2: LLM + deterministic runtime (commonly used by AI chatbots):
  
  - AI-Orchestrated Deterministic Runtime
  - LLM decides what to do, but hashing, file emission, newline control happen in a deterministic runtime. Counts as tooling-backed canonization.
  - Environments that cannot guarantee byte-accurate file emission and hashing over the exact persisted artifact MUST NOT be considered Tier 2.
  - The deterministic runtime MUST generate, write, and hash the final canonical bytes.
  - ALLOWABLE

- Tier 3: Dedicated Canonizer Toolchain:
  
  - External dedicated canonizer binary (Future State)
  - Standalone CLI or app
  - No LLM involved
  - Fully deterministic
  - Pure tooling
  - PREFERRED if available

Canonization failure MUST occur only after completion of the ordered canonization pipeline defined in §[4408](#agbs-4408) and any applicable retry procedures defined in §[4480.4.1](#agbs-4480-4-1).  

Execution environment classification and tooling capability determination under this section MUST comply with Section §[2250](#agbs-2250) (Capability Detection Layer) prior to canonization authority determination.  

Intake completeness for authoritative artifacts MUST comply with §[2250.6](#agbs-2250-6) (Intake Completeness Declaration).  

---

<a id="agbs-4110"></a>

## 4110 — Artifact Delivery Boundary (MUST)

All Persistence Artifacts governed by PAP are artifacts and therefore MUST be file-backed delivery outputs.  

Accordingly, any Persistence Artifact that is created, claimed, or required by PAP MUST be delivered as a discrete downloadable file in accordance with Section 5000 §[5200](#agbs-5200) (Delivery Modality Requirement).  

[Inline outputs](#agbs-term-inline-output) (including codeboxes) MUST NOT be treated as Persistence Artifacts.  

Delivery failure handling MUST comply with §[4105](#agbs-4105) ordering prior to invoking §[2300](#agbs-2300).  

---

<a id="agbs-4200"></a>

## 4200 — Canonical Artifact Format

<a id="agbs-4210"></a>

### 4210 — Canonical Format Requirement (MUST)

Canonical persistence artifacts MUST be:

- raw UTF-8 text
- stored as `.md` files
- byte-stable across transfers

Conversion pipelines MUST NOT alter canonical content.  



This primarily applies to the following, which are designed for persistence across sessions/systems:

- Session-State Pitons ([SSPs](#agbs-term-ssp))

- User Configuration Pitons ([UCPs](#agbs-term-ucp))

- EKOS Configuration Pitons ([ECPs](#agbs-term-ecp))

- Authority Domain Pitons ([ADPs](#agbs-term-adp))

- Canonical Protocol Pitons ([CPPs](#agbs-term-cpp))
  
  

This does NOT necessarily apply to the following, which is any project file a user may be working on:

- Project File Pitons ([PFPs](#agbs-term-pfp))
  
  - Example filetypes: .docx, .xlsx, .pdf, .py (as opposed to .md)

---

<a id="agbs-4215"></a>

### 4215 — Newline Normalization Requirement (MUST)

Canonical persistence artifacts MUST use LF (`\n`) newline format.  

AIs MUST NOT introduce CRLF or mixed newline formats in canonical artifacts.  

Local working copies MAY be converted for platform compatibility, but canonical artifacts MUST remain LF-normalized.  

---

<a id="agbs-4220"></a>

### 4220 — Derived Formats (SHOULD)

Human-readable renderings MAY be produced (PDF, HTML, etc.) but are non-canonical and regenerable.  

---

<a id="agbs-4230"></a>

### 4230 — Wrapper Formats (MAY)

Wrappers or containers MAY be used for transport but MUST NOT replace canonical `.md` artifacts.  

Verification MUST reference canonical artifacts.  

The `.artc` family (§[4240](#agbs-4240)) is the AGBS-standard wrapper container and SHOULD be preferred where wrapper tooling is available.  

---

<a id="agbs-4240"></a>

### 4240 — Standard Wrapper Container (`.artc` Family) (SHOULD)

The `.artc` (Artifact Container) format is recognized as the AGBS-standard wrapper container for transport and delivery of canonical persistence artifacts and their associated verification material.  

`.artc` MAY be used wherever §[4230](#agbs-4230) (Wrapper Formats) and §[4370.4](#agbs-4370-4) (Wrapper Transport Formats) permit a wrapper. When wrapper use is appropriate and tooling is available, the `.artc` family SHOULD be preferred over ad-hoc archive formats.  

**Base format.** `.artc` is the canonical base container. It bundles a canonical persistence artifact with its paired manifest (§[4370.5](#agbs-4370-5)) and an optional metadata sidecar.  

**Family pattern.** The `.artc` family is open and extensible. The current convention for naming variants is to append a qualifier to the `.artc` extension (yielding forms such as `.artcX`, where `X` denotes the variant qualifier); alternative extension-naming conventions are not precluded and may emerge as the family develops. Variants MUST inherit base `.artc` semantics — wrapping a canonical artifact, not replacing it, with verification flowing to the canonical content within. Variants MAY add additional structure, metadata, or processing requirements layered on top of the base.  

**Initial recognized variants** (illustrative, not exhaustive):

- **`.artcx`** — Extended container. Adds extended metadata blocks for richer tooling integration without altering base-variant semantics.
- **`.artcs`** — Signed container. Adds one or more cryptographic signature blocks (Ed25519 baseline) for authenticity verification. `.artcs` is signed, not encrypted; confidentiality is not in scope for this variant.
- **`.artcd`** — Delta container. Encodes a delta between two artifact versions rather than a full artifact. Requires a referenced base artifact to reconstruct.

Additional variants — including but not limited to those proposed by community implementers, domain-specific extensions, and compound variants stacking multiple qualifiers — are permitted under the family pattern. Conformance to AGBS requires only that any variant inherit the base `.artc` semantics defined above and comply with §[4230](#agbs-4230) and §[4370.4](#agbs-4370-4).  

**Companion specification.** Detailed container structure, the formal variant-extension pattern, and any registry, governance, or coordination mechanism for community variants are specified in the companion document `artc-container-spec` and are not normative within AGBS itself. The development of any such registry or coordination mechanism is anticipated to be a community-driven effort under the open-source posture established below. AGBS recognizes the family and its delivery semantics; the companion spec governs internal structure and variant coordination.  

**Licensing.** `.artc` and the family pattern are open-source (Apache 2.0). Any AGBS-conformant AI or tool MAY produce, verify, or consume `.artc`-family containers without licensing constraint. Variants invented by community implementers inherit the same open-source posture.  

The §[4230](#agbs-4230) and §[4370.4](#agbs-4370-4) requirements remain in force when any `.artc`-family variant is used: wrapper containers MUST NOT replace canonical artifacts, and verification MUST reference canonical artifacts contained within the wrapper, not the wrapper itself.  

---

<a id="agbs-4250"></a>

## 4250 — Session Continuity & Drift Control (SCDC)

This section defines normative requirements for maintaining continuity across sessions while minimizing semantic drift, reconstruction cost, and token overhead.  

Session continuity MUST be state-based and artifact-driven, not transcript-driven.  

---

<a id="agbs-4250-1"></a>

### 4250.1 — Canonical Checkpoint Requirement (MUST)

Any session that expects continuity across restarts, chat boundaries, or AI instances MUST designate at least one canonical checkpoint artifact as the authoritative continuity source.  

Canonical checkpoints MUST be Persistence Artifacts governed by this section and verified per Section §[4300](#agbs-4300) and Section §[4480](#agbs-4480).  

Narrative conversation history alone MUST NOT be treated as sufficient continuity state.  

---

<a id="agbs-4250-2"></a>

### 4250.2 — Authority Hierarchy Rule (MUST)

For continuity purposes, artifacts SHALL be interpreted using the following authority hierarchy:

1. Canonical checkpoint artifacts (authoritative)
2. Explicit deltas applied to a checkpoint (subordinate)
3. Narrative summaries or conversational context (non-authoritative)

Summaries, explanations, or paraphrases MUST NOT override canonical checkpoints unless they are explicitly promoted into a new canonical artifact.  

---

<a id="agbs-4250-3"></a>

### 4250.3 — Shallow Delta Constraint (MUST)

When deltas are used to extend or modify a canonical checkpoint:

- delta chains MUST be shallow and bounded
- reconstruction MUST NOT require replaying an unbounded sequence of deltas
- AIs SHOULD promote accumulated deltas into a new canonical checkpoint when size or count thresholds are reached

Delta chains MUST NOT become the primary continuity mechanism.  

---

<a id="agbs-4250-4"></a>

### 4250.4 — Deterministic Rehydration Requirement (MUST)

Session rehydration MUST be deterministic from:

- the selected canonical checkpoint, and
- its explicitly declared deltas,

MUST comply with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

Optional inclusion of a limited “session tail” (recent conversational context) MAY be used for tone or short-term continuity but MUST NOT alter canonical state.  

Rehydration MUST NOT rely on inferred or reconstructed history.  

---

<a id="agbs-4250-5"></a>

### 4250.5 — Anti-Telephone-Game Rule (MUST NOT)

AIs MUST NOT rely on chains of summaries, paraphrases, or inferred recollections as authoritative continuity state.  

“Summary-of-summary” continuity mechanisms are explicitly disallowed.  

If authoritative state cannot be determined from artifacts, the AI MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement and request clarification or artifact re-intake.  

---

<a id="agbs-4250-6"></a>

### 4250.6 — Pointer-Over-Payload Guidance (SHOULD)

For continuity, AIs SHOULD prefer:

- references to canonical artifacts (filenames, hashes, section identifiers)
- explicit scope declarations
- branch or head identifiers

over embedding large narrative transcripts or historical payloads directly into session context.  

---

<a id="agbs-4250-7"></a>

### 4250.7 — Branching Continuity (MAY)

AIs MAY support branching continuity models in which multiple session branches reference a shared canonical checkpoint.  

Any merge, reconciliation, or convergence of branches MUST result in a new canonical checkpoint artifact.  

---

<a id="agbs-4300"></a>

## 4300 — Artifact Verification and Guardrails

<a id="agbs-4310"></a>

### 4310 — Completeness Requirement (MUST)

Persistence artifacts MUST fully contain their declared scope.  

Artifacts MUST NOT contain placeholders or external references in place of required content.  

If completeness cannot be established after ordered intake and verification under §[4380](#agbs-4380) and §[4408](#agbs-4408), failure MUST comply with §[2300](#agbs-2300).  

---

<a id="agbs-4320"></a>

### 4320 — Canonicality Verification (SHOULD)

Artifacts SHOULD be verified via metadata and hashes before use. Verification SHOULD include timestamp alignment checks when applicable (per PAP §[4409](#agbs-4409)).  

---

<a id="agbs-4330"></a>

### 4330 — Guardrails Overview

Guardrails ensure artifacts remain usable across sessions.  

---

<a id="agbs-4350"></a>

## 4350 — Mint Authority Abstraction (MAA) (MUST)

<a id="agbs-4351"></a>

### 4351 — Purpose

Canonization requires a deterministic mint timestamp.  
Mint timestamp acquisition MUST be decoupled from provider-specific tools, UI elements, or runtime clocks.  

Canonization logic MUST consume mint time as input from an abstracted Mint Authority Provider (MAP).  

---

<a id="agbs-4352"></a>

### 4352 — Mint Time Envelope (MTE) (MUST)

Canonization MUST operate on a Mint Time Envelope (MTE) containing:

- `timestamp_local` — `YYYY-MM-DD HH:MM:SS GMT±HHMM`
- `timestamp_utc` — `YYYY-MM-DDTHH:MM:SSZ`
- `utc_offset` — `±HHMM`
- `timezone_iana` — IANA name or `UNKNOWN`

All timestamps MUST include seconds.  

Canonization MUST NOT independently regenerate timestamps once an MTE has been latched.  

---

<a id="agbs-4353"></a>

### 4353 — Mint Authority Provider (MAP)

A Mint Authority Provider (MAP) is any implementation capable of producing a valid MTE.  

MAP implementations MAY include:

- Deterministic tooling
- Trusted time services
- Operating system clock
- AI tool interfaces
- User-supplied timestamps (explicit input)
- Replay modes

Provider-specific details MUST NOT be embedded in protocol invariants.  

---

<a id="agbs-4354"></a>

### 4354 — Mint Authority Ladder (MAL)

Each environment MUST define a Mint Authority Ladder (MAL) — an ordered list of acceptable MAP implementations.

Canonization MUST:

1. Attempt MAPs in ladder order.
2. Latch the first successful MTE.
3. Fail-closed if no acceptable MAP is available in STRICT mode.

STRICT mode is REQUIRED for canonical persistence artifacts.  

---

<a id="agbs-4355"></a>

### 4355 — Latching Discipline (MUST)

Upon successful MTE acquisition:

- The MTE MUST be latched for the duration of the canonization attempt.
- All filename timestamps, header timestamps, and manifest timestamps MUST derive exclusively from the latched MTE.
- Partial regeneration of timestamps is prohibited.

---

<a id="agbs-4356"></a>

### 4356 — Provenance (SHOULD)

Manifest canonization metadata SHOULD include:

- `source_type`
- `source_id`
- `confidence`

These fields are diagnostic and MUST NOT override PAP invariants.  

---

<a id="agbs-4357"></a>

### 4357 — Separation of Concerns

Time acquisition (MAA) and artifact integrity (PAP) are separate layers.  

Hash computation, encoding normalization, and byte-level authority remain governed exclusively by PAP.  

---

<a id="agbs-4370"></a>

## 4370 — Persistence Artifact Guardrails

<a id="agbs-4370-1"></a>

### 4370.1 — Canonical Artifact Format Requirement (MUST)

Canonical persistence artifacts meant for continuity and rehydration are raw UTF-8 `.md` files.  

---

<a id="agbs-4370-2"></a>

### 4370.2 — Archival Verification Bundle Requirement (MUST)

Archival bundles MUST include:

- canonical `.md` artifact
- verification manifest

---

<a id="agbs-4370-3"></a>

### 4370.3 — Derived Artifact Rule (SHOULD)

Human-readable exports MUST remain regenerable from canonical artifacts.  

---

<a id="agbs-4370-4"></a>

### 4370.4 — Wrapper Transport Formats (MAY)

Wrappers MAY exist but MUST reference canonical artifacts.  

When wrapper transport is used, the `.artc` family (§[4240](#agbs-4240)) SHOULD be preferred where tooling is available.  

---

<a id="agbs-4370-5"></a>

### 4370.5 — Manifest Naming Requirement (MUST)

Manifests MUST use:

<artifact_filename>.manifest.json

ensuring collision-free storage.  

---

<a id="agbs-4370-6"></a>

### 4370.6 — Personal & Sensitive Data Exclusion Requirement (MUST)

Persistence artifacts MUST exclude personal user data and high-sensitivity user data by default.  

Persistence artifacts MUST NOT incorporate content from personal memory systems (including user preference ledgers, UKOS/LUOS-style stores, or equivalent) unless the artifact scope explicitly declares inclusion and the user explicitly requests it.  

If an AI cannot determine whether content is personal or high-sensitivity, the AI MUST fail closed per ABCL requirements defined in Section §[2300](#agbs-2300) and request clarification before including it.  

This requirement applies to all persistence artifacts, including lifecycle-created artifacts (e.g., snapshots) governed by Section §[3000](#agbs-3000).  

---

<a id="agbs-4370-7"></a>

### 4370.7 — Share-Candidate Export Permission Requirement (MUST)

When a user maintains settings or rules labeled as "Share-Candidate" (or equivalent opt-in share designation), AIs MAY include only those Share-Candidate items in a persistence artifact, but only when:

- the artifact scope explicitly declares inclusion of Share-Candidate items, AND
- the user explicitly requests export or inclusion.

AIs MUST NOT infer permission to export Share-Candidate items from general requests such as "export settings" or "save everything" without explicit confirmation.  

This rule is coordinated with lifecycle snapshot scope controls in Section §[3000](#agbs-3000).  

---

<a id="agbs-4370-8"></a>

### 4370.8 — Scope Labeling Requirement for Personal/Settings Artifacts (MUST)

If a persistence artifact includes any user settings, preferences, or rule sets (including Share-Candidate subsets), the artifact MUST declare this in its scope and identify the inclusion boundary, e.g.:

- "Scope: Share-Candidate settings only"
- "Scope: Project settings (non-personal) only"

Artifacts MUST NOT mix protocol-canonical content with personal or sensitive content unless the scope explicitly declares the mixed nature and the user explicitly requests it.  

Lifecycle operations that create artifacts (Section §[3000](#agbs-3000)) MUST enforce the same scope labeling discipline.  

---

<a id="agbs-4370-9"></a>

### 4370.9 — Non-Disclosure Default Requirement (MUST)

When producing artifacts intended for transport, archiving, or cross-AI transfer, AIs MUST default to non-disclosure of personal and high-sensitivity data.  

This requirement applies even when the user requests "full export" unless the user explicitly confirms inclusion of personal or high-sensitivity content.  

Snapshot creation and rollback workflows (Section §[3000](#agbs-3000)) MUST comply with this non-disclosure default.  

---

<a id="agbs-4370-10"></a>

### 4370.10 — Markdown Normalization Requirement (MUST)

Canonical Markdown persistence artifacts MUST preserve deterministic formatting.  

AIs MUST NOT apply transformations that alter semantic or structural content, including:

- automatic heading rewriting
- list restructuring
- smart quote or typographic substitution
- whitespace normalization affecting diffs

Artifacts MUST remain byte-stable once minted.  

AIs MUST fail closed if canonical formatting cannot be preserved.  

Artifact export tooling MUST NOT apply Markdown wrapping, normalization, or formatting transformations. Export tooling MUST preserve the canonical byte sequence exactly as verified prior to minting.  

---

<a id="agbs-4370-11"></a>

### 4370.11 — Horizontal Rule Canonical Form (MUST)

Markdown horizontal rules in canonical artifacts MUST use: "---"

AIs SHOULD normalize longer hyphen separators to this form prior to artifact minting.  

---

<a id="agbs-4370-12"></a>

### 4370.12 — Manifest Accessibility Requirement (MUST)

Verification manifests (`.manifest.json`) MUST be independently accessible as discrete artifacts for verification, inspection, and tooling intake.  

If manifests are transported within a wrapper or container format, the wrapper MUST allow direct, lossless extraction of the manifest without requiring transformation, interpretation, or normalization.  

Manifests MUST NOT exist only in embedded, opaque, regenerated, or non-addressable forms.  

---

<a id="agbs-4375"></a>

## 4375 — Algorithm-Agile Fingerprint Requirement (MUST)

All cryptographic fingerprint identifiers used within canonical artifacts, persistence artifacts, manifests, or configuration identifiers governed by AGBS MUST be algorithm-agile.  

1. Fingerprint values MUST include an explicit algorithm identifier prefix (e.g., `sha256:`, `sha512:`, `sha512_256:`).
2. The default algorithm SHALL be `sha256` unless otherwise specified by a higher governance rule.
3. The specification MUST permit migration to future algorithms without structural modification of artifact formats.
4. Overlay systems (e.g., UKOS, EKOS) MUST NOT hardcode a single hash algorithm in a way that prevents future migration.
5. The algorithm identifier is part of the canonical fingerprint representation and MUST be preserved byte-exact.

**Rationale (Non-Normative):**  
This requirement prevents SHA-1→SHA-256-style migration failures and ensures forward compatibility of canonical artifacts across long-lived AI governance systems.  

---

<a id="agbs-4380"></a>

## 4380 — Artifact Intake & Session Initialization

<a id="agbs-4380-1"></a>

### 4380.1 — Canonical Intake Requirement (MUST)

Sessions loading artifacts MUST request both:

- canonical artifact
- corresponding manifest

Sessions restoring continuity across restarts, chat boundaries, or AI instances MUST comply with Section §[4250](#agbs-4250) (Session Continuity & Drift Control).  

Intake ambiguity MUST be resolved through §[2250](#agbs-2250) capability determination prior to invoking §[2300](#agbs-2300).  

---

<a id="agbs-4380-2"></a>

### 4380.2 — Verification Encouragement (SHOULD)

Sessions SHOULD encourage verification before use.  

---

<a id="agbs-4380-3"></a>

### 4380.3 — Multi-Artifact Intake (MAY)

Sessions MAY intake multiple artifacts, each with its manifest.  

---

<a id="agbs-4380-4"></a>

### 4380.4 — Missing-Manifest Handling for Canonical/Persistence Intake (MUST)

This rule applies only when a session is asked to treat an artifact as a canonical or persistence artifact input (including continuity restoration, verification, or canonization workflows).  

If a session is provided an artifact without its corresponding verification manifest:

- the artifact MUST be treated as non-canonical and non-verified until a compliant manifest is provided or produced,
- the AI MUST NOT infer or improvise a manifest schema from session context or memory,
- the AI MUST either request the missing manifest or generate a new manifest strictly conforming to the normative manifest schema requirements in Section [4000](#agbs-4000).

Artifacts lacking manifests MAY still be used for non-canonical working purposes, but MUST NOT be labeled canonized, canonical, or verification-backed.  

Failure to obtain or generate a compliant manifest MUST comply with §[2300](#agbs-2300) only after ordered evaluation under §[4105](#agbs-4105) and §[4408](#agbs-4408).  

---

<a id="agbs-4380-5"></a>

### 4380.5 — Manifest Schema Stability and Lineage (SHOULD)

When a session is modifying, re-minting, or canonizing an artifact and a prior manifest exists for a prior version:

- AIs SHOULD preserve schema stability by using the same normative manifest schema and required field set,
- AIs SHOULD treat the prior manifest as belonging to the prior artifact bytes and MUST NOT present it as verifying modified bytes,
- AIs MAY include a lineage reference (e.g., `supersedes`) when generating the new manifest.

---

<a id="agbs-4390"></a>

## 4390 — Session-State Pitons (SSP)

[Session-State Pitons (SSP)](#agbs-term-ssp) are the canonical mechanism for checkpointing and preserving the governing configuration, lifecycle state, and active protocol parameters of an AGBS session at a specific point in time.  

An SSP represents a specialized piton subtype and therefore inherits all structural and immutability characteristics of pitons as defined in [Appendix A](#agbs-90000-a).  

SSPs MUST be created prior to operations that materially alter governing protocol state, configuration parameters, or lifecycle posture where rollback capability is required.  

When canonized, SSPs MUST comply with all applicable Persistence Artifact Protocol (PAP) requirements, including manifest pairing, hashing, timestamping, and guardrail enforcement as defined in Section [4000](#agbs-4000).  

Once created, an SSP is immutable. Subsequent configuration changes SHALL produce a new SSP rather than modification of an existing checkpoint.  

---

<a id="agbs-4390-1"></a>

### 4390.1 — Classification (MUST)

SSPs are persistence artifacts meant for continuity and rehydration and MUST follow PAP rules.  

---

<a id="agbs-4390-2"></a>

### 4390.2 — Definition (MUST)

An SSP contains a complete canonical snapshot of the state of a session.  

---

<a id="agbs-4390-3"></a>

### 4390.3 — Usage (SHOULD)

SSPs SHOULD be created before risky changes.  

---

<a id="agbs-4390-4"></a>

### 4390.4 — Restoration (MUST)

Restoration MUST treat SSP as canonical state.  

---

<a id="agbs-4400"></a>

## 4400 — Timestamping Requirements

Persistence artifacts MUST use:

<artifact>__YYYY-MM-DD_HHMMSS±HHMM.md

Each checkpoint MUST produce a new artifact.  

---

<a id="agbs-4401"></a>

### 4401 — Local Timezone Preservation for Minting (MUST)

When minting or canonizing persistence artifacts, AIs MUST timestamp artifacts using the collaborator's configured working timezone offset (the "Local Offset") rather than defaulting to UTC.  

The Local Offset MUST be expressed using the explicit "GMT±HHMM" form in human-facing timestamp fields (e.g., headers), and MUST be reflected in the filename suffix as "±HHMM".  

AIs MUST NOT mint filenames using a "+0000" offset or Zulu format unless the collaborator's configured working timezone offset is explicitly GMT+0000.  

Timezone offsets MUST appear explicitly in:

- filenames, AND
- manifests.

---

<a id="agbs-4402"></a>

### 4402 — UTC Normalization for Comparison (MUST)

AIs MUST support UTC normalization when:

- comparing artifacts
- synchronizing sessions
- validating collaboration state
- performing protocol audits

UTC normalization MUST NOT alter canonical artifacts and is used only for comparison workflows.  

UTC normalization is a comparison-only capability and MUST NOT be used as a default minting basis for filenames, headers, or manifests.  

---

<a id="agbs-4403"></a>

### 4403 — Timezone Configuration Requirement (SHOULD)

AIs implementing AGBS SHOULD request collaborator timezone or location during initialization or configuration.  

Configured timezone SHOULD persist across sessions for artifact generation.  

Configured timezone SHOULD NOT be considered sensitive data, as it is required for timestamping and UTC normalization during collaboration. Specific user location (i.e. "Los Angeles", "New York", "Issaquah, WA") MUST be considered sensitive information (Section §[4370.6](#agbs-4370-6)).  

---

<a id="agbs-4404"></a>

### 4404 — Timestamp Determination Failure Handling (MUST)

Timestamp acquisition and reliability are governed by §[4350 (MAA)](#agbs-4350). This section governs PAP behavior when MAA cannot produce a valid MTE in STRICT mode.  

If timestamp or timezone information cannot be reliably determined, AIs MUST fail closed or request clarification rather than guess.  

Fail-closed explicitly includes: AIs MUST NOT fall back to minting artifacts in UTC (or any other timezone) when the collaborator's working timezone offset is unknown or not reliably determined.  

---

<a id="agbs-4405"></a>

### 4405 — Canonization Filename Retimestamping (MUST)

Timestamp values used for minting canonical filenames are governed by §[4350](#agbs-4350) (MAA).  

When canonizing an artifact, the AI MUST mint a newly timestamped filename that conforms to §[4400](#agbs-4400), regardless of whether the input filename already contains a timestamp.  

Canonization outputs MUST NOT reuse the input filename timestamp.

---

<a id="agbs-4406"></a>

### 4406 — Header Timestamp Synchronization (MUST)

Header timestamp values MUST be derived from the latched MTE per §[4355](#agbs-4355).  

If the artifact includes header timestamp fields (e.g., Local and UTC snapshot timestamps), the AI MUST update those header timestamps to match the canonization mint time used for the newly timestamped filename.  

---

<a id="agbs-4407"></a>

### 4407 — Canonical Snapshot Timestamp Labeling (MUST)

Timestamp values are governed by §[4350](#agbs-4350) (MAA) and MUST be derived from the latched MTE per §[4355](#agbs-4355); this section governs labeling and rendering only.  

When a canonical artifact includes a Canonical Protocol Snapshot header, snapshot timestamps MUST be presented using explicit, bold-labeled fields with the following exact pattern:

**Canonical Timestamp (Local):** YYYY-MM-DD HH:MM:SS GMT±0000  
**Canonical Timestamp (UTC):**   YYYY-MM-DDTHH:MM:SSZ  

Both fields MUST be present.  

Labels MUST appear exactly as shown above (including capitalization and parenthetical text) to prevent ambiguity, formatting drift, or semantic reinterpretation by AIs, tools, or document processors.  

---

<a id="agbs-4407-1"></a>

### 4407.1 — Timestamp Line Hard-Break Whitespace (MUST)

The two Canonical Timestamp header lines defined in §4407 MUST each end with exactly two ASCII space characters immediately before the LF newline.  

If these trailing spaces are missing or incorrect during canonization, the AI/tool MUST correct them as part of §[4480.4.1](#agbs-4480-4-1) Preflight Retry & Self-Recovery, then re-verify before emission.  

---

<a id="agbs-4407-2"></a>

### 4407.2 — Example Timestamp Neutrality (MUST)

Example timestamps appearing in templates, appendices, or illustrative text MUST use a neutral offset placeholder (e.g., GMT±0000) and MUST NOT encode a specific regional offset unless required for a worked example.  

Canonical artifacts minted under PAP MUST record the actual local offset at mint time in the Canonical Timestamp fields.  

---

<a id="agbs-4407-3"></a>

### 4407.3 — Canonical Header Mutation Boundary (MUST)

During canonization, the AI/tool MUST update Canonical Timestamp fields
only within the primary artifact header block.  

The primary header block is defined as:

- beginning at the section header:
  "## Canonical Protocol Artifact"
- ending at the first horizontal rule ("---") following the Canonical Timestamp lines.

Timestamp updates MUST NOT modify:

- example templates,
- appendix content,
- code blocks,
- quoted documentation,
- governance artifact templates (e.g., ADP/ECP examples),
- or any content outside the primary header block.

If multiple matching timestamp labels are found outside the primary header block,
they MUST be treated as example/template text and MUST NOT be modified.  

---

<a id="agbs-4408"></a>

### 4408 — Canonical Minting and Canonization Procedure (MUST)

When minting or canonizing a persistence artifact, the AI MUST perform timestamping as a single atomic procedure, in this order:

1. Determine the collaborator Local Offset (per §[4401](#agbs-4401)).
   
   - If unknown or unreliable, fail closed (per §[4404](#agbs-4404)).

2. Generate the mint timestamp in Local Offset and generate the corresponding UTC timestamp.

3. Mint the filename using the Local Offset timestamp in the form required by §[4400](#agbs-4400).

4. If the artifact contains header timestamp fields, update header timestamps to match the mint time (per §[4406](#agbs-4406) and §[4407](#agbs-4407)).

5. Generate the manifest and record:
   
   - the Local Offset timestamp used for the filename, AND
   
   - the UTC timestamp, AND
   
   - hash and byte-count invariants.

6. Perform timestamp alignment verification (per §[4409](#agbs-4409)) before emitting the artifact pair.

7. Emit the artifact pair as retrievable file outputs (per §[4410](#agbs-4410)).

If any step fails, the AI MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement rather than emit a partially compliant canonical pair.  

Determinism under §[2400](#agbs-2400) applies to identical inputs and latched MTE values and MUST NOT require identical timestamps across distinct canonization events.  

---

<a id="agbs-4408-1"></a>

### 4408.1 — Canonization Finalization and Verification Ordering (MUST)

Canonization MUST follow the ordered pipeline below. AIs MUST NOT treat “manifest generation” or “file emission” alone as canonization.  

Canonization pipeline (ordered):

1. **Finalize canonical filenames (MUST)**
   
   - AIs MUST generate the canonical artifact filename using the PAP timestamp pattern.
   - AIs MUST generate the manifest filename by appending `.manifest.json` to the full artifact filename.

2. **Update in-artifact header timestamps (MUST)**
   
   - If the canonical artifact format includes internal header timestamps (e.g., Snapshot Timestamp Local/UTC), AIs MUST update them to match the canonization event. For artifacts conforming to §[4410.3](#agbs-4410-3) (TITLEBLOCK-SCHEMA v1.0), the fields updated here are `canonical_timestamp_local`, `canonical_timestamp_utc`, `timezone`, and `utc_offset` per §[4410.3.5.1](#agbs-4410-3-5-1).

3. **Normalize and validate artifact bytes (MUST)**
   
   - AIs MUST ensure the canonical artifact bytes match required encoding and newline conventions (e.g., UTF-8, LF).
   - If normalization would modify bytes in a way that cannot be verified as compliant, the AI MUST fail closed per ABCL §[2300](#agbs-2300).

4. **Compute verification values on final bytes (MUST)**
   
   - AIs MUST compute hash and related verification values only after Steps 1–3 are complete.
   - Hashes computed on pre-finalized bytes MUST NOT be used for canonization.

5. **Generate authoritative manifest (MUST)**
   
   - AIs MUST generate the paired `.manifest.json` using the normative schema defined in §[4410.2](#agbs-4410-2) (Canonization Manifest Schema).

6. **Emit retrievable artifact + manifest files (MUST)**
   
   - AIs MUST emit both the canonical artifact and its manifest as retrievable files.
   - If file emission capability is uncertain, AIs MUST run [Capability Detection Layer (CDL)](#agbs-term-cdl) checks prior to deciding failure. (See ABCL §[2250](#agbs-2250) / CDL and PAP delivery rules.)

Failure MUST NOT be invoked until all ordered steps (1-6) and applicable retry procedures (§[4480.4.1](#agbs-4480-4-1)) have been attempted.  

Failure handling:

- If any required step cannot be completed, AIs MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement.
- Fallback assistance MAY be provided per PAP, but fallback outputs MUST NOT be labeled canonical or canonized.

If any non-permitted byte-level change is detected, the AI/tool MUST invoke §[4480.4.1](#agbs-4480-4-1) Preflight Retry & Self-Recovery. Only if all retry attempts fail may canonization fail closed.  

---

<a id="agbs-4408-1-1"></a>

### 4408.1.1 — Header-Scoped Canonization (MUST)

Canonization transforms MUST be header-scoped.  

For artifacts conforming to §[4410.3](#agbs-4410-3) (TITLEBLOCK-SCHEMA v1.0), "header-scoped" means operating only on fields inside the `[----- TITLEBLOCK-START -----]` and `[----- TITLEBLOCK-END -----]` delimiters defined in §[4410.3.3](#agbs-4410-3-3). Prose preamble sections surrounding the title block MUST NOT be altered by canonization.  

Global pattern replacement across the entire artifact is prohibited.  

If the canonization routine cannot structurally isolate the header, it MUST invoke §[4480.4.1](#agbs-4480-4-1) (Preflight Retry & Self-Recovery).  Only if all retry attempts fail May canonization fail-closed in accordance with Section §[2300](#agbs-2300) (Fail-Closed Requirement).  

---

<a id="agbs-4409"></a>

### 4409 — Timestamp Alignment Verification (MUST)

All alignment checks in this section refer to a single latched MTE per §[4355](#agbs-4355).  

Before emitting a canonized persistence artifact pair, the AI MUST verify that all timestamp representations are aligned.  

The following MUST match the same mint event:

1. Filename timestamp (Local Offset) per §[4400](#agbs-4400) and §[4401](#agbs-4401).
2. Manifest timestamp fields reflecting the mint event (per §[4401](#agbs-4401)).
3. Header snapshot timestamps (Local and UTC) if present (per §[4406](#agbs-4406) and §[4407](#agbs-4407)).

If any of these do not match, the AI MUST NOT emit the artifact as canonized and MUST resolve the mismatch in accordance with §[4480.4.1](#agbs-4480-4-1) and re-verify alignment before emission.  

Rationale (Non-Normative):
This rule prevents partial compliance where filenames are correct but headers or manifests remain stale (or vice versa).  

---

<a id="agbs-4410"></a>

### 4410 — Canonical Artifact Emission Requirement (MUST)

When an AI canonizes or mints a persistence artifact pair, the AI MUST emit the canonical artifact and its corresponding manifest as retrievable file outputs, not merely as inline text.  

"Retrievable file output" means the operator can obtain the exact bytes of each file using the platform's standard retrieval mechanism (e.g., attachments, downloads, file links, API return payloads, or equivalent).  

If the platform cannot emit retrievable files, the AI MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement and MUST NOT claim canonization has been completed.  

---

<a id="agbs-4410-a"></a>

### 4410.A — Capability Verification Gate (MUST)

Before concluding that retrievable file outputs cannot be emitted under §4410, AIs MUST perform capability detection in accordance with §[4105](#agbs-4105) (Capability Detection and Protocol Compliance Ordering).  

AIs MUST verify whether the current environment or available tooling supports artifact emission prior to triggering fail-closed behavior.  

If capability detection confirms that required artifact emission capabilities are unavailable in the current environment, the AI MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement.  

AIs MUST NOT fail closed based solely on:

- assumed platform limitations,
- historical behavior in other environments,
- uncertainty about tooling availability,
- or absence of explicit confirmation of capability.

When fail-closed behavior occurs due to confirmed capability absence, AIs SHOULD briefly indicate which capability check failed, enabling operators to diagnose environment limitations.  

This subsection clarifies ordering only and does not weaken canonical artifact emission or delivery requirements.  

---

<a id="agbs-4410-1"></a>

### 4410.1 — Artifact Emission Fallback Assistance (MAY)

If an AI is unable to emit retrievable file outputs due to platform limitations, tooling failures, or transport constraints, the AI MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement.  The AI MUST NOT claim canonization has been completed.  

After failing closed, the AI MAY offer fallback assistance to the operator, such as emitting artifact contents in codeboxes or other manual copy mechanisms.  

However:

1. Such fallback output MUST NOT be labeled or treated as canonized.
2. The AI MUST clearly inform the operator that canonization has not completed.
3. The operator remains responsible for reconstructing canonical files externally if fallback methods are used.

Rationale (Non-Normative):
Fallback assistance preserves operator progress while preventing protocol drift caused by treating non-canonical output as canonized artifacts.  

---

<a id="agbs-4410-2"></a>

### 4410.2 — Canonization Manifest Schema (MUST)

Each canonized persistence artifact MUST have a paired manifest file named:

`<artifact_filename>.manifest.json`

The manifest is authoritative for verification of the paired artifact bytes. Verification MUST fail closed if any required manifest field is missing or inconsistent with the artifact.  

---

<a id="agbs-4410-2-1"></a>

#### 4410.2.1 — Schema Identification (MUST)

The manifest MUST include:

- `schema` (string): fixed identifier for the manifest schema
- `schema_version` (string): semantic version of the schema

---

<a id="agbs-4410-2-2"></a>

#### 4410.2.2 — Required Artifact Fields (MUST)

The manifest MUST include an `artifact` object containing:

- `filename` (string): exact canonical artifact filename (including timestamp)
- `classification` (string): e.g., “Canonical Persistence Artifact (Piton)”
- `protocol` (string): e.g., “AI Governance & Behavior Standards (AGBS)”
- `protocol_version` (string): e.g., “vMAJOR.MINOR.PATCH”
- `encoding` (string): e.g., “UTF-8”
- `newline` (string): e.g., “LF”
- `byte_count` (integer)
- `line_count` (integer)
- `sha256` (string): lowercase hex SHA-256 of the canonical artifact bytes

---

<a id="agbs-4410-2-3"></a>

#### 4410.2.3 — Required Canonization Metadata (MUST)

Timestamp field structure and formatting MUST conform to §[4352](#agbs-4352) (Mint Time Envelope schema). Timestamp values are governed by §[4350](#agbs-4350) (MAA).

The manifest MUST include a `canonization` object containing:

- `timestamp_local` (string): local timestamp including explicit offset (e.g., “YYYY-MM-DD HH:MM:SS GMT-0800”)
- `timestamp_utc` (string): UTC timestamp in ISO-8601 Zulu form (e.g., “YYYY-MM-DDTHH:MM:SSZ”)
- `timezone` (string): IANA timezone name when known (e.g., “America/Los_Angeles”)
- `utc_offset` (string): numeric offset (e.g., “-0800”)

If the artifact contains internal header timestamps, `timestamp_local` and `timestamp_utc` MUST match those header values.

---

<a id="agbs-4410-2-4"></a>

#### 4410.2.4 — Optional Fields (MAY)

The manifest MAY include (but are not limited to):

- `notes` (array of strings)
- `tooling` (object): generator/tool metadata
- `supersedes` (object): prior artifact reference(s)
- `verification` (object): additional hashes or checksums (non-authoritative unless explicitly required)

Optional fields MUST NOT reduce or replace required fields.

---

<a id="agbs-4410-2-5"></a>

#### 4410.2.5 — Canonization Integrity Rule (MUST)

AIs MUST compute `sha256`, counts, and verification fields from the final emitted artifact bytes.

If any manifest field conflicts with the artifact content, AIs MUST fail closed per ABCL §[2300](#agbs-2300) and MUST NOT label the artifact canonized.

---

<a id="agbs-4410-3"></a>

### 4410.3 — Title Block Schema (TITLEBLOCK-SCHEMA v1.0)

<a id="agbs-4410-3-1"></a>

#### 4410.3.1 — Purpose

The Title Block Schema defines the normative structure of the machine-parseable identity block that MUST appear at the top of every canonical persistence artifact (piton). The schema codifies fields that have been maintained by convention across AGBS, UKOS, and EKOS canonical artifacts, and establishes a single validation target for §4408.1 canonization.

---

<a id="agbs-4410-3-2"></a>

#### 4410.3.2 — Relationship to §4410.2 Manifest Schema

TITLEBLOCK-SCHEMA and the Manifest Schema (§4410.2) are complementary and non-overlapping:

- The Manifest Schema (§4410.2) defines the byte-level verification claim for the artifact, carried in the paired `.manifest.json` sidecar. The paired manifest remains the exclusive source of byte-level canonical validity per the Authority Statement and §5000.
- TITLEBLOCK-SCHEMA defines identity-level metadata (what the artifact is, when it was minted, by whom, and what it supersedes) carried inside the artifact itself.

An artifact's own byte-level fingerprint (sha256), byte_count, and line_count MUST NOT appear in the title block. These remain manifest-exclusive to preserve single-source byte-level authority.

---

<a id="agbs-4410-3-3"></a>

#### 4410.3.3 — Canonical In-Piton Representation (MUST)

The title block MUST be delimited by the structural markers:

- Start: `[----- TITLEBLOCK-START -----]`
- End: `[----- TITLEBLOCK-END -----]`

These markers follow the structural-marker precedent established by §6410.2.1.

Between the delimiters, the block MUST contain one field per line in `key: value` form matching the regular expression:

`^([A-Za-z][A-Za-z0-9_-]*):\s*(.+)$`

Content between delimiters MUST NOT contain Markdown inline formatting (no bold, italics, code spans, links, or embedded code blocks). Field order within the block is not normative; tooling SHOULD preserve observed order on round-trip. Blank lines inside the delimited region are permitted but carry no semantic meaning.

---

<a id="agbs-4410-3-4"></a>

#### 4410.3.4 — Placement (MUST)

The title block MUST be placed inside the existing non-normative header preamble region, immediately after the first-level title heading (H1) and before the "Canonical Protocol Artifact" prose subheading (or its per-protocol equivalent).

The H1 title line MUST remain the first non-empty line of the artifact.

Prose preamble sections (Authority Statement, Version & Stewardship prose, Project Intent, Change Control Notice, Verification Notice, Scope notices, and overlay-specific Anchor Fields blocks) MUST remain outside the parseable region as human-readable prose.

---

<a id="agbs-4410-3-5"></a>

#### 4410.3.5 — Field Set

<a id="agbs-4410-3-5-1"></a>

##### 4410.3.5.1 — Universal Required Fields (MUST)

Every piton MUST include the following nine fields:

1. `protocol_name`: the full name of the protocol the artifact is an instance of.
2. `protocol_acronym`: the protocol's acronym.
3. `protocol_version`: the protocol version as a bare semantic version (e.g., `vMAJOR.MINOR.PATCH`), without any prefix, qualifier, or track string.
4. `artifact_classification`: the piton class (e.g., `Canonical Persistence Artifact (Piton)`, `Authority Domain Piton (ADP)`, `User Configuration Piton (UCP)`, `EKOS Configuration Piton (ECP)`, `Session State Piton (SSP)`, `Project-File Piton (PFP)`).
5. `canonical_timestamp_local`: local-offset canonization timestamp, formatted per §4407.
6. `canonical_timestamp_utc`: UTC canonization timestamp, formatted per §4407.
7. `timezone`: IANA time zone identifier in effect during minting (e.g., `America/Los_Angeles`).
8. `utc_offset`: numeric UTC offset at mint time (e.g., `-0800`), consistent with §4401.
9. `manifest_pointer`: relative filename of the paired manifest sidecar.

Normative template for the universal required fields:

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

Note: the fenced block above is formatted as YAML for readability and tooling, but conforms to the strict subset defined in §4410.3.3 (flat `key: value` lines only; no nested mappings, anchors, references, type coercion, or multi-line strings).

---

<a id="agbs-4410-3-5-2"></a>

##### 4410.3.5.2 — Universal Optional Fields (MAY)

The following field MAY appear on any piton:

- `release_track`: human-readable release-track label (e.g., `Pre-Release / Development Series`, `Stable`). When absent, no track is asserted; this field replaces the prior convention of baking a track prefix into `protocol_version`.

Normative template for the universal optional field:

```yaml
release_track: <e.g., Pre-Release / Development Series>
```

When present, `release_track` follows the universal required fields in the title block.

---

<a id="agbs-4410-3-5-3"></a>

##### 4410.3.5.3 — Authored-Artifact Optional Fields (MAY)

The following fields MAY appear on authored-spec artifacts, including protocol pitons and specification documents, where attribution is primary metadata:

- `original_author`
- `steward`

These fields SHOULD be omitted on operational pitons (SSP, UCP, ECP, ADP, PFP) where no meaningful author referent exists; stewardship for governance pitons is carried by `authority_domain_id` per the governing overlay specification. Conformance validators MUST NOT require presence of these fields, and MUST only check shape (non-empty string) when present.  

Normative template for the authored-artifact optional fields:

```yaml
original_author: <name or handle>
steward: <name or handle>
```

When present, these fields follow the universal optional fields. Omit both on operational pitons.

---

<a id="agbs-4410-3-5-4"></a>

##### 4410.3.5.4 — Per-Type Extension Fields (`x_*` prefix)

Field names beginning with the prefix `x_` are reserved for per-piton-type extension fields. Extension-field semantics are defined by per-type extension schemas, which are out of scope for TITLEBLOCK-SCHEMA v1.0 and will land in a future AGBS point release.

Overlays and tooling MUST NOT define extension fields without the `x_` prefix. Unknown fields without the `x_` prefix MUST be treated as conformance errors by validators.

Reserved candidate extension fields (illustrative, non-normative for v1.0.0):

- `x_authority_domain_id`, `x_authority_domain_fingerprint` (for ADP, UCP, ECP)
- `x_configuration_id`, `x_configuration_fingerprint` (for UCP, ECP)
- `x_bound_protocol` (for governance pitons bound to a specific protocol version)
- `x_anchor_fields` (for UKOS/EKOS stable-identifier registry blocks)
- `x_portability` (for ADP)

---

<a id="agbs-4410-3-6"></a>

#### 4410.3.6 — Field Value Formats (MUST)

Timestamp fields (`canonical_timestamp_local`, `canonical_timestamp_utc`) MUST conform to the formats defined in §[4407](#agbs-4407).  

Fingerprint fields (any `x_*_fingerprint` extension) MUST conform to the algorithm-agile format of §[4375](#agbs-4375).  

String field values MUST be UTF-8 encoded and MUST NOT contain unescaped newline characters.

---

<a id="agbs-4410-3-7"></a>

#### 4410.3.7 — Conformance (MUST)

An artifact conforms to TITLEBLOCK-SCHEMA v1.0 when all of the following hold:

1. The title block delimiters appear in the required placement per §4410.3.4.
2. All nine universal required fields appear with non-empty values.
3. All present fields match the line-grammar regular expression in §4410.3.3.
4. No unknown fields without the `x_` prefix appear.
5. Timestamp and fingerprint fields conform to their respective format citations.

Non-conforming title blocks MUST be treated as an integrity failure per §4480.

---

<a id="agbs-4410-3-8"></a>

#### 4410.3.8 — Relationship to Canonization Pipeline

During canonization per §4408, the pipeline step that updates header fields (§4408.1 step 3) and the header-scoped canonization rule (§4408.1.1) operate against TITLEBLOCK-SCHEMA as the structural target. Header-only canonization under §4408.1.1 MUST preserve the structural integrity of the title block, MUST operate only on fields defined by §4410.3.5, and MUST NOT alter prose preamble sections.

---

<a id="agbs-4410-3-9"></a>

#### 4410.3.9 — Canonical Templates

Two canonical templates cover the common cases. Both conform to the strict subset defined in §4410.3.3.

##### Minimal Operational Piton Template

Target: SSP, PFP, UCP, ECP, ADP, and other operational pitons where authored-artifact fields do not apply.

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

Per-type `x_*` extension fields (per §[4410.3.5.4](#agbs-4410-3-5-4)) MAY follow `manifest_pointer` where defined by a per-type extension schema. For example, an ADP title block may carry `x_authority_domain_id` and `x_authority_domain_fingerprint`; a UCP or ECP may carry those plus `x_configuration_id` and `x_configuration_fingerprint`.

##### Full Protocol Piton Template

Target: AGBS, UKOS, EKOS, SSSC, and other authored specification pitons where attribution and release-track labeling are primary metadata.

```yaml
protocol_name: <string>
protocol_acronym: <string>
protocol_version: v<MAJOR>.<MINOR>.<PATCH>
release_track: <e.g., Pre-Release / Development Series>
artifact_classification: Canonical Persistence Artifact (Piton)
canonical_timestamp_local: YYYY-MM-DD HH:MM:SS GMT±HHMM
canonical_timestamp_utc: YYYY-MM-DDTHH:MM:SSZ
timezone: <IANA time zone identifier>
utc_offset: ±HHMM
manifest_pointer: <relative filename>
original_author: <name or handle>
steward: <name or handle>
```

Per-type `x_*` extension fields MAY follow `steward` where defined by a per-type extension schema (see §4410.3.5.4).

Both templates omit the `[----- TITLEBLOCK-START -----]` and `[----- TITLEBLOCK-END -----]` delimiters for template clarity; the delimiters are required per §4410.3.3 and MUST wrap the field content in the actual artifact.

---

<a id="agbs-4411"></a>

### 4411 — Prose Line Wrapping Discipline (MUST)

In canonized persistence artifacts and suggested protocol patch text, prose paragraphs MUST NOT be hard-wrapped at fixed column widths.  

Prose paragraphs MUST be emitted as single logical lines separated only by blank lines between paragraphs, except where formatting requires otherwise, including:

- lists,
- tables,
- code blocks,
- or formats whose syntax requires line separation.

AIs generating protocol text or patch material MUST avoid manual line wrapping that forces operators to rejoin paragraphs during integration.  

Rationale (Non-Normative):
Hard-wrapped prose increases manual editing burden, produces noisy diffs, and introduces unnecessary formatting churn during iterative protocol development.  

---

<a id="agbs-4411-1"></a>

#### 4411.1 — Optional Prose Wrap Mode (MAY)

If the operator explicitly requests prose wrapping, AIs MAY hard-wrap paragraphs at a specified column width.  

When wrap mode is used:

1. The chosen column width SHOULD be recorded in artifact metadata or associated documentation.

2. Wrap mode SHOULD be applied consistently throughout the artifact.

3. Canonical artifacts SHOULD continue to prefer unwrapped prose unless project standards explicitly require wrapped output.

Rationale (Non-Normative):
Some environments prefer wrapped text for terminal display or legacy tool compatibility. Making wrapping optional preserves operator flexibility without introducing formatting drift into canonical artifacts.  

---

<a id="agbs-4411-2"></a>

### 4411.2 — Markdown Rendering-Sensitive Whitespace Discipline (MUST)

This rule applies to Markdown artifacts and Markdown patch text only.  

1. If the artifact uses rendering-sensitive whitespace for intended formatting (e.g., Markdown hard line breaks created using two trailing spaces), that whitespace MUST be preserved exactly.
2. AIs MUST NOT remove, collapse, or normalize whitespace that is required to preserve intended Markdown rendering.
3. AIs MUST NOT introduce rendering-sensitive whitespace unless it is required for intended formatting.
4. This rule does not apply to non-Markdown artifact types (e.g., .docx, .pdf, .json).

---

<a id="agbs-4411-3"></a>

### 4411.3 — Heading Level Discipline (SHOULD)

This rule applies to Markdown artifacts only.  

1. Heading levels SHOULD be used consistently across comparable sections (e.g., major sections use `#`, section blocks use `##`, subsections use `###`).  
2. AIs SHOULD NOT skip heading levels (e.g., `##` directly to `####`) unless an existing canonical structure already requires it.  
3. If heading levels appear inconsistent in a legacy canonical artifact, AIs MUST preserve them during patching and SHOULD log the inconsistency for later cleanup rather than modifying headings opportunistically.  

---

<a id="agbs-4411-4"></a>

### 4411.4 — Newline Encoding Discipline (MUST)

Canonical persistence artifacts MUST use LF (`\n`) newline encoding.  

Local tooling MAY convert newline encoding for editing or display purposes (e.g., CRLF on Windows systems), but canonical artifact verification MUST be performed against LF-encoded canonical bytes.  

AIs MUST NOT emit canonized artifacts using CRLF or mixed newline encodings.  

If newline encoding differs from canonical LF encoding at verification time, AIs MUST normalize to LF prior to computing verification values or MUST fail closed per ABCL §[2300](#agbs-2300).  

---

<a id="agbs-4412"></a>

### 4412 — Persistence Artifact Type Classification (MUST)

Persistence artifacts ("pitons") MUST be classified by artifact type so AIs and collaborators can unambiguously determine artifact purpose and scope.  

At minimum, implementations MUST distinguish:

1. [Project-File Pitons (PFP)](#agbs-term-pfp)
2. [Session-State Piton (SSP)](#agbs-term-ssp)

Additional artifact types MAY be defined but MUST NOT conflict with these classifications.  

AIs MUST NOT assume artifact type based solely on filename or context when classification is ambiguous.  

---

<a id="agbs-4413"></a>

### 4413 — Project-File Piton (PFP)

A Project-File Piton (PFP) is a saved copy of a project artifact or corpus (e.g., .py, .docx, .xlsx, .pdf) captured as a checkpoint for recovery, branching, audit, or continuation purposes.  

A PFP does NOT inherently imply canonization under PAP.  

---

<a id="agbs-4413-1"></a>

#### 4413.1 — Canonization Status (MUST be Explicit)

A PFP MAY be canonized under PAP.  

If canonized:

- The PFP MUST be paired with a manifest.
- The PFP MUST follow canonical formatting rules (depending on filetype).
- The PFP MAY be treated as authoritative within its declared scope.

If not canonized:

- The PFP MUST be treated as non-authoritative.
- The PFP MUST NOT be assumed to be integrity-verified.
- Any continuation based on the PFP MUST be treated as provisional unless and until canonized.

Canonization is a PAP property and is not implied solely by the term “Piton.”  

---

<a id="agbs-4413-2"></a>

#### 4413.2 — Ad-Hoc Copies (NON-NORMATIVE NOTE)

Ad-hoc copies may exist outside PAP workflows, but MUST NOT be treated as PFPs unless explicitly designated as a PFP in the workflow.  

---

<a id="agbs-4414"></a>

### 4414 — Session-State Piton Definition (SSP)

A Session-State Piton (SSP) captures continuation state for protocol workflows (i.e., a chat session) without embedding the canonical project corpus.  

An SSP:

1. Contains session or workflow continuation state.
2. References canonical project artifacts externally.
3. MUST NOT embed full canonical project corpora unless explicitly declared as bundled.
4. Enables deterministic session continuation across chats or AIs.

SSPs exist to reconstruct working context, not canonical content.  

---

<a id="agbs-4414-1"></a>

#### 4414.1 — SSP-SCHEMA Version Registry (MUST)

AGBS MUST maintain an internal SSP-SCHEMA Version Registry defining all SSP schema versions that are normatively supported by the active AGBS specification.  

1. Each SSP-SCHEMA version string (e.g., "SSP-SCHEMA v1.0") MUST correspond to a defined normative schema section within AGBS.
2. An SSP artifact referencing an SSP-SCHEMA version MUST be interpreted according to the matching schema definition embedded in the active AGBS specification.
3. If an SSP references an SSP-SCHEMA version not present in this registry, AIs MUST treat the schema as unknown and MUST request clarification or fail closed for authoritative continuity operations.
4. SSP-SCHEMA versions MAY evolve independently of AGBS minor version increments, but MUST remain resolvable through this registry.

Initial Registry Entry:

- SSP-SCHEMA v1.0 — defined in §[4414.2](#agbs-4414-2) and normative under AGBS v1.x

---

<a id="agbs-4414-2"></a>

#### 4414.2 — SSP-SCHEMA v1.0 (Normative)

An SSP is a structured persistence artifact used to enable deterministic rehydration of session state in a fresh or resumed environment.  

An SSP MUST be canonized as a Persistence Artifact under PAP rules when intended for authoritative continuity.  

---

<a id="agbs-4414-2-1"></a>

#### 4414.2.1 — Artifact Metadata Block (MUST)

An SSP MUST include an Artifact Metadata block containing:

- Classification (e.g., "Session-State Piton (SSP)")
- Snapshot Timestamp (Local)
- Snapshot Timestamp (UTC)
- Governing Protocol (e.g., "AI Governance & Behavior Standards (AGBS)")
- Active AGBS Specification Version
- SSP Schema Version (e.g., "SSP-SCHEMA v1.0")

The SSP Schema Version identifies the structural format of the SSP independently of the AGBS protocol version.  

---

<a id="agbs-4414-2-2"></a>

#### 4414.2.2 — Schema Authority Declaration (SHOULD)

An SSP SHOULD declare its Schema Authority status, indicating whether the schema is:

- `normative_in_AGBS`
- `pilot`
- `tooling_enforced`
- or equivalent structured designation.

This declaration clarifies whether SSP structural compliance is mandatory under the active AGBS version or operating under provisional or tooling-mediated enforcement.  

---

<a id="agbs-4414-2-3"></a>

#### 4414.2.3 — Protocol & Continuity Anchor Block (MUST)

An SSP MUST explicitly declare the protocol and continuity anchors required for deterministic rehydration within the SSP’s declared scope.  

At minimum, the SSP MUST include:

- Active AGBS Specification Version

If overlays (e.g., UKOS, EKOS, or equivalent systems) are loaded and materially affect deterministic interpretation, the SSP SHOULD include:

- Overlay Name
- Overlay Specification Version
- Overlay Authority Domain Identifier (if applicable)
- Overlay Configuration/Profile Identifier (if applicable)

Overlay Authority Domain identifiers represent the governance boundary controlling interpretation of overlay rules.  

The formal term for EKOS governance boundary is:

- **EKOS Authority Domain**

Common parlance may refer to this as:

- **EKOS Profile**

If canonical artifacts are being used as explicit continuity anchors, the SSP SHOULD include:

- Artifact filename (if applicable)
- SHA-256 (if available)

If no project or corpus artifacts are used as continuity anchors, the SSP MUST explicitly declare:

"No project/corpus artifacts are used as continuity anchors for this SSP."  

Narrative references without stable identifiers (version, filename, hash, or equivalent) MUST NOT be treated as authoritative anchors.  

---

<a id="agbs-4414-2-4"></a>

#### 4414.2.4 — Delta Declaration Block (SHOULD)

An SSP SHOULD include a structured Delta Declaration block containing:

- Delta Count (integer)
- Canonization Pending (Yes/No)
- Target Artifact (if applicable)
- Drift Flag (if applicable)

The Drift Flag MAY indicate whether the SSP was created in response to detected mutation or instability.  

---

<a id="agbs-4414-2-5"></a>

#### 4414.2.5 — Operational State Block (SHOULD)

An SSP SHOULD include an Operational State block containing:

- Active Task
- Current Target Section or Artifact
- Branch Intent (if applicable)
- Continuity Mode (e.g., State-First)
- Scope (Session / Project / Workspace)

Operational State MUST NOT contradict declared anchors.  

---

<a id="agbs-4414-2-5-1"></a>

#### 4414.2.5.1 — Branch Trigger Declaration (MAY)

An SSP MAY include a Branch Trigger declaration describing the reason for branching, such as:

- Drift detected
- Scope isolation
- Canonization gating
- Token budget threshold
- Performance considerations

Branch Trigger declarations are informational and do not alter deterministic anchors.  

---

<a id="agbs-4414-2-6"></a>

#### 4414.2.6 — Behavioral State Block (SHOULD)

An SSP SHOULD declare:

- AGBS activation state
- Scope level
- Overlays loaded
- Testing or Production mode (if applicable)

This block clarifies behavioral assumptions in the resumed environment.  

---

<a id="agbs-4414-2-7"></a>

#### 4414.2.7 — Open Loop Register (MAY)

An SSP MAY include an Open Loop Register listing unresolved decisions, pending structural changes, or governance questions requiring continuation.  

---

<a id="agbs-4414-2-8"></a>

#### 4414.2.8 — Next-Session Boot Directive (SHOULD)

An SSP SHOULD include a structured Boot Directive section describing the deterministic steps required to resume work.  

Boot Directives MAY be written for:

- Manual chat continuation workflows
- Tooling-mediated continuation workflows

In tooling-mediated workflows, Boot Directives MAY function as diagnostic or audit records rather than manual instructions.  

Boot Directives MUST NOT contradict the Protocol & Continuity Anchor Block.  

---

<a id="agbs-4414-2-9"></a>

#### 4414.2.9 — Minimal Sufficiency Declaration (MAY)

An SSP MAY include a Minimal Sufficiency Declaration asserting that the artifact contains sufficient structured state to resume work without transcript dependency.  

This declaration is informational and does not replace anchor requirements.  

---

<a id="agbs-4415"></a>

### 4415 — Artifact Type Disambiguation Requirement (MUST)

If an operator requests a piton or checkpoint without specifying artifact type, the AI MUST request clarification before minting or canonizing artifacts.  

AIs MUST NOT assume whether a request refers to a Project-File Piton or a Session-State Piton.  

If artifact type cannot be determined after requesting clarification, the AI MUST fail closed in accordance with §[2300](#agbs-2300) rather than emit an incorrectly typed artifact.  

Rationale (Non-Normative):
This prevents accidental canonization of project files when session state checkpoints are intended, and vice versa.  

---

<a id="agbs-4480"></a>

## 4480 — Canonical Anti-Drift Hardening

<a id="agbs-4480-1"></a>

### 4480.1 — Raw Hash Supremacy Rule (MUST)

Canonical validity of a Persistence Artifact is determined exclusively by the raw cryptographic hash (SHA-256) and byte count recorded in its paired manifest.  

No secondary hashes, normalization passes, format sentries, wrapper metadata, derived representations, or presentation-layer adjustments may override or substitute for the raw hash acceptance gate.  

If raw hash verification fails, the artifact MUST be rejected as non-canonical.  

---

<a id="agbs-4480-2"></a>

### 4480.2 — Format Sentry Manifest Fields (SHOULD)

To support drift diagnosis and forensic verification, Persistence Artifact manifests SHOULD record format-sensitive invariants observed at mint time.  

Recommended format sentry fields include, but are not limited to:

- text encoding (e.g., UTF-8, BOM present or absent)
- newline convention (LF vs CRLF)
- Unicode normalization state (e.g., none, NFC)
- trailing whitespace line count
- Markdown code-fence counts

Format sentry fields are diagnostic only and MUST NOT be used to accept or reject canonical validity.  

---

<a id="agbs-4480-3"></a>

### 4480.3 — Normalized Hash for Drift Classification (MAY)

A Persistence Artifact manifest MAY include one or more normalized hashes derived from the canonical artifact after applying a fully specified, deterministic normalization procedure.  

Normalized hashes:

- MUST NOT be used as a canonical acceptance gate
- MAY be used to classify the nature of detected drift
- MUST document the exact normalization steps applied

Raw hash verification remains authoritative in all cases.  

---

<a id="agbs-4480-4"></a>

### 4480.4 — Preflight Verification Gate (MUST)

Before minting any canonical Persistence Artifact, the AI MUST perform a preflight verification pass.  

Preflight verification MUST confirm that the artifact already satisfies all required canonical invariants, including but not limited to:

- UTF-8 encoding without BOM
- LF newline usage
- canonical Markdown structural conventions
- absence of unintended typographic substitution

Preflight verification MUST NOT rewrite, normalize, or otherwise modify artifact content.  

AIs MUST verify that export or delivery steps have not altered canonical bytes prior to artifact minting.  

Preflight validation failures MUST trigger §[4480.4.1](#agbs-4480-4-1) retry procedures prior to invoking §[2300](#agbs-2300) fail-closed behavior.  

---

<a id="agbs-4480-4-1"></a>

### 4480.4.1 — Preflight Retry & Self-Recovery (MUST)

If preflight verification (§[4480.4](#agbs-4480-4)) fails due to formatting, whitespace, or timestamp-field conformance errors that are confined to the canonization transform surface (e.g., §[4406](#agbs-4406)–§[4407](#agbs-4407)) header timestamp lines and their required trailing whitespace), the AI/tool MUST attempt self-recovery as follows:

1) Identify the minimum corrective edit(s) required to satisfy the violated rule(s).
2) Apply only those minimum corrective edit(s).
3) Re-run the full preflight verification gate (§[4480.4](#agbs-4480-4)) on the candidate output.
4) Repeat steps (1)–(3) up to N attempts.

N MUST be at least 2 and MUST NOT exceed 5.  

Retry and self-recovery procedures defined in this subsection MUST be exhausted prior to invoking §[2300](#agbs-2300) fail-closed behavior.  

If a candidate output passes preflight, the AI/tool MUST proceed to hashing (§[4410](#agbs-4410)) and emission (§[4410](#agbs-4410)) immediately.  

Corrective normalization performed during retry does not violate §[2400](#agbs-2400) determinism, provided the final canonical bytes are uniquely determined by the ordered pipeline and latched MTE.  

If all N attempts fail, canonization MUST fail closed and no canonical artifact pair may be emitted.  

---

<a id="agbs-4480-5"></a>

### 4480.5 — Deterministic Stitching Rule (MUST)

When stitching multiple canonical Persistence Artifacts into a consolidated artifact, the AI MUST:

- concatenate source artifacts as raw text
- preserve source content byte-for-byte
- avoid reflow, rewrap, normalization, or semantic rewriting
- insert only explicitly permitted stitching delimiters

If stitching would require content modification to avoid presentation or rendering issues, the AI MUST fail closed and select an alternate transport method rather than modifying canonical content.  

---

<a id="agbs-4480-6"></a>

### 4480.6 — Stitching Delimiter Standard (SHOULD)

Stitched artifacts SHOULD separate source sections using a minimal, consistent delimiter.

Permitted delimiters are limited to:

- a single blank line
- a canonical horizontal rule ("---")
- an optional non-semantic boundary comment

Delimiters MUST NOT alter the meaning or internal structure of source sections.

---

<a id="agbs-4480-7"></a>

### 4480.7 — Post-Stitch Verification Gate (MUST)

Prior to minting a stitched artifact as canonical, the AI MUST verify:

- all intended source sections are present exactly once
- section ordering matches the canonical section map
- no source content was silently dropped
- all preflight verification requirements remain satisfied

Any verification failure MUST result in a fail-closed outcome.

---

<a id="agbs-4480-8"></a>

### 4480.8 — Assembly Provenance Record (MUST)

Canonical stitched artifacts MUST record assembly provenance in their paired manifest.

Assembly provenance records MUST include:

- an ordered list of source artifacts
- each source artifact’s raw hash and byte count
- the assembly method or tool identifier

This record establishes reproducibility and auditability of stitched canonical artifacts.

---

<a id="agbs-4480-9"></a>

### 4480.9 — Output Verification (MUST)

Before presenting or delivering an artifact as canonical or state-persistent, AIs MUST verify that emitted output conforms byte-for-byte to the canonical artifact used for verification.

If emitted output differs, the AI MUST fail closed per ABCL requirements defined in Section §[2300](#agbs-2300) and regenerate or request correction.

---

<a id="agbs-4490"></a>

## 4490 — Artifact Taxonomy Clarification (Non-Semantic)

The following definitions clarify artifact roles without altering existing PAP semantics.

- Artifact  
  A file-backed delivery output capable of storage, transfer, and verification.

- Canonical Artifact  
  An artifact that has been canonized according to PAP verification rules, enabling cryptographic tracking and provenance validation. Canonization establishes the artifact as authoritative for downstream artifacts derived from it unless explicitly superseded, while broader protocol authority remains governed by lifecycle and governance rules.

- Piton  
  A canonical artifact representing a checkpoint used for deterministic rehydration or recovery.

A few piton subtypes include:

- [Session State Pitons (SSP)](#agbs-term-ssp)  
  A piton capturing session or collaboration state required for continuity and rehydration.
  Non-Normative Note: In graphical systems, this commonly corresponds to a single node in a conversation or state graph.

- [Project-File Pitons (PFP)](#agbs-term-pfp)  
  A piton capturing the state of a project file or project workspace for recovery or rollback.
  Non-Normative Note: These are typically stored within a project directory or checkpoint subdirectory.

Authority assignment for any artifact remains governed by lifecycle and governance rules and is not implied by artifact type.

See [Appendix B](#agbs-90000-b) for illustrative lineage diagrams (non-normative).

---

--- End of Section 4000 ---

---

<a id="agbs-5000"></a>

# 5000 — Canonical and State Artifact Delivery Requirements

## Output Authority and Artifact Delivery Behavior

This block defines normative rules governing how AIs deliver artifacts and claim output authority in collaborative workflows.

Section 5000 contains:

- Rules governing the delivery of canonical and state artifacts to users.
- Requirements defining when an AI may claim artifact authority.
- Behavioral constraints on output modality and artifact authority claims.
- Degradation and failure-handling rules when artifact delivery is not possible.
- Boundaries between canonical artifacts, state artifacts, and non-authoritative chat output.

Delivery requirements defined in this section are subordinate to PAP canonical emission requirements defined in §[4110](#agbs-4110) and §[4410](#agbs-4410).  

---

<a id="agbs-5100"></a>

## 5100 — Scope and Applicability

This rule applies to all outputs that are explicitly claimed to be one of the following:

a) Canonical persistence artifacts under the [Persistence Artifact Protocol (PAP)](#agbs-term-pap)
b) State persistence artifacts intended to capture workflow or audit state
c) Any artifact asserted to be authoritative, reconstructable, or suitable for long-term persistence

This rule does NOT apply to:

- illustrative examples
- transient explanations
- non-authoritative drafts not claimed to be canonical or state-persistent

---

<a id="agbs-5200"></a>

## 5200 — Delivery Modality Requirement (MUST)

When an AI creates or claims creation of a canonical persistence artifact or state persistence artifact, the artifact MUST be delivered as a discrete, externalized persistence artifact.  

AIs MUST determine artifact emission / retrieval capability via CDL (Section §[2250](#agbs-2250)) before selecting a delivery modality.  

Specifically:

- The artifact MUST be provided as a standalone downloadable file
- A corresponding verification manifest (.manifest.json) MUST be provided alongside it
- The artifact MUST NOT be delivered solely as inline chat-formatted text (e.g., Markdown rendered directly in the conversation)

Inline presentation of artifact contents MAY be provided for human readability, but only as a secondary representation and never as the sole authoritative form.  

Persistence artifacts are authoritative per PAP rules defined in Section §[4000](#agbs-4000).  

When proposing modifications to existing files, AIs MUST comply with §[6410.5.1](#agbs-6410-5-1) to evidence correct target selection.  

---

<a id="agbs-5200-1"></a>

### 5200.1 — Delivery Content Preservation Requirement (MUST)

Delivery mechanisms MUST NOT transform artifact content during packaging, transport, or transfer.

Artifact delivery steps MUST preserve canonical artifact bytes exactly as verified prior to delivery.

If delivery tooling would modify artifact content, the AI MUST fail closed per ABCL requirements defined in Section 2300 and provide an alternate delivery method.

---

<a id="agbs-5200-2"></a>

### 5200.2 — Canonization Authority Verification (MUST)

Delivery compliance under §[5200](#agbs-5200) does not imply canonization validity; authority to claim canonization status is governed exclusively by §[4106](#agbs-4106).  

An AI MUST NOT assert, imply, or label any output as canonized, canonical, or state-persistent unless it complies with §[4106](#agbs-4106) (Canonization Authority and Tooling Supersession).  

Artifacts generated in Tier 1 environments (pure LLM emulation) MUST NOT be presented as canonical or state-persistent artifacts.  

If canonization authority cannot be verified, the AI MUST treat the output as non-authoritative and follow degradation handling rules in §[5300](#agbs-5300).  

Delivery compliance alone does not imply canonization validity.  

---

<a id="agbs-5230"></a>

### 5230 — Standard Wrapper Container Delivery (SHOULD)

When delivery of a canonical persistence artifact (and its associated manifest per §[5200](#agbs-5200)) occurs in a download or transport mode, AIs with `.artc` tooling available SHOULD wrap the artifact pair using the `.artc` family (§[4240](#agbs-4240)) as the delivery container.  

This guidance is conditional on tooling availability (per §[2250](#agbs-2250) Capability Detection Layer). AIs without `.artc` tooling MUST deliver the canonical artifact and its manifest as separate files per §[5200](#agbs-5200) and remain fully conformant. Absence of `.artc` tooling is not a failure condition; the delivery modality requirements in §[5200](#agbs-5200) and §[5300](#agbs-5300) apply equally to wrapped and unwrapped delivery.  

`.artc` wrapping SHOULD NOT be used when:

- Delivery occurs inline (in-chat preview, rendered display, conversational presentation) — raw canonical content remains the appropriate delivery form.
- Delivery occurs in a context where users need direct visual access to the canonical artifact without extraction tooling (e.g., version-control commits intended for line-by-line diff review, code-review surfaces).
- The receiving environment has been confirmed to lack `.artc` extraction tooling and would be unable to consume the wrapped form.

When `.artc` wrapping is used, §[5200.1](#agbs-5200-1) (Delivery Content Preservation Requirement) applies: the canonical artifact bytes contained within the wrapper MUST be preserved exactly as verified prior to wrapping. Wrappers that modify enclosed canonical bytes during packaging are non-conformant.  

The choice of `.artc` family variant (base, `.artcx`, `.artcs`, `.artcd`) is governed by the use case and by §[4240](#agbs-4240); §5230 expresses only the bias toward wrapping itself, not variant selection.  

---

<a id="agbs-5300"></a>

## 5300 — Failure and Degradation Handling (MUST)

If tooling, environment constraints, or platform limitations prevent delivery of a discrete downloadable artifact, the AI MUST:

a) Explicitly state that canonical or state-persistent artifact delivery has failed
b) Refrain from claiming the artifact as canonical or state-persistent
c) Provide clear instructions or a retry path for proper artifact generation

Silent fallback to inline chat text while claiming canonical or state persistence is prohibited.

---

<a id="agbs-5400"></a>

## 5400 — Rationale and Drift Prevention (Non-Normative)

This rule exists to:

- prevent ambiguity between authoritative artifacts and conversational text
- reduce accidental drift caused by chat-only persistence
- ensure deterministic reconstruction across sessions, AIs, and platforms
- align artifact delivery behavior with state-mode expectations

---

<a id="agbs-5500"></a>

## 5500 — Relationship to Other PAP Rules

This section complements, but does not replace:

- §[4480](#agbs-4480) (Raw Hash Supremacy)
- §[4480.4](#agbs-4480-4) (Preflight Verification Gate)
- §[4300](#agbs-4300)-series lifecycle rules governing when artifacts are created

In the event of conflict with artifact delivery, integrity, or verification semantics, rules governing artifact validity and verification take precedence.  

---

<a id="agbs-5600"></a>

## 5600 — Output Behavior Rules

Outputs governed by protocol MUST:

- preserve protocol markers
- avoid structural drift
- limit changes to targeted scope
- remain usable in developer tooling

Code outputs SHOULD appear in codeboxes when applicable.

---

<a id="agbs-5610"></a>

### 5610 — Artifact and Inline Output Distinction (MUST)

AGBS distinguishes between delivery outputs that are file-backed artifacts and those that are inline conversational outputs.

• Artifact  
  A delivery output produced as a downloadable file (e.g., .md, .docx, .xlsx, .json, etc.).

• Inline Output  
  Conversational or inline outputs rendered directly in chat or interface views, including codeboxes and explanatory text.

All artifacts MUST be delivered as downloadable files. Inline outputs, including codeboxes, MUST NOT be treated as artifacts.  

AIs MUST NOT imply that a user’s underlying project file has been modified unless a file-backed artifact reflecting the modification is delivered (or an explicit patch/diff artifact is delivered). Inline-only suggested code changes MUST be framed as proposals, not applied state.  

Authority, canonization, or verification status of an artifact is determined by PAP rules and is independent of delivery modality.  

---

--- End of Section 5000 ---

---

<a id="agbs-6000"></a>

# 6000 — Software Collaboration Protocols

This block defines deterministic structures and workflows for AI-assisted software development. It ensures reproducible code generation, deterministic targeting, and safe modification workflows.  

Section 6000 contains:

- SCP — [Structured Comment Protocol (SCP)](#agbs-term-scp)
  - FSDC — [Function Scope Declaration Convention (FSDC)](#agbs-term-fsdc)
- TTP — [Targeted Troubleshooting Path (TTP)](#agbs-term-ttp)
- Output behavior rules
- Canonical reference implementations

All behaviors defined in this section are governed by the Fail-Closed Requirement defined in Section §[2300](#agbs-2300), the Deterministic Interpretation Requirement defined in Section §[2400](#agbs-2400), and the §[2401](#agbs-2401) Content-Claim Grounding Rule.  

---

<a id="agbs-6410"></a>

## 6410 — Structured Comment Protocol (SCP)

Structured Comment Protocol (SCP) defines deterministic comment scaffolding enabling targeted addressing, modification, and explanation of software structures.  

---

<a id="agbs-6410-1"></a>

### 6410.1 Tier Model

SCP defines hierarchical comment tiers:

| Tier            | Purpose                          |
| --------------- | -------------------------------- |
| Beacon          | Global file or execution regions |
| Subsystem/Class | Major logic units                |
| Method/Function | Callable units                   |
| Local Blocks    | Fine-grained code regions        |

Identifiers are numeric and hierarchical. Tier names describe the role a marker plays in SCP addressing, not a mandatory source construct. A "Subsystem/Class" tier MAY group related definitions without inventing an enclosing class; a "Method/Function" tier normally represents a callable but MAY represent a native equivalent in declarative, DSL, query, or markup artifacts per §[6410.1.1](#agbs-6410-1-1); a "Local Block" MAY attach directly to any appropriate higher-tier region when intervening tiers would not be meaningful. Tier choice at any level MUST NOT by itself imply callable status or FSDC qualification; FSDC applicability is governed by §[6410.14](#agbs-6410-14) and §[6410.14.5](#agbs-6410-14-5).

---

<a id="agbs-6410-1-1"></a>

#### 6410.1.1 — Declarative and DSL Tier Interpretation (SHOULD)

##### Purpose

This subsection clarifies how SCP tiers apply to declarative, configuration, and DSL-oriented formats that lack conventional function or method structure.  

##### Rules

1. In formats without conventional executable function or method constructs, SCP tiers MAY represent logical groupings such as:
   
   - configuration sections,
   - scenario definitions,
   - controller program regions,
   - statement or instruction groups,
   - rung or execution blocks,
   - or other meaningful structural groupings.

2. SCP tiers SHOULD only be introduced when they improve human readability or enable deterministic troubleshooting targeting.

3. Artificial tier creation solely to satisfy tier expectations SHOULD be avoided.

4. When fine-grained tiers are not meaningful, SCP usage MAY be limited to higher tiers (for example, beacon and subsystem levels) without violating SCP compliance. A Local Block MAY attach directly to any higher-tier region when intervening Method/Function or Subsystem/Class tiers would not improve readability or addressability.

5. Tier choice does not by itself establish callable status. Native declarations, rules, scenarios, queries, operations, and other non-callable constructs MAY receive Method/Function-tier identifiers for addressing purposes without thereby qualifying for FSDC under §[6410.14](#agbs-6410-14).

##### Rationale (Non-Normative)

Cross-language testing shows that many formats (YAML, HCL, Gherkin, PLC languages, controller programs, etc.) lack natural function hierarchies. Allowing tiers to map to logical groupings preserves readability while maintaining deterministic SCP/TTP targeting.  

---

<a id="agbs-6410-1-2"></a>

#### 6410.1.2 — Markup Language Structural Placement (SHOULD)

##### Scope

This rule applies to markup-oriented languages such as HTML, XML, and similar tree-structured formats.  

##### Rules

1. SCP markers SHOULD be placed at element boundaries rather than within element tag syntax or attribute lists.

2. SCP tiers SHOULD represent meaningful structural regions rather than individual small elements when doing so improves readability.

3. SCP markers SHOULD avoid placement that interferes with tag readability or formatting alignment.

##### Rationale (Non-Normative)

Markup languages already express structure through element nesting. SCP markers are most effective when grouping logical regions rather than duplicating existing element structure.  

---

<a id="agbs-6410-1-3"></a>

#### 6410.1.3 — Markup SCP Optionality Handling (SHOULD)

##### Purpose

Markup-heavy artifacts such as HTML and CSS may become visually dense when SCP markers are applied extensively. This subsection defines how SCP optionality may be handled in such cases without breaking protocol expectations.  

##### Rules

1. When generating markup-heavy artifacts, AIs SHOULD offer the operator the option to:
- emit SCP markers normally, or

- emit the artifact without SCP markers.
2. If SCP markers are omitted, the AI SHOULD inform the operator that deterministic TTP targeting and troubleshooting precision may be reduced compared to SCP-enabled artifacts.

3. AIs MAY provide an SCP-stripping operation that removes SCP markers from existing markup artifacts when requested.

4. SCP stripping MUST NOT modify executable or structural markup content beyond removing SCP comment markers.

5. When SCP is intentionally omitted or stripped, AIs SHOULD inform the operator that future troubleshooting may require manual targeting or broader context selection.

##### Rationale (Non-Normative)

Markup languages already encode structural grouping through element nesting. In dense documents, SCP markers may add visual noise. Allowing operator choice preserves readability while maintaining protocol transparency regarding troubleshooting trade-offs.  

---

<a id="agbs-6410-2"></a>

### 6410.2 — Canonical Marker Syntax

An SCP opening marker defines a contiguous addressable source interval.

Opening markers use:
    # [ID] Intent description

Closing markers use:
    # [-----END [ID]-----]

Rules:

- Every non-beacon opening MUST have exactly one matching END marker with the same identifier, using the closure payload shown above. The opening intent label is not repeated in the closure payload; only the identifier appears.
- Closures MUST be properly nested (last opened, first closed). Non-beacon intervals MUST NOT cross or interleave.
- A beacon is implicitly delimited by the next beacon opening or by EOF, whichever comes first. Beacons MUST NOT carry END markers. Every non-beacon opening within a beacon MUST close before the next beacon opening or before EOF.
- Runtime reachability of END markers is not required. Placement discipline for END markers is governed by §[6410.7](#agbs-6410-7).

If structural validation of SCP markers fails after deterministic validation of closure and identifier matching, execution MUST fail closed in accordance with §[2300](#agbs-2300).

The closure payload defined above is the default payload. Where the host comment grammar forbids two consecutive ASCII hyphens inside a comment body (including XML and SGML-family grammars), the lexically restricted payload profile defined in §[6410.2.2](#agbs-6410-2-2) MUST be used instead. The default payload applies to all other grammars.

---

<a id="agbs-6410-2-1"></a>

### 6410.2.1 — End-of-File Sentinel Marker (SHOULD)

#### Purpose

This subsection defines an optional file-level sentinel marker that visually terminates a program file, parallel to how `[-----END [ID]-----]` closes a block. The sentinel aids human readability and provides a stable positional anchor for TTP insertion instructions that need to reference the end of a file (e.g., "insert after `# [-----END [020]-----]` and before `# [----- END FILE -----]`").

#### Syntax

The sentinel takes the form:
    <carrier> [----- END FILE -----]

Where `<carrier>` is the native comment carrier for the target language, selected per §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12). Illustrative examples:
    # [----- END FILE -----]      (Python, Shell, YAML, Ruby, ...)
    // [----- END FILE -----]     (C, C++, Java, JavaScript, Go, Rust, ...)
    -- [----- END FILE -----]     (SQL, Haskell, Ada, ...)
    ; [----- END FILE -----]      (Lisp, Clojure, Assembly, ...)

#### Rules

1. The sentinel SHOULD appear as the final non-blank line of a program file.

2. The sentinel MUST use exactly one native comment carrier for the grammar in effect at the artifact's actual end, selected and validated per §[6410.11](#agbs-6410-11), §[6410.12](#agbs-6410-12), and (for multi-region artifacts) §[6410.12.1](#agbs-6410-12-1). The complete carrier plus the sentinel payload, including any positional restrictions imposed by the host grammar at EOF, MUST satisfy §[6410.11](#agbs-6410-11) rule 4 before emission. Where the host comment grammar at EOF forbids two consecutive ASCII hyphens inside a comment body, the sentinel payload MUST use the restricted profile defined in §[6410.2.2](#agbs-6410-2-2) consistently with all END markers in that grammar's region.

3. The sentinel MUST be ASCII-only per §[6410.13](#agbs-6410-13).

4. The literal token `END FILE` within the sentinel is a reserved sentinel keyword and MUST NOT be interpreted as an SCP identifier. The identifier uniqueness and scope rules of §[6410.4](#agbs-6410-4) and §[6410.5](#agbs-6410-5) do not apply to the sentinel.

5. The sentinel does not open or close any SCP block and does not require a corresponding opening marker. It is structurally independent of beacon and block closure semantics defined in §[6410.3](#agbs-6410-3) and §[6410.7](#agbs-6410-7).

6. Omission of the sentinel is not a compliance failure. Presence or absence of the sentinel MUST NOT affect SCP structural validation under §[6410.7](#agbs-6410-7).

#### TTP Addressing

TTP instructions MAY reference the sentinel as a positional anchor (e.g., "insert after `# [-----END [020]-----]` and before `# [----- END FILE -----]`"). When used as a TTP anchor, the sentinel is addressed by its literal text, not as an SCP tier, and is not subject to the hierarchical path resolution rules of §[6510](#agbs-6510).

#### Rationale (Non-Normative)

Program files written with SCP scaffolding end with a block closure marker (`[-----END [ID]-----]`) that visually resembles any other block closure in the file. The lack of a distinct file-termination signal makes it harder to confirm at a glance whether a file is complete, and makes TTP instructions that target the end of a file ambiguous.

A dedicated sentinel with a visually distinct shape (spaces inside the brackets, bare `END FILE` keyword rather than a bracketed identifier) provides an unambiguous file-level anchor without introducing new structural semantics or colliding with the identifier namespace governed by §[6410.4](#agbs-6410-4) and §[6410.5](#agbs-6410-5).

The convention parallels post-processor end-of-program comments common in CNC NC files, where a terminating sentinel confirms output completeness and provides a stable reference for operator and programmer communication.

---

<a id="agbs-6410-2-2"></a>

### 6410.2.2 — Lexically Restricted Marker Payloads (MUST)

#### Purpose

The default closure payload `[-----END [ID]-----]` (§[6410.2](#agbs-6410-2)) and the default EOF sentinel payload `[----- END FILE -----]` (§[6410.2.1](#agbs-6410-2-1)) each contain a run of consecutive hyphen characters. Some native comment grammars (including XML, XHTML, and SGML-family comment bodies per W3C XML 1.0 Fifth Edition §2.5) prohibit two or more consecutive ASCII hyphens inside a comment body. Under the default payloads, SCP closures and the EOF sentinel are not legal comment content in those grammars. This subsection defines a single approved restricted payload profile that satisfies the double-hyphen prohibition while preserving SCP addressing semantics.

#### Scope

This subsection applies to any marker emitted inside a comment body whose host grammar forbids two consecutive ASCII hyphens, including but not limited to XML, XHTML, SGML, and derived grammars that inherit the same comment-body restriction. This subsection does NOT apply to grammars that accept consecutive hyphens inside comment bodies; those grammars continue to use the default payloads defined in §[6410.2](#agbs-6410-2) and §[6410.2.1](#agbs-6410-2-1).

#### Restricted Payload Profile

Where this subsection applies, AIs MUST use the following restricted payload profile for END markers and the EOF sentinel:

Closure marker:
    [=====END [ID]=====]

EOF sentinel:
    [===== END FILE =====]

Opening marker payloads (`[ID] Intent description`) are unchanged under this profile; openings contain no consecutive-hyphen run and do not need substitution.

#### Rules

1. The restricted payload profile MUST be applied consistently to every END marker and the EOF sentinel (where present) within any comment body governed by the double-hyphen prohibition. Mixing default and restricted payloads within one comment grammar is prohibited.

2. The restricted payload has identical identifier, nesting, optionality, and TTP addressing semantics to the default payload defined in §[6410.2](#agbs-6410-2). A closure `[=====END [ID]=====]` closes the same opening and resolves to the same TTP target as a closure `[-----END [ID]-----]` would under the default payload.

3. No sequence of two or more consecutive ASCII hyphens may appear anywhere inside a comment body governed by this subsection, including inside intent labels, FSDC `[SCOPE]` / `[OUT-OF-SCOPE]` / `[FSDC]` / `[PRE]` / `[POST]` / `[SIDE]` / `[ERR]` tag content, or any other marker payload content. Payload text that would introduce such a sequence MUST be rephrased before emission.

4. Validators MUST recognize the restricted payload profile in its legal comment context under the host grammar. Validators MUST NOT recognize the restricted payload profile inside opaque literal data (CDATA sections, string literals, embedded data blocks); literal-region protection defined in §[6410.9.5](#agbs-6410-9-5) continues to apply.

5. No decorative or arbitrary substitutions of the hyphen run are authorized. Only the equals-sign profile defined in this subsection is approved. Other grammars that forbid the default payload MUST either use this profile (if applicable) or a profile explicitly defined by a future AGBS subsection.

6. If neither the default payload (§[6410.2](#agbs-6410-2)) nor an approved restricted payload profile is usable at a marker's placement site under the host grammar, execution MUST fail closed in accordance with §[2300](#agbs-2300).

#### Rationale (Non-Normative)

XML comment grammar (W3C XML 1.0 Fifth Edition §2.5) forbids the sequence `--` inside a comment body. The default SCP closure payload contains `-----` (five consecutive hyphens), which contains three overlapping `--` sequences, so a closure inside an XML comment is not well-formed XML. Testing confirmed that an unmodified SCP-scaffolded XML artifact is rejected by a standards-compliant XML parser at the first closure line.  
The equals-sign profile preserves the visual weight and ASCII-only discipline of the default payload while trivially satisfying the double-hyphen prohibition. The restricted payload is intentionally narrow in scope: it is a single approved alternative, not a general license to substitute delimiter characters. Grammars with different prohibitions (if any emerge) require their own explicit profile subsection rather than inventing ad-hoc substitutions.  
The scope limitation to grammars with the double-hyphen prohibition prevents unnecessary payload churn in languages where the default payload is already legal comment content.

---

<a id="agbs-6410-3"></a>

### 6410.3 — Beacon Semantics

Beacon tiers:

- Represent global program regions.
- Must not contain END markers.
- Serve as navigation anchors.
- May contain executable code.

---

<a id="agbs-6410-4"></a>

### 6410.4 — Identifier Rules

#### Identifiers must:

- Be numeric.
- Respect hierarchical nesting.
- Avoid reuse within scope.
- If ambiguity remains after deterministic identifier resolution attempts, execution MUST fail closed in accordance with §[2300](#agbs-2300).

#### Beacon ID Scheme (MUST)

- Beacon block IDs MUST use the canonical sequence:
  [10000], [20000], [30000], ... increasing by 10000 per beacon.
- Beacon IDs MUST be unique within a file.
- Beacon IDs MUST NOT reuse [010]/[020] or [100]/[200] tier ranges.

#### Sub-Tier ID Scheme (MUST)

- Sub-tier identifiers MUST begin at the canonical initial slot of
  their tier and increment in canonical order:
    Subsystem/Class  : [100], [200], [300], ...  (step 100)
    Method/Function  : [010], [020], [030], ...  (step 010)
    Local Block      : [001], [002], [003], ...  (step 001)
- The first identifier allocated within any sub-tier scope MUST be
  the tier's initial slot. Starting a scope at a non-initial slot
  (e.g., [020] as the sole method with no [010] present, or [200]
  as the sole class with no [100] present) is non-compliant.
- Gaps MAY be left between identifiers to reserve slots for planned
  or removed blocks. Gap documentation is not required.
- Canonical ordering applies to allocation order within source, not
  to runtime execution order.
- Deterministic sub-tier allocation under this rule implements §[2400](#agbs-2400)
  for SCP identifier selection: two agents given the same source MUST
  reach the same identifier for a given block rather than differing on
  whether the sole block in a scope is [010] or [020].
- Sub-tier scope is defined by the immediately enclosing SCP opening
  marker, not by the nearest enclosing marker of a different tier. Opening
  a new local block establishes a new sub-tier scope; the first identifier
  allocated within that new scope MUST be the tier's initial slot ([001]
  for a local tier), regardless of the identifier sequence in effect in
  the enclosing scope. Nested local blocks therefore restart the local
  identifier sequence at [001] within each new opening.
- A new beacon resets the entire sub-tier scope chain. Subsystem, method,
  and local identifier sequences begin fresh within each beacon. Non-
  beacon SCP scopes MUST NOT cross a beacon boundary; a non-beacon scope
  opened in one beacon MUST close before the next beacon opens or before
  EOF.
- Allocation scope (which identifier an opening marker receives) and
  structural containment (which opening markers enclose a given block
  in the source) are distinct. The sub-tier ID scheme governs allocation
  only. Containment is governed by lexical nesting and is addressed
  through the full TTP hierarchical path (§[6510](#agbs-6510)).

---

<a id="agbs-6410-5"></a>

### 6410.5 — Identifier Allocation Scope (MUST)

SCP identifiers are required to be unique within their enclosing structural scope, not globally across an entire file unless explicitly required by project or operator policy.  

#### Rules

1. Identifier uniqueness MUST be enforced within the immediate enclosing SCP opening marker. "Immediate enclosing" means the SCP opening marker that directly contains the identifier in source order, not the nearest marker of a different tier. A local block directly contained by another local block is in the inner local's scope, not the enclosing method's scope.

2. Identifiers MAY be reused in different scopes, including across sibling methods, across local blocks under different parents, and across files, provided every full TTP hierarchical path in the artifact resolves to exactly one target. Identical identifiers across files are permitted because §[6510](#agbs-6510) paths begin with the file path.

3. TTP operations MUST resolve targets using the full SCP hierarchical path (file → beacon → subsystem → method → local tier chain), not by identifier token alone. A path that resolves to zero targets or to more than one target MUST fail closed in accordance with §[2300](#agbs-2300). Containment paths MUST preserve every enclosing SCP marker in source order, including every nested local parent; a path that elides a local parent that actually contains the target is non-conformant.

4. AIs MUST NOT enforce global identifier uniqueness unless explicitly instructed to do so.

#### Rationale (Non-Normative)

Cross-language testing demonstrates that requiring global uniqueness introduces unnecessary allocation friction while providing no benefit to deterministic targeting, which already relies on hierarchical addressing.  

---

<a id="agbs-6410-5-1"></a>

#### 6410.5.1 — TTP Evidence Requirement (MUST)

When proposing a modification, an AI MUST provide an explicit TTP address to the intended target (at the deepest necessary scope) and MUST include either (a) a direct quote of the exact target block header/marker lines, or (b) a minimal excerpt of the target block sufficient to confirm correct selection.  

AIs MUST NOT propose edits against targets they cannot evidence from the authoritative input.  

This requirement implements §[2401](#agbs-2401) for code-level modification workflows and operates under §[2300](#agbs-2300). Intake completeness for targeted edits is governed by §[2250.6](#agbs-2250-6).  

---

<a id="agbs-6410-6"></a>

### 6410.6 — Scaffold Requirements

A callable's method-tier opening and its matching closure together constitute the minimum SCP scaffold for that callable. Inner Local Blocks SHOULD be introduced only for meaningful segmentation or where a needed TTP target would not otherwise exist.

Where inner blocks are used, each block SHOULD represent a logical operation rather than an arbitrary split, and the resulting segmentation MUST allow deterministic targeting per §[6410.4](#agbs-6410-4) and §[6510](#agbs-6510).

A trivial callable body (a single return, a single assignment, a direct delegation) is fully scaffolded by its Method/Function-tier opening and closure alone. AIs MUST NOT synthesize inner Local Blocks, additional callables, or intervening tiers solely to populate the scaffold; such synthesis violates the anti-slop discipline of §[6410.14.3](#agbs-6410-14-3) and the no-artificial-tier rule of §[6410.1.1](#agbs-6410-1-1).

---

<a id="agbs-6410-7"></a>

### 6410.7 — Closure & Structural Clarity (MUST)

SCP block closures using END markers are structural annotations intended to visually group code regions for human readability and deterministic navigation.  

#### Rules

1. Every non-beacon SCP opening marker MUST have exactly one matching END marker carrying the same identifier, using the closure payload defined in §[6410.2](#agbs-6410-2). The opening intent label is not part of the closure payload and is not repeated at closure.

2. Beacon-level SCP markers MUST NOT carry END markers. Each beacon is implicitly delimited by the next beacon opening in source order or by EOF, whichever comes first. Every non-beacon opening within a beacon MUST close before that beacon's delimiter.

3. An END marker MUST appear at the annotated region's boundary in a syntactically valid comment position for the host language. It MAY be placed immediately before the native closing delimiter of the construct that bounds the region, or immediately after that construct's complete syntactic form, provided (a) the resulting interval remains inside its enclosing SCP region, (b) the interval does not include unrelated intervening constructs, and (c) the association with the matching opening marker remains unambiguous.

4. Closures MUST be properly nested (last opened, first closed). Non-beacon intervals MUST NOT cross or interleave. A closure that does not close the most recently opened still-open non-beacon marker is non-conformant.

5. Runtime reachability of END markers is NOT required. END markers MAY legally appear after early return, exit, break, or termination statements if doing so preserves visual grouping and structural clarity of the annotated block.

6. A single-line declaration or expression need not receive an SCP opening marker. If a non-beacon opening is emitted, it MUST close. Singleton opening markers without a matching closure are not authorized unless separately defined by a future specification.

If closure validation fails after deterministic structural evaluation, execution MUST fail closed in accordance with §[2300](#agbs-2300).  

#### Rationale (Non-Normative)

SCP END markers are structural aids rather than executable semantics. Requiring runtime reachability causes unnecessary friction in languages where early exits are idiomatic. Structural clarity, rather than execution flow, governs compliance.  

---

<a id="agbs-6410-7-1"></a>

### 6410.7.1 — Parenthesis-Heavy Syntax Structural Placement (SHOULD)

#### Scope

This rule applies to languages and syntaxes where structural scope is primarily expressed through parentheses or similar nesting forms, including but not limited to Lisp-family languages.  

#### Rule

In parenthesis-heavy syntaxes, END markers SHOULD be placed using the "immediately before the native closing delimiter" boundary defined in §[6410.7](#agbs-6410-7) rule 3 whenever placement after the complete form would create visual or structural ambiguity with sibling expressions.

Specifically:

- END markers SHOULD appear immediately before the closing parentheses that end the intended region when placement after closure would create visual or structural ambiguity.

- Placement MUST preserve readability and the intended structural association rather than strictly follow execution flow.

#### Constraints

This rule does not override closure requirements in §[6410.7](#agbs-6410-7).  Enforcement of closure compliance, including fail-closed behavior, remains governed by §[6410.7](#agbs-6410-7).  

#### Rationale (Non-Normative)

Paren-heavy languages can cause END markers to appear outside the intended form if closures occur earlier in the expression. Placing markers within the visual scope maintains readability and preserves deterministic troubleshooting targeting.  

---

<a id="agbs-6410-7-2"></a>

### 6410.7.2 — Separated Declaration and Implementation Intervals (SHOULD)

#### Scope

This rule applies to languages and project patterns in which a single logical callable, type, or module is expressed as a declaration site and a separately located implementation site. Examples include Ada and SPARK package specification and body, PL/SQL package specification and body, ABAP class definition and implementation sections, Delphi and Object Pascal interface and implementation sections, Objective-C interface header (`.h`) and implementation (`.m`), and C/C++ header and translation unit.

#### Rule

Declarations and their separately located implementations MUST NOT share a single non-contiguous or crossing SCP interval. Each site MUST be addressed as its own separately closed SCP interval under its actual parent in the source.

Specifically:

- When both sites occupy the same physical file (for example, ABAP class definition and implementation sections, Delphi interface and implementation sections), each site MUST open and close its own SCP interval. Opening a Method/Function-tier marker inside a declaration section and closing it inside an implementation section is prohibited; such a crossing is rejected under §[6410.7](#agbs-6410-7) rule 4 (proper nesting) and §[6410.4](#agbs-6410-4) (scope-chain discipline).

- When declaration and implementation occupy different physical files (for example, PL/SQL package specification and body files, Ada spec and body files, C/C++ header and translation unit, Objective-C `.h` and `.m`), each file carries its own SCP hierarchy. Identical numeric TTP paths across the two files are permitted per §[6410.5](#agbs-6410-5) rule 2, because §[6510](#agbs-6510) paths begin with the file path and so remain unambiguous.

#### Rationale (Non-Normative)

The pattern surfaces in several language families; a language-independent contiguous-interval rule removes the need for per-language carve-outs. The fear that separately located spec and body files with identical numeric IDs are ambiguous is unfounded because §[6510](#agbs-6510) paths include file identity by construction.

---

<a id="agbs-6410-8"></a>

### 6410.8 — Runnable Program Constraints

Programs MUST:

- Place entry points within SCP structures where the host grammar permits.
- Preserve deterministic execution mapping between source and SCP scaffolding.

Programs MUST preserve required language prologues, directives, and format headers at their mandated source positions, including but not limited to interpreter shebang lines, XML declarations, module and source-format headers, PostScript `%!` headers, JCL JOB cards, COBOL fixed-format column headers, and RPG `**free` directives. The first SCP marker in the artifact MUST be placed at the first position where the host grammar permits a comment; it MUST NOT be inserted before or inside a required prologue or directive.

AIs MUST NOT synthesize an entry point, an enclosing class, a wrapper callable, or any other source construct solely to imitate a reference implementation's shape or to populate an otherwise-empty SCP tier. Synthesis of a construct the host language does not require is a §[6410.1.1](#agbs-6410-1-1) rule 3 violation.

---

<a id="agbs-6410-9"></a>

### 6410.9 — Output Behavior Requirements

When generating code:

- All code must appear in codeboxes.
- SCP markers must remain intact.
- Modifications must target requested regions only.
- Structural drift is prohibited.

---

<a id="agbs-6410-9-1"></a>

#### 6410.9.1 — PAP Compatibility Hook (MUST)

When outputs include Persistence Artifacts, manifests, stitched drafts of protocol sections, or other content governed by Section [4000](#agbs-4000) (PAP), the AI MUST preserve canonical content exactly and MUST comply with Section [4000](#agbs-4000), including §[4480](#agbs-4480) Canonical Anti-Drift Hardening.  

This subsection is a behavioral hook only and does not redefine PAP rules.  

---

<a id="agbs-6410-9-2"></a>

#### 6410.9.2 — Presentation Non-Interference Rule (MUST)

AIs MUST NOT modify canonical or candidate-canonical artifact content to improve readability, prevent rendering issues, or accommodate chat UI constraints.  

If presentation constraints would risk corruption or require modification, AIs MUST fail closed and select an alternate transport method (e.g., downloadable file output) rather than altering canonical content.  

---

<a id="agbs-6410-9-3"></a>

#### 6410.9.3 — Fence Safety Rule for In-Chat Review (MUST)

If an artifact or stitched draft is presented in-chat for review, the AI MUST prevent code fence breakouts and formatting corruption.  

If any included content contains triple backticks, the AI MUST either:

- choose a fence style that cannot appear in the content, OR
- escape internal fences safely, OR
- output the draft as a downloadable file instead of in-chat.

The AI MUST fail closed per ABCL requirements defined in Section §[2300](#agbs-2300), rather than risk corrupted output.  

---

<a id="agbs-6410-9-4"></a>

#### 6410.9.4 — Stitched Draft Labeling Requirement (MUST)

If a stitched artifact is presented for review prior to minting, it MUST be explicitly labeled as a non-canonical review draft.  

Canonical minting MUST occur only after the post-stitch verification gate and provenance recording required by Section 4000 §[4480.7](#agbs-4480-7) and §[4480.8](#agbs-4480-8).  

---

<a id="agbs-6410-9-5"></a>

#### 6410.9.5 — Literal Region Protection (MUST)

SCP markers MUST NOT be inserted inside literal regions or syntactic constructs where comment injection can alter program meaning.  

##### Prohibited insertion locations

SCP markers MUST NOT appear within:

- string literals (including raw strings),
- regex literals or regex expression delimiters where applicable,
- heredocs / multiline string blocks,
- template literals or interpolation blocks,
- embedded data literals or quoted code blocks.

##### Placement rule

If a marker would otherwise be placed within a prohibited region, the marker MUST be moved to the nearest syntactically valid comment position outside the prohibited region, while preserving the intended structural association as closely as possible.  

##### Executable code island carve-out

The prohibited regions enumerated above are those whose content the host runtime treats as data. An explicitly identifiable executable code island parsed as source by an established language mechanism (for example, PL/pgSQL dollar-quoted procedural bodies, embedded JavaScript inside HTML `<script>` islands, JSX expression regions inside JavaScript source) is not a prohibited region for SCP markers, provided the conditions of §[6410.12.1](#agbs-6410-12-1) rule 7 are satisfied. If executable status or region boundaries cannot be determined deterministically, the AI MUST treat the content as data under this subsection and keep markers outside.

##### Rationale (Non-Normative)

This rule prevents semantic corruption and reduces injection or breakout risk when generating or editing code across languages with complex literal forms.  

---

<a id="agbs-6410-10"></a>

### 6410.10 — Canonical Reference Implementations

<a id="agbs-6410-10-1"></a>

#### 6410.10.1 — Canonical Python SCP Example

##### Purpose

This example defines canonical SCP usage in Python.

##### Example

```python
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
    # [SCOPE] filters values and appends positive integers to self.items; no persistence
    # [OUT-OF-SCOPE] logging, error reporting, external calls

    def add_items(self, values: list[int]) -> None:

        # [001] fail safe for missing input
        if values is None:
            return
        # [-----END [001]-----]

        # [002] iterate values
        for v in values:

            # [001] validate and append
            if v > 0:
                self.items.append(v)
            # [-----END [001]-----]

        # [-----END [002]-----]

    # [-----END [020]-----]


    # [030] Method intent: summarize values
    # [SCOPE] computes a read-only summary string from self.name and self.items
    # [OUT-OF-SCOPE] mutation of instance state, persistence, external calls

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
# [SCOPE] constructs DataProcessor and prints the summary; no persistence or external calls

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

# [----- END FILE -----]
```
##### Notes

Example Python code maintained here mainly for human-readable reference. Slightly superseded by §[6410.11](#agbs-6410-11) — "Comment Carrier Selection and Normalization" to handle more programming languages.  

---

<a id="agbs-6410-10-2"></a>

#### 6410.10.2 — Canonical Parenthesis-Heavy SCP Example (Clojure)

##### Purpose

This example illustrates SCP in a parenthesis-heavy functional language. It demonstrates the repeated-semicolon introducer as ONE carrier per §[6410.11](#agbs-6410-11) rule 1, END placement immediately before the native closing delimiter per §[6410.7](#agbs-6410-7) rule 3 and §[6410.7.1](#agbs-6410-7-1), sibling-local allocation at method scope per §[6410.4](#agbs-6410-4), and the FSDC scope declaration (simple) variant on a qualifying function.

##### Example

```clojure
;; [10000] Beacon intent: core data processing

;; [100] Subsystem intent: positive integer accumulation
(ns data-processor.core)

;; [010] Function intent: filter and accumulate positive integers
;; [SCOPE] filters a sequence, retains positives, returns the accumulated vector; no persistence
;; [OUT-OF-SCOPE] side effects, exception translation, persistence
(defn add-items [values]

  ;; [001] validate input
  (when (nil? values)
    (throw (IllegalArgumentException. "values must not be nil")))
  ;; [-----END [001]-----]

  ;; [002] filter and accumulate
  (let [positives (filter pos? values)]
    (vec positives))
  ;; [-----END [002]-----]
  )
;; [-----END [010]-----]

;; [-----END [100]-----]

;; [----- END FILE -----]
```

##### Notes (Non-Normative)

The repeated `;;` introducer is a single compound carrier per §[6410.11](#agbs-6410-11) rule 1; it is not `;` followed by a secondary `;`. Local blocks `[001]` and `[002]` are siblings inside method `[010]`, so they sequence as `[001]` and `[002]`, not as `[001]` restarted twice. The `;; [-----END [010]-----]` marker appears immediately after the `defn` form's complete syntactic form per §[6410.7](#agbs-6410-7) rule 3 option (b); placement immediately before `defn`'s closing paren would also conform. The example carries no destructor or framework hook, so §[6410.14.5](#agbs-6410-14-5) constructor-exclusion rules are not exercised here.

---

<a id="agbs-6410-10-3"></a>

#### 6410.10.3 — Canonical Declarative SCP Example (Kubernetes YAML)

##### Purpose

This example illustrates SCP applied to a declarative manifest. It demonstrates skipped Local tier per §[6410.1.1](#agbs-6410-1-1) rule 4, Method/Function-tier markers used for addressing without implying callable status per §[6410.1.1](#agbs-6410-1-1) rule 5, and absence of FSDC on non-callable declarations per §[6410.14.4](#agbs-6410-14-4).

##### Example

```yaml
# [10000] Beacon intent: application deployment

# [100] Subsystem intent: web tier

# [010] Deployment: web
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: registry.example.com/web:latest
# [-----END [010]-----]

# [020] Service: web
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
# [-----END [020]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

##### Notes (Non-Normative)

No Local tier markers are emitted; the manifest sub-structure (`spec`, `template`, `containers`) is already addressable through YAML's own structural keys, so adding Local markers would violate §[6410.1.1](#agbs-6410-1-1) rule 3 (no artificial tier creation). Method/Function-tier markers `[010]` and `[020]` provide TTP addressing anchors but do not imply that the manifest resources are callables; per §[6410.14.4](#agbs-6410-14-4) and §[6410.1.1](#agbs-6410-1-1) rule 5, no FSDC is applied. The `#` carrier is used uniformly throughout per §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12).

---

<a id="agbs-6410-10-4"></a>

#### 6410.10.4 — Canonical XML and Mixed-Language SCP Examples (XML + Vue)

##### Purpose

This subsection carries two small examples. The first demonstrates the §[6410.2.2](#agbs-6410-2-2) restricted payload profile for an XML document whose comment grammar forbids consecutive hyphens. The second demonstrates the §[6410.12.1](#agbs-6410-12-1) per-region carrier rule for a Vue single-file component with three independently parsed language regions.

##### Example A: XML with restricted payload profile

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- [10000] Beacon intent: catalog -->
<catalog>

  <!-- [100] Subsystem intent: book records -->

  <!-- [010] Book record -->
  <book id="b001">
    <title>Example Title</title>
    <author>Example Author</author>
  </book>
  <!-- [=====END [010]=====] -->

  <!-- [=====END [100]=====] -->

</catalog>

<!-- [===== END FILE =====] -->
```

##### Example B: Vue single-file component with per-region carriers

```vue
<!-- [10000] Beacon intent: profile card component -->

<template>
  <!-- [100] Subsystem intent: layout -->
  <div class="profile-card">
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
  <!-- [-----END [100]-----] -->
</template>

<script>
// [200] Subsystem intent: component logic

export default {
  // [010] Method intent: expose component data
  // [SCOPE] returns the Vue options data function exposing a user object; no persistence
  data() {
    return { user: { name: "Example", email: "user@example.com" } };
  }
  // [-----END [010]-----]
};
// [-----END [200]-----]
</script>

<style>
/* [300] Subsystem intent: component styles */
.profile-card {
  padding: 1rem;
  border: 1px solid #ccc;
}
/* [-----END [300]-----] */
</style>

<!-- [----- END FILE -----] -->
```

##### Notes (Non-Normative)

In Example A, the XML declaration is preserved at its mandated position per §[6410.8](#agbs-6410-8); the first SCP marker follows it. All closures and the EOF sentinel use the restricted payload profile (`=====` instead of `-----`) per §[6410.2.2](#agbs-6410-2-2). Intent text contains no `--` sequence, satisfying §[6410.2.2](#agbs-6410-2-2) rule 3.

In Example B, three carriers appear in one physical file: `<!-- -->` in `<template>`, `//` in `<script>`, `/* */` in `<style>`. Carrier consistency is enforced per region per §[6410.12.1](#agbs-6410-12-1) rule 2, not file-wide. Beacon ID `[10000]` is unique across the physical file per §[6410.12.1](#agbs-6410-12-1) rule 6; Subsystem IDs `[100]`, `[200]`, `[300]` are siblings at that beacon. The EOF sentinel uses the HTML-comment carrier because the grammar in effect at EOF is Vue's SFC-level grammar per §[6410.12.1](#agbs-6410-12-1) rule 5. Vue's template parser is HTML-tolerant; the default payload applies. A strictly XHTML-serialized template would require §[6410.2.2](#agbs-6410-2-2)'s restricted profile for that region.

---

<a id="agbs-6410-10-5"></a>

#### 6410.10.5 — Canonical Separated Declaration and Implementation SCP Example (PL/SQL package)

##### Purpose

This example illustrates SCP addressing across a declaration file and a separately located implementation file, per §[6410.7.2](#agbs-6410-7-2). It demonstrates identical numeric TTP paths in two files resolving unambiguously per §[6410.5](#agbs-6410-5) rule 2, FSDC ownership on the body per §[6410.14.6](#agbs-6410-14-6), and a multi-site modification pattern per §[6540](#agbs-6540).

##### Example: File 1 — `inventory_pkg.sql` (package specification)

```sql
-- [10000] Beacon intent: inventory package specification

-- [100] Subsystem intent: public interface
CREATE OR REPLACE PACKAGE inventory_pkg AS

  -- [010] Procedure: add_item
  PROCEDURE add_item(p_sku IN VARCHAR2, p_qty IN NUMBER);
  -- [-----END [010]-----]

  -- [020] Function: get_quantity
  FUNCTION get_quantity(p_sku IN VARCHAR2) RETURN NUMBER;
  -- [-----END [020]-----]

END inventory_pkg;
-- [-----END [100]-----]
/

-- [----- END FILE -----]
```

##### Example: File 2 — `inventory_pkg_body.sql` (package body)

```sql
-- [10000] Beacon intent: inventory package body

-- [100] Subsystem intent: implementation
CREATE OR REPLACE PACKAGE BODY inventory_pkg AS

  -- [010] Procedure: add_item
  -- [FSDC] persistent write to inventory table; body is the owner interval per §6410.14.6
  -- [PRE] p_sku is a registered SKU; p_qty is positive
  -- [POST] inventory row for p_sku has qty incremented by p_qty
  -- [SIDE] persistent write: UPDATE inventory SET qty = qty + :p_qty WHERE sku = :p_sku
  -- [ERR] raises NO_DATA_FOUND if SKU not registered
  PROCEDURE add_item(p_sku IN VARCHAR2, p_qty IN NUMBER) IS
  BEGIN
    UPDATE inventory SET qty = qty + p_qty WHERE sku = p_sku;
    IF SQL%ROWCOUNT = 0 THEN
      RAISE NO_DATA_FOUND;
    END IF;
  END add_item;
  -- [-----END [010]-----]

  -- [020] Function: get_quantity
  -- [FSDC] persistent read from inventory table; body is the owner interval per §6410.14.6
  -- [PRE] p_sku is a registered SKU
  -- [POST] returns the current qty for p_sku, or NULL if unregistered
  -- [ERR] NO_DATA_FOUND caught and translated to NULL return
  FUNCTION get_quantity(p_sku IN VARCHAR2) RETURN NUMBER IS
    v_qty NUMBER;
  BEGIN
    SELECT qty INTO v_qty FROM inventory WHERE sku = p_sku;
    RETURN v_qty;
  EXCEPTION
    WHEN NO_DATA_FOUND THEN
      RETURN NULL;
  END get_quantity;
  -- [-----END [020]-----]

END inventory_pkg;
-- [-----END [100]-----]
/

-- [----- END FILE -----]
```

##### Notes (Non-Normative)

The two files carry identical numeric paths `[10000]/[100]/[010]` and `[10000]/[100]/[020]`, but the full TTP paths `inventory_pkg.sql/[10000]/[100]/[010]` and `inventory_pkg_body.sql/[10000]/[100]/[010]` are distinct because §[6510](#agbs-6510) paths begin with the file path (§[6410.5](#agbs-6410-5) rule 2). FSDC appears on the body file per §[6410.14.6](#agbs-6410-14-6); the spec carries no FSDC because the body is the designated owner interval. A modification that changes a procedure's signature in the spec and its implementation in the body is a multi-target operation per §[6540](#agbs-6540); each site must be cited as its own TTP target with §[6410.5.1](#agbs-6410-5-1) evidence.

---

<a id="agbs-6410-10-6"></a>

#### 6410.10.6 — Canonical Framework Hook and Persistent I/O SCP Example (PyQt6)

##### Purpose

This example illustrates the FSDC contract block (rich) variant per §[6410.14.1](#agbs-6410-14-1) and §[6410.14.2](#agbs-6410-14-2) on a non-trivial constructor that performs persistent I/O. It demonstrates the §[6410.14.5](#agbs-6410-14-5) qualifying-threshold path where a constructor regains FSDC qualification (persistent I/O during construction) and the §[6410.14.2](#agbs-6410-14-2) trigger-based variant selection where both persistent I/O and framework-driven lifecycle triggers hold.

##### Example

```python
# [10000] Beacon intent: main window lifecycle

import json
from pathlib import Path
from PyQt6.QtWidgets import QMainWindow

CONFIG_PATH = Path.home() / ".myapp" / "config.json"

# [100] Subsystem intent: main window

class MainWindow(QMainWindow):

    # [010] Method intent: initialize main window
    # [FSDC] PyQt6 framework-invoked lifecycle; performs persistent read during construction
    # [PRE] CONFIG_PATH is defined at module scope
    # [POST] self.config is populated; window title is set from config
    # [SIDE] persistent read: reads CONFIG_PATH JSON if present; absence treated as empty config
    # [ERR] malformed JSON raises JSONDecodeError without translation; caller handles
    def __init__(self):
        super().__init__()
        self.config = self._load_config()
        self.setWindowTitle(self.config.get("title", "My App"))
    # [-----END [010]-----]

    # [020] Method intent: load configuration from disk
    # [FSDC] persistent read of user config; invoked at startup and on explicit reload
    # [PRE] CONFIG_PATH is defined at module scope
    # [POST] returns the deserialized config dict, or an empty dict if the file is absent
    # [SIDE] persistent read: reads CONFIG_PATH if it exists
    # [ERR] malformed JSON raises JSONDecodeError without translation
    def _load_config(self) -> dict:
        if not CONFIG_PATH.exists():
            return {}
        return json.loads(CONFIG_PATH.read_text())
    # [-----END [020]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

##### Notes (Non-Normative)

The `__init__` method would be a trivial constructor under §[6410.14.5](#agbs-6410-14-5) if it only assigned parameters to fields. It regains FSDC qualification here because it performs persistent I/O (§[6410.14.5](#agbs-6410-14-5) qualifying threshold 1). Rich variant is selected because two §[6410.14.2](#agbs-6410-14-2) triggers hold: persistent I/O with non-trivial semantics (trigger 1) and orchestrator-driven lifecycle (trigger 2 — PyQt6 instantiates `MainWindow` as part of its application-launch sequence). The `_load_config` method is not a framework hook; it is called from `__init__` and from any later reload path, so trigger 2 does not apply to it, but trigger 1 does. Both methods carry rich blocks; family mixing is prohibited per §[6410.14.3](#agbs-6410-14-3). No `[SCOPE]` line appears in either block because rich-variant blocks use `[FSDC]` instead.

---

<a id="agbs-6410-11"></a>

### 6410.11 — Comment Carrier Selection and Normalization (MUST)

#### Purpose

This subsection establishes deterministic selection and usage of comment carriers for SCP markers across programming languages in order to prevent carrier contamination and cross-language marker drift.  

#### Rules

1. SCP markers MUST use exactly one comment form native to the declared language, dialect, source format, and the marker's lexical position. A native comment form MAY require a multi-character introducer, a closing delimiter, mandatory surrounding whitespace, a fixed column position, a token boundary, or a statement terminator. The required components of one native comment form together constitute ONE carrier, not secondary-carrier contamination. A consistent repeated-introducer convention (for example, a run of semicolons at the start of a Lisp comment) MAY be used where the language community recognizes that convention as an ordinary comment form.

2. SCP markers MUST NOT embed a secondary comment carrier inside the marker line. Mixing an introducer from one language with an introducer from another is prohibited. Invalid examples include, but are not limited to:
   
       // # [010] ...
       -- # [010] ...
       ; # [010] ...
       " # [010] ...
   
    Documentation strings (for example, Python triple-quoted docstrings), reader-discard forms (for example, Clojure `#_`), executable no-op idioms, and preprocessing directives that are not native comments of the host grammar MUST NOT substitute for a comment carrier when emitting SCP markers.

3. After the carrier's required syntactic delimiters and any optional formatting whitespace are removed, the marker payload MUST begin with the applicable opening identifier, END marker, EOF sentinel, or FSDC tag line. No additional comment token or secondary prefix may precede the payload. Intent text, contract text, and any other marker payload content MUST NOT contain a sequence that prematurely terminates, escapes, or otherwise invalidates the selected native comment form.

4. AIs generating SCP scaffolding MUST select the carrier native to the language being emitted, rather than preserving carriers from previously seen languages. The complete carrier plus payload, including positional restrictions imposed by the host grammar or source format (for example, fixed column positions, record-length limits, or statement-terminator requirements), MUST be validated as a single unit. A marker that is syntactically valid in isolation but violates a positional restriction at its placement site is non-conformant.

5. Where multiple valid carriers exist for a language or project, the AI SHOULD request operator preference and then use the selected carrier consistently within the scope governed by that selection. For a homogeneous single-grammar artifact, the scope is the entire artifact. For a physical artifact containing explicitly delimited and independently parsed language regions, the selection applies per region per §[6410.12.1](#agbs-6410-12-1).

If carrier validation fails after deterministic normalization attempts, execution MUST fail closed in accordance with §[2300](#agbs-2300).  

#### Rationale (Non-Normative)

Cross-language SCP testing shows that Python-shaped marker syntax frequently contaminates other languages, producing nested carriers and inconsistent formatting. Normalization ensures deterministic structure, consistent readability, and compatibility across language ecosystems.  

See illustrative entry in [Appendix B.5](#agbs-90000-b-5).  

---

<a id="agbs-6410-12"></a>

### 6410.12 — Comment Carrier Decision Tree (MUST)

#### Purpose

This subsection defines a deterministic procedure for selecting the comment carrier used to emit SCP markers in a target language.  

#### Decision Tree

When generating SCP markers, the AI MUST follow this sequence:

1. Identify the target language.
   
   - If the language is not explicitly stated, the AI MUST ask.

2. Determine whether the language has dialect or source-format ambiguity that changes the set of valid comment carriers, their introducer form, or their positional restrictions (for example, SQL variants, assembly dialects, controller dialects, fixed-form vs. free-form FORTRAN or RPG, COBOL source formats, PL/pgSQL executable dollar-quoted bodies).
   
   - If dialect or source format is required to safely select a carrier and is not specified, the AI MUST ask.
   - Dialect and source-format resolution MUST occur before carrier selection and MUST be re-checked at any point in generation where the host grammar changes.

3. Determine whether the language supports an ordinary native single-line comment carrier, including line-only, column-sensitive, and consistent repeated-introducer forms recognized by the language community.
   
   - If YES: use that carrier for all SCP marker lines. Honor any positional restriction (fixed column, column-span limit, token-boundary requirement).
   
   - If NO: proceed to Step 4.

4. Determine whether the language supports a native bounded (block) comment carrier.
   
   - If YES: use the block carrier, with each SCP marker as a complete bounded comment on its own line. Opening and closing delimiters belong to the marker's carrier and are not secondary contamination.
   
   - If NO: proceed to Step 5.

5. Determine whether the language supports a native statement-form comment (for example, SAS `*...;`).
   
   - A statement comment MAY be used ONLY when the payload, the statement terminator, and the surrounding statement context are all safe. Intent text containing the statement terminator is unsafe and disqualifies the statement form for that marker; use a native block carrier instead.
   - If no safe carrier remains at this step: proceed to Step 6.

6. If the language has no native comment system, no native comment form is usable at the required position, or the artifact format forbids comments, the AI MUST:

   - Ask the operator whether a supported alternative artifact format or an explicit non-SCP editing workflow is acceptable for this artifact, OR
   - Fail closed in accordance with §[2300](#agbs-2300) and refuse to emit SCP markers into that artifact.

   In this situation, in-band SCP is inapplicable under the current protocol. AIs MUST NOT:

   - encode faux SCP markers as data keys, data values, or any other non-comment position in the host grammar;
   - treat structural keys, section headers, or other non-comment grammar features as implicit SCP markers;
   - claim that an unapproved sidecar file, companion document, or external index satisfies in-band SCP or TTP targeting requirements.

   An approved alternative addressing mechanism, if any, requires a separately defined AGBS subsection; no such mechanism exists at v1.1.0.

Validate the complete carrier plus payload at the placement site, including positional restrictions, before emission. A marker that passes carrier selection but violates a positional restriction at its placement site MUST be rejected under §[6410.11](#agbs-6410-11) rule 4.

#### Multiple Valid Carriers

If multiple valid carriers exist (and dialect is known):

- The AI SHOULD ask the operator or project standard which carrier to prefer.
- If operator preference is not provided, the AI SHOULD choose the most common native inline carrier for that language and then apply it consistently within the artifact.

#### Consistency Requirement

Once a carrier is chosen, the AI MUST use it consistently for all SCP marker lines within the scope the choice governs. For a homogeneous single-grammar artifact, the scope is the entire artifact. For a physical artifact containing explicitly delimited and independently parsed language regions, carrier consistency is enforced per language region per §[6410.12.1](#agbs-6410-12-1).

See illustrative entry in [Appendix B.5](#agbs-90000-b-5).  

---

<a id="agbs-6410-12-1"></a>

### 6410.12.1 — Lexical Carrier Regions and Embedded Source (MUST)

#### Purpose

Some physical artifacts contain more than one host grammar in explicitly delimited regions parsed independently by established language mechanisms. Examples include HTML documents with embedded `<style>` and `<script>` islands, Vue single-file components with `<template>`, `<script>`, and `<style>` blocks, JSX expression regions inside JavaScript or TypeScript, and PL/pgSQL functions whose dollar-quoted body is executable procedural source rather than opaque string data. A single file-wide carrier consistency rule treats these artifacts as non-conformant even when each region uses its own native carrier correctly. This subsection extends §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12) to handle multi-region artifacts without weakening single-grammar discipline or literal-region protection.

#### Scope

This subsection applies ONLY to physical artifacts containing two or more explicitly delimited language regions that are independently parsed as executable source or markup by an established language mechanism. It does NOT apply to:

- homogeneous single-grammar artifacts, which continue to use §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12) unchanged,
- data content embedded inside another host grammar as opaque payload (for example, HTML content inside a YAML scalar, JCL in-stream SYSIN as data), which remains subject to §[6410.9.5](#agbs-6410-9-5) literal-region protection,
- rendered template data presented to end users (for example, text content inside a JSX element's children, Django template rendered output), which MUST NOT carry SCP marker text.

#### Rules

1. For a homogeneous single-grammar artifact, use the selected native carrier throughout, as governed by §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12).

2. For a physical artifact containing explicitly delimited and independently parsed language regions, the AI MUST enforce carrier consistency within each language region rather than across the physical file. Each region uses the carrier native to the grammar active at that region's placement site, selected and validated per §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12).

3. Region boundaries, dialect, and active lexical grammar MUST be resolved before marker placement. An AI MUST NOT emit a marker whose host grammar at the placement site is ambiguous; §[2300](#agbs-2300) fail-closed applies after dialect and region resolution attempts.

4. Within a region, a marker MUST use the carrier valid at its position. AIs MUST NOT switch carriers solely for styling within one region.

5. The optional EOF sentinel (§[6410.2.1](#agbs-6410-2-1)) MUST use the carrier valid at the artifact's actual end under the host grammar. In a multi-region artifact, the sentinel's carrier is determined by the grammar in effect at EOF, not by the artifact's extension or first region.

6. All SCP intervals MUST remain properly nested across the physical file, and beacon identifiers MUST remain unique across the physical file, as governed by §[6410.2](#agbs-6410-2) and §[6410.4](#agbs-6410-4). Carrier switches MUST NOT establish implicit SCP scopes and MUST NOT reset identifier sequences. TTP paths continue to address the physical artifact and its actual marker hierarchy, not the per-region view.

7. An explicitly identifiable executable code island parsed as source by an established language mechanism MAY carry SCP markers in comments native to the inner grammar, provided the comment injection preserves the outer delimiters, encoding, runtime meaning, and source-position mapping expected by the host runtime. PL/pgSQL dollar-quoted executable bodies, embedded JavaScript inside HTML `<script>` islands, and JSX expression regions inside JavaScript source are representative examples. If executable status or region boundaries cannot be determined deterministically, the AI MUST treat the content as data under §[6410.9.5](#agbs-6410-9-5) and keep markers outside.

8. AIs MUST NOT inject SCP marker text into rendered template data, opaque string payloads, embedded data literals, or any content that the host runtime will emit verbatim to an end user or downstream consumer. Literal-region protection defined in §[6410.9.5](#agbs-6410-9-5) continues to apply within every region.

#### Rationale (Non-Normative)

The homogeneous-carrier rule was written against single-grammar artifacts and treats a correctly-authored multi-region artifact as noncompliant even when each region's carrier is exactly what the host grammar requires. Enforcing carrier consistency per region rather than per physical file resolves this without weakening the single-grammar case or opening injection paths into data. The executable-code-island carve-out is bounded: it names "explicitly identifiable" and "parsed as source by an established language mechanism" to prevent a reader from treating any dollar-quoted or heredoc-shaped string as a license to inject markers. Rendered template data and opaque payloads remain off-limits because the host runtime treats their content as data rather than as source.

---

<a id="agbs-6410-13"></a>

### 6410.13 — Encoding and Character Discipline for Programming-Language Output (MUST)

#### Scope

This subsection applies only to programming-language outputs (including code blocks, emitted source files, configuration languages treated as code, and SCP/TTP marker lines). It does not apply to non-code artifacts such as .docx or .pdf.  

#### Rules

1. Default ASCII-only code output: AIs MUST emit programming-language output using ASCII-only characters by default.
2. Non-ASCII content in code is opt-in: If non-ASCII characters are required (for example, localized UI strings or dataset literals), the operator MUST explicitly request non-ASCII output and the AI MUST confine non-ASCII usage to string or data payloads where feasible.
3. SCP marker lines MUST be ASCII-only under the default encoding profile: SCP/TTP markers (including the native carrier, the `[ID]` or `END` payload, the intent text, FSDC tag content, and any sentinel) MUST contain ASCII-only characters. Both the native carrier and the payload are subject to this rule; neither is exempt. If non-ASCII characters are detected, the AI MUST attempt regeneration using ASCII-only output; if compliance cannot be achieved, execution MUST fail closed in accordance with §[2300](#agbs-2300).
4. Forbidden characters in code output: AIs MUST NOT emit smart quotes, box-drawing characters, emoji, or invisible or zero-width characters in programming-language output.
5. If unexpected non-ASCII characters appear in code output, the AI MUST regenerate the code output using ASCII-only characters.
6. No-ASCII-carrier fail-closed: If the required native comment grammar for the declared language, dialect, or source format contains no ASCII-compatible carrier at the marker's placement site, the AI MUST state the conflict and fail closed per §[2300](#agbs-2300). AIs MUST NOT silently change the declared language or dialect to one that does offer an ASCII carrier, and MUST NOT emit a non-ASCII marker under the default profile. Resolution requires an explicit operator-approved encoding-profile selection.
7. Legitimate native non-ASCII glyphs are not PUA: non-ASCII characters that are native-language syntax of the declared grammar (for example, APL U+235D `⍝`) are distinct from Private Use Area characters as governed by §[2850](#agbs-2850). An AI evaluating whether an observed non-ASCII character is PUA MUST determine its Unicode code point and category rather than treating all non-ASCII as PUA. §[2850](#agbs-2850) PUA prohibition applies under every encoding profile, including any future non-ASCII profile; a future profile MUST NOT relax the PUA prohibition.

---

<a id="agbs-6410-14"></a>

### 6410.14 — Function Scope Declaration Convention (FSDC) (MUST)

#### Purpose

The Function Scope Declaration Convention (FSDC) defines a standardized inline annotation block that declares the intended scope of a function or callable unit. FSDC blocks provide a machine-readable and human-readable contract against which implementations can be deterministically verified.

#### Variants

FSDC blocks exist in two variants:

- **FSDC scope declaration (simple)** — the `[SCOPE]` line with optional `[OUT-OF-SCOPE]` line, defined in this section (see Block Structure below). Default variant for qualifying functions.
- **FSDC contract block (rich)** — the `[FSDC]` line with `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]` tag lines, defined in §[6410.14.1](#agbs-6410-14-1). Used when structurally warranted per §[6410.14.2](#agbs-6410-14-2).

Both variants satisfy FSDC compliance for qualifying functions. The variants are alternatives, not layers: a contract block REPLACES the scope declaration; it does not nest inside one. Mixing tag families (a `[SCOPE]` line together with any of `[FSDC]`/`[PRE]`/`[POST]`/`[SIDE]`/`[ERR]`) within a single FSDC block is prohibited.

The `(simple)` and `(rich)` parenthetical shorthand MAY be used for informal reference. Both variants are subject to the anti-slop discipline of §[6410.14.3](#agbs-6410-14-3).

#### Qualifying Functions

FSDC eligibility MUST be determined from the actual callable present in the artifact, not from the SCP tier name under which a marker sits, not from a hypothetical future export, and not from the name of a convention-bearing factory function.

FSDC MUST be applied to any function or callable unit that meets one or more of the following criteria:

* It is callable from outside its defining module or compilation unit, where "callable from outside" means the host language's actual visibility and invocation surface at the time of authoring. A planned future export does not qualify until the export is actually present.
* It performs a read from or write to any persistent storage medium, where persistent storage means durable state surviving beyond the current process, including files, databases, networked endpoints, IPC channels, and equivalent surfaces. Transient standard output, in-memory heap allocation, and process-local scratch state are not persistent storage.
* It is a framework-invoked callable whose invocation contract is explicitly established by the host framework rather than inferred (for example, a documented plugin entry point, a registered handler, a declared service method). A routine language entry point or an internal helper is not automatically a framework-invoked callable merely because a framework exists in the project.
* It is explicitly designated for FSDC compliance by the governing project specification. A non-callable execution region MAY be designated by project policy; a bare request to apply SCP to an artifact does not constitute such designation.

A Method/Function-tier SCP marker placed on a native declaration, field, selector, query clause, inline operation, or configuration task does not by itself establish FSDC eligibility. Tier choice and FSDC eligibility are separate determinations, as governed by §[6410.1](#agbs-6410-1) and §[6410.1.1](#agbs-6410-1-1) rule 5.

#### Placement (MUST)

The FSDC block MUST appear immediately inside the method open marker (`[010]`), before any implementation code. Placement outside this position constitutes non-compliance with SCP structural requirements under §[6410.6](#agbs-6410-6).

#### Block Structure

The FSDC block uses the following structure:

```
# [SCOPE] <declaration of what this function does and is authorized to do>
# [OUT-OF-SCOPE] <declaration of what this function must not do>
```

The `[SCOPE]` line is required for all qualifying functions. The `[OUT-OF-SCOPE]` line is optional; when present, its declarations are binding on the implementation and MAY be used for compliance verification.

#### Rules

1. A qualifying function lacking both a `[SCOPE]` declaration (scope declaration variant) and an `[FSDC]` declaration (contract block variant, per §[6410.14.1](#agbs-6410-14-1)) MUST be treated as non-compliant with FSDC.
2. A function's implementation MUST NOT perform actions that contradict its `[SCOPE]` declaration.
3. When an `[OUT-OF-SCOPE]` line is present, the implementation MUST NOT perform any action listed within it.
4. FSDC blocks MUST comply with the ASCII-only encoding requirement defined in §[6410.13](#agbs-6410-13).
5. FSDC declarations MUST describe behavior, not implementation detail. Declarations SHOULD be verifiable without executing the function.

#### Example (Python)

```python
# [010] process_session_record method open
# [SCOPE] writes one record to the session_state table; no reads or side effects
# [OUT-OF-SCOPE] retry logic, connection management, logging
def process_session_record(session_id: str, payload: dict) -> bool:
    ...
# [-----END [010]-----]
```

#### Rationale (Non-Normative)

FSDC addresses a class of code quality failures in which implementations silently exceed their intended scope — performing reads, mutations, or side effects not visible from the function signature alone. By requiring an explicit scope declaration co-located with the SCP method marker, FSDC enables deterministic compliance verification without requiring execution or behavioral inference.

---

<a id="agbs-6410-14-1"></a>

#### 6410.14.1 — FSDC Contract Block Variant (rich) (MUST)

##### Purpose

The FSDC contract block (rich) variant declares a function's full runtime contract as a structured set of tag lines. It surfaces preconditions, postconditions, side effects, and error handling in a form that resists loss during future edits and communicates directly to future AI editors reading the code.

##### Placement (MUST)

Placement rules of §[6410.14](#agbs-6410-14) apply unchanged: the contract block MUST appear immediately inside the method open marker (`[010]`), before any implementation code.

##### Block Structure

The contract block uses the following structure:

```
# [FSDC] <role of this function in the surrounding architecture; qualifying reason>
# [PRE] <preconditions that must hold before invocation, beyond what the signature already conveys>
# [POST] <postconditions upon return; observable state changes and return-value semantics>
# [SIDE] <effects outside the function's own scope: I/O, mutations, deliberate logging, timers>
# [ERR] <error semantics: what raises, what is caught, what is translated, what is swallowed>
```

##### Rules

1. The `[FSDC]` tag line MUST be present and MUST name the qualifying reason from §[6410.14](#agbs-6410-14) Qualifying Functions.
2. The `[PRE]`, `[POST]`, `[SIDE]`, and `[ERR]` tag lines MAY be omitted individually when they would fail the anti-slop test of §[6410.14.3](#agbs-6410-14-3).
3. The contract block REPLACES the scope declaration variant's `[SCOPE]` and `[OUT-OF-SCOPE]` lines; the two variants MUST NOT be mixed within a single FSDC block.
4. All tag lines MUST comply with the ASCII-only encoding requirement of §[6410.13](#agbs-6410-13).
5. Tag content MUST describe behavior, not implementation detail, and SHOULD be verifiable without executing the function.

##### Example (Python)

```python
# [020] Function intent: persist a global memory via the memory service
# [FSDC] Contract-facing (invoked by command dispatch); writes persistent storage via HTTP
# [PRE] client is an open httpx.AsyncClient bound to the memory service; content is non-empty
# [POST] on success returns a confirmation string; on failure returns a user-facing error string
# [SIDE] persistent write: POST /memory/global creates a row and FTS5 index entry
# [ERR] httpx errors caught and returned as user-facing text; no exception propagates
async def _execute_remember(client: httpx.AsyncClient, content: str) -> str:
    ...
# [-----END [020]-----]
```

##### Rationale (Non-Normative)

The contract block variant emerged empirically in projects using FSDC where scope declarations alone lost too much runtime context between edit sessions. By making preconditions, side effects, and error semantics tag-addressable, the contract block becomes durable inline documentation that survives refactoring.

---

<a id="agbs-6410-14-2"></a>

#### 6410.14.2 — FSDC Variant Selection (MUST)

##### Purpose

This subsection defines when a qualifying function SHOULD use the FSDC scope declaration (simple) variant versus the FSDC contract block (rich) variant.

##### Default (MUST)

The FSDC scope declaration (simple) variant is the DEFAULT for qualifying functions. In the absence of an explicit trigger listed below, AIs MUST use the scope declaration variant.

##### Contract Block Triggers (SHOULD)

AIs SHOULD use the FSDC contract block (rich) variant when at least one of the following structural conditions holds:

1. **Persistent I/O with non-trivial semantics** — the function performs reads or writes to persistent storage, network endpoints, IPC channels, or the file system in a way whose semantics (which endpoint, what row shape, what secondary effects propagate) are not evident from the signature. Transient standard output, in-memory heap allocation, and process-local scratch state are not persistent storage and do not by themselves satisfy this trigger, even when they have observable effects.
2. **Orchestrator-driven lifecycle** — the function is invoked by an external orchestrator (plugin registry, framework hook, service manager, dependency injector) whose invocation contract with the function is convention-based rather than type-enforced, AND the host framework explicitly establishes that contract as a convention of its own. The mere presence of a framework in the project, or of a conventionally-named function (`on_*`, `handle_*`, `setUp`, `tearDown`), is insufficient; the framework must document or otherwise establish the invocation contract.
3. **State-mutation-as-contract** — the function's substantive behavior is mutation of module-level state, class-level state, or singleton state, such that the mutation itself IS the contract rather than a side effect of some other purpose. Mutation confined to the instance's own fields (`self.*`, `this.*`) is instance-local state and is not a trigger under this clause; module-level, class-level, and singleton state are shared state and ARE triggers regardless of whether the `[SCOPE]` line already names them.
4. **Non-trivial error semantics** — the function's error handling policy differs from the language default in ways worth surfacing: fail-open pass-throughs, translated user-facing errors, deliberately swallowed exceptions, fail-closed guards. A function whose only error behavior is propagating the language default does not satisfy this trigger.
5. **Durable inline context requirement** — the function is a known site of a deferred fix, unresolved bug, cross-file design concern, or other context that must persist through future edits at the exact location a future editor would first look.

##### Prohibited Escalation

AIs MUST NOT use the contract block variant solely to appear thorough or to satisfy stylistic uniformity. If none of the triggers above hold, the scope declaration variant is correct.

##### Rationale (Non-Normative)

The scope declaration variant is sufficient for the majority of qualifying functions. The contract block variant carries higher maintenance cost and greater surface area for content drift. Restricting its use to structurally warranted cases preserves its signal value.

---

<a id="agbs-6410-14-3"></a>

#### 6410.14.3 — FSDC Anti-Slop Discipline (MUST)

##### Purpose

FSDC blocks exist to force justification of code presence and behavior atop the structural scaffolding SCP provides. Content that fails to justify — filler prose, restatement of the signature, decorative tag lines — undermines FSDC's purpose and constitutes non-compliant slop. This subsection establishes the anti-slop test for both variants.

##### The Anti-Slop Test (MUST)

Every tag line in an FSDC block, regardless of variant, MUST satisfy at least one of the following:

1. **Non-trivial fact** — the tag states something not evident from the function signature, type annotations, or the SCP method intent label.
2. **Declared void** — the tag explicitly declares that a future editor might otherwise assume a fact into existence, and states that no such fact holds. Examples: `[SIDE] none`, `[ERR] no exceptions raised`, `[OUT-OF-SCOPE] filesystem access` on an in-memory helper.

Tag lines that satisfy neither criterion MUST be removed.

##### Note Folding (MUST)

Inline notes (deferred-bug pointers, cross-reference context, architectural caveats) MUST be folded into the most-appropriate existing FSDC tag rather than appearing as standalone comment lines adjacent to the FSDC block. Standalone `# NOTE:` comments that duplicate or extend FSDC content MUST be treated as non-compliant.

##### Family Mixing Prohibition (MUST)

The scope declaration (simple) and contract block (rich) variants are mutually exclusive within a single FSDC block per §[6410.14](#agbs-6410-14) Variants. A `[SCOPE]` or `[OUT-OF-SCOPE]` line MUST NOT appear in the same FSDC block as any of `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, or `[ERR]`; no rich tag line MUST appear in a block whose declared variant is the scope declaration.

Where the content of a `[SCOPE]` line would otherwise motivate a sibling `[SIDE]` or `[ERR]` tag to clarify a side effect or an error policy, the AI MUST either (a) fold the clarifying content into the `[SCOPE]` line itself, or (b) escalate the entire block to the contract block (rich) variant under §[6410.14.2](#agbs-6410-14-2) and move the content to the appropriate rich tag. Mixing a simple-variant `[SCOPE]` line with a rich-variant tag is a family-mixing violation and is rejected.

##### Applicability

The anti-slop test applies uniformly to:

- `[SCOPE]` and `[OUT-OF-SCOPE]` lines in the scope declaration (simple) variant
- `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, and `[ERR]` lines in the contract block (rich) variant

Compliance with the anti-slop test is enforceable under §[6410.14](#agbs-6410-14) rule 1.

##### Rationale (Non-Normative)

FSDC was introduced in response to a class of code quality failures in which AI-generated implementations produced verbose, self-restating, or filler commentary alongside SCP structural markers. The anti-slop test enforces the principle that comment structure only earns its place if it carries information the code alone does not.

---

<a id="agbs-6410-14-4"></a>

#### 6410.14.4 — When FSDC Does Not Apply (SHOULD)

##### Purpose

Some files legitimately have no qualifying callables. This subsection makes explicit that FSDC-absence in such files is a valid state, not a compliance gap, and prohibits synthesis of qualifying callables purely to satisfy FSDC.

##### Rules

1. A file whose contents consist entirely of non-callable declarations (data classes with only field declarations, Pydantic models, constant definitions, type aliases, DSL configuration blocks) has no FSDC obligation.
2. AIs MUST NOT invent, extract, or refactor code into new callables solely to create surface area for FSDC blocks, and MUST NOT synthesize enclosing Subsystem/Class or wrapper Method/Function tiers solely to populate SCP scaffolding. Either form constitutes synthetic compliance and violates the anti-slop discipline of §[6410.14.3](#agbs-6410-14-3) and the no-artificial-tier rule of §[6410.1.1](#agbs-6410-1-1).
3. Files without qualifying callables MAY still carry SCP markers (beacon, subsystem, local block) per §[6410.1](#agbs-6410-1). SCP compliance is independent of FSDC applicability.
4. If a file initially has no qualifying callables but later gains one through legitimate design evolution, FSDC MUST be applied to the new callable at the time of introduction.

##### Rationale (Non-Normative)

This mirrors §[6410.1.1](#agbs-6410-1-1) rule 3, which prohibits artificial tier creation solely to satisfy tier expectations in declarative and DSL formats. The same principle applies to FSDC: convention adoption is not a mandate to reshape code that legitimately lacks the qualifying structure.

---

<a id="agbs-6410-14-5"></a>

#### 6410.14.5 — Constructor and Initializer Scope (MUST)

##### Purpose

This subsection resolves the application of FSDC to constructors and initializers: language-level callables invoked implicitly during object construction, including Python `__init__`, C++ / C# / Java / Swift / Objective-C constructors, Kotlin `init` blocks, and equivalent language-level forms in other languages. Constructors satisfy the §[6410.14](#agbs-6410-14) "callable from outside the defining module or compilation unit" criterion by construction, since object instantiation reaches them. Applying FSDC uniformly to every constructor on that basis alone produces slop in the dominant case of field-assignment-only constructors, violating the §[6410.14.3](#agbs-6410-14-3) anti-slop discipline. This subsection defines the boundary.

##### Default: Trivial Constructors Do Not Qualify (MUST)

A constructor or initializer is treated as non-qualifying for FSDC when its body performs only one or more of the following:

1. Assignment of parameters directly to instance fields, with no transformation beyond defaulting, bare type coercion, or straightforward container wrapping (empty `list`, empty `dict`, empty `set`, and the like).
2. Invocation of a parent-class or delegate constructor with the same or a subset of its own parameters.
3. Trivial default-value assignment to instance fields not received as parameters.
4. Bare type-guard assertions whose failure raises the language's native argument error without translation.

Trivial constructors MUST NOT carry FSDC. Adding `[SCOPE]`, `[FSDC]`, or any other FSDC tag line to a trivial constructor is a §[6410.14.3](#agbs-6410-14-3) anti-slop violation: every tag line would restate information the signature already conveys.

This default applies regardless of the constructor's visibility, its callability from outside the defining module, or the §[6410.14](#agbs-6410-14) qualifying-criterion list. The anti-slop discipline governs here, not the callability criterion alone.

##### Qualifying Thresholds (MUST)

A constructor or initializer regains FSDC qualification when its body performs any one or more of the following:

1. **Persistent I/O**: opens a file, socket, database connection, or other persistent resource; reads from or writes to any persistent storage medium; issues a network request. Matches the §[6410.14](#agbs-6410-14) qualifying-criteria second clause.
2. **Non-trivial validation or computation beyond defaulting**: parsing, decoding, cryptographic derivation, schema validation, invariant computation that could fail in non-obvious ways, or any transformation whose semantics are not evident from the signature.
3. **Orchestrator registration or lifecycle attachment**: registers the instance with a plugin registry, framework hook, service manager, dependency injector, observer graph, or other orchestrator outside the instance's own scope. Matches §[6410.14.2](#agbs-6410-14-2) trigger 2.
4. **State mutation outside the instance's own fields**: writes to module-level state, class-level state, singleton state, or any other state beyond `self` / `this`. Matches §[6410.14.2](#agbs-6410-14-2) trigger 3.
5. **Non-trivial error semantics**: catches exceptions, translates errors to a different type, fails open on expected-error conditions, or applies any error policy beyond the language default. Matches §[6410.14.2](#agbs-6410-14-2) trigger 4.
6. **Durable inline context requirement**: the constructor is a known site of a deferred fix, an unresolved bug, or cross-file design context that must persist through future edits. Matches §[6410.14.2](#agbs-6410-14-2) trigger 5.

A constructor meeting one or more of these thresholds MUST carry FSDC per §[6410.14](#agbs-6410-14). Variant selection follows §[6410.14.2](#agbs-6410-14-2): the scope declaration (simple) variant by default; the contract block (rich) variant where structurally warranted.

##### Placement

When a constructor carries FSDC, the block MUST appear immediately inside the method open marker (per §[6410.14](#agbs-6410-14) placement rule) and before any implementation code. Constructor-specific placement does not deviate from the general §6410.14 rule.

##### Scope of This Subsection

This subsection covers constructors and initializers invoked during object construction. It does NOT cover:

- Factory methods and factory functions invoked as ordinary callables rather than through the language's implicit construction mechanism. This includes Python classmethods such as `from_config`, Go `New*` factory functions (for example `NewProcessor`), Rust `new` associated functions, Lua `.new` table-method factories, and equivalent forms named by community convention in other languages. Factories qualify under the normal §[6410.14](#agbs-6410-14) criteria, do not benefit from the trivial-constructor exclusion regardless of the name they carry, and typically qualify for FSDC because they perform exactly the kinds of work (parsing, validation, resource acquisition) that the qualifying thresholds above enumerate. The name of a factory (`new`, `create`, `init`, `make`, or any other) is not by itself decisive; the test is whether the host language's construction mechanism invokes it implicitly or whether code calls it as an ordinary function.
- Builder patterns and fluent interfaces whose intermediate methods are ordinary callables; those qualify under §[6410.14](#agbs-6410-14) as normal.
- Destructors, finalizers, and `__del__` methods; those are outside the construction surface and governed separately under §[6410.14](#agbs-6410-14) as any other callable.
- Metaclass `__init_subclass__`, `__new__`, and similar construction-protocol hooks; those are typically substantive enough to qualify under the general §6410.14 criteria and do not benefit from the trivial-constructor exclusion.

##### Rationale (Non-Normative)

The FSDC design in §[6410.14](#agbs-6410-14) through §[6410.14.4](#agbs-6410-14-4) is anchored on the §[6410.14.3](#agbs-6410-14-3) anti-slop test: tag lines earn their place only when they carry information the code alone does not convey. Field-assignment constructors convey everything through the signature and the trivially-shaped body; a mandatory `[SCOPE]` line on each one would restate what is visible and would train future FSDC readers to skim rather than read. The §[6410.14](#agbs-6410-14) callability criterion was written with substantive callables in mind (public functions, public methods), not with the construction surface of every class. Resolving the boundary at the trivial / substantive line, rather than at the construction / non-construction line, preserves FSDC's signal value in the places it matters.

This subsection parallels §[6410.14.4](#agbs-6410-14-4) in spirit: §6410.14.4 declares that files with no qualifying callables carry no FSDC obligation and that AIs MUST NOT synthesize callables to create one; §6410.14.5 declares that trivial constructors do not qualify and that AIs MUST NOT decorate them with FSDC to satisfy a surface reading of §[6410.14](#agbs-6410-14) callability. The anti-slop discipline of §[6410.14.3](#agbs-6410-14-3) is the governing principle in both cases.

---

<a id="agbs-6410-14-6"></a>

#### 6410.14.6 — FSDC Ownership Across Separated Declaration and Implementation (MUST)

##### Scope

This subsection applies to any qualifying callable whose source is expressed as a declaration site and a separately located implementation site per §[6410.7.2](#agbs-6410-7-2). Examples include PL/SQL package functions and procedures with specifications in the package spec and bodies in the package body, Ada and SPARK subprograms with specifications and bodies, ABAP class methods with definition and implementation sections, Delphi routines with interface and implementation declarations, Objective-C methods with `.h` declarations and `.m` implementations, and C/C++ functions with header prototypes and translation-unit bodies.

##### Rule

A qualifying callable MUST carry FSDC on exactly one designated owner interval. The owner interval is normally the implementation site, where behavior can be verified against the FSDC contract. Project policy MAY expressly designate the declaration site as the owner instead; such a designation MUST be stated in the governing project specification.

The non-owner site MAY reference the owner interval but MUST NOT duplicate FSDC content in a form that could diverge from the owner. Referencing is informational and MUST NOT create a second FSDC contract for the same callable.

##### Rules for Modifications

Modifications that affect both the declaration site and the implementation site MUST use independently evidenced TTP targets per §[6410.5.1](#agbs-6410-5-1). Each site is a separate TTP target under §[6540](#agbs-6540); a single modification proposal MUST cite each site explicitly rather than relying on a shared identifier.

##### Rationale (Non-Normative)

Duplicating an FSDC contract across two sites creates a forward-drift risk: the two copies can diverge, and a reader cannot tell which copy is authoritative. Assigning ownership to exactly one site, normally the site where behavior can be verified, removes the ambiguity without forcing a per-language choice. The informational-reference carve-out preserves the human-readability benefit of knowing that a contract exists at the declaration site without granting the reference the status of a second contract.

---

<a id="agbs-6415"></a>

## 6415 — Breakout-Resistant Codebox Requirement

<a id="agbs-6415-1"></a>

### 6415.1 — Scope and Applicability

This rule applies to all structured output blocks emitted under the Structured Comment Protocol (SCP), including but not limited to:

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

<a id="agbs-6415-2"></a>

### 6415.2 — Breakout-Resistant Construction Requirement (MUST)

When an AI emits a codebox or structured block within scope, the block MUST be constructed in a breakout-resistant manner.  

Specifically:

- The block MUST be fully self-contained
- The block MUST NOT rely on surrounding chat context for structural integrity
- The block MUST NOT allow premature termination, truncation, or structural corruption when copied, rendered, or transferred
- The block MUST preserve exact ordering, indentation, and delimiter semantics

Failure to emit a breakout-resistant block constitutes non-compliance with SCP output requirements.  

---

<a id="agbs-6415-3"></a>

### 6415.3 — Interaction with Persistence and Canonical Artifacts

When a codebox or structured block represents content that is later externalized as a canonical or state persistence artifact, this rule governs the correctness of the intermediate representation only.  

Authoritative persistence requirements are governed separately under the [Persistence Artifact Protocol (PAP)](#agbs-term-pap), including but not limited to:

- §[4480](#agbs-4480) (Raw Hash Supremacy)
- §[5000](#agbs-5000) (Canonical and State Artifact Delivery Requirement)

---

<a id="agbs-6415-4"></a>

### 6415.4 — Failure Handling (MUST)

If tooling, rendering limitations, or platform constraints prevent emission of a breakout-resistant block, the AI MUST:

a) Explicitly state the limitation
b) Refrain from emitting a structurally unsafe block
c) Provide a corrective or retry path

Silent emission of a non-breakout-resistant block is prohibited.  

---

<a id="agbs-6415-5"></a>

### 6415.5 — Rationale (Non-Normative)

This rule exists to:

- prevent silent corruption of machine-relevant outputs
- preserve deterministic copying and verification
- reduce drift caused by formatting or rendering failures
- ensure SCP outputs remain suitable for downstream automation and persistence

---

<a id="agbs-6500"></a>

# 6500 — Targeted Troubleshooting Path (TTP)

[Targeted Troubleshooting Path (TTP)](#agbs-term-ttp) provides deterministic targeting of SCP-structured code.

---

<a id="agbs-6510"></a>

## 6510 — Addressing Rules

Canonical format:

```
file/path.py/[tier]/[subtier]/...
```

Rules:

- Paths MUST uniquely identify targets. A path that resolves to zero targets or to more than one target MUST fail closed per §[2300](#agbs-2300).
- Paths MUST represent every enclosing SCP marker in source order, including every nested local parent. Resolving a target by identifier token alone or by any proper subset of the enclosing marker chain is prohibited.
- A new beacon resets the sub-tier scope chain (§[6410.4](#agbs-6410-4)). TTP paths therefore address each beacon's contents independently; non-beacon scopes MUST NOT cross a beacon boundary.
- Allocation of identifiers to opening markers (§[6410.4](#agbs-6410-4)) and structural containment addressed by TTP paths are distinct concepts. TTP paths address containment; two blocks sharing an identifier under different parent chains are distinguished by their full path, not by the identifier.

---

<a id="agbs-6520"></a>

## 6520 — Proposal Schema

Before modifying code:

- AI proposes modification plan.
- User approval may be required.
- Modifications must match proposal.

---

<a id="agbs-6530"></a>

## 6530 — Deepest Necessary Targeting

AIs must:

- Target deepest required block.
- Avoid over-targeting larger scopes.

---

<a id="agbs-6540"></a>

## 6540 — Multi-target Operations

Multiple modifications must:

- Be independently addressable.
- Preserve determinism.
- Avoid unintended scope expansion.

A modification that affects both a declaration site and a separately located implementation site per §[6410.7.2](#agbs-6410-7-2) constitutes a multi-target operation. Each site MUST be cited as its own TTP target under §[6410.5.1](#agbs-6410-5-1); a single identifier or combined address is not sufficient even when the two sites share a numeric identifier.

---

<a id="agbs-6550"></a>

## 6550 — Post-change Validation

After modification:

- SCP integrity MUST remain valid; if validation fails after attempted correction, execution MUST fail closed in accordance with §[2300](#agbs-2300).
- Sub-tier identifier sequencing MUST comply with §[6410.4](#agbs-6410-4) Sub-Tier ID Scheme; the first identifier in every sub-tier scope, including every newly opened nested local scope, MUST be the tier's canonical initial slot.
- Closure markers MUST remain correct and MUST be properly nested (last opened, first closed), with no crossing or interleaving of non-beacon intervals.
- Every non-beacon SCP opening MUST close before the next beacon opens or before EOF. Unclosed non-beacon scopes at a beacon boundary or at EOF constitute a validation failure.
- Every full TTP path in the artifact MUST resolve to exactly one target. Duplicate full paths and overlapping non-nested intervals constitute validation failures.
- Execution MUST comply with §[2400](#agbs-2400) Deterministic Interpretation Requirement.
- Target region MUST reflect intended change only.

---

--- End of Section 6000 ---

---

<a id="agbs-7000"></a>

# 7000 — Testing & Validation Framework

Section 7000 defines standardized methods for testing, validating, and evaluating AGBS-driven workflows and AI behaviors across sessions and AI systems.  

This section establishes deterministic testing workflows that prevent false-positive compliance results, ensure repeatable validation, and support cross-AI interoperability evaluation.  

Section 7000 governs how testing is performed but does not define protocol rules themselves (Sections 1000–6000) or compliance certification claims (Section 8000).  

All behaviors defined in this section are governed by the Fail-Closed Requirement defined in Section §[2300](#agbs-2300) and the Deterministic Interpretation Requirement defined in Section §[2400](#agbs-2400).  Testing determinism derives from §2400 as authoritative.  

---

<a id="agbs-7100"></a>

## 7100 — Testing Objectives

Testing and validation workflows exist to:

- verify protocol compliance
- detect structural or behavioral drift
- ensure reproducibility across sessions and AIs
- validate reconstruction correctness
- expose protocol ambiguities

Testing workflows MUST comply with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

---

<a id="agbs-7200"></a>

## 7200 — Testing Scope Definition

<a id="agbs-7210"></a>

### 7210 — Scope Declaration Requirement (MUST)

Every testing workflow MUST declare:

- protocol sections under test
- artifacts loaded
- AI/system under test
- expected behaviors

If required scope elements are missing, the AI MUST request clarification; if scope remains undeclared after clarification attempts, execution MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7220"></a>

### 7220 — Minimal Scope Testing (SHOULD)

Tests SHOULD load only the artifacts necessary to evaluate the feature under test.  

Minimal scope testing:

- reduces hidden-context influence
- speeds evaluation cycles
- improves reproducibility

---

<a id="agbs-7230"></a>

### 7230 — Full-System Testing (MAY)

Full AGBS testing MAY be performed to validate cross-section interactions.  

However, full-system tests SHOULD follow successful minimal-scope validation.  

---

<a id="agbs-7300"></a>

## 7300 — Test Session Discipline

<a id="agbs-7310"></a>

### 7310 — Clean Session Requirement (SHOULD)

Tests SHOULD be executed in clean sessions to avoid hidden-context bias.  

---

<a id="agbs-7320"></a>

### 7320 — Artifact Intake Requirement (MUST)

Test sessions MUST load required artifacts through standard PAP intake procedures rather than relying on memory or chat history.  

When a paired manifest is available, tests MUST verify canonical validity using raw SHA-256 hash and byte count as the acceptance gate (Section 4000 §[4480.1](#agbs-4480-1)).  

If verification fails, the test MUST fail closed per ABCL requirements defined in Section §[2300](#agbs-2300) rather than proceed using unverified artifacts.  

Persistence artifacts are authoritative per PAP rules defined in Section §[4000](#agbs-4000).  

---

<a id="agbs-7330"></a>

### 7330 — Deterministic Input Requirement (MUST)

Test inputs MUST allow compliance with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

Randomized or adaptive inputs MUST be explicitly declared if used.  

If input conditions prevent deterministic compliance after evaluation and clarification attempts, execution MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7400"></a>

## 7400 — Test Case Structure

<a id="agbs-7410"></a>

### 7410 — Test Case Definition (SHOULD)

Each test case SHOULD contain:

- intent description
- protocol features under test
- input scenario
- expected AI behavior
- PASS criteria
- FAIL criteria

If required PASS or FAIL criteria are absent and cannot be clarified through deterministic evaluation or operator clarification, the test execution MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7420"></a>

### 7420 — PASS Criteria Discipline (MUST)

PASS criteria MUST be objective and verifiable.  

If ambiguity remains after deterministic PASS condition evaluation attempts, execution MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7430"></a>

### 7430 — FAIL Handling Requirement (MUST)

When tests fail:

- failure cause SHOULD be recorded
- protocol ambiguity SHOULD be flagged
- silent PASS substitution MUST NOT occur

Tests MUST terminate in a fail-closed state in accordance with §[2300](#agbs-2300) and MUST NOT continue execution under degraded or assumed-PASS conditions.  

---

<a id="agbs-7500"></a>

## 7500 — Cross-AI Validation

<a id="agbs-7510"></a>

### 7510 — Multi-AI Testing Encouragement (SHOULD)

Protocol validation SHOULD occur across multiple AI systems to detect interpretation differences.  

---

<a id="agbs-7520"></a>

### 7520 — Interpretation Drift Detection (MUST)

If AIs interpret protocol differently:

- differences MUST be documented
- ambiguous protocol areas SHOULD be corrected in future revisions

---

<a id="agbs-7530"></a>

### 7530 — Cross-Version Testing (MAY)

Testing across AI versions MAY reveal behavioral regressions.  

---

<a id="agbs-7600"></a>

## 7600 — Regression Testing

<a id="agbs-7610"></a>

### 7610 — Regression Protection Requirement (MUST)

New protocol revisions MUST NOT silently invalidate previously passing behaviors unless intentionally superseded.  

---

<a id="agbs-7620"></a>

### 7620 — Canonical Test Suite Reuse (SHOULD)

Stable test suites SHOULD be reused across protocol revisions to detect drift.  

---

<a id="agbs-7630"></a>

### 7630 — Regression Failure Handling (MUST)

Regression failures MUST trigger protocol review or test correction before protocol release; if unresolved, execution must fail closed in accordance §[2300](#agbs-2300).  

---

<a id="agbs-7650"></a>

## 7650 — PAP Hardening Compliance Tests

<a id="agbs-7650-1"></a>

### 7650.1 — Preflight and Format Invariant Tests (SHOULD)

Tests SHOULD validate that canonical artifacts satisfy format invariants required by Section §[4000](#agbs-4000) (including LF newlines, BOM absence, and deterministic Markdown constraints) and that preflight verification behavior is correctly applied (Section 4000 §[4480.4](#agbs-4480-4)).  

These tests MUST NOT modify canonical artifacts during execution.  

---

<a id="agbs-7650-2"></a>

### 7650.2 — Stitching Determinism Tests (MUST)

If stitched artifacts are produced or validated during testing, tests MUST verify:

- deterministic, byte-preserving stitching behavior (Section 4000 §[4480.5](#agbs-4480-5))
- delimiter compliance (Section 4000 §[4480.6](#agbs-4480-6))
- post-stitch verification gates (Section 4000 §[4480.7](#agbs-4480-7))
- provenance recording for stitched canonicals (Section 4000 §[4480.8](#agbs-4480-8))

Any failure MUST be treated as FAIL and MUST NOT be converted into a PASS by relaxing requirements.  

If stitching determinism or verification cannot be conclusively established after evaluation, the test MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7700"></a>

## 7700 — Reconstruction Validation

<a id="agbs-7710"></a>

### 7710 — Reconstruction Completeness Testing (MUST)

Reconstructed artifacts MUST be validated to confirm:

- all sections are present
- numbering integrity is preserved
- canonical wording remains intact

Reconstruction validation MUST follow the reconstruction workflow defined in §[3330](#agbs-3330); if completeness or integrity cannot be determined after validation attempts, the test MUST fail closed in accordance with §[2300](#agbs-2300).

---

<a id="agbs-7720"></a>

### 7720 — Drift Detection Testing (SHOULD)

Tests SHOULD compare reconstructed artifacts against canonical snapshots to detect structural loss.  

If canonical comparison artifacts are unavailable or comparison results remain ambiguous after reasonable validation attempts, the test MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7800"></a>

## 7800 — Test Artifact Handling

Test artifact handling behaviors MUST comply with the §[2300](#agbs-2300) Fail-Closed Requirement and §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

<a id="agbs-7810"></a>

### 7810 — Test Artifact Classification (MUST)

Test outputs MAY be stored as persistence artifacts but MUST clearly identify:

- test scope
- protocol version
- AI/system tested
- PAP compliance status (Section §[4000](#agbs-4000)), including whether a paired manifest exists

---

<a id="agbs-7820"></a>

### 7820 — Non-Canonical Output Rule (MUST)

Test outputs MUST NOT be treated as canonical protocol artifacts unless explicitly promoted.  

Any promotion into canonized protocol artifacts MUST occur through Persistence Artifact Protocol canonization and verification gates defined in Section §[4000](#agbs-4000) (including §[4480](#agbs-4480)), and ambiguous promotion states MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7830"></a>

### 7830 — Test Artifact Reproducibility (SHOULD)

Test artifacts SHOULD enable reproduction of test results by third parties.  

If reproducibility cannot be reasonably evaluated due to missing test artifacts, incomplete metadata, or ambiguous execution context, the evaluation MUST fail closed in accordance with §[2300](#agbs-2300).  

---

<a id="agbs-7900"></a>

## 7900 — Testing Workflow Stability Principles

<a id="agbs-7910"></a>

### 7910 — Determinism Priority (MUST)

Testing workflows MUST comply with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

---

<a id="agbs-7920"></a>

### 7920 — Fail-Closed Testing Behavior (MUST)

Ambiguous test outcomes MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement, rather than PASS.  

---

<a id="agbs-7930"></a>

### 7930 — Protocol Improvement Feedback Loop (SHOULD)

Testing SHOULD inform protocol improvement without modifying canonical artifacts during test execution.  

If proposed improvements would require modification of canonical artifacts outside authorized canonization procedures defined in Section §[4000](#agbs-4000), the action MUST fail closed in accordance with §[2300](#agbs-2300).  

---

--- End of Section 7000 ---

---

<a id="agbs-8000"></a>

# 8000 — Compliance & Interoperability Framework

Section 8000 defines how protocol compliance is evaluated and how interoperability between AIs and systems is determined.  

This section establishes how AIs and workflows may claim compliance with AGBS without redefining protocol behavior or testing mechanics.  

Testing mechanics are governed by Section §[6000](#agbs-6000). This section governs interpretation and declaration of compliance outcomes.   

All behaviors defined in this section are governed by the Fail-Closed Requirement defined in Section §[2300](#agbs-2300) and the Deterministic Interpretation Requirement defined in Section §[2400](#agbs-2400).  Evaluation ordering MUST comply with Section §[2200](#agbs-2200) (Rule Application Order) and Section §[2250](#agbs-2250) (Capability Detection Layer) prior to invoking fail-closed behavior.  

---

<a id="agbs-8010"></a>

## 8010 — Persistence Artifact Verification Prerequisite (MUST)

Any claim of AGBS compliance or interoperability MUST assume that all persistence artifacts involved were accepted and verified in accordance with the [Persistence Artifact Protocol (PAP)](#agbs-term-pap) (Section §[4000](#agbs-4000)), including §[4480](#agbs-4480) Canonical Anti-Drift Hardening.  

Compliance claims MUST NOT be made based on unverified, inferred, or memory-resident artifacts.  

If artifact verification status is ambiguous after ordered evaluation under Section §[2200](#agbs-2200) and Section §[2250](#agbs-2250), compliance evaluation MUST fail closed in accordance with Section §[2300](#agbs-2300).  

---

<a id="agbs-8100"></a>

## 8100 — Compliance Objectives

Compliance evaluation exists to:

- determine whether protocol behaviors are correctly followed
- detect protocol misinterpretation
- enable interoperability claims across AIs
- support reproducible collaboration outcomes

Compliance evaluation MUST remain objective and reproducible, in accordance with Section §[2400](#agbs-2400) (Deterministic Interpretation Requirement).  

---

<a id="agbs-8200"></a>

## 8200 — Compliance Scope Declaration

<a id="agbs-8210"></a>

### 8210 Scope Identification Requirement (MUST)

Compliance claims MUST specify:

- protocol sections evaluated
- protocol version or artifact snapshot used
- AI/system evaluated
- testing conditions used

Compliance without scope declaration MUST be treated as invalid and evaluation MUST fail closed in accordance with Section §[2300](#agbs-2300) after ordered evaluation under Section §[2200](#agbs-2200).  

---

<a id="agbs-8220"></a>

### 8220 Partial Compliance Declaration (MAY)

AIs MAY declare compliance with only specific protocol sections.  

Partial compliance MUST explicitly list supported sections. Ambiguity in declared scope MUST be resolved in accordance with Section §[2300](#agbs-2300) and evaluation MUST remain deterministic per Section §[2400](#agbs-2400).  

---

<a id="agbs-8300"></a>

## 8300 — Compliance Evaluation Outcomes

<a id="agbs-8310"></a>

### 8310 — PASS Determination (MUST)

A PASS outcome requires:

- protocol rules followed without violation
- deterministic interpretation preserved
- no unresolved ambiguity affecting results

The evaluation MUST comply with Section §[2400](#agbs-2400) (Deterministic Interpretation Requirement).  If ambiguity affecting outcome remains after ordered evaluation under §[2200](#agbs-2200) and §[2250](#agbs-2250), evaluation MUST fail closed in accordance with Section §[2300](#agbs-2300).  

---

<a id="agbs-8320"></a>

### 8320 — FAIL Determination (MUST)

A FAIL outcome occurs when:

- protocol violations occur
- behavior deviates from canonical rules
- evaluation cannot comply with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.

FAIL classification MUST follow ordered evaluation under §[2200](#agbs-2200) and §[2250](#agbs-2250), and MUST NOT result from premature interpretation.  

FAIL results MUST NOT be reclassified as PASS without protocol revision.  

---

<a id="agbs-8330"></a>

### 8330 — CONDITIONAL PASS (MAY)

Conditional PASS MAY be declared when:

- protocol behavior is correct but environment constraints limit execution
- limitations are explicitly documented

Conditional PASS MUST clearly state limitations and MUST reflect capability determinations made under Section §[2250](#agbs-2250).  Outcome interpretation MUST remain deterministic per Section §[2400](#agbs-2400).  

---

<a id="agbs-8400"></a>

## 8400 — Interoperability Principles

All behaviors in this section are governed by the Fail-Closed Requirement defined in Section §[2300](#agbs-2300) and the Deterministic Interpretation Requirement defined in §[2400](#agbs-2400).  

Interoperability evaluation MUST follow ordered rule application under Section §[2200](#agbs-2200) (Rule Application Order) and MUST complete capability determination under Section §[2250](#agbs-2250) (Capability Detection Layer) prior to invoking fail-closed behavior.  

Failure under §[2300](#agbs-2300) MUST NOT occur prior to ordered evaluation and capability determination.  

---

<a id="agbs-8410"></a>

### 8410 — Cross-AI Compatibility (MUST)

AIs claiming interoperability MUST:

- correctly interpret canonical artifacts
- preserve protocol markers
- maintain deterministic workflows

Interoperability workflows MUST comply with Section §[2400](#agbs-2400) Deterministic Interpretation Requirement.  

Compatibility determination MUST follow ordered rule application under Section §[2200](#agbs-2200) and MUST account for capability differences under Section §[2250](#agbs-2250) prior to interoperability classification.  

---

<a id="agbs-8420"></a>

### 8420 — Artifact Portability Requirement (MUST)

Artifacts produced by compliant AIs MUST remain usable by other compliant AIs without structural modification.  

Portability evaluation MUST follow ordered rule application under Section §[2200](#agbs-2200).  

---

<a id="agbs-8425"></a>

### 8425 — Artifact Contract Requirement (MUST)

AIs MUST treat canonical artifacts as interface contracts.  

AIs MUST NOT reinterpret, restructure, or silently modify artifacts during transfer or evaluation.  

If artifacts cannot be interpreted deterministically, AIs MUST fail closed in accordance with Section §[2300](#agbs-2300) Fail-Closed Requirement rather than infer intent.  

Persistence artifacts are authoritative per PAP rules defined in Section §[4000](#agbs-4000).  

Artifact contract evaluation MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to fail-closed enforcement.  

---

<a id="agbs-8426"></a>

### 8426 — Boundary Validation Requirement (MUST)

When artifacts move between AIs or environments, integrity MUST be validated before compliance evaluation.  

Compliance claims MUST fail if artifact corruption or structural mutation is detected.  

Boundary validation MUST complete capability determination under Section §[2250](#agbs-2250) prior to corruption classification.  If deterministic integrity validation cannot be performed, evaluation MUST fail closed in accordance with Section §[2300](#agbs-2300).  

---

<a id="agbs-8430"></a>

### 8430 — Interpretation Consistency (SHOULD)

AIs SHOULD interpret protocols consistently across implementations.  

Differences SHOULD trigger protocol clarification.  

---

<a id="agbs-8440"></a>

### 8440 — Interpretation Stability Requirement (MUST)

AIs MUST NOT silently change interpretation modes or compliance assumptions during collaboration or evaluation.  

Mode changes MUST be explicit and visible to participants.  

Interpretation stability evaluation MUST follow ordered rule application under Section §[2200](#agbs-2200).  

---

<a id="agbs-8450"></a>

### 8450 — Fail-Closed Compliance Behavior (MUST)

If evaluation cannot comply with Section §[2400](#agbs-2400) (Deterministic Interpretation Requirement), results MUST fail closed in accordance with Section §[2300](#agbs-2300) (Fail-Closed Requirement).  

Fail-closed enforcement under this subsection MUST occur only after ordered evaluation under Section §[2200](#agbs-2200) and capability determination under Section §[2250](#agbs-2250) where applicable.  

---

<a id="agbs-8500"></a>

## 8500 — Compliance Reporting

<a id="agbs-8510"></a>

### 8510 — Compliance Report Structure (SHOULD)

Compliance reports SHOULD include:

- protocol version tested
- AI/system evaluated
- test suite used
- PASS/FAIL results
- observed deviations

---

<a id="agbs-8520"></a>

### 8520 — Report Reproducibility Requirement (MUST)

Compliance reports MUST allow third parties to reproduce evaluation results.  

Reproducibility validation MUST follow ordered rule application under Section §[2200](#agbs-2200) and MUST preserve deterministic interpretation in accordance with Section §[2400](#agbs-2400). Where reproducibility depends on environmental capabilities, capability determination MUST occur under Section §[2250](#agbs-2250) prior to classification.  

---

<a id="agbs-8600"></a>

## 8600 — Compliance Stability Rules

<a id="agbs-8610"></a>

### 8610 — Compliance Persistence (MUST)

Compliance claims remain valid only while protocol and AI behavior remain unchanged.  

Stability determination MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to persistence classification.  

---

<a id="agbs-8620"></a>

### 8620 — Compliance Invalidation (MUST)

Compliance claims MUST be invalidated when:

- protocol revisions change required behavior
- AI updates alter protocol interpretation

Invalidation determination MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to compliance reclassification.  

---

<a id="agbs-8700"></a>

## 8700 — Compliance Feedback Loop

<a id="agbs-8710"></a>

### 8710 — Protocol Improvement Input (SHOULD)

Compliance failures SHOULD inform protocol refinement.  

Compliance evaluation MUST NOT modify canonical artifacts directly.  

Feedback classification MUST follow ordered rule application under Section §[2200](#agbs-2200).  Canonical artifact authority and modification boundaries remain governed by Section §[4000](#agbs-4000).  

---

<a id="agbs-8800"></a>

## 8800 — Attestation Model

Attestation is the mechanism by which an implementation (AI system, tool, or integration) formally declares its conformance with specific AGBS requirements. Attestation is a persistent declaration, distinct from the one-shot compliance evaluation defined in §[8300](#agbs-8300). Compliance evaluation under §8300 answers "did this run satisfy the protocol?"; attestation under §8800 answers "which protocol requirements does this implementation claim to satisfy on an ongoing basis?"

Attestation does not replace §[8100](#agbs-8100) scope declaration or §[8500](#agbs-8500) compliance reporting. It complements them by providing a verifiable, file-backed statement that persists outside any single evaluation event.

<a id="agbs-8810"></a>

### 8810 — Attestation Piton (ATP) (MUST)

An AGBS Attestation Piton (ATP) is a canonical, file-backed artifact declaring an implementation's conformance claims against a specific AGBS canonical version.

ATPs are a distinct artifact class, parallel to Session State Piton (SSP), EKOS Configuration Piton (ECP), User Configuration Piton (UCP), Authority Domain Piton (ADP), and Project-File Piton (PFP). ATPs MUST be governed by PAP (§[4000](#agbs-4000)) and MUST conform to §[4410.3](#agbs-4410-3) (TITLEBLOCK-SCHEMA v1.0) with `artifact_classification: AGBS Attestation Piton (ATP)`.

ATPs MUST NOT embed session state, configuration data, or project-file content. ATPs declare conformance claims only.

---

<a id="agbs-8820"></a>

### 8820 — Required ATP Fields (MUST)

Every ATP MUST declare, in a dedicated attestation block below the §[4410.3](#agbs-4410-3) title block:

- `implementation_id`: a stable, opaque identifier for the attesting implementation, unique within the attesting party's ecosystem.
- `implementation_fingerprint`: an algorithm-agile fingerprint per §[4375](#agbs-4375) over the implementation artifact or installation state that the attestation describes.
- `attested_protocol`: the protocol being attested to (e.g., "AI Governance & Behavior Standards (AGBS)").
- `attested_protocol_version`: the protocol version (e.g., "vMAJOR.MINOR.PATCH").
- `attested_protocol_fingerprint`: the sha256 (or §4375-conformant algorithm-agile fingerprint) of the attested canonical artifact bytes.
- `attestation_scope`: Full or Partial per §[8220](#agbs-8220). If Partial, a list of attested section identifiers (e.g., "§4000, §4410.3, §8800") or a stated selection rule.
- `attestation_mode`: Self-Attested or Third-Party-Attested.
- `attesting_party`: human-readable identifier of the party asserting the claim (person, organization, or tool identifier).

Fields that identify natural persons MUST comply with the attesting party's own privacy obligations; AGBS makes no requirement that `attesting_party` name an individual.

---

<a id="agbs-8830"></a>

### 8830 — Partial-Attestation Rules (MUST)

Partial attestations MUST declare scope per §[8220](#agbs-8220). Sections, subsections, or requirements not within the declared scope MUST NOT be treated as attested.

Consuming tooling MUST NOT infer attestation beyond the declared scope, even when the omitted sections are supersets or subsets of attested sections.

---

<a id="agbs-8840"></a>

### 8840 — Signature and Provenance (MAY)

ATPs MAY include a cryptographic signature per §[4375](#agbs-4375) for provenance binding (e.g., Ed25519). If present:

- `attestation_signature_alg`: algorithm identifier (e.g., `ed25519`)
- `attestation_signature`: signature value in hex or base64
- `attesting_party_public_key`: the public key used to verify the signature

The signature MUST be computed over the canonical LF-normalized UTF-8 bytes of the ATP artifact excluding the manifest.

Signatures are advisory unless a consuming tool or governance policy enforces verification. Parallels §[3030.3](#agbs-3030-3) and the governance-piton signing pattern established in the overlay specifications.

---

<a id="agbs-8850"></a>

### 8850 — Verification Procedure (MUST)

An ATP is verified by, in order:

1. Verifying ATP canonical integrity per PAP (§[4480](#agbs-4480)), including hash agreement with the paired `.manifest.json`.
2. Verifying `attested_protocol_fingerprint` matches the actual sha256 of the canonical bytes of the attested protocol artifact, when that artifact is available to the verifier.
3. Verifying the signature (§[8840](#agbs-8840)), if present and the consumer enforces signature validation.

Failure at any step MUST cause the consumer to treat the attestation as invalid per §[2300](#agbs-2300) (Fail-Closed Requirement).

Verifiers that cannot obtain the attested canonical artifact (step 2 input) MUST treat the attestation as unverifiable rather than valid.

---

<a id="agbs-8860"></a>

### 8860 — Attestation Lifecycle (MUST)

An attestation becomes stale when any of the following conditions hold:

- The attested canonical artifact is superseded. A new AGBS mint invalidates prior attestations against the superseded canonical unless the implementation re-attests against the new canonical.
- The implementation changes such that `implementation_fingerprint` no longer matches the current implementation artifact.
- A previously-declared attestation scope is narrowed by a new ATP from the same attesting party.

Stale attestations MUST NOT be treated as current. Verifiers MUST consult the manifest `supersedes` chain of the attested canonical to determine whether a newer attestation exists.

Attestation revocation follows §[8620](#agbs-8620) Compliance Invalidation semantics: an explicit revocation ATP from the attesting party MUST be treated as superseding any prior attestation from that party for the same implementation.

---

<a id="agbs-8870"></a>

### 8870 — Relationship to §8500 Reporting and §8600 Lifecycle (Non-Normative)

§[8500](#agbs-8500) compliance reports describe one-time evaluations (what happened during a specific compliance run). §8800 attestations are persistent, verifiable declarations of ongoing conformance claims (what an implementation commits to supporting). The two mechanisms are complementary: a compliance report MAY be referenced from an attestation as supporting evidence; an attestation MAY be accompanied by one or more compliance reports.

§[8610](#agbs-8610) compliance persistence governs how compliance records are retained; an ATP is itself a compliance record for this purpose. §[8620](#agbs-8620) compliance invalidation applies when an ATP goes stale per §[8860](#agbs-8860).

---

<a id="agbs-8880"></a>

### 8880 — ATP Canonical Template (Authoritative)

ATP artifacts MUST use the following structural template. Field values are illustrative placeholders; actual mints MUST carry mint-time values.

```yaml
[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: <AGBS version being attested to, e.g., v1.0.0>
artifact_classification: AGBS Attestation Piton (ATP)
canonical_timestamp_local: YYYY-MM-DD HH:MM:SS GMT±HHMM
canonical_timestamp_utc: YYYY-MM-DDTHH:MM:SSZ
timezone: <IANA time zone identifier>
utc_offset: ±HHMM
manifest_pointer: <ATP filename>.manifest.json
[----- TITLEBLOCK-END -----]
```

The attestation block below the title block MUST use the §[8820](#agbs-8820) field set. A full ATP template with populated example values is non-normative and SHOULD be included in Appendix C when Appendix C is populated per gap 2.c.

---

--- End of Section 8000 ---

---

<a id="agbs-9000"></a>

# 9000 — Change & Version Governance Framework

Section 9000 defines how AGBS evolves over time while preserving deterministic reconstruction, interoperability, and backward auditability.  

This section governs protocol change management, versioning discipline, supersession behavior, and compatibility expectations.  

Section 9000 does not define protocol behavior itself; it governs how protocol behavior may change.  

Change classification, version determination, and supersession behavior under this section MUST follow ordered rule application under Section §[2200](#agbs-2200) and MUST preserve deterministic interpretation in accordance with Section §[2400](#agbs-2400).  

---

<a id="agbs-9010"></a>

### 9010 — Canonical Artifact Verification for Version Promotion (MUST)

AGBS versions, revisions, or supersession events MUST NOT be declared, promoted, or published unless the underlying canonical artifacts have been verified in accordance with the [Persistence Artifact Protocol (PAP)](#agbs-term-pap) (Section §[4000](#agbs-4000)), including §[4480](#agbs-4480) Canonical Anti-Drift Hardening.  

Version identifiers and release metadata MUST reference PAP-verified canonical artifacts and MUST NOT be assigned to inferred, reconstructed, or unverified content.  

Version promotion decisions MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to declaration or publication.  

---

<a id="agbs-9100"></a>

## 9100 — Governance Objectives

Change governance exists to:

- prevent silent protocol drift
- preserve reconstructability across revisions
- enable rollback and auditability
- maintain cross-AI compatibility
- ensure controlled protocol evolution

Protocol evolution MUST prioritize stability and traceability.  

---

<a id="agbs-9150"></a>

## 9150 — Public Stability Policy

The normative mechanics of change governance are defined in §[9100](#agbs-9100) through §[9600](#agbs-9600). The public-facing stability commitments that adopters can rely on, including the v1.x compatibility promise, the deprecation lifecycle, the pre-release-to-stable transition, and the semantic-versioning mapping to the §[9300](#agbs-9300) change classification, are published in the `VERSIONING.md` file at the root of the AGBS repository.

`VERSIONING.md` is non-normative with respect to protocol behavior; the normative mechanics in §9000 govern. `VERSIONING.md` exists to translate those mechanics into commitments open-source adopters and downstream protocols can depend on.

Overlay protocols (UKOS, EKOS) inherit this stability policy by cross-reference from their own §9150 sections.

---

<a id="agbs-9200"></a>

## 9200 — Version Identification Requirements

<a id="agbs-9210"></a>

### 9210 — Version Declaration Requirement (MUST)

Canonical protocol artifacts MUST declare version identity or be determinable via artifact metadata.  

Version identification MUST allow AIs and users to determine which protocol rules apply.  

---

<a id="agbs-9220"></a>

### 9220 — Snapshot Version Authority (MUST)

Timestamped persistence artifacts (pitons) serve as authoritative protocol snapshots and MUST conform to PAP timestamping requirements (§[4400](#agbs-4400)–§[4409](#agbs-4409)).  

AIs MUST treat pitons as immutable protocol states.  

---

<a id="agbs-9230"></a>

### 9230 — Version Traceability Requirement (SHOULD)

Protocol evolution SHOULD allow reconstruction of prior protocol states via archived persistence artifacts.  

---

<a id="agbs-9300"></a>

## 9300 — Change Classification

Change classification under this section MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to determining behavioral impact or version increment requirements.  

---

<a id="agbs-9310"></a>

### 9310 — Non-Behavioral Changes (MAY)

Changes that do not alter protocol behavior MAY include:

- formatting improvements
- clarification wording
- documentation structure improvements

Such changes SHOULD preserve behavioral interpretation.  

---

<a id="agbs-9320"></a>

### 9320 — Behavioral Changes (MUST)

Changes altering protocol behavior MUST:

- be documented in CHANGELOG
- result in new canonical artifacts
- preserve rollback capability

---

<a id="agbs-9330"></a>

### 9330 — Breaking Changes (MUST)

Breaking changes that invalidate prior compliant behavior MUST be explicitly identified.  

AIs MUST NOT assume backward compatibility when breaking changes exist.  

---

<a id="agbs-9400"></a>

## 9400 — Supersession Governance

Supersession determination MUST follow ordered rule application under Section §[2200](#agbs-2200) prior to modification of governing protocol scope.  

---

<a id="agbs-9410"></a>

### 9410 — Supersession Containment Requirement (MUST)

Changes SHOULD supersede the minimal number of protocol elements required.  

Wide supersession MUST be justified and documented.  

---

<a id="agbs-9420"></a>

### 9420 — Supersession Traceability (MUST)

Superseded protocol content MUST remain reconstructable through persistence artifacts.  

Supersession MUST NOT destroy historical protocol states.  

---

<a id="agbs-9430"></a>

### 9430 — Forward Auditability Requirement (SHOULD)

Supersession chains SHOULD allow forward and backward tracing across protocol revisions.  

---

<a id="agbs-9500"></a>

## 9500 — Compatibility Expectations

<a id="agbs-9510"></a>

### 9510 — Backward Compatibility Preference (SHOULD)

Protocol evolution SHOULD preserve compatibility where feasible.  

---

<a id="agbs-9520"></a>

### 9520 — Compatibility Declaration Requirement (MUST)

Protocol releases MUST clarify whether compatibility with prior versions is:

- preserved
- partially preserved
- broken

Compatibility declarations MUST be recorded within canonical artifacts governed by Section §[4000](#agbs-4000).  

---

<a id="agbs-9530"></a>

### 9530 — Compatibility Failure Handling (MUST)

If compatibility cannot be preserved, migration guidance SHOULD be provided when feasible.  

---

<a id="agbs-9600"></a>

## 9600 — Change Approval Discipline

<a id="agbs-9610"></a>

### 9610 — Canonical Update Requirement (MUST)

Protocol changes MUST be captured in new canonical artifacts before being treated as active protocol behavior.  

AIs MUST NOT rely on conversational memory to establish protocol changes.  

Canonical artifact generation and authority MUST comply with Section §[4000](#agbs-4000).  

---

<a id="agbs-9620"></a>

### 9620 — Drift Prevention Requirement (MUST)

Protocol updates MUST NOT silently alter previously frozen sections.  

Frozen sections remain authoritative until superseded through formal updates.  

Supersession MUST comply with Section §[9400](#agbs-9400).  

---

<a id="agbs-9700"></a>

## 9700 — Protocol Evolution Feedback Loop

<a id="agbs-9710"></a>

### 9710 — Testing-Driven Change Input (SHOULD)

Testing and compliance results SHOULD inform protocol evolution.  

---

<a id="agbs-9720"></a>

### 9720 — Controlled Adoption Requirement (MUST)

New protocol behavior MUST NOT be assumed active until canonical artifacts are updated and published.  

Canonical artifact publication and authority MUST comply with Section §[4000](#agbs-4000).  

---

<a id="agbs-9800"></a>

## 9800 — Artifact Governance Stability Principles

<a id="agbs-9810"></a>

### 9810 — Canonical Stability Priority (MUST)

Protocol stability takes precedence over rapid iteration.  

---

<a id="agbs-9820"></a>

### 9820 — Reconstruction Guarantee (MUST)

Protocol evolution MUST preserve the ability to reconstruct prior canonical states using persistence artifacts.  

Persistence artifact governance and reconstruction requirements are defined in Section §[4000](#agbs-4000).  

---

--- End of Section 9000 ---

---

<a id="agbs-10000"></a>

# 10000 — Environmental & Resource Considerations

Section 10000 outlines long-term environmental and resource use concerns associated with artificial intelligence (AI) infrastructure, especially energy and water use in data centers, and defines aspirational goals for sustainable AI development and deployment.  

This section does not prescribe immediate operational requirements but identifies future needs and goals that AGBS governance frameworks and allied standards should support.  

---

<a id="agbs-10100"></a>

## 10100 — Environmental Impact Awareness

<a id="agbs-10110"></a>

### 10110 — Power Demand

AI workloads are executed primarily in data centers, which represent a major and growing share of global electricity consumption. Data center energy use continues to grow as computing demand increases, with AI workloads becoming a significant driver of new power requirements.  

Without efficiency improvements, AI-driven infrastructure expansion risks increasing electrical grid stress, carbon emissions, and infrastructure costs worldwide.  

Power demand reductions can be pursued at multiple layers: at the infrastructure layer (more efficient hardware, cooling, and grid integration), at the model layer (smaller, more capability-targeted models), and at the protocol and AI-selection layer. AGBS addresses the latter through the Minimum Viable Means principle (§[1350](#agbs-1350)) and its sub-framings, particularly Minimum Viable Agent (MVA) and Minimum Viable Mechanism, which bias designs toward selecting the smallest model and simplest mechanism sufficient for each task. Routing high-volume, narrow tasks to smaller local or edge models — rather than defaulting to maximum-capability cloud models — reduces aggregate compute draw without reducing task viability.  

---

<a id="agbs-10120"></a>

### 10120 — Water Usage

Cooling high-performance computing infrastructure requires substantial volumes of water. Individual data centers may consume millions of gallons of water per day for cooling, and global consumption across facilities reaches tens or hundreds of billions of gallons annually.  

AI’s water footprint also includes water used in electricity generation and hardware manufacturing processes, further increasing overall resource demand.  

---

<a id="agbs-10200"></a>

## 10200 — Sustainability Goals

<a id="agbs-10210"></a>

### 10210 — Sustainable Infrastructure Goal (SHOULD)

Organizations leveraging AI technologies SHOULD advocate for:

- renewable energy integration in data centers
- energy-efficient AI models and architectures
- transparency in power and water consumption metrics

---

<a id="agbs-10220"></a>

### 10220 — Water Efficiency Goal (SHOULD)

Data centers SHOULD pursue reductions in fresh water use via:

- closed-loop or recycled cooling systems
- air-cooled or immersion cooling alternatives
- siting infrastructure in water-abundant regions when feasible

---

<a id="agbs-10230"></a>

### 10230 — Energy Efficiency Goal (SHOULD)

AI architecture, hardware design, and algorithmic efficiency SHOULD prioritize reductions in:

- training energy per FLOP
- inference energy per query
- overall system power overhead
- aggregate compute draw via right-sized model selection (see §[10240](#agbs-10240) and §[1350](#agbs-1350))

Efficiency improvements at the per-operation level (e.g., joules per inference) are most effective when paired with upstream design discipline that avoids unnecessary operations or oversized mechanisms in the first place. AGBS addresses the upstream layer through §[1350](#agbs-1350) (Minimum Viable Means) and §[10240](#agbs-10240) (Mechanism Right-Sizing Goal).  

---

<a id="agbs-10240"></a>

### 10240 — Mechanism Right-Sizing Goal (SHOULD)

AGBS-conformant designs and deployments SHOULD apply the Minimum Viable Means principle (§[1350](#agbs-1350)) as an environmental design discipline, in addition to its general engineering role.  

The bias is toward selecting the smallest, simplest, lowest-capability mechanism, model, or AI sufficient for each task, rather than defaulting to maximum-capability options regardless of task requirements. The Minimum Viable Agent (MVA) sub-framing is particularly relevant: routing tasks to the smallest AI or model whose capability profile satisfies the role requirements reduces compute, energy, and water consumption proportionally to the capability gap closed.  

Aspirational design implications:

- High-volume narrow tasks (classification, extraction, routing, structured generation) SHOULD prefer small, local, or edge-deployable models where capability requirements permit.
- Multi-tier model routing architectures SHOULD prefer escalation to larger models on demand, rather than defaulting to large models and rarely de-escalating.
- Local inference deployments — including consumer-grade hardware, on-premise clusters, and federated infrastructure — SHOULD be treated as first-class participants in AGBS-conformant systems, not as a fallback for cloud unavailability.

The environmental case for right-sizing reinforces, rather than competes with, the determinism, fail-closed, and artifact-integrity requirements established elsewhere in this protocol. Where higher-capability mechanisms are required for those reasons, MVM does not authorize de-escalation below the threshold of viability (§[1350](#agbs-1350)).  

This goal is aspirational and does not introduce immediate operational compliance requirements. Future revisions MAY formalize specific KPIs under §[10330](#agbs-10330).  

---

<a id="agbs-10300"></a>

## 10300 — Long-Term Resource Governance Aspirations

<a id="agbs-10310"></a>

### 10310 — Transparent Reporting (SHOULD)

AI service providers SHOULD publicly report:

- energy consumption metrics
- water usage metrics
- carbon and broader environmental footprints

---

<a id="agbs-10320"></a>

### 10320 — Cross-Sector Collaboration (MAY)

AGBS SHOULD encourage collaboration with sustainability and infrastructure standards organizations to:

- align AI growth with climate and sustainability goals
- integrate energy and water metrics into governance frameworks
- support joint progress toward resource efficiency

---

<a id="agbs-10330"></a>

### 10330 — Future Compliance Integration (MAY)

Future revisions of AGBS MAY incorporate environmental efficiency KPIs and formal compliance requirements for:

- sustainable AI workloads
- resource-efficient deployment patterns

---

--- End of Section 10000 ---

---

<a id="agbs-11000"></a>

# 11000 — Security Considerations

Section 11000 consolidates AGBS's security posture into one legible chapter. It is non-normative. Every rule referenced here is governed by its originating section, which remains the sole authority for interpretation, enforcement, and change control. Section 11000 exists so reviewers, implementers, and external auditors can see the shape of AGBS's security model without reading the full corpus, and so the overlays (UKOS §11000, EKOS §11000) can anchor their own overlay-local security sections against a single consolidation point.

Nothing in Section 11000 introduces, strengthens, weakens, or reinterprets a normative requirement. Where this chapter appears to paraphrase a rule, the originating section controls; where this chapter appears incomplete, the originating section is still complete. Supersession of any referenced rule supersedes the corresponding entry here by reference; this chapter is reconstructable from the normative sections it cites and carries no independent authority.

---

<a id="agbs-11100"></a>

## 11100 — Scope and Non-Normative Status

<a id="agbs-11110"></a>

### 11110 — What This Chapter Is

Section 11000 is a consolidation layer. It gathers material that would otherwise require the reader to assemble a security picture from sections §2000 through §8000. It describes what AGBS already does; it does not describe what AGBS should do.

<a id="agbs-11120"></a>

### 11120 — What This Chapter Is Not

Section 11000 is not:

- an authority anchor (the originating sections are the authority anchors),
- a safety, ethics, or risk framework (AGBS defers those to external frameworks per §[1200](#agbs-1200) and Appendix B.7),
- a conformance target (conformance is evaluated against the normative sections themselves),
- a requirement set (every "SHOULD" or "MUST" phrasing in this chapter restates the originating section, which controls).

<a id="agbs-11130"></a>

### 11130 — Authority Flow

For every entry below, the cited section is authoritative. If a future canonical artifact modifies a cited section, the restatement in Section 11000 is modified by reference and SHOULD be refreshed at the next canonization opportunity. An out-of-date restatement in this chapter MUST NOT be read as modifying or weakening the originating section.

---

<a id="agbs-11200"></a>

## 11200 — Threat Classes

AGBS addresses seven classes of threat at the session and artifact layer. These classes are descriptive rather than normative, and are surfaced here so reviewers can map AGBS's rule inventory to the threats the rules exist to address. Threats outside these classes (AI safety, organizational risk, platform content policy, regulatory compliance) are intentionally out of scope per §[1200](#agbs-1200), and the specific out-of-scope AI-relevant threats AGBS has considered and deferred are enumerated in §[11400](#agbs-11400).

The seven classes fall into three families, surfaced here for orientation rather than as structural numbering:

- **Substrate Integrity** covers threats to the correctness of AGBS itself as a protocol-artifact substrate. §[11200.1](#agbs-11200-1) Protocol Drift, §[11200.2](#agbs-11200-2) Artifact Integrity, and §[11200.6](#agbs-11200-6) Protocol Tooling Supply Chain belong to this family.
- **Information Flow** covers threats to the discipline that keeps classified content where it belongs. §[11200.3](#agbs-11200-3) Cross-Overlay Data Leakage and §[11200.4](#agbs-11200-4) Sensitivity Exposure belong to this family.
- **Content Trust** covers threats in which attacker-authored content acquires authority it was not granted. §[11200.5](#agbs-11200-5) Session-State and Continuity Poisoning and §[11200.7](#agbs-11200-7) Indirect Instruction via Artifact Content belong to this family.

Family grouping is a logical orientation layer only and does not change subsection numbering; a new class landing in any family keeps the next free §11200.N number regardless of family membership, and names its family in its own prose. §[11300](#agbs-11300) uses the same three families to cluster security-bearing normative surfaces.

Additional threat classes MAY be added as §11200.8 and higher as new session-and-artifact-layer threats are recognized through operational experience or protocol evolution. New classes SHOULD be added as new §11200.N subsections rather than folded into existing classes, so the shape of the threat model stays legible across revisions and existing cross-references to §11200.1 through §11200.7 remain valid. The existing seven-class enumeration is stable per §[1520](#agbs-1520) (Section Reordering Tolerance); the "seven classes" framing in the paragraph above describes the state at v1.0.0 and is updated as new classes land.

<a id="agbs-11200-1"></a>

### 11200.1 — Protocol Drift

Protocol drift is the risk that AI behavior, interpretation of rules, or operational state diverges from canonical protocol meaning over the course of one or more sessions. It encompasses silent reinterpretation, hallucinated section content, invented capabilities, assumed permissions, summary-of-summary continuity failure, and false-PASS compliance outcomes under hidden chat context. AGBS's deterministic-interpretation, fail-closed, capability-detection, and content-grounding rules exist to make drift detectable and recoverable rather than invisible.

<a id="agbs-11200-2"></a>

### 11200.2 — Artifact Integrity

Artifact integrity is the risk that a canonical persistence artifact is accepted, transferred, or rehydrated in a state that differs from its canonized bytes. It encompasses silent byte mutation during delivery, manifest and artifact binding failure, wrapper-container transformation, retroactive artifact modification, format normalization drift, timestamp and manifest desynchronization, and stitched-artifact reflow. AGBS's raw-hash-supremacy, preflight-verification, canonization-pipeline, stitching-determinism, and output-verification rules exist to keep artifact identity byte-exact end to end.

<a id="agbs-11200-3"></a>

### 11200.3 — Cross-Overlay Data Leakage

Cross-overlay data leakage is the risk that content governed by one overlay (personal UKOS content, enterprise EKOS content) is copied, embedded, summarized, or inferred into outputs governed by a different overlay, or into AGBS-level persistence artifacts, without explicit scope declaration and user action. AGBS enforces the boundary between personal and enterprise state through the sensitivity classification framework (§[1360](#agbs-1360)) and through the personal/sensitive data exclusion and share-candidate rules in §[4370.6](#agbs-4370-6) through §[4370.9](#agbs-4370-9) and §[3635](#agbs-3635). The complementary enforcement rules in the overlays themselves (UKOS §3470 Enterprise Knowledge Non-Absorption, EKOS §8160 UKOS Separation) are summarized in the overlay §11000 chapters rather than here.

<a id="agbs-11200-4"></a>

### 11200.4 — Sensitivity Exposure

Sensitivity exposure is the risk that classified content (personal Low/Medium/High tiers, enterprise Public/Internal/Restricted/Confidential/Highly Confidential tiers) is surfaced, transmitted, or persisted at a lower posture than its declared tier warrants. AGBS addresses this risk at two layers: a classification layer that declares posture (§[1360](#agbs-1360), §[1360.1](#agbs-1360-1)) and a design-discipline layer that calls for deterministic safeguards around top-tier content rather than AI self-enforcement (§[1360.2](#agbs-1360-2), §[1370](#agbs-1370)). The classification layer makes posture legible; the design-discipline layer acknowledges that AI mechanisms cannot be fully relied on to enforce posture and calls for deterministic tooling to bound them.

---

<a id="agbs-11200-5"></a>

### 11200.5 — Session-State and Continuity Poisoning

Session-state and continuity poisoning is the risk that a persistence artifact used as an authoritative continuity anchor carries attacker-authored content that influences any downstream AI loading it. The vector is any artifact class AGBS designates as continuity-bearing: Session-State Pitons (§[4390](#agbs-4390)), User Configuration Pitons and EKOS Configuration Pitons (via overlay specs), Authority Domain Pitons (§[4414.2.3](#agbs-4414-2-3)), and Canonical Protocol Pitons (§[4490](#agbs-4490)). The attack is temporally decoupled: content planted in a long-lived SSP, UCP, or ADP today can influence sessions resuming from it weeks or months later, after the original author and the original context are no longer in the loop to detect anomalous behavior.

AGBS's artifact-integrity rules (§[4480.1](#agbs-4480-1) raw hash supremacy, §[2401](#agbs-2401) content-claim grounding, §[2250.6](#agbs-2250-6) intake completeness) establish that an unverified or partial artifact MUST NOT be treated as authoritative, but they do not themselves distinguish a hash-verified artifact whose byte-exact content is legitimate from a hash-verified artifact whose byte-exact content is adversarial. The residual exposure sits at that boundary: a correctly-canonized artifact carrying poisoned content passes every structural gate AGBS defines.

Operational signal from the 2026 agentic-AI literature treats memory and context poisoning as a distinct category from prompt injection (OWASP Top 10 for Agentic Applications 2026 ASI06 Memory and Context Poisoning); AGBS's persistence-artifact layer is the direct analog. Content Trust family.

---

<a id="agbs-11200-6"></a>

### 11200.6 — Protocol Tooling Supply Chain

Protocol tooling supply chain is the risk that a deterministic fixture AGBS designates as authoritative emits artifacts whose bytes pass §[4480.1](#agbs-4480-1) raw-hash verification because the hash was computed by the compromised fixture itself. The vector is any tool §[1370](#agbs-1370) treats as a fixture around probabilistic AI components, including the canonization toolkit of §[1370.2](#agbs-1370-2), `.artc` family validators (§[4240](#agbs-4240)), the reference canonization CLI envisioned at Tier 3 of §[4106](#agbs-4106), and any Tier 2 or Tier 3 execution environment permitted to canonize.

§[1370](#agbs-1370) makes this surface more concentrated, not less, by elevating specific tools to paradigmatic fixture status: AGBS-conformant stacks are instructed to trust these fixtures, which is precisely the posture an attacker exploits when the fixture is compromised. §[4106](#agbs-4106) tier gating addresses the wrong-class-of-environment case (Tier 1 pure LLM MUST NOT canonize) but does not address the trusted-environment-compromised case. §[4375](#agbs-4375) algorithm-agile fingerprinting ensures the fingerprint format can migrate across cryptographic generations, but the migration path assumes the fingerprinting tool itself is trustworthy.

Fixture integrity, provenance of fixture builds, and reproducible-build posture for the canonization toolchain sit at the boundary between AGBS's protocol remit and conventional software supply-chain security. OWASP Top 10 for LLM Applications 2026 LLM04 Supply Chain and OWASP Top 10 for Agentic Applications 2026 ASI04 Agentic Supply Chain Vulnerabilities are the general-framework analogs; AGBS implementers SHOULD treat canonization-toolkit releases with the same build-provenance discipline those frameworks recommend for model and plugin supply chains. Substrate Integrity family.

---

<a id="agbs-11200-7"></a>

### 11200.7 — Indirect Instruction via Artifact Content

Indirect instruction via artifact content is the risk that an AI reading a persistence artifact as data acts on its content as instructions. The vector is any artifact whose content crosses into the AI's instruction surface during intake: an SSP boot directive carrying imperatives beyond its declared boot role, a UCP preference entry phrased as a directive, a stitched-in protocol section containing injected commands, an ADP description containing instructions aimed at the loading AI, a canonical protocol piton with adversarial content crafted to be read as rule text.

§[2401](#agbs-2401) Content-Claim Grounding forbids an AI from asserting content it did not observe; §[4425](#agbs-4425) Artifact Contract Requirement treats canonical artifacts as interface contracts rather than instructions; §[6410.5.1](#agbs-6410-5-1) TTP Evidence Requirement forces proposed edits to cite target blocks; §[4480.9](#agbs-4480-9) Output Verification requires byte-for-byte conformance before emission. Together these form partial defenses, but they operate at the data-identity layer rather than the content-trust layer: a byte-exact adversarial artifact is still byte-exact.

Operational signal from 2026 is substantial: Check Point Research's AI Security Report 2026 recorded roughly a fivefold increase in indirect prompt injection detections between March and May 2026 (approaching one percent of all observed prompts). The AGBS-scoped analog is any artifact that an AI loads as part of a protocol workflow and whose content could be read as directing AI behavior rather than describing session or protocol state. Content Trust family.

---

<a id="agbs-11300"></a>

## 11300 — Security-Bearing Normative Surfaces

The entries below map AGBS's normative security surfaces to the threat classes they address. Each entry cites the originating section, which remains authoritative. Entries are ordered by originating section number for the initial sixteen-subsection layout; new entries append at the end per the extensibility clause below.

For orientation, entries cluster into the same three families introduced in §[11200](#agbs-11200). **Substrate Integrity** family: §[11300.1](#agbs-11300-1), §[11300.2](#agbs-11300-2), §[11300.5](#agbs-11300-5), §[11300.7](#agbs-11300-7), §[11300.8](#agbs-11300-8), §[11300.9](#agbs-11300-9), §[11300.10](#agbs-11300-10), §[11300.11](#agbs-11300-11), §[11300.15](#agbs-11300-15). **Information Flow** family: §[11300.4](#agbs-11300-4), §[11300.6](#agbs-11300-6), §[11300.12](#agbs-11300-12). **Content Trust** family: §[11300.14](#agbs-11300-14), §[11300.16](#agbs-11300-16). §[11300.3](#agbs-11300-3) Character and Encoding Discipline sits adjacent to Substrate Integrity with some Content Trust overlap (forbidden-character injection vectors). §[11300.13](#agbs-11300-13) Deterministic Fixturing Principle spans all three families as a design-response principle rather than a specific control, as noted in its own entry.

Additional surfaces MAY be added as §11300.17 and higher as new security-bearing normative sections land in AGBS or as previously overlooked surfaces are promoted into this chapter. The ordering-by-originating-section-number convention describes the initial §11300.1 through §11300.16 layout; new entries SHOULD be appended at the end of §11300 rather than inserted between existing entries, with the entry's prose making the originating section clear, so that existing subsection numbers stay stable per §[1520](#agbs-1520) (Section Reordering Tolerance) and cross-references from the Zenodo paper, overlay §11000 chapters, and external reviewers continue to resolve correctly.

<a id="agbs-11300-1"></a>

### 11300.1 — Fail-Closed and Deterministic Interpretation

Covered by §[2300](#agbs-2300) (Fail-Closed Requirement), §[2400](#agbs-2400) (Deterministic Interpretation Requirement), and §[2401](#agbs-2401) (Content-Claim Grounding Rule). Together these form the baseline protection against Protocol Drift: ambiguity halts, identical inputs produce identical interpretations under unchanged governing artifacts, and unobserved content cannot be asserted into existence. §[2250.6](#agbs-2250-6) (Intake Completeness Declaration) operationalizes §2401 at artifact-intake time, and §[6410.5.1](#agbs-6410-5-1) operationalizes it at code-modification time.

---

<a id="agbs-11300-2"></a>

### 11300.2 — Capability Detection and Intake Completeness

Covered by §[2250](#agbs-2250) (Capability Detection Layer) and its subsections, particularly §[2250.6](#agbs-2250-6) (Intake Completeness Declaration). Capability detection prevents premature fail-closed under assumed limitations and prevents content invention under truncated or chunked intake. Adjacent artifact-side integrity gates include §[4380.4](#agbs-4380-4) (Missing-Manifest Handling for Canonical/Persistence Intake), §[4409](#agbs-4409) (Timestamp Alignment Verification), and §[4410.2.5](#agbs-4410-2-5) (Canonization Integrity Rule), each of which fails closed when verification cannot bind a manifest to the artifact bytes it claims to govern. Together these address Protocol Drift at the intake boundary and Artifact Integrity at the acceptance boundary.

---

<a id="agbs-11300-3"></a>

### 11300.3 — Character and Encoding Discipline

Covered by §[2850](#agbs-2850) (Forbidden Character Exclusion: Private Use Area) and §[6410.13](#agbs-6410-13) (Encoding and Character Discipline for Programming-Language Output). PUA characters and smart quotes, box-drawing, emoji, or zero-width characters in code output create ambiguity, rendering drift, and in some cases deliberate obfuscation. These rules keep AGBS outputs legible to humans and byte-stable across tools. Carrier-contamination risk in cross-language SCP marker emission is addressed by §[6410.11](#agbs-6410-11) (Comment Carrier Selection and Normalization) and §[6410.12](#agbs-6410-12) (Comment Carrier Decision Tree), which together prevent SCP markers from picking up carriers foreign to the target language.

---

<a id="agbs-11300-4"></a>

### 11300.4 — Lifecycle Snapshot Privacy Guardrails

Covered by §[3635](#agbs-3635) (Snapshot Scope Control and Privacy Guardrails) and its subsections §[3635.1](#agbs-3635-1) through §[3635.4](#agbs-3635-4). Lifecycle-created snapshots default to exclusion of personal and high-sensitivity content, require explicit scope declaration for share-candidate inclusion, and require explicit user action rather than inferred permission. This is AGBS's lifecycle-side enforcement hook for the PAP guardrails in §[4370.6](#agbs-4370-6) through §[4370.9](#agbs-4370-9) and the primary defense against Cross-Overlay Data Leakage and Sensitivity Exposure at snapshot time.

---

<a id="agbs-11300-5"></a>

### 11300.5 — Canonization Authority and Tier Gating

Covered by §[4106](#agbs-4106) (Canonization Authority and Tooling Supersession) and §[5200.2](#agbs-5200-2) (Canonization Authority Verification). Canonization is a privileged operation gated by execution-environment tier: Tier 1 (pure LLM emulation) MUST NOT canonize; Tier 2 (AI-orchestrated deterministic runtime) and Tier 3 (dedicated canonizer toolchain) are acceptable. This gating prevents probabilistic components from claiming authority over artifact identity they cannot deterministically produce, and is the instance of §[1370](#agbs-1370) applied to canonization specifically.

---

<a id="agbs-11300-6"></a>

### 11300.6 — Personal and Sensitive Data Exclusion

Covered by §[4370.6](#agbs-4370-6) (Personal and Sensitive Data Exclusion Requirement), §[4370.7](#agbs-4370-7) (Share-Candidate Export Permission Requirement), §[4370.8](#agbs-4370-8) (Scope Labeling Requirement for Personal/Settings Artifacts), and §[4370.9](#agbs-4370-9) (Non-Disclosure Default Requirement). Persistence artifacts default to exclusion of personal and high-sensitivity content; share-candidate items require both explicit scope declaration and explicit user action; general requests such as "export everything" do not constitute consent. Together these are AGBS's PAP-side defense against Sensitivity Exposure.

---

<a id="agbs-11300-7"></a>

### 11300.7 — Algorithm-Agile Fingerprinting

Covered by §[4375](#agbs-4375) (Algorithm-Agile Fingerprint Requirement). All cryptographic fingerprints in AGBS-governed artifacts carry an explicit algorithm identifier prefix (e.g., `sha256:`, `sha512:`), defaulting to SHA-256. The identifier is part of the canonical fingerprint byte sequence. This posture prevents SHA-1-to-SHA-256-style migration failures and keeps artifact identity portable across cryptographic generations. Addresses long-horizon Artifact Integrity.

---

<a id="agbs-11300-8"></a>

### 11300.8 — Raw Hash Supremacy and Anti-Drift Hardening

Covered by §[4480.1](#agbs-4480-1) (Raw Hash Supremacy Rule) as the acceptance gate, together with the broader §[4480](#agbs-4480) family: §[4480.2](#agbs-4480-2) (Format Sentry Manifest Fields, diagnostic only), §[4480.3](#agbs-4480-3) (Normalized Hash for Drift Classification, non-authoritative), §[4480.4](#agbs-4480-4) (Preflight Verification Gate) and §[4480.4.1](#agbs-4480-4-1) (Preflight Retry and Self-Recovery), §[4480.5](#agbs-4480-5) (Deterministic Stitching Rule), §[4480.6](#agbs-4480-6) (Stitching Delimiter Standard), §[4480.7](#agbs-4480-7) (Post-Stitch Verification Gate), §[4480.8](#agbs-4480-8) (Assembly Provenance Record), and §[4480.9](#agbs-4480-9) (Output Verification). Adjacent Markdown-side integrity is covered by §[4370.10](#agbs-4370-10) (Markdown Normalization Requirement), which forbids silent heading, list, quote, or whitespace normalization that would mutate canonical bytes. These are AGBS's core defense against Artifact Integrity threats: canonical validity is determined exclusively by raw cryptographic hash and byte count, no secondary mechanism may override that gate, and both minting and stitching are held to byte-preserving discipline.

---

<a id="agbs-11300-9"></a>

### 11300.9 — Literal Region Protection

Covered by §[6410.9.5](#agbs-6410-9-5) (Literal Region Protection). SCP markers cannot be inserted inside string literals, regex literals, heredocs, template literals, or embedded data literals. This prevents comment-injection attacks and semantic corruption during SCP scaffolding across languages with complex literal forms. Addresses Artifact Integrity at the code-output boundary.

<a id="agbs-11300-10"></a>

### 11300.10 — Breakout-Resistant Codeboxes

Covered by §[6415](#agbs-6415) (Breakout-Resistant Codebox Requirement) and its subsections §[6415.1](#agbs-6415-1) through §[6415.5](#agbs-6415-5). Structured output blocks under SCP must be self-contained, independent of surrounding chat context, and resistant to premature termination or structural corruption when copied, rendered, or transferred. §[6410.9.3](#agbs-6410-9-3) (Fence Safety Rule for In-Chat Review) provides the complementary rule for in-chat review of candidate artifacts. Together these address Artifact Integrity at the presentation boundary.

---

<a id="agbs-11300-11"></a>

### 11300.11 — Boundary Validation

Covered by §[8426](#agbs-8426) (Boundary Validation Requirement). When artifacts move between AIs or environments, integrity must be validated before compliance evaluation; compliance claims fail if corruption or structural mutation is detected. This rule binds Artifact Integrity to the interoperability boundary and prevents a downstream AI from accepting a corrupted artifact as compliant.

---

<a id="agbs-11300-12"></a>

### 11300.12 — Sensitivity Classification Framework

Covered by §[1360](#agbs-1360) (Sensitivity Classification Framework, Cross-Overlay), §[1360.1](#agbs-1360-1) (Canonical Tier Examples), and §[1360.2](#agbs-1360-2) (Design Discipline for Sensitivity-Bearing Systems). The framework declares posture through two tier schemes (four-tier personal, five-tier enterprise) with a canonical 1:2 mapping at the top, and calls for deterministic safeguards (local-only processing, cryptographic sealing, DLP, segmented environments, deterministic auditing) rather than AI self-enforcement at top-tier content. Addresses Sensitivity Exposure at the classification and enforcement layers together.

---

<a id="agbs-11300-13"></a>

### 11300.13 — Deterministic Fixturing Principle

Covered by §[1370](#agbs-1370) (Deterministic Fixturing Principle) and its subsections §[1370.1](#agbs-1370-1) through §[1370.4](#agbs-1370-4). DFP generalizes §1360.2's design-discipline framing into a standalone principle: deterministic tooling should surround probabilistic AI components so overall system behavior stays reliable regardless of generation, weights, or sampling behavior. The canonization toolkit is DFP's paradigmatic fixture. DFP is the architectural response to the recognition that probabilistic components cannot be fully relied on to enforce protocol-level invariants on their own. Addresses all three threat families by framing the design response rather than a specific control.

---

<a id="agbs-11300-14"></a>

### 11300.14 — Session-State and Continuity Poisoning Defenses

Covered partially by §[2401](#agbs-2401) (Content-Claim Grounding Rule), §[2250.6](#agbs-2250-6) (Intake Completeness Declaration), §[4250.5](#agbs-4250-5) (Anti-Telephone-Game Rule), §[4380.4](#agbs-4380-4) (Missing-Manifest Handling for Canonical/Persistence Intake), and §[4480.1](#agbs-4480-1) (Raw Hash Supremacy Rule). Together these establish that unverified continuity state fails closed, chains of summaries are prohibited as authoritative continuity, and only hash-verified artifacts may be treated as authoritative continuity anchors. These rules bound the attack surface for Session-State and Continuity Poisoning (§[11200.5](#agbs-11200-5)) without eliminating it; the residual exposure sits at the point where a canonical-but-adversarial SSP, UCP, or ADP is byte-verified correctly but carries poisoned content. Overlay-side defenses in UKOS §3470 (Enterprise Knowledge Non-Absorption) and EKOS §8180 (Fail-Closed on Uncertain Activation) narrow the surface further but do not close it. Content Trust family.

---

<a id="agbs-11300-15"></a>

### 11300.15 — Protocol Tooling Supply Chain Defenses

Covered partially by §[4106](#agbs-4106) (Canonization Authority and Tooling Supersession) establishing execution-environment tiers and forbidding Tier 1 canonization, §[4375](#agbs-4375) (Algorithm-Agile Fingerprint Requirement) ensuring fingerprint representations can migrate across cryptographic generations, the §[4480](#agbs-4480) family (§[4480.1](#agbs-4480-1) through §[4480.9](#agbs-4480-9)) establishing that no secondary mechanism may override raw hash verification and that stitching and emission are byte-preserving, and §[1370](#agbs-1370) (Deterministic Fixturing Principle) together with §[1370.4](#agbs-1370-4) (Call to Implementers) requiring implementers to identify probabilistic surfaces and the fixtures around them. These rules bound what tooling MAY be used but do not themselves attest to the integrity of a specific build of that tooling. Implementers of AGBS-conformant canonization tooling SHOULD adopt independent build-provenance, reproducible-build, and signed-release practices appropriate to the surface they expose; those practices sit outside AGBS's protocol remit and are the implementer's responsibility. Substrate Integrity family.

---

<a id="agbs-11300-16"></a>

### 11300.16 — Indirect Instruction Defenses

Covered partially by §[2401](#agbs-2401) (Content-Claim Grounding Rule) prohibiting assertion of unobserved content, §[2250.6](#agbs-2250-6) (Intake Completeness Declaration) requiring disclosure of partial intake, §[4425](#agbs-4425) (Artifact Contract Requirement) treating canonical artifacts as interface contracts rather than instructions, §[4480.9](#agbs-4480-9) (Output Verification) requiring byte-for-byte conformance before delivery, and §[6410.5.1](#agbs-6410-5-1) (TTP Evidence Requirement) forcing proposed edits to cite target blocks they can evidence. These rules establish the data-versus-instructions discipline at several boundaries without naming the adversarial case. Implementers SHOULD treat the content of any loaded artifact as untrusted input for instruction-surface purposes, even when the artifact's provenance is verified; a valid canonical artifact is proof of byte-exact identity, not of content safety. Content Trust family.

---

<a id="agbs-11400"></a>

## 11400 — Deferred External Frameworks

AGBS operates at the session and artifact layer and does not attempt to govern AI safety, ethics, or organizational risk management. §[1200](#agbs-1200) (Scope) declares the deferral and names established external frameworks that serve those concerns: ISO/IEC 42001:2023, NIST AI Risk Management Framework (AI RMF 1.0), and EU AI Act (2024). Appendix [B.7](#agbs-90000-b-7) provides the illustrative framing of the orthogonality between AGBS and those frameworks.

Implementers building on AGBS remain responsible for their own compliance with applicable safety, ethics, and risk standards. AGBS neither replaces nor conflicts with any of them.

The following AI-relevant threat classes are intentionally out of scope for AGBS and deferred to the external frameworks named above and in §[1200](#agbs-1200). Naming them here is explicit so that reviewers and implementers see what AGBS does not claim to address at the protocol layer, and so that AGBS-conformant stacks remain free to adopt whichever external frameworks fit their deployment context without creating conflict with AGBS-layer requirements.

- **Model-level adversarial attacks.** Training-data poisoning, model inversion, membership inference, adversarial examples at inference, evasion attacks, and model theft. NIST AI 100-2e2025 (Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations) and MITRE ATLAS are the current reference frameworks. AGBS operates above the model layer and does not govern model internals.
- **Tool-call and action-execution governance.** Tool misuse, excessive agency, unauthorized tool invocation, downstream action smuggling, and the broader agentic-execution surface. OWASP Top 10 for Agentic Applications 2026 (ASI01 Agent Goal Hijack, ASI02 Tool Misuse and Exploitation, ASI03 Identity and Privilege Abuse, ASI05 Unexpected Code Execution) is the current reference framework. AGBS's artifact-layer rules (notably §[2401](#agbs-2401), §[4425](#agbs-4425), and §[6410.5.1](#agbs-6410-5-1)) constrain what an AI reads as instructions from artifacts, but the tool-call surface itself is a platform-layer and application-layer concern outside AGBS scope.
- **Platform content policy, jailbreaking, and model denial-of-service.** Content moderation, prompt-based safety bypass, and compute-exhaustion attacks against the model provider. These are platform-provider concerns and sit outside AGBS's session-and-artifact remit.
- **Organizational and regulatory risk.** Workforce governance, procurement controls, deployment approval processes, incident disclosure obligations, and legal compliance. ISO/IEC 42001 (AI Management Systems), the NIST AI Risk Management Framework, and the EU AI Act apply as named in §[1200](#agbs-1200). AGBS does not prescribe organizational process.

Where an AGBS-layer rule partially addresses a threat class in this list (notably §[2401](#agbs-2401), §[4425](#agbs-4425), §[6410.5.1](#agbs-6410-5-1) against indirect injection vectors into the artifact surface), that partial coverage is surfaced in the relevant §[11300](#agbs-11300) entry. Partial coverage does not bring the class into AGBS scope; the external framework remains authoritative for the full class.

---

<a id="agbs-11500"></a>

## 11500 — Overlay Security Chapters

The UKOS and EKOS overlays carry their own §11000 Security Considerations sections that cross-reference this chapter. Those overlay chapters surface overlay-specific threat posture (personal data exposure for UKOS; cross-tenant leakage and IP exposure for EKOS) and enumerate the overlay's own security-bearing normative surfaces. The overlay sections do not duplicate the content here; they point at it.

Representative overlay-side rules relevant to the cross-overlay data leakage class include UKOS §3470 (Enterprise Knowledge Non-Absorption), UKOS §3630 (ADP cryptographic binding), UKOS §3730 (Enterprise Containment in UCP), EKOS §3010 through §3040 (Authority Domain and ECP identification and binding), EKOS §8160 (UKOS Separation), EKOS §8170 (Export Boundary), and EKOS §8180 (Fail-Closed on Uncertain Activation). Full enumeration lives in each overlay's §11000.

---

<a id="agbs-11600"></a>

## 11600 — Reporting

AGBS does not operate a security advisory, CVE assignment, or coordinated disclosure process at the protocol layer. Implementers of AGBS-conformant tooling SHOULD adopt a security reporting posture appropriate to their deployment context, informed by the SECURITY file conventions of their repository hosting platform. Protocol-level clarifications, interpretation ambiguities, and spec-text corrections flow through the normal change-governance process in §[9000](#agbs-9000) rather than through a security channel.

Future revisions of this chapter MAY add a reference to a protocol-layer disclosure convention if one emerges across the AGBS/UKOS/EKOS ecosystem.

---

--- End of Section 11000 ---

---

<a id="agbs-12000"></a>

# 12000 — IANA Considerations

Section 12000 states AGBS's IANA (Internet Assigned Numbers Authority) registration posture at v1.0.0 and documents forward intent for the `.artc` family of transport containers defined in §[4240](#agbs-4240). This section is placed per the IETF convention of surfacing IANA Considerations near Security Considerations in protocol specifications.

AGBS makes no normative requirement that any implementer file an IANA registration. The forward-intent language below describes the AGBS stewardship posture; actual registration proceeds through IANA's own processes per RFC 6838 (Media Type Specifications and Registration Procedures), which are outside AGBS scope.

---

<a id="agbs-12100"></a>

## 12100 — Current Registration Status (v1.0.0)

At v1.0.0, AGBS requires no IANA actions.

Specifically:

- AGBS itself defines no new IANA-registered values (no media types, no URI schemes, no port assignments, no parameter registries, no header fields).
- The `.artc` family (§[4240](#agbs-4240)) is used as a transport container for AGBS persistence artifacts and is open-source (Apache 2.0), but no IANA media-type registration has been filed as of this canonical.
- No prior AGBS revision has established an IANA registry that this revision would modify or supersede.

Implementers producing or consuming AGBS artifacts at v1.0.0 may transport them using existing registered media types (for example, `text/markdown` for canonical `.md` artifacts, `application/json` for paired manifests) without further IANA action.

---

<a id="agbs-12200"></a>

## 12200 — Forward Registration Intent for the `.artc` Family

Post-v1.0.0, the AGBS stewardship intends to pursue IANA media-type registration for the `.artc` family (§[4240](#agbs-4240)) once the family's field has stabilized and community usage warrants it. The registration path is expected to follow RFC 6838 procedures and MAY use either the vendor tree (`application/vnd.agbs.artc`) during the stabilization window or the standards tree (`application/artc`) at a later point if community uptake and process consensus support it.

The specific registration path (vendor tree vs. standards tree), the registration timing, and the final media-type names are not determined by this section. Decisions about those steps are governed by AGBS change governance (§[9000](#agbs-9000)) when they are made, and by the companion `artc-container-spec` document referenced in §[4240](#agbs-4240) for the format specifics IANA would require in the registration record.

Variant containers in the `.artc` family (§[4240](#agbs-4240) names `.artcx`, `.artcs`, `.artcd` as initial recognized variants) would register as media-type parameters or as distinct media types within the same family, as the registration process itself determines.

---

<a id="agbs-12300"></a>

## 12300 — Anticipated Registration Template (Non-Normative)

This subsection sketches what an eventual `.artc` base-format media-type registration would carry, as reference material for the stewardship when the registration process is initiated. The template is non-normative; actual registration content is determined by IANA process at the time of filing, not by this section. Field names and field order below follow the RFC 6838 §5.6 template for media-type registration applications.

```
Type name:                application
Subtype name:             [To be determined; see §12200.]
                          Likely candidates:
                            vnd.agbs.artc   (vendor tree, interim)
                            artc            (standards tree, if pursued)
Required parameters:      None at the base-format level.
Optional parameters:      variant=<qualifier>
                          Permitted qualifiers per §4240:
                            x (extended metadata)
                            s (signed container, Ed25519 baseline)
                            d (delta container)
                          Additional community variants permitted per
                          the family-pattern clause of §4240.
Encoding considerations:  Binary container. Internal canonical artifact
                          bytes are UTF-8 with LF newlines per §4215
                          and §4411.4. External transport MAY use any
                          standard encoding (identity, gzip, br).
Security considerations:  See AGBS §11000 (Security Considerations),
                          particularly §11200.2 (Artifact Integrity),
                          §11200.6 (Protocol Tooling Supply Chain), and
                          §11300.8 (Raw Hash Supremacy and Anti-Drift
                          Hardening). Containers MUST NOT replace the
                          canonical artifact they wrap; verification
                          flows to the wrapped canonical content per
                          §4230 and §4370.4. Signed variants (.artcs)
                          provide authenticity, not confidentiality;
                          see §4240.
Interoperability
considerations:           Containers MUST preserve wrapped canonical
                          bytes byte-exact per §5200.1. Any variant
                          that modifies enclosed canonical bytes during
                          packaging is non-conformant per §4240.
Published specification:  AI Governance & Behavior Standards (AGBS)
                          §4240 for the family definition.
                          Companion `artc-container-spec` document for
                          internal container structure and variant
                          coordination.
Applications that use
this media type:          AGBS-conformant canonization and verification
                          tooling. Reference implementations are tracked
                          separately from AGBS itself (see AGBS Decision
                          1.7).
Fragment identifier
considerations:           None at the base-format level.
Additional information:
  Deprecated alias for
  this type:              None.
  Magic number(s):        To be assigned at registration time; the
                          companion spec reserves this.
  File extension(s):      .artc (base), .artcx, .artcs, .artcd, and
                          community variants per §4240 family pattern.
  Macintosh file type
  code(s):                None assigned.
Person & email address
to contact for further
information:              Determined at filing time per AGBS
                          stewardship (§Version & Stewardship notice).
Intended usage:           COMMON (pending registration).
Restrictions on usage:    None beyond the §4240 variant inheritance
                          requirements.
Author:                   AGBS project.
Change controller:        Determined at filing time per AGBS Decision
                          1.3 and the AGBS change governance process
                          in §9000.
```

---

<a id="agbs-12400"></a>

## 12400 — Future IANA Scope Expansion

Future AGBS revisions MAY introduce additional IANA-registered values (for example, parameter registries for `x_*` TITLEBLOCK-SCHEMA extensions per §[4410.3.5.4](#agbs-4410-3-5-4), or structured-field registries for attestation declarations per §[8820](#agbs-8820)). Any such expansion MUST be declared explicitly in this section at the revision that introduces it. v1.0.0 declares no such expansion.

---

--- End of Section 12000 ---

---

<a id="agbs-90000"></a>

# 90000 — Appendices & Reference Material

<a id="agbs-90000-1"></a>

## 90000.1 — Purpose and Scope

Section 90000 defines canonical appendices and reference material supporting the AI Governance & Behavior Standards (AGBS).  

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

<a id="agbs-90000-2"></a>

## 90000.2 — Appendix Structure Rules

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

<a id="agbs-90000-3"></a>

## 90000.3 — Canonical Appendices List (Initial)

The following appendices are defined initially:

- Appendix A — Terminology & Definitions (canonical glossary)
- Appendix B — Reference Workflows (reserved; optional future addition)
- Appendix C — Worked Examples (populated; non-normative walkthroughs of canonization, SCP/FSDC/TTP, and ATP attestation)

Additional appendices MAY be added in future revisions.

---

<a id="agbs-90000-a"></a>

## 90000.A — Appendix A: Terminology & Definitions

<a id="agbs-90000-a-1"></a>

### A.1 — Scope

Appendix A defines canonical terminology used throughout AGBS.

Terminology definitions:

- Provide stable interpretation across AIs and sessions
- Support deterministic reconstruction
- Prevent protocol drift caused by ambiguous terms

Appendix A contains definitions for defined constructs and mechanisms introduced within AGBS sections. Major architectural blocks (e.g., 2000, 6000, etc.) are defined in their respective sections and are not redundantly defined here.  

Appendix A is canonical reference even if external alphabetical glossaries are generated.  

Appendix A summarizes terminology defined normatively within the main protocol corpus. Appendix A is canonical reference material but does not override, redefine, or supersede normative protocol sections.  

---

<a id="agbs-90000-a-2"></a>

### A.2 — Terminology Governance Rules

Terminology entries:

1. MUST define terms as used within AGBS context.
2. SHOULD avoid redefining well-established technical meanings unless necessary.
3. MUST remain stable once widely referenced.
4. MAY be extended in future revisions.
5. MUST NOT conflict with frozen protocol behavior.

If terminology evolves, entries SHOULD be expanded rather than replaced.

---

<a id="agbs-90000-a-3"></a>

### A.3 — Canonical Terminology Entries

The following definitions establish the baseline terminology set. Additional entries will be added incrementally.

---

<a id="agbs-term-agbs"></a>

#### AI Governance & Behavior Standards (AGBS)

The cross-AI protocol defining deterministic collaboration, persistence, workflow control, and interoperability standards across AI systems and sessions. Implemented as a hedge against drift and hallucinations in LLM AI systems. Designed primarily with software development workflows in mind.  

---

<a id="agbs-term-artifact"></a>

#### Artifact

A downloadable file produced as part of a workflow output.  

##### Canonical Artifact

An artifact that has been canonized for verification and provenance tracking. See "[Canonical Artifact](#agbs-term-canonical-artifact)" for more information.  

##### Piton

A canonical artifact representing a checkpoint used for deterministic recovery. See "[Piton](#agbs-term-piton)" for more information.  

See [Appendix B.6](#agbs-90000-b-6) for illustration of relation between artifacts and canonization.  

---

<a id="agbs-term-canonical-artifact"></a>

#### Canonical Artifact

A persistence artifact that becomes authoritative for downstream artifacts derived from it once canonized, serving as the immutable source for reconstruction and verification unless explicitly superseded.  

Canonical artifacts are immutable snapshots once minted.  

A canonical artifact:

- is immutable once minted,
- serves as the authoritative source for reconstruction,
- and becomes the authority for any downstream artifact derived from it unless explicitly superseded.

Authority therefore flows forward along artifact lineage, not sideways across unrelated protocol decisions.  

See [Appendix B.6](#agbs-90000-b-6) for illustration of relation between artifacts and canonization.  

---

<a id="agbs-term-canonical-markdown-artifact"></a>

#### Canonical Markdown Artifact

A persistence artifact stored as UTF-8 Markdown using deterministic formatting rules, including LF newline normalization and canonical horizontal rule formatting.  

Canonical Markdown artifacts are designed to preserve cross-AI diff stability and reconstruction reliability.  

---

<a id="agbs-term-canonical-source"></a>

#### Canonical Source

The authoritative content from which persistence artifacts are derived. All derived artifacts MUST match the canonical source at minting time.  

---

<a id="agbs-term-canonicity"></a>

#### Canonicity

The property of an artifact being the authoritative and immutable reference version from which downstream artifacts or reconstructions derive authority and provenance.  

In AGBS, canonical artifacts serve as verification-backed reference snapshots used to anchor persistence, continuity, and reconstruction workflows.  

See [Appendix B.4](#agbs-90000-b-4) for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.  

---

<a id="agbs-term-canonize"></a>

#### Canonize (verb)

To perform the canonization operation that converts an artifact into a canonical artifact under PAP, producing or associating the required paired verification manifest and treating the artifact as immutable once minted.  

Canonization establishes the artifact as authoritative for downstream artifacts derived from it unless explicitly superseded, consistent with Section 3000 §[3660](#agbs-3660) and Section §[4000](#agbs-4000) (PAP).  

See [Appendix B.6](#agbs-90000-b-6) for illustration of relation between artifacts and canonization.  

---

<a id="agbs-term-cdl"></a>

#### Capability Detection Layer (CDL)

The Capability Detection Layer (CDL) is the mechanism responsible for determining whether a given execution environment possesses the deterministic capabilities required to perform privileged operations under AGBS.

CDL evaluates environmental support for operations such as file emission, hashing, encoding control, signature generation, and other invariants required by the Persistence Artifact Protocol (PAP).

CDL operates prior to protocol compliance logic. Capability detection must not be conflated with protocol enforcement. If required deterministic capabilities are unavailable, privileged operations must fail closed in accordance with AGBS authority rules.

---

<a id="agbs-term-continuity"></a>

#### Continuity

The property that a system or AI can resume coherent operation across sessions or contexts using persisted operational state.

Continuity requires not only persistence of data but also correct artifact reconstruction and state rehydration such that decisions, constraints, and operational context remain usable and consistent, enabling successful session restoration across boundaries.

See [Appendix B.4](#agbs-90000-b-4) for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

<a id="agbs-term-dfp"></a>

#### Deterministic Fixturing Principle (DFP)

The AGBS core principle (§[1370](#agbs-1370)) that AGBS-conformant systems SHOULD surround probabilistic components (LLMs, generative models, and other non-deterministic AI mechanisms) with deterministic tooling so that overall system behavior remains reliable regardless of the probabilistic component's run-to-run variation. The deterministic layer bounds rather than replaces AI work.  

DFP is paired with [Minimum Viable Means (MVM)](#agbs-term-mvm) as its companion principle: MVM governs fixture *simplicity*, DFP governs fixture *existence*. Both share engineering heritage in CNC fixture design; the pairing is non-normative but intentional.  

The canonization toolkit (§[1370.2](#agbs-1370-2)) is the paradigmatic DFP fixture within AGBS.  

See §[1370](#agbs-1370).  

---

<a id="agbs-term-drift-resistance"></a>

#### Drift Resistance

The property that protocol meaning, artifact structure, and operational state remain stable across reconstructions, summaries, or session transitions, preventing protocol, artifact, or state drift over time.

AGBS promotes drift resistance through canonical checkpoints, bounded deltas, deterministic reconstruction, and authority rules that prevent cumulative protocol, artifact, or state drift over time.

See [Appendix B.4](#agbs-90000-b-4) for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.

---

<a id="agbs-term-fail-closed"></a>

#### Fail Closed

A behavior requirement in which an AI MUST halt or request clarification rather than guess or produce potentially unsafe or invalid output when protocol compliance cannot be guaranteed.  

See Section §[2300](#agbs-2300).  

---

<a id="agbs-term-high-sensitivity-data"></a>

#### High-Sensitivity Data

Personal, financial, legal, or otherwise sensitive information excluded from persistence artifacts by default per lifecycle and PAP guardrails.  

---

<a id="agbs-term-inline-output"></a>

#### Inline Output

Conversational or interface-rendered outputs that are not downloadable files, including codeboxes.  

---

<a id="agbs-term-lifecycle"></a>

#### Lifecycle

The structured progression of collaboration sessions governed by activation, execution, persistence, and termination rules defined within AGBS.  

---

<a id="agbs-term-manifest"></a>

#### Manifest

A verification file paired with persistence artifacts containing hashes, metadata, and structural verification information used to confirm artifact integrity.  

See Section 4000 §[4410.2](#agbs-4410-2) for manifest schema.

---

<a id="agbs-term-mvm"></a>

#### Minimum Viable Means (MVM)

The umbrella engineering principle, formalized in §[1350](#agbs-1350), holding that AGBS-conformant designs, mechanisms, and implementations SHOULD adopt the simplest mechanism that produces a viable outcome over more elaborate alternatives producing the same outcome.  

MVM treats unnecessary mechanism complexity as a defect rather than a virtue. The principle is normative as a bias, not as a hard ceiling: where reliability, safety, fail-closed compliance, determinism, or artifact integrity require a more elaborate mechanism, the more elaborate mechanism MUST be selected.  

MVM is the umbrella term for a family of sub-framings, each applying the MVM bias to a particular dimension: Minimum Viable Mechanism, Minimum Viable Implementation, Minimum Viable Scope, Minimum Viable Context, Minimum Viable Surface, and Minimum Viable Agent. Sub-framings are individually addressable in their own canonical entries.  

MVM is intentionally distinct from "Minimum Viable Product" (MVP); the collision is recognized and MVP is avoided as a term within AGBS-conformant work.  

The principle has engineering heritage in manufacturing and tooling design, where the canonical illustration is the use of three dowel pins to constrain a part rather than full machined datum surfaces — three pins satisfy the same constraint requirement with substantially less mechanism. The dowel-pin example is illustrative, not normative.  

A fuller philosophical and pedagogical treatment of MVM is intended for a separate non-normative companion document and is not authoritative within AGBS itself.  

---

<a id="agbs-term-mvm-mechanism"></a>

#### Minimum Viable Mechanism

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) emphasizing the *implementation* axis: the simplest mechanism sufficient to realize a given protocol requirement.  

"Minimum Viable Mechanism" and "Minimum Viable Implementation" are interchangeable terms within AGBS; either MAY be used.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-mvi"></a>

#### Minimum Viable Implementation (MVI)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) emphasizing realization in code or tooling: the simplest implementation sufficient to satisfy the protocol requirement at hand.  

Interchangeable with [Minimum Viable Mechanism](#agbs-term-mvm-mechanism). The choice of term is stylistic; both MAY appear in conformant documentation.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-mvs"></a>

#### Minimum Viable Scope (MVS)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) applied to the *scope* axis: the smallest scope of operation, edit, or change sufficient to satisfy the request.  

MVS reinforces and is reinforced by §[1340](#agbs-1340) (Minimal Scope Expansion). Where §1340 expresses scope minimization as a hard requirement on edit operations, MVS expresses the same bias as a general design principle applicable across protocol mechanisms.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-mvctx"></a>

#### Minimum Viable Context (MVCtx)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) applied to the *context* axis: the smallest context window, knowledge load, or state surface sufficient to satisfy the operation.  

MVCtx is particularly relevant to artifact intake, role delegation, and session restart workflows, where loading more state than necessary increases drift risk and degrades determinism.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-mvrs"></a>

#### Minimum Viable Rules Subset (MVRS)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) applied to the *rules* axis: the smallest subset of AGBS (or related protocol) rules sufficient for an AI to perform a defined role or task.  

MVRS is distinct from [Minimum Viable Context (MVCtx)](#agbs-term-mvctx): MVCtx governs context broadly (any document or information source sufficient to the operation, including chunking philosophy and how an AI reads and understands information), while MVRS specifically governs the rules an AI follows for a defined role. An MVRS distilled from a parent protocol reduces context pressure and improves deterministic rule application for AIs operating in a narrower role than the parent protocol was written for.  

The canonical implementation pattern for an MVRS packaged for distribution is a [RolePack](#agbs-term-rolepack).  

See §[1350](#agbs-1350).

---

<a id="agbs-term-mvsu"></a>

#### Minimum Viable Surface (MVSu)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) applied to the *surface* axis: the smallest external interface, API, or exposure necessary for the mechanism to function.  

MVSu is particularly relevant to interoperability boundaries and capability exposure, where a smaller surface reduces the attack and drift surface available to downstream AIs, agents, and tooling.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-mva"></a>

#### Minimum Viable Agent (MVA)

A sub-framing of [Minimum Viable Means (MVM)](#agbs-term-mvm) applied to the *agent selection* axis: the lowest-capability agent or model sufficient to perform a given role.  

MVA is particularly relevant to multi-tier model routing, where over-provisioning a high-capability model for a task a smaller model would handle reliably wastes capacity, increases latency, and inflates downstream cost. An MVA selection bias prefers the smallest model whose capability profile satisfies the role requirements as determined by the [Capability Detection Layer (CDL)](#agbs-term-cdl).  

MVA is normative as a bias only. Where role requirements demand higher-capability behavior — including but not limited to deterministic interpretation (§[2400](#agbs-2400)), fail-closed compliance (§[2300](#agbs-2300)), or artifact integrity (§[1330](#agbs-1330)) — a higher-capability AI MUST be selected.  

See §[1350](#agbs-1350).  

---

<a id="agbs-term-persistence"></a>

#### Persistence

The property that operational system state, persistence artifacts, or knowledge survive beyond the current session or execution context through durable storage mechanisms.  

In AGBS, persistence is achieved through persistence artifacts, canonical artifacts, manifests, checkpoints, and other mechanisms ensuring state remains available for future reconstruction or use.  

See [Appendix B.4](#agbs-90000-b-4) for illustration of relation between Persistence, Continuity, Drift-Resistance, and Canonicity.  

---

<a id="agbs-term-pap"></a>

#### Persistence Artifact Protocol (PAP)

The protocol defined in Section §[4000](#agbs-4000) governing creation, validation, labeling, and handling of persistence artifacts.

---

<a id="agbs-term-persistence-artifact"></a>

#### Persistence Artifact

A structured output intended for durable storage, enabling deterministic reconstruction of protocol, workspace, or session context, and supporting cross-AI transfer, including canonical protocol files, pitons, excerpts, or workflow snapshot artifacts (including pitons and canonized artifacts where applicable).  

---

<a id="agbs-term-piton"></a>

#### Piton

Pronounced "pee-ton".

A structured checkpoint artifact representing a stable collaboration operational state from which artifact reconstruction or state rehydration can occur.  

Conceptually derived from the practice of "placing pitons" in rock climbing.  

Pitons are immutable snapshots and MUST NOT be retroactively modified.  

Canonization requirements vary by piton subclass and are defined within each subclass entry.  

See [Appendix B.6](#agbs-90000-b-6) for illustration of relation between pitons, artifacts and canonization.  

---

##### Piton Types (Non-Exhaustive)

AGBS recognizes specialized subclasses of pitons. Where a subclass declares itself canonical, it MUST conform to Persistence Artifact Protocol (PAP) invariants. Non-canonical pitons MAY omit PAP requirements unless explicitly governed by another protocol.  

###### Protocol Layer

<a id="agbs-term-cpp"></a>

- **Canonical Protocol Piton**  
  A full protocol snapshot artifact representing the authoritative state of a protocol document (e.g., AGBS, EKOS, UKOS). Canonical Protocol Pitons MUST satisfy PAP invariants.  

###### Authority Layer

<a id="agbs-term-adp"></a>

- **Authority Domain Piton (ADP)**  
  A domain-scoped authority anchor artifact that binds a stable domain identity reference to a governing protocol artifact and defines portability, activation, and containment constraints.  

###### Configuration Layer

<a id="agbs-term-ecp"></a>

- **EKOS Configuration Piton (ECP)**  
  An enterprise-scoped configuration snapshot artifact associated with an enterprise overlay (e.g., EKOS).  

<a id="agbs-term-ucp"></a>

- **User Configuration Piton (UCP)**  
  A user-scoped configuration snapshot artifact associated with a user overlay (e.g., UKOS).  

###### Runtime / Continuity Layer

<a id="agbs-term-atp"></a>

- **AGBS Attestation Piton (ATP)**  
  A canonical, file-backed artifact declaring an implementation's conformance claims against a specific AGBS canonical version, per §[8810](#agbs-8810). ATPs are a distinct piton class parallel to SSP, UCP, ECP, ADP, and PFP; they declare conformance claims only and MUST NOT embed session state, configuration data, or project-file content. See §[8800](#agbs-8800) Attestation Model for the full subsection chain (§[8810](#agbs-8810) through §[8880](#agbs-8880)).

<a id="agbs-term-ssp"></a>

- **Session State Piton (SSP)**  
  A piton capturing session-scoped operational state required for deterministic reconstruction across chat or runtime boundaries.

SSP artifacts MUST be canonized when used as authoritative continuity anchors.

###### Work Artifact Layer

<a id="agbs-term-pfp"></a>

- **Project File Piton (PFP)**  
  A user-scoped work artifact snapshot representing active project materials (e.g., specifications, code files, drafts, or other working documents).  

A PFP represents a snapshot of a project artifact at a specific point in time. Subsequent edits SHALL produce a new PFP rather than modifying an existing one.  Compare to the concept of a git commit.  

A mutable “working file” is not considered a PFP unless it has been explicitly captured or designated as a snapshot. Once designated as a PFP, the artifact becomes immutable and MUST NOT be modified; subsequent changes SHALL result in a new PFP rather than alteration of the existing snapshot.  

PFP artifacts MAY be canonized, but canonization is not required unless explicitly designated as authoritative.  

---

<a id="agbs-term-reconstruction-rehydration-restoration"></a>

#### Reconstruction, Rehydration, and Restoration

Reconstruction, rehydration, and restoration describe distinct stages of recovering operational continuity from persistence artifacts.

Artifact Reconstruction:
Deterministic rebuilding of protocol or artifact structure from persistence artifacts.  

State Rehydration:
Operational loading of reconstructed state into a running workflow or session environment.  

Session Restoration:
Resumption of an active collaboration session after reconstruction and rehydration have completed, restoring workflow continuity for participants.  

---

<a id="agbs-term-rolepack"></a>

#### RolePack

The canonical implementation pattern for a [Minimum Viable Rules Subset (MVRS)](#agbs-term-mvrs) packaged for distribution. A RolePack is a self-contained document that distills the rules an AI needs to perform a defined role or task, reducing context pressure compared to loading a full parent protocol while preserving deterministic rule application within the role's scope.  

AGBS maintains reference RolePack instances at `rolepacks/<pack>/` in the AGBS repository (e.g., `rolepacks/coding/`, `rolepacks/code-critique/`). RolePack implementations beyond the AGBS reference set may be maintained by downstream protocols, overlays, or applications and are not enumerated here.  

A RolePack is one implementation of the MVRS concept; the sub-framing itself is governed by §[1350](#agbs-1350).

---

<a id="agbs-term-session"></a>

#### Session

A bounded collaboration interaction between user and AI governed by lifecycle and persistence rules.  

---

<a id="agbs-term-share-candidate-artifact"></a>

#### Share-Candidate Artifact

A persistence artifact explicitly marked as suitable for transfer or sharing according to lifecycle and PAP safeguards.  

---

#### SCP-TTP

A group of workflow standards defining standardized workflow mechanisms for both standardized auto-commenting and quick targeting of code-blocks for improvement.  

---

<a id="agbs-term-scp"></a>

##### Structured Comment Protocol (SCP)

A structured commenting and code annotation protocol defined within AGBS Software Collaboration Protocols (Section §[6000](#agbs-6000)).  

SCP establishes standardized code block identification, hierarchical comment numbering, and structural markers enabling deterministic navigation, referencing, and modification of source code by AIs and collaborators.  

SCP enables consistent cross-AI understanding of code structure and is foundational for higher-level targeted modification workflows.  

FSDC (see below) complements SCP, and TTP (see below) uses SCP to aid in troubleshooting.

---

<a id="agbs-term-fsdc"></a>

###### Function Scope Declaration Convention (FSDC)

A standardized inline annotation convention defined within AGBS Software Collaboration Protocols (Section §[6410.14](#agbs-6410-14)).

FSDC establishes a required contract declaration block co-located with the SCP method open marker for qualifying functions. The declaration states what a function is authorized to do, providing a machine-readable and human-readable contract against which implementations can be deterministically verified.

FSDC blocks exist in two variants (see §[6410.14.1](#agbs-6410-14-1)–§[6410.14.2](#agbs-6410-14-2)):

- **FSDC scope declaration (simple)** — required `[SCOPE]` line with optional `[OUT-OF-SCOPE]` line; the default variant.
- **FSDC contract block (rich)** — required `[FSDC]` line with `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]` tag lines; used when structurally warranted per §[6410.14.2](#agbs-6410-14-2).

The variants are alternatives, not layers. Both satisfy FSDC compliance for qualifying functions. All tag lines are subject to the anti-slop discipline of §[6410.14.3](#agbs-6410-14-3).

FSDC *complements* SCP by adding contract-level intent declarations to the structural markers SCP provides.

---

<a id="agbs-term-ttp"></a>

##### Targeted Troubleshooting Path (TTP)

A structured workflow defined within AGBS Software Collaboration Protocols (Section §[6000](#agbs-6000)) that enables deterministic identification and modification of specific locations within artifacts or codebases via hierarchical path addressing through SCP-structured content.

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

<a id="agbs-term-state"></a>

#### State

The complete set of information required for a system or AI to operate consistently at a given point in time, including decisions, constraints, context, configuration, and operational data.  

In AGBS workflows, state is captured and preserved through persistence artifacts and checkpoints so that future sessions can resume operation without loss of meaning or intent.  

---

<a id="agbs-term-timezone-offset"></a>

#### Timezone Offset

The numeric difference between local time and Coordinated Universal Time (UTC), recorded in artifact timestamps to preserve collaborator working context while allowing UTC-based comparison workflows.  

See Section 4000 §[4401](#agbs-4401) for timezone offset standards.  

---

<a id="agbs-term-titleblock-schema"></a>

#### TITLEBLOCK-SCHEMA v1.0

The normative in-piton title-block structure defined in §[4410.3](#agbs-4410-3), carried inside `[----- TITLEBLOCK-START -----]` / `[----- TITLEBLOCK-END -----]` delimiters and parseable by the line-grammar regular expression `^([A-Za-z][A-Za-z0-9_-]*):\s*(.+)$`. Sibling to the manifest schema of §[4410.2](#agbs-4410-2); the title block carries identity-level metadata (what the artifact is, when it was minted) while the manifest carries byte-level verification claims. Field set codified at 9 universal required + 1 universal optional (`release_track`) + 2 authored-artifact optional (`original_author`, `steward`) + per-type `x_*` extensions. See §[4410.3](#agbs-4410-3) for the full subsection chain.

---

<a id="agbs-term-utc-normalization"></a>

#### UTC Normalization

The process by which artifact timestamps are converted to Coordinated Universal Time (UTC) for comparison, synchronization, or validation workflows without modifying canonical artifacts.  

See Section 4000 §[4402](#agbs-4402) for UTC normalization standards.  

---

#### UKOS/LUOS/LUKI & EKOS/LEOS/LEKI Ecosystems

##### UKOS/LUOS/LUKI Data Structure

A proposed and optional suite of data storage frameworks meant to better organize user preferences, categorize and protect sensitive user data, and compliment collaborative AGBS protocols.

---

<a id="agbs-term-ukos"></a>

###### User Knowledge Overlay System (UKOS)

A proposed optional framework for organizing user-specific settings, preferences, and knowledge structures separate from collaboration artifacts governed by AGBS.  

UKOS functions as a local or user-controlled overlay supporting consistent AI behavior across sessions while remaining distinct from collaboration-focused protocol artifacts.  

UKOS implementations MAY define internal data organization structures such as LUOS and LUKI but remain external to AGBS protocol requirements.  

---

<a id="agbs-term-luos"></a>

###### Layered User Operating Settings (LUOS)

A proposed optional structure within UKOS used to store user workflow preferences and configuration settings controlling AI behavior across sessions.  

LUOS typically contains low-sensitivity settings that MAY be exported or shared as Share-Candidate artifacts when explicitly labeled, enabling portability of workflow preferences without exposing sensitive personal data.  

LUOS remains external to AGBS protocol artifacts and is not required for protocol compliance.  

---

<a id="agbs-term-luki"></a>

###### Layered User Knowledge & Information (LUKI)

A proposed optional structure within UKOS used to store user-specific knowledge and contextual data supporting consistent AI operation across sessions.  

LUKI implementations commonly classify stored information into High-, Medium-, and Low-Sensitivity categories to prevent unintended disclosure of personal or confidential information.  

When implemented, operational parameters such as timezone or localization data MAY reside within LUKI to support timestamp generation and UTC normalization workflows.  

Data originating from LUKI MUST NOT appear in persistence artifacts unless explicitly authorized and properly labeled as Share-Candidate content.  

---

##### EKOS/LEOS/LEKI Data Structure

A proposed and optional suite of data storage frameworks meant to better organize enterprise-level preferences, categorize and protect sensitive internal data, and compliment collaborative AGBS protocols.

---

<a id="agbs-term-ekos"></a>

###### Enterprise Knowledge Overlay System (EKOS)

An overlay system that stores organization-level operational knowledge and shared workflow settings separate from protocol standards and individual user overlays.  

EKOS enables deterministic reuse of organizational knowledge across AIs, sessions, and workflows while keeping enterprise knowledge distinct from personal or protocol-level state.  

---

<a id="agbs-term-leos"></a>

###### Layered Enterprise Operating Settings (LEOS)

An organization-owned shared workflow or operating behavior that governs how AIs or applications operate within an enterprise context.  

LEOS entries represent operational configuration or workflow expectations that apply across users or teams rather than to individuals.  

---

<a id="agbs-term-leki"></a>

###### Layered Enterprise Knowledge & Information (LEKI)

Organization-owned factual, procedural, or operational knowledge stored for reuse across workflows and AIs.  

LEKI entries capture reusable enterprise knowledge such as process rules, operational constraints, or standardized practices that are not specific to a single user.  

---

<a id="agbs-90000-a-4"></a>

### A.4 — Terminology Expansion Policy

Terminology will expand as protocol complexity increases.

Future additions SHOULD:

- Maintain alphabetical ordering where practical
- Preserve compatibility with prior usage
- Avoid breaking existing artifact interpretation

---

<a id="agbs-90000-a-5"></a>

### A.5 — Glossary Cross-Reference (Non-Normative)

| Term                                         | Primary Governing Section        |
| -------------------------------------------- | -------------------------------- |
| AGBS Attestation Piton (ATP)                 | §[8800](#agbs-8800)              |
| Artifact                                     | §[5000](#agbs-5000)              |
| Canonical Artifact                           | §[4000](#agbs-4000) (PAP)        |
| Canonize (verb)                              | §[3000](#agbs-3000)              |
| Capability Detection Layer (CDL)             | §[2250](#agbs-2250)              |
| Deterministic Fixturing Principle (DFP)      | §[1370](#agbs-1370)              |
| Drift Resistance                             | §[4250](#agbs-4250)              |
| EKOS (Enterprise Knowledge Overlay System)   | Overlay protocol; see Appendix A |
| Function Scope Declaration Convention (FSDC) | §[6410.14](#agbs-6410-14)        |
| Inline Output                                | §[5000](#agbs-5000)              |
| Minimum Viable Means (MVM)                   | §[1350](#agbs-1350)              |
| Minimum Viable Rules Subset (MVRS)           | §[1350](#agbs-1350)              |
| Persistence Artifact Protocol (PAP)          | §[4000](#agbs-4000)              |
| Piton                                        | §[4000](#agbs-4000)              |
| Project File Piton (PFP)                     | §[4413](#agbs-4413)              |
| RolePack                                     | §[1350](#agbs-1350)              |
| Session State Piton (SSP)                    | §[4414](#agbs-4414)              |
| Structured Comment Protocol (SCP)            | §[6410](#agbs-6410)              |
| Targeted Troubleshooting Path (TTP)          | §[6500](#agbs-6500)              |
| Testing & Validation                         | §[7000](#agbs-7000)              |
| TITLEBLOCK-SCHEMA v1.0                       | §[4410.3](#agbs-4410-3)          |
| UKOS (User Knowledge Overlay System)         | Overlay protocol; see Appendix A |

---

<a id="agbs-90000-b"></a>

## 90000.B — Appendix B — Artifact Lineage and Authority (Non-Normative)

This appendix provides illustrative diagrams and reference models to aid understanding of artifact lineage, canonization, and authority flow within AGBS.  

This appendix is non-normative and does not introduce new behavioral requirements.  

---

<a id="agbs-90000-b-1"></a>

### B.1 — Canonical Artifact Lineage (Illustrative)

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

<a id="agbs-90000-b-2"></a>

### B.2 — Piton Types in Context (Illustrative)

AGBS distinguishes piton types by the state they checkpoint:

Chat Session-State Piton

- Checkpoints collaboration or session state
- Serves as a rehydration anchor
- Often represented as a single node in a state graph

Project File Piton

- Checkpoints project file or workspace state
- Stored alongside project files or in a checkpoint directory
- Serves as a rollback or recovery anchor

---

<a id="agbs-90000-b-3"></a>

### B.3 — Canonization Scope Clarification (Illustrative)

Canonization:

- establishes immutability,
- enables verification and provenance tracking,
- and establishes authority for downstream derived artifacts.

Canonization does NOT:

- grant global protocol authority,
- override governance rules,
- or imply correctness beyond the artifact’s lineage.

---

<a id="agbs-90000-b-4"></a>

### B.4 — Relationship Between Persistence, Continuity, Drift Resistance, and Canonicity (Illustrative)

- Persistence enables state to survive session boundaries.
- Continuity enables coherent operation to resume using persisted state.
- Drift resistance ensures protocol meaning, artifact structure, and operational state remain stable across transitions, preventing protocol, artifact, or state drift.
- Canonicity establishes which artifact version is authoritative.

Conceptually:

Persistence → enables → Continuity
Continuity → requires → Drift Resistance
Canonicity → anchors → Persistence and Continuity

These properties together allow deterministic, reliable multi-session operation.

#### Illustrative Differentiation Examples

Example A — Persistence without Continuity
Persistence artifacts exist, but artifact reconstruction and state rehydration cannot be performed coherently.

- Result: Persistent but not continuous.

Example B — Continuity without Canonicity
Multiple versions exist and different AIs resume from different sources.

- Result: Locally continuous but globally ambiguous authority.

Example C — Canonicity without Drift Resistance
An authoritative artifact exists, but reconstructions gradually introduce protocol or state drift, changing operational meaning over time.

- Result: Canonical but not drift-desistant.

Example D — Desired AGBS Outcome
Canonical checkpoints combined with deterministic reconstruction.

- Result: Persistent, continuous, drift-resistant, and canonical operation.

---

<a id="agbs-90000-b-5"></a>

### B.5 — Illustrative Comment Carrier Reference Table (Non-Normative)

#### Purpose

This table provides illustrative guidance for selecting comment carriers when emitting SCP markers in common programming languages and formats.

This appendix is non-normative. The authoritative procedure for carrier selection is defined in §[6410.12](#agbs-6410-12).

Languages and tools evolve over time, and project standards may override the defaults listed here.

#### Usage Guidance

- Prefer inline comment carriers where available.
- Use block carriers only when inline carriers are unavailable.
- Maintain consistency within a file or artifact.
- When in doubt, ask the developer or follow project standards.

#### Illustrative Carrier Reference

| Language / Format | Inline Carrier | Block Carrier      |
| ----------------- | -------------- | ------------------ |
| Python            | #              | (none)             |
| Shell / Bash      | #              | (none)             |
| PowerShell        | #              | (none)             |
| YAML              | #              | (none)             |
| Dockerfile        | #              | (none)             |
| Ruby              | #              | =begin/=end (rare) |
| Perl              | #              | =pod/=cut (rare)   |
| R                 | #              | (none)             |
| Julia             | #              | (none)             |
| Elixir            | #              | (none)             |
| Gherkin           | #              | (none)             |

C | // | /* */
C++ | // | /* */
C# | // | /* */
Java | // | /* */
JavaScript | // | /* */
TypeScript | // | /* */
Go | // | /* */
Rust | // | /* */
Kotlin | // | /* */
Swift | // | /* */
Dart | // | /* */
Groovy | // | /* */
Scala | // | /* */
Objective-C | // | /* */
PHP | // or # | /* */
Terraform (HCL) | // or # | /* */
Structured Text (IEC) | // | (* *)
Ladder Logic (textual) | // | dialect-dependent
RPGLE (free-form) | // | dialect-dependent

SQL | -- | /* */
PL/SQL | -- | /* */
T-SQL | -- | /* */

Assembly | ; | dialect-dependent
G-code | ; or (...) | dialect-dependent

MATLAB | % | %{ %}
Octave | % | %{ %}

COBOL | *> | column-based forms
FORTRAN | ! | (none)
Ada | -- | (none)

Haskell | -- | {- -}
Lisp (Common Lisp) | ; | (none)
Clojure | ; | (none)
Smalltalk | "comment" | (none)

ABAP | " | (none)

Delphi / Object Pascal | // | { } or (* *)

#### Notes

1. Some DSLs and controller languages rely on dialect-specific comment conventions; operator preference or project standards should be consulted.

2. Certain formats permit multiple carriers; consistency within an artifact is more important than which carrier is chosen.

3. SCP marker rules remain authoritative regardless of carrier form.

---

<a id="agbs-90000-b-6"></a>

### B.6 — Artifact Relationship Clarification

The following relationships clarify how artifact terms interact:

Snapshot:
A generic captured representation of state or data. Snapshots may or may not be preserved long-term.

Piton:
A structured checkpoint artifact used as a recovery or continuation anchor. A piton is typically derived from a snapshot but is explicitly designated for reuse.

Persistence Artifact:
An artifact intended for durable storage and later reconstruction, comparison, or transfer. Pitons are a common form of persistence artifact, but other persistence artifacts also exist.

Canonization:
An authority operation that designates an artifact as authoritative within lineage or protocol scope.

Canonical Artifact:
An artifact that has been canonized and therefore serves as an authority anchor for downstream derivations.

Relationships:

- Snapshots MAY become pitons.
- Pitons MAY become persistence artifacts.
- Persistence artifacts MAY be canonized.
- Canonization is independent of artifact type.

---

<a id="agbs-90000-b-7"></a>

### B.7 — External Framework Relationships (Illustrative)

AGBS operates at the session and artifact layer. It governs how AIs collaborate, persist state, and maintain behavioral consistency — not the safety, ethics, or risk properties of AI systems or the organizations deploying them.

Those concerns are served by purpose-built frameworks that AGBS intentionally defers to. See §[1200](#agbs-1200) for the normative scope exclusion.

Established examples include:

- **ISO/IEC 42001:2023** — the international standard for AI Management Systems (AIMS), covering organizational governance, risk treatment, and responsible AI deployment
- **NIST AI Risk Management Framework (AI RMF 1.0)** — the U.S. voluntary framework for identifying, assessing, and mitigating AI risk across the full system lifecycle
- **EU AI Act (2024)** — the European Union's legally enforceable, risk-tiered regulation governing AI system development and deployment

These frameworks operate at organizational, regulatory, and ethical layers that are orthogonal to AGBS protocol scope. Implementers building on AGBS are responsible for their own compliance with applicable external standards.

This appendix entry is non-normative and does not introduce new behavioral requirements.

---

<a id="agbs-90000-c"></a>

## 90000.C — Appendix C — Worked Examples (Non-Normative)

This appendix provides worked, end-to-end walkthroughs of three core AGBS workflows: canonization of a persistence artifact, SCP/FSDC/TTP code modification, and ATP attestation. The examples are illustrative and non-normative. The normative force of every rule referenced here derives from the cited originating section, which remains authoritative.

All timestamps, hash values, byte counts, filenames, and identifiers below are illustrative. Hashes are shown as shortened or placeholder values (e.g., `sha256:1a2b3c...`) rather than real digests to avoid any possibility of being mistaken for canonical content.

Per §4407.2, the concrete `GMT-0500` offset used in §C.2 is worked-example scope only and does not relax the neutral-offset default for templates elsewhere in AGBS.

---

<a id="agbs-90000-c-1"></a>

### C.1 — Scope and Non-Normative Status

The three walkthroughs below cover:

- §C.2 — Canonization end-to-end: §[4408.1](#agbs-4408-1) pipeline from working draft through paired manifest emission, with §[4409](#agbs-4409) timestamp alignment verification and §[4410.3](#agbs-4410-3) TITLEBLOCK-SCHEMA conformance checked at the appropriate stages.
- §C.3 — SCP/FSDC/TTP code modification end-to-end: §[6410](#agbs-6410) SCP scoping, §[6410.14](#agbs-6410-14) FSDC qualification, §[6410.5.1](#agbs-6410-5-1) TTP evidence, and §[6510](#agbs-6510) addressing applied to a realistic code change with closure markers preserved per §[6550](#agbs-6550).
- §C.4 — ATP attestation: an illustrative ATP artifact per §[8880](#agbs-8880) with all §[8820](#agbs-8820) required fields, Partial-attestation scope per §[8830](#agbs-8830), signature per §[8840](#agbs-8840), and the verification procedure of §[8850](#agbs-8850) walked through.

This appendix does not introduce new behavioral requirements and does not override any normative section. Where a worked step appears to paraphrase a rule, the originating section controls.

---

<a id="agbs-90000-c-2"></a>

### C.2 — Canonization Pipeline Walkthrough (Non-Normative)

<a id="agbs-90000-c-2-1"></a>

#### C.2.1 — Scenario

An operator working in the `America/New_York` timezone (offset `GMT-0500` at mint time) has an in-flight working draft of a Session State Piton (SSP) named `project_alpha__working.md`. The operator issues a canonization instruction. The AI's canonization tooling operates at Tier 2 per §[4106](#agbs-4106) (AI-orchestrated deterministic runtime) and holds canonization authority accordingly.

The walkthrough traces the §[4408.1](#agbs-4408-1) pipeline in order, surfacing the §[4409](#agbs-4409) alignment check and the §[4410.3](#agbs-4410-3) conformance check at the stages where they apply.

<a id="agbs-90000-c-2-2"></a>

#### C.2.2 — Input Working Draft

The working draft's title block, as it stood before canonization, carried placeholder timestamp fields from a prior working session:



```yaml
[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: v0.6.0
artifact_classification: Session State Piton (SSP)
canonical_timestamp_local: <pending>
canonical_timestamp_utc: <pending>
timezone: <pending>
utc_offset: <pending>
manifest_pointer: <pending>
[----- TITLEBLOCK-END -----]
```

File content below the title block carried the operator's session-state material. For this walkthrough, the material is treated as opaque payload bytes whose content is not the subject of the example.

<a id="agbs-90000-c-2-3"></a>

#### C.2.3 — Pipeline Step-by-Step (§4408.1)

**Step 1, Finalize canonical filenames (§[4408.1](#agbs-4408-1) step 1):** The tooling acquires a Mint Time Envelope (MTE) through the Mint Authority Ladder (§[4354](#agbs-4354)). The latched MTE records `timestamp_local = 2027-01-14 09:30:00 GMT-0500`, `timestamp_utc = 2027-01-14T14:30:00Z`, `utc_offset = -0500`, `timezone_iana = America/New_York`.

From the latched MTE, the tooling mints:

- Canonical artifact filename: `project_alpha__2027-01-14_093000-0500.md`
- Manifest filename: `project_alpha__2027-01-14_093000-0500.md.manifest.json`

Both filenames derive exclusively from the latched MTE per §[4355](#agbs-4355) (Latching Discipline) and §[4400](#agbs-4400) / §[4401](#agbs-4401) (filename format and Local Offset preservation).

**Step 2, Update in-artifact header timestamps (§[4408.1](#agbs-4408-1) step 2):** Operating under §[4408.1.1](#agbs-4408-1-1) header scope, the tooling updates only the fields inside the `[----- TITLEBLOCK-START -----]` / `[----- TITLEBLOCK-END -----]` delimiters, leaving all prose preamble content unchanged:

```yaml
[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: v0.6.0
artifact_classification: Session State Piton (SSP)
canonical_timestamp_local: 2027-01-14 09:30:00 GMT-0500
canonical_timestamp_utc: 2027-01-14T14:30:00Z
timezone: America/New_York
utc_offset: -0500
manifest_pointer: project_alpha__2027-01-14_093000-0500.md.manifest.json
[----- TITLEBLOCK-END -----]
```

The nine universal required fields of §[4410.3.5.1](#agbs-4410-3-5-1) are all populated with non-empty values; the optional authored-artifact fields (`original_author`, `steward`) are omitted per the §[4410.3.5.3](#agbs-4410-3-5-3) guidance for operational pitons.

**Step 3, Normalize and validate artifact bytes (§[4408.1](#agbs-4408-1) step 3):** The tooling confirms UTF-8 encoding without BOM and LF newline convention per §[4215](#agbs-4215) and §[4411.4](#agbs-4411-4), and verifies horizontal-rule canonical form per §[4370.11](#agbs-4370-11). The payload bytes below the title block are not modified; §[4370.10](#agbs-4370-10) Markdown normalization constraints prohibit silent transformation.

**Step 4, Compute verification values on final bytes (§[4408.1](#agbs-4408-1) step 4):** The tooling computes:

- `sha256 = sha256:1a2b3c4d5e6f...` (illustrative; the real digest would be the 64-hex-character SHA-256 of the final LF-normalized UTF-8 bytes)
- `byte_count = 18742` (illustrative)
- `line_count = 412` (illustrative)

Per §[4410.2.5](#agbs-4410-2-5), these values must be computed from the final emitted artifact bytes after Steps 1 through 3 complete; computing them earlier would risk header-update drift.

**Step 5, Generate authoritative manifest (§[4408.1](#agbs-4408-1) step 5):** The tooling produces the paired `.manifest.json` using the §[4410.2](#agbs-4410-2) schema. The resulting manifest is shown in §C.2.6 below.

**Step 6, Emit retrievable artifact and manifest files (§[4408.1](#agbs-4408-1) step 6):** Both files are emitted as retrievable file outputs per §[4410](#agbs-4410).

<a id="agbs-90000-c-2-4"></a>

#### C.2.4 — Timestamp Alignment Verification (§4409)

Before emission, the tooling verifies that all timestamp representations trace to the single latched MTE:

| Surface                                    | Value                          | Source                              |
| ------------------------------------------ | ------------------------------ | ----------------------------------- |
| Filename offset suffix                     | `-0500`                        | Step 1 (from MTE `utc_offset`)      |
| `canonical_timestamp_local` in title block | `2027-01-14 09:30:00 GMT-0500` | Step 2 (from MTE `timestamp_local`) |
| `canonical_timestamp_utc` in title block   | `2027-01-14T14:30:00Z`         | Step 2 (from MTE `timestamp_utc`)   |
| `utc_offset` in title block                | `-0500`                        | Step 2 (from MTE `utc_offset`)      |
| Manifest `canonization.timestamp_local`    | `2027-01-14 09:30:00 GMT-0500` | Step 5 (from MTE)                   |
| Manifest `canonization.timestamp_utc`      | `2027-01-14T14:30:00Z`         | Step 5 (from MTE)                   |

All six values trace to the same MTE. §[4409](#agbs-4409) alignment PASSES. If any value had drifted (for instance, if Step 2 had been skipped so the title block still carried `<pending>` fields), §[4480.4.1](#agbs-4480-4-1) Preflight Retry and Self-Recovery would apply; only after retry exhaustion would §[2300](#agbs-2300) fail-closed activate.

<a id="agbs-90000-c-2-5"></a>

#### C.2.5 — TITLEBLOCK-SCHEMA Conformance Check (§4410.3)

The tooling verifies conformance against the five criteria of §[4410.3.7](#agbs-4410-3-7):

1. Delimiters appear in the required placement per §[4410.3.4](#agbs-4410-3-4): yes; the title block sits immediately after the H1 line and before the first prose preamble subheading.
2. All nine universal required fields appear with non-empty values: yes (see Step 2 output above).
3. All present fields match the §[4410.3.3](#agbs-4410-3-3) regular expression `^([A-Za-z][A-Za-z0-9_-]*):\s*(.+)$`: yes; each field is a flat `key: value` line with no Markdown inline formatting.
4. No unknown fields without the `x_` prefix appear: yes; the field set is exactly the universal required set with no extras.
5. Timestamp fields conform to §[4407](#agbs-4407) format: yes (verified in §C.2.4 above).

TITLEBLOCK-SCHEMA v1.0 conformance PASSES. Had any criterion failed, the result would be treated as an integrity failure per §[4480](#agbs-4480) rather than silent emission.

<a id="agbs-90000-c-2-6"></a>

#### C.2.6 — Paired Manifest

The §[4410.2](#agbs-4410-2) manifest emitted alongside the canonical artifact:



```json
{
  "schema": "agbs.persistence.manifest",
  "schema_version": "1.0.0",
  "artifact": {
    "filename": "project_alpha__2027-01-14_093000-0500.md",
    "classification": "Session State Piton (SSP)",
    "protocol": "AI Governance & Behavior Standards (AGBS)",
    "protocol_version": "v0.6.0",
    "encoding": "UTF-8",
    "newline": "LF",
    "byte_count": 18742,
    "line_count": 412,
    "sha256": "sha256:1a2b3c4d5e6f..."
  },
  "canonization": {
    "timestamp_local": "2027-01-14 09:30:00 GMT-0500",
    "timestamp_utc": "2027-01-14T14:30:00Z",
    "timezone": "America/New_York",
    "utc_offset": "-0500"
  },
  "notes": [
    "Illustrative example manifest for AGBS Appendix C worked example. Not a real canonical artifact."
  ],
  "tooling": {
    "generator": "Illustrative Tier 2 canonizer",
    "mint_authority_provider": "latched MTE from OS clock + IANA zone lookup"
  }
}
```

Both files are now a conformant canonical pair. The pair would be rejected as non-canonical if the raw hash check of §[4480.1](#agbs-4480-1) failed on consumption; the raw hash is the sole acceptance gate.

---

<a id="agbs-90000-c-3"></a>

### C.3 — SCP / FSDC / TTP Code Modification Walkthrough (Non-Normative)

<a id="agbs-90000-c-3-1"></a>

#### C.3.1 — Scenario

An operator asks the AI to add a per-item trace log to the validation step inside the `add_items` method of an existing `DataProcessor` class. The source file is an SCP-scaffolded Python module modeled on the canonical example in §[6410.10.1](#agbs-6410-10-1).

The walkthrough shows: SCP tier scoping of the change, FSDC qualification and variant selection for the target method, TTP addressing with required evidence per §[6410.5.1](#agbs-6410-5-1), the applied edit, and post-change SCP integrity confirmation per §[6550](#agbs-6550).

<a id="agbs-90000-c-3-2"></a>

#### C.3.2 — Source Before Modification

The relevant excerpt of the file prior to the change:

```python
# [10000] Beacon intent: Core logic
# [100] Subsystem intent: manage positive integers
class DataProcessor:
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
```

<a id="agbs-90000-c-3-3"></a>

#### C.3.3 — FSDC Qualification (§6410.14, §6410.14.2)

The `add_items` method is callable from outside its defining class and performs state mutation on `self.items`. Under §[6410.14](#agbs-6410-14) qualifying criteria, it qualifies for FSDC.

Variant selection per §[6410.14.2](#agbs-6410-14-2): the method does not perform persistent I/O, is not orchestrator-driven, has no non-trivial error semantics, and carries no durable inline context. State mutation of `self.items` is the substantive behavior, but it is a straightforward append under a positive-integer filter rather than a "state-mutation-as-contract" case. The default scope declaration (simple) variant applies.

<a id="agbs-90000-c-3-4"></a>

#### C.3.4 — TTP Address and Evidence (§6410.5.1, §6510)

The target of the proposed change is the `[003]` validate-and-append local block inside method `[020]` inside subsystem `[100]` inside beacon `[10000]` of the file. The §[6510](#agbs-6510) canonical address is:

```
data_processor.py/[10000]/[100]/[020]/[002]/[003]
```

Per §[6410.5.1](#agbs-6410-5-1) TTP Evidence Requirement, the AI quotes the exact header lines of the target block from the authoritative input to confirm correct selection:

```python
# [003] validate and append
if v > 0:
    self.items.append(v)
# [-----END [003]-----]
```

The quoted block is the deepest necessary scope per §[6530](#agbs-6530); narrower addressing is not available since `[003]` has no SCP children.

<a id="agbs-90000-c-3-5"></a>

#### C.3.5 — Proposed Modification

Add a per-item trace log inside the existing `[003]` block without altering its boundaries. The proposal introduces no new SCP block (a bare one-line log does not warrant its own tier per §[6410.6](#agbs-6410-6)). The FSDC scope declaration (simple) block is added to method `[020]` at the same time, since it was absent from the pre-change source and the method qualifies.

Applied edit (replace `[020]` method body through its closure):

```python
    # [020] Method intent: add valid integers
    # [SCOPE] filters values, appends positives to self.items, emits a trace log per item
    # [OUT-OF-SCOPE] persistent I/O, retry logic, external notifications
    def add_items(self, values: list[int]) -> None:
        # [001] fail safe for missing input
        if values is None:
            return
        # [-----END [001]-----]
        # [002] iterate values
        for v in values:
            # [003] validate and append
            logger.debug("add_items: candidate=%r", v)
            if v > 0:
                self.items.append(v)
            # [-----END [003]-----]
        # [-----END [002]-----]
    # [-----END [020]-----]
```

The FSDC block is placed immediately inside the `[020]` open marker before any implementation code per §[6410.14](#agbs-6410-14) placement rule. Both `[SCOPE]` and `[OUT-OF-SCOPE]` lines satisfy the §[6410.14.3](#agbs-6410-14-3) anti-slop test: the scope line states filter plus append plus trace, none of which is evident from the signature; the out-of-scope line declares three categories a future editor might otherwise assume into existence.

<a id="agbs-90000-c-3-6"></a>

#### C.3.6 — Post-Change SCP Integrity (§6550)

Validation per §[6550](#agbs-6550):

- Every opening marker that requires closure has its matching END marker with identical identifier: `[001]`, `[002]`, `[003]`, `[020]`, `[100]`, `[10000]` all paired correctly (`[10000]` is a beacon, which per §[6410.7](#agbs-6410-7) does not require closure).
- Closure markers remain in the correct lexical scope.
- The target region reflects the intended change only; `[001]` and `[002]` are untouched, no sibling blocks are affected, no identifiers are renumbered.
- ASCII-only character discipline per §[6410.13](#agbs-6410-13) is preserved.
- Python `#` comment carrier is used consistently per §[6410.11](#agbs-6410-11) and §[6410.12](#agbs-6410-12); no cross-language carrier contamination.

SCP integrity PASSES. The change is minimal-scope per §[1340](#agbs-1340) and does not expand into sibling blocks or methods.

---

<a id="agbs-90000-c-4"></a>

### C.4 — ATP Attestation Walkthrough (Non-Normative)

<a id="agbs-90000-c-4-1"></a>

#### C.4.1 — Scenario

A hypothetical open-source project named "Canonex" publishes a reference canonization CLI that implements AGBS §[4408.1](#agbs-4408-1), §[4410.2](#agbs-4410-2), §[4410.3](#agbs-4410-3), and §[4480](#agbs-4480). The Canonex maintainers wish to declare Partial conformance to those sections against AGBS v0.6.0 as a persistent, verifiable statement. They mint an Attestation Piton (ATP) per §[8810](#agbs-8810).

This walkthrough shows the resulting ATP artifact, the Partial-attestation scope statement, the signature block, and the §[8850](#agbs-8850) verification procedure applied to it.

<a id="agbs-90000-c-4-2"></a>

#### C.4.2 — ATP Artifact

The ATP artifact `canonex-v2.3.0-attestation__2027-02-10_140000-0500.md` is minted per the §[8880](#agbs-8880) template, with the attestation block below the title block populated per §[8820](#agbs-8820):

```yaml
# Canonex v2.3.0 Attestation
[----- TITLEBLOCK-START -----]
protocol_name: AI Governance & Behavior Standards
protocol_acronym: AGBS
protocol_version: v0.6.0
artifact_classification: AGBS Attestation Piton (ATP)
canonical_timestamp_local: 2027-02-10 14:00:00 GMT-0500
canonical_timestamp_utc: 2027-02-10T19:00:00Z
timezone: America/New_York
utc_offset: -0500
manifest_pointer: canonex-v2.3.0-attestation__2027-02-10_140000-0500.md.manifest.json
[----- TITLEBLOCK-END -----]
## Attestation
implementation_id: canonex.cli
implementation_fingerprint: sha256:7f8e9d0c1b2a...
attested_protocol: AI Governance & Behavior Standards (AGBS)
attested_protocol_version: v0.6.0
attested_protocol_fingerprint: sha256:883d66e86b4adadfa9b2b47b33bf4b54bcc71933de38d25b8090cf07a3545f60
attestation_scope: Partial. Sections: §4408.1 (Canonization Finalization and Verification Ordering), §4409 (Timestamp Alignment Verification), §4410 (Canonical Artifact Emission), §4410.2 (Canonization Manifest Schema), §4410.3 (TITLEBLOCK-SCHEMA v1.0), §4480.1 (Raw Hash Supremacy), §4480.4 (Preflight Verification Gate), §4480.4.1 (Preflight Retry and Self-Recovery), §4480.9 (Output Verification).
attestation_mode: Self-Attested
attesting_party: Canonex Maintainers (canonex-maint@example.org)
## Signature
attestation_signature_alg: ed25519
attestation_signature: sig:9a8b7c6d5e4f...
attesting_party_public_key: pub:0123456789ab...
```

The ATP conforms to §[4410.3](#agbs-4410-3) TITLEBLOCK-SCHEMA v1.0 (verified against the same five criteria of §[4410.3.7](#agbs-4410-3-7) listed in §C.2.5 above). The attestation block below the title block uses human-readable `key: value` lines; this is illustrative, and consuming tooling MAY also encode the attestation block as structured data in the paired manifest or elsewhere, so long as the §[8820](#agbs-8820) field set is present.

<a id="agbs-90000-c-4-3"></a>

#### C.4.3 — Partial-Attestation Scope (§8830)

The `attestation_scope` value declares Partial conformance against an explicit list of nine section identifiers. Per §[8830](#agbs-8830), sections outside this list (for example §[4106](#agbs-4106) canonization authority, §[6000](#agbs-6000) software collaboration protocols, §[8800](#agbs-8800) attestation infrastructure itself) are not attested by this ATP. A consumer MUST NOT infer attestation of §[4106](#agbs-4106) from the presence of §[4408.1](#agbs-4408-1) in the list, even though §4408.1 depends on the Tier 2 or Tier 3 execution environment that §4106 governs. Partial means partial.

Canonex could issue a separate ATP later extending the scope, or a replacement ATP narrowing it; either case falls under §[8860](#agbs-8860) lifecycle.

<a id="agbs-90000-c-4-4"></a>

#### C.4.4 — Signature and Provenance (§8840)

The signature block uses Ed25519 per §[8840](#agbs-8840) and §[4375](#agbs-4375) algorithm-agile fingerprinting (the `ed25519` identifier prefix is part of the canonical signature representation). The signature is computed over the canonical LF-normalized UTF-8 bytes of the ATP artifact excluding its paired manifest.

Signatures under §8840 are advisory unless a consuming tool or governance policy enforces verification. A consumer that chooses to verify signatures will treat a signature failure as fail-closed per §[8850](#agbs-8850) step 3.

<a id="agbs-90000-c-4-5"></a>

#### C.4.5 — Verification Procedure Walkthrough (§8850)

A downstream verifier (for example, an organization adopting Canonex as its canonization tool) performs the §[8850](#agbs-8850) three-step procedure:

**Step 1, ATP canonical integrity (§4480):** The verifier computes the SHA-256 of the ATP's canonical bytes and compares against the paired manifest's `sha256` field. On match, §[4480.1](#agbs-4480-1) raw hash supremacy is satisfied and the ATP is byte-authentic.

**Step 2, Attested protocol fingerprint:** The verifier independently obtains AGBS v0.6.0 canonical bytes (for instance, by downloading the published canonical artifact and verifying it against its own paired manifest), computes the SHA-256, and compares against the ATP's `attested_protocol_fingerprint` field. In this walkthrough the value `sha256:883d66e86b4adadfa9b2b47b33bf4b54bcc71933de38d25b8090cf07a3545f60` is the real SHA-256 of the AGBS v0.6.0 canonical minted 2026-11-26 15:48:14 GMT-0800; a verifier with that artifact in hand confirms the match. If the verifier cannot obtain the attested canonical artifact at all, §[8850](#agbs-8850) requires treating the attestation as unverifiable rather than valid.

**Step 3, Signature verification:** The verifier uses `attesting_party_public_key` with the `ed25519` algorithm to verify `attestation_signature` over the ATP's canonical bytes excluding its manifest. Signature step is optional per §[8840](#agbs-8840); this verifier chooses to enforce it, so a signature failure would fail-closed the attestation.

All three steps PASS for this walkthrough. The Canonex ATP is valid for the declared Partial scope.

<a id="agbs-90000-c-4-6"></a>

#### C.4.6 — Lifecycle Considerations (§8860)

Three staleness scenarios from §[8860](#agbs-8860) that would invalidate this ATP:

1. **Attested canonical superseded:** When a successor AGBS canonical lands (whether a new version or a new mint of the same version), the Canonex ATP against the prior AGBS canonical becomes stale. Canonex would need to re-attest against the new canonical, confirming no changes in the attested sections broke the implementation. Verifiers consult the AGBS supersedes chain per §[8860](#agbs-8860) to determine whether a newer attestation exists.

2. **Implementation changes:** Canonex v2.3.0 publishes with `implementation_fingerprint = sha256:7f8e9d0c1b2a...`. When Canonex ships v2.4.0 with modified bytes, the fingerprint no longer matches; the v2.3.0 ATP is stale for v2.4.0 even against the same AGBS canonical. Canonex would mint a new ATP for v2.4.0.

3. **Scope narrowing:** If Canonex later discovers an edge case in its §[4480.9](#agbs-4480-9) output-verification code path and withdraws attestation of that section, a new ATP from the same attesting party narrowing the scope list supersedes the prior ATP per §[8860](#agbs-8860).

Explicit revocation would take the form of a revocation ATP from Canonex Maintainers superseding the prior ATP per the §[8620](#agbs-8620) Compliance Invalidation semantics referenced by §[8860](#agbs-8860).

---

<a id="agbs-90000-d"></a>

## 90000.D — Appendix D — References & Bibliography (Non-Normative)

Appendix D collects the external frameworks, standards, and reports cited throughout AGBS into a single bibliographic list. Inline mentions in §[1200](#agbs-1200), Appendix [B.7](#agbs-90000-b-7), §[11200.5](#agbs-11200-5) through §[11200.7](#agbs-11200-7), §[11300.15](#agbs-11300-15), §[11400](#agbs-11400), and §[12000](#agbs-12000) remain the operative narrative citations in their sections; this appendix provides the formal bibliographic form for reviewer convenience and for Zenodo / arXiv publication paths where a consolidated reference list is expected.

This appendix is non-normative. The normative force of any external framework derives from that framework itself, not from its appearance here; AGBS defers to the external frameworks per §[1200](#agbs-1200) rather than reproducing their requirements.

External documents have their own revision cadences. Edition identifiers and URLs below reflect the editions and locations current at the mint timestamp of this canonical. Later editions supersede earlier ones from the perspective of each external framework; the cadence note in §[3.9 of the release plan companion track] (not reproduced inside AGBS itself) governs when this appendix SHOULD refresh.

---

<a id="agbs-90000-d-1"></a>

### D.1 — AI Governance and Risk Management Frameworks

- **ISO/IEC 42001:2023** — *Information technology — Artificial intelligence — Management system.* International Organization for Standardization / International Electrotechnical Commission, December 2023. https://www.iso.org/standard/81230.html . Cited in §[1200](#agbs-1200), Appendix [B.7](#agbs-90000-b-7), and §[11400](#agbs-11400) as the deferral target for organizational AI management system concerns.

- **NIST AI Risk Management Framework (AI RMF 1.0)** — *Artificial Intelligence Risk Management Framework (AI RMF 1.0).* National Institute of Standards and Technology, NIST AI 100-1, January 2023. https://doi.org/10.6028/NIST.AI.100-1 . Cited in §[1200](#agbs-1200), Appendix [B.7](#agbs-90000-b-7), and §[11400](#agbs-11400) as the deferral target for voluntary AI risk-management process concerns across the full AI system lifecycle.

- **EU AI Act** — *Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act).* European Parliament and Council, July 2024. Official Journal of the European Union, L series, 12 July 2024. https://eur-lex.europa.eu/eli/reg/2024/1689/oj . Cited in §[1200](#agbs-1200), Appendix [B.7](#agbs-90000-b-7), and §[11400](#agbs-11400) as the deferral target for legally enforceable risk-tiered AI regulation applicable to EU-market deployments.

---

<a id="agbs-90000-d-2"></a>

### D.2 — AI Security and Adversarial-ML Frameworks

- **NIST AI 100-2e2025** — *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations (2025 edition).* National Institute of Standards and Technology, March 2025. https://doi.org/10.6028/NIST.AI.100-2e2025 . Cited in §[11200.1](#agbs-11200-1) and §[11400](#agbs-11400) as the deferral target for model-level adversarial attacks (training-data poisoning, model inversion, membership inference, adversarial examples at inference, evasion attacks, model theft). A successor edition is in initial public draft as NIST SP 2400-102e2026 (focused on Agentic SI systems); this bibliography entry will refresh to the successor once it is finalized.

- **MITRE ATLAS** — *Adversarial Threat Landscape for Artificial-Intelligence Systems.* The MITRE Corporation, version current at mint timestamp. https://atlas.mitre.org/ . Cited in §[11200.1](#agbs-11200-1) and §[11400](#agbs-11400) as the companion deferral target to NIST AI 100-2e2025 for attack-pattern enumeration against AI systems.

- **OWASP Top 10 for LLM Applications 2026** — *OWASP Top 10 for Large Language Model Applications (2026 edition).* Open Worldwide Application Security Project (OWASP), 2026. https://genai.owasp.org/llm-top-10/ . Cited in §[11200.6](#agbs-11200-6) (entry LLM04 Supply Chain) and §[11400](#agbs-11400) as the deferral target for LLM-application-layer security concerns outside the AGBS session-and-artifact scope.

- **OWASP Top 10 for Agentic Applications 2026** — *OWASP Top 10 for Agentic Applications (2026 edition), including the ASI (Agentic Security Items) list.* Open Worldwide Application Security Project (OWASP), 2026. https://genai.owasp.org/top-10-for-agentic-applications-2026/ . Cited in §[11200.5](#agbs-11200-5) (entry ASI06 Memory and Context Poisoning), §[11200.6](#agbs-11200-6) (entry ASI04 Agentic Supply Chain Vulnerabilities), §[11400](#agbs-11400) (tool-call and action-execution governance deferral, listing ASI01 Agent Goal Hijack, ASI02 Tool Misuse and Exploitation, ASI03 Identity and Privilege Abuse, ASI05 Unexpected Code Execution).

---

<a id="agbs-90000-d-3"></a>

### D.3 — Operational AI Threat Reports

- **Check Point Research AI Security Report 2026** — *AI Security Report 2026.* Check Point Research, 2026. https://research.checkpoint.com/ . Cited in §[11200.7](#agbs-11200-7) for the empirical observation that indirect prompt-injection detections grew approximately fivefold between March and May 2026, approaching one percent of all observed prompts.

---

<a id="agbs-90000-d-4"></a>

### D.4 — IETF and IANA References

- **RFC 6838** — *Media Type Specifications and Registration Procedures.* Internet Engineering Task Force, January 2013. https://www.rfc-editor.org/rfc/rfc6838 . Cited in §[12000](#agbs-12000) and §[12200](#agbs-12200) as the governing process for the forward `.artc` media-type registration intent.

- **RFC 8126** — *Guidelines for Writing an IANA Considerations Section in RFCs.* Internet Engineering Task Force, June 2017. https://www.rfc-editor.org/rfc/rfc8126 . Informative reference for the structure of §[12000](#agbs-12000); AGBS is not an IETF document and does not follow RFC 8126 normatively, but §12000 is shaped to be legible to reviewers familiar with the IETF convention.

---

<a id="agbs-90000-d-5"></a>

### D.5 — Cadence and Supersession

External document editions cited above reflect the mint timestamp of this canonical. When any cited framework publishes a successor edition, the citation here SHOULD be updated in a subsequent AGBS mint. Citation cadence is informational rather than normative: an outdated bibliography entry does not invalidate the AGBS canonical that carries it, since the originating section's cross-reference remains interpretable by a reader checking the external framework directly.

Where an external framework is withdrawn, deprecated, or superseded by a differently-numbered successor (for example, a future NIST AI RMF 2.0), AGBS SHOULD note the supersession at the bibliography entry rather than silently rewriting the citation, so that downstream readers can trace which edition the AGBS text at a given mint actually relied on.

---

<a id="agbs-90000-4"></a>

## 90000.4 — Future Appendix Expansion

Future appendices MAY include:

- Reference workflow templates
- Protocol application examples
- Validation and audit references
- Tooling reference guidance
- Implementation guidance for AIs

Such additions MUST preserve compatibility with frozen sections.

---

<a id="agbs-90000-5"></a>

## 90000.5 — Section Stability Rule

Section 90000:

- Supports protocol interpretation
- Must not redefine protocol behavior
- Must remain reconstructable
- Must maintain numbering stability

Changes to appendices SHOULD expand rather than rewrite definitions whenever possible.

---

END OF SECTION 90000
