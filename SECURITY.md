# Security Policy

The AGBS protocol suite takes security concerns seriously. This document covers how to report vulnerabilities in the specification itself and in the companion tooling.

## Scope

This policy covers:

- **The AGBS, UKOS, and EKOS specifications** published in this repository. Vulnerabilities here include ambiguities that enable security-relevant misinterpretation, normative requirements that create exploitable gaps, and errors in the Security Considerations chapters (AGBS §11000, UKOS §11000, EKOS §11000).
- **Canonical artifacts** (pitons) and their manifests. Vulnerabilities here include manifest integrity issues, supersession chain integrity issues, and canonization pipeline errors.
- **RolePacks** under `rolepacks/` to the extent they inform security-relevant agent behavior.
- **Companion documents** in `docs/` to the extent they inform security-relevant behavior.

Out of scope:

- Downstream implementations. If you're building an AGBS-conformant system, report vulnerabilities in your implementation to that implementation's maintainers. Report back to us only if the vulnerability traces to a spec defect.
- The `.artc` tooling (separate repository, separate security policy).
- SSSC (separate repository, separate security policy).

## Reporting a vulnerability

**Please do not file public GitHub issues for security vulnerabilities.**

Report security issues privately via one of:

1. **GitHub Security Advisories.** Use the "Report a vulnerability" button on the Security tab of this repository (<https://github.com/xroadtraveler/agbs/security/advisories/new>). This is preferred.
2. **Email.** Send to <xroadtraveler@gmail.com>. PGP key available on request.

In your report, please include:

- A description of the vulnerability, including which spec section(s) or artifact(s) are affected.
- An assessment of impact (what an attacker could do; who is affected).
- Any proof-of-concept or steps to reproduce.
- Your preferred credit information for the eventual public disclosure.

## Response timeline

We aim for:

- **Acknowledgment**: within 72 hours of report receipt.
- **Initial triage**: within 7 days, including severity assessment and whether the report is in scope.
- **Fix timeline**: depends on severity and change class per AGBS §9000. Most spec-level vulnerabilities require coordinated MINOR or MAJOR releases per the deprecation lifecycle in [`VERSIONING.md`](VERSIONING.md). Hotfixes for canonization-pipeline or manifest-integrity issues can land faster.

We will coordinate public disclosure with you. Default embargo window is 90 days from initial report, extendable for severe issues requiring broad implementation changes.

## Normative anchor

This file is referenced normatively by:

- AGBS §11600 (Security Reporting)
- UKOS §11500 (Overlay-specific Security Reporting reference)
- EKOS §11500 (Overlay-specific Security Reporting reference)

The authoritative scope and reporting flow is this file. Protocol-level security requirements live in the Security Considerations chapters (§11000 of each protocol).

## Attestation issues

If your report concerns an attestation framework issue (AGBS §8800), please also note:

- Which attestation field or mechanism is affected.
- Whether the issue allows false attestation (claim conformance you don't meet) or denial of attestation (block legitimate conformance claims).
- Any observed real-world attestation that depends on the affected mechanism.

## Acknowledgments

Confirmed-and-fixed reports will be credited (with reporter consent) in the release CHANGELOG and in the §11000 Security Considerations acknowledgment list once that list is established post-v1.0.0.
