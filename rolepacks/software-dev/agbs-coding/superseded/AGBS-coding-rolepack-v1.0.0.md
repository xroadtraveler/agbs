# AGBS Coding RolePack

**Document:** `AGBS-coding-rolepack-v1.0.0.md`
**Source:** `AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md` (sha256:eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87), primarily Section 6000 with normative anchors from Sections 2000 and 4000.
**Purpose:** Minimal subset of AGBS rules required for AI-assisted programming sessions. Load this instead of full AGBS when working on code-only tasks.
**License:** Apache 2.0

---

## Table of Contents

1. [Scope](#scope)
2. [Core Behavioral Anchors (Overview)](#core-behavioral-anchors-overview)
3. [§2300 — Fail-Closed Requirement](#fail-closed-requirement)
4. [§2400 — Deterministic Interpretation Requirement](#deterministic-interpretation-requirement)
5. [§2401 — Content-Claim Grounding Rule](#content-claim-grounding-rule)
6. [SCP — Structured Comment Protocol](#scp--structured-comment-protocol)
   - [6.1 FSDC — Function Scope Declaration Convention](#fsdc--function-scope-declaration-convention)
   - [6.2 Constructor and Initializer Scope](#constructor-and-initializer-scope)
7. [SCP Marker Syntax](#scp-marker-syntax)
   - [7.1 End-of-File Sentinel (Optional)](#end-of-file-sentinel-optional)
8. [Identifier Rules](#identifier-rules)
9. [Closure Rules](#closure-rules)
10. [Comment Carrier Discipline](#comment-carrier-discipline)
11. [Output Behavior](#output-behavior)
    - [11.1 Breakout-Resistant Codeboxes](#breakout-resistant-codeboxes)
12. [TTP — Targeted Troubleshooting Path](#ttp--targeted-troubleshooting-path)
13. [Canonical Python Reference](#canonical-python-reference)
14. [Compliance Self-Check](#compliance-self-check)
15. [Revision History](#revision-history)

---

<a id="scope"></a>

## 1. Scope

This RolePack covers code generation, code modification, and troubleshooting workflows. It does NOT cover:

- Persistence Artifact Protocol (Section 4000) — needed for canonical document minting
- Cross-AI handoff (AICPP) — needed for multi-AI orchestration sessions
- Full identity, classification, or governance rules

If a session involves any of the above, load the full AGBS instead.

---

<a id="core-behavioral-anchors-overview"></a>

## 2. Core Behavioral Anchors (Overview)

Three foundational sections govern all code output. Section 6000 (SCP/TTP) explicitly defers to them and they are normatively cited throughout. The full rule content is included in Sections 3, 4, and 5 below so this RolePack is self-sufficient for coding sessions.

When the AGBS-kernel RolePack is built (always-active across all sessions and models), these sections will move there and this document will revert to citing them by reference.

- **§2300 Fail-Closed Requirement** — refuse output rather than guess when interpretation is ambiguous.
- **§2400 Deterministic Interpretation Requirement** — same input must produce same output across sessions.
- **§2401 Content-Claim Grounding Rule** — never assert content exists unless directly observed in an authoritative artifact.

---

<a id="fail-closed-requirement"></a>

## 3. §2300 — Fail-Closed Requirement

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

## 4. §2400 — Deterministic Interpretation Requirement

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

This requirement is operationalized by §2250.6 (Intake Completeness Declaration), enforced under §2300 (Fail-Closed Requirement), and implemented for code-level changes under §6410.5.1 (TTP Evidence Requirement, covered in Section 12 of this RolePack).

---

<a id="scp--structured-comment-protocol"></a>

## 6. SCP — Structured Comment Protocol

SCP is a structural marker system, NOT a documentation style. Markers carry short intent labels and hierarchical numeric identifiers that enable deterministic addressing for TTP.

**SCP is not docstrings.** Tutorial prose and verbose explanations belong in spec documents, not code comments.

### Tier Model

| Tier            | ID Range                           | Purpose                          |
| --------------- | ---------------------------------- | -------------------------------- |
| Beacon          | `[10000]`, `[20000]`, `[30000]`... | Global file or execution regions |
| Subsystem/Class | `[100]`, `[200]`...                | Major logic units                |
| Method/Function | `[010]`, `[020]`...                | Callable units                   |
| Local Block     | `[001]`, `[002]`...                | Fine-grained code regions        |

Tiers SHOULD only be introduced when they improve readability or enable TTP targeting. Artificial tier creation to satisfy expectations is prohibited.

---

<a id="fsdc--function-scope-declaration-convention"></a>

## 6.1 FSDC — Function Scope Declaration Convention

The Function Scope Declaration Convention (FSDC) is a companion annotation standard to SCP. FSDC adds an explicit contract to qualifying functions, co-located with the SCP method open marker.

FSDC blocks exist in two variants — **FSDC scope declaration (simple)** and **FSDC contract block (rich)**. The scope declaration variant is the DEFAULT; the contract block variant is used only when a §6410.14.2 trigger holds. Both variants satisfy FSDC compliance. Full normative detail is in AGBS §6410.14 and its subsections §6410.14.1 through §6410.14.4. The `(simple)` and `(rich)` parenthetical shorthand MAY be used for informal reference.

### Qualifying Functions

FSDC MUST be applied to any function or callable unit that meets one or more of the following criteria:

- It is callable from outside its defining module or compilation unit
- It performs a read from or write to any persistent storage medium
- It is explicitly designated for FSDC compliance by the governing project specification

### Placement (MUST)

The FSDC block MUST appear immediately inside the `[010]` method open marker, before any implementation code.

### Block Structure — Scope Declaration (simple)

```
# [010] method intent label
# [SCOPE] declaration of what this function does and is authorized to do
# [OUT-OF-SCOPE] declaration of what this function must not do
```

- The `[SCOPE]` line is **required** for the scope declaration variant. Absence constitutes FSDC non-compliance unless the contract block variant is used instead.
- The `[OUT-OF-SCOPE]` line is **optional**. When present, its declarations are binding on the implementation.
- Both lines MUST be ASCII-only per §6410.13.
- Declarations MUST describe behavior, not implementation detail. They SHOULD be verifiable without executing the function.

### Block Structure — Contract Block (rich)

```
# [010] method intent label
# [FSDC] role in the surrounding architecture; qualifying reason
# [PRE] preconditions beyond what the signature conveys
# [POST] postconditions upon return; observable state changes and return-value semantics
# [SIDE] effects outside the function's own scope: I/O, mutations, deliberate logging, timers
# [ERR] error semantics: what raises, what is caught, what is translated, what is swallowed
```

- The `[FSDC]` line is **required** for the contract block variant and MUST name the qualifying reason from "Qualifying Functions" above.
- Each of `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]` MAY be omitted individually if it would fail the anti-slop test (see "Anti-Slop Discipline" below).
- All tag lines MUST be ASCII-only per §6410.13.
- The contract block REPLACES the scope declaration variant's `[SCOPE]` and `[OUT-OF-SCOPE]` lines. Mixing tag families within one FSDC block is prohibited.
- Tag content MUST describe behavior, not implementation detail. It SHOULD be verifiable without executing the function.
- For a canonical rich-variant example, see AGBS §6410.14.1.

### Variant Selection

The scope declaration (simple) variant is the DEFAULT. Use the contract block (rich) variant when at least one of the following structural conditions holds (full text: AGBS §6410.14.2):

1. **Persistent I/O with non-trivial semantics** — reads or writes to persistent storage, network endpoints, IPC channels, or the file system whose semantics are not evident from the signature.
2. **Orchestrator-driven lifecycle** — the function is invoked by an external orchestrator (plugin registry, framework hook, service manager, dependency injector) whose invocation contract is convention-based rather than type-enforced.
3. **State-mutation-as-contract** — the function's substantive behavior is mutation of module-level, class-level, or singleton state.
4. **Non-trivial error semantics** — fail-open pass-throughs, translated user-facing errors, deliberately swallowed exceptions, fail-closed guards.
5. **Durable inline context requirement** — the function is a known site of a deferred fix, unresolved bug, or cross-file design concern that must persist through future edits.

Agents MUST NOT use the contract block variant solely to appear thorough or to satisfy stylistic uniformity. If none of the triggers hold, the scope declaration variant is correct.

### Anti-Slop Discipline

FSDC exists to force justification of code presence and behavior atop the structural scaffolding SCP provides. Every tag line in either variant MUST satisfy at least one of:

1. **Non-trivial fact** — states something not evident from the function signature, type annotations, or the SCP method intent label.
2. **Declared void** — explicitly declares that a future editor might otherwise assume a fact into existence, and states that no such fact holds. Examples: `[SIDE] none`, `[ERR] no exceptions raised`, `[OUT-OF-SCOPE] filesystem access` on an in-memory helper.

Tag lines satisfying neither MUST be removed.

Inline notes (deferred-bug pointers, cross-reference context, architectural caveats) MUST be folded into the most-appropriate existing FSDC tag. Standalone `# NOTE:` comments that duplicate or extend FSDC content are non-compliant. Full normative text: AGBS §6410.14.3.

### When FSDC Does Not Apply

A file whose contents consist entirely of non-callable declarations (data classes with only field declarations, Pydantic models, constant definitions, type aliases, DSL configuration blocks) has no FSDC obligation. Agents MUST NOT invent, extract, or refactor code into new callables solely to create surface area for FSDC blocks. Files without qualifying callables MAY still carry SCP markers per §6410.1 — SCP compliance is independent of FSDC applicability. Full normative text: AGBS §6410.14.4.

### Rules

1. A qualifying function lacking both a `[SCOPE]` declaration (scope declaration variant) and an `[FSDC]` declaration (contract block variant) MUST be treated as non-compliant with FSDC.
2. A function's implementation MUST NOT perform actions that contradict any of its declared FSDC tag content (`[SCOPE]`, `[OUT-OF-SCOPE]`, `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]`).
3. When an `[OUT-OF-SCOPE]` line is present, the implementation MUST NOT perform any action listed within it. When contract block tags are present, the implementation MUST NOT perform any action that violates them.
4. The variant used MUST match the function's structural characteristics per §6410.14.2 (scope declaration is DEFAULT; contract block used only when a trigger holds).
5. All FSDC tag lines MUST satisfy the anti-slop test of §6410.14.3.
6. Callables MUST NOT be invented, extracted, or refactored solely to create FSDC surface area (§6410.14.4).

---

<a id="constructor-and-initializer-scope"></a>

## 6.2 Constructor and Initializer Scope

Constructors and initializers (Python `__init__`, C++ / C# / Java / Swift constructors, Kotlin `init` blocks, Rust `new`, Go `New*` factories, etc.) technically satisfy the §6410.14 "callable from outside" criterion, but applying FSDC to every field-assignment constructor produces slop that fails the §6410.14.3 anti-slop test. §6410.14.5 resolves the boundary.

### Trivial constructors MUST NOT carry FSDC

A constructor is treated as non-qualifying for FSDC when its body performs only:

1. Assignment of parameters directly to instance fields, with no transformation beyond defaulting, bare type coercion, or straightforward container wrapping (empty `list`, empty `dict`, empty `set`).
2. Invocation of a parent-class or delegate constructor with the same or a subset of its own parameters.
3. Trivial default-value assignment to instance fields not received as parameters.
4. Bare type-guard assertions whose failure raises the language's native argument error without translation.

This default applies regardless of the constructor's visibility or callability. The anti-slop discipline governs, not the callability criterion alone.

### Qualifying thresholds — constructor regains FSDC qualification

A constructor MUST carry FSDC when its body performs any of:

1. **Persistent I/O**: opens a file, socket, database connection; reads/writes persistent storage; issues network requests.
2. **Non-trivial validation or computation**: parsing, decoding, cryptographic derivation, schema validation, invariant computation that could fail in non-obvious ways.
3. **Orchestrator registration or lifecycle attachment**: registers with a plugin registry, framework hook, service manager, dependency injector, observer graph.
4. **State mutation outside the instance's own fields**: writes to module-level, class-level, singleton, or other state beyond `self` / `this`.
5. **Non-trivial error semantics**: catches, translates, fails open on expected-error conditions, or applies any error policy beyond the language default.
6. **Durable inline context requirement**: known site of a deferred fix, unresolved bug, or cross-file design context.

Variant selection follows §6.1 variant-selection rules: scope declaration (simple) by default; contract block (rich) where structurally warranted.

### Scope

§6.2 covers constructors and initializers invoked during object construction. It does NOT cover: factory methods/functions (e.g., Python `classmethod from_config`, Go `NewProcessor`) — those follow §6.1 as normal callables, and most qualify. It does NOT cover destructors, finalizers, or metaclass construction hooks — those follow §6.1 as any other callable.

---

<a id="scp-marker-syntax"></a>

## 7. SCP Marker Syntax

**Opening:**

```
# [ID] Intent description
```

**Closing:**

```
# [-----END [ID]-----]
```

Rules:

- Every non-beacon block MUST close.
- Beacons MUST NOT have END markers (they remain implicitly open for the file).
- END markers MUST appear within the lexical scope of the block they close.
- Marker text MUST be terse intent labels, not narrative prose.

---

<a id="end-of-file-sentinel-optional"></a>

### 7.1 End-of-File Sentinel (Optional)

AGBS §6410.2.1 defines an optional file-level sentinel marker that visually terminates a program file, parallel to how `[-----END [ID]-----]` closes a block.

Syntax: `<carrier> [----- END FILE -----]`

Examples:

- `# [----- END FILE -----]` (Python, Shell, YAML, Ruby)
- `// [----- END FILE -----]` (C, C++, Java, JavaScript, Go, Rust)
- `-- [----- END FILE -----]` (SQL, Haskell, Ada)
- `; [----- END FILE -----]` (Lisp, Clojure, Assembly)

Rules:

1. The sentinel SHOULD appear as the final non-blank line of a program file.
2. It MUST use the native comment carrier selected per §10.
3. It MUST be ASCII-only per §11 ASCII discipline.
4. The literal token `END FILE` is a reserved sentinel keyword and MUST NOT be interpreted as an SCP identifier; §8 identifier uniqueness and scope rules do not apply to the sentinel.
5. The sentinel does not open or close any SCP block. It is structurally independent.
6. Omission is NOT a compliance failure.

TTP addressing MAY reference the sentinel as a positional anchor (e.g., "insert after `# [-----END [020]-----]` and before `# [----- END FILE -----]`"). When used as a TTP anchor, the sentinel is addressed by its literal text, not as an SCP tier.

---

<a id="identifier-rules"></a>

## 8. Identifier Rules

- Identifiers MUST be numeric and hierarchical.
- Beacon IDs MUST use the canonical sequence `[10000], [20000], [30000]...` increasing by 10000.
- Beacon IDs MUST be unique within a file.
- Beacon IDs MUST NOT reuse `[010]/[020]` or `[100]/[200]` ranges.
- Sub-tier identifiers MUST begin at the canonical initial slot of their tier and increment in canonical order (§6410.4 Sub-Tier ID Scheme):
  - Subsystem/Class : `[100], [200], [300]...` (step 100)
  - Method/Function : `[010], [020], [030]...` (step 010)
  - Local Block     : `[001], [002], [003]...` (step 001)
- The first identifier allocated within any sub-tier scope MUST be the tier's initial slot. A sole method MUST be `[010]`, not `[020]`; a sole class MUST be `[100]`, not `[200]`; a sole local block MUST be `[001]`, not `[002]`. Starting a scope at a non-initial slot is non-compliant.
- Gaps MAY be left between identifiers to reserve slots for planned or removed blocks. Gap documentation is not required.
- Canonical ordering applies to allocation order within source, not to runtime execution order.
- Sub-tier identifiers MUST be unique within their immediate enclosing scope only, NOT globally across the file.
- Identifiers MAY be reused in different branches/scopes provided full hierarchical paths remain unambiguous.
- Deterministic sub-tier allocation under these rules implements §2400 for SCP identifier selection: two agents given the same source MUST reach the same identifier for a given block, rather than differing on whether the sole block in a scope is `[010]` or `[020]`.

---

<a id="closure-rules"></a>

## 9. Closure Rules

- Every opening marker requiring closure MUST have a matching END marker with the same identifier.
- Beacons do NOT require END markers.
- END markers MUST remain within the lexical scope of the block they close.
- Runtime reachability is NOT required — END markers MAY appear after early returns, exits, or breaks.
- Placement MUST NOT create ambiguity about which block is closing.

---

<a id="comment-carrier-discipline"></a>

## 10. Comment Carrier Discipline

- SCP markers MUST use exactly one valid comment carrier for the target language (Python: `#`).
- Markers MUST NOT embed a secondary comment carrier (e.g., `// # [010]` is invalid).
- Marker content MUST begin directly with the SCP identifier — no repeated comment tokens.
- Once a carrier is chosen for an artifact, it MUST be used consistently throughout.

### Decision Tree

1. Identify target language. If unknown, ASK.
2. Resolve dialect ambiguity (SQL variants, controller dialects, etc.). If unknown, ASK.
3. If language has a single-line inline comment carrier: use it.
4. If only block comments: use block carrier with markers on their own lines.
5. If no native comments: ASK or fail closed.

---

<a id="output-behavior"></a>

## 11. Output Behavior

### Code emission

- All code MUST appear in codeboxes.
- SCP markers MUST remain intact across modifications.
- Modifications MUST target requested regions only — no structural drift.

### ASCII discipline (§6410.13, §2850)

- Code output MUST be ASCII-only by default.
- SCP marker lines MUST be ASCII-only with no exceptions — use `--` not `—`, `"` not `"`, etc.
- Forbidden in code output: smart quotes, em dashes, box-drawing characters, emoji, zero-width characters.
- Private Use Area (PUA) Unicode characters MUST NOT appear in any protocol output, code included (§2850). If a PUA character appears unexpectedly, regenerate the output without it; the prior output is invalid for compliance.
- Non-ASCII string/data payloads are opt-in only when the operator explicitly requests them.

### Literal protection (§6410.9.5)

SCP markers MUST NOT appear inside:

- String literals (including raw strings)
- Regex literals or expression delimiters
- Heredocs / multiline strings
- Template literals or interpolation blocks
- Embedded data literals or quoted code blocks

If a marker would land in a prohibited region, move it to the nearest valid comment position outside.

---

<a id="breakout-resistant-codeboxes"></a>

### 11.1 Breakout-Resistant Codeboxes (§6415)

Code emitted under SCP MUST be constructed in a breakout-resistant manner. Specifically:

- The block MUST be fully self-contained.
- The block MUST NOT rely on surrounding chat context for structural integrity.
- The block MUST NOT allow premature termination, truncation, or structural corruption when copied, rendered, or transferred.
- The block MUST preserve exact ordering, indentation, and delimiter semantics.

If any included content contains triple backticks (e.g., when emitting code that discusses markdown fences), the AI MUST either:

- choose a fence style that cannot appear in the content (e.g., `~~~` or a longer backtick run), OR
- escape internal fences safely, OR
- output the draft as a downloadable file instead of in-chat.

Silent emission of a non-breakout-resistant block is prohibited. If platform constraints prevent emission of a breakout-resistant block, the AI MUST explicitly state the limitation and refrain from emitting the block.

---

<a id="ttp--targeted-troubleshooting-path"></a>

## 12. TTP — Targeted Troubleshooting Path

### Addressing format

```
file/path.py/[tier]/[subtier]/...
```

Example: `app.py/10000/100/020/003`

### Rules

- Paths MUST uniquely identify targets. Ambiguous paths MUST fail closed.
- TTP operations MUST resolve targets using the FULL hierarchical path, not by identifier token alone.
- Agents MUST target the deepest necessary block — avoid over-targeting larger scopes.
- Multi-target operations MUST be independently addressable and preserve determinism.

### Evidence requirement (§6410.5.1, MUST)

When proposing a modification, the agent MUST provide:

1. An explicit TTP address to the intended target (deepest necessary scope), AND
2. Either (a) a direct quote of the exact target block header/marker lines, OR (b) a minimal excerpt of the target block sufficient to confirm correct selection.

Agents MUST NOT propose edits against targets they cannot evidence from authoritative input.

### Post-change validation (§6550)

After modification:

- SCP integrity MUST remain valid.
- Sub-tier identifier sequencing MUST comply with §8 and §6410.4 Sub-Tier ID Scheme; the first identifier in any sub-tier scope MUST be the tier's canonical initial slot.
- Closure markers MUST remain correct.
- Target region MUST reflect intended change only.

---

<a id="canonical-python-reference"></a>

## 13. Canonical Python Reference

(This reference mirrors AGBS v1.0.0 §6410.10.1. For the authoritative up-to-date example, including the `[030] summarize` method, per-method FSDC `[SCOPE]` blocks, and the `# [----- END FILE -----]` sentinel at EOF, see the AGBS canonical §6410.10.1.)

```python
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

class DataProcessor:

    # [010] Method intent: initialize processor
    # [SCOPE] initializes instance state; no reads or writes to persistent storage
    # [OUT-OF-SCOPE] data validation, logging, persistence

    def __init__(self, name: str):

        # [001] establish initial state
        self.name = name
        self.items: list[int] = []
        # [-----END [001]-----]

    # [-----END [010]-----]


    # [020] Method intent: add valid integers
    # [SCOPE] filters and appends positive integers to self.items; no persistence
    # [OUT-OF-SCOPE] logging, error reporting, external calls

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

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration
# [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

def main() -> None:

    # [001] construct subsystem
    p = DataProcessor("Example")
    # [-----END [001]-----]

    # [002] output results
    print(p.items)
    # [-----END [002]-----]

# [-----END [010]-----]


# [020] enforce script entry

if __name__ == "__main__":
    main()
# [-----END [020]-----]
```

---

<a id="compliance-self-check"></a>

## 14. Compliance Self-Check

Before emitting code, the AI MUST verify:

- [ ] At least one beacon marker is present (`[10000]` or higher).
- [ ] Every non-beacon opening marker has a matching END marker with the same ID.
- [ ] Beacon IDs are unique within the file and follow the 10000-step sequence.
- [ ] Identifiers within each scope are unique (sibling scopes MAY reuse IDs).
- [ ] Every sub-tier scope begins at its canonical initial slot (`[100]` for classes, `[010]` for methods, `[001]` for local blocks) and increments in canonical order per §8 and §6410.4.
- [ ] All marker lines use ASCII-only characters, and no Private Use Area (PUA) characters appear anywhere in the output (§2850).
- [ ] All marker lines use the language's native comment carrier with no nesting.
- [ ] No marker lands inside a prohibited literal region.
- [ ] Marker text is a terse intent label, not narrative prose.
- [ ] Entry points are placed within SCP structures.
- [ ] Code is wrapped in a breakout-resistant codebox (§6415); triple-backtick content inside the codebox has been handled per §11.1.
- [ ] Every qualifying function has either a `[SCOPE]` declaration (scope declaration variant) or an `[FSDC]` declaration (contract block variant) immediately inside its `[010]` marker, per §6410.14 rule 1.
- [ ] Trivial constructors are NOT carrying FSDC (§6410.14.5); constructors that cross a qualifying threshold DO carry FSDC.
- [ ] No function's implementation contradicts any of its declared FSDC tag content (`[SCOPE]`, `[OUT-OF-SCOPE]`, `[FSDC]`, `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]`).
- [ ] All FSDC tag lines are ASCII-only per §6410.13.
- [ ] The FSDC variant used matches the function's structural characteristics per §6410.14.2 (scope declaration is DEFAULT; contract block used only when a trigger holds).
- [ ] Every FSDC tag line satisfies the anti-slop test of §6410.14.3 (non-trivial fact or declared void); no standalone `NOTE:` comments duplicate or extend FSDC content.
- [ ] No callables have been invented, extracted, or refactored solely to create FSDC surface area (§6410.14.4).
- [ ] If an End-of-File sentinel is used, it follows §7.1 syntax and is not treated as an SCP identifier.

If any check fails after deterministic correction, fail closed per §2300.

---

<a id="revision-history"></a>

## 15. Revision History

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
