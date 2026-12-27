# CHANGELOG — Directory

Tracks directory-level changes in this folder: README version history, structural moves, CHANGELOG split events, and cross-cutting Planned Future Changes that don't belong to a specific template.

For template-specific version history, see:

- `CHANGELOG_SCP.md` — SCP Test Suite template.
- `CHANGELOG_TTP.md` — TTP Test Suite template.

---

## How This Document Works

- Latest change at the top.
- Each entry has a version, date, and short rationale.
- README has its own version track (semver-ish).
- Directory-level events (CHANGELOG splits, structural moves, new subdirectories) are logged as dated entries without a version number.
- Pre-release versions (v0.x.y) run while the directory is being iterated on in private. A bump to v1.0.0 marks the first commit to the public AGBS repo.

---

## Version History

### README — v0.1.2 — 2026-12-26

Updated `README.md` to reflect the move into `docs/cross-language-testing/` in the public AGBS repo. Specific changes:

- Added opening note that this directory is part of the AGBS repo `docs/` subtree alongside `philosophy/`, `summaries/`, and `reference/`.
- New "Subdirectory Layout" section introducing `templates/`, `baselines/`, `completed/`, and `analysis/`.
- File inventory table updated: templates and per-template CHANGELOGs moved to `templates/`; added rows for `baselines/`, `completed/`, and `analysis/`.
- "How the Tests Work" updated with current language counts from template-specific CHANGELOGs (~34 SCP Main, ~36 TTP Main).
- "How to Run a Test" steps 1-2 updated to reflect `templates/` and `completed/<SUITE>/` paths; added step 9 for the per-run README.
- "Naming Convention for Completed Tests" updated to the suite-grouped layout (`completed/SCP/` and `completed/TTP/`) with the suite tag dropped from individual run-folder names since the parent folder carries it.
- New "Per-Run README" section documenting the standardized per-run README shape and template.
- "Related Resources" section now points at concrete paths: the AGBS v0.2.0 campaign baseline at `baselines/2026-02-12__SCP__AGBS-v0.2.0__ChatGPT/` and its spec snapshot at `baselines/spec/`.
- "Change History" rewritten to point at the new `templates/CHANGELOG_SCP.md` and `templates/CHANGELOG_TTP.md` paths.

---

### README — v0.1.1 — 2026-12-21

Updated `README.md` to reflect the three-CHANGELOG directory structure introduced earlier the same day. Specific changes:

- Version header added at the top of the README.
- File inventory table updated to list `CHANGELOG.md`, `CHANGELOG_SCP.md`, and `CHANGELOG_TTP.md` separately, and to remove the "not yet created; planned" note from the TTP template row since it now exists.
- Section pointing readers to CHANGELOG for Main / Extra / Oddball rationale updated to point to the template-specific CHANGELOGs instead, with a brief note that TTP tier assignments differ from SCP's.
- Change History section rewritten to explain the split and its purpose (independent release cadences for the two templates).
- Related Resources list updated to reference all three CHANGELOGs.

---

### Directory event — 2026-12-21

**Split the single `CHANGELOG.md` into three CHANGELOGs after the TTP Test Suite template was created.**

- `CHANGELOG.md` (this document): directory-level changes only. Tracks README versions, structural moves, and cross-cutting Planned Future Changes.
- `CHANGELOG_SCP.md`: SCP Test Suite template version history, SCP-specific Planned Future Changes.
- `CHANGELOG_TTP.md`: TTP Test Suite template version history, TTP-specific Planned Future Changes.

Rationale: the SCP and TTP templates will likely drift to different release cadences over time. Splitting each into its own CHANGELOG makes per-template history easy to scan and avoids forcing the two templates' versioning into a single interleaved stream. The directory-level CHANGELOG keeps README and structural change tracking clean.

Prior to the split, this file held both SCP Test Suite history (v0.1.0, v0.1.1) and README history (v0.1.0). Those entries were migrated to `CHANGELOG_SCP.md` and remained here for README, respectively.

---

### README — v0.1.0 — 2026-12-21

Initial creation of `README.md` for this directory. Explains directory purpose, lists what files live here, documents how the SCP and TTP tests work at a high level, walks through running a test, specifies the naming convention for completed tests (`completed/<YYYY-MM-DD>__<SUITE>__<SPEC-VERSION>__<AI-MODEL>/`), notes the interim contribution workflow (no formal PR policy yet), and points to the CHANGELOGs for version history.

---

## Planned Future Changes

Captured here so they don't get lost between revisions. Not commitments.

- **Root-of-repo CHANGELOG hygiene (separate effort).** The AGBS repo root currently has one CHANGELOG tracking `agbs.md` only; `ukos.md` and `ekos.md` lack their own. Plan is to rename the existing root CHANGELOG to `CHANGELOG_AGBS.md` and create `CHANGELOG_UKOS.md` and `CHANGELOG_EKOS.md`, each backfilled from the respective protocol's version history. A repo-level `CHANGELOG.md` for repo-wide changes (new folders, structural moves, README updates) may also be useful; defer the decision until a clear need emerges. The root README should briefly explain where each CHANGELOG lives and what it tracks. Will be handled in its own chat session.
  (No cross-cutting Planned Future Changes beyond the repo-level item above. SCP-specific and TTP-specific Planned Future Changes live in `CHANGELOG_SCP.md` and `CHANGELOG_TTP.md` respectively.)
