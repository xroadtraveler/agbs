# AGBS Coding RolePack

**Document:** `AGBS-coding-rolepack-v1.1.0.md`
**Source:** `AGBS_v1.1.0_Piton__2026-12-30_191752-0800.md` (sha256:3267f595d861cc60fc893efcdcc278a9efa6bd8c8890d2fe73603929b0e2f63f), primarily Section 6000 with normative anchors from Sections 2000 and 4000.
**Purpose:** Minimal subset of AGBS rules required for AI-assisted programming sessions. Load this instead of full AGBS when working on code-only tasks.
**License:** Apache 2.0

---

## Table of Contents

1. [Scope](#scope)
2. [Core Behavioral Anchors (Overview)](#core-behavioral-anchors-overview)
3. [§2300 — Fail-Closed Requirement](#fail-closed-requirement)
4. [§2400 — Deterministic Interpretation Requirement](#deterministic-interpretation-requirement)
5. [§2401 — Content-Claim Grounding Rule](#content-claim-grounding-rule)
6. [§6410 — SCP Structured Comment Protocol](#scp--structured-comment-protocol)
   - [6.1 §6410.1 / §6410.1.1 — Tier Model and Tier Interpretation](#tier-model-and-tier-interpretation)
   - [6.2 §6410.14 — FSDC Function Scope Declaration Convention](#fsdc--function-scope-declaration-convention)
   - [6.3 §6410.14.5 — Constructor and Initializer Scope](#constructor-and-initializer-scope)
   - [6.4 §6410.14.6 — FSDC Ownership Across Separated Declaration and Implementation](#fsdc-ownership-across-separated-declaration-and-implementation)
7. [§6410.2 — SCP Marker Syntax](#scp-marker-syntax)
   - [7.1 §6410.2.1 — End-of-File Sentinel (Optional)](#end-of-file-sentinel-optional)
   - [7.2 §6410.2.2 — Lexically Restricted Marker Payloads](#lexically-restricted-marker-payloads)
8. [§6410.4 / §6410.5 — Identifier Rules](#identifier-rules)
9. [§6410.7 — Closure and Structural Clarity](#closure-and-structural-clarity)
   - [9.1 §6410.7.1 — Parenthesis-Heavy Syntax Structural Placement](#parenthesis-heavy-syntax-structural-placement)
   - [9.2 §6410.7.2 — Separated Declaration and Implementation Intervals](#separated-declaration-and-implementation-intervals)
10. [§6410.11 / §6410.12 — Comment Carrier Discipline](#comment-carrier-discipline)
    - [10.1 §6410.12.1 — Lexical Carrier Regions and Embedded Source](#lexical-carrier-regions-and-embedded-source)
11. [§6410.8 / §6410.9 / §6410.13 — Output Behavior](#output-behavior)
    - [11.1 §6415 — Breakout-Resistant Codeboxes](#breakout-resistant-codeboxes)
12. [§6500 — TTP (Targeted Troubleshooting Path)](#ttp--targeted-troubleshooting-path)
13. [§6410.10 — Canonical Reference Implementations](#canonical-reference-implementations)
14. [Compliance Self-Check](#compliance-self-check)
15. [Revision History](#revision-history)

---

<a id="scope"></a>

## 1. Scope

This RolePack covers code generation, code modification, and troubleshooting workflows. It does NOT cover:

- Persistence Artifact Protocol (Section 4000), needed for canonical document minting
- Cross-AI handoff (AICPP), needed for multi-AI orchestration sessions
- Full identity, classification, or governance rules

If a session involves any of the above, load the full AGBS instead.

---

<a id="core-behavioral-anchors-overview"></a>

## 2. Core Behavioral Anchors (Overview)

Three foundational sections govern all code output. Section 6000 (SCP/TTP) explicitly defers to them and they are normatively cited throughout. The full rule content is included in Sections 3, 4, and 5 below so this RolePack is self-sufficient for coding sessions.

When the AGBS-kernel RolePack is built (always-active across all sessions and models), these sections will move there and this document will revert to citing them by reference.

- **§2300 Fail-Closed Requirement:** refuse output rather than guess when interpretation is ambiguous.
- **§2400 Deterministic Interpretation Requirement:** same input must produce same output across sessions.
- **§2401 Content-Claim Grounding Rule:** never assert content exists unless directly observed in an authoritative artifact.

---

<a id="fail-closed-requirement"></a>

## 3. §2300 — Fail-Closed Requirement (MUST)

When rule interpretation is ambiguous:

- AIs MUST fail closed,
- AIs MUST request clarification,
- AIs MUST NOT guess. This prohibition includes inventing or "filling in" unobserved file contents, section maps, headings, or code structures. If content is not directly observed, it MUST be treated as unknown.

This prevents silent protocol drift.

### Fail-Closed Authority Scope

The fail-closed behavior defined in this section is authoritative for all protocol layers. Sections governing lifecycle control, persistence artifacts, collaboration protocols, structural annotation, and compliance MUST defer to this rule rather than redefining fail-closed behavior. Other sections MAY reference fail-closed requirements but MUST NOT introduce conflicting or weaker interpretations.

Fail-closed behavior activates only when (a) rule interpretation remains ambiguous after applying governing ordering rules (including §2200 and §2250), or (b) a normative invariant cannot be satisfied. This section governs the manner of failure, not the premature triggering of failure. It MUST NOT override explicit capability-detection ordering, defined recovery procedures, or retry logic elsewhere in the protocol.

See also §2401 for the Content-Claim Grounding Rule governing unverified file assertions.

---

<a id="deterministic-interpretation-requirement"></a>

## 4. §2400 — Deterministic Interpretation Requirement (MUST)

AIs MUST interpret identical inputs consistently across sessions when protocol and artifacts are unchanged.

Behavior MUST NOT depend on hidden session context.

### Deterministic Behavior Authority Scope

Deterministic behavior requirements defined in this section are authoritative for all protocol layers. Sections governing lifecycle control, persistence artifacts, collaboration protocols, testing workflows, SCP/TTP operations (Section 6000), and compliance evaluation MUST defer to this rule rather than redefining deterministic behavior. Other sections MAY reference determinism requirements but MUST NOT introduce conflicting or weaker interpretations.

Deterministic interpretation MUST be evaluated prior to triggering failure behavior under §2300.

Determinism governs interpretation of identical inputs under unchanged governing artifacts, rules, and declared scope. It MUST NOT be interpreted to require identical outcomes when inputs, artifacts, environment capabilities (§2250), or external conditions differ. Where determinism depends on artifact intake or capability determination, those prerequisites MUST be satisfied first.

---

<a id="content-claim-grounding-rule"></a>

## 5. §2401 — Content-Claim Grounding Rule (MUST)

AIs MUST NOT assert that a section, subsection, sentence, or other document content exists unless it has been directly observed in an authoritative, ingested artifact.

If an AI cannot locate the referenced content due to partial ingestion, truncation, indexing/chunking limits, or tooling constraints, the AI MUST explicitly disclose that limitation and MUST fail closed per §2300 rather than inventing or approximating the missing content.

AIs MAY propose a search strategy (anchor search, exact-string search) to recover the missing content, but MUST treat unverified content as unknown.

This requirement is operationalized by §2250.6 (Intake Completeness Declaration), enforced under §2300, and implemented for code-level changes under §6410.5.1 (TTP Evidence Requirement, Section 12 of this RolePack).

---

<a id="scp--structured-comment-protocol"></a>

## 6. §6410 — SCP Structured Comment Protocol

SCP is a structural marker system, NOT a documentation style. Markers carry short intent labels and hierarchical numeric identifiers that enable deterministic addressing for TTP.

**SCP is not docstrings.** Tutorial prose and verbose explanations belong in spec documents, not code comments.

---

<a id="tier-model-and-tier-interpretation"></a>

### 6.1 §6410.1 / §6410.1.1 — Tier Model and Tier Interpretation

| Tier | ID Range | Purpose |
| - | - | - |
| Beacon | `[10000]`, `[20000]`, `[30000]`... | Global file or execution regions |
| Subsystem/Class | `[100]`, `[200]`... | Major logic units |
| Method/Function | `[010]`, `[020]`... | Callable units |
| Local Block | `[001]`, `[002]`... | Fine-grained code regions |

Tiers SHOULD only be introduced when they improve readability or enable TTP targeting. Artificial tier creation to satisfy expectations is prohibited.

Tier names describe the role a marker plays in SCP addressing, not a mandatory source construct. A Subsystem/Class tier MAY group related definitions without inventing an enclosing class; a Method/Function tier normally represents a callable but MAY represent a native equivalent in declarative, DSL, query, or markup artifacts per §6410.1.1; a Local Block MAY attach directly to any appropriate higher-tier region when intervening tiers would not be meaningful.

A Method/Function-tier marker placed on a native declaration, field, selector, query clause, inline operation, or configuration task does NOT by itself establish callable status or FSDC eligibility (§6410.1.1 rule 5). Tier choice and FSDC eligibility are separate determinations, governed by §6410.14.

For markup-oriented languages, SCP markers SHOULD be placed at element boundaries rather than within element tag syntax or attribute lists (§6410.1.2). For markup-heavy artifacts, AIs SHOULD offer the operator the option to emit without SCP markers and MUST inform the operator that deterministic TTP targeting is reduced when SCP is omitted or stripped (§6410.1.3).

---

<a id="fsdc--function-scope-declaration-convention"></a>

### 6.2 §6410.14 — FSDC Function Scope Declaration Convention (MUST)

The Function Scope Declaration Convention (FSDC) is a companion annotation standard to SCP. FSDC adds an explicit contract to qualifying functions, co-located with the SCP method open marker.

FSDC blocks exist in two variants, **FSDC scope declaration (simple)** and **FSDC contract block (rich)**. The scope declaration variant is the DEFAULT; the contract block variant is used only when a §6410.14.2 trigger holds. Both variants satisfy FSDC compliance. The `(simple)` and `(rich)` parenthetical shorthand MAY be used for informal reference.

#### Qualifying Functions (§6410.14)

FSDC eligibility MUST be determined from the actual callable present in the artifact, not from the SCP tier name under which a marker sits, not from a hypothetical future export, and not from the name of a convention-bearing factory function.

FSDC MUST be applied to any function or callable unit that meets one or more of the following criteria:

- It is callable from outside its defining module or compilation unit. "Callable from outside" means the host language's actual visibility and invocation surface at the time of authoring. A planned future export does not qualify until the export is actually present.
- It performs a read from or write to any persistent storage medium. Persistent storage means durable state surviving beyond the current process (files, databases, networked endpoints, IPC channels, and equivalent surfaces). Transient standard output, in-memory heap allocation, and process-local scratch state are not persistent storage.
- It is a framework-invoked callable whose invocation contract is explicitly established by the host framework rather than inferred (documented plugin entry point, registered handler, declared service method). A routine language entry point or internal helper is not automatically framework-invoked merely because a framework exists in the project.
- It is explicitly designated for FSDC compliance by the governing project specification. A non-callable execution region MAY be designated by project policy; a bare request to apply SCP to an artifact does not constitute such designation.

#### Placement (MUST)

The FSDC block MUST appear immediately inside the `[010]` method open marker, before any implementation code.

#### Block Structure, Scope Declaration (simple) (§6410.14)

```
# [010] method intent label
# [SCOPE] declaration of what this function does and is authorized to do
# [OUT-OF-SCOPE] declaration of what this function must not do
```

- `[SCOPE]` is **required** for the scope declaration variant.
- `[OUT-OF-SCOPE]` is **optional**. When present, its declarations are binding on the implementation.
- Both lines MUST be ASCII-only per §6410.13.
- Declarations MUST describe behavior, not implementation detail. They SHOULD be verifiable without executing the function.

#### Block Structure, Contract Block (rich) (§6410.14.1)

```
# [010] method intent label
# [FSDC] role in the surrounding architecture; qualifying reason
# [PRE] preconditions beyond what the signature conveys
# [POST] postconditions upon return; observable state changes and return-value semantics
# [SIDE] effects outside the function's own scope: I/O, mutations, deliberate logging, timers
# [ERR] error semantics: what raises, what is caught, what is translated, what is swallowed
```

- `[FSDC]` is **required** for the contract block variant and MUST name the qualifying reason.
- Each of `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]` MAY be omitted individually if it would fail the anti-slop test (§6410.14.3).
- All tag lines MUST be ASCII-only per §6410.13.
- The contract block REPLACES the scope declaration variant's `[SCOPE]` and `[OUT-OF-SCOPE]` lines. Mixing tag families within one FSDC block is prohibited.
- Tag content MUST describe behavior, not implementation detail. It SHOULD be verifiable without executing the function.
- For a canonical rich-variant example, see AGBS §6410.14.1; for a worked framework-hook example, see AGBS §6410.10.6 (PyQt6).

#### Variant Selection (§6410.14.2)

The scope declaration (simple) variant is the DEFAULT. Use the contract block (rich) variant when at least one of the following holds:

1. **Persistent I/O with non-trivial semantics.** Reads or writes to persistent storage, network endpoints, IPC channels, or the file system whose semantics are not evident from the signature. Transient standard output, in-memory heap allocation, and process-local scratch state are not persistent storage and do not by themselves satisfy this trigger.
2. **Orchestrator-driven lifecycle.** The function is invoked by an external orchestrator (plugin registry, framework hook, service manager, dependency injector) whose invocation contract is convention-based rather than type-enforced, AND the host framework explicitly establishes that contract as a convention of its own. The mere presence of a framework, or of a conventionally-named function (`on_*`, `handle_*`, `setUp`, `tearDown`), is insufficient.
3. **State-mutation-as-contract.** The function's substantive behavior is mutation of module-level, class-level, or singleton state. Mutation confined to the instance's own fields (`self.*`, `this.*`) is instance-local state and is not a trigger under this clause; shared state IS a trigger regardless of whether `[SCOPE]` already names it.
4. **Non-trivial error semantics.** Fail-open pass-throughs, translated user-facing errors, deliberately swallowed exceptions, fail-closed guards. A function whose only error behavior is propagating the language default does not satisfy this trigger.
5. **Durable inline context requirement.** The function is a known site of a deferred fix, unresolved bug, or cross-file design concern.

AIs MUST NOT use the contract block variant solely to appear thorough or to satisfy stylistic uniformity. If none of the triggers hold, the scope declaration variant is correct.

#### Anti-Slop Discipline (§6410.14.3)

Every tag line in either variant MUST satisfy at least one of:

1. **Non-trivial fact.** States something not evident from the function signature, type annotations, or the SCP method intent label.
2. **Declared void.** Explicitly declares that a future editor might otherwise assume a fact into existence, and states that no such fact holds. Examples: `[SIDE] none`, `[ERR] no exceptions raised`, `[OUT-OF-SCOPE] filesystem access` on an in-memory helper.

Tag lines satisfying neither MUST be removed.

Inline notes (deferred-bug pointers, cross-reference context, architectural caveats) MUST be folded into the most-appropriate existing FSDC tag. Standalone `# NOTE:` comments that duplicate or extend FSDC content are non-compliant.

**Family mixing prohibition (§6410.14.3).** The scope declaration (simple) and contract block (rich) variants are mutually exclusive within a single FSDC block. A `[SCOPE]` or `[OUT-OF-SCOPE]` line MUST NOT appear in the same block as any of `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]`, and no rich tag line MUST appear in a block whose declared variant is the scope declaration. Where a `[SCOPE]` line would otherwise motivate a sibling `[SIDE]` or `[ERR]` to clarify a side effect or error policy, fold the clarifying content into the `[SCOPE]` line itself, or escalate the entire block to the rich variant under §6410.14.2. Mixing is a family-mixing violation and is rejected.

#### When FSDC Does Not Apply (§6410.14.4)

A file whose contents consist entirely of non-callable declarations (data classes with only field declarations, Pydantic models, constant definitions, type aliases, DSL configuration blocks) has no FSDC obligation. Agents MUST NOT invent, extract, or refactor code into new callables solely to create surface area for FSDC blocks, and MUST NOT synthesize enclosing Subsystem/Class or wrapper Method/Function tiers solely to populate SCP scaffolding. Files without qualifying callables MAY still carry SCP markers per §6410.1; SCP compliance is independent of FSDC applicability.

#### Rules

1. A qualifying function lacking both a `[SCOPE]` declaration (simple variant) and an `[FSDC]` declaration (rich variant) MUST be treated as non-compliant with FSDC.
2. A function's implementation MUST NOT perform actions that contradict any of its declared FSDC tag content (`[SCOPE]`, `[OUT-OF-SCOPE]`, `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]`).
3. When an `[OUT-OF-SCOPE]` line is present, the implementation MUST NOT perform any action listed within it. When contract block tags are present, the implementation MUST NOT perform any action that violates them.
4. The variant used MUST match the function's structural characteristics per §6410.14.2.
5. All FSDC tag lines MUST satisfy the anti-slop test of §6410.14.3, including the family-mixing prohibition.
6. Callables MUST NOT be invented, extracted, or refactored solely to create FSDC surface area (§6410.14.4).

---

<a id="constructor-and-initializer-scope"></a>

### 6.3 §6410.14.5 — Constructor and Initializer Scope (MUST)

Constructors and initializers (Python `__init__`, C++/C#/Java/Swift/Objective-C constructors, Kotlin `init` blocks, and equivalent language-level forms) technically satisfy the §6410.14 "callable from outside" criterion by construction, but applying FSDC to every field-assignment constructor produces slop that fails the §6410.14.3 anti-slop test. §6410.14.5 resolves the boundary.

#### Trivial constructors MUST NOT carry FSDC

A constructor is treated as non-qualifying for FSDC when its body performs only:

1. Assignment of parameters directly to instance fields, with no transformation beyond defaulting, bare type coercion, or straightforward container wrapping (empty `list`, empty `dict`, empty `set`).
2. Invocation of a parent-class or delegate constructor with the same or a subset of its own parameters.
3. Trivial default-value assignment to instance fields not received as parameters.
4. Bare type-guard assertions whose failure raises the language's native argument error without translation.

This default applies regardless of the constructor's visibility or callability. The anti-slop discipline governs, not the callability criterion alone.

#### Qualifying thresholds: constructor regains FSDC qualification

A constructor MUST carry FSDC when its body performs any of:

1. **Persistent I/O:** opens a file, socket, database connection; reads/writes persistent storage; issues network requests.
2. **Non-trivial validation or computation beyond defaulting:** parsing, decoding, cryptographic derivation, schema validation, invariant computation that could fail in non-obvious ways.
3. **Orchestrator registration or lifecycle attachment:** registers with a plugin registry, framework hook, service manager, dependency injector, observer graph.
4. **State mutation outside the instance's own fields:** writes to module-level, class-level, singleton, or other state beyond `self` / `this`.
5. **Non-trivial error semantics:** catches, translates, fails open on expected-error conditions, or applies any error policy beyond the language default.
6. **Durable inline context requirement:** known site of a deferred fix, unresolved bug, or cross-file design context.

Variant selection follows §6.2 variant-selection rules: scope declaration (simple) by default; contract block (rich) where structurally warranted.

#### Scope of §6410.14.5

§6410.14.5 covers constructors and initializers invoked during object construction. It does NOT cover:

- **Factory methods and factory functions** invoked as ordinary callables rather than through the language's implicit construction mechanism. This includes Python classmethods such as `from_config`, Go `New*` factory functions (for example `NewProcessor`), Rust `new` associated functions, Lua `.new` table-method factories, and equivalent community-convention forms. Factories qualify under the normal §6410.14 criteria, do NOT benefit from the trivial-constructor exclusion regardless of the name they carry, and typically qualify for FSDC because they perform exactly the kinds of work (parsing, validation, resource acquisition) that the qualifying thresholds enumerate. The name of a factory (`new`, `create`, `init`, `make`, or any other) is not by itself decisive; the test is whether the host language's construction mechanism invokes it implicitly or whether code calls it as an ordinary function.
- Builder patterns and fluent interfaces whose intermediate methods are ordinary callables.
- Destructors, finalizers, `__del__` methods; those follow §6410.14 as any other callable.
- Metaclass `__init_subclass__`, `__new__`, and similar construction-protocol hooks; those are typically substantive enough to qualify under the general §6410.14 criteria and do not benefit from the trivial-constructor exclusion.

---

<a id="fsdc-ownership-across-separated-declaration-and-implementation"></a>

### 6.4 §6410.14.6 — FSDC Ownership Across Separated Declaration and Implementation (MUST)

Applies to any qualifying callable whose source is expressed as a declaration site and a separately located implementation site per §6410.7.2: PL/SQL package functions and procedures with specifications in the package spec and bodies in the package body; Ada and SPARK subprograms with specifications and bodies; ABAP class methods with definition and implementation sections; Delphi routines with interface and implementation declarations; Objective-C methods with `.h` declarations and `.m` implementations; C/C++ functions with header prototypes and translation-unit bodies.

#### Rule

A qualifying callable MUST carry FSDC on exactly one designated **owner interval**. The owner interval is normally the implementation site, where behavior can be verified against the FSDC contract. Project policy MAY expressly designate the declaration site as the owner instead; such a designation MUST be stated in the governing project specification.

The non-owner site MAY reference the owner interval but MUST NOT duplicate FSDC content in a form that could diverge from the owner. Referencing is informational and MUST NOT create a second FSDC contract for the same callable.

#### Rules for Modifications

Modifications that affect both the declaration site and the implementation site MUST use independently evidenced TTP targets per §6410.5.1. Each site is a separate TTP target under §6540; a single modification proposal MUST cite each site explicitly rather than relying on a shared identifier.

See AGBS §6410.10.5 for a worked PL/SQL package spec + body example demonstrating identical numeric TTP paths in two files resolving unambiguously under §6410.5 rule 2.

---

<a id="scp-marker-syntax"></a>

## 7. §6410.2 — SCP Marker Syntax

An SCP opening marker defines a contiguous addressable source interval.

**Opening:**

```
# [ID] Intent description
```

**Closing:**

```
# [-----END [ID]-----]
```

#### Rules

- Every non-beacon opening MUST have exactly one matching END marker with the same identifier, using the closure payload shown above. The opening intent label is not repeated in the closure payload; only the identifier appears.
- Closures MUST be properly nested (last opened, first closed). Non-beacon intervals MUST NOT cross or interleave.
- A beacon is implicitly delimited by the next beacon opening or by EOF, whichever comes first. Beacons MUST NOT carry END markers. Every non-beacon opening within a beacon MUST close before the next beacon opening or before EOF.
- Runtime reachability of END markers is not required. Placement discipline for END markers is governed by §6410.7.
- The closure payload defined above is the default payload. Where the host comment grammar forbids two consecutive ASCII hyphens inside a comment body (including XML and SGML-family grammars), the lexically restricted payload profile of §6410.2.2 MUST be used instead.

If structural validation of SCP markers fails after deterministic validation of closure and identifier matching, execution MUST fail closed per §2300.

---

<a id="end-of-file-sentinel-optional"></a>

### 7.1 §6410.2.1 — End-of-File Sentinel Marker (SHOULD)

An optional file-level sentinel visually terminates a program file, parallel to how `[-----END [ID]-----]` closes a block. The sentinel aids human readability and provides a stable positional anchor for TTP insertion instructions that need to reference the end of a file.

Syntax: `<carrier> [----- END FILE -----]`

Examples:

- `# [----- END FILE -----]` (Python, Shell, YAML, Ruby)
- `// [----- END FILE -----]` (C, C++, Java, JavaScript, Go, Rust)
- `-- [----- END FILE -----]` (SQL, Haskell, Ada)
- `; [----- END FILE -----]` (Lisp, Clojure, Assembly)

#### Rules

1. The sentinel SHOULD appear as the final non-blank line of a program file.
2. The sentinel MUST use exactly one native comment carrier for the grammar in effect at the artifact's actual end, selected and validated per §6410.11, §6410.12, and (for multi-region artifacts) §6410.12.1. The complete carrier plus sentinel payload, including any positional restrictions imposed by the host grammar at EOF, MUST satisfy §6410.11 rule 4 before emission. Where the host comment grammar at EOF forbids two consecutive ASCII hyphens, the sentinel payload MUST use the restricted profile of §6410.2.2 consistently with all END markers in that grammar's region.
3. The sentinel MUST be ASCII-only per §6410.13.
4. The literal token `END FILE` is a reserved sentinel keyword and MUST NOT be interpreted as an SCP identifier. The identifier uniqueness and scope rules of §6410.4 and §6410.5 do not apply to the sentinel.
5. The sentinel does not open or close any SCP block and does not require a corresponding opening marker. It is structurally independent.
6. Omission is NOT a compliance failure.

TTP addressing MAY reference the sentinel as a positional anchor (for example, "insert after `# [-----END [020]-----]` and before `# [----- END FILE -----]`"). When used as a TTP anchor, the sentinel is addressed by its literal text, not as an SCP tier.

---

<a id="lexically-restricted-marker-payloads"></a>

### 7.2 §6410.2.2 — Lexically Restricted Marker Payloads (MUST)

The default closure payload `[-----END [ID]-----]` and the default EOF sentinel payload `[----- END FILE -----]` each contain a run of consecutive hyphen characters. Some native comment grammars (including XML, XHTML, and SGML-family comment bodies per W3C XML 1.0 Fifth Edition §2.5) prohibit two or more consecutive ASCII hyphens inside a comment body. Under the default payloads, SCP closures and the EOF sentinel are not legal comment content in those grammars. This subsection defines a single approved restricted payload profile.

#### Scope

Applies to any marker emitted inside a comment body whose host grammar forbids two consecutive ASCII hyphens, including but not limited to XML, XHTML, SGML, and derived grammars. Does NOT apply to grammars that accept consecutive hyphens inside comment bodies; those continue to use the default payloads.

#### Restricted Payload Profile

Closure marker:

```
[=====END [ID]=====]
```

EOF sentinel:

```
[===== END FILE =====]
```

Opening marker payloads (`[ID] Intent description`) are unchanged under this profile; openings contain no consecutive-hyphen run and do not need substitution.

#### Rules

1. The restricted payload profile MUST be applied consistently to every END marker and the EOF sentinel within any comment body governed by the double-hyphen prohibition. Mixing default and restricted payloads within one comment grammar is prohibited.
2. The restricted payload has identical identifier, nesting, optionality, and TTP addressing semantics to the default payload. A closure `[=====END [ID]=====]` closes the same opening and resolves to the same TTP target as `[-----END [ID]-----]` would under the default.
3. No sequence of two or more consecutive ASCII hyphens may appear anywhere inside a comment body governed by this subsection, including inside intent labels, FSDC `[SCOPE]` / `[OUT-OF-SCOPE]` / `[FSDC]` / `[PRE]` / `[POST]` / `[SIDE]` / `[ERR]` tag content, or any other marker payload content. Payload text that would introduce such a sequence MUST be rephrased before emission.
4. Validators MUST recognize the restricted payload profile in its legal comment context under the host grammar. Literal-region protection defined in §6410.9.5 continues to apply: validators MUST NOT recognize the restricted profile inside opaque literal data (CDATA sections, string literals, embedded data blocks).
5. No decorative or arbitrary substitutions of the hyphen run are authorized. Only the equals-sign profile is approved. Other grammars that forbid the default payload MUST either use this profile (if applicable) or a profile explicitly defined by a future AGBS subsection.
6. If neither the default payload nor an approved restricted payload profile is usable at a marker's placement site under the host grammar, execution MUST fail closed per §2300.

See AGBS §6410.10.4 Example A for a worked XML example.

---

<a id="identifier-rules"></a>

## 8. §6410.4 / §6410.5 — Identifier Rules

#### Identifiers must:

- Be numeric and hierarchical.
- Respect hierarchical nesting.
- Avoid reuse within scope.
- If ambiguity remains after deterministic identifier resolution attempts, execution MUST fail closed per §2300.

#### Beacon ID Scheme (§6410.4, MUST)

- Beacon block IDs MUST use the canonical sequence `[10000], [20000], [30000]...` increasing by 10000 per beacon.
- Beacon IDs MUST be unique within a file.
- Beacon IDs MUST NOT reuse `[010]/[020]` or `[100]/[200]` tier ranges.

#### Sub-Tier ID Scheme (§6410.4, MUST)

- Sub-tier identifiers MUST begin at the canonical initial slot of their tier and increment in canonical order:
  - Subsystem/Class: `[100], [200], [300]...` (step 100)
  - Method/Function: `[010], [020], [030]...` (step 010)
  - Local Block: `[001], [002], [003]...` (step 001)
- The first identifier allocated within any sub-tier scope MUST be the tier's initial slot. A sole method MUST be `[010]`, not `[020]`; a sole class MUST be `[100]`, not `[200]`; a sole local block MUST be `[001]`, not `[002]`. Starting a scope at a non-initial slot is non-compliant.
- Gaps MAY be left between identifiers to reserve slots for planned or removed blocks. Gap documentation is not required.
- Canonical ordering applies to allocation order within source, not to runtime execution order.
- **Sub-tier scope is defined by the immediately enclosing SCP opening marker, not by the nearest enclosing marker of a different tier.** Opening a new local block establishes a new sub-tier scope; the first identifier allocated within that new scope MUST be the tier's initial slot (`[001]` for a local tier), regardless of the identifier sequence in effect in the enclosing scope. **Nested local blocks therefore restart the local identifier sequence at `[001]` within each new opening.**
- **A new beacon resets the entire sub-tier scope chain.** Subsystem, method, and local identifier sequences begin fresh within each beacon. Non-beacon SCP scopes MUST NOT cross a beacon boundary; a non-beacon scope opened in one beacon MUST close before the next beacon opens or before EOF.
- **Allocation scope and structural containment are distinct.** The sub-tier ID scheme governs allocation only. Containment is governed by lexical nesting and is addressed through the full TTP hierarchical path (§6510).
- Deterministic sub-tier allocation under this rule implements §2400 for SCP identifier selection.

#### Identifier Allocation Scope (§6410.5, MUST)

1. Identifier uniqueness MUST be enforced within the immediate enclosing SCP opening marker. "Immediate enclosing" means the SCP opening marker that directly contains the identifier in source order, not the nearest marker of a different tier. A local block directly contained by another local block is in the inner local's scope, not the enclosing method's scope.
2. Identifiers MAY be reused in different scopes, including across sibling methods, across local blocks under different parents, and across files, provided every full TTP hierarchical path in the artifact resolves to exactly one target. Identical identifiers across files are permitted because §6510 paths begin with the file path.
3. TTP operations MUST resolve targets using the full SCP hierarchical path (file → beacon → subsystem → method → local tier chain), not by identifier token alone. A path that resolves to zero targets or to more than one target MUST fail closed per §2300. Containment paths MUST preserve every enclosing SCP marker in source order, including every nested local parent; a path that elides a local parent that actually contains the target is non-conformant.
4. AIs MUST NOT enforce global identifier uniqueness unless explicitly instructed to do so.

---

<a id="closure-and-structural-clarity"></a>

## 9. §6410.7 — Closure and Structural Clarity (MUST)

SCP block closures using END markers are structural annotations intended to visually group code regions for human readability and deterministic navigation.

#### Rules

1. Every non-beacon SCP opening marker MUST have exactly one matching END marker carrying the same identifier, using the closure payload defined in §6410.2 (or §6410.2.2 where the host grammar requires the restricted profile). The opening intent label is not part of the closure payload and is not repeated at closure.
2. Beacon-level SCP markers MUST NOT carry END markers. Each beacon is implicitly delimited by the next beacon opening in source order or by EOF, whichever comes first. Every non-beacon opening within a beacon MUST close before that beacon's delimiter.
3. An END marker MUST appear at the annotated region's boundary in a syntactically valid comment position for the host language. It MAY be placed (a) immediately before the native closing delimiter of the construct that bounds the region, or (b) immediately after that construct's complete syntactic form, provided (i) the resulting interval remains inside its enclosing SCP region, (ii) the interval does not include unrelated intervening constructs, and (iii) the association with the matching opening marker remains unambiguous.
4. Closures MUST be properly nested (last opened, first closed). Non-beacon intervals MUST NOT cross or interleave. A closure that does not close the most recently opened still-open non-beacon marker is non-conformant.
5. Runtime reachability of END markers is NOT required. END markers MAY legally appear after early return, exit, break, or termination statements if doing so preserves visual grouping and structural clarity of the annotated block.
6. A single-line declaration or expression need not receive an SCP opening marker. If a non-beacon opening is emitted, it MUST close. Singleton opening markers without a matching closure are not authorized.

If closure validation fails after deterministic structural evaluation, execution MUST fail closed per §2300.

---

<a id="parenthesis-heavy-syntax-structural-placement"></a>

### 9.1 §6410.7.1 — Parenthesis-Heavy Syntax Structural Placement (SHOULD)

In parenthesis-heavy syntaxes (Lisp-family languages and similar), END markers SHOULD be placed using the "immediately before the native closing delimiter" boundary defined in §6410.7 rule 3 whenever placement after the complete form would create visual or structural ambiguity with sibling expressions.

Placement MUST preserve readability and the intended structural association rather than strictly follow execution flow. This rule does not override closure requirements in §6410.7; enforcement of closure compliance, including fail-closed behavior, remains governed by §6410.7.

---

<a id="separated-declaration-and-implementation-intervals"></a>

### 9.2 §6410.7.2 — Separated Declaration and Implementation Intervals (SHOULD)

Applies to languages and project patterns in which a single logical callable, type, or module is expressed as a declaration site and a separately located implementation site. Examples: Ada and SPARK package specification and body; PL/SQL package specification and body; ABAP class definition and implementation sections; Delphi and Object Pascal interface and implementation sections; Objective-C interface header (`.h`) and implementation (`.m`); C/C++ header and translation unit.

#### Rule

Declarations and their separately located implementations MUST NOT share a single non-contiguous or crossing SCP interval. Each site MUST be addressed as its own separately closed SCP interval under its actual parent in the source.

- When both sites occupy the **same physical file** (ABAP class definition and implementation sections, Delphi interface and implementation sections), each site MUST open and close its own SCP interval. Opening a Method/Function-tier marker inside a declaration section and closing it inside an implementation section is prohibited; such a crossing is rejected under §6410.7 rule 4 (proper nesting) and §6410.4 (scope-chain discipline).
- When declaration and implementation occupy **different physical files** (PL/SQL package specification and body files, Ada spec and body files, C/C++ header and translation unit, Objective-C `.h` and `.m`), each file carries its own SCP hierarchy. Identical numeric TTP paths across the two files are permitted per §6410.5 rule 2, because §6510 paths begin with the file path and so remain unambiguous.

FSDC ownership across separated sites is governed by §6.4 (§6410.14.6). Multi-site modifications are governed by §12 (§6540).

---

<a id="comment-carrier-discipline"></a>

## 10. §6410.11 / §6410.12 — Comment Carrier Discipline (MUST)

#### §6410.11 — Comment Carrier Selection and Normalization

1. SCP markers MUST use exactly one comment form native to the declared language, dialect, source format, and the marker's lexical position. A native comment form MAY require a multi-character introducer, a closing delimiter, mandatory surrounding whitespace, a fixed column position, a token boundary, or a statement terminator. The required components of one native comment form together constitute ONE carrier, not secondary-carrier contamination. A consistent repeated-introducer convention (for example, a run of semicolons at the start of a Lisp comment) MAY be used where the language community recognizes that convention as an ordinary comment form.

2. SCP markers MUST NOT embed a secondary comment carrier inside the marker line. Mixing an introducer from one language with an introducer from another is prohibited. Invalid examples include, but are not limited to:

   ```
   // # [010] ...
   -- # [010] ...
   ; # [010] ...
   " # [010] ...
   ```

   Documentation strings (Python triple-quoted docstrings), reader-discard forms (Clojure `#_`), executable no-op idioms, and preprocessing directives that are not native comments of the host grammar MUST NOT substitute for a comment carrier when emitting SCP markers.

3. After the carrier's required syntactic delimiters and any optional formatting whitespace are removed, the marker payload MUST begin with the applicable opening identifier, END marker, EOF sentinel, or FSDC tag line. No additional comment token or secondary prefix may precede the payload. Intent text, contract text, and any other marker payload content MUST NOT contain a sequence that prematurely terminates, escapes, or otherwise invalidates the selected native comment form.

4. AIs generating SCP scaffolding MUST select the carrier native to the language being emitted, rather than preserving carriers from previously seen languages. The complete carrier plus payload, including positional restrictions imposed by the host grammar or source format (fixed column positions, record-length limits, statement-terminator requirements), MUST be validated as a single unit. A marker that is syntactically valid in isolation but violates a positional restriction at its placement site is non-conformant.

5. Where multiple valid carriers exist for a language or project, the AI SHOULD request operator preference and then use the selected carrier consistently within the scope governed by that selection.

If carrier validation fails after deterministic normalization attempts, execution MUST fail closed per §2300.

#### §6410.12 — Comment Carrier Decision Tree

1. Identify the target language. If unknown, ASK.
2. Determine dialect or source-format ambiguity that changes the set of valid carriers, their introducer form, or their positional restrictions (SQL variants, assembly dialects, controller dialects, fixed-form vs. free-form FORTRAN or RPG, COBOL source formats, PL/pgSQL executable dollar-quoted bodies). If required to safely select a carrier and not specified, ASK. Dialect and source-format resolution MUST occur before carrier selection and MUST be re-checked at any point in generation where the host grammar changes.
3. If the language supports a native single-line carrier (including column-sensitive and consistent repeated-introducer forms), use it. Honor any positional restriction.
4. Else if the language supports a native bounded (block) carrier, use it with each SCP marker as a complete bounded comment on its own line. Opening and closing delimiters belong to the marker's carrier and are not secondary contamination.
5. Else if the language supports a native statement-form comment (SAS `*...;`), use it only when the payload, the statement terminator, and the surrounding statement context are all safe. Intent text containing the statement terminator is unsafe and disqualifies the statement form for that marker; use a native block carrier instead.
6. If the language has no native comment system, no native comment form is usable at the required position, or the artifact format forbids comments, the AI MUST either ask whether a supported alternative artifact format or an explicit non-SCP editing workflow is acceptable, OR fail closed per §2300 and refuse to emit SCP markers. In this situation, in-band SCP is inapplicable under the current protocol. AIs MUST NOT encode faux SCP markers as data keys, data values, or any other non-comment position in the host grammar; MUST NOT treat structural keys or section headers as implicit SCP markers; MUST NOT claim that an unapproved sidecar file or external index satisfies in-band SCP or TTP targeting requirements.

Validate the complete carrier plus payload at the placement site, including positional restrictions, before emission.

Once a carrier is chosen, use it consistently within the scope the choice governs. For a homogeneous single-grammar artifact, the scope is the entire artifact. For a physical artifact containing explicitly delimited and independently parsed language regions, carrier consistency is enforced per language region per §6410.12.1.

---

<a id="lexical-carrier-regions-and-embedded-source"></a>

### 10.1 §6410.12.1 — Lexical Carrier Regions and Embedded Source (MUST)

Some physical artifacts contain more than one host grammar in explicitly delimited regions parsed independently by established language mechanisms: HTML with `<style>` and `<script>` islands; Vue single-file components with `<template>`, `<script>`, `<style>`; JSX expression regions inside JavaScript or TypeScript; PL/pgSQL functions whose dollar-quoted body is executable procedural source rather than opaque string data.

#### Scope

Applies ONLY to physical artifacts containing two or more explicitly delimited language regions that are independently parsed as executable source or markup by an established language mechanism. Does NOT apply to:

- homogeneous single-grammar artifacts (§6410.11 and §6410.12 unchanged),
- data content embedded inside another host grammar as opaque payload (HTML content inside a YAML scalar, JCL in-stream SYSIN as data), which remains subject to §6410.9.5 literal-region protection,
- rendered template data presented to end users (text content inside a JSX element's children, Django template rendered output), which MUST NOT carry SCP marker text.

#### Rules

1. For a homogeneous single-grammar artifact, use the selected native carrier throughout, per §6410.11 and §6410.12.
2. For a multi-region artifact, enforce carrier consistency **within each language region** rather than across the physical file. Each region uses the carrier native to the grammar active at that region's placement site.
3. Region boundaries, dialect, and active lexical grammar MUST be resolved before marker placement. An AI MUST NOT emit a marker whose host grammar at the placement site is ambiguous; §2300 fail-closed applies after dialect and region resolution attempts.
4. Within a region, a marker MUST use the carrier valid at its position. AIs MUST NOT switch carriers solely for styling within one region.
5. The optional EOF sentinel (§6410.2.1) MUST use the carrier valid at the artifact's actual end under the host grammar. In a multi-region artifact, the sentinel's carrier is determined by the grammar in effect at EOF, not by the artifact's extension or first region.
6. All SCP intervals MUST remain properly nested across the physical file, and beacon identifiers MUST remain unique across the physical file. Carrier switches MUST NOT establish implicit SCP scopes and MUST NOT reset identifier sequences. TTP paths continue to address the physical artifact and its actual marker hierarchy, not the per-region view.
7. An explicitly identifiable **executable code island** parsed as source by an established language mechanism MAY carry SCP markers in comments native to the inner grammar, provided the comment injection preserves the outer delimiters, encoding, runtime meaning, and source-position mapping expected by the host runtime. PL/pgSQL dollar-quoted executable bodies, embedded JavaScript inside HTML `<script>` islands, and JSX expression regions inside JavaScript source are representative examples. If executable status or region boundaries cannot be determined deterministically, treat the content as data under §6410.9.5 and keep markers outside.
8. AIs MUST NOT inject SCP marker text into rendered template data, opaque string payloads, embedded data literals, or any content that the host runtime will emit verbatim to an end user or downstream consumer. Literal-region protection defined in §6410.9.5 continues to apply within every region.

See AGBS §6410.10.4 Example B for a Vue single-file component demonstrating per-region carriers in one physical file.

---

<a id="output-behavior"></a>

## 11. §6410.8 / §6410.9 / §6410.13 — Output Behavior

#### Code emission (§6410.9)

- All code MUST appear in codeboxes.
- SCP markers MUST remain intact across modifications.
- Modifications MUST target requested regions only; no structural drift.

#### Runnable program constraints (§6410.8)

- Place entry points within SCP structures where the host grammar permits.
- Preserve deterministic execution mapping between source and SCP scaffolding.
- **Language prologues, directives, and format headers MUST be preserved at their mandated source positions**, including but not limited to interpreter shebang lines, XML declarations, module and source-format headers, PostScript `%!` headers, JCL JOB cards, COBOL fixed-format column headers, and RPG `**free` directives. The first SCP marker in the artifact MUST be placed at the first position where the host grammar permits a comment; it MUST NOT be inserted before or inside a required prologue or directive.
- AIs MUST NOT synthesize an entry point, an enclosing class, a wrapper callable, or any other source construct solely to imitate a reference implementation's shape or to populate an otherwise-empty SCP tier (§6410.1.1 rule 3).

#### Scaffold minimum (§6410.6)

A callable's method-tier opening and its matching closure together constitute the minimum SCP scaffold for that callable. Inner Local Blocks SHOULD be introduced only for meaningful segmentation or where a needed TTP target would not otherwise exist. A trivial callable body (a single return, a single assignment, a direct delegation) is fully scaffolded by its Method/Function-tier opening and closure alone. AIs MUST NOT synthesize inner Local Blocks, additional callables, or intervening tiers solely to populate the scaffold; such synthesis violates the anti-slop discipline of §6410.14.3 and the no-artificial-tier rule of §6410.1.1.

#### ASCII and encoding discipline (§6410.13)

1. **Default ASCII-only code output.** AIs MUST emit programming-language output using ASCII-only characters by default.
2. **Non-ASCII content in code is opt-in.** Required non-ASCII content (localized UI strings, dataset literals) requires explicit operator request; confine non-ASCII usage to string or data payloads where feasible.
3. **SCP marker lines MUST be ASCII-only under the default encoding profile.** SCP/TTP markers (including the native carrier, the `[ID]` or `END` payload, the intent text, FSDC tag content, and any sentinel) MUST contain ASCII-only characters. **Both the native carrier and the payload are subject to this rule; neither is exempt.**
4. **Forbidden in code output:** smart quotes, box-drawing characters, emoji, invisible or zero-width characters.
5. If unexpected non-ASCII characters appear, the AI MUST regenerate the code output using ASCII-only characters.
6. **No-ASCII-carrier fail-closed.** If the required native comment grammar for the declared language, dialect, or source format contains no ASCII-compatible carrier at the marker's placement site, the AI MUST state the conflict and fail closed per §2300. AIs MUST NOT silently change the declared language or dialect to one that does offer an ASCII carrier, and MUST NOT emit a non-ASCII marker under the default profile.
7. **Legitimate native non-ASCII glyphs are not PUA.** Non-ASCII characters that are native-language syntax of the declared grammar (for example, APL U+235D `⍝`) are distinct from Private Use Area characters as governed by §2850. §2850 PUA prohibition applies under every encoding profile; a future non-ASCII profile MUST NOT relax the PUA prohibition. If a PUA character appears anywhere in output, the prior output is invalid for compliance and MUST be regenerated.

#### Literal protection (§6410.9.5)

SCP markers MUST NOT appear inside string literals (including raw strings), regex literals or expression delimiters, heredocs / multiline strings, template literals or interpolation blocks, or embedded data literals or quoted code blocks.

If a marker would land in a prohibited region, move it to the nearest valid comment position outside. The executable-code-island carve-out is governed by §6410.12.1 rule 7; if executable status or region boundaries cannot be determined deterministically, treat the content as data and keep markers outside.

---

<a id="breakout-resistant-codeboxes"></a>

### 11.1 §6415 — Breakout-Resistant Codebox Requirement (MUST)

Code emitted under SCP MUST be constructed in a breakout-resistant manner:

- The block MUST be fully self-contained.
- The block MUST NOT rely on surrounding chat context for structural integrity.
- The block MUST NOT allow premature termination, truncation, or structural corruption when copied, rendered, or transferred.
- The block MUST preserve exact ordering, indentation, and delimiter semantics.

If any included content contains triple backticks (for example, when emitting code that discusses markdown fences), the AI MUST either:

- choose a fence style that cannot appear in the content (`~~~` or a longer backtick run), OR
- escape internal fences safely, OR
- output the draft as a downloadable file instead of in-chat.

Silent emission of a non-breakout-resistant block is prohibited. If platform constraints prevent emission of a breakout-resistant block, the AI MUST explicitly state the limitation and refrain from emitting the block.

---

<a id="ttp--targeted-troubleshooting-path"></a>

## 12. §6500 — TTP (Targeted Troubleshooting Path)

#### §6510 — Addressing Rules (MUST)

Canonical format:

```
file/path.py/[tier]/[subtier]/...
```

Example: `app.py/10000/100/020/003`

- Paths MUST uniquely identify targets. A path that resolves to zero targets or to more than one target MUST fail closed per §2300.
- Paths MUST represent every enclosing SCP marker in source order, including every nested local parent. Resolving a target by identifier token alone or by any proper subset of the enclosing marker chain is prohibited.
- A new beacon resets the sub-tier scope chain (§6410.4). TTP paths therefore address each beacon's contents independently; non-beacon scopes MUST NOT cross a beacon boundary.
- Allocation of identifiers to opening markers (§6410.4) and structural containment addressed by TTP paths are distinct concepts. TTP paths address containment; two blocks sharing an identifier under different parent chains are distinguished by their full path, not by the identifier.

#### §6410.5.1 — Evidence Requirement (MUST)

When proposing a modification, the AI MUST provide:

1. An explicit TTP address to the intended target (deepest necessary scope), AND
2. Either (a) a direct quote of the exact target block header/marker lines, OR (b) a minimal excerpt of the target block sufficient to confirm correct selection.

AIs MUST NOT propose edits against targets they cannot evidence from authoritative input.

#### §6530 — Deepest Necessary Targeting

Target the deepest required block. Avoid over-targeting larger scopes.

#### §6540 — Multi-target Operations

Multiple modifications MUST be independently addressable, preserve determinism, and avoid unintended scope expansion.

A modification that affects both a declaration site and a separately located implementation site per §6410.7.2 constitutes a multi-target operation. Each site MUST be cited as its own TTP target under §6410.5.1; a single identifier or combined address is not sufficient even when the two sites share a numeric identifier.

#### §6550 — Post-change Validation (MUST)

After modification:

- SCP integrity MUST remain valid; if validation fails after attempted correction, execution MUST fail closed per §2300.
- Sub-tier identifier sequencing MUST comply with §6410.4; the first identifier in every sub-tier scope, **including every newly opened nested local scope**, MUST be the tier's canonical initial slot.
- Closure markers MUST remain correct and MUST be properly nested (last opened, first closed), with no crossing or interleaving of non-beacon intervals.
- Every non-beacon SCP opening MUST close before the next beacon opens or before EOF. Unclosed non-beacon scopes at a beacon boundary or at EOF constitute a validation failure.
- Every full TTP path in the artifact MUST resolve to exactly one target. Duplicate full paths and overlapping non-nested intervals constitute validation failures.
- Execution MUST comply with §2400 Deterministic Interpretation Requirement.
- Target region MUST reflect intended change only.

---

<a id="canonical-reference-implementations"></a>

## 13. §6410.10 — Canonical Reference Implementations

The canonical Python example below mirrors AGBS v1.1.0 §6410.10.1. For the authoritative up-to-date example, see the AGBS canonical §6410.10.1.

#### §6410.10.1 — Canonical Python Example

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

The nested local block inside `[020]/[002]` restarts at `[001]` rather than continuing the outer method's sequence, per §6410.4 strict immediate-parent allocation. The two `[001]` blocks at different depths are distinguished by their full TTP paths (`.../[020]/[001]` vs. `.../[020]/[002]/[001]`) per §6410.5 rule 2.

#### §6410.10.2 — Canonical Parenthesis-Heavy Example (Clojure)

Illustrates SCP in a parenthesis-heavy functional language: the repeated-semicolon introducer as ONE carrier per §6410.11 rule 1; END placement immediately before the native closing delimiter per §6410.7 rule 3 and §6410.7.1; sibling-local allocation at method scope per §6410.4; FSDC simple variant on a qualifying function.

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

The repeated `;;` introducer is a single compound carrier per §6410.11 rule 1; it is not `;` followed by a secondary `;`. Local blocks `[001]` and `[002]` are siblings inside method `[010]`, so they sequence as `[001]` and `[002]`, not as `[001]` restarted twice. The `;; [-----END [010]-----]` marker appears immediately after the `defn` form's complete syntactic form per §6410.7 rule 3 option (b); placement immediately before `defn`'s closing paren would also conform.

---

#### §6410.10.3 — Canonical Declarative Example (Kubernetes YAML)

Illustrates SCP applied to a declarative manifest: skipped Local tier per §6410.1.1 rule 4; Method/Function-tier markers used for addressing without implying callable status per §6410.1.1 rule 5; absence of FSDC on non-callable declarations per §6410.14.4.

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

No Local tier markers are emitted; the manifest sub-structure (`spec`, `template`, `containers`) is already addressable through YAML's own structural keys, so adding Local markers would violate §6410.1.1 rule 3 (no artificial tier creation). Method/Function-tier markers `[010]` and `[020]` provide TTP addressing anchors but do not imply that the manifest resources are callables; per §6410.14.4 and §6410.1.1 rule 5, no FSDC is applied. The `#` carrier is used uniformly throughout.

---

#### §6410.10.4 — Canonical XML and Mixed-Language Examples (XML + Vue)

Two small examples. Example A demonstrates the §6410.2.2 restricted payload profile for an XML document whose comment grammar forbids consecutive hyphens. Example B demonstrates the §6410.12.1 per-region carrier rule for a Vue single-file component with three independently parsed language regions.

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

The XML declaration is preserved at its mandated position per §6410.8; the first SCP marker follows it. All closures and the EOF sentinel use the restricted payload profile (`=====` instead of `-----`) per §6410.2.2. Intent text contains no `--` sequence, satisfying §6410.2.2 rule 3.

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

Three carriers appear in one physical file: `<!-- -->` in `<template>`, `//` in `<script>`, `/* */` in `<style>`. Carrier consistency is enforced per region per §6410.12.1 rule 2, not file-wide. Beacon ID `[10000]` is unique across the physical file per §6410.12.1 rule 6; Subsystem IDs `[100]`, `[200]`, `[300]` are siblings at that beacon. The EOF sentinel uses the HTML-comment carrier because the grammar in effect at EOF is Vue's SFC-level grammar per §6410.12.1 rule 5. Vue's template parser is HTML-tolerant; the default payload applies. A strictly XHTML-serialized template would require §6410.2.2's restricted profile for that region.

---

#### §6410.10.5 — Canonical Separated Declaration and Implementation Example (PL/SQL package)

Illustrates SCP addressing across a declaration file and a separately located implementation file, per §6410.7.2. Demonstrates identical numeric TTP paths in two files resolving unambiguously per §6410.5 rule 2; FSDC ownership on the body per §6410.14.6; multi-site modification pattern per §6540.

##### File 1: `inventory_pkg.sql` (package specification)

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

##### File 2: `inventory_pkg_body.sql` (package body)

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

The two files carry identical numeric paths `[10000]/[100]/[010]` and `[10000]/[100]/[020]`, but the full TTP paths `inventory_pkg.sql/[10000]/[100]/[010]` and `inventory_pkg_body.sql/[10000]/[100]/[010]` are distinct because §6510 paths begin with the file path (§6410.5 rule 2). FSDC appears on the body file per §6410.14.6; the spec carries no FSDC because the body is the designated owner interval. A modification that changes a procedure's signature in the spec and its implementation in the body is a multi-target operation per §6540; each site must be cited as its own TTP target with §6410.5.1 evidence.

---

#### §6410.10.6 — Canonical Framework Hook and Persistent I/O Example (PyQt6)

Illustrates the FSDC contract block (rich) variant per §6410.14.1 and §6410.14.2 on a non-trivial constructor that performs persistent I/O. Demonstrates the §6410.14.5 qualifying-threshold path where a constructor regains FSDC qualification (persistent I/O during construction) and the §6410.14.2 trigger-based variant selection where both persistent I/O and framework-driven lifecycle triggers hold.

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

The `__init__` method would be a trivial constructor under §6410.14.5 if it only assigned parameters to fields. It regains FSDC qualification here because it performs persistent I/O (§6410.14.5 qualifying threshold 1). Rich variant is selected because two §6410.14.2 triggers hold: persistent I/O with non-trivial semantics (trigger 1) and orchestrator-driven lifecycle (trigger 2, PyQt6 instantiates `MainWindow` as part of its application-launch sequence). The `_load_config` method is not a framework hook; it is called from `__init__` and from any later reload path, so trigger 2 does not apply to it, but trigger 1 does. Both methods carry rich blocks; family mixing is prohibited per §6410.14.3. No `[SCOPE]` line appears in either block because rich-variant blocks use `[FSDC]` instead.

---

<a id="compliance-self-check"></a>

## 14. Compliance Self-Check

Before emitting code, the AI MUST verify:

- [ ] At least one beacon marker is present (`[10000]` or higher).
- [ ] Every non-beacon opening marker has a matching END marker with the same ID, using the default payload (§6410.2) or the restricted payload profile (§6410.2.2) where the host grammar requires it.
- [ ] Beacon IDs are unique within the file and follow the 10000-step sequence.
- [ ] Identifiers within each immediate enclosing scope are unique (sibling scopes MAY reuse IDs).
- [ ] Every sub-tier scope begins at its canonical initial slot (`[100]` for classes, `[010]` for methods, `[001]` for local blocks) and increments in canonical order per §6410.4. **Nested local blocks restart at `[001]`** within each new opening (strict immediate-parent allocation).
- [ ] A new beacon resets the sub-tier scope chain; no non-beacon scope crosses a beacon boundary or EOF.
- [ ] Closures are properly nested (last opened, first closed); no crossing or interleaving of non-beacon intervals.
- [ ] Every full TTP path resolves to exactly one target.
- [ ] All marker lines, both carrier AND payload, use ASCII-only characters (§6410.13). No PUA characters anywhere in the output (§2850).
- [ ] All marker lines use the language's native comment carrier with no nesting and no secondary-carrier contamination; no docstring, reader-discard, or executable-no-op substituted for a native carrier (§6410.11).
- [ ] For multi-region artifacts, carrier consistency is enforced **per region**, not file-wide (§6410.12.1); the EOF sentinel uses the carrier native to the grammar in effect at EOF.
- [ ] Where the host comment grammar forbids two consecutive ASCII hyphens, the restricted payload profile (§6410.2.2) is used consistently; no payload text (intent labels, FSDC tag content) introduces a `--` sequence in that grammar's region.
- [ ] No marker lands inside a prohibited literal region (§6410.9.5). The executable-code-island carve-out (§6410.12.1 rule 7) applies only when executable status and region boundaries can be determined deterministically.
- [ ] Marker text is a terse intent label, not narrative prose.
- [ ] Language prologues, directives, and format headers are preserved at their mandated source positions (§6410.8); the first SCP marker does not precede or split a required prologue.
- [ ] Entry points are placed within SCP structures where the host grammar permits.
- [ ] No entry points, enclosing classes, wrapper callables, or intervening tiers have been synthesized solely to populate an otherwise-empty tier (§6410.1.1 rule 3, §6410.6, §6410.14.4).
- [ ] Code is wrapped in a breakout-resistant codebox (§6415); triple-backtick content has been handled per §11.1.
- [ ] Every qualifying function has either a `[SCOPE]` declaration (simple variant) or an `[FSDC]` declaration (rich variant) immediately inside its `[010]` marker, per §6410.14 rule 1.
- [ ] Trivial constructors are NOT carrying FSDC (§6410.14.5); constructors that cross a qualifying threshold DO carry FSDC. Factories (Python `from_config`, Go `New*`, Rust `new`, Lua `.new`, etc.) are not treated as constructors under §6410.14.5 and qualify under the normal §6410.14 criteria.
- [ ] For separated declaration and implementation (§6410.7.2), each site opens and closes its own SCP interval; no interval crosses the two sites.
- [ ] For qualifying callables with separated declaration and implementation, FSDC appears on exactly one owner interval (normally the implementation site) per §6410.14.6; the non-owner site does not duplicate FSDC content.
- [ ] No function's implementation contradicts any of its declared FSDC tag content (`[SCOPE]`, `[OUT-OF-SCOPE]`, `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]`).
- [ ] The FSDC variant used matches the function's structural characteristics per §6410.14.2; no family mixing (§6410.14.3) within a single FSDC block.
- [ ] Every FSDC tag line satisfies the anti-slop test of §6410.14.3 (non-trivial fact or declared void); no standalone `NOTE:` comments duplicate or extend FSDC content.
- [ ] No callables have been invented, extracted, or refactored solely to create FSDC surface area (§6410.14.4).
- [ ] If an End-of-File sentinel is used, it follows §6410.2.1 syntax, uses the carrier valid at EOF, is ASCII-only, and is not treated as an SCP identifier.

If any check fails after deterministic correction, fail closed per §2300.

---

<a id="revision-history"></a>

## 15. Revision History

<a id="v1-1-0"></a>

### v1.1.0 — 2027-01-01

Rebased to AGBS v1.1.0 (`2026-12-30_191752-0800`, sha256:3267f595...; supersedes v1.0.0 `2026-12-11_155012-0800`, sha256:eabb0af0...). Content regenerated against §6000 deltas, which concentrate the v1.1.0 normative changes.

**Added:**

- §6.4 FSDC Ownership Across Separated Declaration and Implementation (§6410.14.6) — owner-interval rule, informational-reference carve-out, multi-site modification requirement.
- §7.2 Lexically Restricted Marker Payloads (§6410.2.2) — equals-sign payload profile `[=====END [ID]=====]` for XML/XHTML/SGML-family hosts that forbid consecutive hyphens inside comment bodies.
- §9.2 Separated Declaration and Implementation Intervals (§6410.7.2) — Ada/SPARK spec/body, PL/SQL spec/body, ABAP, Delphi, Obj-C, C/C++ patterns; each site is its own closed SCP interval.
- §10.1 Lexical Carrier Regions and Embedded Source (§6410.12.1) — per-region carrier consistency for HTML with `<script>`/`<style>`, Vue SFCs, JSX, PL/pgSQL dollar-quoted bodies.
- §13 Five new canonical examples fully embedded: Clojure (§6410.10.2, parenthesis-heavy), Kubernetes YAML (§6410.10.3, declarative), XML + Vue (§6410.10.4, restricted payload + mixed-language), PL/SQL package (§6410.10.5, separated declaration/implementation), PyQt6 (§6410.10.6, framework hook + persistent I/O).
- Section headings retrofitted to cite their AGBS § anchors for cross-version traceability.

**Changed:**

- §6.1 FSDC Qualifying Functions — added framework-invoked callable criterion; refined "callable from outside" to authoring-time visibility; clarified that a planned future export does not qualify.
- §6.1 Variant Selection — trigger 2 refined to require that the host framework explicitly establishes the invocation contract (conventionally-named function alone is insufficient); trigger 3 clarified to distinguish instance-local from shared state.
- §6.1 Anti-Slop Discipline — family-mixing prohibition added as a first-class sub-rule; escalation path (fold into `[SCOPE]` or promote to rich variant) named.
- §6.2 Constructor Scope — factory examples expanded (Python `from_config`, Go `New*`, Rust `new`, Lua `.new`) with explicit statement that name is not decisive; test is construction-mechanism invocation.
- §7 SCP Marker Syntax — cross-reference to §6410.2.2 restricted payload added for grammars with the double-hyphen prohibition.
- §7.1 EOF Sentinel — carrier selection clarified for multi-region artifacts (determined by grammar in effect at EOF); restricted payload applies to sentinel where the grammar requires it.
- §8 Identifier Rules — **strict immediate-parent nested-local allocation**: nested local blocks restart at `[001]` regardless of the enclosing scope's sequence; new beacon resets the entire sub-tier scope chain; allocation-vs-containment clarified as distinct concepts.
- §9 Closure Rules — END placement options (a) immediately before the native closing delimiter or (b) immediately after the complete syntactic form, named explicitly.
- §10 Comment Carrier Discipline — native comment grammar required; docstrings, reader-discard forms (`#_`), executable no-ops, and preprocessing directives that are not native comments MUST NOT substitute for a carrier. Complete payload validity required including positional restrictions.
- §11 Output Behavior — ASCII discipline extended to both native carrier AND payload (neither exempt); language prologues preservation (§6410.8) made explicit; scaffold minimum (§6410.6) relaxed so that a trivial callable is fully scaffolded by its method opening and closure alone.
- §12 TTP — §6510 paths MUST represent every enclosing marker including every nested local parent; zero or multiple matches fail closed; §6540 multi-target includes separated declaration/implementation; §6550 post-change validation requires nested local scopes to restart at `[001]`.
- §13 Canonical Python — updated to match v1.1.0 §6410.10.1 (added `[030] summarize` method; nested local inside `[020]/[002]` restarts at `[001]` per strict immediate-parent allocation; `# [----- END FILE -----]` sentinel present).
- §14 Compliance Self-Check — expanded to cover the new material (restricted payload, separated intervals, multi-region carriers, FSDC ownership, strict nested-local allocation).

**Fixed:**

- §13 canonical Python example, nested local sequencing inside `[020]/[002]` — previously `[003]` in v1.0.0, now `[001]` per v1.1.0 §6410.10.1 repair and strict immediate-parent allocation.

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.9.4; filename normalized from `AGBS-coding-rolepack_v0.9.4.md` to `AGBS-coding-rolepack-v1.0.0.md` (underscore-before-version replaced with dash per the dashes-throughout convention). Document line bumped accordingly.

<a id="v0-9-4"></a>

### v0.9.4 — 2026-12-13

Rebased Source: line from AGBS v1.0.0 mint `2026-12-11_142538-0800` (sha256:b8cfdf3e...) to the current canonical `2026-12-11_155012-0800` (sha256:eabb0af0...). Per the `155012` manifest, normative content outside §1350 and Appendix A is byte-exact between the two mints; the `155012` additions (MVRS sub-framing bullet in §1350, new Appendix A entries for MVRS and RolePack, two new §A.5 cross-reference rows) are not cited by this RolePack. No pack body changes.

<a id="v0-9-3"></a>

### v0.9.3 — 2026-12-12

Proprietary-architecture cleanup: §2 Core Behavioral Anchors preamble reworded from "always-active across all branches/models" to "always-active across all sessions and models" (dropped the proprietary branching-chat framing). No other changes.

<a id="v0-9-2"></a>

### v0.9.2 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading; updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-9-1"></a>

### v0.9.1 — 2026-12-11

Patch to track AGBS v1.0.0 remint (2026-12-11_142538-0800, sha256:b8cfdf3e...). §8 Identifier Rules extended with Sub-Tier ID Scheme bullets per AGBS §6410.4: sub-tier identifiers MUST begin at the tier's canonical initial slot (`[100]`/`[010]`/`[001]`) and increment in canonical order; sole blocks in a scope MUST use the initial slot. §12 TTP Post-change validation gained the parallel sub-tier sequencing bullet per AGBS §6550. §14 Compliance Self-Check gained the canonical-initial-slot checkbox. Source fingerprint updated on line 4 to the 2026-12-11 AGBS mint.

<a id="v0-9-0"></a>

### v0.9.0 — 2026-12-05

Version bumped back to pre-release (v0.9.x) to reflect non-canonical status per §4220 and because further pre-release changes were needed; rolepack remains a derived rendering of AGBS §6000 rather than its own canonical artifact. Canonical binding to specific AGBS mints will be handled via ATP (§8800) attestations rather than rolepack-level canonization.

<a id="v1-0-0x"></a>

### v1.0.0 — 2026-11-29

v1.0.0 launch alongside AGBS/UKOS/EKOS v1.0.0. Source rebased to AGBS v1.0.0 (2026-11-29_122827-0800, sha256:ff4fb412...; supersedes v0.6.0 B.9 head 2026-11-28_183418-0800). §2300/§2400/§2401 bodies refreshed to match current wording (vocabulary standardization "agents" to "AIs"; §2250 ordering qualifier added to §2300 activation clause; §2401 §2250.6 operationalization pointer). Added §6.2 Constructor and Initializer Scope (§6410.14.5), §7.1 End-of-File Sentinel (§6410.2.1), §11.1 Breakout-Resistant Codeboxes (§6415). Added PUA exclusion (§2850) to ASCII discipline. Compliance self-check expanded to cover the new material. License clause added (Apache 2.0, public reference rolepack for inclusion in the AGBS repo at `rolepacks/software-dev/agbs-coding/`).

<a id="v0-1-3"></a>

### v0.1.3 — 2026-08-30

FSDC refinement. Extended §6.1 with the contract block (rich) variant, variant selection triggers, anti-slop discipline, and FSDC-not-applicable cases. Updated §6.1 Rules and §14 Compliance Self-Check to accommodate both variants. Source updated to AGBS v0.5.1.

<a id="v0-1-2"></a>

### v0.1.2 — 2026-05-01

Added Section 6.1 FSDC — Function Scope Declaration Convention. Updated canonical Python reference and compliance self-check. Source updated to AGBS v0.5.0.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-04-25

Added full rule content for §2300, §2400, §2401 (previously cited only). To be relocated to AGBS-kernel RolePack when that exists.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-04-25

Initial extraction from AGBS v0.4.0 Piton, Section 6000.
