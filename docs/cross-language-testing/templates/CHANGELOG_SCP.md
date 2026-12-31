# CHANGELOG — SCP Test Suite

Tracks changes to the AGBS SCP Cross-Language Test Suite template (`AGBS_SCP_Cross-Language_Test_Suite__v<x.y.z>.md`) in this directory, including its taxonomy, language assignments, prompt structure, and SCP-specific Planned Future Changes.

For the TTP test suite template, see `CHANGELOG_TTP.md`. For directory-level changes (README, structural moves), see `CHANGELOG.md`.

---

## How This Document Works

- Latest change at the top.
- Each entry has a version, date, and short rationale.
- Versioning is semver-ish:
  - MAJOR bump when the taxonomy itself restructures (e.g., splitting or merging top-level groupings, redefining what Main / Extra / Oddball mean).
  - MINOR bump when a language is added, removed, or moved between tiers (Main / Extra / Oddball).
  - PATCH bump for wording, typos, prompt refinements, or other non-structural edits.
- Pre-release versions (v0.x.y) run while the template is being iterated on in private. A bump to v1.0.0 marks the first commit to the public AGBS repo.

---

## Version History

### v0.1.4 — 2026-12-30

- Rewrote §1 step 5 to separate two concerns: session isolation (mandatory) from chat retention (optional). Old step 5: "Preferably, delete chats between tests to prevent pattern-matching by AI model." New step 5: "Always start a new chat for each language test; do not reuse a prior language's chat. Optionally delete completed chats once you no longer need them for reference; keeping them around is fine, reusing them is not." Operators may have logistics reasons to keep chat history around; what they cannot do is run multiple languages in the same chat.
- Bumped document version from v0.1.3 to v0.1.4. No changes to language assignments, taxonomy, Section 3 per-language prompt, Section 4 or 4.1 meta-analysis prompts, per-language entry structure, or ToC.

### v0.1.3 — 2026-12-28

- Stripped rule reiteration from §3 Per-Language Initializing Prompt. Items 3 through 7 of the old prompt (native carrier directive, hierarchical identifier form, ASCII discipline, PUA prohibition, fail-closed behavior) duplicated rules carried by the attached AGBS specification document. Including them in the prompt meant the AI was coached to comply, so clean outputs could not be distinguished from compliance driven by prompt reinforcement rather than by the specification's own clarity.
- The revised §3 prompt carries only task framing, a pointer to the attached specification, output format, and the notes request. Items 1, 2, 8, 9 of the old prompt are preserved (renumbered 1, 2, 3, 4). The prompt also no longer hardcodes "Section 6000" as the rule home, so both full-AGBS and Coding RolePack cycles work with the same wording.
- Added §2 Methodology Notes bullet documenting this choice, to prevent future operators from "fixing" the prompt by adding rule reiteration back in.
- Noted FSDC and TTP explicitly in §3 item 2 (alongside SCP), since outputs from v0.1.2 testing showed Claude applying FSDC `[SCOPE]` blocks and the prompt should acknowledge the full §6000 surface, not just SCP markers.
- Bumped document version from v0.1.2 to v0.1.3. No changes to language assignments, taxonomy, Section 4 or 4.1 meta-analysis prompts, per-language entry structure, or ToC.

### v0.1.2 — 2026-12-26

- Added §4.1 Supplementary Meta-Analysis Prompt for AGBS-vs-RolePack comparison cycles. The prompt asks the meta-analysis chat to classify any divergence between full-AGBS and RolePack outputs as (a) content coverage, (b) context handling, or (c) rule interpretation, so that a context-handling artifact of the long canonical does not get misread as a §6000 content gap.
- Scoped to comparison cycles only. Single-spec cycles (RolePack-only or full-AGBS-only) ignore §4.1; §4 alone remains sufficient. No branching logic needed in the per-language prompt or §4 itself.
- Bumped document version from v0.1.1 to v0.1.2. No changes to language assignments, taxonomy, Section 3 per-language prompt, Section 4 meta-analysis prompt, or per-language entry structure.
- Added new ToC entry for §4.1 under the existing §4 entry.
- Added §1 step 7 pointing readers at the per-run README convention documented in the directory README, so operators contributing tests back know to include the per-run README alongside the filled template.

### v0.1.1 — 2026-12-21

- Added full-depth Table of Contents entries for every language in Main, Extra, and Oddball tiers. Previous ToC stopped at section-level; new ToC nests through Suite → Section → Family → Language for direct navigation and to showcase coverage breadth at a glance. Language-level entries are unbold to keep structural hierarchy visually readable.
- Reordered the Oddball section (both ToC and document body) alphabetically: APL, FORTH, G-code, PostScript. Previous order followed collection history (G-code first, then FORTH, PostScript, APL). Alphabetical makes room for future additions and simplifies locating a specific entry.
- No changes to language assignments, taxonomy, prompts, or per-language entry structure.

### v0.1.0 — 2026-12-21

**Initial creation of the AGBS SCP cross-language test report template (`AGBS_SCP_Cross-Language_Test_Suite__v0.1.0.md`), based on AGBS v1.0.0 "Piton" (released December 2026).**

