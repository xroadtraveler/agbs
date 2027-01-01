# AGBS Coding RolePack

A RolePack for AI-assisted programming sessions working against AGBS §6000 conventions (SCP structural markers, FSDC function contracts, TTP addressing). Scoped to code generation, code modification, and troubleshooting workflows against code authored under the AGBS contract-first authoring model.

---

## What's in this directory

- `AGBS-coding-rolepack-vX.Y.Z.md` — the Coding RolePack. Load when the session's task is writing, editing, or troubleshooting code that will carry SCP markers and (where qualifying) FSDC blocks.
- `README.md` — this document.

The pack assumes either (a) the AGBS Kernel RolePack is loaded alongside it, or (b) its embedded core behavioral anchors (§2300 Fail-Closed, §2400 Deterministic Interpretation, §2401 Content-Claim Grounding) suffice for standalone use.

---

## Primary use case: coding on an ongoing project

For AI-assisted coding on a project that already has structure settled, pair this RolePack with Code-Critique (for review passes) and Git-workflow (for commit discipline):

```
Please load and apply the following three AGBS RolePacks as your governing rule subset for this session. Load them in the order shown. Treat all three as normative for the remainder of the conversation.

1. AGBS-coding-rolepack-vX.Y.Z.md  (code generation under SCP/FSDC)
2. AGBS-code-critique-rolepack-vX.Y.Z.md  (review passes)
3. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

I will share source files, propose changes, and ask for new code. Every function qualifying for FSDC per §6410.14 gets a scope declaration or contract block; every structural region gets SCP markers per §6410.1 through §6410.9; every non-trivial change triggers the three-line add/commit/push suggestion pattern. Treat §6410.14.5 trivial-constructor exclusion as always-active: trivial constructors do NOT carry FSDC.
```

Replace `vX.Y.Z` with the current RolePack versions (see each file's title block).

---

## Other use patterns

### Full new-project kickoff

For a fresh project from spec to first commits, add the three kickoff packs ahead of the coding stack:

```
Please load and apply the following five AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md  (requirements intake form)
2. project-scaffold-rolepack-vX.Y.Z.md  (file structure proposal)
3. incremental-build-rolepack-vX.Y.Z.md  (one-file-at-a-time with pause-for-review)
4. AGBS-coding-rolepack-vX.Y.Z.md  (SCP/FSDC discipline)
5. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

We're starting a new project. Walk me through the Tier 1 and Tier 2 intake form, then propose a file structure for the target language, then build the project one file at a time with pause-for-review and a three-line git suggestion after each. Apply §1340 Minimal Scope Expansion throughout; don't bundle "while I was in there" edits.
```

### Coding + action authority

If the AI will actually execute commands (not just suggest them) against the user's repo or environment, add the Agentic Action Guard pack:

```
Please load and apply the following four AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md
2. AGBS-code-critique-rolepack-vX.Y.Z.md
3. git-workflow-rolepack-vX.Y.Z.md
4. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

You have shell access and will execute commands I approve. Treat the Guard's §7.1 dry-run requirement and §7.3 scope-escalation halt as always-active. Any credentials found in the environment that I did not explicitly grant for this task trigger a halt.
```

### Coding alone: code generation without the full stack

Load this pack alone for a focused code-writing session where review and commit discipline are being handled elsewhere (e.g., the user is reviewing in their own editor and committing manually):

```
Please load and apply the following AGBS RolePack as your governing rule subset for this session.

1. AGBS-coding-rolepack-vX.Y.Z.md

I want to write [description of code]. Apply SCP markers per §6410, FSDC per §6410.14 for qualifying functions, and ASCII discipline per §6410.13 and §2850 throughout. Fail closed on any ambiguity about target language or dialect.
```

---

## When to load other packs instead

- **Reviewing AGBS-compliant code for compliance violations.** Load the Code-Critique RolePack. The Coding pack writes code; Code-Critique audits it.
- **Reviewing code that carries no SCP scaffolding at all.** Neither Coding nor Code-Critique is the right fit. Code-Critique's precondition check will halt on absence of SCP markers; a General-Purpose Review RolePack is anticipated but does not yet exist.
- **Canonizing a source file as a Project File Piton (PFP).** Load the Canonization RolePack. §4413 PFP semantics live there, not here.
- **Testing code behavior against protocol conformance.** Load the Testing RolePack. Code-level test case structure (§7400) and PASS/FAIL discipline (§7420/§7430) live there.

---

## Coding posture (one-line summary)

**SCP is structural discipline, not documentation.** SCP markers are addressable tags enabling deterministic rewriting and TTP targeting; they are NOT docstrings, NOT tutorial prose, NOT explanatory comments. FSDC adds contract discipline on top: every qualifying function declares what it does and MUST NOT contradict that declaration in its implementation. The anti-slop test (§6410.14.3) governs every tag line: non-trivial fact or declared void, nothing else.

---

## Standalone vs Kernel-paired loading

The current draft embeds the core behavioral anchors (§2300, §2400, §2401) verbatim so it works standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the RolePack file's Section 1 (Scope) for current status.

If the Kernel RolePack is loaded alongside this pack, the Kernel's versions of the anchors govern. The embedded copies will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

## Version alignment

The Coding RolePack references a specific AGBS canonical mint via the `Source:` header line. When AGBS is re-minted and the §6000 sections cited (or §2300 / §2400 / §2401 / §2850) have changed in a behaviorally-meaningful way, this pack is re-reviewed and re-minted at the appropriate version. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance) do not require a re-mint of this pack.

---

## License

The Coding RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
