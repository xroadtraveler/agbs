# AGBS Code-Critique RolePack

A RolePack for compliance-oriented review of AGBS-compliant commented code. Scoped to auditing source files that already carry SCP markers and (where qualifying) FSDC blocks against §6000 conventions. Not a general-purpose code reviewer; if submitted code carries no SCP scaffolding at all, the appropriate response is to flag the absence and halt.

---

## What's in this directory

- `AGBS-code-critique-rolepack-vX.Y.Z.md` — the Code-Critique RolePack. Load when the session's task is reviewing code against FSDC declarations, SCP structural compliance, dependency justification, or scope creep.
- `README.md` — this document.

The pack assumes either (a) the AGBS Kernel RolePack is loaded alongside it, or (b) its embedded core behavioral anchors (§2300 Fail-Closed, §2400 Deterministic Interpretation, §2401 Content-Claim Grounding) suffice for standalone use.

---

## Primary use case: reviewing code against its own contracts

For a focused compliance review of an SCP-commented source file against a governing spec:

```
Please load and apply the following AGBS RolePack as your governing rule subset for this session.

1. AGBS-code-critique-rolepack-vX.Y.Z.md

I'm going to provide a source file and its governing spec. Apply the §4 evaluation priority order (contract compliance, FSDC compliance, SCP structure, dependency audit, scope creep). Report findings with the §4.8 output format, severity levels CRITICAL / MAJOR / MINOR / INFO. Do not offer rewrites; this role flags, it does not fix.
```

Replace `vX.Y.Z` with the current RolePack version (see the file's title block).

---

## Other use patterns

### Pre-commit review paired with Coding

When paired with the Coding RolePack and Git-workflow, this pack adds a review gate between generation and commit:

```
Please load and apply the following three AGBS RolePacks as your governing rule subset for this session. Load them in the order shown.

1. AGBS-coding-rolepack-vX.Y.Z.md  (writes code)
2. AGBS-code-critique-rolepack-vX.Y.Z.md  (reviews the code before I commit)
3. git-workflow-rolepack-vX.Y.Z.md  (commit discipline)

After each file is written, run the Code-Critique evaluation against that file BEFORE suggesting the three-line add/commit/push sequence. Any CRITICAL or MAJOR finding blocks the commit suggestion until resolved; MINOR and INFO findings are noted and left to my discretion.
```

### Regression review after an AGBS version bump

When AGBS is re-minted and the §6000 sections it covers may have shifted, use this pack to sweep an existing code corpus for findings that would surface under the new mint:

```
Please load and apply the following AGBS RolePack as your governing rule subset for this session.

1. AGBS-code-critique-rolepack-vX.Y.Z.md

I want to re-review a file that was previously PASS-verdict against an earlier AGBS version. The file has not changed, but AGBS has been re-minted. Walk the §4 evaluation priority order against the current AGBS canonical and report any findings that would surface now that would not have surfaced before.
```

---

## When to load other packs instead

- **Writing new code under SCP/FSDC discipline.** Load the Coding RolePack. This pack audits; Coding writes.
- **Reviewing code that carries no SCP scaffolding.** Neither this pack nor Coding fits. A General-Purpose Review RolePack is anticipated but does not yet exist; until then, code without SCP scaffolding should be routed to a general-purpose session, and this pack will halt on the precondition check.
- **Architecture review (evaluating whether the spec itself is well-designed).** Out of scope for this pack. A dedicated Architecture Review RolePack is anticipated.
- **Security review (vulnerability scanning).** Out of scope. A dedicated Security Review RolePack is anticipated.
- **Test-coverage analysis.** Out of scope. May be covered by the Testing RolePack's reconstruction and regression tests; a dedicated Test Coverage RolePack may follow in a later wave.
- **Compliance evaluation (declaring persistent conformance against a specific AGBS version).** Load the Attestation RolePack. This pack produces findings; Attestation turns the absence of findings into a durable claim.

---

## Critique posture (one-line summary)

**Contracts anchor every finding; no contract, no finding.** The Code-Critique role evaluates code against stated contracts (the governing spec, FSDC declarations, SCP structural requirements) and does not evaluate against aesthetic or stylistic preferences. If an observation cannot be anchored in a specific contract line, it does not belong in the output. When no contract exists for a given element, the pack flags the ABSENCE of the contract as a finding, not the code itself. CRITICAL and MAJOR findings block PASS verdicts; this is not overridable by operator instruction.

---

## Standalone vs Kernel-paired loading

The current draft embeds the core behavioral anchors (§2300, §2400, §2401) verbatim so it works standalone without the AGBS Kernel RolePack. A future revision may defer to the Kernel by reference once the loading convention is settled across the full RolePack suite. See the RolePack file's Section 2 (Scope) for current status.

If the Kernel RolePack is loaded alongside this pack, the Kernel's versions of the anchors govern. The embedded copies will stay byte-identical to the Kernel's versions until the defer-by-reference convention is in place.

---

## Version alignment

The Code-Critique RolePack references a specific AGBS canonical mint via the `Source:` header line. When AGBS is re-minted and the §6000 sections cited (or §1340 / §1350 / §1370 / §2300 / §2401 / §2850) have changed in a behaviorally-meaningful way, this pack is re-reviewed and re-minted at the appropriate version. Non-behavioral AGBS changes (hygiene passes, section renumbering within tolerance) do not require a re-mint of this pack.

---

## License

The Code-Critique RolePack is licensed under Apache 2.0, matching the AGBS protocol and the rest of the public AGBS repository.