Generalized from the February 2026 v0.2.0 cross-language campaign writeup (`AGBS_SCP_Cross-Language_Tests__2026-02-12__Organized.md`), which tested ~51-52 languages against AGBS pre-release v0.2.0 and informed Section 6000 refinements that landed in v0.3.0 and the eventual v1.0.0 release.

**Taxonomy introduced:**

Three top-level groupings:

- **Main Suite** — always run. Representative languages across families and purposes; broad coverage with a manageable total. Running just the Main suite still yields good information about Section 6000's robustness.
- **Extra Suite** — fill in for deeper coverage. Optional per test cycle. Includes specialized dialects, niche but still-deployed languages, framework stress tests, and additional members of families already represented in Main.
- **Oddball** — languages where SCP works technically but no practical use case exists. Documented for stress-test completeness.

**Initial language assignments:**

**Main Suite (~34 languages):**

- General-Purpose
  - C-Family: C, C++, C#, Java
  - JVM: Kotlin, Scala, Clojure
  - Modern Systems: Rust, Go
  - Dynamic / Scripting: Python, Ruby, Lua
  - Functional: Haskell, Lisp (Common Lisp), Elixir
- Web Development
  - Markup + Styling: HTML, CSS
  - Scripting / Server: JavaScript, TypeScript, PHP
- Mobile / Desktop Native: Swift
- Data Science: MATLAB, Julia, R
- Database / Query: SQL
- Infrastructure, DevOps & Config
  - Shells: Shell Script
  - IaC: Dockerfile, Terraform (HCL)
  - Config: YAML
- Business / Enterprise: VBA
- Testing DSLs: Gherkin
- Industrial Controller: Ladder-Logic, Structured Text
- Historical (Still in Active Use): COBOL, Fortran, Assembly (x86_64), Ada

**Extra Suite (~40 languages):**

- General-Purpose
  - C-Family: Objective-C, D
  - JVM: Groovy
  - Modern Systems: Zig, Nim
  - Dynamic / Scripting: Perl, Tcl
  - Functional: OCaml, F#, Erlang, Scheme/Racket
  - Other: Smalltalk, Dart, VB.NET
- Web Development
  - Markup: SASS/SCSS, XML
- Mobile / Desktop Native: Delphi / Object Pascal
- Framework Stress Tests: PyQt6 (Simple), PyQt6 (Complex), Dart for Flutter, React (JSX), Vue SFC, SwiftUI, Jetpack Compose, Django templates
- Data Science: Octave, Mathematica, SAS
- Database / Query: T-SQL, PL-SQL, PL/pgSQL, GraphQL, Cypher, KQL
- Infrastructure, DevOps & Config
  - Shells: PowerShell, fish, Batch
  - IaC: Ansible, Kubernetes YAML, Nix
  - Config: TOML, JSON (with "no native comments" note)
- Business / Enterprise: ABAP, Apex, MUMPS/M
- Testing DSLs: Robot Framework, TLA+
- Industrial Controller: Function Block Diagram, Sequential Function Chart
- Historical: RPG, JCL, PL/I, ARM Assembly, 6502/Z80, SPARK

**Oddball:**

- G-code, FORTH, PostScript, APL (or J)

**Cross-references noted in the template:**

- Objective-C listed under C-Family (Extra) but also referenced from Mobile / Desktop Native, since it was the primary native language for iOS/macOS before Swift.
- Kotlin listed under JVM (Main) but also referenced from Mobile / Desktop Native, since it is the modern native language for Android.

**Rationale for selected judgment calls:**

- **Python in Main** despite SCP having originally been developed for and with Python during AGBS pre-release. Including Python in the Main suite lets other users test SCP in Python themselves rather than inheriting the earlier assumption that it would always pass.
- **MATLAB in Main, Octave in Extra.** Near-duplicates; MATLAB is the version actually deployed in industry.
- **VBA in Main.** SCP's benefits beyond TTP (intent articulation, structural consistency, AI-readability) apply to VBA regardless of its binary-container deployment model. Maintainers of large enterprise Excel workbooks can benefit.
- **Framework Stress Tests in Extra.** Answers a real question (does SCP survive heavy framework boilerplate), but running the base languages in Main already gives most of the signal. Framework tests are deeper coverage, not core.
- **Lisp in Functional under General-Purpose rather than in Historical.** Common Lisp is actively deployed in production systems today; "historical" would misclassify it.

---

## Planned Future Changes

Captured here so they don't get lost between revisions. Not commitments.

- **JSON may be added to the Config / Data Formats bucket in Extra** with an explicit "no native comments" caveat as an educational entry. Currently listed above with that caveat; may be split into its own subsection if the note grows. Note: JSON moved to Oddball in the TTP suite for similar reasons.
- **Revisit Main / Extra balance** after the first v1.0.0 Main-only test run. If Main consistently uncovers everything interesting, Extra can stay Extra. If running Main repeatedly reveals that certain Extra languages consistently flag issues Main misses, promote them.
