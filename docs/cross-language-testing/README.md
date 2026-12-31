# AGBS Cross-Language Test Suite

**README version:** v0.1.4

Templates and completed reports for cross-language testing of the AGBS Structured Comment Protocol (SCP) and Targeted Troubleshooting Path (TTP), as defined in AGBS Section 6000. Part of the AGBS repo `docs/` subtree, alongside `philosophy/`, `summaries/`, and `reference/`.

---

## Directory Purpose

This directory holds:

- Blank templates for running the SCP and TTP cross-language test suites against a specific AI model, AGBS revision, or Coding RolePack revision.
- Completed test reports contributed by operators, under `completed/`, grouped by suite.
- The February 2026 cross-language campaign baseline (AGBS v0.2.0), under `baselines/`, which seeded the current taxonomy.
- Cross-run comparison write-ups and meta-analyses, under `analysis/`.
- Three CHANGELOGs tracking directory, SCP template, and TTP template version history separately.

Cross-language testing validates that an AI applying AGBS Section 6000 correctly handles SCP (and, in the TTP suite, TTP) across a wide range of programming languages, carrier families, and language purposes. Running the suites periodically or after AGBS revisions surfaces regressions and gaps in Section 6000.

---

## Subdirectory Layout

```
docs/cross-language-testing/
├── README.md                    (this document)
├── CHANGELOG.md                 (directory-level change history)
├── templates/                   (blank test suite templates and per-template CHANGELOGs)
│   └── archive/                 (superseded template versions, grouped by suite)
│       ├── SCP/
│       └── TTP/
├── baselines/                   (pre-current-template historical test runs and their spec snapshots)
├── completed/                   (filled-in test reports, grouped by suite)
│   ├── SCP/
│   └── TTP/
└── analysis/                    (cross-run comparison write-ups)
```

---

## What's in This Directory (Files)

| Path                                                        | Purpose                                                                                                                                           |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `README.md`                                                 | This document. Version tracked in `CHANGELOG.md`.                                                                                                 |
| `CHANGELOG.md`                                              | Directory-level change history. Tracks README versions, structural moves, CHANGELOG splits, and cross-cutting Planned Future Changes.             |
| `templates/AGBS_SCP_Cross-Language_Test_Suite__v<x.y.z>.md` | Blank SCP test suite template. Keep the latest version here.                                                                                      |
| `templates/AGBS_TTP_Cross-Language_Test_Suite__v<x.y.z>.md` | Blank TTP test suite template. Keep the latest version here.                                                                                      |
| `templates/CHANGELOG_SCP.md`                                | SCP template version history and SCP-specific Planned Future Changes.                                                                             |
| `templates/CHANGELOG_TTP.md`                                | TTP template version history and TTP-specific Planned Future Changes.                                                                             |
| `templates/archive/SCP/`                                    | Superseded SCP template versions, kept for historical reference. Not for active use; always run tests against the latest version in `templates/`. |
| `templates/archive/TTP/`                                    | Superseded TTP template versions. Same convention as `templates/archive/SCP/`.                                                                    |
| `baselines/`                                                | Historical campaigns that pre-date the current template schema. Each has its own README explaining provenance.                                    |
| `completed/SCP/` and `completed/TTP/`                       | Filled-in test reports, grouped by suite. See "Naming Convention" below.                                                                          |
| `analysis/`                                                 | Cross-run comparison write-ups and meta-analyses spanning multiple completed runs.                                                                |

---

## How the Tests Work

Both the SCP and TTP suites are organized into three tiers:

- **Main Suite:** always-run core coverage. About 34 languages (SCP) or 36 languages (TTP) representative of their purposes and carrier families. Running Main alone yields good signal about Section 6000's robustness.
- **Extra Suite:** optional deeper coverage. About 40 (SCP) or 56 (TTP) additional languages, including niche dialects, framework stress tests, and additional members of families already in Main.
- **Oddball:** optional. Languages where the protocol works technically but has no practical use case. Documented for stress-test completeness.

