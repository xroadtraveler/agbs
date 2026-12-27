# AGBS v0.2.0 SCP Cross-Language Baseline, February 2026

Historical SCP cross-language test campaign that seeded the current taxonomy and tier assignments of the AGBS Cross-Language Test Suite. Pre-dates the current template schema; preserved here as the baseline point for the planned v0.2.0 vs v1.0.0 comparison write-up and for reproducibility.

## Test Configuration

- Test date(s): roughly 2026-02-10 through 2026-02-12, based on the AGBS v0.2.0 piton mint timestamp and the write-up filename.
- Spec tested against: AGBS v0.2.0 "Piton", minted 2026-02-10 14:39:23 GMT-0800. Exact bytes preserved at `../spec/AGBS__v0.2.0__Piton__2026-02-10_143923-0800.md` with its paired manifest. SHA-256 verification per PAP §4480.
- AI model: ChatGPT. Specific model version not recorded at the time.
- Scope: approximately 51 languages. Full language list visible in the two writeups below.
- Operator: Travis Rillos.
- Mode: single-test-chat-per-language. Each language was isolated to its own ChatGPT chat to avoid cross-contamination of context.

## Why This Folder Looks Different From `completed/`

The February 2026 campaign pre-dates the current blank template schema (introduced at `../../templates/AGBS_SCP_Cross-Language_Test_Suite__v0.1.0.md` in December 2026). Rather than filling a standardized template, the operator ran the per-language initializing prompt (preserved as `_Initial_Prompt.md`) against ChatGPT once per language, collected the outputs by hand, and later organized them into the two writeups below. The meta-analysis prompt (preserved as `Meta-Analysis_Prompt.md`) was then run against the collected outputs.

The campaign's findings informed Section 6000 refinements that landed across AGBS v0.3.0 through v1.0.0, including the PUA contamination rule (§6410.13), language-native comment carrier requirements, and the tier taxonomy that the current template inherits.

## Files

| File                                                                | Purpose                                                                                                                                                          |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `_AGBS_SCP_Cross-Language_Tests__2026-02-12__Organized.md`          | All collected per-language outputs, organized by purpose and language family. The authoritative view.                                                            |
| `_AGBS_SCP_Cross-Language_Tests__2026-02-12__Alphabetical.md`       | Same outputs in alphabetical order. Original hand-collated version (phone-assembled from ~51 isolated ChatGPT chats); the Organized version was derived from it. |
| `_Initial_Prompt.md`                                                | The per-language initializing prompt used in each isolated ChatGPT chat. Historical counterpart to §3 of the current blank template.                             |
| `Meta-Analysis_Prompt.md`                                           | The meta-analysis prompt run against the collected outputs. Historical counterpart to §4 of the current blank template.                                          |
| `../spec/AGBS__v0.2.0__Piton__2026-02-10_143923-0800.md`            | The exact AGBS v0.2.0 canonical piton these tests ran against.                                                                                                   |
| `../spec/AGBS__v0.2.0__Piton__2026-02-10_143923-0800.md.manifest.json` | Paired PAP manifest.                                                                                                                                             |

## Relationship to Current Template

Language assignments in the current `templates/AGBS_SCP_Cross-Language_Test_Suite__v0.1.2.md` overlap significantly with this baseline but are not identical. The current taxonomy reflects judgment calls documented in `../../templates/CHANGELOG_SCP.md` (v0.1.0 entry).

Future comparison work will re-run the current template against AGBS v1.0.0 and diff against this baseline.
