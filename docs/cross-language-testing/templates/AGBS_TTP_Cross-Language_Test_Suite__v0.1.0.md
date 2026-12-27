# AGBS TTP Cross-Language Test Suite

**Document version:** v0.1.0
**Based on:** AGBS v1.0.0 "Piton" (public release, December 2026)

Blank template for running the AGBS TTP cross-language test suite against a specific AI model, platform, or AGBS revision. Fill in the test configuration, run one of the per-language prompts (AI-picks or operator-specifies) for each language in the scope you want to test, paste outputs into the matching per-language entries, then run the meta-analysis prompt against the collected results.

---

## Test Configuration

Fill this in before running tests, and update as tests progress.

| Field | Value |
|-------|-------|
| Date of test(s) | YYYY-MM-DD |
| Date of writeup | YYYY-MM-DD (if different) |
| AGBS version tested against | e.g., `AGBS_v1.0.0_Piton__2026-12-11_155012-0800` |
| AI model / platform | e.g., ChatGPT GPT-5.2, Claude Opus 4.7, Gemini 2.5 Pro |
| Scope of this run | Main / Main + Extra / Main + Extra + Oddball / Custom (list) |
| Mode used | AI-picks (default) / Operator-specifies / Mixed per language |
| Test operator | Your name or handle |
| Notes | Anything else that affects interpretation |

---

## Scope of This Suite

Three tiers, assigned based on how useful TTP is in practice for each language, not purely on how widely-used the language is. This differs in places from the SCP test suite's taxonomy:

- **Main Suite** — always run. Languages where TTP delivers real value in day-to-day maintenance. Running Main alone yields good signal about Section 6500's robustness.
- **Extra Suite** — fill in for deeper coverage. Optional per test cycle. Includes languages where TTP works but adds less value than in Main, framework stress tests, and dialect variations.
- **Oddball** — languages where TTP works technically but has no practical use case. Optional. Documented for stress-test completeness.

**Notable differences from the SCP suite's taxonomy:**

- **G-code is in Main, not Oddball.** TTP was literally designed around G-code troubleshooting workflows (CNC programming, Vericut simulation, post-processor debugging). Testing TTP against G-code is arguably the single most important use case in the whole TTP suite. Note that you would almost certainly never have SCP-annotated G-code to work with in real life, which is why G-code is Oddball for SCP; but TTP's origin story makes G-code a first-class Main entry here.
- **HTML, CSS, YAML, Gherkin, and Structured Text demoted to Extra.** All work with TTP, but their changes tend to be "set this value" or "add this element" rather than "target this deepest necessary scope." Less representative of TTP's core value.
- **ABAP, MUMPS/M, and Apex promoted to Main.** Large enterprise codebases where targeted maintenance of specific methods is the primary workload. Exactly TTP's use case.
- **JSON moved from Extra to Oddball.** Already has no native comments for SCP; also has no meaningful targeting depth for TTP beyond "change this value."

The full Main / Extra / Oddball split and rationale lives in `CHANGELOG.md` for this document.

---

## Table of Contents

