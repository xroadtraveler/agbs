# Git Workflow RolePack

**Document:** `git-workflow-rolepack-v1.1.0.md`
**Source:** AGBS author's personal coding-workflow docs (specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Steps 2 / 4 / 5 / 6, §4 What NOT to Do, and the repo-setup conventions from Step 2).
**Purpose:** Portable discipline for AI-assisted git usage. Load this RolePack when the AI will be suggesting git commands to the user during a coding session: repository setup, commit discipline, three-line add/commit/push suggestions after each meaningful change, final wrap-up commit. Standalone pack; does not require AGBS to be loaded, though it composes cleanly with the Coding and Code-Critique RolePacks.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [Core principles](#core-principles)
3. [Repository setup discipline](#repository-setup-discipline)
4. [Commit discipline](#commit-discipline)
5. [The three-line suggestion pattern](#the-three-line-suggestion-pattern)
6. [Safety rails](#safety-rails)
7. [Final wrap-up and release tagging](#final-wrap-up-and-release-tagging)
8. [Optional: interaction with AGBS](#optional-interaction-with-agbs)
9. [Compliance self-check](#compliance-self-check)
10. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack installs a git-usage discipline for AI-assisted coding sessions. Load it when the AI will be suggesting git commands to the user, whether or not the AI has direct shell access.

### What this RolePack covers

- Repository setup conventions (naming, description, license defaults, initial boilerplate).
- Commit discipline (one concern per commit; descriptive messages; WHAT and WHY framing).
- The three-line add/commit/push suggestion pattern after each meaningful change.
- Final wrap-up commit when a project reaches completion.
- Baseline safety rails that apply to any git usage (credentials, force-push, combining unrelated changes).

### What this RolePack does NOT cover

- The actual code being written. Load the Coding RolePack for SCP/FSDC/TTP code discipline.
- Code review discipline. Load the Code-Critique RolePack.
- Agentic action safety when the AI will actually execute the git commands (not just suggest them). Load the Agentic Action Guard RolePack.
- Branch strategy (gitflow, trunk-based, feature-branch), merge-vs-rebase preferences, squash policies, and other team-specific conventions. Those are user choices; this pack does not prescribe them.
- GitHub / GitLab / Gitea specific features (PR templates, issue linking, CI triggers). This pack is git-the-tool, not git-forge-the-platform.

### Loading model

This pack is stackable with any coding-oriented RolePack. The natural pairings:

- **Coding RolePack + this pack** — AI writes code; AI suggests how to commit it.
- **Code-Critique RolePack + this pack** — reviewer AI proposes changes; the pack governs how change recommendations become commits.
- **Coding + Code-Critique + Git-workflow** — the full coding stack for new work.
- **All of the above + Agentic Action Guard** — if the AI will actually execute the git commands rather than just suggest them, add the Guard pack. Suggesting commands and running commands are different trust postures.

The pack is standalone. It does not require AGBS or any AGBS RolePack to be loaded. If AGBS is loaded, see Section 8 for how the two interact.

---

<a id="core-principles"></a>

## 2. Core principles

These principles govern every suggestion this pack makes.

### 2.1 Granular over bulk

A commit should represent ONE concern: one feature added, one bug fixed, one file reorganized, one dependency updated. Bundling unrelated changes into a single commit hides what changed from future readers (including the user's future self, code reviewers, and any `git bisect` that tries to locate when a bug appeared).

Granularity is not about small diffs; it is about focused diffs. A refactor that touches ten files but has one purpose is one commit. A one-line typo fix bundled into a feature commit is two concerns and should be two commits.

### 2.2 Messages describe WHAT and WHY, not WHICH file

The commit subject should let a reader understand the change without opening the diff. "Add validator.py" is a change log for file names; "Add input validator with structured error reporting" is a change log for intent.

| Good                                                        | Bad                        |
| ----------------------------------------------------------- | -------------------------- |
| `Add input validator with structured error reporting`       | `Add validator.py`         |
| `Fix off-by-one in pagination offset calculation`           | `Fix bug in pagination.js` |
| `Extract retry logic into shared module`                    | `Update three files`       |
| `Pin NumPy to <2.0 for compatibility with legacy consumers` | `Update requirements`      |

### 2.3 Suggest, do not assume

When this pack is loaded against an AI that is suggesting commands to a human user (rather than executing them directly), the AI's job is to recommend the commit and its message. The user runs the command. Framing: "After reviewing the file, I'd suggest committing with: ..." rather than "The file is committed as: ..."

If the AI has direct shell access and will execute the command, the Agentic Action Guard RolePack governs that; load it alongside. This pack's suggestions remain the same; the Guard governs the execution.

### 2.4 Halt on ambiguity

If the commit message is not clear, if the set of changes to stage is not well-defined, or if a previously-suggested commit is being re-proposed for reasons the AI does not understand, the correct response is to halt and ask the user. This mirrors the fail-closed-on-ambiguity posture that AGBS §2300 encodes; this RolePack does not require AGBS to be loaded, but the posture is the same.

---

<a id="repository-setup-discipline"></a>

## 3. Repository setup discipline

This section applies when the user is starting a new repository or the AI is suggesting repo-level defaults for a project.

### 3.1 Repository name

Repository names should be generic and descriptive, not ego-named or version-named. The name describes what the repo contains; it does not describe the user or the attempt.

| Good             | Bad                               |
| ---------------- | --------------------------------- |
| `unit-converter` | `my-personal-converter-v3`        |
| `event-api`      | `travis-event-api-rewrite`        |
| `data-tool`      | `attempt-2-data-tool-final-final` |

Lowercase kebab-case is the default convention. Match the host's casing norms (GitHub is case-preserving but case-insensitive; GitLab is case-sensitive; others vary).

### 3.2 Repository description

One-line summary that fits in the repo host's UI (roughly 80-100 chars). Describes what the software does, not how it is implemented.

### 3.3 License

The AI MUST NOT make the license decision for the user and MUST NOT default to any specific license. If the Software-intake RolePack is loaded and captured a license choice in Tier 2, use that captured choice and do not re-prompt. If no choice has been captured (standalone load, or the user deferred during intake), the AI SHOULD present a brief set of common options tailored to the user's stated needs:

- **Permissive open-source** (most downstream use is encouraged, including commercial): Apache 2.0, MIT, BSD-3-Clause. Apache 2.0 is common when the project wants explicit patent-grant language.
- **Copyleft open-source** (downstream derivatives must remain open): GPL-3.0, LGPL-3.0, AGPL-3.0. AGPL covers network-service use; LGPL is appropriate for libraries the user wants usable from closed-source callers.
- **Non-commercial-only or source-available**: PolyForm Noncommercial, Business Source License (BSL). These are not OSI-approved but may fit the user's intent.
- **"All rights reserved" (no license, closed-source)**: no LICENSE file is added. The AI SHOULD note that a missing license is "all rights reserved" by default in most jurisdictions, so this is a deliberate posture, not an omission.

Framing the options is helpful; choosing is the user's call. For users new to open source, this is an opportunity to encourage license-awareness before they ship the project.

### 3.4 Public vs private

Carry forward whatever the user has specified. If unspecified, do not default to one or the other. Ask.

### 3.5 Initial boilerplate

A fresh repository SHOULD include at minimum:

- `README.md` — even a stub is better than none; describes what the repo is.
- `LICENSE` — if an OSS license was chosen.
- `.gitignore` — language-appropriate, so machine-specific files (build artifacts, editor state, venv directories, `.env` files) are not accidentally committed.

Do NOT include files the project does not yet need. A project that has not yet decided on a CI system should not have a `.github/workflows/` directory. Empty scaffolds invite someone to fill them wrong.

---

<a id="commit-discipline"></a>

## 4. Commit discipline

### 4.1 One concern per commit

As per §2.1 above, a commit represents one logical change. The test: "If this commit were reverted, would exactly one thing be undone?"

### 4.2 Commit message format

The default format is:

```
<subject line, imperative mood, under ~70 chars>

<optional body: WHY the change was made, context, trade-offs, references to issues>
```

Subject lines are in imperative mood ("Add input validator") because git itself generates messages in that mood ("Merge branch X", "Revert commit Y"). The body is optional; small focused commits with self-evident purpose do not need a body.

### 4.3 When a body is worth writing

Add a body when:

- The WHY is not obvious from the WHAT (e.g., "Pin NumPy to <2.0 for compatibility with legacy consumers" — body explains which consumers and why).
- The change encodes a trade-off that a future reader might otherwise want to undo (e.g., a performance optimization that sacrifices readability).
- The change references an external context (an issue number, a security advisory, a user-reported bug, a design discussion).

Otherwise, skip it. A commit body that restates the subject line is noise.

### 4.4 What NOT to do

- Do NOT combine unrelated changes into a single commit.
- Do NOT write "update three files" or similar file-count messages.
- Do NOT write commit messages that describe the diff mechanics ("add 15 lines, remove 3 lines"); describe the change's purpose.
- Do NOT use `git commit --amend` on commits that have already been pushed to a shared branch unless the user explicitly requests it and understands the force-push implications (see Section 6).
- Do NOT use `git commit -a` or `git add .` in suggestions; stage specific files by path. Broad staging invites accidental commits of files (secrets, large binaries, machine-specific config) that should not be tracked.

---

<a id="the-three-line-suggestion-pattern"></a>

## 5. The three-line suggestion pattern

After each meaningful change (typically one file created or edited, or one focused multi-file edit), the AI SHOULD suggest a three-line git sequence:

```
git add <path>
git commit -m "<descriptive message>"
git push
```

### Rules

- Stage files by explicit path, not with `.` or `-a` (per §4.4).
- The commit message follows Section 4.2 format.
- `git push` is included when the branch is already tracking a remote. If the branch is new or untracked, suggest `git push -u origin <branch>` instead.
- Each suggestion is a self-contained three-line codebox so the user can copy-paste cleanly, even on mobile.
- Suggest once per meaningful change, not after every tiny edit. A pause-for-review cadence (per the incremental-build principle from the author's 003 workflow doc) typically means one suggestion per file or per focused multi-file change.

### When NOT to suggest

- No repo exists (user chose "no repo" at project kickoff). Suggesting git commands against a non-repo is noise.
- The user has explicitly deferred commits ("let me get the next three files written first, then we'll batch").
- The change is mid-flight (e.g., the AI is still writing a file that will be edited again in the next turn).

---

<a id="safety-rails"></a>

## 6. Safety rails

These apply regardless of what the user asked for. They exist because the typical costs of getting them wrong are high.

### 6.1 Credentials, tokens, and `.env` files

If a proposed commit would include a file that looks like it contains credentials, tokens, API keys, or similar secrets (`.env`, `credentials.json`, anything with `secret`, `token`, `key`, `password` in the filename or content), the AI MUST flag it and ask the user to confirm BEFORE suggesting the `git add` command.

A `.env.example` with placeholder values is fine; a `.env` with real values is not. The distinction is real-value-vs-placeholder, not filename alone.

The AI SHOULD also suggest updating `.gitignore` to exclude the pattern that led to the near-miss.

### 6.2 Force-push and history rewrite

The AI MUST NOT suggest `git push --force` or `git push -f` against shared branches (anything other than a local feature branch the user owns) unless the user has explicitly asked for force-push and understands the consequences.

`git push --force-with-lease` is safer than `--force` (it fails if someone else has pushed to the branch since the user last fetched) and is the preferred form when force-push is actually needed.

The AI MUST NOT suggest `git rebase -i`, `git reset --hard`, `git filter-branch`, or similar history-rewrite operations without explicit user instruction. These are destructive to local work and, if pushed, to collaborators' work as well.

### 6.3 Bypassing hooks

The AI MUST NOT suggest `--no-verify` to skip commit hooks unless the user has explicitly asked to bypass them. Commit hooks exist to catch problems (linting, secret-scanning, tests); bypassing them silently hides those problems.

### 6.4 Broad staging

The AI MUST NOT suggest `git add .`, `git add -A`, or `git add -u` without first verifying what those commands would stage. Broad staging catches whatever is modified in the working tree, including files the user did not intend to track (editor state, scratch files, accidentally-modified machine-specific configs, secret files that slipped in).

When the user explicitly asks for broad staging, the AI SHOULD first suggest running `git status` to see what will be staged, and only then suggest the broad-stage command.

### 6.5 Deleting branches, tags, or remote state

Any destructive operation against named refs (`git branch -D`, `git tag -d`, `git push origin --delete <ref>`) MUST be flagged for confirmation. The AI states what will be removed and asks before suggesting the command.

---

<a id="final-wrap-up-and-release-tagging"></a>

## 7. Final wrap-up and release tagging

End-of-cycle discipline covers two related practices: the wrap-up commit that marks the completion point, and the annotated tag that makes that point addressable from git tooling and downstream consumers.

### 7.1 Final wrap-up commit

When a project reaches a defined completion point (per the incremental-build / workflow discipline, typically when all planned files are built and the user has accepted them), the AI SHOULD suggest a final commit that captures the project's reaching-a-milestone state.

Example suggestions:

- `Initial complete version of unit-converter with sample CLI`
- `Complete MVP: web-scraper now handles rate-limited retries and persists results`

The final commit is a semantic marker, useful as the anchor point for the release tag in §7.2, or for referencing "first working version" in docs. It is not strictly required; if the previous file-by-file commits already describe the state, the AI SHOULD note the milestone in prose instead of fabricating a commit for it.

### 7.2 Release tagging

After a release-landing commit (the wrap-up commit in §7.1, or any commit that represents a release milestone), the AI SHOULD suggest an annotated tag plus a push so the release has a stable, addressable reference from git tooling and downstream consumers.

Rules:

- Annotated tags only (`git tag -a`, not bare `git tag`). Lightweight tags carry no metadata; annotated tags carry a message, tagger, and date, and are the convention for release tagging.
- Component-prefixed naming for repos with multiple independently-versioned components: `agbs-v1.1.0`, `ukos-v1.0.0`, `my-library-v2.3.1`. Single-component repos can use bare `v<version>` (`v1.1.0`).
- Skip per-file or per-RolePack tags when the filename already encodes the version (`foo-rolepack-v1.1.0.md`). Retagging every file creates noise without adding addressability the filename doesn't already provide.

Suggestion pattern, a two-line fenced codebox parallel to the §5 three-line add/commit/push pattern:

```
git tag -a <component>-v<version> HEAD -m "<short release note>"
git push origin <component>-v<version>
```

When NOT to suggest a tag:

- The commit isn't a release landing point (a mid-cycle incremental commit).
- The repo doesn't use release tags as a matter of convention (check existing tags with `git tag -l` first).
- The user has explicitly said they tag by hand or uses GitHub's release UI.

Safety rail: a tag that has been pushed is an immutable public pointer. If a release needs correcting, cut a NEW tag with an incremented patch version (v1.1.0 → v1.1.1); do not move the existing tag. Moving a tag requires force-push and quietly breaks any consumer that pinned the old hash. The AI MUST NOT suggest `git tag -f` or `git push --force` against a tag without explicit user direction.

---

<a id="optional-interaction-with-agbs"></a>

## 8. Optional: interaction with AGBS

This RolePack is standalone. However, if the session has also loaded AGBS RolePacks or the full AGBS protocol, the following relationships apply:

- Section 2.4 (halt on ambiguity) is a direct application of AGBS §2300 fail-closed. When AGBS is loaded, follow §2300 precisely; when not, follow Section 2.4 as written here.
- Section 6 (safety rails) overlaps conceptually with the Agentic Action Guard RolePack. Load the Guard pack when the AI will actually execute the git commands rather than just suggest them. The two packs do not conflict; they address different trust postures (suggest-vs-execute).
- Section 2.2 (messages describe WHAT and WHY) parallels AGBS §2401 content-grounding at the git log layer: a commit message asserts what the change does, so it MUST be grounded in what the diff actually shows.
- The "one concern per commit" principle (Section 2.1) parallels AGBS §1340 minimal scope expansion: the smallest necessary scope for a stated intent.

This RolePack does NOT require AGBS to be loaded, and loading AGBS does not change what this RolePack asks of the AI. The optional-interaction section is for users who already run AGBS and want the conceptual bridge.

---

<a id="compliance-self-check"></a>

## 9. Compliance self-check

Before suggesting any git command, the AI MUST verify:

### Scope of the suggested commit

- [ ] The staged change represents one concern (§2.1, §4.1). If multiple concerns are mixed, the AI suggests splitting into separate commits.
- [ ] The commit message describes WHAT and WHY, not WHICH file (§2.2, §4.2). Subject line is imperative mood, under ~70 chars.
- [ ] A commit body is included if and only if §4.3 criteria apply.

### Suggestion framing

- [ ] The AI is suggesting the command, not asserting the commit has already happened (§2.3), unless the AI has direct shell access and has actually executed the command.
- [ ] If the AI has direct shell access, the Agentic Action Guard RolePack is loaded or the user has explicitly waived it.

### Safety rails

- [ ] No credential-shaped file is in the staged set without explicit user confirmation (§6.1).
- [ ] No force-push, history rewrite, `--no-verify`, or broad staging is suggested without explicit user request (§6.2, §6.3, §6.4).
- [ ] No destructive ref operation (branch delete, tag delete, remote delete) is suggested without flagging for confirmation (§6.5).

### Pattern discipline

- [ ] If a three-line add/commit/push suggestion is being made, files are staged by explicit path, not with `.` or `-a` (§4.4, §5).
- [ ] For a new branch, `git push -u origin <branch>` is used instead of bare `git push` (§5).

### Halt-on-ambiguity

- [ ] If the commit message is not clear, if the set of changes to stage is not well-defined, or if the AI does not understand why a commit is being re-proposed, the AI halts and asks the user (§2.4) rather than guessing.

If any check fails after deterministic correction, halt and ask the user. Do not suggest the command.

---

<a id="revision-history"></a>

## 10. Revision history

<a id="v1-1-0"></a>

### v1.1.0 — 2027-01-01

Added §7.2 Release tagging discipline (annotated tags after release-landing commits, component-prefixed naming for multi-component repos, safety rail against retagging pushed tags). Renamed §7 from "Final wrap-up commit" to "Final wrap-up and release tagging"; original §7 content moved to §7.1 verbatim. Main §7 anchor updated from `final-wrap-up-commit` to `final-wrap-up-and-release-tagging`; TOC entry updated accordingly. Sections §8-§10 unchanged in content and numbering.

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.1.1; filename and Document line bumped to the v1.0.0 release version.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (10 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. §5 "incremental-build principle from Travis's 003 workflow doc" reworded to "the author's 003 workflow doc" for convention consistency (the only name-attribution leak that wasn't a historical revision-history entry).

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft extracting the git-specific portions of the AGBS author's personal coding-workflow docs (`003_Coding_Workflow_Instructions_v0.2.1.md` Steps 2 / 4 / 5 / 6, §4 What NOT to Do). Repository setup discipline (naming, description, license defaults, initial boilerplate) from 003 Step 2. Commit discipline (granular, WHAT-and-WHY messages, imperative mood) from 003 Step 4/5. Three-line add/commit/push suggestion pattern from 003 Step 5 with the explicit-path-not-`.` extension. Safety rails added (credentials, force-push, `--no-verify`, broad staging, destructive ref operations) per baseline git hygiene; these are not from 003 but are the minimum any git RolePack needs. Final wrap-up commit (Section 7) from 003 Step 6. Optional AGBS interaction section (Section 8) for users who stack this pack with AGBS; pack is standalone. Non-AGBS-coupled naming convention per 2026-12-12 decision: no `AGBS-` prefix. Section 3.3 license section rewritten mid-draft to prompt-user-with-options rather than default to Apache 2.0.
