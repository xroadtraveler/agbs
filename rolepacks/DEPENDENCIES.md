# RolePack Dependencies

AGBS-section-to-RolePack dependency mapping. Reference document for maintainers reviewing which RolePacks need attention when AGBS is re-minted, and as design input for the planned repo-sweep tool.

This file is NOT a loading guide. For "which pack to load," see `README.md`. For per-pack details, see each pack's directory README.

---

## Purpose

When AGBS is re-minted, not every RolePack needs re-reviewing. Each pack cites a specific subset of AGBS sections. If AGBS changes a section a given pack cites in a behaviorally-meaningful way, that pack needs a review-and-reversion pass. If AGBS changes a section no pack cites, or changes a section only in non-behavioral ways (hygiene, renumbering within tolerance), no pack action is required.

This file maps the dependency graph so the review decision is deterministic rather than judgment-based.

### Dual use

1. **Human-readable manual-review aid** — when a new AGBS mint lands, a maintainer reads the mint's `supersedes` manifest notes, identifies which sections changed, and uses this file to compile the list of packs to re-review.
2. **Design input for the repo-sweep tool** — a future tool will grep each pack's `Source:` line and section citations against a new AGBS canonical to automate the flag-for-review step. The structure of this file is kept simple enough to port to a machine-readable form (YAML or JSON) when that tool lands.

---

## Reverse lookup: AGBS section → RolePacks that cite it

Grouped by AGBS section family. "Cited by" = packs whose compliance self-check, embedded rule text, or normative rule content depends on the cited section.

### Section 1000 (Principles)

| AGBS section | Cited by                                                   |
| ------------ | ---------------------------------------------------------- |
| §1310        | Kernel                                                     |
| §1320        | Kernel                                                     |
| §1330        | Kernel                                                     |
| §1340        | Kernel, Code-Critique                                      |
| §1350 MVM    | Kernel, Code-Critique, Agentic Action Guard                |
| §1350 MVRS   | Kernel (added in AGBS v1.0.0 `2026-12-11_155012` mint)     |
| §1350 MVA    | Kernel, Code-Critique                                      |
| §1360        | Kernel                                                     |
| §1370 DFP    | Kernel, Code-Critique, Agentic Action Guard                |
| §1610        | Testing                                                    |
| §1620        | Testing                                                    |

### Section 2000 (Core rules)

| AGBS section     | Cited by                                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| §2200            | Kernel                                                                                                               |
| §2250 (CDL)      | Kernel                                                                                                               |
| §2250.6          | Kernel                                                                                                               |
| §2300            | Kernel, Canonization, Reconstruction, Testing, Attestation, Coding, Code-Critique, Agentic Action Guard (embedded)   |
| §2400            | Kernel, Canonization, Reconstruction, Testing, Attestation, Coding, Code-Critique, Agentic Action Guard (embedded)   |
| §2401            | Kernel, Canonization, Reconstruction, Testing, Attestation, Coding, Code-Critique, Agentic Action Guard (embedded)   |
| §2500            | Kernel                                                                                                               |
| §2700            | Kernel                                                                                                               |
| §2800            | Kernel                                                                                                               |
| §2850 (PUA)      | Kernel, Coding, Code-Critique                                                                                        |

**Note:** §2300, §2400, §2401 are embedded verbatim in every AGBS-coupled specialized pack for self-sufficient standalone use. A behaviorally-meaningful change to any of these three affects every pack in the suite and is the highest-priority review signal.

### Section 3000 (Reconstruction workflow)

| AGBS section     | Cited by                      |
| ---------------- | ----------------------------- |
| §3330            | Reconstruction, Testing       |
| §3350 / §3351    | Reconstruction                |
| §3352            | Reconstruction                |

### Section 4000 (Persistence Artifact Protocol)

| AGBS section               | Cited by                                            |
| -------------------------- | --------------------------------------------------- |
| §4106 (tier gating)        | Canonization, Attestation                           |
| §4250 family (§4250.1-7)   | Reconstruction                                      |
| §4370.10 / §4370.11 (Markdown content preservation / horizontal rule) | Canonization |
| §4375 (algorithm-agile hash) | Canonization, Reconstruction, Attestation         |
| §4380 family (§4380.1-5)   | Reconstruction                                      |
| §4390                      | Canonization (brief), Reconstruction                |
| §4400 / §4401 / §4407      | Canonization                                        |
| §4402 (UTC normalization)  | Reconstruction                                      |
| §4408.1 pipeline           | Canonization, Attestation (brief)                   |
| §4408.1.1 (header-scoped)  | Canonization                                        |
| §4409 (alignment)          | Canonization, Attestation                           |
| §4410 (emission)           | Canonization                                        |
| §4410.1 (fallback)         | Canonization                                        |
| §4410.2 (manifest schema)  | Canonization, Reconstruction, Attestation           |
| §4410.3 (TITLEBLOCK)       | Canonization, Attestation                           |
| §4411 (whitespace)         | Canonization                                        |
| §4413 (PFP)                | Canonization (brief), Reconstruction (brief)        |
| §4414 (SSP schema)         | Canonization (brief), Reconstruction                |
| §4480.1 (raw hash)         | Canonization, Reconstruction, Testing, Attestation  |
| §4480.2 / §4480.3          | Reconstruction                                      |
| §4480.4 / §4480.4.1        | Canonization, Testing (via §7650)                   |
| §4480.5-§4480.8 (stitching)| Testing (via §7650.2)                               |
| §4480.9                    | Canonization                                        |