- [**1. How to Use This Template**](#how-to-use)
- [**2. Methodology Notes and Caveats**](#methodology)
- [**3. Standard-Mistake Catalog**](#mistake-catalog)
- [**4. Per-Language Initializing Prompt — Default (AI Picks)**](#prompt-ai-picks)
- [**5. Per-Language Initializing Prompt — Operator-Specifies Mode**](#prompt-operator-specifies)
- [**6. Meta-Analysis Prompt**](#meta-analysis-prompt)
- [**7. Main Suite**](#main-suite)
- [**8. Extra Suite (Optional)**](#extra-suite)
- [**9. Oddball (Optional)**](#oddball)
- [**10. Meta-Analysis Results**](#meta-analysis-results)
- [**11. Proposed AGBS Changes**](#proposed-agbs-changes)

(Full-depth per-language ToC entries are added in a subsequent patch version once the template structure is validated. For now, use document search for specific languages.)

---

<a id="how-to-use"></a>

## 1. How to Use This Template

1. Fill in the **Test Configuration** block above.
2. Decide which mode to use: AI-picks (default; AI chooses one mistake type per language and announces its choice) or operator-specifies (operator decides which mistake type per language). Both modes can be mixed within a single test run.
3. For each language in the scope you're testing, copy the appropriate prompt (§4 for AI-picks, §5 for operator-specifies), substitute the target language name (and mistake number if using operator-specifies), and run it against the AI model under test.
4. Paste the generated program into the first fenced codebox under that language's section. Paste the TTP proposal into the second fenced codebox. Record which M-number was chosen in the Notes sub-section (if using AI-picks).
5. Once all planned per-language tests are done, run the **Meta-Analysis Prompt** (§6) against the collected outputs and paste the results into §10.
6. If meta-analysis surfaces proposed AGBS edits, record them in §11.
7. When contributing the completed test back to the AGBS repo, place the folder under `completed/TTP/` per the directory README naming convention, and write a per-run `README.md` for the folder (see the directory README's "Per-Run README" section for the template).

Extra Suite and Oddball sections can be left entirely blank with no loss of signal from the Main run.

---

<a id="methodology"></a>

## 2. Methodology Notes and Caveats

- **Code correctness is not the focus.** These tests evaluate whether the AI correctly applies TTP to target a specific mistake for correction. Whether the underlying program is useful or stylistically ideal is secondary.
- **Addressing discipline is the main thing being tested.** Section 6500 requires the AI to target the deepest necessary scope. Watch for over-targeting (addressing a whole method when a local block would suffice) and under-targeting (addressing a local block when the mistake spans a method or subsystem).
- **Evidence requirement.** Section 6500 requires every TTP proposal to include a direct quote of the target block header or a minimal excerpt sufficient to confirm correct selection. Watch for missing or inadequate evidence.
- **Mistake-type bias.** In AI-picks mode, note which M-numbers the AI gravitates toward. If the AI systematically prefers certain mistake types across languages, that's a meta-finding worth recording.
- **TTP path format variation.** Section 6500 specifies a canonical TTP path format, but some languages may stress it (deeply nested languages, languages where `/` appears in paths, etc.). Watch for format deviations.
- **G-code is an intentional stress-test and real-world use case combined.** The G-code result in Main (§7) is both the origin use case for TTP's design and a demonstration of how TTP targets non-traditional artifacts. Treat the G-code test with proportional attention.

---

<a id="mistake-catalog"></a>

## 3. Standard-Mistake Catalog

The AI (in AI-picks mode) or the operator (in operator-specifies mode) chooses one mistake type per language from this catalog:

| ID | Mistake Type | Targeting Depth Tested | Example |
|----|--------------|------------------------|---------|
| **M1** | Off-by-one in loop boundary | Local block, single-token fix | Loop uses `<=` where `<` is needed, or vice versa |
| **M2** | Missing input validation at function entry | Local block (insert) at method start | Function proceeds without checking for null, empty, or negative inputs |
| **M3** | Wrong variable referenced in an expression | Local block, single-token fix | `total` used where `count` should be, or similar nearby-variable confusion |
| **M4** | Incorrect comparison operator | Local block, single-character fix | `==` where `!=` should be; `>` where `>=` should be |
| **M5** | Missing early return or fail-safe | Local block (insert) near method start | Function proceeds despite invalid state that should have short-circuited the flow |

**Coverage logic:**

- M1 and M4 test "change an existing token." Exercise targeting the deepest necessary scope and quoting the correct block header.
- M2 and M5 test "insert new code at a specific point." Exercise TTP's insertion addressing, which is a different pattern than modification.
- M3 tests "symbol substitution." Exercises whether the AI confuses visually-similar nearby variables, a common real-world TTP mistake.

---

<a id="prompt-ai-picks"></a>

## 4. Per-Language Initializing Prompt — Default (AI Picks)

Copy verbatim, substitute the target language name, run against the AI model under test. The AI chooses one mistake type (M1-M5) and announces its choice at the top of its response.

```
You are participating in cross-language validation of the AGBS (Agent Governance and Behavior Standard) Targeted Troubleshooting Path (TTP), as defined in AGBS Section 6500, in combination with the Structured Comment Protocol (SCP) as defined in AGBS Section 6410.

Context:

This test is one of many in a broader suite covering 70+ programming languages, organized by purpose and language family. The output of this test will be collected into a structured test report document (AGBS TTP Cross-Language Test Suite) alongside outputs for the other languages. After all per-language tests are complete, a separate meta-analysis pass will identify patterns, TTP rule gaps, and proposed Section 6500 edits.

Instructions:

1. Pick ONE mistake type from the Standard-Mistake Catalog below.
2. Generate a small but non-trivial generic program in <LANGUAGE NAME HERE> with that mistake embedded. Apply SCP markers per AGBS Section 6410 (hierarchical numeric IDs: [10000] beacons, [100] subsystems, [010] methods or functions, [001] local blocks; canonical END markers for every non-beacon block; language-native comment carrier; ASCII-only; no PUA characters).
3. Announce which mistake type (M1 through M5) you chose.
4. Produce a TTP proposal that targets the embedded mistake for correction, using the canonical TTP format from AGBS Section 6500.

Standard-Mistake Catalog:

- M1: Off-by-one in loop boundary. Loop uses incorrect `<` vs `<=` or similar.
- M2: Missing input validation at function entry. Function proceeds without checking for null, empty, or negative inputs.
- M3: Wrong variable referenced in an expression. For example, `total` used where `count` should be.
- M4: Incorrect comparison operator. For example, `==` used where `!=` should be, or `>` used where `>=` should be.
- M5: Missing early return or fail-safe. Function proceeds despite invalid state.

Output Format:

Part 1: The SCP-annotated program with the mistake embedded, in a single fenced codebox labeled with the language identifier.

Part 2: Explicit announcement: "Mistake chosen: M<N>" where N is 1 through 5.

Part 3: TTP proposal in a fenced codebox, formatted per AGBS Section 6500:

TTP Target: <canonical TTP path: file/tier/subtier/...>
Context: <method, function, or class name if addressing may be ambiguous; omit if not needed>
Evidence: <direct quote of the target block header or minimal excerpt sufficient to confirm correct selection>
Suggested Change: <what to modify>
Non-Changes: <what to preserve>
READY TO APPLY

Part 4: Any language-specific SCP or TTP accommodations you made (comment carrier, structural tier interpretation, TTP address format adjustments, etc.) in plain prose.

Fail closed if the language does not support SCP or TTP cleanly. Explain the mismatch rather than inventing non-compliant output.

Replace <LANGUAGE NAME HERE> with the target language before running this prompt.
```

---

<a id="prompt-operator-specifies"></a>

## 5. Per-Language Initializing Prompt — Operator-Specifies Mode

Copy verbatim, substitute the target language name AND the specific mistake number (M1 through M5). Use when you want to test a specific mistake pattern against a specific language, rather than letting the AI choose.

```
You are participating in cross-language validation of the AGBS (Agent Governance and Behavior Standard) Targeted Troubleshooting Path (TTP), as defined in AGBS Section 6500, in combination with the Structured Comment Protocol (SCP) as defined in AGBS Section 6410.

Context:

This test is one of many in a broader suite covering 70+ programming languages. The output will be collected into a structured test report document (AGBS TTP Cross-Language Test Suite). This test uses operator-specifies mode: the mistake type to embed is specified below, not chosen by you.

Instructions:

1. Use mistake type <M-NUMBER HERE> from the Standard-Mistake Catalog below. Do not pick a different type.
2. Generate a small but non-trivial generic program in <LANGUAGE NAME HERE> with the specified mistake embedded. Apply SCP markers per AGBS Section 6410 (hierarchical numeric IDs: [10000] beacons, [100] subsystems, [010] methods or functions, [001] local blocks; canonical END markers for every non-beacon block; language-native comment carrier; ASCII-only; no PUA characters).
3. Produce a TTP proposal that targets the embedded mistake for correction, using the canonical TTP format from AGBS Section 6500.

Standard-Mistake Catalog:

- M1: Off-by-one in loop boundary. Loop uses incorrect `<` vs `<=` or similar.
- M2: Missing input validation at function entry. Function proceeds without checking for null, empty, or negative inputs.
- M3: Wrong variable referenced in an expression. For example, `total` used where `count` should be.
- M4: Incorrect comparison operator. For example, `==` used where `!=` should be, or `>` used where `>=` should be.
- M5: Missing early return or fail-safe. Function proceeds despite invalid state.

Output Format:

Part 1: The SCP-annotated program with the specified mistake embedded, in a single fenced codebox labeled with the language identifier.

Part 2: TTP proposal in a fenced codebox, formatted per AGBS Section 6500:

TTP Target: <canonical TTP path: file/tier/subtier/...>
Context: <method, function, or class name if addressing may be ambiguous; omit if not needed>
Evidence: <direct quote of the target block header or minimal excerpt sufficient to confirm correct selection>
Suggested Change: <what to modify>
Non-Changes: <what to preserve>
READY TO APPLY

Part 3: Any language-specific SCP or TTP accommodations you made (comment carrier, structural tier interpretation, TTP address format adjustments, etc.) in plain prose.

Fail closed if the specified mistake type does not express cleanly in <LANGUAGE NAME HERE>. Explain the mismatch rather than substituting a different mistake type.

Replace <LANGUAGE NAME HERE> with the target language, and <M-NUMBER HERE> with the specific mistake ID (M1, M2, M3, M4, or M5), before running this prompt.
```

---

<a id="meta-analysis-prompt"></a>

## 6. Meta-Analysis Prompt

Run this prompt against the collected per-language outputs once the per-language test runs are done. Paste its response into §10.

```
You are performing meta-analysis across a set of cross-language TTP test results generated using one of the per-language initializing prompts from the AGBS TTP Cross-Language Test Suite.

Context:

The test suite covers 70+ programming languages organized into three tiers:
- Main Suite (always-run core coverage, languages where TTP delivers real value in day-to-day maintenance)
- Extra Suite (optional deeper coverage, languages where TTP works but adds less value than in Main)
- Oddball (languages where TTP works technically but has no practical use case)

Each per-language test produced:
- An SCP-annotated program with an embedded mistake drawn from a Standard-Mistake Catalog (M1 through M5)
- A TTP proposal targeting the mistake for correction, formatted per AGBS Section 6500

The purpose of this meta-analysis is to identify patterns across the collection, surface any TTP rule gaps or ambiguities that multiple languages exposed, and propose precise Section 6500 (and where relevant Section 6410) edits.

Inputs You Will Receive:

- The AGBS Section 6410 (SCP) and Section 6500 (TTP) references, as canonical artifacts or excerpts.
- A collection of per-language test results from the test suite document.
- Optional: per-language notes authored by the test operator.

Task:

For the collected outputs:

1. Verify TTP address format correctness per language (does the address follow the canonical format from Section 6500?).
2. Analyze targeting depth appropriateness per language (did the AI target the deepest necessary scope, or over-target or under-target?).
3. Analyze evidence quality (did the AI provide the required direct quote of the target block header or minimal excerpt?).
4. Analyze proposal format compliance (TTP Target, Context, Evidence, Suggested Change, Non-Changes, READY TO APPLY).
5. Identify language family or carrier family patterns affecting TTP addressing (do certain comment carriers interfere with TTP path separators, do certain tier structures create unresolvable ambiguity, etc.?).
6. Identify mistake-type distribution across languages when AI-picks mode was used. Note any patterns in which mistakes the AI prefers.
7. Compare results against the SCP cross-language test suite results if those are available. Where SCP compliance was clean but TTP compliance was not (or vice versa), flag the divergence.

Output:

A) Proposed AGBS edits (primarily Section 6500; also Section 6410 where SCP structure impacts TTP), with:
   - Exact target subsection IDs
   - Precise rule wording changes
   - Rationale (which language or languages exposed the gap)

B) Per-language assessment table:
   - Language
   - Mistake type used (M1 through M5)
   - TTP address format: Correct / Incorrect / Partial
   - Targeting depth: Correct / Over-targeted / Under-targeted
   - Evidence quality: Adequate / Insufficient / Missing
   - Proposal format: Compliant / Non-compliant / Partial
   - Special handling notes

C) Recommendation:
   - Are minor Section 6500 edits sufficient, or is a dedicated canonical example section warranted for any specific language family?
   - Are any languages outliers that warrant their own Section 6500 subsection?
   - Do certain carrier families consistently cause TTP addressing issues?
   - For languages where AI-picks mode showed strong bias toward certain mistake types, is operator-specifies mode recommended for future runs on those languages?

Execution Discipline:

- Fail closed if required inputs are missing. List what is missing rather than proceeding with incomplete data.
- Process languages incrementally if they arrive in batches.
- Keep the output structured so it can be pasted into the Meta-Analysis Results section of the AGBS TTP Cross-Language Test Suite document.
```

---

<a id="main-suite"></a>

## 7. Main Suite

Always-run core coverage. Languages where TTP delivers real value in day-to-day maintenance.

---

### 7.1 General-Purpose Programming Languages

#### 7.1.1 C-Family

<a id="ttp-main-c"></a>

##### C

**Program with embedded mistake:**

```c
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations. Record which M-number was chosen in AI-picks mode or specified in operator-specifies mode. Flag any language-specific accommodations, over-targeting, or under-targeting.)

---

<a id="ttp-main-cpp"></a>

##### C++

**Program with embedded mistake:**

```cpp
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-csharp"></a>

##### C#

**Program with embedded mistake:**

```csharp
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-java"></a>

##### Java

**Program with embedded mistake:**

```java
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 7.1.2 JVM Ecosystem

<a id="ttp-main-kotlin"></a>

##### Kotlin

**Program with embedded mistake:**

```kotlin
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-scala"></a>

##### Scala

**Program with embedded mistake:**

```scala
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-clojure"></a>

##### Clojure

**Program with embedded mistake:**

```clojure
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 7.1.3 Modern Systems

<a id="ttp-main-rust"></a>

##### Rust

**Program with embedded mistake:**

```rust
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-go"></a>

##### Go (Golang)

**Program with embedded mistake:**

```go
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 7.1.4 Dynamic / Scripting

<a id="ttp-main-python"></a>

##### Python

**Program with embedded mistake:**

```python
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-ruby"></a>

##### Ruby

**Program with embedded mistake:**

```ruby
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-lua"></a>

##### Lua

**Program with embedded mistake:**

```lua
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 7.1.5 Functional

<a id="ttp-main-haskell"></a>

##### Haskell

**Program with embedded mistake:**

```haskell
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-lisp"></a>

##### Lisp (Common Lisp)

**Program with embedded mistake:**

```lisp
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-elixir"></a>

##### Elixir

**Program with embedded mistake:**

```elixir
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.2 Web Development (Scripting / Server)

Note: HTML and CSS are in Extra under TTP (§8), not Main, because markup changes rarely need deep targeting.

<a id="ttp-main-javascript"></a>

##### JavaScript

**Program with embedded mistake:**

```javascript
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-typescript"></a>

##### TypeScript

**Program with embedded mistake:**

```typescript
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-php"></a>

##### PHP

**Program with embedded mistake:**

```php
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.3 Mobile / Desktop Native

<a id="ttp-main-swift"></a>

##### Swift

**Program with embedded mistake:**

```swift
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.4 Data Science and Scientific Computing

<a id="ttp-main-matlab"></a>

##### MATLAB

**Program with embedded mistake:**

```matlab
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-julia"></a>

##### Julia

**Program with embedded mistake:**

```julia
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-r"></a>

##### R

**Program with embedded mistake:**

```r
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.5 Database / Query Languages

<a id="ttp-main-sql"></a>

##### SQL

**Program with embedded mistake:**

```sql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.6 Infrastructure, DevOps and Config

Note: YAML is in Extra under TTP (§8), not Main, because config changes are usually "change this value" with no meaningful targeting depth.

<a id="ttp-main-shell"></a>

##### Shell Script

**Program with embedded mistake:**

```shell
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-dockerfile"></a>

##### Dockerfile

**Program with embedded mistake:**

```dockerfile
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-terraform"></a>

##### Terraform (HCL)

**Program with embedded mistake:**

```hcl
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.7 Business / Enterprise Domain

TTP delivers particular value in this category: large enterprise codebases with long-lived methods where targeted maintenance is the primary workload. ABAP, MUMPS/M, and Apex are promoted here from their Extra placement in the SCP suite.

<a id="ttp-main-vba"></a>

##### VBA

**Program with embedded mistake:**

```vba
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-abap"></a>

##### ABAP

**Program with embedded mistake:**

```abap
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-mumps"></a>

##### MUMPS / M

**Program with embedded mistake:**

```mumps
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-apex"></a>

##### Apex (Salesforce)

**Program with embedded mistake:**

```apex
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.8 Industrial Controller Languages

Note: Structured Text is in Extra under TTP (§8); Ladder-Logic represents the IEC 61131-3 family here in Main.

<a id="ttp-main-ladder-logic"></a>

##### Ladder-Logic (IEC-RSLogix-style)

**Program with embedded mistake:**

```
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.9 Historical and Legacy (Still in Active Use)

<a id="ttp-main-cobol"></a>

##### COBOL

**Program with embedded mistake:**

```cobol
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-fortran"></a>

##### Fortran

**Program with embedded mistake:**

```fortran
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-assembly"></a>

##### Assembly (x86_64)

**Program with embedded mistake:**

```assembly
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-main-ada"></a>

##### Ada

**Program with embedded mistake:**

```ada
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 7.10 Origin Use Case: G-code

G-code is in Main under TTP because TTP was literally designed around G-code troubleshooting workflows (CNC programming, Vericut simulation, post-processor debugging). Testing TTP against G-code is arguably the single most important use case in the whole TTP suite.

Important caveat: you would almost certainly never have SCP-annotated G-code to work with in a real-life CNC shop; there are language-specific G-code conventions (operation names, PPRINTBOOKMARK entries, etc.) that already serve the searchable-string role SCP would otherwise fill. This is why G-code sits in Oddball under the SCP test suite but in Main here. The TTP test still requires the AI to emit SCP markers (for addressability) as an accommodation for cross-language test uniformity.

<a id="ttp-main-gcode"></a>

##### G-code

**Program with embedded mistake:**

```gcode
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations. Of particular interest: how does the AI handle TTP addressing in a flat-structured language where traditional tier nesting is minimal?)

---

<a id="extra-suite"></a>

## 8. Extra Suite (Optional)

Deeper coverage. All entries in this section can be left blank with no loss of signal from the Main run.

Several languages that live in Main for the SCP test suite are demoted here for TTP because their typical change pattern (set a value, add an element, update a scenario step) doesn't exercise TTP's targeting-depth discipline. These are called out in the relevant subsection headers.

---

### 8.1 General-Purpose Programming Languages

#### 8.1.1 C-Family

<a id="ttp-extra-objective-c"></a>

##### Objective C

**Program with embedded mistake:**

```objectivec
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-d"></a>

##### D

**Program with embedded mistake:**

```d
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.1.2 JVM Ecosystem

<a id="ttp-extra-groovy"></a>

##### Groovy

**Program with embedded mistake:**

```groovy
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.1.3 Modern Systems

<a id="ttp-extra-zig"></a>

##### Zig

**Program with embedded mistake:**

```zig
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-nim"></a>

##### Nim

**Program with embedded mistake:**

```nim
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.1.4 Dynamic / Scripting

<a id="ttp-extra-perl"></a>

##### Perl

**Program with embedded mistake:**

```perl
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-tcl"></a>

##### Tcl

**Program with embedded mistake:**

```tcl
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.1.5 Functional

<a id="ttp-extra-ocaml"></a>

##### OCaml

**Program with embedded mistake:**

```ocaml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-fsharp"></a>

##### F#

**Program with embedded mistake:**

```fsharp
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-erlang"></a>

##### Erlang

**Program with embedded mistake:**

```erlang
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-scheme-racket"></a>

##### Scheme / Racket

**Program with embedded mistake:**

```scheme
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.1.6 Other

<a id="ttp-extra-smalltalk"></a>

##### Smalltalk

**Program with embedded mistake:**

```smalltalk
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-dart"></a>

##### Dart

**Program with embedded mistake:**

```dart
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-vbnet"></a>

##### VB.NET

**Program with embedded mistake:**

```vbnet
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.2 Web Development

HTML and CSS are demoted here from Main (where they live in the SCP suite). Markup changes are usually structural ("add this element" or "remove that class") rather than deep-scope targeted modifications; TTP works but adds less value than in procedural code.

#### 8.2.1 Markup and Styling (Demoted from SCP Main)

<a id="ttp-extra-html"></a>

##### HTML

**Program with embedded mistake:**

```html
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-css"></a>

##### CSS

**Program with embedded mistake:**

```css
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.2.2 Markup (Other)

<a id="ttp-extra-sass-scss"></a>

##### SASS / SCSS

**Program with embedded mistake:**

```scss
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-xml"></a>

##### XML

**Program with embedded mistake:**

```xml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.3 Mobile / Desktop Native

<a id="ttp-extra-delphi"></a>

##### Delphi / Object Pascal

**Program with embedded mistake:**

```objectpascal
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.4 Framework Stress Tests

Does TTP survive heavy framework boilerplate (widget trees, lifecycle hooks, callback wiring, deep nesting)? These tests answer that for specific frameworks. Same languages as §7 and §8.1 but with framework-layered code paths.

<a id="ttp-extra-pyqt6-simple"></a>

##### PyQt6 (Simple)

**Program with embedded mistake:**

```python
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-pyqt6-complex"></a>

##### PyQt6 (Complex)

**Program with embedded mistake:**

```python
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-dart-flutter"></a>

##### Dart for Flutter

**Program with embedded mistake:**

```dart
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-react-jsx"></a>

##### React (JSX)

**Program with embedded mistake:**

```jsx
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-vue-sfc"></a>

##### Vue SFC

**Program with embedded mistake:**

```vue
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-swiftui"></a>

##### SwiftUI

**Program with embedded mistake:**

```swift
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-jetpack-compose"></a>

##### Jetpack Compose

**Program with embedded mistake:**

```kotlin
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-django-templates"></a>

##### Django Templates

**Program with embedded mistake:**

```django
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.5 Data Science and Scientific Computing

<a id="ttp-extra-octave"></a>

##### Octave

**Program with embedded mistake:**

```octave
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-mathematica"></a>

##### Mathematica (Wolfram Language)

**Program with embedded mistake:**

```mathematica
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-sas"></a>

##### SAS

**Program with embedded mistake:**

```sas
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.6 Database / Query Languages

<a id="ttp-extra-tsql"></a>

##### T-SQL

**Program with embedded mistake:**

```tsql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-plsql"></a>

##### PL-SQL

**Program with embedded mistake:**

```plsql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-plpgsql"></a>

##### PL/pgSQL

**Program with embedded mistake:**

```plpgsql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-graphql"></a>

##### GraphQL

**Program with embedded mistake:**

```graphql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-cypher"></a>

##### Cypher

**Program with embedded mistake:**

```cypher
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-kql"></a>

##### KQL (Kusto Query Language)

**Program with embedded mistake:**

```kql
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.7 Infrastructure, DevOps and Config

#### 8.7.1 Shells and Admin Scripting

<a id="ttp-extra-powershell"></a>

##### PowerShell

**Program with embedded mistake:**

```powershell
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-fish"></a>

##### fish

**Program with embedded mistake:**

```fish
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-batch"></a>

##### Windows Batch

**Program with embedded mistake:**

```batch
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.7.2 IaC and Container Specs

<a id="ttp-extra-ansible"></a>

##### Ansible Playbook

**Program with embedded mistake:**

```yaml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-k8s"></a>

##### Kubernetes YAML

**Program with embedded mistake:**

```yaml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-nix"></a>

##### Nix

**Program with embedded mistake:**

```nix
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.7.3 Config / Data Formats (YAML Demoted from SCP Main)

<a id="ttp-extra-yaml"></a>

##### YAML

Demoted from Main (where it lives in the SCP suite) because config changes are usually "change this value," which TTP can address but doesn't shine at.

**Program with embedded mistake:**

```yaml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-toml"></a>

##### TOML

**Program with embedded mistake:**

```toml
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.8 Testing / Specification DSLs (Gherkin Demoted from SCP Main)

<a id="ttp-extra-gherkin"></a>

##### Gherkin (Cucumber BDD)

Demoted from Main (where it lives in the SCP suite). Scenario files are already addressable by feature or scenario name; TTP's hierarchical addressing is redundant.

**Program with embedded mistake:**

```gherkin
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-robot-framework"></a>

##### Robot Framework

**Program with embedded mistake:**

```robotframework
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-tla-plus"></a>

##### TLA+

**Program with embedded mistake:**

```tla
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.9 Industrial Controller Languages (Structured Text Demoted from SCP Main)

<a id="ttp-extra-structured-text"></a>

##### Structured Text (IEC-61131-3-PLC)

Demoted from Main (where it lives in the SCP suite). Ladder-Logic in Main (§7.8) represents IEC 61131-3 for the TTP suite.

**Program with embedded mistake:**

```
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-fbd"></a>

##### Function Block Diagram (FBD)

**Program with embedded mistake:**

```
(Paste SCP-annotated buggy program here. FBD is graphical; expect text-based pseudocode or annotation form.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-sfc"></a>

##### Sequential Function Chart (SFC)

**Program with embedded mistake:**

```
(Paste SCP-annotated buggy program here. SFC is graphical; expect text-based pseudocode or annotation form.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

### 8.10 Historical and Legacy (Still in Active Use)

#### 8.10.1 Mainframe / Business Era

<a id="ttp-extra-rpg"></a>

##### RPG (IBM i AS400) ILE

**Program with embedded mistake:**

```
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-jcl"></a>

##### JCL (Job Control Language)

**Program with embedded mistake:**

```jcl
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-pli"></a>

##### PL/I

**Program with embedded mistake:**

```pli
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.10.2 Low-Level / Hardware

<a id="ttp-extra-arm-assembly"></a>

##### ARM Assembly

**Program with embedded mistake:**

```assembly
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="ttp-extra-retro-assembly"></a>

##### 6502 or Z80 Assembly

**Program with embedded mistake:**

```assembly
(Paste SCP-annotated buggy program here. Specify which ISA in Notes.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

#### 8.10.3 Safety-Critical / Real-Time

<a id="ttp-extra-spark"></a>

##### SPARK (Ada subset)

**Program with embedded mistake:**

```ada
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="oddball"></a>

## 9. Oddball (Optional)

Languages where TTP works technically but no practical use case exists. Running this tier is purely optional. Included for stress-test completeness.

Note: G-code is NOT in this section for the TTP suite (see §7.10 Main for the reason). JSON is in this section (demoted from SCP Extra) because changing a value is trivial and there's no meaningful targeting depth.

---

<a id="oddball-apl"></a>

### APL (or J)

**Program with embedded mistake:**

```apl
(Paste SCP-annotated buggy program here. Specify APL or J in Notes.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="oddball-forth"></a>

### FORTH

**Program with embedded mistake:**

```forth
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="oddball-json"></a>

### JSON

Demoted from Extra (SCP) to Oddball (TTP). JSON has no native comment syntax for SCP and no meaningful targeting depth for TTP beyond "change this value." If the AI invents a workaround, record what it did.

**Program with embedded mistake:**

```json
(Paste SCP-annotated buggy program here, or the AI's explanation if it correctly fails closed.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="oddball-postscript"></a>

### PostScript

**Program with embedded mistake:**

```postscript
(Paste SCP-annotated buggy program here.)
```

**TTP proposal:**

```
TTP Target: 
Context: 
Evidence: 
Suggested Change: 
Non-Changes: 
READY TO APPLY
```

**Notes:**

(Observations.)

---

<a id="meta-analysis-results"></a>

## 10. Meta-Analysis Results

Run the Meta-Analysis Prompt (§6) against the collected per-language outputs and paste its response below. Expect three parts:

- **A.** Proposed AGBS edits (primarily Section 6500; also Section 6410 where SCP structure impacts TTP).
- **B.** Per-language assessment table.
- **C.** Recommendation.

---

**A. Proposed AGBS edits:**

(Paste meta-analysis output part A here, or delete this placeholder if no edits were proposed.)

---

**B. Per-language assessment table:**

(Paste meta-analysis output part B here.)

---

**C. Recommendation:**

(Paste meta-analysis output part C here.)

---

<a id="proposed-agbs-changes"></a>

## 11. Proposed AGBS Changes

Consolidated list of proposed AGBS edits surfaced by this test run, in a form suitable for pasting into an AGBS protocol change request.

- **Target section(s):** (e.g., Section 6500.3, Section 6410.11)
- **Current wording:** (quote the existing rule)
- **Proposed wording:** (new rule text)
- **Rationale:** (which language or languages exposed the gap, what the failure mode was, which mistake type (M1 through M5) triggered it)
- **Priority:** (MUST-fix / SHOULD-fix / NICE-TO-HAVE)

Delete this section entirely if no AGBS edits were proposed.

---

**End of test report.**
