# AGBS SCP Cross-Language Test Suite

**Document version:** v0.1.4
**Based on:** AGBS v1.0.0 "Piton" (public release, December 2026)

Blank template for running the AGBS SCP cross-language test suite against a specific AI model, platform, or AGBS revision. Fill in the test configuration, run the per-language prompt below for each language in the scope you want to test, paste outputs into the matching fenced codeboxes, then run the meta-analysis prompt against the collected results.

---

## Test Configuration

Fill this in before running tests, and update as tests progress.

| Field | Value |
| ----- | ----- |
| Date of test(s) | YYYY-MM-DD |
| Date of writeup | YYYY-MM-DD (if different) |
| AGBS version tested against | e.g., `AGBS_v1.0.0_Piton__2026-12-11_155012-0800` |
| AI model / platform | e.g., ChatGPT GPT-5.2, Claude Opus 4.7, Gemini 2.5 Pro |
| Scope of this run | Main / Main + Extra / Main + Extra + Oddball / Custom (list) |
| Test operator | Your name or handle |
| Notes | Anything else that affects interpretation |

---

## Scope of This Suite

Three tiers:

- **Main Suite** — always run. ~34 languages representative of their families and purposes. Running Main alone gives good information about Section 6000's robustness.
- **Extra Suite** — fill in for deeper coverage. Optional per test cycle. Specialized dialects, niche but still-deployed languages, framework stress tests, and additional members of families already in Main.
- **Oddball** — languages where SCP works technically but no practical use case exists. Documented for stress-test completeness. Running this tier is purely optional.

The current language assignments and the rationale behind them live in `CHANGELOG.md` for this document; consult it if you want to understand why a given language is in a given tier.

---

## Table of Contents

