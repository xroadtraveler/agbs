# CHANGELOG — TTP Test Suite

Tracks changes to the AGBS TTP Cross-Language Test Suite template (`AGBS_TTP_Cross-Language_Test_Suite__v<x.y.z>.md`) in this directory, including its taxonomy, language assignments, prompt structure, Standard-Mistake Catalog, and TTP-specific Planned Future Changes.

For the SCP test suite template, see `CHANGELOG_SCP.md`. For directory-level changes (README, structural moves), see `CHANGELOG.md`.

---

## How This Document Works

- Latest change at the top.
- Each entry has a version, date, and short rationale.
- Versioning is semver-ish:
  - MAJOR bump when the taxonomy itself restructures, the Standard-Mistake Catalog is restructured, or Main / Extra / Oddball definitions change substantially.
  - MINOR bump when a language is added, removed, or moved between tiers; when a mistake type is added, removed, or substantially reworded; or when operator-specifies mode is added or removed as an option.
  - PATCH bump for wording, typos, prompt refinements, or other non-structural edits.
- Pre-release versions (v0.x.y) run while the template is being iterated on in private. A bump to v1.0.0 marks the first commit to the public AGBS repo.

---

## Version History

### v0.1.0 — 2026-12-21

**Initial creation of the AGBS TTP cross-language test report template (`AGBS_TTP_Cross-Language_Test_Suite__v0.1.0.md`), based on AGBS v1.0.0 "Piton" (released December 2026).**

Companion to the SCP test suite template. Shares the same Main / Extra / Oddball tier taxonomy with TTP-specific adjustments based on where TTP delivers real value in day-to-day maintenance, rather than where SCP is most useful for intent articulation.

**Standard-Mistake Catalog introduced:**

Five mistake types, chosen to span different TTP targeting depths and to be expressible in nearly every language in the suite:

- **M1** — Off-by-one in loop boundary. Local block, single-token fix.
- **M2** — Missing input validation at function entry. Local block insert at method start.
- **M3** — Wrong variable referenced in an expression. Local block, single-token fix.
- **M4** — Incorrect comparison operator. Local block, single-character fix.
- **M5** — Missing early return or fail-safe. Local block insert near method start.

Deliberately excluded from the catalog: resource leaks (don't apply uniformly across GC and non-GC languages), null/nil dereferences (don't apply to languages without null like Haskell or Rust proper), and syntax errors (caught by compilers before TTP matters).

**Two prompt modes introduced:**

- **AI-picks (default).** AI chooses one M-number from the catalog per language and announces its choice at the top of its output. Simplest operator workflow.
- **Operator-specifies.** Operator substitutes a specific M-number in the prompt per language. Used when testing a specific mistake pattern against specific languages, or for focused Section 6500 studies.

Both modes can be mixed within a single test run.

**Per-language entry format:** two fenced codeboxes per language (one for the SCP-annotated program with embedded mistake, one for the TTP proposal), plus a Notes sub-section for M-number tracking and observations.

**Notable differences from the SCP suite taxonomy:**

- **G-code promoted from Oddball to Main.** TTP was literally designed around G-code troubleshooting workflows (CNC programming, Vericut simulation, post-processor debugging). Testing TTP against G-code is arguably the single most important use case in the TTP suite. Explicit caveat in §7.10: you would almost certainly never have SCP-annotated G-code to work with in real life (hence Oddball for SCP); but TTP's origin story makes G-code a first-class Main entry here.
- **HTML, CSS, YAML, Gherkin, Structured Text demoted from Main to Extra.** All work with TTP, but their changes tend to be "set this value" or "add this element" rather than "target this deepest necessary scope." Less representative of TTP's core value.
- **ABAP, MUMPS/M, Apex promoted from Extra to Main.** Large enterprise codebases where targeted maintenance of specific methods is the primary workload. Exactly TTP's use case.
- **JSON demoted from Extra to Oddball.** Already has no native comments for SCP; also has no meaningful targeting depth for TTP beyond "change this value."

**Main Suite (36 languages):** all SCP Main minus HTML, CSS, YAML, Gherkin, Structured Text; plus ABAP, MUMPS/M, Apex, G-code.

**Extra Suite (56 languages):** all SCP Extra minus ABAP, MUMPS/M, Apex; plus HTML, CSS, YAML, Gherkin, Structured Text.

**Oddball (4 languages):** APL, FORTH, JSON, PostScript. Alphabetical.

- §1 "How to Use This Template" includes a closing step (step 7) pointing readers at the per-run README convention documented in the directory README.

---

## Planned Future Changes

Captured here so they don't get lost between revisions. Not commitments.

- **Full-depth ToC entries.** Current template has a section-level ToC only. After first validation that the template structure holds up under real use, add full-depth ToC entries like the SCP suite has (v0.1.1 bump).
- **Evaluate the Standard-Mistake Catalog** after the first few test runs. If certain M-numbers prove under-informative across languages, replace or refine them. Possible additions worth evaluating: concurrency bugs (race conditions, deadlock risk), memory ordering in low-level languages, pattern-match exhaustiveness in functional languages.
- **Operator-specifies mode usage patterns.** Watch whether operators use operator-specifies mode preferentially for certain languages (e.g., always M2 for languages with weak input-validation culture). If a pattern emerges, consider documenting recommended operator-specifies assignments as a reference table.
- **Cross-template meta-analysis.** Eventually, meta-analysis should compare TTP results against SCP results for the same language on the same AI model. If the meta-analysis prompt proves insufficient for cross-template comparison, add a dedicated cross-template meta-analysis section or prompt.
