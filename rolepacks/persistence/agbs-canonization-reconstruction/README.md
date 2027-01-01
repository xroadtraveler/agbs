# AGBS Persistence RolePacks

Two companion RolePacks for making AGBS-aware persistence work across AI sessions, models, and chats. The mint side and the read side are intentionally separate; this README explains when to use which, how to use them together, and why they are not currently shipped as one combined document.

---

## What's in this directory

- `AGBS-canonization-rolepack-vX.Y.Z.md` — the MINT side. Load when your task is to canonize a document (draft the title block, run the `§4408.1` pipeline, emit a paired manifest, pass the preflight gate).
- `AGBS-reconstruction-rolepack-vX.Y.Z.md` — the READ side. Load when your task is to accept a piton, verify it against its paired manifest, rehydrate session state from it, detect drift, or reconstruct from a stale or incomplete artifact.
- `README.md` — this document.

Both RolePacks assume either (a) the AGBS Kernel RolePack is loaded alongside them, or (b) their embedded core behavioral anchors (`§2300` Fail-Closed, `§2400` Deterministic Interpretation, `§2401` Content-Claim Grounding) suffice for standalone use. Current release embed the anchors locally; a future revision may defer to the Kernel RolePack by reference.

---

## Cross-session persistence (the common use case)

If you want to carry session state across AI boundaries (one chat to another, one model to another, one tool to another), you want BOTH packs. Canonize at the end of the first session; reconstruct at the start of the second. The resulting piton (a Session-State Piton, or SSP) is the portable persistence token.

For this combined use case, load both RolePacks into the same AI session with a single meta-prompt. Example:

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown. Treat both as normative for the remainder of the conversation.

1. AGBS-canonization-rolepack-vX.Y.Z.md  (mint side)
2. AGBS-reconstruction-rolepack-vX.Y.Z.md  (read side)

After loading, confirm which operations each pack authorizes and summarize the §4408.1 canonization pipeline in two lines, so I can see you have both packs in context.
```

Replace `vX.Y.Z` with the current RolePack version (see each file's title block). The confirmation step is a cheap sanity check that both packs actually loaded into context, which matters more than usual when you are about to trust an AI to mint or verify canonical artifacts.



### Adding Testing for validation at each handoff

If your work involves many chained sessions or cross-AI handoffs, consider loading the Testing RolePack alongside these two. Testing provides the §7310 clean-session discipline, §7320 raw-hash intake gate, and §7700 reconstruction-validation tests that let you catch drift at each handoff, rather than discovering it hours later when the rehydrated state has already diverged. See `rolepacks/conformance/agbs-testing/README.md` for the Testing pack's own meta-prompt patterns.

---

## When to load just one pack

Not every session needs both sides. Load only the pack your role actually requires. This follows the AGBS Minimum Viable Rules Subset (MVRS) principle (`§1350`): load the smallest rule subset sufficient for the role.

### Canonization RolePack only

- You are building the AI backend of a canonization tool, and your backend only mints.
- You are running a single-session task whose output is a canonical artifact (a protocol mint, a deck, a saved project file) and you have no plans to consume pitons in the same session.
- You are generating pitons that other agents or tools will consume separately.

### Reconstruction RolePack only

- You are building the AI backend of a verification or audit tool, and your backend only reads.
- You are starting a session from a piton someone else minted, and your task is purely to rehydrate and continue, not to produce new pitons.
- You are performing a drift audit across a corpus of existing pitons without modifying them.

### Both

- You want portable cross-session persistence (the use case above).
- You are doing exploratory work where you might both consume existing pitons and produce new ones in the same session.
- You are the author or steward of the AGBS protocol itself, and your workflow routinely involves reading prior mints and producing new ones.

---

## Why two separate packs, not one combined pack

The short answer: two crisp named roles beat three overlapping options, and the maintenance surface is smaller.

The longer reasoning:

1. **Token cost.** A canonization tool's AI backend does not need the SCDC machinery or SSP-SCHEMA loaded; a consumer does not need the MAA pipeline or TITLEBLOCK-SCHEMA loaded. A combined pack roughly doubles the context cost for every narrow-role use. AGBS MVRS principle (`§1350`) favors the smallest sufficient subset.

2. **Maintenance burden with content-divergence risk.** Every content change to Canonization or Reconstruction would have to propagate to a third combined document. The repo-sweep tooling (release plan §3.24) catches version drift but not content drift (e.g., a rule tightened in the narrow pack but not the combined one). Over time a combined pack tends to become a stale copy unless it is explicitly re-synced, and nothing in the repo forces that sync.

3. **A clear README closes most of the convenience gap.** The combined-use meta-prompt snippet above is two lines of copy-paste; the delta between loading one combined file and loading two paired files is small, and the README makes the pair pattern discoverable in one glance.

4. **Precedent concern.** Shipping a combined persistence pack would make the next question whether to ship combined coding-plus-critique, combined attestation-plus-verification, and so on. Pack proliferation is easier to avoid than to unwind.

5. **MVRS clarity for new users.** With two packs, each is a crisp named role. With three, the question "which one should I load?" becomes harder to answer, especially for less-sophisticated users.

### We may ship a combined pack in the future

If the user base turns out to want a single combined Canonization-Reconstruction RolePack strongly enough to justify the maintenance cost, we may add one in a future release. Signals that would push us toward adding it:

- Repeated user feedback that the two-file load pattern is confusing despite this README.
- Evidence that the combined use case dominates the narrow-role use cases in practice (the common case drives the default).
- Maintenance tooling that keeps a combined pack byte-exactly in sync with its constituents without manual effort.

Until then, the paired approach stands.

---

## Version alignment

The two packs in this directory ship at matching versions as a release pair. When one is re-minted, the other is re-reviewed and re-minted at the same version if any shared ground has shifted. Both reference a specific AGBS canonical mint via the `Source:` header line in each file.

The planned repo-sweep tooling  is designed to catch cases where the two packs drift out of alignment with each other or with the current AGBS canonical head.

---

## Standalone vs Kernel-paired loading

Current release embed the core behavioral anchors (`§2300`, `§2400`, `§2401`) verbatim in each pack so they work standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the individual RolePack files' Section 1 (Scope and loading model) for the current status.

If the Kernel RolePack is loaded alongside these packs, the Kernel's versions of the anchors govern. The embedded copies in these packs will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

## License

Both RolePacks are licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
