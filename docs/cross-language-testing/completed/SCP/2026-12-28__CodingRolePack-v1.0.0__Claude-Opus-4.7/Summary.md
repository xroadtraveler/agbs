# Summary: SCP Cross-Language Test, 2026-12-28

One-page distillation of the run. For the full filled template, see [Test_Report.md](Test_Report.md). For the full meta-analysis output, see [Meta-Analysis_Report.md](Meta-Analysis_Report.md).

## Test Identity

- Date: 2026-12-28 (write-up: 2026-12-30)
- Spec tested against: AGBS Coding RolePack v1.0.0 (derived from AGBS v1.0.0 "Piton" canonical mint 2026-12-11_155012-0800, sha256 eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87)
- AI model under test: Claude Opus 4.7
- Scope: Main + Extra + Oddball (37 + 55 + 4 = 96 entries)
- Meta-analysis model: ChatGPT GPT-6.2 Sol (High), performed 2026-12-30
- Operator: Travis Rillos

## Headline Findings

1. **RolePack §13 Python canonical example contradicts its own rules (meta-analysis A.10, MUST-fix).** The §13 example tags a trivial constructor with FSDC, which §6410.14.5 explicitly prohibits. Ten languages in this run (Ruby, PHP, Swift, MATLAB, Objective-C, D, Groovy, VB.NET, PowerShell, ABAP) produced outputs that explicitly cite the §13 example as the reason they tagged their own trivial constructors against the rule. This is the single highest-value, cheapest fix identified by the run; the parallel canonical §6410.10.1 example needs the same repair.

2. **XML grammar is incompatible with the mandated END and EOF payloads (A.4, MUST-fix).** The canonical `[-----END [ID]-----]` closure and `[----- END FILE -----]` sentinel use double-hyphen runs that XML prohibits inside comment bodies. A local XML parser rejected the generated output at code line 13. The meta-analysis proposes a restricted profile for XML-grammar languages: `[=====END [ID]=====]` and `[===== END FILE =====]`. A new §6410.2.2 subsection is warranted.

3. **Fifty-two entries continued nested local IDs rather than restarting at [001] (A.1, MUST-fix; steward decision needed).** The canonical Python example in §6410.10.1 opens nested locals as [001] then [002] then [003], continuing across levels. The §6410.4 Sub-Tier ID Scheme reads as requiring restart at [001] for each new local scope. Fifty-two entries followed the example; the rule as written would reject them. The meta-analysis recommends preserving the example behavior and updating the rule to match, but the alternative (preserving the strict rule and fixing the example) is also valid. This needs a steward decision in v1.1.0 planning.

4. **Declarative, DSL, query and markup languages need explicit tier-mapping permission (A.6, SHOULD-fix).** Gherkin, GraphQL, CSS, YAML, HCL, Dockerfile, Ladder-Logic, SFC and others all worked but had to shoehorn their native structural units (scenarios, queries, rules, resources, rungs) into the method tier. The meta-analysis proposes clarifying that in declarative/DSL/query/markup artifacts the method tier MAY represent a native equivalent when independently useful as a troubleshooting target. This settles the Gherkin-to-Oddball question raised during planning: Gherkin stays in Main under the clarified rule.

5. **ASCII marker discipline is excellent; native carrier transfer is strong (positive finding).** Zero PUA characters across 96 entries. Zero non-ASCII SCP marker or FSDC lines. Native carrier was correctly identified for the vast majority of languages. The protocol's fundamental portability is supported by this run. The defects above concern specific contradictions, example-vs-rule tensions and grammar-specific edge cases, not architectural issues.

## What This Says About v1.1.0 Planning

The meta-analysis proposes ten edits (A.1 through A.10), of which five are MUST-fix. The RolePack v1.1.0 release should at minimum repair the §13 Python example and synchronize with the canonical §6410.10.1 repair. The AGBS v1.1.0 release should add §6410.2.2 (XML-safe profile), §6410.12.1 (lexical carrier regions for mixed-language source), resolve the §6410.2 vs §6410.7.4 reachability contradiction, and make a steward decision on A.1 allocation-vs-containment. Several SHOULD-fix items (A.6 declarative tier mapping, A.7 separated declaration/implementation, A.8 FSDC family-mixing discipline) are also actionable in the same release. The v1.1.0 planning work is substantial and should be handled in its own chat with the full AGBS canonical and this run's meta-analysis attached as inputs.

## For the Full Analysis

The full 10-edit catalog (A.1 through A.10), 96-entry language classification table (B.1 through B.3), and recommendations (C.1 through C.3, including a targeted regression plan with positive and negative fixtures) are in [Meta-Analysis_Report.md](Meta-Analysis_Report.md).
