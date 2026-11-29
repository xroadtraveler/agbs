# Contributing to AGBS

Thank you for your interest in the AGBS protocol suite. This document explains how to propose changes, what the review flow looks like, and how canonical minting works for contributions from outside the core maintainer group.

## Before you open an issue or PR

1. Read the relevant spec section(s) and [`VERSIONING.md`](VERSIONING.md).
2. Search existing issues to see whether your concern has already been raised.
3. If your contribution would change normative requirements (MUST, SHOULD, MAY), read AGBS §9000 (Change & Version Governance Framework) first. The MAJOR / MINOR / PATCH classification determines what's feasible in which release line.

## Types of contributions

### Spec clarifications (PATCH-class)

Wording fixes, cross-reference repairs, non-normative explanatory additions. Open an issue using the **Spec Clarification** template. PRs welcome for anything that doesn't shift interpretation. See AGBS §9310.

### Additive proposals (MINOR-class)

New sections, new MAY-level requirements, new `x_*` extension field reservations, new overlay or piton type proposals. Open an issue first to discuss scope before opening a PR. See AGBS §9320.

### Breaking proposals (MAJOR-class)

Removing, weakening, or inverting a MUST or SHOULD; renaming a section anchor; changing a normative field name. These land only in MAJOR releases per the deprecation lifecycle in [`VERSIONING.md`](VERSIONING.md). Open an issue to discuss; expect a long path. See AGBS §9330.

### Interoperability questions

If you're integrating AGBS with another system (MCP, OWASP LLM Top 10, NIST AI RMF, etc.) and have a question about alignment, use the **Interoperability Question** template.

### Bug reports

For factual errors in the spec, broken links, or canonization-pipeline issues, use the **Bug Report** template.

### RolePack contributions

For changes to an existing RolePack under [`rolepacks/`](rolepacks/), open a PR against the specific rolepack file. For proposals of entirely new RolePacks, open an issue first to discuss scope and whether the proposed rolepack fits the suite's conformance expectations.

## Pull request flow

1. Fork the repo. Create a branch off `main` named `<kind>/<short-slug>`, e.g. `fix/section-4410-cross-ref` or `add/x-extension-reservation-foo`.
2. Make your changes. Keep the scope tight; one logical change per PR.
3. If you're changing the canonical spec text, you are proposing **working-draft edits**, not minting a new canonical. Canonical minting is performed by the maintainer as part of the release cycle (see "Canonization for outside contributors" below).
4. Open a PR against `main`. Fill in the PR template. Reference the issue your PR addresses.
5. Expect review discussion. Protocol changes get careful review; PATCH-class wording fixes get lighter review.
6. Once accepted, your change lands on the working draft. It becomes part of the next canonical mint at the next scheduled release.

## Where to edit

The repository is organized so that a stranger landing on the repo can find the current spec quickly, but a contributor opening a PR edits the authoritative source. Those are two different places:

- **For reading:** the root-level mirrors at `agbs.md`, `ukos.md`, `ekos.md` are byte-identical copies of the current canonical mint. Use these when citing the spec or linking to it.
- **For editing:** open PRs against the authoritative canonical in `spec/<protocol>/`. The root mirrors are regenerated from the canonical at each mint; edits made to a mirror directly would be overwritten at the next mint.

If you're unsure which file to open against, start with the authoritative file in `spec/<protocol>/`. The maintainer will redirect if a different path is needed.

## Canonization for outside contributors

AGBS uses a canonical minting procedure (§4408) to produce hash-verified, timestamp-anchored protocol artifacts. Outside contributors do not mint canonicals directly. The flow is:

1. Contributor opens PR against the working draft.
2. Maintainer reviews and merges accepted changes to the working draft.
3. On the next release cadence, the maintainer runs the canonization pipeline, producing a new canonical artifact (piton) and its paired manifest.
4. The new mint supersedes the prior mint via the manifest `supersedes` block, preserving the chain per §9400.

This separation keeps the canonization mint authority under a single steward while leaving spec evolution open to community contribution.

## Style and formatting

- Spec text: no em-dashes in normative prose. Use commas, semicolons, parentheses, or sentence breaks. En-dashes acceptable for numeric ranges only.
- Section anchors follow `#agbs-<section-id>` format, e.g. `#agbs-4410-3`.
- Code fences: explicit language tags (```python```, ```yaml```, ```json```, ```markdown```). Avoid 4-space-indented code blocks; they are vulnerable to silent whitespace normalization in some markdown renderers.
- Version format: dots, not underscores. `v1.0.0`, not `v1_0_0`.
- Line endings: LF (Unix-style), not CRLF. The canonicals are byte-stable and require LF per AGBS §4215. Configure your editor accordingly; `.gitattributes` at the repo root enforces this.

## Governance

AGBS is currently stewarded by a single maintainer. Governance posture is informal during pre-release and early v1.x. A more formal governance model (steering committee, RFC process) is anticipated as the project matures and will be documented in a future GOVERNANCE.md if and when it's established.

## Licensing of contributions

By submitting a contribution, you agree that your contribution is licensed under the Apache License 2.0, consistent with the project license. No Contributor License Agreement (CLA) or Developer Certificate of Origin (DCO) sign-off is required at present; this may change if the project adopts a formal governance structure or if downstream adoption pressures (enterprise contributors, legal review) make one necessary.

## Questions

For anything that doesn't fit an issue template, use the Discussions tab once enabled, or reach out via the contact in [`SECURITY.md`](SECURITY.md) for security-adjacent questions.