### Section 5000 (Output Behavior)

| AGBS section          | Cited by |
| --------------------- | -------- |
| §5000 (output behavior rules) | Testing (as a referenced source of output behavior rules in §1620 focused-excerpt testing) |

### Section 6000 (SCP / FSDC / TTP)

| AGBS section          | Cited by                |
| --------------------- | ----------------------- |
| §6410 (SCP structural)| Coding, Code-Critique   |
| §6410.1 (SCP applicability, data-only files) | Coding                  |
| §6410.1.1 / §6410.1.2 | Code-Critique           |
| §6410.2.1 (sentinel)  | Coding, Code-Critique   |
| §6410.3 (beacons)     | Coding, Code-Critique   |
| §6410.4 (Sub-Tier ID) | Coding, Code-Critique   |
| §6410.5 / §6410.5.1   | Coding, Code-Critique   |
| §6410.7 (closure)     | Coding, Code-Critique   |
| §6410.9.5 (literals)  | Coding, Code-Critique   |
| §6410.10.1 (canonical Python reference) | Coding    |
| §6410.11 / §6410.12   | Coding, Code-Critique   |
| §6410.13 (ASCII)      | Coding, Code-Critique   |
| §6410.14 (FSDC)       | Coding, Code-Critique   |
| §6410.14.1 (rich)     | Coding, Code-Critique   |
| §6410.14.2 (variant)  | Coding, Code-Critique   |
| §6410.14.3 (anti-slop)| Coding, Code-Critique   |
| §6410.14.4 (not applicable) | Coding, Code-Critique |
| §6410.14.5 (constructors)   | Coding, Code-Critique |
| §6415 (breakout codeboxes)  | Coding                |
| §6550 (post-change)   | Coding                  |

### Section 7000 (Testing)

| AGBS section              | Cited by |
| ------------------------- | -------- |
| §7100 - §7900 (full)      | Testing  |

**Note:** Testing cites §7000 as a whole, including every sub-family (§7100 objectives, §7200 scope, §7300 session, §7400 structure, §7500 cross-AI, §7600 regression, §7650 PAP hardening, §7700 reconstruction validation, §7800 artifact handling, §7900 workflow stability). Any behaviorally-meaningful change in §7000 affects Testing.

### Section 8000 (Compliance / Attestation)

| AGBS section          | Cited by                         |
| --------------------- | -------------------------------- |
| §8220                 | Attestation                      |
| §8500 (compliance reports, for distinction) | Attestation (brief) |
| §8620 (compliance invalidation) | Attestation (via §11 Attestation Lifecycle) |
| §8800 - §8880 (ATP)   | Attestation                      |

**Note:** The §8100-§8700 subsections of §8000 (compliance objectives, scope declaration, evaluation outcomes, interoperability, reporting, stability, feedback loop) are NOT currently covered by any specialized pack. Changes to those live in full AGBS only.

### Section 10000 (Environmental Considerations)

| AGBS section                            | Cited by     |
| --------------------------------------- | ------------ |
| §10240 (Mechanism Right-Sizing Goal, MVA environmental hook into §1350) | Code-Critique |

### Section 11000 (external frameworks)

| AGBS section                      | Cited by               |
| --------------------------------- | ---------------------- |
| §11400 (external-framework deferral) | Agentic Action Guard |

---

## Forward lookup: RolePack → AGBS sections it cites

Useful for the repo-sweep tool: parse the pack's section citations against a new AGBS canonical's `supersedes` notes.

### Agentic Action Guard

§2300, §2400, §2401; §1350 (MVM, MVA); §1370 (DFP); §11400.

### Attestation

§2300, §2400, §2401; §4106; §4375; §4408.1 (brief); §4409; §4410.2, §4410.3; §4480, §4480.1 (via §8850 Step 1); §8220; §8500 (brief); §8620 (via §11 Attestation Lifecycle); §8800, §8810, §8820, §8830, §8840, §8850, §8860, §8870, §8880.

### Canonization

§2300, §2400, §2401; §4106; §4350, §4352, §4354, §4355; §4370.10, §4370.11; §4375; §4390 (brief); §4400, §4401, §4404, §4407, §4407.1; §4408.1, §4408.1.1; §4409; §4410, §4410.1, §4410.2, §4410.2.5, §4410.3; §4411, §4411.2, §4411.4; §4413 (brief); §4414 (brief); §4415; §4480.1, §4480.4, §4480.4.1, §4480.9.

### Code-Critique

