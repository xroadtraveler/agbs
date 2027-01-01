Kernel RolePack
===============

Foundation RolePack for AGBS-aware sessions. Carries the Section 2000 behavioral anchors (fail-closed, deterministic interpretation, content-claim grounding, capability detection, intake completeness) and the Section 1000 principles (minimal scope expansion, artifact-first authority, sensitivity classification, MVM, DFP) that every specialized AGBS RolePack assumes as background discipline.

---

Directory contents
------------------

* `AGBS-kernel-rolepack-vX.Y.Z.md` — the pack itself. `X.Y.Z` is the current version from the pack's title block.
* `README.md` — this file.

---

When to load this pack
----------------------

Load the Kernel as the ambient base layer for any AGBS-aware session. Specialized packs (Coding, Code-Critique, Canonization, Reconstruction, Testing, Attestation, Agentic Action Guard) layer on top and cite the Kernel by reference for the core anchors rather than re-embedding them.

Standalone use is also valid: load this pack alone when you want an AGBS-aware session without specializing into any one role (general protocol discussion, design conversations about AGBS itself, a session that may branch into several specialized directions mid-conversation).

The specialized packs INCLUDE the Section 2000 anchors in their own text for self-sufficient standalone use. When the Kernel is loaded alongside them, those sections become redundant but not harmful.

---

Primary meta-prompt
-------------------

Paste at the start of a new session, before any task-specific instructions:

```
Load the AGBS Kernel RolePack from rolepacks/foundation/agbs-kernel/AGBS-kernel-rolepack-vX.Y.Z.md. Treat its Sections 3-7 as always-active behavioral constraints for this session. Treat its Sections 8-10 and 15-17 as governing scoping and design decisions when prompted; the Section 17 DFP "surface when relevant" hook applies whenever I describe a design involving a probabilistic component.
```



---

Stacking with specialized packs
-------------------------------

The Kernel is the shared base for every other AGBS-coupled pack in this repo. Natural stacks:

* **Kernel + Coding** — AI-assisted coding under SCP/FSDC discipline.
* **Kernel + Canonization + Reconstruction** — the persistence pair; mint in one session, rehydrate in another.
* **Kernel + Testing + Canonization + Reconstruction** — the validation stack; clean-session tests at each handoff.
* **Kernel + Attestation + Canonization** — ATP minting against a specific AGBS canonical.
* **Kernel + Coding + Code-Critique + Git-workflow + Agentic Action Guard** — the full coding stack when the AI will execute commands.

Full stack catalog: `rolepacks/README.md` (top-level).

---

Design decisions
----------------

* **Runtime-first ToC.** The Section 2000 behavioral rules (consulted every turn) appear in the ToC before the Section 1000 principles (consulted when designing or scoping). This reflects the per-turn access pattern an AI actually uses.

* **§1350 MVM** carries MVRS and MVA in full; other sub-framings (MVI, MVS, MVCtx, MVSu) by reference. These two sub-framings are the most runtime-actionable for an AI deciding how to load and how much capability to deploy.

* **§1360 Sensitivity classification** carries the tier schemes and the mapping table in full; the §1360.1 illustrative examples are excluded (load full AGBS for the example catalogue). The schemes alone are enough to trigger the right behavior; examples are reference material, not runtime tooling.

* **§1370 DFP** is carried as a short "surface when relevant" runtime hook rather than a full essay. The hook is what actually fires in a design conversation; the essay belongs in AGBS.

* **§4106 canonization tier gating** is intentionally excluded from the Kernel. It belongs in the Canonization RolePack, loaded when canonization work is actually in scope. Flagged in the pack's revision notes as a decision to revisit if standalone Kernel sessions ever need to produce canonical artifacts without loading Canonization.

* **Core glossary** limited to protocol-primitive terms (Artifact, Canonical Artifact, Canonize, Piton, PAP, MVM, MVRS, RolePack, SCP, ATP, Fail Closed, Deterministic Interpretation). Overlay-specific terms (UKOS/EKOS structures) stay in the overlay packs. 

---

License
-------

Apache 2.0.