Extra and Oddball can be left blank with no loss of signal from the Main run.

The Main / Extra / Oddball split, the rationale for each language's placement, and planned future changes are tracked in `templates/CHANGELOG_SCP.md` (for the SCP suite) and `templates/CHANGELOG_TTP.md` (for the TTP suite). The TTP suite's tier assignments differ from SCP's in notable ways (G-code in Main under TTP but in Oddball under SCP, for instance); see `templates/CHANGELOG_TTP.md` for the full rationale.

---

## How to Run a Test

1. Pick the template you want to use (SCP or TTP) from `templates/`.
2. Copy the template. Create the containing folder per the naming convention below under `completed/SCP/` or `completed/TTP/`.
3. Fill in the Test Configuration block at the top of the template (date, AGBS or Coding RolePack version, AI model, scope).
4. For each language in the scope you're running, copy the per-language initializing prompt from Section 3 of the template, substitute the target language name, and run it against the AI model under test. Always start a fresh chat for each language; do not reuse a prior language's chat. See the template's §1 step 5 for the full rule and the rationale (same-session pattern-matching biases later outputs).
5. Paste the generated program into that language's fenced codebox. Add observations to the Notes sub-section as needed.
6. If a corrective follow-up prompt was needed, record both the original and the corrected output in the Notes area or in a nested "Corrected Output" sub-section (add one if useful).
7. Once per-language tests are done, run the meta-analysis prompt from Section 4 (SCP) or Section 6 (TTP) against the collected outputs and paste its results into the Meta-Analysis Results section.
8. If meta-analysis surfaces proposed AGBS edits, record them in the "Proposed AGBS Changes" section at the end of the template.
9. Write the per-run README for the folder (see "Per-Run README" below).
10. (Optional) Open a pull request to contribute the completed report back. See "Contributing" below.

---

## Naming Convention for Completed Tests

Directory structure:

```
completed/
  <SUITE>/
    <YYYY-MM-DD>__<SPEC-VERSION>__<AI-MODEL>/
      README.md
      AGBS_<SUITE>_Cross-Language_Test_Suite__v<x.y.z>.md
      Meta-Analysis_Report.md          (optional; include when the meta-analysis output is long enough that pasting it into §8 of the filled template would make the template unreadable)
      Summary.md                       (optional but recommended; one-page consolidated writeup of the run)
```

Where:

- `<SUITE>` is `SCP` or `TTP`. The parent folder carries the suite tag, so individual run folders do not repeat it.
- `<YYYY-MM-DD>` is the date of the test, in ISO format. Sorts chronologically.
- `<SPEC-VERSION>` is the AGBS or Coding RolePack version the test was run against. Examples: `AGBS-v1.0.0`, `CodingRolePack-v1.0.0`.
- `<AI-MODEL>` is the AI model and version. Examples: `GPT-5.2`, `Claude-Opus-4.7`, `Gemini-2.5-Pro`. Use hyphens, not spaces.
- Append `__MainOnly` to the directory name if only the Main tier was run. Omit if Main plus Extra or Oddball was run.

Double-underscores separate sections; single hyphens live inside each section. This matches the existing AGBS filename convention.

Examples:

```
completed/
  SCP/
    2026-12-21__AGBS-v1.0.0__GPT-5.2/
      README.md
      AGBS_SCP_Cross-Language_Test_Suite__v0.1.2.md

    2026-12-22__CodingRolePack-v1.0.0__Claude-Opus-4.7__MainOnly/
      README.md
      AGBS_SCP_Cross-Language_Test_Suite__v0.1.2.md

  TTP/
    2026-12-23__AGBS-v1.0.0__Gemini-2.5-Pro/
      README.md
      AGBS_TTP_Cross-Language_Test_Suite__v0.1.0.md
```

The template version in the filename reflects which version of the template was filled in; the directory name reflects what the test was run against.

---

## Per-Run README