§2300, §2400, §2401; §1340, §1350 (MVM), §1370 (DFP); §2850; §6410, §6410.1.1, §6410.1.2, §6410.2.1, §6410.3, §6410.4, §6410.5, §6410.5.1, §6410.7, §6410.9.5, §6410.11, §6410.12, §6410.13, §6410.14, §6410.14.1, §6410.14.2, §6410.14.3, §6410.14.4, §6410.14.5; §8800 (brief, via OQ-5); §10240 (environmental MVA hook, via §7 recommended model tier).

### Coding

§2300, §2400, §2401; §2850; §6410 (structural), §6410.1, §6410.2.1, §6410.3, §6410.4, §6410.5, §6410.5.1, §6410.7, §6410.9.5, §6410.10.1, §6410.11, §6410.12, §6410.13, §6410.14, §6410.14.1, §6410.14.2, §6410.14.3, §6410.14.4, §6410.14.5; §6415; §6550.

### Kernel

§1310, §1320, §1330, §1340, §1350 (MVM, MVRS, MVA), §1360, §1370; §2200, §2250, §2250.6, §2300, §2400, §2401, §2500, §2700, §2800, §2850.

### Reconstruction

§2300, §2400, §2401; §3330; §3350, §3351, §3352; §4250 (full family §4250.1-§4250.7); §4375; §4380 (full family §4380.1-§4380.5); §4390; §4402; §4410.2 (via §4380.4 missing-manifest handling); §4413 (brief); §4414, §4414.1, §4414.2; §4480.1, §4480.2, §4480.3.

### Testing

§2300, §2400, §2401; §1610, §1620; §4000 (scope reference); §4480.1 (as hardening gate); §4480.4-§4480.8 (via §7650); §3330 (via §7710); §3350 / §4402 (via §7720); §5000 (output behavior rules referenced from §1620); §7100-§7900 (full §7000 coverage); §8000 (brief relationship).

### Standalone packs (non-AGBS-coupled)

The following packs do NOT cite AGBS normatively and are NOT affected by AGBS re-mints by themselves. Their `Source:` lines point at external material (the AGBS author's personal coding-workflow docs). AGBS re-mints do not trigger review of these packs.

- **Git-workflow** — cites §2300, §2401, §1340 only in an optional AGBS interaction note (Section 8), which is non-normative to the pack.
- **Incremental-build** — no AGBS citations; §2300, §1340 mentioned as background discipline in Section 1 note.
- **Project-scaffold** — no AGBS citations; same background note pattern.
- **Software-intake** — no AGBS citations; §2300, §2401 mentioned as background discipline in Section 1 note.

---

## What counts as "behaviorally meaningful"

Not every AGBS change triggers a RolePack re-mint. Judgment is required, but the rule of thumb:

**Behaviorally meaningful (DOES trigger review):**
- A rule's MUST / SHOULD / MAY classification changed.
- A rule's scope expanded or narrowed (new conditions, removed exceptions).
- A rule's wording changed in a way an AI would interpret differently.
- A schema field was added, removed, or renamed.
- A fail-closed trigger was added or removed.
- Section numbers that packs reference changed (requires at minimum a Source-line audit and reference update).
- New subsections were added within a family a pack cites (the pack may want to extend coverage).

**Non-behavioral (does NOT trigger review):**
- Whitespace hygiene (trailing spaces, line-ending normalization).
- Prose edits that don't change rule interpretation.
- Section renumbering within the §1520 tolerance (if that tolerance exists in the governing release plan).
- Typo fixes.
- Non-normative example edits that don't change the rule being illustrated.

When in doubt: review. The cost of an unnecessary review is small; the cost of a missed re-mint compounds over time as drift accumulates.

---

## Format notes for machine-readable conversion

This file is maintained as human-readable Markdown. A future machine-readable form (likely YAML) would mirror the structure above:

```yaml
sections:
  "§2300":
    cited_by: [Kernel, Canonization, Reconstruction, Testing, Attestation, Coding, Code-Critique, Agentic Action Guard]
    embedded_in_specialized_packs: true
  "§4408.1":
    cited_by: [Canonization, Attestation]
    embedded_in_specialized_packs: false
  # ...

packs:
  Kernel:
    cites: ["§1310", "§1320", "§1330", "§1340", "§1350", "§1360", "§1370", "§2200", "§2250", "§2250.6", "§2300", "§2400", "§2401", "§2500", "§2700", "§2800", "§2850"]
    agbs_coupled: true
  Canonization:
    cites: ["§2300", "§2400", "§2401", "§4106", "§4350", # ...]
    agbs_coupled: true
  Git-workflow:
    cites: []
    agbs_coupled: false
    source: "003_Coding_Workflow_Instructions_v0.2.1.md (external)"
  # ...
```

Keep the Markdown as the source of truth while maintenance is manual. When a tool consumes this, generate the YAML from the tables above rather than maintaining both by hand.

---

## Maintenance

Update this file whenever:

1. A RolePack adds or removes a normative AGBS citation.
2. A new RolePack is added to the suite.
3. An existing RolePack's scope changes materially.
4. A standalone pack becomes AGBS-coupled or vice versa.

Do NOT update this file for per-mint review decisions; those live in each pack's revision history.
