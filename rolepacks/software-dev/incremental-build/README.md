# Incremental Build RolePack

A standalone RolePack installing one-file-at-a-time build cadence discipline for AI-assisted coding sessions: present each file in its own turn, pause for user review, wait for explicit confirmation before the next. Not AGBS-coupled; composes with any coding pack. The pack exists to let the user build a mental model of each part as it is created, resist AI slop, and keep code quality from silently pushing the bottleneck down to QA.

---

## What's in this directory

- `incremental-build-rolepack-vX.Y.Z.md` — the RolePack itself. Load during the build phase of any coding project intended for long-term maintenance.
- `README.md` — this document.

Non-AGBS-coupled pack; no `AGBS-` prefix. If AGBS is loaded, the behavioral posture the pack trusts is explicit under §2300 Fail-Closed and §1340 Minimal Scope Expansion; without AGBS, the same posture applies as general good-practice build discipline.

---

## Primary use case: cadence discipline during the build

The Incremental-build pack governs HOW files get written, not what they contain. The most common pairings:

### Incremental-build + Coding (code with cadence)

The baseline pairing. Coding governs what the AI writes; Incremental-build governs the one-file-at-a-time rhythm.

```
Please load and apply the following two RolePacks as your governing rule subset for this session. Load them in the order shown.

1. incremental-build-rolepack-vX.Y.Z.md  (build cadence)
2. AGBS-coding-rolepack-vX.Y.Z.md  (code discipline)

Build files one at a time. After each file, pause for my review. Do not generate the next file until I explicitly confirm. Surface any fork-in-the-road decisions explicitly rather than making them silently.
```

### Incremental-build + Coding + Git-workflow (code, cadence, commits)

Add commit discipline so each incremental step ends with a focused commit suggestion. Pairs the pause-for-review gate with the commit gate for a clean per-file rhythm.

```
Please load and apply the following three RolePacks as your governing rule subset for this session. Load them in the order shown.

1. incremental-build-rolepack-vX.Y.Z.md  (build cadence)
2. AGBS-coding-rolepack-vX.Y.Z.md  (code discipline)
3. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

Build one file at a time. After each file, pause for my review. Once I confirm, suggest the three-line git sequence for that file before generating the next. If a repo does not yet exist, say so and skip the git suggestion.
```

### Full new-project kickoff stack

Starting from scratch: spec, scaffold, cadence, code, commits, all in one load. The flow is intake → scaffold → agreed structure → file-by-file build with commits after each.

```
Please load and apply the following five RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md  (requirements)
2. project-scaffold-rolepack-vX.Y.Z.md  (file structure)
3. incremental-build-rolepack-vX.Y.Z.md  (build cadence)
4. AGBS-coding-rolepack-vX.Y.Z.md  (code discipline)
5. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

Start with the intake form. After the intake is sufficient, propose the file structure. After I agree on the structure, build file by file, pausing after each for my review, with a three-line commit suggestion after each confirmed file.
```

### Build stack for ongoing projects

Resuming work on a project that already has intake and structure settled. No need to re-load Software-intake or Project-scaffold; cadence, code, commits, and review are the active concerns.

```
Please load and apply the following four RolePacks as your governing rule subset for this session. Load them in the order shown.

1. incremental-build-rolepack-vX.Y.Z.md  (build cadence)
2. AGBS-coding-rolepack-vX.Y.Z.md  (code discipline)
3. AGBS-code-critique-rolepack-vX.Y.Z.md  (review passes)
4. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

This project is already scoped and scaffolded. We will continue file by file, pausing after each for my review. Use Code-Critique discipline on any files you are revising or extending. Suggest commits after each confirmed file.
```

### Full stack plus action safety

Add Agentic Action Guard when the AI will execute commands rather than just suggest them.

```
Please load and apply the following RolePacks as your governing rule subset for this session. Load them in the order shown.

1. incremental-build-rolepack-vX.Y.Z.md
2. AGBS-coding-rolepack-vX.Y.Z.md
3. AGBS-code-critique-rolepack-vX.Y.Z.md
4. git-workflow-rolepack-vX.Y.Z.md
5. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

You will have direct shell access during this session. Build one file at a time with pause-for-review. Commit each confirmed file. Apply Guard discipline (dry-run, scope-escalation halt, error-triggered freeze) at every command you execute.
```

---

## Standalone use

Loadable alone when the user wants cadence discipline on code that another process or AI is producing, or when conducting an audit of an existing codebase at one-file-per-review pace.

```
Please load and apply the following RolePack as your governing rule subset for this session.

1. incremental-build-rolepack-vX.Y.Z.md

I want to [walk through / review / build] code at a one-file-at-a-time pace. Pause after each file for my review. Surface fork-in-the-road decisions explicitly rather than making them silently.
```

---

## When to load other packs instead

Some adjacent concerns are not what this RolePack covers:

- **The code itself.** Load the Coding RolePack for SCP / FSDC / TTP code discipline. Incremental-build governs cadence, not content.
- **Project requirements.** Load the Software-intake RolePack.
- **Directory structure.** Load the Project-scaffold RolePack.
- **Commit discipline.** Load the Git-workflow RolePack.
- **Code review of AI-written changes.** Load the Code-Critique RolePack.
- **AI executing commands rather than suggesting them.** Load the Agentic Action Guard RolePack alongside this one.

---

## Posture one-line summary

**One file at a time, pause for review, the pause IS the quality gate.** The pack's center of gravity is the pause. An AI that generates five files and says "review these together" has violated the rule even if each individual file is well-written; the rhythm of pause-and-confirm is what builds the user's mental model and surfaces fork-in-the-road decisions while context is still cheap.

---

## Growth beyond the AGBS ecosystem

This pack is standalone by design. The incremental discipline is reusable by anyone using an AI assistant for coding, whether or not they have adopted AGBS. The pack was written originally to help the AGBS author build a mental model of AI-assisted coding work; the same discipline applies to anyone who will later need to maintain, debug, or extend the code the AI produced.

Downstream value: teams adopting this discipline during AI-assisted coding should see fewer late-stage QA cycles, fewer "why did we do it this way" questions during maintenance, and fewer silent structural decisions that have to be undone later.

---

## Version alignment

The Incremental Build RolePack has no `Source:` dependency on a specific AGBS canonical mint (it is a non-AGBS pack). It references the AGBS author's personal coding-workflow docs (specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Section 2, Step 4, §4, and §5) as the source of its conventions. When those conventions evolve, this pack is re-reviewed and re-minted at the appropriate version.

---

## License

The Incremental Build RolePack is licensed under Apache 2.0, matching the AGBS protocol suite and the rest of the public AGBS repository, even though the pack itself is not AGBS-coupled.
