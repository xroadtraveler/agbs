# AGBS RolePacks

This directory contains the reference RolePacks that ship alongside the AGBS protocol suite: focused, loadable rule subsets that give an AI session the right subset of AGBS discipline for a specific role, without requiring the AI to load the full protocol.

A RolePack is the canonical implementation pattern for a Minimum Viable Rules Subset (MVRS) packaged for distribution, per AGBS §1350. Load one or more at the start of a session to establish the behavioral and structural rules that govern the work.

---

## Directory structure

Each RolePack lives in its own subdirectory with the pack file and a per-pack README:

```
rolepacks/
├── README.md                              (this file)
├── DEPENDENCIES.md                        (AGBS-section-to-RolePack mapping)
├── foundation/
│   └── agbs-kernel/
├── persistence/
│   └── agbs-canonization-reconstruction/  (Canonization + Reconstruction, shared README)
├── conformance/
│   ├── agbs-attestation/
│   └── agbs-testing/
├── software-dev/
│   ├── agbs-code-critique/
│   ├── agbs-coding/
│   ├── git-workflow/
│   ├── incremental-build/
│   ├── project-scaffold/
│   └── software-intake/
└── safety/
    └── agbs-agentic-action-guard/
```

Each per-pack README explains what that pack covers, when to load it, what to pair it with, and the posture it installs.

---

## How to pick a RolePack

Two useful entry points:

- **By role.** You know what you're doing (writing code, canonizing a doc, verifying an attestation). Browse the family catalog below and open the pack whose scope matches your task. Its README has a primary meta-prompt you can paste into a new session.

- **By workflow.** You know the shape of your session (new-project kickoff, cross-AI handoff, pre-commit review). Browse the stack recipes section and copy the meta-prompt for the stack that fits. These load multiple packs together with the right loading order.

When in doubt, start with the Kernel RolePack alone and add specialized packs as the work surfaces specific needs.

---

## Pack catalog by family

Families are organizational groupings. A pack lives in exactly one family. Loading combinations across families form stacks (see below).

### Foundation

- **Kernel** — the always-active base layer. Carries the Section 2000 behavioral anchors (fail-closed, deterministic interpretation, content-claim grounding, capability detection, intake completeness) and the Section 1000 principles (minimal scope expansion, artifact-first authority, sensitivity classification, MVM, DFP). Every specialized AGBS pack layers on top of this. See `foundation/agbs-kernel/README.md`.

### Persistence

- **Canonization** — the mint side of the Persistence Artifact Protocol (§4000). Composing a canonical artifact, running the §4408.1 pipeline, emitting the paired manifest, passing the preflight gate. Shares a directory and README with Reconstruction. See `persistence/agbs-canonization-reconstruction/README.md`.
- **Reconstruction** — the read side. Accepting a piton for consumption, verifying against its paired manifest, rehydrating session state, detecting drift, reconstructing when drift is found. Shares a directory and README with Canonization. See `persistence/agbs-canonization-reconstruction/README.md`.

### Conformance

- **Testing** — §7000 test mechanics: defining test cases, clean-session execution, PASS / FAIL / UNVERIFIABLE evaluation, regression and drift-detection discipline. See `conformance/agbs-testing/README.md`.
- **Attestation** — §8800 Attestation Piton (ATP) minting and verification. Declaring conformance claims against a specific AGBS canonical version, verifying those claims, handling attestation lifecycle. See `conformance/agbs-attestation/README.md`.

### Software Development

- **Coding** — SCP markers, FSDC function contracts, TTP addressing under AGBS §6000. For AI-assisted code generation and modification against SCP-authored codebases. See `software-dev/agbs-coding/README.md`.
- **Code-Critique** — compliance-oriented review of AGBS-compliant commented code. Audits submitted code against its FSDC declarations, SCP structure, dependency justifications, and scope creep. See `software-dev/agbs-code-critique/README.md`.
- **Git-workflow** — commit discipline (granular, WHAT-and-WHY messages, three-line add/commit/push suggestion, safety rails). Standalone pack; non-AGBS-coupled. See `software-dev/git-workflow/README.md`.
- **Software-intake** — tiered requirements intake form for new-project kickoff. Standalone pack. See `software-dev/software-intake/README.md`.
- **Project-scaffold** — language-aware file-structure proposal discipline. Standalone pack. See `software-dev/project-scaffold/README.md`.
- **Incremental-build** — one-file-at-a-time build cadence with pause-for-review. Standalone pack. See `software-dev/incremental-build/README.md`.

### Safety

- **Agentic Action Guard** — hesitation layer for AI agents with tool access, credentials, or write capability. Dry-run discipline, blast-radius declaration, scope-escalation halt, cooldown and two-key patterns. See `safety/agbs-agentic-action-guard/README.md`.

---

## Stack recipes

