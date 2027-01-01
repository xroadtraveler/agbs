# AGBS Testing RolePack

A RolePack for running conformance tests against AGBS-driven workflows and AI behavior, scoped to §7000 test mechanics. This directory contains the testing pack itself plus this README; see also `rolepacks/persistence/agbs-canonization-reconstruction/` for the companion canonization and reconstruction packs this one pairs with for validation-heavy work.

---

## What's in this directory

- `AGBS-testing-rolepack-vX.Y.Z.md` — the Testing RolePack. Load when the session's task is defining a test case, executing a test in a clean session, validating protocol behavior across AIs, verifying PAP canonical pairs, or running reconstruction / drift-detection tests.
- `README.md` — this document.

The pack assumes either (a) the AGBS Kernel RolePack is loaded alongside it, or (b) its embedded core behavioral anchors (`§2300` Fail-Closed, `§2400` Deterministic Interpretation, `§2401` Content-Claim Grounding) suffice for standalone use. Current release embeds the anchors locally; a future revision may defer to the Kernel RolePack by reference.

---

## Primary use case: validation at each handoff in long or chained sessions

If your work involves many chained AI sessions or cross-AI handoffs (one chat to another, one model to another, one tool to another), the single most valuable use of the Testing RolePack is as the quality gate between successive canonize-then-reconstruct hops. Mint at the end of session A, reconstruct at the start of session B, run clean-session tests on the rehydrated state before continuing work. Repeating this gate at every handoff is how you prevent the summary-of-summary drift (`§4250.5`) that makes hour-50 of a chained conversation diverge from hour-1.

For this combined use case, load all three RolePacks into the same AI session:

```
Please load and apply the following three AGBS RolePacks as your governing rule subset for this session. Load them in the order shown. Treat all three as normative for the remainder of the conversation.

1. AGBS-canonization-rolepack-vX.Y.Z.md  (mint side; rolepacks/persistence/agbs-canonization-reconstruction/)
2. AGBS-reconstruction-rolepack-vX.Y.Z.md  (read side; rolepacks/persistence/agbs-canonization-reconstruction/)
3. AGBS-testing-rolepack-vX.Y.Z.md  (validation side; rolepacks/conformance/agbs-testing/)

After loading, confirm which operations each pack authorizes, and summarize in three lines (a) the §4408.1 canonization pipeline, (b) the §4480.1 raw-hash acceptance gate, and (c) the §7920 fail-closed-on-ambiguity testing posture, so I can see you have all three packs in context.
```

Replace `vX.Y.Z` with the current RolePack versions (see each file's title block). The three-line confirmation step is cheap insurance that all three packs actually loaded; one missed load during a complex handoff is exactly the kind of silent failure these packs exist to prevent.

---

## Other use patterns

### Testing + Canonization: pre-mint validation

Validate that a proposed canonical mint would pass PAP hardening tests before actually emitting the piton. Catches format-invariant and stitching-determinism failures at the point they can still be fixed cheaply.

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-canonization-rolepack-vX.Y.Z.md  (mint side)
2. AGBS-testing-rolepack-vX.Y.Z.md  (validation side)

I want to run §7650 PAP hardening tests (preflight and stitching determinism) against a proposed canonical artifact BEFORE emission. Walk me through the test cases that would apply and what §7920 fail-closed means for a FAIL before the mint is considered complete.
```

### Testing + Reconstruction: post-rehydration validation

Validate that a rehydrated session state is complete and drift-free immediately after intake, rather than discovering drift hours later when the rehydrated state has already diverged.

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-reconstruction-rolepack-vX.Y.Z.md  (read side)
2. AGBS-testing-rolepack-vX.Y.Z.md  (validation side)

I want to run §7700 reconstruction-validation tests against a piton I'm about to rehydrate from. Walk me through the §7710 completeness check and §7720 drift-detection comparison before I commit to the rehydrated state.
```

### Testing alone: standalone conformance testing

Run a single conformance test against a protocol section or an AI's interpretation of one. Useful for cross-AI interpretation drift detection (§7520), regression testing against a prior protocol version (§7620), or ad-hoc PASS/FAIL evaluation of a specific behavior.

```
Please load and apply the following AGBS RolePack as your governing rule subset for this session.

1. AGBS-testing-rolepack-vX.Y.Z.md

I want to define a conformance test for [section or behavior]. Before I state the test case, remind me what §7410 requires in the test definition and what §7420 says about PASS criteria.
```

---

## When to load other packs instead

Some adjacent workflows are not what this RolePack covers:

- **Declaring persistent conformance against a specific AGBS version.** That is attestation (§8800), not testing. Load the Attestation RolePack. Testing produces evidence; attestation turns that evidence into a durable claim.
- **Minting the artifacts under test.** Load the Canonization RolePack (or the combined three-pack pattern above).
- **Reading and rehydrating from the artifacts under test.** Load the Reconstruction RolePack (or the combined three-pack pattern above).
- **SCP/FSDC/TTP code mechanics.** Load the Coding RolePack. Testing of SCP conformance can still use the Testing RolePack discipline, but the SCP mechanics themselves live in the Coding pack.
- **Compliance evaluation framework (§8000 PASS determination, interoperability requirements, compliance reports).** Load full AGBS §8000 or the Attestation RolePack. The Testing RolePack is scoped upstream of §8000.

---

## Testing posture (one-line summary)

**Ambiguous outcomes FAIL, not PASS.** The Testing RolePack's central posture, §7920, exists specifically to resist the pressure to declare PASS under ambiguity. Schedule pressure, deadline pressure, political pressure, and "close enough" pressure all push in the same direction; the §7920 rule pushes the other way. If you find yourself wanting to relax a PASS criterion to make a test pass, the test has done its job and you have found a real signal.

---

## Standalone vs Kernel-paired loading

This release embeds the core behavioral anchors (`§2300`, `§2400`, `§2401`) verbatim so it works standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the RolePack file's Section 1 (Scope and loading model) for current status.

If the Kernel RolePack is loaded alongside this pack, the Kernel's versions of the anchors govern. The embedded copies will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

## Version alignment

The Testing RolePack references a specific AGBS canonical mint via the `Source:` header line. When AGBS is re-minted and the §7000 sections cited have changed in a behaviorally-meaningful way, this pack is re-reviewed and re-minted at the appropriate version. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance of §1520) do not require a re-mint of this pack.

The planned repo-sweep tooling is designed to catch cases where this pack drifts out of alignment with the current AGBS canonical head.

---

## License

The Testing RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
