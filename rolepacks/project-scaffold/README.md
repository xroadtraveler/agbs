# Project Scaffold RolePack

A standalone RolePack for language-aware file-structure proposals at the start of a new project. The pack codifies the recommended parent-folder pattern (workspace adjacent to repo), a language-agnostic baseline shape, three illustrative per-language examples (Python, Node.js, Rust), and a normative clause requiring the AI to show its reasoning for any language not listed. Non-AGBS-coupled; composes cleanly with Software-intake, Incremental-build, Coding, and Git-workflow.

---

## What's in this directory

- `project-scaffold-rolepack-vX.Y.Z.md` — the RolePack itself. Load when the session's task is to propose a directory tree before code writing begins.
- `README.md` — this document.

Non-AGBS-coupled pack; the `project-scaffold` name has no `AGBS-` prefix because the pack does not require AGBS to be loaded. If AGBS is loaded, the behavioral posture the pack trusts is explicit under §2300 and §2401; without AGBS, the same posture applies as general good-practice scaffolding discipline.

---

## Primary use case: between intake and code writing

The scaffold pack sits in the natural slot between "what are we building" (Software-intake) and "write the code" (Coding). It is the "what will the directory look like" step. The most common pairings:

### Software-intake + Project-scaffold (spec then structure, then stop)

A clean stopping point before any code. Intake grounds the requirements; scaffold proposes the structure. The user can review both and choose whether to proceed to build.

```
Please load and apply the following two RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md

Present the intake form first. Once I've filled it in and you've confirmed the intake is sufficient (per the implied-field nudge rule), propose the file structure as an ASCII tree following the target-language conventions. We will stop there and I will review before deciding whether to proceed with any coding packs.
```

### Full new-project kickoff stack

Spec, structure, incremental build cadence, code discipline, commit discipline, all in one load. The flow is: intake → scaffold → agreed structure → file-by-file build with commits after each.

```
Please load and apply the following five RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md
3. incremental-build-rolepack-vX.Y.Z.md
4. AGBS-coding-rolepack-vX.Y.Z.md
5. git-workflow-rolepack-vX.Y.Z.md

Start with the intake form. After the intake is sufficient, propose the file structure. After I agree on the structure, we will build file by file, pausing after each for review, with a three-line commit suggestion after each meaningful change.
```

### Full kickoff stack plus review and action safety

Add Code-Critique for review passes during the build and Agentic Action Guard when the AI will execute commands rather than just suggest them.

```
Please load and apply the following RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md
3. incremental-build-rolepack-vX.Y.Z.md
4. AGBS-coding-rolepack-vX.Y.Z.md
5. AGBS-code-critique-rolepack-vX.Y.Z.md
6. git-workflow-rolepack-vX.Y.Z.md
7. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

Intake first, then scaffold, then file-by-file build with review passes and commit suggestions. You will have direct shell access during this session; the Guard pack governs execution.
```

---

## Standalone use

Loadable alone when an experienced user has already scoped the project themselves and just wants a structure proposal.

```
Please load and apply the following RolePack as your governing rule subset for this session.

1. project-scaffold-rolepack-vX.Y.Z.md

I have a [language] project for [one-line purpose]. Propose a file structure as an ASCII tree following current [language] conventions. If you have dialect or layout questions, ask before scaffolding.
```

---

## When to load other packs instead

Some adjacent concerns are not what this RolePack covers:

- **Requirements intake.** If the project is not yet scoped, load the Software-intake RolePack first. Scaffold is premature when requirements are uncertain.
- **Code itself.** Load the Coding RolePack for SCP / FSDC / TTP code discipline.
- **Build cadence (one file at a time, pause for review).** Load the Incremental-build RolePack.
- **Commit discipline and repo setup.** Load the Git-workflow RolePack.
- **Review of AI-written code.** Load the Code-Critique RolePack.

---

## Posture one-line summary

**Match the target language's current conventions, and show your reasoning when the language is not one of the three examples.** The pack's value is honest scaffolding: the AI does not fabricate idioms it cannot name. An AI that generates a Go project with Python idioms produces confident-looking slop; the normative clause in Section 6 exists to prevent that.

---

## Growth beyond the AGBS ecosystem

This pack is standalone by design. The scaffolding conventions in it are reusable by anyone using an AI assistant to kickstart a new project, whether or not they have adopted AGBS. The three per-language examples are a starting set; community contributions of additional language examples are welcome in the pack's revision history over time.

---

## Version alignment

The Project Scaffold RolePack has no `Source:` dependency on a specific AGBS canonical mint (it is a non-AGBS pack). It references the AGBS author's personal coding-workflow docs (specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Appendix C) as the source of its conventions. When those conventions evolve, this pack is re-reviewed and re-minted at the appropriate version.

Language ecosystem conventions also evolve. The pack is not pinned to a specific ecosystem snapshot; the Section 6 normative clause expects the AI to apply current community practice, with acknowledgement when training-data recency may be a limit.

---

## License

The Project Scaffold RolePack is licensed under Apache 2.0, matching the AGBS protocol suite and the rest of the public AGBS repository, even though the pack itself is not AGBS-coupled.