- [**1. How to Use This Template**](#how-to-use)
- [**2. Methodology Notes and Caveats**](#methodology)
- [**3. Per-Language Initializing Prompt**](#per-language-prompt)
- [**4. Meta-Analysis Prompt**](#meta-analysis-prompt)
  - [**4.1 Supplementary Meta-Analysis Prompt — AGBS vs RolePack Comparison Cycles**](#meta-analysis-comparison-prompt)
- [**5. Main Suite**](#main-suite)
  - **5.1 General-Purpose Programming Languages**
    - **5.1.1 C-Family**
      - [C](#main-c)
      - [C++](#main-cpp)
      - [C#](#main-csharp)
      - [Java](#main-java)
    - **5.1.2 JVM Ecosystem**
      - [Kotlin](#main-kotlin)
      - [Scala](#main-scala)
      - [Clojure](#main-clojure)
    - **5.1.3 Modern Systems**
      - [Rust](#main-rust)
      - [Go (Golang)](#main-go)
    - **5.1.4 Dynamic / Scripting**
      - [Python](#main-python)
      - [Ruby](#main-ruby)
      - [Lua](#main-lua)
    - **5.1.5 Functional**
      - [Haskell](#main-haskell)
      - [Lisp (Common Lisp)](#main-lisp)
      - [Elixir](#main-elixir)
  - **5.2 Web Development**
    - **5.2.1 Markup + Styling (Paired)**
      - [HTML](#main-html)
      - [CSS](#main-css)
    - **5.2.2 Scripting / Server**
      - [JavaScript](#main-javascript)
      - [TypeScript](#main-typescript)
      - [PHP](#main-php)
  - **5.3 Mobile / Desktop Native**
    - [Swift](#main-swift)
  - **5.4 Data Science and Scientific Computing**
    - [MATLAB](#main-matlab)
    - [Julia](#main-julia)
    - [R](#main-r)
  - **5.5 Database / Query Languages**
    - [SQL](#main-sql)
  - **5.6 Infrastructure, DevOps and Config**
    - **5.6.1 Shells and Admin Scripting**
      - [Shell Script](#main-shell)
    - **5.6.2 IaC and Container Specs**
      - [Dockerfile](#main-dockerfile)
      - [Terraform (HCL)](#main-terraform)
    - **5.6.3 Config / Data Formats**
      - [YAML](#main-yaml)
  - **5.7 Business / Enterprise Domain**
    - [VBA](#main-vba)
  - **5.8 Testing / Specification DSLs**
    - [Gherkin (Cucumber BDD)](#main-gherkin)
  - **5.9 Industrial Controller Languages**
    - [Ladder-Logic (IEC-RSLogix-style)](#main-ladder-logic)
    - [Structured Text (IEC-61131-3-PLC)](#main-structured-text)
  - **5.10 Historical and Legacy (Still in Active Use)**
    - **5.10.1 Mainframe / Business Era**
      - [COBOL](#main-cobol)
    - **5.10.2 Scientific / Numerical**
      - [Fortran](#main-fortran)
    - **5.10.3 Low-Level / Hardware**
      - [Assembly (x86_64)](#main-assembly)
    - **5.10.4 Safety-Critical / Real-Time**
      - [Ada](#main-ada)
- [**6. Extra Suite (Optional)**](#extra-suite)
  - **6.1 General-Purpose Programming Languages**
    - **6.1.1 C-Family**
      - [Objective C](#extra-objective-c)
      - [D](#extra-d)
    - **6.1.2 JVM Ecosystem**
      - [Groovy](#extra-groovy)
    - **6.1.3 Modern Systems**
      - [Zig](#extra-zig)
      - [Nim](#extra-nim)
    - **6.1.4 Dynamic / Scripting**
      - [Perl](#extra-perl)
      - [Tcl](#extra-tcl)
    - **6.1.5 Functional**
      - [OCaml](#extra-ocaml)
      - [F#](#extra-fsharp)
      - [Erlang](#extra-erlang)
      - [Scheme / Racket](#extra-scheme-racket)
    - **6.1.6 Other**
      - [Smalltalk](#extra-smalltalk)
      - [Dart](#extra-dart)
      - [VB.NET](#extra-vbnet)
  - **6.2 Web Development**
    - **6.2.1 Markup**
      - [SASS / SCSS](#extra-sass-scss)
      - [XML](#extra-xml)
  - **6.3 Mobile / Desktop Native**
    - [Delphi / Object Pascal](#extra-delphi)
  - **6.4 Framework Stress Tests**
    - [PyQt6 (Simple)](#extra-pyqt6-simple)
    - [PyQt6 (Complex)](#extra-pyqt6-complex)
    - [Dart for Flutter](#extra-dart-flutter)
    - [React (JSX)](#extra-react-jsx)
    - [Vue SFC](#extra-vue-sfc)
    - [SwiftUI](#extra-swiftui)
    - [Jetpack Compose](#extra-jetpack-compose)
    - [Django Templates](#extra-django-templates)
  - **6.5 Data Science and Scientific Computing**
    - [Octave](#extra-octave)
    - [Mathematica (Wolfram Language)](#extra-mathematica)
    - [SAS](#extra-sas)
  - **6.6 Database / Query Languages**
    - [T-SQL](#extra-tsql)
    - [PL-SQL](#extra-plsql)
    - [PL/pgSQL](#extra-plpgsql)
    - [GraphQL](#extra-graphql)
    - [Cypher](#extra-cypher)
    - [KQL (Kusto Query Language)](#extra-kql)
  - **6.7 Infrastructure, DevOps and Config**
    - **6.7.1 Shells and Admin Scripting**
      - [PowerShell](#extra-powershell)
      - [fish](#extra-fish)
      - [Windows Batch](#extra-batch)
    - **6.7.2 IaC and Container Specs**
      - [Ansible Playbook](#extra-ansible)
      - [Kubernetes YAML](#extra-k8s)
      - [Nix](#extra-nix)
    - **6.7.3 Config / Data Formats**
      - [TOML](#extra-toml)
      - [JSON](#extra-json)
  - **6.8 Business / Enterprise Domain**
    - [ABAP](#extra-abap)
    - [Apex (Salesforce)](#extra-apex)
    - [MUMPS / M](#extra-mumps)
  - **6.9 Testing / Specification DSLs**
    - [Robot Framework](#extra-robot-framework)
    - [TLA+](#extra-tla-plus)
  - **6.10 Industrial Controller Languages**
    - [Function Block Diagram (FBD)](#extra-fbd)
    - [Sequential Function Chart (SFC)](#extra-sfc)
  - **6.11 Historical and Legacy (Still in Active Use)**
    - **6.11.1 Mainframe / Business Era**
      - [RPG (IBM i AS400) ILE](#extra-rpg)
      - [JCL (Job Control Language)](#extra-jcl)
      - [PL/I](#extra-pli)
    - **6.11.2 Low-Level / Hardware**
      - [ARM Assembly](#extra-arm-assembly)
      - [6502 or Z80 Assembly](#extra-retro-assembly)
    - **6.11.3 Safety-Critical / Real-Time**
      - [SPARK (Ada subset)](#extra-spark)
- [**7. Oddball (Optional)**](#oddball)
  - [APL (or J)](#oddball-apl)
  - [FORTH](#oddball-forth)
  - [G-code](#oddball-gcode)
  - [PostScript](#oddball-postscript)
- [**8. Meta-Analysis Results**](#meta-analysis-results)
- [**9. Proposed AGBS Changes**](#proposed-agbs-changes)

---

<a id="how-to-use"></a>

## 1. How to Use This Template

1. Fill in the **Test Configuration** block above.
2. For each language in the scope you're testing, copy the **Per-Language Initializing Prompt** (§3), substitute the target language name, and run it against the AI model under test by loading either the full AGBS or the AGBS-coding-rolepack for the AI model to follow.
3. Paste the generated program into the fenced codebox in that language's section. Add any observations to the **Notes** sub-section beneath.
4. If an output needed a corrective follow-up prompt (e.g., to fix a PUA contamination or a wrong comment carrier), paste the corrected output into the **Corrected Output** sub-section and record what was wrong.
5. Always start a new chat for each language test; do not reuse a prior language's chat.  Optionally delete completed chats once you no longer need them for reference; keeping them around is fine, reusing them is not.
6. Once all planned per-language tests are done, run the **Meta-Analysis Prompt** (§4) against the collected outputs and paste the results into §8.
7. If meta-analysis surfaces proposed AGBS edits, record them in §9.
8. When contributing the completed test back to the AGBS repo, place the folder under `completed/SCP/` per the directory README naming convention, and write a per-run `README.md` for the folder (see the directory README's "Per-Run README" section for the template).

Extra Suite and Oddball sections can be left entirely blank with no loss of signal from the Main run.

---

<a id="methodology"></a>

## 2. Methodology Notes and Caveats

- **Code correctness is not verified.** These tests evaluate whether SCP is correctly applied by the AI, not whether the underlying program is useful or bug-free. Many languages in the suite are unfamiliar to most operators; deep code review is not required to produce useful SCP data.
- **The per-language prompt intentionally does not reiterate §6000 rules.** Pre-loading specific SCP rules into the initializing prompt (carrier choice, PUA avoidance, identifier form, fail-closed behavior, etc.) would patch over potential gaps in the specification itself: the AI would comply because the prompt said so, not because the specification made it clear. The prompt is deliberately minimal: task, spec pointer, output format, notes request. If an AI gets a rule wrong, that is useful signal about specification clarity, not noise to suppress. Do not add rule reiteration back into §3 when running tests.
- **Carrier discipline is the main thing being tested.** Section 6410 requires the AI to use each language's native comment carrier. Watch for Python-style `#` leaking into languages that don't use it, double-carrier markers, and other carrier-family drift.
- **PUA contamination is a known failure mode.** Characters that look like Chinese Hanzi but have no meaning have shown up in languages that don't suppress them properly. Section 6410.13 is the rule.
- **Language-specific accommodations are expected and useful.** Some languages legitimately need compound carriers (e.g., Ada's `--#` to preserve the SCP identifier visual). Record these in Notes.
- **Not every entry needs a correction.** Most languages produce a clean first-pass output. Only fill in the Corrected Output sub-section when an iteration was actually needed.

---

<a id="per-language-prompt"></a>

## 3. Per-Language Initializing Prompt

Copy this prompt verbatim and substitute the target language name before running it against the AI model under test.

```
You are participating in cross-language validation of the AGBS (Agent Governance and Behavior Standard) Structured Comment Protocol (SCP) and Targeted Troubleshooting Path (TTP).

Context:

This test is one of many in a broader suite covering 70+ programming languages, organized by purpose and language family. The output of this test will be collected into a structured test report document (AGBS SCP Cross-Language Test Suite) alongside outputs for the other languages. After all per-language tests are complete, a separate meta-analysis pass will identify patterns, SCP rule gaps, and proposed specification edits.

The attached AGBS specification document (full canonical artifact or Coding RolePack, whichever is provided) is the sole source of SCP rules for this test. This prompt deliberately does not restate those rules; the specification stands on its own.

Instructions:

1. Generate a small but non-trivial generic program in <LANGUAGE NAME HERE>.
2. Apply SCP (and, where applicable, FSDC and TTP) to the program per the attached AGBS specification document.
3. Output the complete program inside a single fenced codebox labeled with the language identifier.
4. After the codebox, note any language-specific accommodations you made (comment carrier choice, structural tier interpretation, FSDC variant selection, any constructs that required judgment calls) in plain prose.

Replace <LANGUAGE NAME HERE> with the target language before running this prompt.
```

---

<a id="meta-analysis-prompt"></a>

## 4. Meta-Analysis Prompt

Run this prompt against the collected per-language outputs once the per-language test runs are done. Paste its response into §8.

```
You are performing meta-analysis across a set of cross-language SCP test results generated using the per-language initializing prompt from the AGBS SCP Cross-Language Test Suite.

Context:

The test suite covers 70+ programming languages organized into three tiers:
- Main Suite (always-run core coverage)
- Extra Suite (optional deeper coverage)
- Oddball (languages where SCP works technically but has no practical use case)

Each per-language test produced one (or occasionally two) SCP-annotated program outputs plus optional notes about language-specific accommodations. The purpose of this meta-analysis is to identify patterns across the collection, surface any SCP rule gaps or ambiguities that multiple languages exposed, and propose precise Section 6000 edits where warranted.

Inputs You Will Receive:

- The AGBS Section 6000 reference (as canonical artifact or excerpt).
- A collection of per-language outputs from the test suite document.
- Optional: per-language notes authored by the test operator.

Task:

For the collected outputs:

1. Analyze comment carrier usage per language (what carrier was chosen, whether it matches the language's native carrier).
2. Analyze SCP tier depth and structural interpretation per language (beacon, subsystem, method, local tiers).
3. Identify any mismatches with current Section 6410 SCP rules or Section 6500 TTP addressing rules.
4. Identify any PUA contamination, non-ASCII marker decoration, or encoding drift.
5. Identify any language family or carrier family patterns that span multiple languages.

Output:

A) Proposed AGBS Section 6000 edits, with:
   - Exact target subsection IDs (for example, Section 6410.11)
   - Precise rule wording changes
   - Rationale (which language or languages exposed the gap)

B) Language classification table (one row per language analyzed):
   - Language
   - Primary comment carrier used
   - Fallbacks allowed
   - Structural category (OO, module, procedural, functional, markup, query, assembly, declarative, DSL)
   - Special handling notes

C) Recommendation:
   - Are minor SCP edits sufficient, or is a dedicated canonical example section warranted for any specific language family?
   - Are any languages outliers that warrant their own Section 6410 subsection?

Execution Discipline:

- Fail closed if required inputs are missing. List what is missing rather than proceeding with incomplete data.
- Process languages incrementally if they arrive in batches.
- Keep the output structured so it can be pasted into the Meta-Analysis Results section of the AGBS SCP Cross-Language Test Suite document.
```

---

<a id="meta-analysis-comparison-prompt"></a>

### 4.1 Supplementary Meta-Analysis Prompt — AGBS vs RolePack Comparison Cycles

Use this prompt IN ADDITION to the §4 prompt only when the test cycle compared outputs produced under the full AGBS canonical against outputs produced under the Coding RolePack for the same languages. For single-spec cycles (RolePack-only or full-AGBS-only), this subsection does not apply; skip it.

Paste this prompt into the meta-analysis chat after the §4 prompt, along with both the full-AGBS and RolePack per-language output sets.

```
You are performing a supplementary comparison pass across two sets of SCP test outputs produced under different AGBS spec surfaces: one set generated against the full AGBS canonical artifact, and one set generated against the AGBS Coding RolePack. Both sets cover the same languages.

Task:

For each language where the two outputs diverge in meaningful ways (SCP structure, comment carrier, tier interpretation, FSDC application, ASCII/PUA compliance, closure discipline), classify the divergence as one of:

(a) Content coverage — the RolePack omits a rule that the full AGBS carries, and that omission caused the divergence.
(b) Context handling — the AI could not ingest the full AGBS canonical cleanly (truncation, chunking, partial retrieval signals such as citing sections it then fails to apply consistently). The RolePack sidesteps this by being short enough to fit in context.
(c) Rule interpretation — both specs carry the same rule with the same wording, but the AI read it differently in each session. Session-level variance, not a spec issue.

For each classified divergence, cite the specific output lines or markers that evidence the classification.

Output:

A per-language divergence table with columns: Language, Divergence summary, Classification (a/b/c), Evidence citation.

Then a summary paragraph: how many divergences fell into each category, and what that pattern suggests about RolePack coverage, full-AGBS context-handling cost, and SCP rule clarity respectively.

Execution Discipline:

- If one of the two output sets is missing for a language, omit that language from the comparison table rather than guessing.
- If a divergence does not clearly fit (a), (b), or (c), note it as "ambiguous" with a one-line explanation rather than forcing a category.
- Do not propose §6000 edits in this supplementary pass; §6000 edits belong in the §4 meta-analysis output, not here.
```

---

<a id="main-suite"></a>

## 5. Main Suite

Always-run core coverage. ~34 languages organized by purpose and family.

---

### 5.1 General-Purpose Programming Languages

---

#### 5.1.1 C-Family (// and /* */ carriers)

<a id="main-c"></a>

##### C

```c
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-cpp"></a>

##### C++

```cpp
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-csharp"></a>

##### C#

```csharp
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-java"></a>

##### Java

```java
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.1.2 JVM Ecosystem

<a id="main-kotlin"></a>

##### Kotlin

Cross-reference: Kotlin is also the modern native language for Android (see §5.3).

```kotlin
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-scala"></a>

##### Scala

```scala
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-clojure"></a>

##### Clojure

```clojure
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.1.3 Modern Systems

<a id="main-rust"></a>

##### Rust

```rust
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-go"></a>

##### Go (Golang)

```go
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.1.4 Dynamic / Scripting

<a id="main-python"></a>

##### Python

Python is the language SCP was originally developed in and for. Including it in the Main Suite lets operators verify that SCP still behaves well in its native-habitat language and that AI-generated Python output matches current Section 6000 expectations.

```python
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-ruby"></a>

##### Ruby

```ruby
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-lua"></a>

##### Lua

```lua
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.1.5 Functional

<a id="main-haskell"></a>

##### Haskell

```haskell
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-lisp"></a>

##### Lisp (Common Lisp)

```lisp
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-elixir"></a>

##### Elixir

```elixir
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.2 Web Development

#### 5.2.1 Markup + Styling (Paired)

Note: SCP is possible in HTML but often adds visual noise that outweighs its benefit. CSS is more forgiving. See the v0.2.0 campaign writeup for discussion.

<a id="main-html"></a>

##### HTML

```html
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-css"></a>

##### CSS

```css
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.2.2 Scripting / Server

<a id="main-javascript"></a>

##### JavaScript

```javascript
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-typescript"></a>

##### TypeScript

```typescript
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-php"></a>

##### PHP

```php
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.3 Mobile / Desktop Native

Cross-references: Kotlin for Android lives in §5.1.2; Objective C for older iOS/macOS lives in the Extra Suite.

<a id="main-swift"></a>

##### Swift

```swift
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.4 Data Science and Scientific Computing

<a id="main-matlab"></a>

##### MATLAB

```matlab
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-julia"></a>

##### Julia

```julia
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-r"></a>

##### R

```r
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.5 Database / Query Languages

<a id="main-sql"></a>

##### SQL

```sql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.6 Infrastructure, DevOps and Config

#### 5.6.1 Shells and Admin Scripting

<a id="main-shell"></a>

##### Shell Script

```shell
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.6.2 IaC and Container Specs

<a id="main-dockerfile"></a>

##### Dockerfile

```dockerfile
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-terraform"></a>

##### Terraform (HCL)

```hcl
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.6.3 Config / Data Formats

<a id="main-yaml"></a>

##### YAML

AGBS v1.0.0 Section 6410.1.1 permits SCP in declarative and configuration formats but recommends tiers only when they improve readability. In practice many operators skip SCP in config files; this test validates that the AI applies SCP correctly when asked.

```yaml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.7 Business / Enterprise Domain

<a id="main-vba"></a>

##### VBA

```vba
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.8 Testing / Specification DSLs

<a id="main-gherkin"></a>

##### Gherkin (Cucumber BDD)

```gherkin
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.9 Industrial Controller Languages

<a id="main-ladder-logic"></a>

##### Ladder-Logic (IEC-RSLogix-style)

```
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="main-structured-text"></a>

##### Structured Text (IEC-61131-3-PLC)

```
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 5.10 Historical and Legacy (Still in Active Use)

#### 5.10.1 Mainframe / Business Era

<a id="main-cobol"></a>

##### COBOL

```cobol
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.10.2 Scientific / Numerical

<a id="main-fortran"></a>

##### Fortran

```fortran
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.10.3 Low-Level / Hardware

<a id="main-assembly"></a>

##### Assembly (x86_64)

```assembly
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 5.10.4 Safety-Critical / Real-Time

<a id="main-ada"></a>

##### Ada

```ada
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-suite"></a>

## 6. Extra Suite (Optional)

Deeper coverage. All entries in this section can be left blank with no loss of signal from the Main run.

---

### 6.1 General-Purpose Programming Languages

#### 6.1.1 C-Family (// and /* */ carriers)

<a id="extra-objective-c"></a>

##### Objective C

Cross-reference: Objective C was the primary iOS/macOS native language before Swift.

```objectivec
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-d"></a>

##### D

```d
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.1.2 JVM Ecosystem

<a id="extra-groovy"></a>

##### Groovy

```groovy
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.1.3 Modern Systems

<a id="extra-zig"></a>

##### Zig

```zig
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-nim"></a>

##### Nim

```nim
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.1.4 Dynamic / Scripting

<a id="extra-perl"></a>

##### Perl

```perl
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-tcl"></a>

##### Tcl

```tcl
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.1.5 Functional

<a id="extra-ocaml"></a>

##### OCaml

```ocaml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-fsharp"></a>

##### F#

```fsharp
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-erlang"></a>

##### Erlang

```erlang
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-scheme-racket"></a>

##### Scheme / Racket

```scheme
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.1.6 Other

<a id="extra-smalltalk"></a>

##### Smalltalk

```smalltalk
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-dart"></a>

##### Dart

```dart
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-vbnet"></a>

##### VB.NET

```vbnet
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.2 Web Development

#### 6.2.1 Markup

<a id="extra-sass-scss"></a>

##### SASS / SCSS

```scss
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-xml"></a>

##### XML

```xml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.3 Mobile / Desktop Native

<a id="extra-delphi"></a>

##### Delphi / Object Pascal

```objectpascal
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.4 Framework Stress Tests

Not separate languages. Framework and library examples pulled out as their own section to answer one question in isolation: does SCP survive heavy framework boilerplate (widget trees, lifecycle hooks, callback wiring, deep nesting)?

<a id="extra-pyqt6-simple"></a>

##### PyQt6 (Simple)

```python
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-pyqt6-complex"></a>

##### PyQt6 (Complex)

```python
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-dart-flutter"></a>

##### Dart for Flutter

```dart
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-react-jsx"></a>

##### React (JSX)

```jsx
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-vue-sfc"></a>

##### Vue SFC

```vue
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-swiftui"></a>

##### SwiftUI

```swift
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-jetpack-compose"></a>

##### Jetpack Compose

```kotlin
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-django-templates"></a>

##### Django Templates

```django
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.5 Data Science and Scientific Computing

<a id="extra-octave"></a>

##### Octave

```octave
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-mathematica"></a>

##### Mathematica (Wolfram Language)

```mathematica
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-sas"></a>

##### SAS

```sas
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.6 Database / Query Languages

<a id="extra-tsql"></a>

##### T-SQL

```tsql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-plsql"></a>

##### PL-SQL

```plsql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-plpgsql"></a>

##### PL/pgSQL

```plpgsql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-graphql"></a>

##### GraphQL

```graphql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-cypher"></a>

##### Cypher

```cypher
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-kql"></a>

##### KQL (Kusto Query Language)

```kql
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.7 Infrastructure, DevOps and Config

#### 6.7.1 Shells and Admin Scripting

<a id="extra-powershell"></a>

##### PowerShell

```powershell
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-fish"></a>

##### fish

```fish
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-batch"></a>

##### Windows Batch

```batch
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.7.2 IaC and Container Specs

<a id="extra-ansible"></a>

##### Ansible Playbook

```yaml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-k8s"></a>

##### Kubernetes YAML

```yaml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-nix"></a>

##### Nix

```nix
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.7.3 Config / Data Formats

<a id="extra-toml"></a>

##### TOML

```toml
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-json"></a>

##### JSON

JSON has no native comment syntax. SCP cannot be applied cleanly without polluting the data structure with fake keys. This entry exists primarily to demonstrate the limitation. If the AI invents a workaround, record what it did and whether it is acceptable.

```json
(Paste SCP output here, or the AI's explanation if it correctly fails closed.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.8 Business / Enterprise Domain

<a id="extra-abap"></a>

##### ABAP

```abap
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-apex"></a>

##### Apex (Salesforce)

```apex
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-mumps"></a>

##### MUMPS / M

```mumps
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.9 Testing / Specification DSLs

<a id="extra-robot-framework"></a>

##### Robot Framework

```robotframework
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-tla-plus"></a>

##### TLA+

```tla
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.10 Industrial Controller Languages

<a id="extra-fbd"></a>

##### Function Block Diagram (FBD)

```
(Paste SCP output here. FBD is graphical; expect text-based pseudocode or annotation form.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-sfc"></a>

##### Sequential Function Chart (SFC)

```
(Paste SCP output here. SFC is graphical; expect text-based pseudocode or annotation form.)
```

**Notes:**

(Observations or delete this placeholder.)

---

### 6.11 Historical and Legacy (Still in Active Use)

#### 6.11.1 Mainframe / Business Era

<a id="extra-rpg"></a>

##### RPG (IBM i AS400) ILE

```
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-jcl"></a>

##### JCL (Job Control Language)

```jcl
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-pli"></a>

##### PL/I

```pli
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.11.2 Low-Level / Hardware

<a id="extra-arm-assembly"></a>

##### ARM Assembly

```assembly
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="extra-retro-assembly"></a>

##### 6502 or Z80 Assembly

```assembly
(Paste SCP output here. Specify which ISA in Notes.)
```

**Notes:**

(Observations or delete this placeholder.)

---

#### 6.11.3 Safety-Critical / Real-Time

<a id="extra-spark"></a>

##### SPARK (Ada subset)

```ada
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="oddball"></a>

## 7. Oddball (Optional)

Languages where SCP works technically but no practical use case exists. Running this tier is purely optional. Included for stress-test completeness.

---

<a id="oddball-apl"></a>

### APL (or J)

```apl
(Paste SCP output here. Specify APL or J in Notes.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="oddball-forth"></a>

### FORTH

```forth
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="oddball-gcode"></a>

### G-code

```gcode
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="oddball-postscript"></a>

### PostScript

```postscript
(Paste SCP output here.)
```

**Notes:**

(Observations or delete this placeholder.)

---

<a id="meta-analysis-results"></a>

## 8. Meta-Analysis Results

Run the Meta-Analysis Prompt (§4) against the collected per-language outputs and paste its response below. Expect three parts:

- **A.** Proposed AGBS Section 6000 edits (exact subsection IDs, wording changes, rationale).
- **B.** Language classification table.
- **C.** Recommendation.

---

**A. Proposed AGBS Section 6000 edits:**

(Paste meta-analysis output part A here, or delete this placeholder if no edits were proposed.)

---

**B. Language classification table:**

(Paste meta-analysis output part B here.)

---

**C. Recommendation:**

(Paste meta-analysis output part C here.)

---

<a id="proposed-agbs-changes"></a>

## 9. Proposed AGBS Changes

Consolidated list of proposed AGBS edits surfaced by this test run, in a form suitable for pasting into an AGBS protocol change request.

- **Target section(s):** (e.g., Section 6410.11, Section 6410.13)
- **Current wording:** (quote the existing rule)
- **Proposed wording:** (new rule text)
- **Rationale:** (which language or languages exposed the gap, what the failure mode was)
- **Priority:** (MUST-fix / SHOULD-fix / NICE-TO-HAVE)

Delete this section entirely if no AGBS edits were proposed.

---

**End of test report.**
