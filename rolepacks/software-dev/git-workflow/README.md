# Git Workflow RolePack

A standalone RolePack for AI-assisted git usage: repository setup, commit discipline, three-line add/commit/push suggestions after each meaningful change, and baseline safety rails. Not AGBS-coupled; composes cleanly with the Coding and Code-Critique RolePacks for the full coding-assistance stack.

---

## What's in this directory

- `git-workflow-rolepack-vX.Y.Z.md` — the RolePack itself. Load when the AI will be suggesting git commands during a coding session.
- `README.md` — this document.

Non-AGBS-coupled pack; the `git-workflow` prefix has no `AGBS-` because the pack does not require AGBS to be loaded. It composes with AGBS packs when they are present; see Section 8 of the RolePack itself for the optional-interaction notes.

---

## Primary use case: stack with the coding packs

The most common use is during AI-assisted coding where the AI will be suggesting commits as it goes. Load this pack alongside whichever coding-oriented packs the session uses.

### Coding + Git-workflow (write code, suggest commits)

The baseline AI-assisted coding stack. The Coding RolePack governs what the AI writes; the Git-workflow pack governs how it suggests committing that work.

```
Please load and apply the following two RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md  (writing side)
2. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

Confirm which operations each pack authorizes. For the Git-workflow pack, summarize in one line what §2.1 (granular over bulk), §4.2 (WHAT and WHY messages), and §6 (safety rails) will require of commit suggestions.
```

### Full coding stack: Coding + Code-Critique + Git-workflow

For sessions that will also include code review of AI-written changes, the review discipline sits between writing and committing.

```
Please load and apply the following three RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md  (writing side)
2. AGBS-code-critique-rolepack-vX.Y.Z.md  (review side)
3. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

Confirm which operations each pack authorizes. For the Git-workflow pack, note that review-driven changes still follow the one-concern-per-commit discipline (§2.1 of the Git-workflow pack); do not bundle a review finding with an unrelated edit.
```

### With action authority: add Agentic Action Guard

If the AI will actually EXECUTE the git commands rather than just suggest them (direct shell access, autonomous commit flow, etc.), add the Agentic Action Guard RolePack. Suggesting commands and running commands are different trust postures; the Guard governs the execution side.

```
Please load and apply the following RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md  (writing side)
2. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)
3. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md  (action side)

You will have direct shell access during this session. For every git command you would otherwise suggest to me, the Guard's §7.1 dry-run and §7.4 error-triggered freeze apply before execution. Confirm in two lines how the commit-discipline rules and the action-guard rules interact.
```

---

## Standalone use

Loadable alone when the session is primarily about defining or discussing git discipline, auditing an existing commit history, or giving a general-purpose AI a git-hygiene role without any specific coding pack. The pack still provides value standalone, but its full value comes from stacking with the packs that govern the work being committed.

```
Please load and apply the following RolePack as your governing rule subset for this session.

1. git-workflow-rolepack-vX.Y.Z.md

I want to [discuss / audit / define] git commit discipline for a project. Before we start, confirm you understand the one-concern-per-commit principle (§2.1), the WHAT-and-WHY message format (§4.2), and the safety rails in §6.
```

---

## When to load other packs instead

Some adjacent concerns are not what this RolePack covers:

- **The code itself.** Load the Coding RolePack for SCP/FSDC/TTP code discipline. Git-workflow is about how changes get committed, not about what the changes contain.
- **Code review discipline.** Load the Code-Critique RolePack. Git-workflow does not evaluate the quality of the code being committed.
- **AI executing (not just suggesting) git commands.** Load the Agentic Action Guard RolePack alongside this one; see the "With action authority" stack above.
- **Team-specific git conventions (branch strategy, merge vs rebase, squash policy, CI triggers).** This RolePack does not prescribe them. Those are user choices; layer any team convention on top as needed.

---

## Posture one-line summary

**Granular commits with WHAT-and-WHY messages, suggested not assumed, with safety rails against force-push and credential leaks.** The pack's center of gravity is commit discipline (§2 and §4); the three-line suggestion pattern (§5) is the operational surface; the safety rails (§6) are the floor the pack refuses to go below.

---

## Growth beyond the AGBS ecosystem

This pack is standalone by design. The git conventions in it are reusable by anyone using an AI assistant for coding, whether or not they have adopted AGBS. The optional Section 8 of the pack names the AGBS cross-references for users who want them, but they are not load-bearing.

---

## Version alignment

The Git-workflow RolePack has no `Source:` dependency on a specific AGBS canonical mint (it is a non-AGBS pack). It references the AGBS author's personal coding-workflow docs as the source of its conventions. When those conventions evolve, this pack is re-reviewed and re-minted at the appropriate version.

The planned repo-sweep tooling does not apply to this pack in the version-alignment sense, since there is no AGBS version to align to. It may still apply for other maintenance purposes (broken cross-references, stale filenames in example meta-prompts, etc.).

---

## License

The Git Workflow RolePack is licensed under Apache 2.0, matching the AGBS protocol suite and the rest of the public AGBS repository, even though the pack itself is not AGBS-coupled.
