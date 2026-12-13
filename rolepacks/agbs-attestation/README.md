AGBS Attestation RolePack
=========================

A RolePack for minting and verifying AGBS Attestation Pitons (ATPs). Scoped to §8800 attestation mechanics: declaring conformance claims against a specific AGBS canonical version, verifying those claims, and handling attestation lifecycle (staleness, supersession, revocation).

---

What's in this directory
------------------------

* `AGBS-attestation-rolepack-vX.Y.Z.md` — the Attestation RolePack. Load when the session's task is issuing an ATP, verifying an ATP, or reasoning about attestation lifecycle.
* `README.md` — this document.

The pack assumes either (a) the AGBS Kernel RolePack is loaded alongside it, or (b) its embedded core behavioral anchors (§2300 Fail-Closed, §2400 Deterministic Interpretation, §2401 Content-Claim Grounding) suffice for standalone use.

---

Primary use case: minting an ATP
--------------------------------

An ATP is a piton. Minting one invokes the full §4408.1 canonization pipeline, which lives in the Canonization RolePack. For ATP minting, load both packs:

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. Load them in the order shown. Treat both as normative for the remainder of the conversation. 

1. AGBS-attestation-rolepack-vX.Y.Z.md (attestation content and verification) 
2. AGBS-canonization-rolepack-vX.Y.Z.md (mint pipeline) 

I want to mint an ATP declaring my implementation's conformance against AGBS v1.0.0. Walk me through the §8820 required fields, the §8830 scope-list hygiene, and the §4408.1 pipeline I'll need to execute to produce the final ATP + manifest pair. Treat the §8830 non-inference rule as always-active: any scope I describe in relative language gets translated into an explicit section list by me, not inferred by you.
```

Replace `vX.Y.Z` with the current RolePack versions (see each file's title block).

---

Other use patterns
------------------

### Verifying an ATP

    Please load and apply the following AGBS RolePack as your governing rule subset for this session.
    
    1. AGBS-attestation-rolepack-vX.Y.Z.md
    
    I'm going to provide an ATP file and ask you to walk me through the §8850 three-step verification: (1) ATP canonical integrity against its paired manifest, (2) attested protocol fingerprint comparison, (3) signature verification if present. Report each step's outcome precisely; do not collapse UNVERIFIABLE into INVALID.

If you need to independently obtain and verify the attested AGBS canonical as part of Step 2, also load the Reconstruction RolePack to handle that intake.

### Checking attestation lifecycle

    Please load and apply the following AGBS RolePack as your governing rule subset for this session.
    
    1. AGBS-attestation-rolepack-vX.Y.Z.md
    
    I want you to check whether a given ATP is still current. Walk me through the §8860 staleness triggers (attested canonical superseded, implementation changed, scope narrowed) and apply them to the ATP I'll provide.

### Multi-ATP verification sweep

For verifying a batch of ATPs (e.g., auditing which implementations in a repo are still current against the latest AGBS mint), the Testing RolePack adds useful discipline for the batch run itself, since multi-ATP verification is a batch of §8850 tests with FAIL-closed-on-ambiguity semantics:

```
Please load and apply the following two AGBS RolePacks as your governing rule subset for this session. 

1. AGBS-attestation-rolepack-vX.Y.Z.md (verification walk) 
2. AGBS-testing-rolepack-vX.Y.Z.md (batch-run discipline) 

I'm going to provide a set of ATPs and ask you to report verification status for each. Treat each ATP's §8850 result as an independent test outcome with its own §7920 fail-closed discipline; ambiguous results are UNVERIFIABLE, not valid.
```

---

When to load other packs instead
--------------------------------

* **Running §7000 conformance tests against protocol behavior.** Load the Testing RolePack. Testing produces evidence; attestation turns that evidence into a durable claim.
* **Minting a non-ATP piton (SSP, PFP, UCP, ECP, ADP).** Load the Canonization RolePack alone.
* **Reading or rehydrating from a piton that isn't an ATP.** Load the Reconstruction RolePack.
* **SCP/FSDC/TTP code mechanics in the implementation being attested.** Load the Coding RolePack.
* **Full §8000 compliance evaluation framework (§8100 objectives through §8700 feedback loop, excluding §8800 which is here).** Load full AGBS §8000; no specialized RolePack currently covers this material.

---

Attestation posture (one-line summary)
--------------------------------------

**The declared scope is the attested scope; nothing more.** The §8830 non-inference rule is this pack's central discipline: a consuming tool, a verifier, or an AI asked about the ATP MUST answer only what the declared scope covers. Prerequisites, supersets, subsets, and obvious implicit dependencies all stay unattested unless explicitly listed. The Note-to-AI subsection makes the AI-side version of this rule explicit: never translate vague scope into an inferred section list at mint time, and never infer broader coverage at query time.

---

Standalone vs Kernel-paired loading
-----------------------------------

The current draft embeds the core behavioral anchors (§2300, §2400, §2401) verbatim so it works standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the RolePack file's Section 1 (Scope) for current status.

If the Kernel RolePack is loaded alongside this pack, the Kernel's versions of the anchors govern. The embedded copies will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

Version alignment
-----------------

The Attestation RolePack references a specific AGBS canonical mint via the `Source:` header line. When AGBS is re-minted and the §8800 sections cited have changed in a behaviorally-meaningful way, this pack is re-reviewed and re-minted at the appropriate version. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance) do not require a re-mint of this pack.

---

License
-------

The Attestation RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
