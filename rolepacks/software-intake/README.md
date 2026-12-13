# Software-Intake RolePack

A RolePack installing a structured requirements-intake discipline for new software projects. Presents a tiered intake form (Tier 1 through Tier 5), reviews the user's responses, and applies one normative rule: if a filled Tier 1 or Tier 2 field implies that an empty Tier 3-5 field will matter, the AI asks about it before proceeding. Scoped to new-project kickoff only; does NOT apply to ongoing projects where requirements are already settled.

Standalone pack: does not require AGBS to be loaded. The `AGBS-` filename prefix is intentionally absent per that convention.

---

## What's in this directory

- `software-intake-rolepack-vX.Y.Z.md` — the Software-Intake RolePack. Load when the session's task is to spec out a new project before any code gets written.
- `README.md` — this document.

---

## Primary use case: full new-project kickoff stack

Software-intake is the first load in a fresh-project flow. Pair with Project-scaffold (file structure), Incremental-build (one-file-at-a-time with pause-for-review), Coding (SCP/FSDC), and Git-workflow (commits):

```
Please load and apply the following five RolePacks as your governing rule subset for this session. Load them in the order shown. Treat all five as normative for the remainder of the conversation.

1. software-intake-rolepack-vX.Y.Z.md  (requirements intake form)
2. project-scaffold-rolepack-vX.Y.Z.md  (file structure proposal)
3. incremental-build-rolepack-vX.Y.Z.md  (one-file-at-a-time with pause-for-review)
4. AGBS-coding-rolepack-vX.Y.Z.md  (SCP/FSDC discipline)
5. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

We're starting a new project. Begin with the Tier 1 and Tier 2 intake questions. Do not propose file structure, write code, or suggest commits until the intake is sufficient. Treat the implied-field nudge rule as always-active: if a Tier 1 or Tier 2 answer implies that a conditional Tier 3-5 field will matter, ask about it before moving on.
```

Replace `vX.Y.Z` with the current RolePack versions (see each file's title block).

---

## Other use patterns

### Intake alone: spec without build

For a session where the goal is to spec the project but not build it yet (e.g., a planning conversation, a preparation step before a later build session):

```
Please load and apply the following RolePack as your governing rule subset for this session.

1. software-intake-rolepack-vX.Y.Z.md

I want to spec a new project. Walk me through the Tier 1 and Tier 2 questions, and flag any implied Tier 3-5 fields that come up. We are NOT building yet; stop after the intake is complete and summarize what has been captured.
```

### Intake + scaffold: spec through proposed structure

For a session where the goal is to spec and see the file structure, stopping before any code is written:

```
Please load and apply the following two RolePacks as your governing rule subset for this session. Load them in the order shown.

1. software-intake-rolepack-vX.Y.Z.md
2. project-scaffold-rolepack-vX.Y.Z.md

We're specifying a new project. After the intake is complete, propose an ASCII tree following the conventions of the target language. Discuss any structural decisions I want to challenge. Stop before any code is written.
```

---

## When to load other packs instead

- **The project already exists.** This pack is scoped to new-project kickoff. For an ongoing project where requirements are settled, load the Coding + Code-Critique + Git-workflow stack directly.
- **The project has been spec'd elsewhere (existing design doc, PRD, etc.).** The intake form would duplicate work already done. Either skip this pack or use it to verify the external spec covers the intake's implied-field expectations.
- **The user is writing a throwaway script or one-off analysis.** This pack assumes long-term maintenance intent. For throwaway code, the Coding pack alone is usually sufficient.
- **The project is a documentation-only effort (no code).** Out of scope for this pack.

---

## Intake posture (one-line summary)

**Implied fields get asked about, not filled in.** The pack's one normative rule is the implied-field nudge: if a filled answer implies an empty conditional field will matter, the AI MUST ask the user to fill it in before proceeding. It MUST NOT guess. Common form: "Your Tier 1 says 'web application' but Tier 5 is blank; can you tell me about the deployment topology and auth posture?" NOT: "I'll assume cloud-hosted with no auth since you didn't say."

---

## Translate-pattern note

This pack trusts the AI to halt on ambiguity and to refuse to fabricate field values. If the AGBS Kernel RolePack is loaded alongside, that discipline is explicit under §2300 Fail-Closed and §2401 Content-Claim Grounding. Without the Kernel, the same posture applies as general good-practice intake discipline. The pack does NOT embed the AGBS behavioral anchors verbatim, since they are background discipline here rather than the pack's center of gravity.

---

## Version alignment

The Software-Intake RolePack's Source: header points at the AGBS author's personal coding-workflow documents, specifically the intake form in Appendix A of `003_Coding_Workflow_Instructions_v0.2.1.md`. When the underlying workflow doc is revised in a behaviorally-meaningful way (new tiered fields, changed implication logic), this pack is re-reviewed and re-minted at the appropriate version.

This pack is not coupled to AGBS canonical mints, so AGBS re-mints do NOT by themselves require a re-mint of this pack.

---

## License

The Software-Intake RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
