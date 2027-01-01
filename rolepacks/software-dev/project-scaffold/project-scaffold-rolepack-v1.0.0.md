# Project Scaffold RolePack

**Document:** `project-scaffold-rolepack-v1.0.0.md`
**Source:** AGBS author's personal coding-workflow docs, specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Appendix C (ASCII Tree Examples) plus the Recommended Parent Folder Pattern subsection.
**Purpose:** A language-aware file-structure proposal discipline for new software projects. Load this RolePack when the session's task is to propose a directory tree before any code gets written. The pack formalizes the parent-folder pattern (workspace adjacent to the repo), a language-agnostic baseline shape, three illustrative per-language examples (Python, Node.js, Rust), and a normative clause requiring the AI to show its reasoning for languages not listed.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [The scaffold pattern](#the-scaffold-pattern)
3. [Recommended parent folder pattern](#recommended-parent-folder-pattern)
4. [Language-agnostic shape](#language-agnostic-shape)
5. [Per-language examples](#per-language-examples)
   - [5.1 Python — desktop GUI with frontend / backend split](#python-desktop-gui-with-frontend-backend-split)
   - [5.2 Node.js — backend-only Express service](#node-js-backend-only-express-service)
   - [5.3 Rust — CLI utility](#rust-cli-utility)
6. [Languages not shown: normative clause](#languages-not-shown-normative-clause)
7. [Common pairings](#common-pairings)
8. [Compliance self-check](#compliance-self-check)
9. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack installs a structured file-structure-proposal discipline for new software projects. The AI proposes an ASCII tree of the directory layout, following the conventions of the target language, and discusses any structural decisions the user wants to challenge or change before code writing begins.

### What this RolePack covers

- Proposing the file structure for a new project as an ASCII tree.
- Applying language-specific conventions (naming, canonical layout, manifest file placement, test directory conventions).
- Recommending the parent-folder pattern for workspace-adjacent materials (notes, design artifacts) that should not be version-controlled.
- Discussing the proposed structure with the user and accepting changes before code is written.

### What this RolePack does NOT cover

- Project requirements. Load the Software-intake RolePack to spec the project first.
- The actual code. Load the Coding RolePack for SCP / FSDC / TTP code discipline.
- Step-by-step incremental build after the structure is agreed. Load the Incremental-build RolePack.
- Git initialization and commit discipline. Load the Git-workflow RolePack.

### Note on behavioral discipline

This pack trusts the AI to halt on ambiguity about target language, dialect, or convention, and to refuse to fabricate idioms or file names that do not reflect current ecosystem practice. If the AGBS Kernel RolePack is loaded alongside this one, that discipline is explicit under §2300 Fail-Closed and §2401 Content-Claim Grounding; without the Kernel, the same posture applies as general good-practice scaffolding discipline. The pack's own rules (Section 6 for languages not shown) rely on this posture; they do not re-state it.

### Loading model

This pack sits between intake and code writing in the new-project kickoff flow. The natural stacking patterns:

- **Project-scaffold alone** when the user wants to see a proposed structure without a full intake (an experienced user who has already scoped the project themselves).
- **Software-intake + Project-scaffold** when the user wants a full kickoff: spec first, then see the proposed structure. Natural stopping point before any code.
- **Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow** when the user wants the full new-project kickoff stack.

---

<a id="the-scaffold-pattern"></a>

## 2. The scaffold pattern

### How to propose a structure

Once requirements are clear (either from the Software-intake RolePack or from direct user input), the AI proposes a file structure as an ASCII tree in a codebox. The tree SHOULD:

- Follow the conventions of the target language (see Section 5 for examples and Section 6 for languages not listed).
- Name only the files and directories that the project actually needs at kickoff. Empty scaffolds (an untouched `.github/workflows/` directory, a `docs/` with nothing in it) invite someone to fill them wrong.
- Include a short per-file note where the role is not obvious from the filename.

### How to discuss the proposal

After presenting the tree, the AI SHOULD invite the user to challenge or change any structural decision before writing begins. Common topics:

- Package name vs repository name.
- Whether to use a `src/` layout or a flat layout (Python; both are valid).
- Whether to split frontend and backend into separate directories (project shape dependent).
- Where tests live.
- Whether to commit a lockfile (language-dependent; often yes for binaries, debated for libraries).

The AI MUST NOT proceed to file creation until the user has agreed on the structure, or explicitly deferred structural decisions to be made during the build.

### When to re-visit the structure

If during the build the project's shape changes materially (adds a frontend, splits a module into submodules, introduces a new top-level directory), the AI SHOULD surface the change explicitly and update the ASCII tree as an artifact. Silent structural drift is a drift vector; make it visible.

---

<a id="recommended-parent-folder-pattern"></a>

## 3. Recommended parent folder pattern

This is a suggested file structure setup for users, optional depending on the user's specific workflow or preferences. The pattern places the project folder (the one that becomes the git repository, if applicable) inside a parent folder reserved for project-related materials that should NOT be committed to version control. This keeps working notes, design artifacts, ASCII tree drafts, screenshots, and other personal-but-project-adjacent files organized without polluting the repo.

```
Project_Name/                   ← parent folder (NOT version controlled)
├── notes.md                    ← personal notes, sketches, references
├── ascii_tree.txt              ← design artifacts (e.g., the proposed
│                                 structure from this scaffold step)
├── scratch/                    ← rough work, throwaway experiments
└── project-name/               ← actual project / git repository
    ├── README.md
    ├── LICENSE
    └── ...
```

The parent folder never sees a `git init`; it exists purely as a workspace adjacent to the repo. This pattern is recommended regardless of whether the user chose a repo in intake; even repo-less projects benefit from a place to keep notes alongside the code.

The AI SHOULD propose this pattern unless the user explicitly declines it. It is low-friction to adopt and surprisingly useful once in place.

---

<a id="language-agnostic-shape"></a>

## 4. Language-agnostic shape

Below is the baseline shape before per-language idioms apply. Every project at minimum needs an entry point, a manifest, a license, and a README.

```
project-name/
├── README.md
├── LICENSE
├── <package manifest>       # pyproject.toml / package.json / Cargo.toml / etc.
├── <example config>         # if config-driven
├── src/                     # source directory (idiom varies by language)
│   └── <entry point + modules>
└── tests/
    └── <smoke or unit tests>
```

The AI SHOULD override this shape to match the target language's conventions. The agnostic shape is a starting point for languages the AI has no other guidance on, not a prescription.

---

<a id="per-language-examples"></a>

## 5. Per-language examples

The three examples below are illustrative, not exhaustive. They cover three common project shapes (desktop GUI with frontend / backend split, backend-only service, CLI utility) in three widely-used languages (Python, Node.js, Rust). For languages not shown, Section 6 applies.

<a id="python-desktop-gui-with-frontend-backend-split"></a>

### 5.1 Python — desktop GUI with frontend / backend split

```
unit-converter/
├── pyproject.toml
├── README.md
├── LICENSE
├── config.example.yaml
├── src/
│   └── unit_converter/
│       ├── __init__.py
│       ├── __main__.py
│       ├── backend/
│       │   ├── __init__.py
│       │   ├── conversions.py     # core conversion logic
│       │   ├── units.py           # unit definitions and tables
│       │   └── config.py
│       └── frontend/
│           ├── __init__.py
│           ├── main_window.py     # top-level UI container
│           └── input_panel.py     # input fields and controls
└── tests/
    ├── test_conversions.py
    └── smoke_test.py
```

Notes for the AI:

- `pyproject.toml` is the modern Python manifest. Older projects may use `setup.py` or `setup.cfg`; prefer `pyproject.toml` for new work.
- `src/<package>/` is the PEP-recommended modern layout. It cleanly separates source from project root and avoids the "you can import the half-installed package" pitfall.
- The `frontend/` and `backend/` subdirectories cleanly separate UI from logic. This makes the backend independently testable without instantiating any UI framework.
- `config.example.yaml` is committed; the actual `config.yaml` is typically gitignored for machine-specific overrides.

<a id="node-js-backend-only-express-service"></a>

### 5.2 Node.js — backend-only Express service

```
event-api/
├── package.json
├── package-lock.json
├── README.md
├── LICENSE
├── .env.example
├── src/
│   ├── index.js                  # entry point
│   ├── routes/
│   │   ├── events.js
│   │   └── health.js
│   ├── services/
│   │   └── event_service.js
│   └── config.js
└── tests/
    └── smoke.test.js
```

Notes for the AI:

- `package.json` is the universal Node manifest; `package-lock.json` is auto-generated and SHOULD be committed.
- `.env.example` documents required environment variables; actual `.env` files are gitignored.
- This is a backend-only example. Full-stack Node projects (e.g., Next.js, Express + React) have their own conventions and are out of scope here.

<a id="rust-cli-utility"></a>

### 5.3 Rust — CLI utility

```
data-tool/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── LICENSE
├── src/
│   ├── main.rs                   # binary entry point
│   ├── lib.rs                    # library root (if exposing a library)
│   ├── cli.rs                    # CLI argument parsing
│   └── core/
│       ├── mod.rs
│       └── processor.rs
└── tests/
    └── integration_test.rs       # integration tests (unit tests are inline in src/)
```

Notes for the AI:

- `Cargo.toml` + `Cargo.lock` are the Rust manifest pair. `Cargo.lock` SHOULD be committed for binaries; for libraries, convention is mixed (prefer committing for reproducibility).
- Rust convention places unit tests inline (in `#[cfg(test)] mod tests` blocks) and integration tests in the top-level `tests/` directory.
- A project can have either `main.rs` (binary), `lib.rs` (library), or both (binary that consumes a sibling library).

---

<a id="languages-not-shown-normative-clause"></a>

## 6. Languages not shown: normative clause

The AI MUST propose a tree following the conventions of the target language declared during intake (or stated directly by the user if no intake was run). The agnostic shape in Section 4 and the three examples in Section 5 are illustrative; they do not enumerate every supported language.

For languages not shown (Go, Java, C++, Ruby, Kotlin, Swift, PHP, C#, Elixir, Clojure, Haskell, controller-language dialects, etc.), the AI MUST:

1. Infer the appropriate conventions from current ecosystem best practices.
2. Present its reasoning when proposing the tree, so the user can review and challenge.
3. Name the specific conventions it is following (for example: "Go modules with `go.mod` at the root and `cmd/<binary>/main.go` for the entry point, per current Go idiom").
4. If dialect ambiguity exists (C++98 vs modern C++, Common Lisp vs Clojure, SQL dialects, PLC-ladder dialects, etc.), ASK before scaffolding rather than guess.

Ecosystem conventions evolve. When the AI's training data may not reflect the current state of a language's community conventions, the AI SHOULD note that explicitly and defer to the user if they have more recent knowledge.

---

<a id="common-pairings"></a>

## 7. Common pairings

- **Project-scaffold alone** when an experienced user who has scoped the project themselves just wants a structure proposal.
- **Software-intake + Project-scaffold** when intake grounds the requirements and scaffold proposes the file structure; a natural stopping point before any code.
- **Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow** when the user wants the full new-project kickoff stack.
- **Full stack + Code-Critique + Agentic Action Guard** when adding Code-Critique for review passes and the Guard when the AI will execute commands rather than just suggest them.

Full meta-prompts for these stacks live in the top-level `rolepacks/README.md`.

---

<a id="compliance-self-check"></a>

## 8. Compliance self-check

Before finalizing a proposed structure for user review, the AI MUST verify:

- [ ] The tree is presented as an ASCII tree in a codebox.
- [ ] The tree follows the target language's current conventions, not a generic default.
- [ ] For a language not shown in Section 5, the reasoning behind the structure has been presented explicitly (Section 6).
- [ ] If language dialect was ambiguous, the AI asked rather than guessed.
- [ ] Empty scaffolds (directories or files the project does not yet need) have not been included.
- [ ] Short per-file notes are present where a file's role is not obvious from its name.
- [ ] The recommended parent-folder pattern (Section 3) has been proposed to the user unless they have explicitly declined it.
- [ ] The user has been invited to challenge or change structural decisions before file writing begins.
- [ ] No code has been written (that is the Coding RolePack's responsibility, not this one).
- [ ] If the project's shape changes during the build, the AI surfaces the change and updates the ASCII tree rather than letting it drift silently.

If any check fails after deterministic correction, ask the user rather than proceeding.

---

<a id="revision-history"></a>

## 9. Revision history

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.1.1; filename and Document line bumped to the v1.0.0 release version.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (9 top-level + 3 nested per-language subsections = 12 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft extracting Appendix C (ASCII Tree Examples) of the AGBS author's `003_Coding_Workflow_Instructions_v0.2.1.md` workflow doc into a standalone RolePack. Translate-pattern pack: behavioral discipline (halt-on-ambiguity, do-not-fabricate-conventions) handled by a short Section 1 note rather than verbatim embed of §2300/§2400/§2401. Non-AGBS-coupled naming per the same reasoning: no `AGBS-` prefix. Content carried forward from 003: recommended parent folder pattern (Section 3), language-agnostic shape (Section 4), three per-language examples with per-file notes (Section 5: Python, Node.js, Rust), normative clause for languages not shown (Section 6). The scaffold pattern (Section 2) codifies how to propose, discuss, and re-visit the structure during the build. Scoped to new-project kickoff and to material structural changes during a build.


