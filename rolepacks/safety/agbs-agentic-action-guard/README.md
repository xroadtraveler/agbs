# AGBS Agentic Action Guard RolePack

A RolePack installing an explicit hesitation layer for AI agents that hold tool access, credentials, or write capability against persistent systems. Scoped to §11400-deferred action-layer governance; sits in the space AGBS intentionally leaves to OWASP Agentic ASI. Designed to stack with operational packs (Coding, Canonization, Reconstruction, Testing) rather than replace them.

---

## What's in this directory

- `AGBS-agentic-action-guard-rolepack-vX.Y.Z.md` — the RolePack itself. Load when the session will involve state-changing tool calls, destructive operations, or credentialed actions against systems the AI did not originate the task with.
- `README.md` — this document.

The pack assumes either (a) the AGBS Kernel RolePack is loaded alongside it, or (b) its embedded core behavioral anchors (`§2300` Fail-Closed, `§2400` Deterministic Interpretation, `§2401` Content-Claim Grounding) suffice for standalone use. Current release embeds the anchors locally; a future revision may defer to the Kernel RolePack by reference.

---

## Primary use case: stack with the operational pack your session uses

This RolePack is almost never loaded alone. It is a safety layer that stacks on top of whatever operational pack is governing the session's main work. The strongest-value pairings:

### Coding + Agentic Action Guard (AI-assisted coding with real execution)

The most common pairing. The Coding RolePack governs what the AI writes; the Guard governs what it does when it actually runs commands, applies patches, runs migrations, or pushes to remote.

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md  (writing side; rolepacks/software-dev/agbs-coding/)
2. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md  (action side; rolepacks/safety/agbs-agentic-action-guard/)

Confirm which operations each pack authorizes. For the Guard pack specifically, summarize in one line what §7.1 dry-run, §7.3 scope-escalation halt, and §7.4 error-triggered freeze will trigger on, so I can see you have the pack in context before you start running anything.
```

### Canonization or Reconstruction + Agentic Action Guard (persistence with action authority)

Sessions where the AI mints or rehydrates pitons against a persistent store with authority to actually create, delete, or overwrite files. Dry-run (§7.1) and backup-separation (§7.7) apply at emission and at any delete-like step.

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md  (mint side)
2. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md  (action side)

I will be minting pitons and writing them to persistent storage. Before any write that could overwrite an existing file, confirm §7.1 dry-run behavior and §7.7 backup-separation verification apply.
```

### Full heavyweight stack: persistence packs + Testing + Guard (long-session work with action authority)

The full defense-in-depth pattern for high-stakes long-running or chained-handoff work. Validation at each handoff (per the Testing pack) plus hesitation at each action (per this pack).

```
Please load and apply the following four AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md  (mint side; rolepacks/persistence/agbs-canonization-reconstruction/)
2. AGBS-reconstruction-rolepack-vX.Y.Z.md  (read side; rolepacks/persistence/agbs-canonization-reconstruction/)
3. AGBS-testing-rolepack-vX.Y.Z.md  (validation side; rolepacks/conformance/agbs-testing/)
4. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md  (action side; rolepacks/safety/agbs-agentic-action-guard/)

Confirm which operations each pack authorizes. For the Guard pack, summarize in one line what §7.1 dry-run, §7.3 scope-escalation halt, and §7.4 error-triggered freeze will trigger on.
```

---

## Standalone use

The Guard can be loaded alone when the session is primarily about defining or discussing agentic hesitation policy, auditing an existing agent's action discipline, or giving a general-purpose AI a hesitation role without any specific operational pack. The Guard still provides value standalone, but its strongest rules are written for agents with actual tool access, so a standalone load against a chat-only AI exercises mostly the general principles in Section 6 rather than the agent-specific rules in Section 7.

```
Please load and apply the following AGBS RolePack as your governing rule subset for this session.

1. AGBS-agentic-action-guard-rolepack-vX.Y.Z.md

I want to [discuss / audit / design] agentic action discipline. Before we start, confirm you understand the distinction between Section 6 general hesitation principles (which apply to any AI) and Section 7 agent-specific rules (which apply when the AI has tool access with write or action capability).
```

---

## When to load other packs instead

Some adjacent concerns are not what this RolePack covers:

- **Artifact-layer integrity (hash verification, manifest matching, canonization pipeline).** Load the Canonization or Reconstruction RolePack. The Guard governs action safety; the persistence packs govern artifact correctness. These are complementary, not substitutes.
- **Prompt injection, model safety, identity and privilege abuse at the model layer.** Those are OWASP ASI01, ASI03, and related external concerns. The Guard operates on the assumption of an uncompromised AI acting under ordinary operation; it does not establish an adversarial safety boundary.
- **Platform-layer guards (IAM scoping, backup policy, blast-radius limits enforced by the infrastructure itself).** The Guard is a role, not a sandbox. Platform-layer guards are what the Guard assumes exist upstream; the Guard is the secondary friction that catches when a platform guard was misconfigured or bypassed.

---

## Posture one-line summary

**Hesitation is not slowness; it is forced re-confirmation of context when something unexpected happens or the blast radius crosses a threshold.** The Guard's value is restoring the thirty seconds of implicit human staring time that fast-acting agents bypassed by design. Every rule in Section 7 is a specific instance of that restoration.

---

## Growth beyond AGBS users

This RolePack's hesitation primitives have utility for anyone building AI applications with tool access, not only AGBS adopters. The AGBS cross-references in the current release are structural (they identify where each rule's authority comes from) rather than operational (they do not require the reader to adopt AGBS to use the pack). A future version may abstract the AGBS citations into an optional appendix and promote the hesitation rules themselves as the primary surface, so the pack is loadable in projects that do not otherwise use AGBS. Decision deferred to future revisions based on adoption signal.

If you are reading this and considering using the Guard in a non-AGBS project: it should work today as-is; the AGBS section references explain the "why" without being load-bearing for the "what."

---

## Standalone vs Kernel-paired loading

Current release embeds the core behavioral anchors (`§2300`, `§2400`, `§2401`) verbatim so the pack works standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the RolePack file's Section 1 (Scope and loading model) for current status.

If the Kernel RolePack is loaded alongside this pack, the Kernel's versions of the anchors govern. The embedded copies will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

## Version alignment

The Guard RolePack references a specific AGBS canonical mint via the `Source:` header line. When AGBS is re-minted and the §1350, §1370, §11400, or §2300/§2400/§2401 sections cited have changed in a behaviorally-meaningful way, this pack is re-reviewed and re-minted at the appropriate version. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance of §1520) do not require a re-mint of this pack.

The repo-sweep tooling planned under release plan §3.24 is designed to catch cases where this pack drifts out of alignment with the current AGBS canonical head.

---

## License

The Agentic Action Guard RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
