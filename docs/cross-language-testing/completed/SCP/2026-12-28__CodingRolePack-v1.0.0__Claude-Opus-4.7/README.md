# SCP Cross-Language Test, 2026-12-28

Filled-in report: [AGBS_SCP_Cross-Language_Test_Suite__v0.1.3.md](AGBS_SCP_Cross-Language_Test_Suite__v0.1.3.md)

Consolidated summary: [Summary.md](Summary.md)

Meta-analysis output (standalone file): [Meta-Analysis_Report.md](Meta-Analysis_Report.md)

## Test Configuration

- Test date: 2026-12-28 (write-up: 2026-12-30)
- Spec tested against: AGBS Coding RolePack v1.0.0 (derived from AGBS v1.0.0 "Piton" canonical mint 2026-12-11_155012-0800, sha256 eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87)
- AI model and version: Claude Opus 4.7
- Scope: Main + Extra + Oddball (37 + 55 + 4 = 96 entries)
- Meta-analysis model: ChatGPT GPT-6.2 Sol (High), performed 2026-12-30
- Operator: Travis Rillos

## Summary

First cross-language SCP test run against AGBS v1.0.0 (RolePack-only, single-spec cycle). Claude Opus 4.7 generated SCP-annotated programs for all 96 entries in the Main, Extra and Oddball tiers. Meta-analysis surfaced ten proposed §6000 edits (five MUST-fix, five SHOULD-fix with one deferred profile) plus a 96-entry language classification table. ASCII and PUA discipline were strong across the corpus; principal defects concern a stale canonical example that explicitly misled model outputs, an XML grammar incompatibility with the mandated hyphen-based closure payload, and a canonical-example-vs-strict-rule tension around nested local ID allocation. See Summary.md for the headline findings and Meta-Analysis_Report.md for the full A.1 through A.10 catalog.

## Proposed AGBS Changes

Ten proposed edits, documented in full in Meta-Analysis_Report.md sections A.1 through A.10. Priority breakdown:

- MUST-fix: A.1 allocation scope vs containment, A.2 closure discipline, A.3 native carrier grammar, A.4 XML-safe payload profile (proposes new §6410.2.2), A.5 mixed-language source and executable quoted bodies (proposes new §6410.12.1), A.10 RolePack-only repair and synchronization.
- SHOULD-fix: A.6 semantic tier mapping for declarative/DSL/query/markup, A.7 separated declaration/implementation targeting, A.8 FSDC eligibility rules (family mixing is MUST-fix within A.8).
- SHOULD-fix with deferred profile: A.9 encoding and no-comment languages.

The §9 "Proposed AGBS Changes" section of the filled template points readers at Meta-Analysis_Report.md rather than inlining the ten edits. v1.1.0 planning for both AGBS proper and the Coding RolePack is expected to pick up this catalog.
