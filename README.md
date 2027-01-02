# AGBS — AI Governance & Behavior Standards

AGBS is an open governance protocol for AI assistant behavior. It specifies normative requirements for how AI assistants should behave across session boundaries, how their outputs should be structured for auditability, and how governance-relevant state (decisions, attestations, supersessions) persists as hash-verified artifacts called **pitons**. Two overlays compose on top: UKOS for personal / consumer contexts, EKOS for enterprise contexts.

**License:** Apache 2.0
**Status:** AGBS v1.1.0 stable (2026-12-30); UKOS v1.0.0 and EKOS v1.0.0 (2026-12-13)
**Spec:** [`agbs.md`](agbs.md) · [`ukos.md`](ukos.md) · [`ekos.md`](ekos.md) | **Stability:** [`VERSIONING.md`](VERSIONING.md) | **Changelog:** [`CHANGELOG.md`](CHANGELOG.md)

## What is AGBS?

AGBS governs AI assistant behavior at the protocol level. It covers:

- Behavior and collaboration controls for AI agents (§2000 ABCL, §3000 ACLWC).
- A persistence artifact protocol for governance-relevant state (§4000 PAP), including canonical minting (§4408), manifest schema (§4410.2), and title block schema (§4410.3).
- Software collaboration, testing, compliance, and attestation layers (§5000 through §8800).
- Change and version governance (§9000), a Security Considerations chapter (§11000), and IANA considerations (§12000).

The suite:

- **AGBS** is the base, normative protocol.
- **UKOS** is the personal / consumer overlay. It attaches to AGBS for single-user deployments without altering AGBS requirements.
- **EKOS** is the enterprise overlay. It attaches to AGBS for organizational deployments on the same non-altering basis.

## Reading the spec

The three protocol specifications are available at stable, well-known paths at the repository root:

- [`agbs.md`](agbs.md) — the base AGBS protocol specification
- [`ukos.md`](ukos.md) — the UKOS personal overlay specification
- [`ekos.md`](ekos.md) — the EKOS enterprise overlay specification

These root-level files are **byte-identical mirrors** of the current canonical mint of each protocol. The canonical mints themselves, with their paired manifests and full supersession chain, live under [`spec/`](spec/). The canonical in `spec/<protocol>/` is authoritative; the root-level file is a mirror provided for discoverability and stable citation. If the two ever disagree (merge error, partial update), the file under `spec/<protocol>/` wins and the mirror is corrected.

For citing the spec in external work, either path is acceptable, but the timestamped canonical path under `spec/<protocol>/` plus its sha256 from the manifest provides the strongest provenance.

## Repository layout

```
agbs.md                            Stable mirror of current AGBS canonical
ukos.md                            Stable mirror of current UKOS canonical
ekos.md                            Stable mirror of current EKOS canonical
spec/                              Authoritative canonical artifacts (pitons)
  agbs/                              AGBS current head + manifest + superseded chain
  ukos/                              UKOS current head + manifest + superseded chain
  ekos/                              EKOS current head + manifest + superseded chain
rolepacks/                         AGBS-conformant role definitions for AI agents
                                   12 reference RolePacks across foundation,
                                   persistence, conformance, software-dev, and
                                   safety families. See rolepacks/README.md for
                                   the catalog and rolepacks/DEPENDENCIES.md for
                                   the AGBS-section-to-RolePack dependency map.
docs/                              Companion documents organized into topic
                                   subdirs (philosophy/, cross-language-testing/,
                                   summaries/, reference/). See docs/README.md
                                   for the catalog.
.github/                           Issue and PR templates
VERSIONING.md                      Public-facing stability policy
CHANGELOG.md                       Release-level change history
CONTRIBUTING.md                    How to propose changes
CODE_OF_CONDUCT.md                 Contributor Covenant v2.1
SECURITY.md                        Vulnerability reporting
LICENSE                            Apache License 2.0
```

Each protocol's current canonical mint lives at the top of its `spec/<protocol>/` folder, paired with a manifest JSON. Superseded mints move into `spec/<protocol>/superseded/` as the supersession chain grows. See AGBS §4408 (Canonical Minting) and §9400 (Supersession) for the normative protocol.

## Quickstart

1. Read [`agbs.md`](agbs.md), starting with §1000 (Foundations) and §4000 (Persistence Artifact Protocol).
2. If deploying for a personal or consumer context, read [`ukos.md`](ukos.md) next.
3. If deploying for an enterprise context, read [`ekos.md`](ekos.md) next.
4. For stability guarantees once v1.0.0 ships, read [`VERSIONING.md`](VERSIONING.md).
5. If you want to try AGBS behavior in an AI session before reading the full spec, start with a RolePack from [`rolepacks/`](rolepacks/). The Coding RolePack is a good first touch; the Kernel RolePack is the always-active floor other packs stack on.

## Status

AGBS is at **v1.1.0 stable** (2026-12-30); UKOS and EKOS remain at **v1.0.0 stable**, first released 2026-12-13.

| Protocol | Version | Canonical mint                              |
| -------- | ------- | ------------------------------------------- |
| AGBS     | v1.1.0  | `AGBS_v1.1.0_Piton__2026-12-30_191752-0800` |
| UKOS     | v1.0.0  | `UKOS_v1.0.0_Piton__2026-11-29_184458-0800` |
| EKOS     | v1.0.0  | `EKOS_v1.0.0_Piton__2026-11-29_184712-0800` |

See [`VERSIONING.md`](VERSIONING.md) for the backward-compatibility commitments that apply across the v1.x line, [`CHANGELOG.md`](CHANGELOG.md) for release history, and each protocol's [`spec/<protocol>/<canonical>.md.manifest.json`](spec/) for the sha256 and supersession chain.

Pre-release v0.x artifacts are archived and not supported post-v1.0.0.

## Related

- **SSSC** (Session State Segment-Chaining): a force-multiplier layer that composes with AGBS. Released on its own version line post-AGBS-v1.0.0; separate repository.
- **`.artc` tooling**: reference tooling for the `.artc` persistence artifact container format defined in AGBS §4240. Separate repository.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to propose spec changes, file interoperability questions, and understand the canonization workflow.

## Security

See [`SECURITY.md`](SECURITY.md) for how to report vulnerabilities. Please do not file public issues for security concerns.

## Code of Conduct

See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