Every completed-test folder MUST include a `README.md` summarizing the run. GitHub auto-renders it when a visitor opens the folder, which makes browsing `completed/SCP/` and `completed/TTP/` self-documenting. Keep it short; most of the data already lives in the filled-in template's Test Configuration block. A folder MAY also include `Meta-Analysis_Report.md` (the meta-analysis AI's output, carried as a separate file when it would bloat §8 of the filled template; in that case §8 A/B/C of the filled template should point readers at this file instead of pasting the output) and `Summary.md` (a one-page consolidated writeup that distills what the run produced, intended for anyone who wants the headline findings without reading the full filled template or the full meta-analysis).

Template (substitute suite name and fill in the fields):

```markdown
# SCP Cross-Language Test, <YYYY-MM-DD>

Filled-in report: [AGBS_SCP_Cross-Language_Test_Suite__v<x.y.z>.md](AGBS_SCP_Cross-Language_Test_Suite__v<x.y.z>.md)

## Test Configuration

- Test date(s): YYYY-MM-DD (write-up: YYYY-MM-DD if different)
- Spec tested against: AGBS v<x.y.z> (or Coding RolePack v<x.y.z>)
- AI model and version: <model name and version>
- Scope: Main / Main+Extra / Main+Extra+Oddball / Custom (list)
- Mode (TTP only): AI-picks / Operator-specifies / Mixed per language
- Operator: <your name or handle>

## Summary

(Two to four sentences: what was tested, any notable incidents, and what the meta-analysis surfaced if anything.)

## Proposed AGBS Changes

(None, or a bullet list of the "Proposed AGBS Changes" entries from the filled-in template. Mirror the template content, or link to the specific section if the list is long.)
```

Baselines pre-dating the current template schema use a longer README explaining their provenance; see existing `baselines/` entries for examples.

---

## Contributing Completed Tests

No formal PR policy yet. In the interim:

- Fork the repo, add your completed test under `completed/SCP/` or `completed/TTP/` following the naming convention above (with its per-run README), and open a pull request against the main branch.
- Not every test run needs to be contributed. Good candidates for upstreaming: tests against a new AI model, tests against a new AGBS or Coding RolePack version, tests that surfaced a Section 6000 gap, tests that reproduced or disproved a previously-reported gap.
- Routine repeat runs by the same operator against the same spec version with the same model don't need to be upstreamed.
- If a test's meta-analysis proposed AGBS edits (the template's "Proposed AGBS Changes" section populated), note that in the pull request description so maintainers can route it to the AGBS protocol change process.
- A formal CONTRIBUTING.md and issue templates may be added in the future.

---

## Change History

Three separate CHANGELOGs live in this directory:

- `CHANGELOG.md` for directory-level changes, including README versions, structural moves, and subdir layout.
- `templates/CHANGELOG_SCP.md` for the SCP Test Suite template.
- `templates/CHANGELOG_TTP.md` for the TTP Test Suite template.

Each template has its own version track so their release cadences can drift independently. Language reassignments between Main / Extra / Oddball tiers, prompt refinements, and template-specific Planned Future Changes are recorded in each template's CHANGELOG. Cross-cutting Planned Future Changes (e.g., repo-root CHANGELOG reorganization) live in the directory-level `CHANGELOG.md`.

---

## Related Resources

- AGBS Section 6000 (SCP and TTP) lives in `agbs.md` at the repo root, with a byte-identical canonical copy at `spec/agbs/`.
- The February 2026 cross-language campaign against AGBS v0.2.0, which seeded the current taxonomy and tier assignments, lives at `baselines/2026-02-12__SCP__AGBS-v0.2.0__ChatGPT/` with the exact AGBS v0.2.0 piton and paired manifest at `baselines/spec/` for byte-for-byte verification.
- `CHANGELOG.md`, `templates/CHANGELOG_SCP.md`, and `templates/CHANGELOG_TTP.md` in this directory cover directory-level, SCP template, and TTP template history respectively.

---

## Maintainer and Contact

File issues and discussion in the AGBS repo. Maintainer contact details and the repo-wide CONTRIBUTING guide (when it exists) are at the repo root.