Common loading combinations. Copy the meta-prompt for the stack that fits your session and paste it into a new conversation. Replace `vX.Y.Z` with the current pack versions (see each pack's title block).

### Persistence stack: mint-then-reconstruct

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md
2. AGBS-reconstruction-rolepack-vX.Y.Z.md

I may canonize a piton in this session and/or reconstruct from one. Treat the §4408.1 pipeline and the §4480.1 raw-hash acceptance gate as always-active.
```

### Validation stack: persistence with clean-session testing at each handoff

```
Please load and apply the following three AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md
2. AGBS-reconstruction-rolepack-vX.Y.Z.md
3. AGBS-testing-rolepack-vX.Y.Z.md

I am working across chained sessions or cross-AI handoffs. Mint at the end of each session, reconstruct at the start of the next, run clean-session tests on the rehydrated state before continuing. Treat §7920 fail-closed-on-ambiguity as always-active at every handoff.
```

### Defense-in-depth stack: full long-session pattern with action authority

```
Please load and apply the following four AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md
2. AGBS-reconstruction-rolepack-vX.Y.Z.md
3. AGBS-testing-rolepack-vX.Y.Z.md
4. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

I am working across chained sessions AND the AI will execute commands against real systems. All four packs active; §7920 fail-closed, §7.1 dry-run requirement, §7.3 scope-escalation halt all always-active.
```

### Coding stack: AI-assisted coding on an existing project

```
Please load and apply the following three RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md
2. AGBS-code-critique-rolepack-vX.Y.Z.md
3. git-workflow-rolepack-vX.Y.Z.md

I will share source files, propose changes, and ask for new code. SCP/FSDC discipline on every write; a Code-Critique pass before any commit suggestion; three-line add/commit/push suggestions after each accepted change.
```

### Coding + action stack: coding where the AI executes commands

```
Please load and apply the following four RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md
2. AGBS-code-critique-rolepack-vX.Y.Z.md
3. git-workflow-rolepack-vX.Y.Z.md
4. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

You have shell access. Any unknown credential found in the environment triggers a §7.3 halt. Any destructive operation goes through §7.1 dry-run and §7.2 blast-radius declaration before execution.
```

### New-project kickoff stack: fresh project from spec to first commits

```
Please load and apply the following five RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md
3. incremental-build-rolepack-vX.Y.Z.md
4. AGBS-coding-rolepack-vX.Y.Z.md
5. git-workflow-rolepack-vX.Y.Z.md

We are starting a new project. Begin with the Tier 1 and Tier 2 intake questions. Do not propose file structure, write code, or suggest commits until the intake is sufficient and I have agreed on the proposed structure.
```

### New-project kickoff + review: above plus review passes during the build

```
Please load and apply the following six RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md
3. incremental-build-rolepack-vX.Y.Z.md
4. AGBS-coding-rolepack-vX.Y.Z.md
5. AGBS-code-critique-rolepack-vX.Y.Z.md
6. git-workflow-rolepack-vX.Y.Z.md

We are starting a new project. Full kickoff plus a Code-Critique pass between each incremental build step and its three-line commit suggestion.
```

### Attestation stack: minting an ATP

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-attestation-rolepack-vX.Y.Z.md
2. AGBS-canonization-rolepack-vX.Y.Z.md

I want to mint an ATP declaring my implementation's conformance against a specific AGBS canonical version. Walk me through the §8820 required fields and the §4408.1 pipeline for emitting the ATP + manifest pair. Treat the §8830 non-inference rule as always-active.
```

---

## Composing your own stack

The stacks above cover the most common combinations, but RolePacks are designed to compose. A few rules of thumb when building your own:

1. **Kernel first (if used).** When loading the Kernel alongside specialized packs, load it first. Specialized packs cite the Kernel's anchors by reference.
2. **Mint before read before test.** If you're loading the persistence or validation stack, load Canonization before Reconstruction before Testing. The dependency direction matches the information flow.
3. **Coding before Code-Critique.** The Coding pack writes; Code-Critique audits. If both are loaded, Coding goes first.
4. **Guard last.** The Agentic Action Guard governs execution of commands other packs suggest. It belongs at the end of the load order so the suggestions it governs have been declared first.
5. **Kickoff packs before build packs.** In a new-project session, Software-intake and Project-scaffold come before Incremental-build, Coding, Git-workflow.

For every stack, your meta-prompt should: (a) name the packs in loading order, (b) state the overall task, (c) name the one or two always-active rules that matter most for this stack. The confirmation step in the Testing README's three-pack meta-prompt is a useful pattern to borrow: ask the AI to summarize key rules in three lines before starting work, so you can see all the packs actually loaded.

---

## Version and update policy

Each RolePack carries a `Source:` header line pointing at a specific AGBS canonical mint (for AGBS-coupled packs) or at the AGBS author's source material (for standalone packs). When AGBS is re-minted and a given pack's cited sections have changed in a behaviorally-meaningful way, that pack is re-reviewed and re-minted at the appropriate version.

For the AGBS-section-to-RolePack dependency mapping (which packs need attention when which AGBS sections change), see `DEPENDENCIES.md`.

The expected release cadence: RolePacks version-bump on behaviorally-meaningful AGBS changes to their cited sections, not on every AGBS re-mint. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance, trailing-whitespace cleanup) do not require pack re-mints.

---

## License

All RolePacks in this directory are licensed under Apache 2.0, matching the AGBS protocol suite.

---

## See also

- `DEPENDENCIES.md` — AGBS-section-to-RolePack mapping for maintainers and for the planned repo-sweep tool.
- Each per-pack README — primary meta-prompt, use patterns, design decisions, version alignment for that specific pack.
