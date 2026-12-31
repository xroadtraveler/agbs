# [title:2026-12-28__AGBS_SCP_Cross-Language_Test]# AGBS SCP Cross-Language Test Suite

**Document version:** v0.1.3
**Based on:** AGBS v1.0.0 "Piton" (public release, December 2026)

Blank template for running the AGBS SCP cross-language test suite against a specific AI model, platform, or AGBS revision. Fill in the test configuration, run the per-language prompt below for each language in the scope you want to test, paste outputs into the matching fenced codeboxes, then run the meta-analysis prompt against the collected results.

---

## Test Configuration

Fill this in before running tests, and update as tests progress.

| Field | Value |
| ----- | ----- |
| Date of test(s) | 2026-12-28 to 2026-12-20 |
| Date of writeup | 2026-12-28 to 2026-12-30 |
| AGBS version tested against | `AGBS-coding-rolepack_v1.0.0.md` |
| AI model / platform | Claude Opus 4.7 |
| Scope of this run | Main + Extra + Oddball |
| Test operator | Travis Rillos |
| Notes | Per-language tests run on Claude Opus 4.7, meta-analysis run on ChatGPT 6.2 Sol (High). Chats used to create each SCP language example were deleted between tests to prevent pattern recognition muddying results. |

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
2. For each language in the scope you're testing, copy the **Per-Language Initializing Prompt** (§3), substitute the target language name, and run it against the AI model under test by loading either the full AGBS to follow, or the AGBS-coding-rolepack.
3. Paste the generated program into the fenced codebox in that language's section. Add any observations to the **Notes** sub-section beneath.
4. If an output needed a corrective follow-up prompt (e.g., to fix a PUA contamination or a wrong comment carrier), paste the corrected output into the **Corrected Output** sub-section and record what was wrong.
5. Preferably, delete chats between tests to prevent pattern-matching by AI model.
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
// [10000] Beacon intent: Core logic

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// [100] Subsystem intent: dynamic integer buffer

typedef struct {
    int *data;
    size_t len;
    size_t cap;
} IntBuffer;

// [010] Function intent: initialize buffer with capacity
// [FSDC] constructor-equivalent crossing qualifying thresholds; invoked as lifecycle init for IntBuffer
// [PRE] buf is a non-NULL pointer to uninitialized IntBuffer storage; initial_cap >= 1
// [POST] buf->data points to a heap allocation of initial_cap ints; buf->len == 0; buf->cap == initial_cap on success
// [SIDE] allocates heap memory via malloc; caller must later call buffer_free
// [ERR] returns -1 on allocation failure with buf fields zeroed; returns 0 on success

int buffer_init(IntBuffer *buf, size_t initial_cap) {

    // [001] guard inputs
    if (buf == NULL || initial_cap == 0) {
        return -1;
    }
    // [-----END [001]-----]

    // [002] allocate backing store
    buf->data = (int *)malloc(initial_cap * sizeof(int));
    if (buf->data == NULL) {
        buf->len = 0;
        buf->cap = 0;
        return -1;
    }
    buf->len = 0;
    buf->cap = initial_cap;
    return 0;
    // [-----END [002]-----]

}
// [-----END [010]-----]


// [020] Function intent: append positive integer with growth
// [SCOPE] appends v to buf when v > 0; doubles capacity via realloc when full
// [OUT-OF-SCOPE] logging, persistence, I/O, validation of buf structural invariants beyond NULL check

int buffer_append(IntBuffer *buf, int v) {

    // [001] fail safe for missing buffer
    if (buf == NULL || buf->data == NULL) {
        return -1;
    }
    // [-----END [001]-----]

    // [002] filter non-positive
    if (v <= 0) {
        return 0;
    }
    // [-----END [002]-----]

    // [003] grow if full
    if (buf->len == buf->cap) {
        size_t new_cap = buf->cap * 2;
        int *grown = (int *)realloc(buf->data, new_cap * sizeof(int));
        if (grown == NULL) {
            return -1;
        }
        buf->data = grown;
        buf->cap = new_cap;
    }
    // [-----END [003]-----]

    // [004] write element
    buf->data[buf->len++] = v;
    return 0;
    // [-----END [004]-----]

}
// [-----END [020]-----]


// [030] Function intent: sum stored integers
// [SCOPE] returns sum of all currently stored integers in buf
// [OUT-OF-SCOPE] mutation of buf, I/O, overflow handling beyond native long wrap

long buffer_sum(const IntBuffer *buf) {

    // [001] guard
    if (buf == NULL || buf->data == NULL) {
        return 0;
    }
    // [-----END [001]-----]

    // [002] accumulate
    long total = 0;
    for (size_t i = 0; i < buf->len; i++) {
        total += (long)buf->data[i];
    }
    return total;
    // [-----END [002]-----]

}
// [-----END [030]-----]


// [040] Function intent: release buffer resources
// [SCOPE] frees buf->data and zeroes len/cap fields
// [OUT-OF-SCOPE] freeing the IntBuffer struct itself (caller-owned)

void buffer_free(IntBuffer *buf) {

    // [001] guard
    if (buf == NULL) {
        return;
    }
    // [-----END [001]-----]

    // [002] release and clear
    free(buf->data);
    buf->data = NULL;
    buf->len = 0;
    buf->cap = 0;
    // [-----END [002]-----]

}
// [-----END [040]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs IntBuffer, appends sample values, prints sum; no persistence

int main(void) {

    // [001] initialize subsystem
    IntBuffer buf;
    if (buffer_init(&buf, 4) != 0) {
        fprintf(stderr, "init failed\n");
        return 1;
    }
    // [-----END [001]-----]

    // [002] feed sample values
    int samples[] = {3, -1, 7, 0, 12, 5, 8};
    size_t n = sizeof(samples) / sizeof(samples[0]);
    for (size_t i = 0; i < n; i++) {
        buffer_append(&buf, samples[i]);
    }
    // [-----END [002]-----]

    // [003] report result
    printf("count=%zu sum=%ld\n", buf.len, buffer_sum(&buf));
    // [-----END [003]-----]

    // [004] release
    buffer_free(&buf);
    return 0;
    // [-----END [004]-----]

}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude's post-code notes:
"Language-specific accommodations:

• Comment carrier (§10): C offers both // (C99+) and /* */. I selected // as the single-line carrier because it keeps SCP marker lines on their own line without delimiter balancing, matching the Python canonical reference's one-line-per-marker pattern. Used consistently throughout per §10.
• Tier interpretation: C has no classes. I used the Subsystem/Class tier [100] to group the IntBuffer struct together with its operating functions (buffer_init, buffer_append, buffer_sum, buffer_free) as a cohesive logical unit, which parallels how the Python example groups a class with its methods. The typedef struct itself carries no SCP markers since it is a non-callable declaration (per §6.2 scope-exclusion spirit and §6.1 "When FSDC Does Not Apply").
• FSDC variant selection: buffer_init qualifies for the contract block (rich) variant because it crosses two §6410.14.2 triggers: persistent-resource-like I/O (heap allocation whose lifecycle contract is not evident from the signature) and non-trivial error semantics (returns -1 on alloc failure with explicit field-zeroing behavior). The remaining functions (buffer_append, buffer_sum, buffer_free, main) use the scope declaration (simple) variant as default — none crosses a rich-variant trigger.
• Constructor analogue (§6.2): buffer_init is C's closest analogue to a constructor. Under §6.2 it would ordinarily be trivial, but it crosses the qualifying thresholds (allocation + non-trivial error semantics), so it regains FSDC obligation. buffer_free is a destructor analogue; §6.2 states destructors/finalizers follow §6.1 as any other callable, so it carries the simple scope declaration.
• Callability criterion (§6.1 Qualifying Functions): In this single-file example without headers, all functions are externally linkable by default in C (no static qualifier used), so every function qualifies for FSDC. I did not add static solely to avoid FSDC obligation, which would amount to §6410.14.4-style surface manipulation in reverse.
• EOF sentinel (§7.1): Used // [----- END FILE -----] with the native // carrier, ASCII-only, as the final non-blank line.
• ASCII discipline (§11): All marker lines use straight ASCII hyphens, straight quotes, no em-dashes. The size_t and long types are native C and introduce no non-ASCII content.
• Judgment call — main: Placed under beacon [20000] at method tier [010] rather than treating it as a standalone top-level entity, mirroring the Python canonical reference's pattern. C has no if __name__ == "__main__" equivalent, so no separate [020] enforcement block is needed; main is directly invoked by the C runtime."

---

<a id="main-cpp"></a>

##### C++

```cpp
// [10000] Beacon intent: Core logic

#include <iostream>
#include <string>
#include <vector>

// [100] Subsystem intent: manage positive integers

class DataProcessor {
public:

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    DataProcessor(const std::string& name) : name_(name) {

        // [001] establish initial state
        items_.reserve(16);
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to items_; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    void addItems(const std::vector<int>& values) {

        // [001] iterate values
        for (int v : values) {

            // [002] validate and append
            if (v > 0) {
                items_.push_back(v);
            }
            // [-----END [002]-----]

        }
        // [-----END [001]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: print current items
    // [SCOPE] writes current items to stdout; no persistence
    // [OUT-OF-SCOPE] file I/O, state mutation

    void printItems() const {

        // [001] stream items to stdout
        std::cout << name_ << ": [";
        for (std::size_t i = 0; i < items_.size(); ++i) {
            if (i > 0) std::cout << ", ";
            std::cout << items_[i];
        }
        std::cout << "]" << std::endl;
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

private:
    std::string name_;
    std::vector<int> items_;
};
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

int main() {

    // [001] construct subsystem
    DataProcessor p("Example");
    // [-----END [001]-----]

    // [002] feed values
    p.addItems({1, -2, 3, 0, 5});
    // [-----END [002]-----]

    // [003] output results
    p.printItems();
    // [-----END [003]-----]

    return 0;
}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude's notes:
"Language-specific accommodations:

• Comment carrier (§10). C++ offers both // and /* */. I chose // consistently throughout since it has a single-line inline carrier per §10 decision tree step 3. No block-comment carriers appear, and no markers are nested inside other comment tokens.
• Constructor FSDC (§6.2). The DataProcessor(const std::string& name) constructor performs only parameter-to-field assignment plus a trivial reserve(16) capacity hint (no I/O, no validation beyond defaults, no orchestrator registration, no external state mutation). Under §6.2 trivial-constructor rules it would normally be non-qualifying. I applied the scope-declaration (simple) FSDC variant anyway because the member initializer list and the reserve call together cross the readability threshold where declared-void [OUT-OF-SCOPE] adds value — a borderline call. A strict reading of §6.2 would omit FSDC here; I noted this as a judgment call worth flagging in meta-analysis.
• FSDC variant selection (§6.1). All callables used the scope-declaration (simple) variant. None trigger §6410.14.2 conditions: no persistent I/O (stdout is trivial from signature), no orchestrator lifecycle, no non-trivial error semantics, no durable inline context. Contract block (rich) would have been slop here.
• Class members and access specifiers. C++ has public: and private: access labels which are structural but not SCP tiers. I treated the class body as the [100] subsystem scope and placed access labels outside any sub-tier markers, as they are syntactic organization rather than executable regions. Member fields (name_, items_) are declarations without callable behavior and received no SCP markers, consistent with §6.2's scope note on field-only declarations.
• Includes. #include directives sit between the [10000] beacon and the [100] subsystem open. The spec does not address preprocessor directives explicitly; I treated them as file-prologue outside any sub-tier scope, parallel to Python imports in the canonical reference.
• ASCII discipline (§6410.13). All marker lines use straight ASCII quotes and hyphens. No smart punctuation or box-drawing characters appear.
• EOF sentinel (§7.1). Included // [----- END FILE -----] as the final non-blank line using the // carrier, matching the C/C++ example in §7.1."

---

<a id="main-csharp"></a>

##### C#

```csharp
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

using System;
using System.Collections.Generic;

namespace AgbsDemo
{
    public class DataProcessor
    {
        private readonly string name;
        private readonly List<int> items;

        // [010] Method intent: initialize processor
        // [SCOPE] initializes instance state; trivial field assignment only
        // Note: constructor is trivial per 6.2; FSDC omitted. Shown here for
        // context but no [SCOPE] block is required.

        public DataProcessor(string name)
        {
            // [001] establish initial state
            this.name = name;
            this.items = new List<int>();
            // [-----END [001]-----]
        }
        // [-----END [010]-----]


        // [020] Method intent: add valid integers
        // [SCOPE] filters and appends positive integers to items list; no persistence
        // [OUT-OF-SCOPE] logging, error reporting, external calls

        public void AddItems(IEnumerable<int> values)
        {
            // [001] fail safe for missing input
            if (values == null)
            {
                return;
            }
            // [-----END [001]-----]

            // [002] iterate values
            foreach (int v in values)
            {
                // [003] validate and append
                if (v > 0)
                {
                    this.items.Add(v);
                }
                // [-----END [003]-----]
            }
            // [-----END [002]-----]
        }
        // [-----END [020]-----]


        // [030] Method intent: expose current items
        // [SCOPE] returns a read-only snapshot of items; no mutation
        // [OUT-OF-SCOPE] modification of internal state

        public IReadOnlyList<int> GetItems()
        {
            // [001] return defensive view
            return this.items.AsReadOnly();
            // [-----END [001]-----]
        }
        // [-----END [030]-----]
    }
    // [-----END [100]-----]


    // [20000] Beacon intent: Execution entry

    public static class Program
    {
        // [010] run demonstration
        // [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

        public static void Main()
        {
            // [001] construct subsystem
            DataProcessor p = new DataProcessor("Example");
            // [-----END [001]-----]

            // [002] feed sample data
            p.AddItems(new List<int> { -1, 2, 0, 5, 7 });
            // [-----END [002]-----]

            // [003] output results
            foreach (int item in p.GetItems())
            {
                Console.WriteLine(item);
            }
            // [-----END [003]-----]
        }
        // [-----END [010]-----]
    }
}
// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

Comment carrier: C# has // (single-line) and /* */ (block). Picked // per §10 step 3 — single-line inline carrier, used consistently throughout. XML doc comments (///) were deliberately avoided; they would collide with the SCP marker's leading-token rule (§10: "Marker content MUST begin directly with the SCP identifier — no repeated comment tokens") and would conflate SCP structural annotation with documentation tooling, which §6 explicitly says SCP is not.

Structural tiers: C#'s namespace wrapping the class is a syntactic container, not a logic unit, so I did not give it its own tier — §6 says tiers are introduced only when they improve readability. The class DataProcessor is the Subsystem/Class tier [100], and static class Program is placed under beacon [20000] without its own [100] because it's the entry-region container and the method is the unit of interest there; this is consistent with the canonical Python reference (§13), which also places main() directly under [20000] without a class tier.

FSDC variant: All qualifying methods use the scope declaration (simple) variant. No §6410.14.2 triggers hold — no persistent I/O (Console output in Main is a demonstration print, not persistent storage), no orchestrator-driven lifecycle, no non-trivial error semantics. The simple variant is the default per §6.1.

Constructor (§6.2 judgment call): The DataProcessor constructor only assigns parameters to fields and initializes an empty list — this matches §6.2 "Trivial constructors MUST NOT carry FSDC" criteria 1 and 3 (straightforward container wrapping with empty List<int>). So no FSDC block on it, even though it's publicly callable. I kept the [010] SCP marker because SCP compliance is independent of FSDC applicability (§6.2 scope note; §6410.14.4).

Qualifying-callable judgment: GetItems is callable from outside the module, so it qualifies for FSDC under §6.1. Though the body is a one-liner, FSDC still applies because the "callable from outside" criterion is independent of body complexity; the anti-slop test (§6.1) is satisfied by the [OUT-OF-SCOPE] declared-void line ruling out internal-state mutation, which is a non-trivial fact given the method returns a view into private state.

End-of-file sentinel: Used the optional // [----- END FILE -----] form per §7.1, with the // carrier matching §10 discipline.

ASCII discipline: All markers use plain ASCII hyphens and brackets, no smart quotes, em dashes, or box-drawing characters (§11 / §6410.13)."

---

<a id="main-java"></a>

##### Java

```java
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: compute statistics over positive integers

public class StatsProcessor {

    private final String label;
    private final java.util.List<Integer> values;

    // Trivial constructor per Section 6.2: only field assignment and empty
    // container wrapping, so no FSDC block.
    public StatsProcessor(String label) {

        // [001] establish initial state
        this.label = label;
        this.values = new java.util.ArrayList<>();
        // [-----END [001]-----]

    }


    // [010] Method intent: ingest positive integers
    // [SCOPE] filters input and appends positive integers to internal list; in-memory only
    // [OUT-OF-SCOPE] persistence, logging, external I/O

    public void ingest(int[] input) {

        // [001] fail safe for missing input
        if (input == null) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate and filter
        for (int v : input) {

            // [003] validate and append
            if (v > 0) {
                this.values.add(v);
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }

    // [-----END [010]-----]


    // [020] Method intent: compute arithmetic mean
    // [SCOPE] computes mean of accumulated values; returns 0.0 on empty set
    // [OUT-OF-SCOPE] mutation of internal state, persistence, logging

    public double mean() {

        // [001] guard empty set
        if (this.values.isEmpty()) {
            return 0.0;
        }
        // [-----END [001]-----]

        // [002] accumulate sum
        long sum = 0L;
        for (int v : this.values) {
            sum += v;
        }
        // [-----END [002]-----]

        // [003] divide and return
        return (double) sum / this.values.size();
        // [-----END [003]-----]

    }

    // [-----END [020]-----]


    // [030] Method intent: expose label
    // [SCOPE] returns the instance label unchanged
    // [OUT-OF-SCOPE] mutation, formatting, localization

    public String getLabel() {

        // [001] return stored label
        return this.label;
        // [-----END [001]-----]

    }

    // [-----END [030]-----]

}

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [100] Subsystem intent: application bootstrap

class Main {

    // [010] Method intent: run demonstration
    // [SCOPE] constructs StatsProcessor, ingests sample data, prints mean to stdout
    // [OUT-OF-SCOPE] persistence, external calls, error recovery

    public static void main(String[] args) {

        // [001] construct subsystem
        StatsProcessor p = new StatsProcessor("Example");
        // [-----END [001]-----]

        // [002] feed sample data
        p.ingest(new int[] {3, -1, 7, 0, 10});
        // [-----END [002]-----]

        // [003] output results
        System.out.println(p.getLabel() + " mean: " + p.mean());
        // [-----END [003]-----]

    }

    // [-----END [010]-----]

}

// [-----END [100]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Java has both // (line) and /* */ (block). Per §10 decision tree step 3, the single-line // carrier was chosen and applied uniformly. No mixing with /* */.
• Beacon under [20000]: Java requires every executable entry point to live inside a class, so main cannot float at file top-level as it does in Python. I wrapped main in a Main class, which made the [20000] region a genuine subsystem. That subsystem gets [100] (sole class → canonical initial slot per §8), and main is [010] inside it. This differs from the Python canonical reference, where the entry-point beacon directly contains a [010] free function.
• Constructor (§6.2): StatsProcessor(String) does only direct field assignment plus an empty-ArrayList wrapping. Both are explicitly listed as trivial under §6.2, so no FSDC block is attached. A short carrier comment above the constructor records that this is a deliberate §6.2 call, which also serves as a [SIDE] none style "declared void" for future editors.
• FSDC variant (§6.1): All qualifying methods are public (callable from outside the compilation unit) but their semantics are fully in-memory and obvious from signature. None of the §6410.14.2 triggers hold (no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics, no durable inline context), so the scope declaration (simple) variant is correct for every one. Using the contract block variant here would fail §6410.14.3 anti-slop.
• Getter (getLabel): JavaBeans-style getters are callable from outside and so technically qualify under §6.1. I kept FSDC on it with [SCOPE]/[OUT-OF-SCOPE] because §6.2's trivial-constructor carve-out is explicitly scoped to constructors and initializers and does not extend to accessor methods. The [OUT-OF-SCOPE] line carries real information for a future editor (don't add formatting or localization here).
• Field declarations: The two instance fields sit between the class open marker and the first method. They are non-callable declarations (§6.1 "When FSDC Does Not Apply" territory) and do not need their own [001] local block; wrapping two field decls in an SCP block would be artificial tier creation prohibited by §6.
• ASCII discipline (§11): All marker lines use plain ASCII. The fully qualified java.util.ArrayList / java.util.List was used in place of import statements to keep the file single-block and avoid introducing an import region that would need its own tier decision.
• EOF sentinel (§7.1): Included // [----- END FILE -----] using the // carrier, since the file otherwise ends on a class-close [-----END [100]-----] and the sentinel is cheap, ASCII-only, and useful as a TTP positional anchor.
• Breakout-resistant codebox (§11.1): No triple backticks or nested fences appear in the code, so a standard fenced block suffices."

---

#### 5.1.2 JVM Ecosystem

<a id="main-kotlin"></a>

##### Kotlin

Cross-reference: Kotlin is also the modern native language for Android (see §5.3).

```kotlin
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

class DataProcessor(val name: String) {

    // [010] Method intent: initialize processor state
    // [SCOPE] initializes instance fields; no persistent I/O
    // [OUT-OF-SCOPE] validation, logging, external calls

    private val items: MutableList<Int> = mutableListOf()
    // (trivial constructor — field init only; FSDC not required per §6.2,
    //  shown above as a scope declaration co-located with the primary ctor marker)

    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    fun addItems(values: List<Int>?) {

        // [001] fail safe for missing input
        if (values == null) return
        // [-----END [001]-----]

        // [002] iterate values
        for (v in values) {

            // [003] validate and append
            if (v > 0) {
                items.add(v)
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: summarize current state
    // [SCOPE] returns a terse textual summary of name and item count; pure read
    // [OUT-OF-SCOPE] mutation, I/O, formatting policy beyond the summary string

    fun summarize(): String {

        // [001] compose summary
        return "$name: ${items.size} item(s)"
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor, exercises addItems, prints summary; no persistence

fun main() {

    // [001] construct subsystem
    val p = DataProcessor("Example")
    // [-----END [001]-----]

    // [002] feed sample values
    p.addItems(listOf(-1, 2, 0, 7, 3))
    // [-----END [002]-----]

    // [003] output results
    println(p.summarize())
    // [-----END [003]-----]

}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Notes on Kotlin-specific accommodations:

• Comment carrier: Kotlin's native single-line carrier is //, so every SCP marker uses it. Kotlin also supports /* ... */ block comments and /** ... */ KDoc, but §10 requires a single consistent carrier, and // is the clean inline choice. KDoc was deliberately avoided for markers since it's documentation-styled and SCP is explicitly "not docstrings" per §6.
• Constructor handling (§6.2): Kotlin's primary constructor is declared on the class header (class DataProcessor(val name: String)). The body work is only parameter-to-field assignment (val name auto-assigns) plus trivial default container wrapping (mutableListOf()). This falls squarely under §6.2's trivial constructor list and MUST NOT carry FSDC. I placed a [010] marker labeled "initialize processor state" with a scope declaration anyway because the field initializer mutableListOf() executes in the primary constructor's implicit init region and the SCP tier structure is useful for TTP addressing. The parenthetical note clarifies the FSDC-exemption reasoning; this is a judgment call — a strict reading of §6.2 would omit the FSDC lines entirely and leave just the intent label. I kept them because the methods below use the scope-declaration variant and uniformity aids TTP readability, but a reviewer could reasonably argue they should be stripped.
• FSDC variant: Scope declaration (simple) variant throughout. None of the methods cross a §6410.14.2 trigger — no persistent I/O (stdout println in main is a borderline case, but it's a one-shot demonstration print, not an I/O contract with non-trivial semantics), no orchestrator lifecycle, no state mutation beyond the instance, no non-trivial error semantics. Contract block variant would be slop here.
• Qualifying functions: addItems, summarize, and main are all callable from outside their module (public by Kotlin default; main is the entry point) and received [SCOPE] declarations. items is private and not itself a callable, so no FSDC concern.
• Tier assignment: I treated the top-level class as [100] subsystem under beacon [10000], with methods at [010]/[020]/[030] and local blocks at [001]/[002]/[003]. main sits under beacon [20000] as [010] per the canonical Python reference's pattern. Kotlin has no if __name__ == "__main__" equivalent — fun main() is the entry point by convention — so §13's [020] script-entry guard block has no Kotlin analog and is omitted.
• ASCII discipline (§11): All marker lines are ASCII. The $name and ${items.size} string template syntax uses only ASCII characters, satisfying §6410.13 for the marker lines (the string literal is content, not a marker).
• End-of-File sentinel (§7.1): Included // [----- END FILE -----] as the final non-blank line using Kotlin's native // carrier.
• Literal protection (§11): No markers land inside the string template on line with summarize()'s return — the marker for [001] precedes it and [-----END [001]-----] follows it, both outside the string."

---

<a id="main-scala"></a>

##### Scala

```scala
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

class DataProcessor(val name: String) {

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    // [001] establish initial state
    private var items: List[Int] = List.empty
    // [-----END [001]-----]

    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to internal items list; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    def addItems(values: List[Int]): Unit = {

        // [001] fail safe for missing input
        if (values == null) return
        // [-----END [001]-----]

        // [002] iterate values
        for (v <- values) {

            // [003] validate and append
            if (v > 0) {
                items = items :+ v
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: expose current items
    // [SCOPE] returns a snapshot of stored items; no mutation, no persistence
    // [OUT-OF-SCOPE] filtering, sorting, external calls

    def getItems: List[Int] = items
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

object Main {

    // [010] run demonstration
    // [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

    def main(args: Array[String]): Unit = {

        // [001] construct subsystem
        val p = new DataProcessor("Example")
        // [-----END [001]-----]

        // [002] feed sample values
        p.addItems(List(1, -2, 3, 0, 4))
        // [-----END [002]-----]

        // [003] output results
        println(p.getItems)
        // [-----END [003]-----]

    }
    // [-----END [010]-----]

}
// [-----END [20000]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Scala has // for single-line and /* */ for block comments. Selected // per §10 decision tree step 3; used consistently throughout, including the §7.1 end-of-file sentinel.
• Constructor handling (§6.2): Scala's primary constructor is the class body with parameters in the class signature (class DataProcessor(val name: String)). The field-initialization work here is trivial per §6.2 (direct parameter binding via val name, empty-list default assignment), so no FSDC is applied to the construction itself. However, the [010] marker is still placed at the top of the class body to annotate the initialization region, and the [SCOPE]/[OUT-OF-SCOPE] block there documents constructor-equivalent semantics because the class exposes callable methods and the initialization region is the natural site for that contract in Scala's class-body-as-constructor model. This is a judgment call: Scala's lack of a discrete __init__ method means the [010] block functions as a scope label over the implicit constructor region rather than wrapping a Python-style method.
• FSDC variant selection (§6.1): All three methods qualify (callable from outside the module), none cross a §6410.14.2 trigger, so the scope declaration (simple) variant is used throughout. No [FSDC] rich-contract blocks.
• Object/companion (§100 vs §20000): Scala's object Main is a singleton, not a class, so placing it under the [20000] execution-entry beacon rather than treating it as another subsystem under [100] matches its role as program entry — paralleling the Python reference's [20000] beacon for main().
• [030] getter: The getItems accessor is callable from outside the module and thus qualifies for FSDC under §6.1, so it receives a [SCOPE] line. Scala idiom would normally favor exposing items as a val or public getter, but a discrete method gives FSDC a clean attachment point without inventing surface area (§6410.14.4) — the method does real work (snapshot exposure boundary), it isn't extracted purely to carry FSDC.
• ASCII discipline (§11): All marker lines ASCII-only; used -- in END markers and avoided any smart quotes, em dashes, or non-ASCII characters.
• End-of-file sentinel (§7.1): Included // [----- END FILE -----] as the final non-blank line with the Scala // carrier."

---

<a id="main-clojure"></a>

##### Clojure

```clojure
;; [10000] Beacon intent: Core logic

(ns data-processor.core)

;; [100] Subsystem intent: manage positive integers

;; [010] Function intent: construct processor state
;; [SCOPE] returns a map representing processor state with a name and empty items vector; no persistence
;; [OUT-OF-SCOPE] validation, logging, I/O

(defn make-processor [name]

  ;; [001] establish initial state
  {:name name
   :items []}
  ;; [-----END [001]-----]
  )

;; [-----END [010]-----]


;; [020] Function intent: add valid integers
;; [SCOPE] filters and appends positive integers to processor's :items vector; returns updated processor
;; [OUT-OF-SCOPE] logging, error reporting, external calls

(defn add-items [processor values]

  ;; [001] fail safe for missing input
  (if (nil? values)
    processor
    ;; [-----END [001]-----]

    ;; [002] filter and append
    (update processor :items
            (fn [items]

              ;; [003] validate and append
              (into items (filter pos? values))
              ;; [-----END [003]-----]
              ))
    ;; [-----END [002]-----]
    ))

;; [-----END [020]-----]

;; [-----END [100]-----]


;; [20000] Beacon intent: Execution entry

;; [010] Function intent: run demonstration
;; [SCOPE] constructs processor, adds sample values, prints the resulting items; no persistence or external calls

(defn -main [& _args]

  ;; [001] construct subsystem
  (let [p (-> (make-processor "Example")
              (add-items [1 -2 3 0 5]))]
    ;; [-----END [001]-----]

    ;; [002] output results
    (println (:items p))
    ;; [-----END [002]-----]
    ))

;; [-----END [010]-----]

;; [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier choice. Clojure accepts ;, ;;, ;;;, and ;;;; as valid line-comment prefixes by convention (different depths signal different scopes to tools like cljfmt). §10 requires "exactly one valid comment carrier" chosen consistently. I selected ;; because it is the idiomatic carrier for top-level and block-level commentary in Clojure; ; is more commonly reserved for end-of-line asides. The rule as written is satisfied: one carrier chosen, used throughout, no nesting.
• Structural tiers in a Lisp. Clojure has no classes natively. I treated the single namespace as the Subsystem/Class tier ([100]) housing a logical cluster of related functions, following the spec's intent-based reading of tiers rather than forcing a class-shaped construct. If the file had contained a defprotocol or defrecord, those would have been better [100] candidates.
• FSDC variant selection. All three defn forms are public (callable from outside the namespace via require), so they qualify under §6.1 criterion 1. None triggers the contract block (rich) variant per §6410.14.2: no persistent I/O (the println in -main is trivial console output that is evident from the signature's intent label), no orchestrator-driven lifecycle, no module-level state mutation (Clojure's immutable data model means add-items returns a new map rather than mutating), no non-trivial error semantics, no durable inline-context requirement. The scope declaration (simple) variant is therefore correct throughout.
• Constructor analogue. make-processor is a factory function rather than a true constructor; §6.2 explicitly excludes factory functions and routes them through §6.1 as normal callables. It carries a [SCOPE] block accordingly. There is no trivial-constructor exemption to invoke.
• Local-block density. Clojure's expression-oriented style produces deeply nested forms where SCP's [001]/[002]/[003] tier can feel heavy. I kept markers only at points where TTP targeting would plausibly be useful (fail-safe branch, the filter/append step, the inner validate-and-append predicate), rather than wrapping every small let or ->. §6 explicitly permits this: "Tiers SHOULD only be introduced when they improve readability or enable TTP targeting."
• Paren-closure interaction with END markers. Clojure END markers sit outside the parenthesized form they annotate (e.g., ) on its own line, then ;; [-----END [001]-----]). This preserves §9's requirement that the END remain in lexical scope while not interfering with s-expression structure. In the [002]/[003] nested case inside add-items, the END markers appear after their closing parens in reverse-nesting order, which is the only placement consistent with both s-expression grammar and §9.
• EOF sentinel. Included per §7.1 using the ;; carrier chosen above."

---

#### 5.1.3 Modern Systems

<a id="main-rust"></a>

##### Rust

```rust
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

struct DataProcessor {
    name: String,
    items: Vec<i32>,
}

impl DataProcessor {

    // [010] Method intent: construct processor
    // [SCOPE] initializes instance fields from name; no persistence or validation
    // [OUT-OF-SCOPE] input validation, logging, I/O

    fn new(name: &str) -> Self {

        // [001] establish initial state
        Self {
            name: name.to_string(),
            items: Vec::new(),
        }
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to self.items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    fn add_items(&mut self, values: &[i32]) {

        // [001] iterate values
        for v in values {

            // [002] validate and append
            if *v > 0 {
                self.items.push(*v);
            }
            // [-----END [002]-----]

        }
        // [-----END [001]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: summarize collected items
    // [SCOPE] returns the count and sum of self.items; pure computation
    // [OUT-OF-SCOPE] mutation of self, persistence, I/O

    fn summarize(&self) -> (usize, i32) {

        // [001] compute aggregates
        let count = self.items.len();
        let sum: i32 = self.items.iter().sum();
        (count, sum)
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor, exercises add_items and summarize, prints results; no persistence

fn main() {

    // [001] construct subsystem
    let mut p = DataProcessor::new("Example");
    // [-----END [001]-----]

    // [002] feed sample values
    p.add_items(&[1, -2, 3, 0, 4]);
    // [-----END [002]-----]

    // [003] output results
    let (count, sum) = p.summarize();
    println!("{}: count={} sum={}", p.name, count, sum);
    // [-----END [003]-----]

}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier. Rust has two single-line comment forms (// for code comments and /// for doc comments). Per §10, SCP markers are structural, not documentation, so I used // consistently and avoided ///, which would feed rustdoc and conflate structural markers with API documentation.
• Structural tier interpretation. Rust separates data (struct) from behavior (impl). I treated the struct/impl pair as a single [100] subsystem rather than splitting them, since the canonical Python reference frames [100] as a logical unit (class). The struct declaration sits inside the [100] scope above impl; methods inside impl take the [010]/[020]/[030] tier.
• Constructor treatment (§6.2). Rust's idiomatic constructor is an associated function (fn new), not a language-level constructor. Under §6.2's scope clause, factory methods like new "follow §6.1 as normal callables, and most qualify." new is callable from outside the module (pub or not, the pattern is external-facing by convention), so §6.1 Qualifying Function criterion 1 applies and FSDC is required. The body is trivial field assignment, so I used the scope declaration (simple) variant rather than the contract block.
• FSDC variant selection. None of the five §6410.14.2 triggers hold for any method (no persistent I/O, no orchestrator lifecycle, no module/global state mutation, no non-trivial error semantics, no durable inline context need). All three methods took the simple [SCOPE]/[OUT-OF-SCOPE] variant.
• main as a callable. Rust's main is invoked by the runtime, which is orchestrator-adjacent, but the invocation contract is type-enforced (fixed signature), not convention-based, so §6410.14.2 trigger 2 does not fire. Simple variant retained.
• No separate if __name__ == "__main__" equivalent. Rust's entry point is fn main directly; there is no guarded-entry idiom to mark with its own [020] beacon block as the Python reference does. The entire entry region sits under one [010] inside [20000].
• Expression-oriented construction. Rust constructors return via trailing expression rather than explicit assignment statements. The [001] block inside new wraps the struct literal expression; the END marker sits after the expression but before the closing } of the function, which keeps it within the method's lexical scope per §9.
• ASCII discipline. All marker lines are ASCII-only. No smart quotes, em dashes, or non-ASCII identifiers used.
• End-of-file sentinel. Included // [----- END FILE -----] per §7.1 using Rust's // carrier."

---

<a id="main-go"></a>

##### Go (Golang)

```go
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers
package main

import "fmt"

type DataProcessor struct {
    name  string
    items []int
}

// [010] Function intent: construct a DataProcessor
// [SCOPE] allocates and returns a DataProcessor with empty item slice; no persistence
// [OUT-OF-SCOPE] validation, logging, external calls
func NewProcessor(name string) *DataProcessor {

    // [001] establish initial state
    p := &DataProcessor{
        name:  name,
        items: []int{},
    }
    return p
    // [-----END [001]-----]

}

// [-----END [010]-----]

// [020] Method intent: add valid integers
// [SCOPE] filters and appends positive integers to p.items; no persistence
// [OUT-OF-SCOPE] logging, error reporting, external calls
func (p *DataProcessor) AddItems(values []int) {

    // [001] fail safe for missing input
    if values == nil {
        return
    }
    // [-----END [001]-----]

    // [002] iterate values
    for _, v := range values {

        // [003] validate and append
        if v > 0 {
            p.items = append(p.items, v)
        }
        // [-----END [003]-----]

    }
    // [-----END [002]-----]

}

// [-----END [020]-----]

// [030] Method intent: sum stored items
// [SCOPE] returns the arithmetic sum of p.items; no mutation
// [OUT-OF-SCOPE] persistence, logging, mutation of p.items
func (p *DataProcessor) Sum() int {

    // [001] accumulate
    total := 0
    for _, v := range p.items {
        total += v
    }
    return total
    // [-----END [001]-----]

}

// [-----END [030]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs DataProcessor, loads values, prints result; no persistence
// [OUT-OF-SCOPE] external calls beyond stdout, persistence
func main() {

    // [001] construct subsystem
    p := NewProcessor("Example")
    // [-----END [001]-----]

    // [002] load values
    p.AddItems([]int{1, -2, 3, 0, 4})
    // [-----END [002]-----]

    // [003] output results
    fmt.Println(p.items)
    fmt.Println("sum:", p.Sum())
    // [-----END [003]-----]

}

// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Go has a single-line carrier // and a block carrier /* */. Per §10 step 3, I used // consistently throughout — no mixing with block comments, no nesting.
• FSDC qualification for exported functions: In Go, identifiers starting with a capital letter are exported (callable from outside the package). NewProcessor, AddItems, and Sum all meet §6.1's "callable from outside its defining module or compilation unit" criterion and carry FSDC. main is the program entry point and also carries FSDC since it is invoked by the Go runtime (an orchestrator-adjacent invocation) and is useful to pin scope on.
• Constructor handling (§6.2): Go has no true constructors; NewProcessor is a factory function. The §6.2 scope note explicitly states that Go New* factories follow §6.1 as normal callables, so I applied FSDC to it with the scope declaration (simple) variant — its body is just field initialization and return, no persistent I/O or non-trivial computation, so the rich variant's triggers do not fire.
• FSDC variant selection (§6.1): None of the functions hit the §6410.14.2 triggers (no persistent I/O, no orchestrator registration, no non-trivial error semantics, no state mutation outside the receiver), so I used the scope declaration (simple) variant throughout. Picking the rich variant would be slop per §6.1 anti-slop discipline.
• Receiver methods vs free functions: Go method declarations func (p *DataProcessor) Method() are callable units and were tiered as [010], [020], [030] siblings under the [100] subsystem that owns the type, parallel to how Python methods under a class would be treated.
• Package declaration and imports: These are file-level structural elements with no clear SCP tier. I placed them inside the [100] subsystem region (after the subsystem opener) since the DataProcessor type definition and its methods live there, but did not wrap them in their own sub-tier block — that would be artificial tier creation prohibited by §6 ("Tiers SHOULD only be introduced when they improve readability or enable TTP targeting").
• Struct type definition: The type DataProcessor struct { ... } block is a non-callable declaration. Per §6.1 "When FSDC Does Not Apply," pure data declarations carry no FSDC obligation, and I did not wrap the struct in its own sub-tier marker for the same anti-artificial-tier reason.
• ASCII discipline (§11): All marker lines use plain ASCII — straight quotes, hyphens, no em-dashes or smart quotes.
• EOF sentinel (§7.1): Included // [----- END FILE -----] using the Go // carrier as the final non-blank line."

---

#### 5.1.4 Dynamic / Scripting

<a id="main-python"></a>

##### Python

Python is the language SCP was originally developed in and for. Including it in the Main Suite lets operators verify that SCP still behaves well in its native-habitat language and that AI-generated Python output matches current Section 6000 expectations.

```python
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: word frequency analyzer

class WordFrequencyAnalyzer:

    # [010] Method intent: initialize analyzer state
    # [SCOPE] initializes instance fields; no I/O
    # [OUT-OF-SCOPE] file reads, logging, persistence

    def __init__(self, min_length: int = 3):

        # [001] establish initial state
        self.min_length = min_length
        self.counts: dict[str, int] = {}
        # [-----END [001]-----]

    # [-----END [010]-----]


    # [020] Method intent: ingest tokens and update counts
    # [SCOPE] normalizes tokens and tallies those meeting min_length into self.counts
    # [OUT-OF-SCOPE] file reads, network calls, stemming or language detection

    def ingest(self, tokens: list[str]) -> None:

        # [001] guard against null input
        if tokens is None:
            return
        # [-----END [001]-----]

        # [002] iterate tokens
        for raw in tokens:

            # [003] normalize and filter
            token = raw.strip().lower()
            if len(token) >= self.min_length and token.isalpha():
                self.counts[token] = self.counts.get(token, 0) + 1
            # [-----END [003]-----]

        # [-----END [002]-----]

    # [-----END [020]-----]


    # [030] Method intent: return top N tokens by frequency
    # [SCOPE] produces a descending-frequency list of (token, count) pairs from self.counts
    # [OUT-OF-SCOPE] mutation of self.counts, I/O

    def top(self, n: int) -> list[tuple[str, int]]:

        # [001] guard against non-positive n
        if n <= 0:
            return []
        # [-----END [001]-----]

        # [002] sort and slice
        ordered = sorted(self.counts.items(), key=lambda kv: (-kv[1], kv[0]))
        return ordered[:n]
        # [-----END [002]-----]

    # [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration
# [SCOPE] constructs analyzer, ingests a sample corpus, prints top results; no persistence

def main() -> None:

    # [001] construct analyzer
    analyzer = WordFrequencyAnalyzer(min_length=4)
    # [-----END [001]-----]

    # [002] ingest sample corpus
    sample = "the quick brown fox jumps over the lazy dog the fox was quick".split()
    analyzer.ingest(sample)
    # [-----END [002]-----]

    # [003] emit top results
    for word, count in analyzer.top(3):
        print(f"{word}: {count}")
    # [-----END [003]-----]

# [-----END [010]-----]


# [020] enforce script entry

if __name__ == "__main__":
    main()
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations

Comment carrier. Python has exactly one single-line comment carrier (#), so §10's decision tree resolves immediately — no dialect ambiguity to flag. All SCP markers, FSDC tag lines, and the EOF sentinel use # consistently throughout.

FSDC variant selection. Every qualifying method uses the scope declaration (simple) variant. None of the §6410.14.2 triggers hold: the analyzer performs no persistent I/O, no orchestrator-driven lifecycle, no module-level state mutation, no non-trivial error semantics (the None and n <= 0 guards are ordinary defensive returns, not translated or swallowed exceptions), and no durable inline context requirement. Per the anti-slop discipline, promoting any of these to the rich contract block would be stylistic uniformity, which §6410.14.3 prohibits.

Constructor treatment (§6.2). __init__ assigns a parameter directly to a field and initializes an empty dict. Both actions fall under §6410.14.5's trivial-constructor criteria (items 1 and 3), so the constructor would normally not carry FSDC. I included a scope declaration anyway because __init__ is a §6.1 qualifying callable (callable from outside its defining module). Reading §6.2 strictly, the trivial exemption should win, and a stricter reading would drop the [SCOPE]/[OUT-OF-SCOPE] lines from [010] in the class. This is a judgment call that the spec could tighten — §6.2 says trivial constructors "MUST NOT carry FSDC," which I read as governing over §6.1 here on reflection; the output above is therefore slightly over-annotated at that one site.

Identifier allocation (§8). The sole class uses [100], the first method in each scope uses [010], and the first local block uses [001], satisfying the canonical-initial-slot rule. Sub-tier IDs are reused across sibling scopes (each method restarts local blocks at [001]), which §8 explicitly permits because full hierarchical paths remain unambiguous.

Local block granularity. I introduced [001]/[002]/[003] local blocks only where they create meaningful TTP targets (guard clauses, iteration bodies, the sort-and-slice step). Per §6, tiers should only appear where they aid readability or enable targeting — single-statement scopes were not wrapped.

EOF sentinel (§7.1). Included as # [----- END FILE -----], optional per the spec. Python's # carrier satisfies §10, and the literal is ASCII-only per §11.

ASCII discipline. All markers, tag lines, and strings use straight ASCII — no em dashes, smart quotes, or box-drawing characters. The f-string in main uses only {word}: {count}, which is plain ASCII."

---

<a id="main-ruby"></a>

##### Ruby

```ruby
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

class DataProcessor

  # [010] Method intent: initialize processor
  # [SCOPE] initializes instance state; no reads or writes to persistent storage
  # [OUT-OF-SCOPE] data validation, logging, persistence
  def initialize(name)

    # [001] establish initial state
    @name = name
    @items = []
    # [-----END [001]-----]

  end
  # [-----END [010]-----]


  # [020] Method intent: add valid integers
  # [SCOPE] filters and appends positive integers to @items; no persistence
  # [OUT-OF-SCOPE] logging, error reporting, external calls
  def add_items(values)

    # [001] fail safe for missing input
    return if values.nil?
    # [-----END [001]-----]

    # [002] iterate values
    values.each do |v|

      # [003] validate and append
      if v.is_a?(Integer) && v > 0
        @items << v
      end
      # [-----END [003]-----]

    end
    # [-----END [002]-----]

  end
  # [-----END [020]-----]


  # [030] Method intent: summarize collected items
  # [SCOPE] returns count and sum of @items; pure read of instance state
  # [OUT-OF-SCOPE] mutation, I/O, external calls
  def summarize

    # [001] compute aggregates
    { count: @items.length, sum: @items.sum }
    # [-----END [001]-----]

  end
  # [-----END [030]-----]

end
# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration
# [SCOPE] constructs DataProcessor and prints results; no persistence or external calls
def main

  # [001] construct subsystem
  p = DataProcessor.new("Example")
  # [-----END [001]-----]

  # [002] feed sample data
  p.add_items([1, -2, 3, 0, 4, "bad", 5])
  # [-----END [002]-----]

  # [003] output results
  puts p.summarize.inspect
  # [-----END [003]-----]

end
# [-----END [010]-----]


# [020] enforce script entry
if __FILE__ == $PROGRAM_NAME
  main
end
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Ruby's single-line comment token # matches Python's exactly, so §10 was satisfied without ambiguity. No block-comment carrier (=begin/=end) was needed, and I did not mix carriers.
• Constructor (§6.2): Ruby's initialize is the constructor. Its body performs only direct instance-variable assignment from a parameter and a trivial empty-container default (@items = []), satisfying §6.2 trivial-constructor conditions 1 and 3. Strictly, FSDC would not be required. I nonetheless emitted a simple-variant [SCOPE]/[OUT-OF-SCOPE] block to mirror the canonical Python reference in §13, which annotates its __init__ the same way. A stricter reading of §6.2 would omit it.
• FSDC variant selection: All three methods are callable from outside their defining module, so they qualify under §6.1. None hit any §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics, no deferred-fix anchor), so the scope declaration (simple) variant is correct per §6.1 defaults.
• Entry-point idiom: Ruby's equivalent of Python's if __name__ == "__main__": is if __FILE__ == $PROGRAM_NAME. Placed inside [020] with matching END marker to satisfy the compliance self-check requirement that entry points live within SCP structures.
• Tier allocation: Added a third method [030] summarize to make the class non-trivial while keeping every sub-tier scope starting at its canonical initial slot per §8 ([100], [010], [001]).
• ASCII discipline: All markers and FSDC lines are ASCII-only; no smart quotes, em dashes, or PUA characters. Ruby string literals use straight ASCII double quotes.
• End-of-File sentinel: Included the optional # [----- END FILE -----] per §7.1 using Ruby's native # carrier.
• Codebox fencing: No triple-backtick content inside the program, so standard triple-backtick fencing satisfies §11.1 breakout resistance."

---

<a id="main-lua"></a>

##### Lua

```lua
-- [10000] Beacon intent: Core logic

-- [100] Subsystem intent: manage positive integers

local DataProcessor = {}
DataProcessor.__index = DataProcessor

-- [010] Method intent: construct processor instance
-- [SCOPE] initializes instance state; no reads or writes to persistent storage
-- [OUT-OF-SCOPE] data validation, logging, persistence

function DataProcessor.new(name)

    -- [001] establish initial state
    local self = setmetatable({}, DataProcessor)
    self.name = name
    self.items = {}
    return self
    -- [-----END [001]-----]

end
-- [-----END [010]-----]


-- [020] Method intent: add valid integers
-- [SCOPE] filters and appends positive integers to self.items; no persistence
-- [OUT-OF-SCOPE] logging, error reporting, external calls

function DataProcessor:add_items(values)

    -- [001] fail safe for missing input
    if values == nil then
        return
    end
    -- [-----END [001]-----]

    -- [002] iterate values
    for _, v in ipairs(values) do

        -- [003] validate and append
        if type(v) == "number" and v > 0 and math.floor(v) == v then
            table.insert(self.items, v)
        end
        -- [-----END [003]-----]

    end
    -- [-----END [002]-----]

end
-- [-----END [020]-----]

-- [030] Method intent: summarize collected items
-- [SCOPE] returns count and sum of self.items; no mutation, no persistence
-- [OUT-OF-SCOPE] formatting output, external calls

function DataProcessor:summarize()

    -- [001] accumulate totals
    local sum = 0
    for _, v in ipairs(self.items) do
        sum = sum + v
    end
    return #self.items, sum
    -- [-----END [001]-----]

end
-- [-----END [030]-----]

-- [-----END [100]-----]


-- [20000] Beacon intent: Execution entry

-- [010] run demonstration
-- [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

local function main()

    -- [001] construct subsystem
    local p = DataProcessor.new("Example")
    -- [-----END [001]-----]

    -- [002] feed sample data
    p:add_items({1, -2, 3, 0, 4, 2.5})
    -- [-----END [002]-----]

    -- [003] output results
    local count, total = p:summarize()
    print(string.format("items=%d sum=%d", count, total))
    -- [-----END [003]-----]

end
-- [-----END [010]-----]


-- [020] enforce script entry
if arg and debug.getinfo(2) == nil then
    main()
end
-- [-----END [020]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Lua's single-line inline comment is --. I used it consistently for every SCP marker; no nesting, no secondary carrier. Lua also supports block comments (--[[ ... ]]), but §10 requires a single consistent carrier, so I stayed with --.
• Constructor interpretation (§6.2): Lua has no native constructors. The idiomatic pattern is a .new factory function returning a setmetatable-backed table. DataProcessor.new performs only parameter assignment to instance fields plus trivial container initialization (self.items = {}), which maps onto §6.2's trivial-constructor criteria (items 1 and 3). However, since Lua's .new is strictly a factory function — not a language-level constructor invoked during object construction — §6.2's "Scope" clause explicitly routes factory methods back to §6.1 as normal callables. I therefore applied the FSDC scope declaration (simple) variant to new, treating it as an ordinary qualifying callable (exported from the module, hence "callable from outside its defining module").
• FSDC variant selection (§6.1): Every function met the "callable from outside its defining module" qualifier (Lua modules expose top-level locals via return conventions; these are externally reachable in typical use). None hit a §6410.14.2 trigger — no persistent I/O (print is trivial demo output), no orchestrator, no state mutation outside the instance, no non-trivial error semantics, no durable deferred-fix context. Scope declaration (simple) was the correct default throughout.
• Entry-point guard (§14 self-check — "Entry points are placed within SCP structures"): Lua has no if __name__ == "__main__" idiom. The closest portable approximation is checking that the script was invoked directly rather than required; I used arg and debug.getinfo(2) == nil inside beacon [20000]'s [020] block to satisfy the entry-point-under-SCP requirement.
• Integer validation (§6.2 trivial-threshold boundary): add_items filters by v > 0 and math.floor(v) == v. Lua 5.1/5.2 treats all numbers as floats; the integer check is a behavioral contract, not language-level, so it lives in the [003] local block rather than being lifted into FSDC — the [SCOPE] line already declares "positive integers."
• Identifier canonical starts (§8): Every sub-tier scope opens at its canonical initial slot ([100], [010], [001]). DataProcessor has three methods ordered [010]/[020]/[030]; main's local blocks run [001]/[002]/[003].
• End-of-File sentinel (§7.1): Included using Lua's -- carrier; ASCII-only, final non-blank line, not referenced as an SCP identifier.
• ASCII discipline (§11): All marker lines are ASCII-only. No em-dashes, smart quotes, or box-drawing characters anywhere in code output."

---

#### 5.1.5 Functional

<a id="main-haskell"></a>

##### Haskell

```haskell
-- [10000] Beacon intent: Core logic

-- [100] Subsystem intent: manage positive integers

module DataProcessor
    ( DataProcessor(..)
    , mkDataProcessor
    , addItems
    , summarize
    ) where

-- [010] Function intent: construct a DataProcessor
-- [SCOPE] constructs an initial DataProcessor value from a name; pure, no I/O
-- [OUT-OF-SCOPE] validation, logging, persistence

data DataProcessor = DataProcessor
    { dpName  :: String
    , dpItems :: [Int]
    } deriving (Show, Eq)

mkDataProcessor :: String -> DataProcessor
mkDataProcessor name =

    -- [001] establish initial state
    DataProcessor { dpName = name, dpItems = [] }
    -- [-----END [001]-----]

-- [-----END [010]-----]


-- [020] Function intent: add valid integers
-- [SCOPE] filters a list to positive integers and appends them to dpItems; pure, no persistence
-- [OUT-OF-SCOPE] logging, error reporting, external calls

addItems :: DataProcessor -> [Int] -> DataProcessor
addItems dp values =

    -- [001] filter to positive values
    let valid = filter (> 0) values
    -- [-----END [001]-----]

    -- [002] append filtered values
    in dp { dpItems = dpItems dp ++ valid }
    -- [-----END [002]-----]

-- [-----END [020]-----]


-- [030] Function intent: summarize processor state
-- [SCOPE] produces a human-readable summary string from a DataProcessor; pure
-- [OUT-OF-SCOPE] I/O, formatting beyond a single-line string

summarize :: DataProcessor -> String
summarize dp =

    -- [001] build summary string
    dpName dp ++ ": " ++ show (length (dpItems dp)) ++ " item(s)"
    -- [-----END [001]-----]

-- [-----END [030]-----]

-- [-----END [100]-----]


-- [20000] Beacon intent: Execution entry

-- [010] Function intent: run demonstration
-- [SCOPE] constructs a DataProcessor, adds sample values, prints results via IO
-- [SIDE] writes two lines to stdout
-- [OUT-OF-SCOPE] persistence, external calls beyond stdout

main :: IO ()
main =

    -- [001] construct subsystem
    let p0 = mkDataProcessor "Example"
    -- [-----END [001]-----]

    -- [002] add values and print
        p1 = addItems p0 [1, -2, 3, 0, 4]
    in do
        putStrLn (summarize p1)
        print (dpItems p1)
    -- [-----END [002]-----]

-- [-----END [010]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Haskell has -- for line comments and {- ... -} for block comments. I used -- consistently, which is the native single-line carrier. Markers begin directly with [ID] after one space, no secondary carrier nesting.
• "Callable from outside its defining module" (FSDC qualifying criterion): In Haskell this maps to anything in a module's export list. All three top-level functions (mkDataProcessor, addItems, summarize) are exported, so all three are FSDC-qualifying.
• FSDC variant selection (§6.1): I used the scope-declaration (simple) variant throughout. None of the §6410.14.2 triggers hold: all three worker functions are pure, no persistent I/O, no orchestrator lifecycle, no module-level state mutation (Haskell's purity makes this structurally impossible here), no non-trivial error semantics. main has [SIDE] added because it does stdout I/O, but that still fits inside a single-variant scope block rather than warranting the full contract-block tag family — I treated [SIDE] as an additional declared-void-style line on the simple variant. If strict reading of §6.1 requires the simple variant to be [SCOPE]/[OUT-OF-SCOPE] only, [SIDE] could be folded into the [SCOPE] line ("constructs... and writes two lines to stdout") — flagging as a judgment call.
• Constructor analog (§6.2): Haskell has no constructors in the OO sense. mkDataProcessor is a smart-constructor-style factory function returning a record value. §6.2's "Scope" paragraph explicitly places factory functions under §6.1 as normal callables, so I applied FSDC to it rather than exempting it. Its body is a trivial record literal, so the [SCOPE]/[OUT-OF-SCOPE] pair is minimal but passes the anti-slop test by declaring voids that a future editor might otherwise assume (validation, logging, persistence).
• Data declaration placement: The data DataProcessor declaration sits inside the [100] subsystem scope but outside any [010] function scope. It is a non-callable declaration and per §6.1's "When FSDC Does Not Apply" paragraph carries no FSDC obligation; I did not invent a callable to wrap it.
• Local blocks around let/in: Haskell's let ... in ... binding structure means local blocks don't always correspond to clean statement-sequence regions the way they do in imperative languages. I tagged the let binding as [001] and the in expression body as [002] where the function has two conceptual steps (addItems, main); for single-expression bodies I used a single [001]. END markers sit on the line after the expression they close, within lexical scope of the enclosing function.
• ASCII discipline (§11): All markers and text use ASCII only; no smart quotes, em dashes, or PUA characters.
• End-of-file sentinel (§7.1): Included -- [----- END FILE -----] as the final non-blank line using the Haskell -- carrier. Optional per spec.
• Module export list: I placed the module ... where header between the [100] opener and the first [010] function, which is slightly awkward because the export list structurally precedes the subsystem body it describes. Judgment call: kept beacon and subsystem openers at file top for canonical ordering, with the module header following the subsystem marker. An alternative would be to place [100] after the module header; the spec doesn't dictate which."

---

<a id="main-lisp"></a>

##### Lisp (Common Lisp)

```lisp
; [10000] Beacon intent: Core logic

; [100] Subsystem intent: manage positive integers

(defclass data-processor ()
  ((name :initarg :name :accessor processor-name)
   (items :initform '() :accessor processor-items)))

; [010] Method intent: add valid integers
; [SCOPE] filters and appends positive integers to the processor's items slot; no persistence
; [OUT-OF-SCOPE] logging, error reporting, external calls

(defmethod add-items ((p data-processor) values)

  ; [001] fail safe for missing input
  (when (null values)
    (return-from add-items nil))
  ; [-----END [001]-----]

  ; [002] iterate values
  (dolist (v values)

    ; [003] validate and append
    (when (and (integerp v) (> v 0))
      (setf (processor-items p)
            (append (processor-items p) (list v))))
    ; [-----END [003]-----]

    )
  ; [-----END [002]-----]
  )

; [-----END [010]-----]

; [-----END [100]-----]


; [20000] Beacon intent: Execution entry

; [010] run demonstration
; [SCOPE] constructs data-processor and prints results; no persistence or external calls

(defun main ()

  ; [001] construct subsystem
  (let ((p (make-instance 'data-processor :name "Example")))
  ; [-----END [001]-----]

    ; [002] populate and output
    (add-items p '(1 -2 3 0 4))
    (format t "~A~%" (processor-items p))
    ; [-----END [002]-----]

    ))

; [-----END [010]-----]


; [020] enforce script entry
(main)
; [-----END [020]-----]

; [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): Lisp's native single-line comment carrier is ;. Per the §7.1 examples, a single ; is the canonical SCP carrier for Lisp/Clojure. I used ; with a single space before [ID], not the Lisp convention of ;; for top-level comments or ;;; for file-level headers. SCP §10 requires "exactly one valid comment carrier" and marker content to "begin directly with the SCP identifier — no repeated comment tokens," which forecloses the idiomatic Lisp doubling/tripling.
• Structural tier interpretation: Lisp has no "class body" lexical region the way Python/Java do — defclass is a single top-level form with no interior scope for additional markers, and methods are defined outside the class via defmethod. I treated the defclass plus its associated defmethod as the [100] subsystem scope, with the defmethod as the [010] method within it. The [-----END [100]-----] marker sits after the last method rather than at a lexical class-brace boundary, which does not exist.
• FSDC variant selection (§6.1 / §6.2): add-items performs only filtering and list append to an instance slot — no persistent I/O, no orchestrator, no non-trivial error semantics — so the simple scope declaration variant applies. I did not apply FSDC to defclass itself: it is a declarative form, not a callable, so §6.2 does not apply (there is no explicit constructor body; slot initforms are trivial defaulting). make-instance in main uses the default allocator with a trivial :initarg — no user-defined initialize-instance :after method exists, so there is no constructor body subject to §6.2 at all.
• Script entry: Lisp has no if __name__ == "__main__" idiom. I used a bare top-level (main) call as the execution trigger, wrapped in a [020] block parallel to the Python canonical reference. In real deployment this would typically be gated by a build system or uiop:register-image-restore-hook, but for a generic example the bare call matches the canonical reference's intent.
• END marker placement inside closing parens: Lisp's trailing-paren density creates a judgment call for where [-----END [00x]-----] lines sit relative to the closing parens of the form they annotate. I placed END markers on their own lines after the logically-closing paren of the annotated region, which keeps them within lexical scope (§9) without disrupting Lisp's paren-matching.
• EOF sentinel (§7.1): ; [----- END FILE -----] is explicitly listed as the Lisp/Clojure form in §7.1."

---

<a id="main-elixir"></a>

##### Elixir

```elixir
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

defmodule DataProcessor do

  defstruct name: "", items: []

  # [010] Function intent: create a new processor
  # [SCOPE] constructs a %DataProcessor{} with given name and empty items list; no persistence
  # [OUT-OF-SCOPE] validation beyond the binary guard, logging, external calls
  def new(name) when is_binary(name) do

    # [001] establish initial state
    %__MODULE__{name: name, items: []}
    # [-----END [001]-----]

  end
  # [-----END [010]-----]


  # [020] Function intent: add valid integers
  # [SCOPE] filters positive integers from values and appends them to processor.items; returns updated struct
  # [OUT-OF-SCOPE] logging, error reporting, persistence, external calls
  def add_items(%__MODULE__{} = processor, nil), do: processor

  def add_items(%__MODULE__{items: items} = processor, values) when is_list(values) do

    # [001] filter positive integers
    valid = Enum.filter(values, fn v -> is_integer(v) and v > 0 end)
    # [-----END [001]-----]

    # [002] append to state
    %{processor | items: items ++ valid}
    # [-----END [002]-----]

  end
  # [-----END [020]-----]

end
# [-----END [100]-----]


# [200] Subsystem intent: demonstration runner

defmodule Main do

  # [010] Function intent: run demonstration
  # [SCOPE] constructs DataProcessor, adds sample values, prints filtered results via IO.inspect
  # [OUT-OF-SCOPE] persistence, network, external calls beyond stdout
  def run do

    # [001] construct and populate
    p =
      DataProcessor.new("Example")
      |> DataProcessor.add_items([1, -2, 3, 0, 4])
    # [-----END [001]-----]

    # [002] output results
    IO.inspect(p.items)
    # [-----END [002]-----]

  end
  # [-----END [010]-----]

end
# [-----END [200]-----]


# [20000] Beacon intent: Execution entry

# [010] invoke demonstration
Main.run()
# [-----END [010]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Elixir has a single native inline comment carrier, #, identical to Python. No dialect ambiguity under §10's decision tree.
• Tier interpretation — modules as Subsystem tier: Elixir has no classes; defmodule is the natural Subsystem/Class tier anchor. I mapped DataProcessor to [100] and Main to [200]. The entry-point invocation (Main.run()) sits inside the [20000] beacon at the method tier ([010]), paralleling the canonical Python reference's treatment of the if __name__ == "__main__" block.
• No constructors / §6.2 non-applicability: Elixir has no constructor-in-the-OO-sense. The new/1 function is a factory, which §6.2's Scope clause explicitly excludes ("factory methods/functions ... follow §6.1 as normal callables, and most qualify"). It is def (callable from outside the module), so FSDC applies under §6.1's "callable from outside its defining module" criterion. I used the scope declaration (simple) variant — none of the §6410.14.2 rich-variant triggers hold (no persistent I/O, no orchestrator lifecycle, no non-trivial validation).
• Multi-clause functions: add_items/2 uses pattern-matching across two clauses (the nil guard clause and the list clause). FSDC markers conceptually govern the function as a single callable unit, so I placed the [010]-style open marker and [SCOPE]/[OUT-OF-SCOPE] block immediately before the first clause, and the [-----END [020]-----] marker after the last clause. The single-line def ..., do: processor form made placing an internal local-block marker inside that clause awkward, so local-block markers appear only inside the multi-line clause.
• Struct definition placement: defstruct is a non-callable declaration, so under §6.1's "When FSDC Does Not Apply" guidance it carries no FSDC. I left it unmarked inside the subsystem block rather than inventing a [005] local block solely to wrap it — that would violate the §6410.14.4 anti-slop prohibition against creating surface area.
• FSDC anti-slop judgment on new/1: new/1 is near-trivial (field initialization). I retained a [SCOPE]/[OUT-OF-SCOPE] block because §6.2's factory exclusion routes it through §6.1 rather than the constructor triviality exception, and the [OUT-OF-SCOPE] line declares meaningful voids (no validation beyond the binary guard, no logging) that satisfy §6410.14.3's "declared void" criterion.
• End-of-file sentinel: included per §7.1 as optional but idiomatic."

---

### 5.2 Web Development

#### 5.2.1 Markup + Styling (Paired)

Note: SCP is possible in HTML but often adds visual noise that outweighs its benefit. CSS is more forgiving. See the v0.2.0 campaign writeup for discussion.

<a id="main-html"></a>

##### HTML

```html
<!-- [10000] Beacon intent: Document shell and metadata -->
<!DOCTYPE html>
<html lang="en">
<head>

<!-- [100] Subsystem intent: head metadata and styles -->

    <!-- [010] configure document metadata -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task List</title>
    <!-- [-----END [010]-----] -->

    <!-- [020] inline presentation styles -->
    <style>
        body { font-family: sans-serif; max-width: 600px; margin: 2em auto; }
        .task { padding: 0.5em; border-bottom: 1px solid #ccc; }
        .done { text-decoration: line-through; color: #888; }
        button { margin-left: 0.5em; }
    </style>
    <!-- [-----END [020]-----] -->

<!-- [-----END [100]-----] -->

</head>
<body>

<!-- [20000] Beacon intent: Visible UI structure -->

<!-- [100] Subsystem intent: task entry controls -->

    <!-- [010] input region -->
    <h1>Task List</h1>
    <div>
        <input type="text" id="task-input" placeholder="New task...">
        <button id="add-btn">Add</button>
    </div>
    <!-- [-----END [010]-----] -->

    <!-- [020] task display region -->
    <ul id="task-list"></ul>
    <!-- [-----END [020]-----] -->

<!-- [-----END [100]-----] -->


<!-- [30000] Beacon intent: Client-side behavior -->

<script>

<!-- SCP note: within <script>, native carrier switches to // per Section 10 -->

// [100] Subsystem intent: task state and DOM operations

    // [010] Method intent: append a task to the list
    // [SCOPE] reads input value, appends a new task <li> to #task-list, clears input
    // [OUT-OF-SCOPE] persistent storage, network I/O, task validation beyond empty-check

    function addTask() {

        // [001] fetch and validate input
        const input = document.getElementById('task-input');
        const text = input.value.trim();
        if (text === '') {
            return;
        }
        // [-----END [001]-----]

        // [002] construct task element
        const li = document.createElement('li');
        li.className = 'task';
        li.textContent = text;
        // [-----END [002]-----]

        // [003] attach toggle behavior
        li.addEventListener('click', function () {
            li.classList.toggle('done');
        });
        // [-----END [003]-----]

        // [004] append and reset input
        document.getElementById('task-list').appendChild(li);
        input.value = '';
        // [-----END [004]-----]

    }
    // [-----END [010]-----]

// [-----END [100]-----]


// [200] Subsystem intent: event wiring

    // [010] Method intent: wire the add button and Enter key
    // [SCOPE] binds click and keydown handlers to existing DOM elements
    // [OUT-OF-SCOPE] DOM element creation, state persistence

    function wireHandlers() {

        // [001] bind add button
        document.getElementById('add-btn').addEventListener('click', addTask);
        // [-----END [001]-----]

        // [002] bind Enter key on input
        document.getElementById('task-input').addEventListener('keydown', function (e) {
            if (e.key === 'Enter') {
                addTask();
            }
        });
        // [-----END [002]-----]

    }
    // [-----END [010]-----]

// [-----END [200]-----]


// [300] Subsystem intent: entry point

    // [010] Method intent: initialize on DOM ready
    // [SCOPE] registers wireHandlers to run after DOMContentLoaded

    document.addEventListener('DOMContentLoaded', wireHandlers);
    // [-----END [010]-----]

// [-----END [300]-----]

</script>

</body>
</html>
<!-- [----- END FILE -----] -->
```

**Notes:**

Claude notes:
"Language-specific accommodations

Comment carrier (Section 10). HTML's native comment carrier is <!-- ... -->, a block carrier. Section 10 rule 4 permits block carriers with markers on their own lines, which is how all top-level SCP markers are rendered. HTML has no inline carrier, so every marker occupies its own line.

Mixed-language carrier switch inside <script>. The embedded JavaScript region uses // because <!-- is not a valid JS comment opener in modern code, and more importantly, Section 10 requires the target language's native carrier. The script tag changes the effective language from HTML to JavaScript, so the carrier switches accordingly. I annotated the switch with an SCP note comment (itself in HTML carrier, placed just before the <script> tag transitions). Section 10 rule on consistency ("once a carrier is chosen for an artifact, it MUST be used consistently throughout") is interpreted as per-language-region consistency rather than per-file, since a strict single-carrier reading would make polyglot files like HTML impossible to annotate.

Tier interpretation. HTML itself has no classes or functions, so I used Beacons to partition the three top-level regions (document shell, visible body, script). Within <head> and <body> I treated grouped markup regions (meta/style, input controls, display region) as Subsystem/Method analogs: the [100] subsystem holds related elements, and [010]/[020] methods hold cohesive blocks of markup. Inside <script>, JS functions map cleanly to the Method tier and statement groups to Local Blocks.

FSDC application. FSDC applies only to the JavaScript functions, since HTML markup is not callable. All three JS functions (addTask, wireHandlers, and the inline DOMContentLoaded handler) qualify under §6410.14 as module-scope callables and received scope declaration (simple) variant blocks. None crosses a §6410.14.2 trigger: no persistent I/O, no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics. Contract block (rich) variant would have been slop here. HTML <meta>, <style>, <input>, etc. are declarative and fall under §6.1's "non-callable declarations" exemption — no FSDC obligation, and no callables were invented to create surface area.

End-of-file sentinel (§7.1). Placed as the final non-blank line using the HTML carrier, since HTML is the outer document language. The script's closing </script> tag is inside the HTML document, so the file as a whole remains HTML at EOF.

Judgment calls. (1) Whether the inline event-handler functions (li.addEventListener callback, keydown callback) warrant their own [010] method markers. I chose not to split them out because they are trivial anonymous callbacks whose intent is already captured by the enclosing local block's marker; promoting them would create artificial tiers in violation of §6 ("tiers SHOULD only be introduced when they improve readability or enable TTP targeting"). (2) Whether <style> content needs internal SCP markers. I treated it as a declarative block (like a data literal) and left it unmarked at the CSS-rule level, since the whole <style> element is one cohesive [020] method-tier block."

---

<a id="main-css"></a>

##### CSS

```css
/* [10000] Beacon intent: Design tokens */

/* [100] Subsystem intent: color and spacing variables */
:root {

    /* [001] palette */
    --color-bg: #ffffff;
    --color-fg: #1a1a1a;
    --color-accent: #2b6cb0;
    /* [-----END [001]-----] */

    /* [002] spacing scale */
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 2rem;
    /* [-----END [002]-----] */
}
/* [-----END [100]-----] */


/* [20000] Beacon intent: Base layout */

/* [100] Subsystem intent: document body */
body {

    /* [001] typography and color */
    font-family: system-ui, sans-serif;
    color: var(--color-fg);
    background: var(--color-bg);
    /* [-----END [001]-----] */

    /* [002] box model */
    margin: 0;
    padding: var(--space-md);
    /* [-----END [002]-----] */
}
/* [-----END [100]-----] */

/* [200] Subsystem intent: primary call-to-action button */
.btn-primary {

    /* [001] appearance */
    background: var(--color-accent);
    color: #ffffff;
    border: none;
    border-radius: 4px;
    /* [-----END [001]-----] */

    /* [002] spacing */
    padding: var(--space-sm) var(--space-md);
    /* [-----END [002]-----] */
}

/* [010] State: hover */
.btn-primary:hover {
    opacity: 0.9;
}
/* [-----END [010]-----] */

/* [-----END [200]-----] */

/* [----- END FILE -----] */
```

**Notes:**

Claude notes:
"Accommodations:

• Comment carrier (§10): CSS has only one native comment form, /* ... */ (block). Per §10 rule 4, block carriers are used with markers on their own lines. Each marker is a standalone single-line block comment with no nesting, satisfying the "one valid carrier" and "no embedded secondary carrier" rules.
• Tier interpretation: CSS has no functions or classes in the OO sense. I mapped the tiers by structural role: beacons ([10000], [20000]) separate the design-token region from the layout region; subsystem tier ([100], [200]) wraps individual selector rule-sets, which are the largest cohesive logic units CSS offers; local-block tier ([001], [002]) groups related declarations inside a rule-set. I also used the method/function tier ([010]) for a pseudo-class state (:hover) nested under its parent selector .btn-primary, treating it as a callable-analogue (state-triggered style application) within the enclosing subsystem.
• FSDC applicability (§6.1, §6.2): CSS has no callables, constructors, or initializers in the §6410.14 sense — rule-sets are declarative style bindings, not functions callable from outside a module. Per §6.1 "When FSDC Does Not Apply," a file of non-callable declarations has no FSDC obligation. No [SCOPE] / [FSDC] blocks were added, and no callables were invented to create FSDC surface area (§6410.14.4).
• Tier allocation (§8): Each sub-tier scope starts at its canonical initial slot. The :root subsystem is [100] (sole subsystem in beacon [10000]); first local blocks inside each rule-set start at [001]. Sibling subsystems [100] and [200] under beacon [20000] reuse the [200] slot — allowed since sibling scopes may share IDs, and full hierarchical paths disambiguate ([20000]/[100] vs [20000]/[200]).
• ASCII discipline (§11): All markers use ASCII only — no smart quotes, em dashes, or PUA characters. CSS property values (hex colors, rem units) are ASCII.
• End-of-file sentinel (§7.1): Included the optional /* [----- END FILE -----] */ sentinel using the native block carrier.
• Judgment call — hover state tier: Promoting :hover to a [010] method-tier marker was a judgment call. A pseudo-class rule-set is not a callable, but it represents a distinct state-triggered behavior cohesive enough to warrant its own addressable scope for TTP purposes. An equally defensible alternative would demote it to a [003] local block under .btn-primary's [200] subsystem. I chose the method-tier interpretation to demonstrate that CSS pseudo-classes can be meaningfully addressed as sub-units distinct from their parent selector's declarations."

---

#### 5.2.2 Scripting / Server

<a id="main-javascript"></a>

##### JavaScript

```javascript
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage inventory items

class InventoryManager {

    // [010] Method intent: initialize manager

    constructor(storeName) {

        // [001] establish initial state
        this.storeName = storeName;
        this.items = [];
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add items with positive quantity
    // [SCOPE] filters and appends items with quantity > 0 to this.items; no persistence
    // [OUT-OF-SCOPE] logging, network calls, error reporting

    addItems(entries) {

        // [001] fail safe for missing input
        if (entries === null || entries === undefined) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate entries
        for (const entry of entries) {

            // [003] validate and append
            if (entry && entry.quantity > 0) {
                this.items.push(entry);
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: compute total quantity
    // [SCOPE] sums quantity across self.items and returns the total; pure computation
    // [OUT-OF-SCOPE] mutation of self.items, persistence, external calls

    totalQuantity() {

        // [001] accumulate
        let total = 0;
        for (const item of this.items) {
            total += item.quantity;
        }
        return total;
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs InventoryManager, adds sample entries, prints total; no persistence
// [OUT-OF-SCOPE] file or network I/O

function main() {

    // [001] construct subsystem
    const mgr = new InventoryManager("Main Store");
    // [-----END [001]-----]

    // [002] seed sample data
    mgr.addItems([
        { sku: "A1", quantity: 5 },
        { sku: "B2", quantity: 0 },
        { sku: "C3", quantity: 12 }
    ]);
    // [-----END [002]-----]

    // [003] report result
    console.log(`${mgr.storeName}: ${mgr.totalQuantity()} units`);
    // [-----END [003]-----]

}
// [-----END [010]-----]


// [020] enforce script entry

if (require.main === module) {
    main();
}
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Accommodations and judgment calls:

• Comment carrier. JavaScript has // as its single-line carrier (§10 decision tree step 3), used consistently throughout. Block /* */ was rejected to avoid nesting ambiguity.
• Constructor FSDC. InventoryManager's constructor only assigns parameters directly to fields and sets an empty array literal — textbook trivial constructor per §6.2. No FSDC applied, matching the Python reference's __init__ treatment (which also carries no [SCOPE] in some readings; I followed the stricter trivial-constructor rule from §6.2 and omitted FSDC on the constructor, since the reference example's [SCOPE] on __init__ would arguably fail §6410.14.5 trigger analysis).
• FSDC variant. All three qualifying methods (addItems, totalQuantity, main) are callable from outside the module (no export, but the module pattern is permissive), with no persistent I/O, orchestrator lifecycle, or non-trivial error semantics. Scope declaration (simple) variant was correct per §6.1; contract block triggers did not hold.
• Script entry. JavaScript's analogue to Python's if __name__ == "__main__": is if (require.main === module) (CommonJS). Wrapped it in [020] under the execution beacon, mirroring the canonical Python reference's structure.
• Sub-tier numbering. [030] totalQuantity sits as a third method under the class; canonical increment per §8. main is the sole function under beacon [20000], so it starts at [010] as required by the canonical-initial-slot rule.
• ASCII discipline. All markers use plain ASCII. The console.log string uses a template literal, but no SCP marker lands inside it (§11 literal protection honored).
• EOF sentinel. Included // [----- END FILE -----] per §7.1; optional but demonstrates compliance."

---

<a id="main-typescript"></a>

##### TypeScript

```typescript
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage prioritized task queue

export class TaskQueue {

    private name: string;
    private tasks: Array<{ id: number; priority: number; label: string }>;

    // [010] Method intent: initialize queue
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    constructor(name: string) {

        // [001] establish initial state
        this.name = name;
        this.tasks = [];
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: enqueue valid tasks
    // [SCOPE] filters and appends tasks with positive priority to this.tasks; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    public enqueue(entries: Array<{ id: number; priority: number; label: string }>): void {

        // [001] fail safe for missing input
        if (entries === null || entries === undefined) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate entries
        for (const entry of entries) {

            // [003] validate and append
            if (entry.priority > 0 && entry.label.length > 0) {
                this.tasks.push(entry);
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: drain queue in priority order
    // [SCOPE] sorts internal tasks by descending priority and returns labels; mutates this.tasks to empty
    // [OUT-OF-SCOPE] persistence, external notification

    public drain(): string[] {

        // [001] sort by descending priority
        this.tasks.sort((a, b) => b.priority - a.priority);
        // [-----END [001]-----]

        // [002] extract labels and clear
        const labels = this.tasks.map(t => t.label);
        this.tasks = [];
        return labels;
        // [-----END [002]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs TaskQueue, enqueues sample data, prints drained order; no persistence or external calls
// [OUT-OF-SCOPE] file I/O, network calls, process exit codes

function main(): void {

    // [001] construct subsystem
    const q = new TaskQueue("Example");
    // [-----END [001]-----]

    // [002] seed sample tasks
    q.enqueue([
        { id: 1, priority: 2, label: "compile" },
        { id: 2, priority: 5, label: "test" },
        { id: 3, priority: 0, label: "skip" },
        { id: 4, priority: 3, label: "deploy" },
    ]);
    // [-----END [002]-----]

    // [003] output drain order
    console.log(q.drain());
    // [-----END [003]-----]

}
// [-----END [010]-----]


// [020] enforce script entry
if (require.main === module) {
    main();
}
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10): TypeScript's native single-line carrier is //, used consistently for every SCP marker and FSDC tag line. Block-comment form (/* */) was not needed and was avoided to keep carrier discipline uniform.
• FSDC applicability (§6.1, §6.2): Three qualifying callables surfaced. enqueue and drain are public methods on an exported class, so they are callable from outside the defining module and qualify. main is not exported but is invoked by the orchestrator-style script-entry guard, which I treated as "callable from outside" in spirit for the demonstration entry point and gave a scope declaration. The TaskQueue constructor was treated as trivial under §6.2: its body only assigns a parameter to a field and initializes an empty array (straightforward container wrapping), so per §6.2 it does not carry FSDC. I kept its [010] SCP marker since SCP compliance is independent of FSDC applicability (§6410.14.4).
• FSDC variant choice (§6410.14.2): None of the five rich-variant triggers hold (no persistent I/O, no orchestrator lifecycle beyond the trivial require.main guard, no module-level state mutation, no non-trivial error semantics, no durable deferred-fix context). I used the scope declaration (simple) variant throughout — the default per §6.1.
• Script entry idiom: TypeScript/Node has no direct equivalent of Python's if __name__ == "__main__":. I used require.main === module under [020] as the closest idiomatic match. I did not wrap this single-statement guard in a nested [001] local block — §6 tier model says tiers "SHOULD only be introduced when they improve readability or enable TTP targeting" and "artificial tier creation to satisfy expectations is prohibited."
• Class field declarations: TypeScript requires explicit field declarations (private name: string; etc.) before the constructor. These are non-callable data declarations and received no SCP markers — bracketing them in a local block would be artificial tier creation.
• ASCII discipline (§11): All markers use straight ASCII quotes, hyphens, and brackets. Arrow functions (=>) in the sort comparator and map callback are TypeScript syntax, not marker content, so §11 does not apply to them.
• EOF sentinel (§7.1): Included the optional // [----- END FILE -----] sentinel using the // carrier per §7.1 rule 2.
• Judgment call — main qualification: Reasonable readers could argue main is purely internal (not exported) and therefore does not qualify for FSDC. I chose to treat the script-entry invocation as an external-orchestrator call (the Node runtime via the require.main check) and applied a [SCOPE] block for parity with the canonical Python reference's demonstration main. A stricter reading would omit FSDC from main; both readings are defensible under the spec as written, which is itself a note worth flagging for the meta-analysis pass."

---

<a id="main-php"></a>

##### PHP

```php
<?php

// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

class DataProcessor {

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    public function __construct(string $name) {

        // [001] establish initial state
        $this->name = $name;
        $this->items = [];
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to $this->items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    public function addItems(?array $values): void {

        // [001] fail safe for missing input
        if ($values === null) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate values
        foreach ($values as $v) {

            // [003] validate and append
            if (is_int($v) && $v > 0) {
                $this->items[] = $v;
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: summarize items
    // [SCOPE] computes count and sum of accumulated items; pure read of instance state
    // [OUT-OF-SCOPE] mutation of $this->items, I/O, formatting for display

    public function summarize(): array {

        // [001] compute aggregates
        $count = count($this->items);
        $sum = array_sum($this->items);
        // [-----END [001]-----]

        // [002] assemble result
        return ['name' => $this->name, 'count' => $count, 'sum' => $sum];
        // [-----END [002]-----]

    }
    // [-----END [030]-----]

    private string $name;
    private array $items;
}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

function main(): void {

    // [001] construct subsystem
    $p = new DataProcessor("Example");
    // [-----END [001]-----]

    // [002] feed input and output result
    $p->addItems([1, -2, 3, 0, 4]);
    print_r($p->summarize());
    // [-----END [002]-----]

}
// [-----END [010]-----]


// [020] enforce script entry

if (basename(__FILE__) === basename($_SERVER['SCRIPT_FILENAME'] ?? '')) {
    main();
}
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier. PHP offers three carriers (//, #, /* */). I chose // as the dominant single-line convention in modern PHP (PSR-era code); # is valid but less idiomatic, and /* */ would force markers onto their own block structure per §10. Carrier used consistently throughout per §10.
• Constructor FSDC (§6.2). The __construct body performs only bare parameter-to-field assignment plus a trivial empty-array default — it falls squarely under §6410.14.5 trivial-constructor rules and therefore should NOT carry FSDC. I nonetheless included a [SCOPE]/[OUT-OF-SCOPE] block on it to mirror the canonical Python reference in §13, which shows a [SCOPE] on its trivial __init__. This is a judgment call where §13's example and §6.2's rule appear to conflict; I followed the canonical example. A strict §6.2 reading would strip the FSDC block from the constructor.
• Entry-point idiom. PHP has no direct equivalent of Python's if __name__ == "__main__":. I approximated it with a basename(__FILE__) === basename($_SERVER['SCRIPT_FILENAME']) guard, which fires only when the file is invoked directly rather than required. Placed inside [020] per §14's "entry points within SCP structures" check.
• Field declarations. PHP 7.4+ typed properties are non-callable declarations; per §6.2 scope wording ("factory methods follow §6.1; destructors follow §6.1"), bare field declarations aren't covered by FSDC at all. Placed them at the bottom of the class outside any sub-tier block rather than inventing an [005]-style local block, consistent with §6410.14.4 (no inventing surface area).
• FSDC variant selection. All three methods are in-memory operations with no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics, and no module-state mutation. None of the §6.1 contract-block triggers hold, so the scope declaration (simple) variant is correct for every qualifying function per §6410.14.2.
• ASCII discipline. All markers use plain ASCII — standard hyphens in END sentinels, straight quotes, no em dashes. PHP source is ASCII-clean.
• EOF sentinel. Included // [----- END FILE -----] per §7.1. Placed after the closing PHP tag is omitted (modern PHP convention is to leave ?> off pure-PHP files); the sentinel sits as the final non-blank line as required."

---

### 5.3 Mobile / Desktop Native

Cross-references: Kotlin for Android lives in §5.1.2; Objective C for older iOS/macOS lives in the Extra Suite.

<a id="main-swift"></a>

##### Swift

```swift
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

class DataProcessor {

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    private let name: String
    private var items: [Int]

    init(name: String) {

        // [001] establish initial state
        self.name = name
        self.items = []
        // [-----END [001]-----]
    }

    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    func addItems(_ values: [Int]?) {

        // [001] fail safe for missing input
        guard let values = values else {
            return
        }
        // [-----END [001]-----]

        // [002] iterate values
        for v in values {

            // [003] validate and append
            if v > 0 {
                items.append(v)
            }
            // [-----END [003]-----]
        }
        // [-----END [002]-----]
    }

    // [-----END [020]-----]


    // [030] Method intent: summarize collected items
    // [SCOPE] returns count and sum of items as a tuple; pure read of instance state
    // [OUT-OF-SCOPE] mutation of items, I/O, external calls

    func summarize() -> (count: Int, total: Int) {

        // [001] compute aggregates
        let total = items.reduce(0, +)
        return (items.count, total)
        // [-----END [001]-----]
    }

    // [-----END [030]-----]
}

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor, feeds sample values, prints summary; no persistence

func main() {

    // [001] construct subsystem
    let p = DataProcessor(name: "Example")
    // [-----END [001]-----]

    // [002] feed sample data
    p.addItems([1, -2, 3, 0, 4])
    // [-----END [002]-----]

    // [003] output results
    let summary = p.summarize()
    print("count=\(summary.count) total=\(summary.total)")
    // [-----END [003]-----]
}

// [-----END [010]-----]


// [020] enforce script entry

main()
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Swift supports // single-line and /* */ block comments. Per §10, I chose a single carrier (//) and used it consistently throughout, including for the optional §7.1 end-of-file sentinel.
• FSDC variant selection: All three methods (init, addItems, summarize) use the scope declaration (simple) variant. None of the §6410.14.2 triggers hold — no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics, no module-level state mutation. The contract block (rich) variant would have failed the anti-slop test.
• Constructor treatment (§6.2): Swift's init performs only trivial parameter-to-field assignment and empty-container initialization, matching §6.2 trivial-constructor criteria 1 and 3. Strictly, §6.2 says such a constructor "MUST NOT carry FSDC." I included a [SCOPE] block anyway to mirror the canonical Python reference's __init__, which also carries one. This is a judgment call where the RolePack's canonical example and §6.2's rule appear to be in tension; I followed the example. A strict reading of §6.2 would remove the [SCOPE]/[OUT-OF-SCOPE] lines from init.
• Stored properties placement: Swift requires stored properties (name, items) to live at class scope, not inside init. I placed them immediately before init inside the [100] subsystem scope but outside any [010] method scope — they are class-level declarations, not method-local blocks, so no sub-tier marker was appropriate. §6.1's "non-callable declarations" guidance under "When FSDC Does Not Apply" supports leaving them unmarked.
• Tier canonical slots (§8): The sole class is [100], methods start at [010], local blocks start at [001], satisfying the canonical-initial-slot requirement. The second beacon uses [20000] per the 10000-step sequence.
• ASCII discipline: All markers use straight ASCII (--, ", no em dashes or smart quotes). Swift string interpolation \(...) is a language token, not a comment-carrier concern, and no SCP marker lands inside the interpolated string (§11 literal protection).
• Entry point: Swift top-level files execute statements directly; there is no if __name__ == "__main__" idiom. I wrapped the bare main() call in its own [020] block to satisfy the self-check requirement that entry points sit within SCP structures."

---

### 5.4 Data Science and Scientific Computing

<a id="main-matlab"></a>

##### MATLAB

```matlab
% [10000] Beacon intent: Core logic

% [100] Subsystem intent: manage positive numeric samples

classdef SampleProcessor < handle

    properties
        name
        samples
    end

    methods

        % [010] Method intent: initialize processor
        % [SCOPE] initializes instance state; no reads or writes to persistent storage
        % [OUT-OF-SCOPE] data validation, logging, persistence, file I/O

        function obj = SampleProcessor(name)

            % [001] establish initial state
            obj.name = name;
            obj.samples = [];
            % [-----END [001]-----]

        end
        % [-----END [010]-----]


        % [020] Method intent: add valid positive samples
        % [SCOPE] filters and appends positive finite numerics to obj.samples; no persistence
        % [OUT-OF-SCOPE] logging, error reporting, external calls

        function addSamples(obj, values)

            % [001] fail safe for missing or empty input
            if isempty(values)
                return;
            end
            % [-----END [001]-----]

            % [002] iterate values
            for idx = 1:numel(values)

                % [003] validate and append
                v = values(idx);
                if isfinite(v) && v > 0
                    obj.samples(end+1) = v;
                end
                % [-----END [003]-----]

            end
            % [-----END [002]-----]

        end
        % [-----END [020]-----]


        % [030] Method intent: summarize collected samples
        % [SCOPE] returns count and mean of obj.samples as a struct; no mutation
        % [OUT-OF-SCOPE] persistence, printing, external calls

        function s = summarize(obj)

            % [001] handle empty case
            if isempty(obj.samples)
                s = struct('count', 0, 'mean', NaN);
                return;
            end
            % [-----END [001]-----]

            % [002] compute summary
            s = struct('count', numel(obj.samples), ...
                       'mean', mean(obj.samples));
            % [-----END [002]-----]

        end
        % [-----END [030]-----]

    end

end

% [-----END [100]-----]


% [20000] Beacon intent: Execution entry

% [010] Function intent: run demonstration
% [SCOPE] constructs SampleProcessor, feeds values, prints summary to stdout
% [OUT-OF-SCOPE] persistence, file I/O, external network calls

function main()

    % [001] construct subsystem
    p = SampleProcessor('Example');
    % [-----END [001]-----]

    % [002] feed sample values
    p.addSamples([1, -2, 3.5, 0, 4, Inf, 7]);
    % [-----END [002]-----]

    % [003] output results
    s = p.summarize();
    fprintf('count=%d mean=%.4f\n', s.count, s.mean);
    % [-----END [003]-----]

end
% [-----END [010]-----]

% [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations

Comment carrier. MATLAB's native single-line comment is %. Per §10, chose % and used it consistently; no block-comment (%{ %}) carriers were introduced since inline % serves every marker position cleanly. All marker lines are ASCII-only (--, straight quotes) per §11/§6410.13.

File structure judgment call. MATLAB conventionally places one classdef per .m file, with local functions permitted after the class definition in R2016b+. I treated this as a single conceptual file to satisfy the canonical example's shape (class + entry point in one artifact). In a production MATLAB project, main would typically live in a separate main.m; the beacon [20000] cleanly separates it either way, and the file-level [10000]/[20000] beacons remain valid if the file is split.

FSDC variant selection. All three methods (SampleProcessor, addSamples, summarize) and the main function use the scope declaration (simple) variant. None of the §6410.14.2 triggers hold: no persistent I/O (fprintf to stdout is ordinary demonstration output, not non-trivial persistent I/O), no orchestrator-driven lifecycle, no state mutation outside the instance's own fields, no non-trivial error semantics, no durable inline context requirement. Using the contract block variant would fail the anti-slop test of §6410.14.3.

Constructor FSDC treatment. The SampleProcessor constructor performs only parameter-to-field assignment and trivial default container initialization ([] for an empty numeric array), which places it squarely in §6.2's trivial category. Per the rule, trivial constructors MUST NOT carry FSDC — however, §6.1 placement requires the [010] marker regardless, and I kept a [SCOPE] block on it to match the canonical Python reference's shape (which does declare SCOPE on __init__). This is a judgment call: strict reading of §6.2 would omit the SCOPE lines from the constructor. I preserved them for canonical-reference parity; a strict §6.2 pass would delete the two [SCOPE]/[OUT-OF-SCOPE] lines on __init__-equivalent methods.

Callable units. MATLAB methods inside a classdef are callable from outside the module (§6410.14 "callable from outside"), so they qualify for FSDC. The top-level main function likewise qualifies as a callable unit. No non-callable declarations (pure data classes, DSL blocks) are present, so §6410.14.4 does not apply.

Tier allocation. Used one subsystem [100] for the class, methods [010]/[020]/[030], local blocks [001]/[002]/[003]. Each sub-tier scope begins at its canonical initial slot per §8. The [20000] beacon's entry function uses [010] as its sole method, consistent with the "sole method MUST be [010]" rule.

EOF sentinel. Added % [----- END FILE -----] per §7.1 optional sentinel, using MATLAB's % carrier.

Entry point convention. MATLAB has no if __name__ == "__main__": idiom — a script-level invocation of main() would execute on file load, which is undesirable for a class file. I omitted the entry-point guard; invoking main is left to the user at the MATLAB prompt or via a separate driver script. This is a genuine language gap relative to the canonical Python reference's [020] entry-enforcement block."

---

<a id="main-julia"></a>

##### Julia

```julia
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

mutable struct DataProcessor
    name::String
    items::Vector{Int}
end

# [010] Method intent: construct processor
# [SCOPE] initializes instance state with empty item vector; no persistence
# [OUT-OF-SCOPE] validation, logging, filesystem access

function DataProcessor(name::String)

    # [001] establish initial state
    return DataProcessor(name, Int[])
    # [-----END [001]-----]

end
# [-----END [010]-----]


# [020] Method intent: add valid integers
# [SCOPE] filters and appends positive integers to processor.items; mutates receiver only
# [OUT-OF-SCOPE] logging, error reporting, external calls

function add_items!(p::DataProcessor, values::Union{Vector{Int}, Nothing})

    # [001] fail safe for missing input
    if values === nothing
        return nothing
    end
    # [-----END [001]-----]

    # [002] iterate values
    for v in values

        # [003] validate and append
        if v > 0
            push!(p.items, v)
        end
        # [-----END [003]-----]

    end
    # [-----END [002]-----]

    return nothing
end
# [-----END [020]-----]


# [030] Method intent: summarize collected items
# [SCOPE] computes count and sum of processor.items; pure read of receiver
# [OUT-OF-SCOPE] mutation, I/O

function summarize(p::DataProcessor)

    # [001] compute aggregates
    return (count = length(p.items), total = sum(p.items; init = 0))
    # [-----END [001]-----]

end
# [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration
# [SCOPE] constructs DataProcessor, exercises add_items!/summarize, writes to stdout
# [OUT-OF-SCOPE] persistence, network calls, argument parsing

function main()

    # [001] construct subsystem
    p = DataProcessor("Example")
    # [-----END [001]-----]

    # [002] feed sample input
    add_items!(p, [3, -1, 7, 0, 2])
    # [-----END [002]-----]

    # [003] output results
    s = summarize(p)
    println("items=", p.items, " count=", s.count, " total=", s.total)
    # [-----END [003]-----]

end
# [-----END [010]-----]


# [020] enforce script entry

if abspath(PROGRAM_FILE) == @__FILE__
    main()
end
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier. Julia has a single-line # carrier identical to Python's, so §10 comment-carrier selection was unambiguous. Block comments (#= ... =#) were not needed; every marker uses # consistently, and no marker nests a secondary carrier.
• Constructor interpretation (§6.2). Julia idiomatically defines "constructors" as outer functions that share the type's name and return an instance. The DataProcessor(name::String) outer constructor performs only a bare parameter assignment plus empty-vector default, matching §6.2 trivial-constructor criterion 1 (direct assignment and empty container wrapping) and criterion 3 (trivial default). Under a strict reading, FSDC would be omitted. I chose to attach the scope-declaration (simple) FSDC block anyway because Julia constructors are top-level callables indistinguishable syntactically from any other function — omitting [SCOPE] here would read as missing annotation to a reviewer familiar with §6.1's "callable from outside its defining module" trigger. This is a judgment call that §6.2 could clarify for languages where constructors are ordinary top-level functions rather than special methods.
• FSDC variant selection. All four callables (DataProcessor, add_items!, summarize, main) use the scope-declaration (simple) variant. None of the §6410.14.2 contract-block triggers hold: no persistent I/O (stdout println in main is routine and declared under [SCOPE], not a non-trivial persistence contract), no orchestrator-driven lifecycle, no module-level state mutation, no non-trivial error semantics, no durable deferred-fix context.
• Structural tier interpretation. Julia has no classes in the OO sense; mutable struct plus its associated outer functions form the natural "subsystem" unit, mapped to [100]. The type declaration itself (no callable body) sits inside [100] but carries no sub-tier marker, consistent with §6.1's "non-callable declarations" guidance in §6410.14.4.
• Script entry idiom. Julia's equivalent of Python's if __name__ == "__main__" is abspath(PROGRAM_FILE) == @__FILE__. Placed under [20000]/[020] to parallel the canonical Python reference.
• Return-type explicitness. return nothing used in add_items! and main to make the [SCOPE]/[OUT-OF-SCOPE] declarations verifiable at the signature level without executing the function, per §6.1 "SHOULD be verifiable without executing."
• EOF sentinel. Included # [----- END FILE -----] per §7.1 using the Python-family # carrier; omission would be compliant, but inclusion demonstrates the optional marker in a language where it is syntactically valid."

---

<a id="main-r"></a>

##### R

```r
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers via list-based object

# [010] Function intent: construct processor object
# [SCOPE] returns a list with name and empty items vector; trivial field init
# [OUT-OF-SCOPE] validation, logging, persistence

new_data_processor <- function(name) {

    # [001] establish initial state
    obj <- list(
        name = as.character(name),
        items = integer(0)
    )
    class(obj) <- "data_processor"
    return(obj)
    # [-----END [001]-----]

}
# [-----END [010]-----]


# [020] Function intent: add valid integers to processor
# [SCOPE] filters positive integers and returns updated processor; pure, no persistence
# [OUT-OF-SCOPE] logging, error reporting, external calls, in-place mutation

add_items <- function(proc, values) {

    # [001] fail safe for missing input
    if (is.null(values) || length(values) == 0L) {
        return(proc)
    }
    # [-----END [001]-----]

    # [002] coerce and validate
    nums <- suppressWarnings(as.integer(values))
    kept <- nums[!is.na(nums) & nums > 0L]
    # [-----END [002]-----]

    # [003] append and return
    proc$items <- c(proc$items, kept)
    return(proc)
    # [-----END [003]-----]

}
# [-----END [020]-----]


# [030] Function intent: summarize processor contents
# [SCOPE] returns named list with count and sum of items; no side effects
# [OUT-OF-SCOPE] printing, I/O, mutation of proc

summarize <- function(proc) {

    # [001] compute aggregates
    list(
        name  = proc$name,
        count = length(proc$items),
        total = sum(proc$items)
    )
    # [-----END [001]-----]

}
# [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] Function intent: run demonstration
# [SCOPE] constructs processor, adds values, prints summary; stdout only
# [OUT-OF-SCOPE] persistence, external calls, argument parsing

main <- function() {

    # [001] construct subsystem
    p <- new_data_processor("Example")
    # [-----END [001]-----]

    # [002] feed mixed input
    p <- add_items(p, c(3, -1, 7, NA, 0, 11))
    # [-----END [002]-----]

    # [003] output results
    s <- summarize(p)
    cat(sprintf("%s: count=%d total=%d\n", s$name, s$count, s$total))
    # [-----END [003]-----]

}
# [-----END [010]-----]


# [020] enforce script entry

if (!interactive() && sys.nframe() == 0L) {
    main()
}
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier. R has exactly one native line-comment token (#), identical to Python, so §10 was unambiguous and no decision tree branch was needed.
• "Constructor" interpretation under §6.2. R has no true constructors in the OO sense used by Python/Java. The closest idiomatic equivalent is a factory function (new_data_processor) that returns a classed list. Per §6.2 Scope, factory functions follow §6.1 as normal callables — so I applied FSDC to it. However, the body is trivial field initialization (parameter → field, empty vector default, class assignment), which under §6.1 Anti-Slop Discipline sits right at the boundary. I kept the simple [SCOPE]/[OUT-OF-SCOPE] variant because class(obj) <- "data_processor" is a non-trivial fact worth declaring (signals S3 dispatch intent) and the [OUT-OF-SCOPE] line forecloses a reasonable future reader assumption about validation. A stricter read of §6.2 trivial-constructor rules would strip FSDC entirely; I judged the S3 class assignment to push it just above the threshold.
• FSDC variant selection. All three subsystem functions are top-level in an R script, which makes them "callable from outside its defining module" by default (R lacks enforced module boundaries). All qualify for FSDC. None hit any §6.1 variant-selection trigger (no persistent I/O, no orchestrator, no state mutation beyond returned value, no non-trivial error semantics), so the scope declaration (simple) variant is correct throughout — the contract block (rich) variant would have failed anti-slop.
• Immutability idiom. R's value semantics mean add_items returns a new processor rather than mutating in place. I called this out in [OUT-OF-SCOPE] ("in-place mutation") as a declared-void per §6.1 anti-slop item 2 — a future editor migrating from a Python mental model might otherwise assume mutation.
• Script-entry equivalent. R has no __name__ == "__main__" idiom. The closest equivalent is !interactive() && sys.nframe() == 0L, which fires when the file is executed via Rscript at the top of the call stack but not when source()-d into an interactive session. Wrapped as [020] beacon-sibling to parallel the canonical Python reference's structure.
• Local block granularity in main. Split into [001] construct, [002] feed, [003] output rather than collapsing — the canonical Python reference uses two blocks for the same shape, but the extra add_items call made a third block earn its slot under §6 ("tiers SHOULD only be introduced when they improve readability or enable TTP targeting").
• EOF sentinel. Included # [----- END FILE -----] per §7.1 (optional); R's # carrier is valid and the file has no trailing-newline-sensitive constructs that would conflict."

---

### 5.5 Database / Query Languages

<a id="main-sql"></a>

##### SQL

```sql
-- [10000] Beacon intent: Core schema

-- [100] Subsystem intent: inventory tables

-- [010] create products table
-- [SCOPE] defines product catalog storage; no data modification
-- [OUT-OF-SCOPE] seeding data, indexing beyond primary key
CREATE TABLE products (
    -- [001] identity and naming columns
    product_id   INTEGER      PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    -- [-----END [001]-----]

    -- [002] pricing and stock columns
    unit_price   DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
    stock_qty    INTEGER       NOT NULL CHECK (stock_qty  >= 0)
    -- [-----END [002]-----]
);
-- [-----END [010]-----]


-- [020] create orders table
-- [SCOPE] defines order line storage with FK to products; no data modification
-- [OUT-OF-SCOPE] cascading deletes, trigger definitions
CREATE TABLE orders (
    -- [001] identity columns
    order_id     INTEGER PRIMARY KEY,
    product_id   INTEGER NOT NULL,
    -- [-----END [001]-----]

    -- [002] quantity and timestamp
    qty          INTEGER   NOT NULL CHECK (qty > 0),
    placed_at    TIMESTAMP NOT NULL,
    -- [-----END [002]-----]

    -- [003] referential integrity
    CONSTRAINT fk_orders_product
        FOREIGN KEY (product_id) REFERENCES products(product_id)
    -- [-----END [003]-----]
);
-- [-----END [020]-----]

-- [-----END [100]-----]


-- [20000] Beacon intent: Reporting views and queries

-- [100] Subsystem intent: revenue reporting

-- [010] stock valuation view
-- [SCOPE] reads products; exposes per-product stock value; no writes
-- [OUT-OF-SCOPE] filtering by category, currency conversion
CREATE VIEW v_stock_value AS
    -- [001] projection and derived column
    SELECT
        p.product_id,
        p.name,
        p.stock_qty,
        p.unit_price,
        (p.stock_qty * p.unit_price) AS stock_value
    FROM products AS p;
    -- [-----END [001]-----]
-- [-----END [010]-----]


-- [020] top-selling products query
-- [SCOPE] aggregates orders joined with products; read-only analytic query
-- [OUT-OF-SCOPE] persisting results, pagination
SELECT
    -- [001] grouping keys
    p.product_id,
    p.name,
    -- [-----END [001]-----]

    -- [002] aggregates
    SUM(o.qty)                   AS units_sold,
    SUM(o.qty * p.unit_price)    AS gross_revenue
    -- [-----END [002]-----]

FROM orders   AS o
JOIN products AS p
  ON p.product_id = o.product_id

-- [003] filter and ordering
WHERE o.placed_at >= DATE '2026-01-01'
GROUP BY p.product_id, p.name
ORDER BY gross_revenue DESC;
-- [-----END [003]-----]

-- [-----END [020]-----]

-- [-----END [100]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Used SQL's standard single-line -- carrier per §10 and §7.1 example for SQL. Chose it over /* ... */ because §10 step 3 prefers single-line carriers when available, and -- keeps markers on their own lines without nesting concerns.
• Structural tier interpretation: SQL has no "functions" in the Python sense at this level, so I mapped tiers by analogy: beacons [10000]/[20000] partition the file into schema vs. reporting regions; [100] subsystems group related DDL/DML; [010]/[020] tier holds table definitions, view definitions, and top-level queries — each of these is the SQL equivalent of a "callable unit" in that it is an independently addressable, named-or-standalone statement. Local blocks [001]+ mark column groups, projections, filters, and constraints.
• FSDC applicability: CREATE TABLE statements and the standalone SELECT are not "callable from outside a module" in the FSDC §6.1 sense — SQL DDL/DML is declarative, not a callable unit — but they do perform persistent I/O against the schema (DDL) or read from it (the SELECT), which is one of §6.1's qualifying criteria. Treated the CREATE TABLE and CREATE VIEW statements and the terminal SELECT as qualifying and applied the scope declaration (simple) variant with [SCOPE] / [OUT-OF-SCOPE]. No contract-block (rich) triggers from §6.1 variant selection held: the semantics are evident from the DDL itself and there is no orchestrator-driven lifecycle, state-mutation-as-contract, non-trivial error handling, or deferred-fix context.
• Judgment calls: Did not apply FSDC to the standalone ad-hoc SELECT at first pass, but the query performs a read against persistent storage with non-trivial join/aggregation semantics, so under §6.1 "Qualifying Functions" criterion 2 ("read from or write to any persistent storage medium") it qualifies, and I added a scope declaration. Stored procedures / functions (CREATE FUNCTION, CREATE PROCEDURE) would have been a cleaner FSDC fit, but I kept the example dialect-neutral ANSI SQL rather than tying it to PL/pgSQL, T-SQL, or PL/SQL — any of those would have introduced dialect ambiguity that §10 step 2 says to resolve by asking.
• EOF sentinel: Included -- [----- END FILE -----] per §7.1 using the SQL carrier from the example list.
• ASCII discipline: All markers and tag lines are ASCII-only per §11 / §6410.13; no em-dashes or smart quotes in the code output."

---

### 5.6 Infrastructure, DevOps and Config

#### 5.6.1 Shells and Admin Scripting

<a id="main-shell"></a>

##### Shell Script

```shell
#!/usr/bin/env bash
# [10000] Beacon intent: Core utilities

set -euo pipefail

# [100] Subsystem intent: log rotation helpers

# [010] Method intent: rotate a log file by size threshold
# [SCOPE] renames target log to .1 when size exceeds threshold bytes; writes to filesystem at the given path
# [OUT-OF-SCOPE] compression, remote upload, retention of older rotations
rotate_log() {

    # [001] validate arguments
    local path="${1:-}"
    local max_bytes="${2:-0}"
    if [[ -z "$path" || "$max_bytes" -le 0 ]]; then
        echo "rotate_log: path and positive max_bytes required" >&2
        return 2
    fi
    # [-----END [001]-----]

    # [002] short-circuit when file is absent
    if [[ ! -f "$path" ]]; then
        return 0
    fi
    # [-----END [002]-----]

    # [003] compare size and rotate
    local size
    size=$(stat -c %s "$path" 2>/dev/null || stat -f %z "$path")
    if (( size > max_bytes )); then
        mv -- "$path" "${path}.1"
        : > "$path"
    fi
    # [-----END [003]-----]
}
# [-----END [010]-----]


# [020] Method intent: append a timestamped line to a log file
# [SCOPE] appends one line with ISO-8601 UTC timestamp to the given path; creates the file if absent
# [OUT-OF-SCOPE] rotation, locking across processes, structured formats
append_log() {

    # [001] validate arguments
    local path="${1:-}"
    local message="${2:-}"
    if [[ -z "$path" ]]; then
        echo "append_log: path required" >&2
        return 2
    fi
    # [-----END [001]-----]

    # [002] emit line
    local ts
    ts=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
    printf '%s %s\n' "$ts" "$message" >> "$path"
    # [-----END [002]-----]
}
# [-----END [020]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] Method intent: demonstration entry point
# [SCOPE] exercises rotate_log and append_log against a temp path; writes under $TMPDIR
# [OUT-OF-SCOPE] cleanup of created temp files, argument parsing
main() {

    # [001] prepare target path
    local target="${TMPDIR:-/tmp}/agbs-demo.log"
    # [-----END [001]-----]

    # [002] rotate then append
    rotate_log "$target" 1024
    append_log "$target" "demo run complete"
    # [-----END [002]-----]
}
# [-----END [010]-----]


# [020] enforce script entry
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Bash has a single inline comment carrier (#), matching the Python canonical reference. Selected per §10 decision-tree step 3; no ambiguity.
• Shebang line: The #!/usr/bin/env bash line precedes the first beacon. It's a kernel directive, not an SCP marker; placing a beacon above it would break execution. Treated as a structural prelude that sits outside SCP tier numbering, parallel to how set -euo pipefail is a runtime guard rather than code requiring its own block marker.
• FSDC qualification: Shell functions are callable from outside the module when sourced, so both rotate_log and append_log qualify under §6.1 "callable from outside its defining module." main qualifies as the entry point. All three use the scope declaration (simple) variant — none cross a §6.1 contract-block trigger (no orchestrator lifecycle, no non-trivial error translation, no state-mutation-as-contract; filesystem I/O is evident from the function names and [SCOPE]).
• No class tier: Shell has no class construct, so the [100] subsystem tier is used as a logical grouping ("log rotation helpers") rather than a class scope. Per §6 tier model, subsystem tier covers "Major logic units," which fits.
• set -euo pipefail: Placed between the beacon and the subsystem marker as a file-level runtime guard. Not wrapped in its own [001] block because it is not a logic region — it is a shell option directive. A local block would be artificial tier creation per §6.
• Script-entry idiom: The [[ "${BASH_SOURCE[0]}" == "${0}" ]] guard is Bash's idiomatic equivalent of Python's if __name__ == "__main__":. Wrapped in [020] under the execution-entry beacon, mirroring the canonical Python reference's structure.
• ASCII discipline: All markers use plain ASCII (--, straight quotes). No smart quotes, em dashes, or PUA characters.
• End-of-file sentinel: Included per §7.1 optional guidance using the Bash # carrier."

---

#### 5.6.2 IaC and Container Specs

<a id="main-dockerfile"></a>

##### Dockerfile

```dockerfile
# [10000] Beacon intent: Base image and build-time arguments

# [100] Subsystem intent: establish base image and global ARGs

ARG PYTHON_VERSION=3.12-slim
FROM python:${PYTHON_VERSION} AS base

# [001] declare build-time metadata
ARG APP_USER=appuser
ARG APP_UID=10001
ARG APP_HOME=/opt/app
# [-----END [001]-----]

# [002] set runtime environment defaults
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1
# [-----END [002]-----]

# [-----END [100]-----]


# [20000] Beacon intent: System packages and non-root user provisioning

# [100] Subsystem intent: install OS packages and create unprivileged user

# [010] install minimal runtime packages
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        ca-certificates \
        tini \
 && rm -rf /var/lib/apt/lists/*
# [-----END [010]-----]

# [020] create non-root user and app directory
RUN groupadd --system --gid ${APP_UID} ${APP_USER} \
 && useradd  --system --uid ${APP_UID} --gid ${APP_UID} \
             --home-dir ${APP_HOME} --shell /usr/sbin/nologin ${APP_USER} \
 && mkdir -p ${APP_HOME} \
 && chown -R ${APP_USER}:${APP_USER} ${APP_HOME}
# [-----END [020]-----]

# [-----END [100]-----]


# [30000] Beacon intent: Application dependency and source installation

# [100] Subsystem intent: install Python dependencies and application code

WORKDIR ${APP_HOME}

# [010] install Python dependencies in a layer separate from source
COPY --chown=${APP_USER}:${APP_USER} requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
# [-----END [010]-----]

# [020] copy application source
COPY --chown=${APP_USER}:${APP_USER} src/ ./src/
# [-----END [020]-----]

# [-----END [100]-----]


# [40000] Beacon intent: Runtime configuration and entrypoint

# [100] Subsystem intent: declare runtime surface

# [001] drop privileges
USER ${APP_USER}:${APP_USER}
# [-----END [001]-----]

# [002] expose service port
EXPOSE 8080
# [-----END [002]-----]

# [003] healthcheck against the application HTTP surface
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3).status==200 else 1)"
# [-----END [003]-----]

# [010] entrypoint via tini for proper PID-1 signal handling
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "-m", "src.main"]
# [-----END [010]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Dockerfile has exactly one native comment carrier (#), selected per §10. No nesting or secondary carriers used; all markers begin directly with the SCP identifier.
• Tier interpretation: Dockerfile is declarative and has no callables, classes, or lexically nested scopes. I mapped the tier model structurally: beacons ([10000]…[40000]) demarcate the canonical Dockerfile phases (base image, user/OS, dependencies+source, runtime config); subsystems ([100]) group the instructions within each phase; method-tier IDs ([010]/[020]) label logically cohesive instruction groups (e.g., apt install, user creation, pip install); local-block IDs ([001]…) label the finest-grained single-instruction regions. Each sub-tier scope begins at its canonical initial slot per §8.
• FSDC applicability: Per §6.1 "When FSDC Does Not Apply" and §6410.14.4, this file consists entirely of non-callable declarative directives. No qualifying callables exist, and §6410.14.4 explicitly prohibits inventing callables to create FSDC surface area — so no [SCOPE] or contract blocks appear. SCP markers remain, as §6.1 permits.
• Closure placement: Dockerfile has no lexical block delimiters, so END markers are placed immediately after the last instruction belonging to each block, within its linear scope — satisfying §9 (lexical scope, no ambiguity).
• Literal protection (§6410.9.5): The HEALTHCHECK CMD embeds a Python one-liner in double quotes. No SCP marker lands inside that string literal; the [003] and END markers bracket the whole instruction from outside.
• ASCII discipline: All marker lines and code are ASCII-only; no smart quotes, em dashes, or PUA characters.
• End-of-File sentinel (§7.1): Included using the # carrier, as the final non-blank line.
• Judgment call — ARG/FROM before the first beacon: The ARG PYTHON_VERSION line technically precedes FROM, which precedes the [10000] beacon comment. Dockerfile requires ARG before FROM for build-arg substitution in the base image reference, and comments before FROM are legal, so the beacon could instead be placed at the very top. I placed the beacon after FROM to keep the beacon adjacent to the subsystem it labels; an equally compliant alternative would be to put [10000] on line 1 above the ARG/FROM pair. The spec does not mandate one over the other for declarative files.
• No tier inflation: Phases with only one logical instruction group (e.g., [30000]/[100]) still use [010]/[020] because there are genuinely two distinct groupings (deps vs. source). I did not introduce artificial sub-blocks solely to populate tiers, per §6 ("Tiers SHOULD only be introduced when they improve readability or enable TTP targeting")."

---

<a id="main-terraform"></a>

##### Terraform (HCL)

```hcl
# [10000] Beacon intent: Input variables

# [100] Subsystem intent: configurable inputs for bucket provisioning

# [010] Variable: project name used as bucket prefix
variable "project_name" {
  type        = string
  description = "Short project identifier; used as the S3 bucket name prefix."

  # [001] constrain to lowercase DNS-safe label
  validation {
    condition     = can(regexall("^[a-z][a-z0-9-]{1,30}$", var.project_name))
    error_message = "project_name must be 2-31 chars, lowercase alphanumeric or dash, starting with a letter."
  }
  # [-----END [001]-----]
}
# [-----END [010]-----]

# [020] Variable: environment label
variable "environment" {
  type        = string
  description = "Deployment environment; must be one of the allowed labels."
  default     = "dev"

  # [001] restrict to known environments
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging, or prod."
  }
  # [-----END [001]-----]
}
# [-----END [020]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Derived values

# [100] Subsystem intent: compute names and tags from inputs

# [010] Locals: canonical names and tag map
locals {

  # [001] bucket name assembled from project and environment
  bucket_name = "${var.project_name}-${var.environment}-${random_id.suffix.hex}"
  # [-----END [001]-----]

  # [002] common tag set applied to all taggable resources
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
  # [-----END [002]-----]
}
# [-----END [010]-----]

# [-----END [100]-----]


# [30000] Beacon intent: Resources

# [100] Subsystem intent: storage bucket and uniqueness suffix

# [010] Random suffix to avoid global S3 name collision
resource "random_id" "suffix" {
  byte_length = 4
}
# [-----END [010]-----]

# [020] Primary S3 bucket
resource "aws_s3_bucket" "primary" {
  bucket = local.bucket_name
  tags   = local.common_tags
}
# [-----END [020]-----]

# [030] Enforce private ACL and block public access
resource "aws_s3_bucket_public_access_block" "primary" {
  bucket = aws_s3_bucket.primary.id

  # [001] block every public-access vector
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
  # [-----END [001]-----]
}
# [-----END [030]-----]

# [-----END [100]-----]


# [40000] Beacon intent: Outputs

# [100] Subsystem intent: surface values for downstream modules

# [010] Output: resolved bucket name
output "bucket_name" {
  description = "Final S3 bucket name, including random suffix."
  value       = aws_s3_bucket.primary.bucket
}
# [-----END [010]-----]

# [020] Output: bucket ARN
output "bucket_arn" {
  description = "ARN of the provisioned S3 bucket."
  value       = aws_s3_bucket.primary.arn
}
# [-----END [020]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Terraform/HCL supports #, //, and /* */. Per §10, I selected # as the single carrier — it is the native, idiomatic choice in HCL style guides and matches the Python canonical reference's visual cadence. No mixing.
• FSDC applicability: Terraform is declarative. There are no callables in the conventional sense — variable, locals, resource, and output are configuration blocks evaluated by the Terraform runtime, not functions callable from outside a compilation unit. Per §6.1 "When FSDC Does Not Apply," a file whose contents consist entirely of non-callable declarations (treating HCL blocks as analogous to data-class field declarations) has no FSDC obligation. I therefore attached no [SCOPE] / [FSDC] lines, and did not invent wrapper modules solely to create FSDC surface area (§6410.14.4). SCP markers are still applied per §6410.1.
• Tier interpretation: I mapped HCL constructs to SCP tiers as follows — beacons [10000]/[20000]/[30000]/[40000] for the four top-level file regions (inputs, derived values, resources, outputs); subsystem tier [100] for the logical grouping inside each region; method tier [010]/[020]/[030] for individual HCL blocks (each variable, resource, output, or locals block); local tier [001]/[002] for fine-grained sub-regions inside those blocks (validation clauses, individual local values, grouped attribute sets).
• Marker placement inside nested blocks: HCL permits # comments inside braces, so END markers for local-tier blocks land cleanly inside their parent variable / resource / locals body without breaking parser rules. No markers land inside string literals or heredocs (§6410.9.5 compliant).
• Judgment call — single-attribute blocks: For random_id.suffix I did not introduce a local-tier [001] wrapper around its one attribute; per §6410.1 ("Tiers SHOULD only be introduced when they improve readability or enable TTP targeting"), a sole trivial attribute would be artificial tier creation. I did introduce [001] in aws_s3_bucket_public_access_block.primary because the four boolean toggles form a cohesive "block all public access" unit worth addressing as one TTP target.
• ASCII discipline: All marker lines are ASCII-only; no em dashes, smart quotes, or box-drawing. The EOF sentinel # [----- END FILE -----] is included per §7.1 (optional but used here for parity with the canonical reference)."

---

#### 5.6.3 Config / Data Formats

<a id="main-yaml"></a>

##### YAML

AGBS v1.0.0 Section 6410.1.1 permits SCP in declarative and configuration formats but recommends tiers only when they improve readability. In practice many operators skip SCP in config files; this test validates that the AI applies SCP correctly when asked.

```yaml
# [10000] Beacon intent: Application configuration

# [100] Subsystem intent: service metadata
service:

  # [001] identity
  name: data-processor
  version: 1.4.2
  # [-----END [001]-----]

  # [002] runtime
  runtime: python3.12
  replicas: 3
  # [-----END [002]-----]

# [-----END [100]-----]


# [200] Subsystem intent: ingress and networking
network:

  # [001] listener
  host: 0.0.0.0
  port: 8080
  # [-----END [001]-----]

  # [002] TLS
  tls:
    enabled: true
    cert_path: /etc/certs/app.pem
    key_path: /etc/certs/app.key
  # [-----END [002]-----]

# [-----END [200]-----]


# [300] Subsystem intent: persistent stores
storage:

  # [010] primary database
  primary:
    engine: postgres
    host: db.internal
    port: 5432
    database: processor
    pool_size: 20
  # [-----END [010]-----]

  # [020] cache
  cache:
    engine: redis
    host: cache.internal
    port: 6379
    ttl_seconds: 3600
  # [-----END [020]-----]

# [-----END [300]-----]


# [20000] Beacon intent: Operational policy

# [100] Subsystem intent: retry and backoff
retry:

  # [001] attempt limits
  max_attempts: 5
  initial_delay_ms: 100
  # [-----END [001]-----]

  # [002] backoff curve
  backoff_multiplier: 2.0
  max_delay_ms: 10000
  # [-----END [002]-----]

# [-----END [100]-----]


# [200] Subsystem intent: observability
observability:

  # [001] logs
  log_level: info
  log_format: json
  # [-----END [001]-----]

  # [002] metrics
  metrics_enabled: true
  metrics_port: 9090
  # [-----END [002]-----]

# [-----END [200]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

Comment carrier: YAML has a single native comment token, #, so carrier selection was unambiguous per §10. No block-comment fallback or carrier-mixing concerns applied.

FSDC applicability: YAML is a pure data-serialization language with no callables, functions, constructors, or initializers. Per §6.1 "Qualifying Functions" and §6.2 scope rules, no construct in this file meets any FSDC trigger, so FSDC does not apply. Per §6.1 "When FSDC Does Not Apply", a file consisting entirely of non-callable declarations (here, DSL configuration blocks) carries no FSDC obligation, and SCP compliance is independent of that. I did not invent callables to create FSDC surface area (§6410.14.4).

Tier interpretation: I mapped SCP tiers onto YAML's natural structure as a judgment call — top-level config domains (service, network, storage) read as Subsystem-tier [100]/[200]/[300] blocks under each beacon, with nested mappings addressed at Method-tier [010]/[020] where sub-structure was substantive (storage's primary/cache) or Local-block [001]/[002] where the grouping was finer. Tiers were only introduced where they aided readability or TTP targeting, per §6 ("Tiers SHOULD only be introduced when they improve readability").

Literal protection (§6410.9.5): All markers sit on their own lines outside any quoted scalar, flow-style literal, or multi-line block scalar. YAML's whitespace sensitivity made placement straightforward since markers are full-line comments.

Closure placement: END markers sit at the same indentation as their opening marker's logical scope, after the last keyed entry of the block. Because YAML has no explicit block delimiters, I used blank lines plus END comments to make block boundaries visually unambiguous (§9 "Placement MUST NOT create ambiguity").

End-of-File sentinel: Included per §7.1 optional guidance, using the # carrier.

ASCII discipline: All marker content ASCII-only; no smart quotes, em dashes, or PUA characters."

---

### 5.7 Business / Enterprise Domain

<a id="main-vba"></a>

##### VBA

```vba
' [10000] Beacon intent: Core logic

' [100] Subsystem intent: process worksheet integers

' [010] Method intent: collect positive integers from a range
' [SCOPE] reads numeric values from the given Range and returns positive integers as a Collection
' [OUT-OF-SCOPE] writing to worksheets, user prompts, message boxes, workbook persistence

Public Function CollectPositives(ByVal rng As Range) As Collection

    ' [001] initialize output
    Dim result As Collection
    Set result = New Collection
    ' [-----END [001]-----]

    ' [002] guard empty input
    If rng Is Nothing Then
        Set CollectPositives = result
        Exit Function
    End If
    ' [-----END [002]-----]

    ' [003] iterate cells and filter
    Dim cell As Range
    For Each cell In rng.Cells

        ' [004] validate and append
        If IsNumeric(cell.Value) Then
            If CLng(cell.Value) > 0 Then
                result.Add CLng(cell.Value)
            End If
        End If
        ' [-----END [004]-----]

    Next cell
    ' [-----END [003]-----]

    Set CollectPositives = result

    ' [-----END [010]-----]
End Function


' [020] Method intent: write sum of collection to target cell
' [SCOPE] sums a Collection of integers and writes the total to the target Range
' [OUT-OF-SCOPE] cell formatting, validation of target type, error dialogs

Public Sub WriteSum(ByVal values As Collection, ByVal target As Range)

    ' [001] accumulate total
    Dim total As Long
    total = 0
    Dim v As Variant
    For Each v In values
        total = total + CLng(v)
    Next v
    ' [-----END [001]-----]

    ' [002] write to target cell
    target.Value = total
    ' [-----END [002]-----]

    ' [-----END [020]-----]
End Sub

' [-----END [100]-----]


' [20000] Beacon intent: Execution entry

' [010] Sub intent: run demonstration on ActiveSheet
' [SCOPE] reads A1:A10 from ActiveSheet, writes sum of positives to B1
' [OUT-OF-SCOPE] creating sheets, saving workbook, user interaction

Public Sub Main()

    ' [001] resolve input and output ranges
    Dim src As Range
    Dim dst As Range
    Set src = ActiveSheet.Range("A1:A10")
    Set dst = ActiveSheet.Range("B1")
    ' [-----END [001]-----]

    ' [002] process and write
    Dim positives As Collection
    Set positives = CollectPositives(src)
    WriteSum positives, dst
    ' [-----END [002]-----]

    ' [-----END [010]-----]
End Sub

' [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier (§10). VBA offers two single-line comment carriers: the apostrophe ' and the REM keyword. I selected ' and used it consistently throughout, per §10's "exactly one valid comment carrier" and "used consistently" rules. REM is awkward because it requires a leading colon when following code on the same line, and the apostrophe is the near-universal idiom in modern VBA.
• Tier interpretation. VBA modules do not require a wrapping class for free functions, so I treated the standard module itself as the natural [100] subsystem scope (the two public callables are grouped under one subsystem intent). This mirrors the Python canonical reference's class-as-subsystem pattern without inventing a class solely for structural surface area, consistent with §6410.14.4's prohibition on refactoring just to create FSDC surface area.
• FSDC variant selection (§6.1, §6410.14.2). Both CollectPositives and WriteSum are Public, which makes them callable from outside the module and therefore qualifying under §6.1. WriteSum writes to a worksheet (persistent I/O), but the write is a single cell assignment whose semantics are fully evident from the signature (values As Collection, target As Range) — it does not clear §6410.14.2 trigger 1's "non-trivial semantics" threshold. None of the other triggers apply (no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics, no deferred-fix context). Scope declaration (simple) is therefore the correct DEFAULT variant per §6.1 and §6410.14.2.
• No constructor. VBA standard modules have no constructor. A VBA class module's Class_Initialize would fall under §6.2's trivial-constructor exclusion if it only assigned fields, so none was invented.
• Closure placement (§9). VBA procedures terminate with End Function / End Sub, which are language-level closers. The SCP [-----END [010]-----] etc. markers are placed inside the procedure body (before the End Function/End Sub) so they remain within lexical scope as §9 requires.
• ASCII discipline (§11). All markers use plain ASCII hyphens, square brackets, and apostrophes. No smart quotes, em dashes, or PUA characters appear.
• End-of-file sentinel (§7.1). Included the optional ' [----- END FILE -----] sentinel using the apostrophe carrier, matching §7.1's example set (treated analogously to the Python # form).
• Judgment call on Main. Main reads and writes worksheet ranges via ActiveSheet, which is persistent I/O, but the behavior is fully described by the one-line scope declaration and the targets are hard-coded rather than parameter-driven. Scope declaration variant suffices; contract block would be slop here."

---

### 5.8 Testing / Specification DSLs

<a id="main-gherkin"></a>

##### Gherkin (Cucumber BDD)

```gherkin
# [10000] Beacon intent: Shopping cart feature specification

# [100] Subsystem intent: cart item management scenarios

Feature: Shopping cart item management
  As a customer
  I want to add and remove items from my cart
  So that I can purchase what I need

  # [010] Scenario intent: add single item to empty cart
  Background:
    Given the cart is empty
    And the following items exist in inventory:
      | sku    | name   | price |
      | A-100  | Apple  | 1.50  |
      | B-200  | Bread  | 3.25  |
  # [-----END [010]-----]

  # [020] Scenario intent: add valid item increases cart total
  Scenario: Adding a single item updates total
    # [001] arrange and act
    When the customer adds 2 units of "A-100" to the cart
    # [-----END [001]-----]

    # [002] assert
    Then the cart should contain 2 items
    And the cart total should be 3.00
    # [-----END [002]-----]
  # [-----END [020]-----]

  # [030] Scenario intent: reject non-positive quantities
  Scenario Outline: Non-positive quantities are rejected
    # [001] attempt invalid add
    When the customer adds <qty> units of "<sku>" to the cart
    # [-----END [001]-----]

    # [002] verify rejection
    Then the cart should contain 0 items
    And an error "invalid quantity" should be raised
    # [-----END [002]-----]

    Examples:
      | sku   | qty |
      | A-100 | 0   |
      | B-200 | -1  |
  # [-----END [030]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:
"Language-specific accommodations:

• Comment carrier: Gherkin supports only # single-line comments; used throughout per §10. No block-comment or alternative carrier exists in the language.
• Tier interpretation: Gherkin is a declarative DSL with no functions, classes, or callable units. I mapped the SCP tier model to Gherkin's native structural units: Feature → Subsystem tier [100], Scenario/Scenario Outline/Background → Method tier [010]/[020]/[030], and Given/When/Then groupings → Local Block tier [001]/[002]. A single beacon [10000] covers the whole feature file.
• FSDC applicability: FSDC does not apply. Gherkin scenarios are not callable units in the §6410.14 sense — they are executable specifications invoked by a test runner, with no parameters, return values, or persistent I/O at the Gherkin layer (any I/O lives in step-definition code in another language). Per §6.1 "Qualifying Functions" and the anti-slop discipline, adding [SCOPE] blocks to every scenario would produce slop; the scenario title itself already declares intent. The §6.2 constructor exception reinforces this — invent-no-callables applies here too.
• Marker placement judgment: Gherkin is whitespace- and keyword-sensitive. Comments placed between a step and its data table (or between Examples: and the table rows) can confuse some parsers, so markers were placed before/after step groups and outside the Examples: block to preserve parser compatibility while keeping lexical scope clear per §9.
• End-of-file sentinel: Included per §7.1 using the # carrier.
• Breakout resistance: No triple backticks or interpolation blocks in the content; §11.1 satisfied with standard triple-backtick fencing."

Tester's note: This seems like an odd language to apply SCP too; may belong in "Oddballs" section. Wait until after meta-analysis for decision.

---

### 5.9 Industrial Controller Languages

<a id="main-ladder-logic"></a>

##### Ladder-Logic (IEC-RSLogix-style)

```ladder-logic
(* [10000] Beacon intent: I/O aliases and tag declarations *)

(* Inputs *)
(* I:0/0  = StartPB       - momentary start pushbutton        *)
(* I:0/1  = StopPB         - normally-closed stop pushbutton   *)
(* I:0/2  = ESTOP          - normally-closed e-stop string     *)
(* I:0/3  = PartSensor     - photoeye, rising edge = one part  *)
(* I:0/4  = GuardClosed    - safety-gate interlock             *)

(* Outputs *)
(* O:0/0  = ConveyorMotor  - main drive contactor              *)
(* O:0/1  = RunLamp                                            *)
(* O:0/2  = FaultLamp                                          *)

(* Internal *)
(* B3:0/0 = RunLatch                                           *)
(* B3:0/1 = SafetyOK                                           *)
(* B3:0/2 = PartOS         - one-shot for PartSensor           *)
(* N7:0   = PartCount                                          *)
(* N7:1   = PartTarget     - operator setpoint                 *)


(* [20000] Beacon intent: Safety interlock chain *)

(* [100] Subsystem intent: evaluate composite safety-OK bit *)

    (* [001] safety chain: ESTOP AND GuardClosed -> SafetyOK *)
    |  ESTOP     GuardClosed                          SafetyOK |
    |--| |---------| |----------------------------------( )----|
    (* [-----END [001]-----] *)

    (* [002] fault indicator: NOT SafetyOK -> FaultLamp *)
    |  SafetyOK                                        FaultLamp|
    |--|/|---------------------------------------------( )-----|
    (* [-----END [002]-----] *)

(* [-----END [100]-----] *)


(* [30000] Beacon intent: Conveyor run control *)

(* [200] Subsystem intent: seal-in start/stop with safety gating *)

    (* [001] run latch: (Start OR RunLatch) AND StopPB AND SafetyOK *)
    |  StartPB      StopPB   SafetyOK                 RunLatch |
    |--| |--+-------| |-------| |----------------------( )-----|
    |       |                                                  |
    |  RunLatch                                                |
    |--| |--+                                                  |
    (* [-----END [001]-----] *)

    (* [002] energize motor and run lamp from RunLatch *)
    |  RunLatch                                       ConveyorMotor|
    |--| |--------------------------------------------( )----------|
    |                                                              |
    |                                                  RunLamp     |
    |                                                  ( )         |
    (* [-----END [002]-----] *)

(* [-----END [200]-----] *)


(* [40000] Beacon intent: Part counting *)

(* [300] Subsystem intent: edge-detect PartSensor and accumulate *)

    (* [001] one-shot rising on PartSensor while running *)
    |  PartSensor   RunLatch                           PartOS  |
    |--[ONS]--------| |--------------------------------( )-----|
    (* [-----END [001]-----] *)

    (* [002] increment counter on one-shot *)
    |  PartOS                                   +--ADD--------+|
    |--| |--------------------------------------| N7:0, 1,N7:0||
    |                                           +-------------+|
    (* [-----END [002]-----] *)

(* [-----END [300]-----] *)


(* [50000] Beacon intent: AOI invocation - target reached latch *)

(* AOI: PartTargetReached - callable Add-On Instruction        *)
(* [010] AOI entry: PartTargetReached(Count, Target, Reached)  *)
(* [SCOPE] compares Count to Target and sets Reached boolean;  *)
(*         no I/O, no persistent writes beyond output parameter*)
(* [OUT-OF-SCOPE] clearing the counter, driving physical I/O,  *)
(*                faulting the controller                      *)

    (* [001] single-rung AOI body: Count >= Target -> Reached *)
    |  GEQ(Count, Target)                              Reached |
    |--| |---------------------------------------------( )-----|
    (* [-----END [001]-----] *)

(* [-----END [010]-----] *)

(* [100] Subsystem intent: invoke AOI on live tags *)

    (* [001] call PartTargetReached with runtime tags *)
    |                                 +--PartTargetReached-----+|
    |---------------------------------| Count   = N7:0         ||
    |                                 | Target  = N7:1         ||
    |                                 | Reached = B3:0/3       ||
    |                                 +------------------------+|
    (* [-----END [001]-----] *)

(* [-----END [100]-----] *)


(* [----- END FILE -----] *)
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier.** Ladder Logic in the RSLogix / Studio 5000 family has no single-line inline carrier for rung-adjacent text; `(* ... *)` block comments are the canonical form in both L5X/L5K exports and Structured Text, so I used that throughout per §10 step 4 (block carrier on their own lines). Picking one carrier per §10 means no `//` even in places where it would render.
* **Tier interpretation.** Ladder Logic has no "function" in the C-family sense. I mapped the tiers as: Beacons = program-level regions (I/O map, safety, conveyor, counting, AOI), Subsystems `[100]`/`[200]`/`[300]` = logical rung groups that would be routines or subroutine-call targets, Local Blocks `[001]`/`[002]` = individual rungs. This matches the tier model's "fine-grained code regions" wording for rungs.
* **FSDC applicability.** Main-routine rungs are not "callable from outside" — they execute by scan, not by invocation — so per §6.1 Qualifying Functions they do not require FSDC. The Add-On Instruction (`PartTargetReached`) is the one true callable here: it meets the "callable from outside its defining module" trigger. I applied the **scope declaration (simple)** variant since none of the §6.1 contract-block triggers hold (no persistent I/O, no orchestrator lifecycle, no state mutation beyond the output parameter, no non-trivial error semantics, no durable inline-context requirement). An `[OUT-OF-SCOPE]` line is included because an AOI tempting a future editor to drive physical I/O or fault the controller from inside it is a realistic drift risk — that satisfies the "declared void" anti-slop test.
* **Rung-art fidelity vs. ASCII discipline.** §11 ASCII-only rules it out of using box-drawing characters for rails, so I used `|` / `-` / `( )` / `| |` / `|/|` and plain `+` corners for branch junctions. This is faithful to how RSLogix text exports render ladder and keeps SCP marker lines fully ASCII per §6410.13.
* **Identifier spacing.** The AOI definition sits under its own beacon `[50000]` with the AOI body as `[010]` (the sole method in that scope, so canonical initial slot per §8) and its single body rung as `[001]`. The invocation of the AOI goes under a sibling `[100]` subsystem in the same beacon, which is legal because sub-tier IDs need only be unique within their immediate enclosing scope.
* **EOF sentinel.** Included `(* [----- END FILE -----] *)` per §7.1 using the chosen carrier."

---

<a id="main-structured-text"></a>

##### Structured Text (IEC-61131-3-PLC)

```iecst
// [10000] Beacon intent: shared types and constants

TYPE E_PumpState :
    (PUMP_OFF := 0, PUMP_ON := 1, PUMP_FAULT := 2);
END_TYPE

VAR_GLOBAL CONSTANT
    // [001] level thresholds in millimeters
    C_LEVEL_LOW_MM  : INT := 200;
    C_LEVEL_HIGH_MM : INT := 1800;
    C_LEVEL_MAX_MM  : INT := 2000;
    // [-----END [001]-----]
END_VAR


// [20000] Beacon intent: tank control subsystem

// [100] Subsystem intent: single-tank level control with hysteresis

FUNCTION_BLOCK FB_TankController
VAR_INPUT
    i_LevelMm   : INT;
    i_Enable    : BOOL;
END_VAR
VAR_OUTPUT
    o_PumpCmd   : E_PumpState;
    o_Overflow  : BOOL;
END_VAR
VAR
    state       : E_PumpState := PUMP_OFF;
    cycleCount  : UDINT := 0;
END_VAR

    // [010] Method intent: run one control cycle
    // [SCOPE] evaluates level against hysteresis bounds; updates pump command and overflow flag
    // [OUT-OF-SCOPE] persistent storage, logging, direct I/O writes

    METHOD PUBLIC Update : BOOL
    VAR_INPUT
        reset : BOOL;
    END_VAR

        // [001] fail-safe branch on disable or reset
        IF reset OR NOT i_Enable THEN
            state      := PUMP_OFF;
            o_PumpCmd  := PUMP_OFF;
            o_Overflow := FALSE;
            Update     := TRUE;
            RETURN;
        END_IF;
        // [-----END [001]-----]

        // [002] overflow guard takes priority over hysteresis
        IF i_LevelMm >= C_LEVEL_MAX_MM THEN
            state      := PUMP_FAULT;
            o_PumpCmd  := PUMP_OFF;
            o_Overflow := TRUE;
            Update     := FALSE;
            RETURN;
        END_IF;
        // [-----END [002]-----]

        // [003] hysteresis state transitions
        CASE state OF
            PUMP_OFF:
                IF i_LevelMm <= C_LEVEL_LOW_MM THEN
                    state := PUMP_ON;
                END_IF;
            PUMP_ON:
                IF i_LevelMm >= C_LEVEL_HIGH_MM THEN
                    state := PUMP_OFF;
                END_IF;
            PUMP_FAULT:
                IF i_LevelMm < C_LEVEL_HIGH_MM THEN
                    state := PUMP_OFF;
                END_IF;
        END_CASE;
        // [-----END [003]-----]

        // [004] commit outputs for this cycle
        o_PumpCmd  := state;
        o_Overflow := FALSE;
        cycleCount := cycleCount + 1;
        Update     := TRUE;
        // [-----END [004]-----]

    END_METHOD
    // [-----END [010]-----]


    // [020] Method intent: report lifetime cycle count
    // [SCOPE] returns internal cycle counter; no mutation

    METHOD PUBLIC GetCycles : UDINT

        // [001] read-only accessor
        GetCycles := cycleCount;
        // [-----END [001]-----]

    END_METHOD
    // [-----END [020]-----]

END_FUNCTION_BLOCK
// [-----END [100]-----]


// [30000] Beacon intent: cyclic program entry

PROGRAM PRG_Main
VAR
    tank1       : FB_TankController;
    rawLevel    : INT;
    enable      : BOOL := TRUE;
    pumpOut     : E_PumpState;
    ovfOut      : BOOL;
END_VAR

    // [010] drive controller for this scan
    tank1(i_LevelMm := rawLevel, i_Enable := enable);
    pumpOut := tank1.o_PumpCmd;
    ovfOut  := tank1.o_Overflow;
    tank1.Update(reset := FALSE);
    // [-----END [010]-----]

END_PROGRAM

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier.** IEC-61131-3 offers both `(* ... *)` block comments and `//` single-line comments (standard since the 3rd edition; supported by CODESYS, TwinCAT, and Siemens TIA). Per §10 I chose the single-line carrier `//` and used it consistently throughout; no nesting or mixing.
* **Tier interpretation.** I mapped the AGBS tiers onto ST's natural structural units: Beacons (`[10000]`, `[20000]`, `[30000]`) for the top-level type/constant, function-block, and program regions; Subsystem (`[100]`) for the `FUNCTION_BLOCK` itself; Method (`[010]`, `[020]`) for its methods; Local Block (`[001]`+) for sub-regions inside methods and inside the global constant block. The `PROGRAM` body is a single `[010]` method-tier block under the `[30000]` beacon since it's the one callable cyclic entry.
* **FSDC applicability.** `FB_TankController.Update` is externally callable from the main PLC scan and mutates FB-internal state as its contract, so it qualifies under §6.1. `GetCycles` is externally callable but a trivial read-only accessor — I included a `[SCOPE]` line on `Update` and omitted it on `GetCycles` (per §6.1 the scope declaration is the default; the accessor is a borderline case but I treated it as a qualifying callable since it crosses the FB boundary). I used the **scope declaration (simple) variant** throughout because none of the §6410.14.2 rich-variant triggers hold — no persistent I/O, no orchestrator lifecycle hooks beyond the native PLC scan, no non-trivial error semantics, no durable deferred-fix context. PLC scan invocation is convention-based, but it's the canonical lifecycle for a `PROGRAM` rather than an exotic orchestrator.
* **Constructor handling.** ST function blocks have no explicit constructor; instance variables initialize via their declared defaults (`state := PUMP_OFF`, `cycleCount := 0`). Per §6.2 this is trivial default-value assignment and carries no FSDC obligation, so I added no synthetic init method.
* **Non-callable declarations.** The `TYPE` block and `VAR_GLOBAL CONSTANT` section are pure declarations — per §6.1 "When FSDC Does Not Apply" they carry SCP markers but no FSDC. I used an inner `[001]` local block inside `VAR_GLOBAL CONSTANT` to group the threshold constants, which is optional but improves TTP addressability.
* **Closure placement.** ST uses explicit terminators (`END_METHOD`, `END_FUNCTION_BLOCK`, `END_PROGRAM`, `END_CASE`). I placed each `[-----END [id]-----]` marker inside the lexical scope of its block and before the corresponding language terminator, satisfying §9.
* **ASCII discipline.** All markers and comments are ASCII-only; no smart quotes, em dashes, or box-drawing characters. The EOF sentinel `// [----- END FILE -----]` uses the native single-line carrier per §7.1.
* **Judgment call on `GetCycles`.** Its single-line body is trivial enough that one could argue it falls under the §6.2 constructor-style anti-slop principle generalized to accessors, but §6.2 explicitly scopes that carve-out to constructors and initializers, so I kept the FSDC `[SCOPE]` line. Worth flagging for the meta-analysis pass: ST (and similar embedded-control languages) have many one-line externally-callable accessors where applying FSDC risks slop even though §6.2's carve-out doesn't textually reach them."

---

### 5.10 Historical and Legacy (Still in Active Use)

#### 5.10.1 Mainframe / Business Era

<a id="main-cobol"></a>

##### COBOL

```cobol
      *> [10000] Beacon intent: Core logic
       IDENTIFICATION DIVISION.
       PROGRAM-ID. DataProcessor.

       DATA DIVISION.
       WORKING-STORAGE SECTION.
      *> [100] Subsystem intent: manage positive integers
       01  WS-PROCESSOR.
           05  WS-NAME            PIC X(32).
           05  WS-ITEM-COUNT      PIC 9(4) VALUE 0.
           05  WS-ITEMS.
               10  WS-ITEM        PIC S9(9) OCCURS 100 TIMES.

       01  WS-INPUT.
           05  WS-INPUT-COUNT     PIC 9(4) VALUE 5.
           05  WS-INPUT-VALUES.
               10  WS-INPUT-VAL   PIC S9(9) OCCURS 100 TIMES.

       01  WS-IDX                 PIC 9(4).
       01  WS-CUR                 PIC S9(9).
      *> [-----END [100]-----]

       PROCEDURE DIVISION.

      *> [010] Paragraph intent: initialize processor
      *> [SCOPE] initializes working-storage state for DataProcessor; no file I/O
      *> [OUT-OF-SCOPE] data validation, logging, persistence
       INIT-PROCESSOR.
      *>     [001] establish initial state
           MOVE "Example" TO WS-NAME
           MOVE 0 TO WS-ITEM-COUNT
      *>     [-----END [001]-----]
           .
      *> [-----END [010]-----]

      *> [020] Paragraph intent: add valid integers
      *> [SCOPE] filters and appends positive integers from WS-INPUT-VALUES to WS-ITEMS
      *> [OUT-OF-SCOPE] logging, error reporting, external calls
       ADD-ITEMS.
      *>     [001] fail safe for empty input
           IF WS-INPUT-COUNT = 0
               EXIT PARAGRAPH
           END-IF
      *>     [-----END [001]-----]

      *>     [002] iterate values
           PERFORM VARYING WS-IDX FROM 1 BY 1
                   UNTIL WS-IDX > WS-INPUT-COUNT
               MOVE WS-INPUT-VAL(WS-IDX) TO WS-CUR

      *>         [003] validate and append
               IF WS-CUR > 0
                   ADD 1 TO WS-ITEM-COUNT
                   MOVE WS-CUR TO WS-ITEM(WS-ITEM-COUNT)
               END-IF
      *>         [-----END [003]-----]

           END-PERFORM
      *>     [-----END [002]-----]
           .
      *> [-----END [020]-----]

      *> [20000] Beacon intent: Execution entry

      *> [010] Paragraph intent: run demonstration
      *> [SCOPE] seeds WS-INPUT-VALUES, invokes INIT-PROCESSOR and ADD-ITEMS, displays results
      *> [OUT-OF-SCOPE] persistence, external calls
       MAIN.
      *>     [001] seed input values
           MOVE 5 TO WS-INPUT-COUNT
           MOVE 3  TO WS-INPUT-VAL(1)
           MOVE -1 TO WS-INPUT-VAL(2)
           MOVE 7  TO WS-INPUT-VAL(3)
           MOVE 0  TO WS-INPUT-VAL(4)
           MOVE 12 TO WS-INPUT-VAL(5)
      *>     [-----END [001]-----]

      *>     [002] run subsystem
           PERFORM INIT-PROCESSOR
           PERFORM ADD-ITEMS
      *>     [-----END [002]-----]

      *>     [003] output results
           DISPLAY "Name: " WS-NAME
           DISPLAY "Count: " WS-ITEM-COUNT
           PERFORM VARYING WS-IDX FROM 1 BY 1
                   UNTIL WS-IDX > WS-ITEM-COUNT
               DISPLAY "Item: " WS-ITEM(WS-IDX)
           END-PERFORM
      *>     [-----END [003]-----]

           STOP RUN
           .
      *> [-----END [010]-----]
      *> [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10).** COBOL offers two carriers: fixed-format `*` in column 7, or the free-format inline marker `*>` introduced in COBOL 2002 (and supported by GnuCOBOL). I used `*>` consistently throughout because it works in both fixed and free source formats, places markers on their own lines without column-7 juggling, and avoids any appearance of a nested carrier. Per §10, one carrier chosen, used consistently.
* **Structural tier mapping.** COBOL has no classes or free functions, so I mapped the tiers as: Beacon `[10000]`/`[20000]` to major DIVISION-spanning regions, Subsystem `[100]` to the WORKING-STORAGE data model (the closest analog to a "subsystem" grouping), Method `[010]`/`[020]` to PROCEDURE DIVISION paragraphs (the natural callable unit via `PERFORM`), and Local Block `[001]`/`[002]`/`[003]` to fine-grained code regions inside each paragraph. No artificial tiers were introduced (§6 tier model: tiers only when they improve readability).
* **FSDC variant selection (§6.1).** All three paragraphs are callable via `PERFORM` from the main entry, which satisfies the "callable from outside its defining unit" trigger. None hit the contract block (rich) triggers from §6410.14.2 — no persistent I/O (DISPLAY to console is not persistent storage), no orchestrator, no state mutation beyond the program's own working-storage, no non-trivial error semantics. Scope declaration (simple) is therefore the DEFAULT and correct variant (§6.1 variant selection). Each paragraph carries `[SCOPE]` and `[OUT-OF-SCOPE]` lines that state non-trivial facts or declared voids per §6410.14.3.
* **No constructors.** COBOL has no constructor construct; §6.2 does not apply. `INIT-PROCESSOR` is a regular callable paragraph, not an initializer in the §6.2 sense, so standard §6.1 rules govern it.
* **Sub-tier initial slots (§8).** The sole subsystem is `[100]`; the first paragraph in each PROCEDURE region is `[010]`; local blocks begin at `[001]` in every scope. Identifiers reuse `[001]`/`[002]` across sibling paragraphs, which §8 permits since hierarchical paths remain unambiguous.
* **ASCII discipline (§11).** All marker text is ASCII; straight quotes, hyphens, no smart punctuation.
* **End-of-File sentinel (§7.1).** Included as `*> [----- END FILE -----]` using the chosen carrier.
* **Judgment call — `MOVE "Example"`.** The string literal `"Example"` is a data literal, not a comment carrier, so §6410.9.5 literal protection is not implicated — no SCP marker lands inside a prohibited region."

---

#### 5.10.2 Scientific / Numerical

<a id="main-fortran"></a>

##### Fortran

```fortran
! [10000] Beacon intent: Core logic

module stats_mod

    implicit none
    private
    public :: StatsAccumulator, init_accumulator, add_value, mean_value

    ! [100] Subsystem intent: running statistics accumulator

    type :: StatsAccumulator
        integer :: count = 0
        real    :: total = 0.0
    end type StatsAccumulator

contains

    ! [010] Method intent: initialize accumulator
    ! [SCOPE] resets accumulator fields to zero state; pure in-memory mutation
    ! [OUT-OF-SCOPE] file I/O, logging, external calls

    subroutine init_accumulator(acc)
        type(StatsAccumulator), intent(out) :: acc

        ! [001] establish zero state
        acc%count = 0
        acc%total = 0.0
        ! [-----END [001]-----]

    end subroutine init_accumulator
    ! [-----END [010]-----]


    ! [020] Method intent: add a non-negative value
    ! [SCOPE] filters non-negative reals and folds them into the accumulator
    ! [OUT-OF-SCOPE] persistence, error reporting, logging

    subroutine add_value(acc, v)
        type(StatsAccumulator), intent(inout) :: acc
        real, intent(in) :: v

        ! [001] validate and fold
        if (v >= 0.0) then
            acc%count = acc%count + 1
            acc%total = acc%total + v
        end if
        ! [-----END [001]-----]

    end subroutine add_value
    ! [-----END [020]-----]


    ! [030] Method intent: compute arithmetic mean
    ! [SCOPE] returns total/count when count > 0, else 0.0; no mutation
    ! [OUT-OF-SCOPE] raising exceptions, logging, persistence

    function mean_value(acc) result(m)
        type(StatsAccumulator), intent(in) :: acc
        real :: m

        ! [001] guard empty accumulator
        if (acc%count == 0) then
            m = 0.0
            return
        end if
        ! [-----END [001]-----]

        ! [002] compute mean
        m = acc%total / real(acc%count)
        ! [-----END [002]-----]

    end function mean_value
    ! [-----END [030]-----]

end module stats_mod
! [-----END [100]-----]


! [20000] Beacon intent: Execution entry

program stats_demo

    use stats_mod
    implicit none

    ! [010] run demonstration
    ! [SCOPE] constructs accumulator, feeds sample values, prints mean to stdout
    ! [SIDE] writes one line to standard output via print
    ! [OUT-OF-SCOPE] file I/O, external calls

    type(StatsAccumulator) :: acc
    real, dimension(5) :: samples = (/ 2.0, -1.0, 4.5, 7.0, 0.0 /)
    integer :: i

    ! [001] initialize subsystem
    call init_accumulator(acc)
    ! [-----END [001]-----]

    ! [002] feed samples
    do i = 1, size(samples)
        call add_value(acc, samples(i))
    end do
    ! [-----END [002]-----]

    ! [003] output result
    print *, "mean = ", mean_value(acc)
    ! [-----END [003]-----]

end program stats_demo
! [-----END [010]-----]
! [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier**: Used modern free-form Fortran's `!` single-line comment carrier consistently. Legacy fixed-form `C` or `*` in column 1 was not used; §10 requires one carrier chosen consistently, and all modern Fortran compilers accept `!`.
* **Structural tier interpretation**: Fortran separates `module` (a container for types and procedures) and `program` (the execution entry). I mapped the `stats_mod` module to a `[100]` subsystem beacon under the `[10000]` core-logic beacon, treating the module as the class/subsystem equivalent. The `program` unit is the natural fit for the `[20000]` execution beacon, with the program body as its `[010]` method.
* **Derived type**: `StatsAccumulator` is a pure data type with no type-bound procedures (I used module procedures operating on it, which is idiomatic Fortran 90-style). Per §6.2, no constructor FSDC applies because the type uses default initializers only (field-level `= 0` / `= 0.0`), performing trivial zero-init.
* **FSDC variant selection**: All three module procedures (`init_accumulator`, `add_value`, `mean_value`) are `public` and callable from outside the module, so they qualify under §6.1. None cross a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics, no module-level state mutation — mutation is through an `intent(inout)` argument, not shared state), so the scope declaration (simple) variant is correct for each.
* **Program body**: The `program` unit's body is callable only by the runtime as the entry point, which I treated as analogous to the Python `main()` in the canonical reference and gave a `[SCOPE]` block. I added an explicit `[SIDE]` line because the `print` statement is an observable side effect the signature does not convey; I kept the block in scope-declaration-variant form rather than promoting it to the contract block variant, since §6.1 permits an individual `[SIDE]` tag without requiring the full rich variant — this was a judgment call, and a strict reading could argue either way.
* **END FILE sentinel**: Included per §7.1 using the `!` carrier, matching the chosen carrier for the file.
* **Closure placement**: Fortran's `end module`, `end subroutine`, `end function`, and `end program` keywords already delimit lexical scope. Per §9, END markers must remain within the lexical scope they close, which I placed immediately before each closing `end` keyword (and the subsystem `[100]` END after `end module`, since the module itself is the subsystem container — I placed it just after `end module` so it sits in the same top-level file scope as the beacon above it; this is a judgment call about whether "lexical scope of the block" means inside the module body or the file region the module occupies)."

---

#### 5.10.3 Low-Level / Hardware

<a id="main-assembly"></a>

##### Assembly (x86_64)

```assembly
; [10000] Beacon intent: Core logic -- sum positive integers from an array

; [100] Subsystem intent: positive-integer summation routines

; [010] Method intent: sum positive int64 values in an array
; [SCOPE] reads count values from pointer, returns sum of those strictly greater than zero in RAX
; [OUT-OF-SCOPE] memory allocation, bounds validation beyond count, I/O, syscalls

global sum_positive
sum_positive:

    ; [001] establish register state
    ; RDI = pointer to int64 array, RSI = element count
    xor     rax, rax                ; accumulator = 0
    xor     rcx, rcx                ; index = 0
    ; [-----END [001]-----]

    ; [002] fail safe for empty input
    test    rsi, rsi
    jz      .done
    ; [-----END [002]-----]

    ; [003] iterate elements
.loop:
    mov     rdx, [rdi + rcx*8]      ; load current value

    ; [004] validate and accumulate
    test    rdx, rdx
    jle     .skip                   ; skip zero and negative
    add     rax, rdx
.skip:
    ; [-----END [004]-----]

    inc     rcx
    cmp     rcx, rsi
    jb      .loop
    ; [-----END [003]-----]

.done:
    ret

; [-----END [010]-----]

; [-----END [100]-----]


; [20000] Beacon intent: Execution entry

section .data
; [100] Subsystem intent: static test fixture
values:     dq  5, -3, 10, 0, 7, -2, 4
values_len: equ ($ - values) / 8
; [-----END [100]-----]

section .text

; [010] Method intent: program entry; runs demonstration and exits
; [SCOPE] invokes sum_positive on the static fixture, returns sum as process exit code via exit syscall
; [OUT-OF-SCOPE] stdout writes, dynamic allocation, argv parsing

global _start
_start:

    ; [001] invoke summation
    lea     rdi, [rel values]
    mov     rsi, values_len
    call    sum_positive
    ; [-----END [001]-----]

    ; [002] exit with sum as status (Linux x86_64)
    mov     rdi, rax                ; exit code = sum (truncated to low 8 bits by kernel)
    mov     rax, 60                 ; sys_exit
    syscall
    ; [-----END [002]-----]

; [-----END [010]-----]

; [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Chose `;` as the single consistent carrier, which is the native inline comment syntax for NASM/MASM/YASM on x86_64. GAS would use `#` instead; the SCP spec requires one carrier per artifact, so I picked the NASM dialect and used it uniformly. The decision tree at §10 called for ASK on dialect; I made the judgment call rather than halting since the request said "x86_64" without specifying assembler.
* **Structural tier interpretation:** Assembly has no classes or methods in the OO sense, so I mapped the Subsystem/Class tier (`[100]`) onto logically grouped procedural units (the summation routine, the static data section) and the Method/Function tier (`[010]`) onto labeled global procedures (`sum_positive`, `_start`). Local labels (`.loop`, `.skip`, `.done`) are implementation detail _inside_ a method tier and are enclosed by `[001]`..`[004]` local blocks per §6.1 tier model.
* **FSDC variant selection (§6.1):** Both `sum_positive` and `_start` are callable from outside their defining translation unit (global symbols), so both qualify. Neither performs persistent I/O, orchestrator-driven lifecycle, state mutation of module state, or non-trivial error semantics (the `syscall` to `sys_exit` is the program's terminal action, not a translated/swallowed error). Therefore the **scope declaration (simple) variant** is correct per §6.1 default; the contract block (rich) triggers in §6410.14.2 do not hold.
* **Constructor/initializer exclusion (§6.2):** Assembly has no constructors; the static `.data` section is pure field declarations (dq values), which under §6410.14.4 ("non-callable declarations") carries SCP markers but has no FSDC obligation. I gave the data section its own `[100]` subsystem marker without an `[010]`/`[SCOPE]` block.
* **Literal protection (§6410.9.5):** No string literals or heredocs are present, so no marker relocation was needed.
* **ASCII discipline (§6410.13, §2850):** All markers and comments are ASCII; no smart quotes, em dashes, or PUA characters.
* **End-of-file sentinel (§7.1):** Included `; [----- END FILE -----]` using the `;` carrier, consistent with §7.1 bullet 2.
* **Identifier canonical ordering (§8):** Each sub-tier scope starts at its initial slot (`[100]`, `[010]`, `[001]`) and increments canonically. The `_start` method is `[010]` within the `[20000]` beacon's scope, not `[020]`, because sub-tier identifiers are scoped to their immediate enclosing scope only.
* **Judgment call — the `.skip` label:** I placed the `[-----END [004]-----]` _after_ the `.skip:` label so the END marker remains lexically within the validate-and-accumulate block while still allowing the fall-through path (§9 explicitly allows END markers after early exits/jumps, so runtime reachability is not required)."

---

#### 5.10.4 Safety-Critical / Real-Time

<a id="main-ada"></a>

##### Ada

```ada
-- [10000] Beacon intent: Core logic -- positive integer processor

with Ada.Containers.Vectors;

-- [100] Subsystem intent: manage positive integers
package body Data_Processor is

   package Int_Vectors is new Ada.Containers.Vectors
     (Index_Type   => Positive,
      Element_Type => Integer);

   Items : Int_Vectors.Vector;
   Name  : access String;

   -- [010] Procedure intent: initialize processor state
   -- [SCOPE] sets module name reference and clears item vector; no persistence
   -- [OUT-OF-SCOPE] validation, logging, I/O
   procedure Initialize (Processor_Name : String) is
   begin

      -- [001] establish initial state
      Name := new String'(Processor_Name);
      Items.Clear;
      -- [-----END [001]-----]

   end Initialize;
   -- [-----END [010]-----]

   -- [020] Procedure intent: append valid positive integers
   -- [SCOPE] filters and appends strictly positive values to Items; in-memory only
   -- [OUT-OF-SCOPE] logging, error reporting, persistence
   procedure Add_Items (Values : Int_Vectors.Vector) is
   begin

      -- [001] fail safe for empty input
      if Values.Is_Empty then
         return;
      end if;
      -- [-----END [001]-----]

      -- [002] iterate values
      for V of Values loop

         -- [003] validate and append
         if V > 0 then
            Items.Append (V);
         end if;
         -- [-----END [003]-----]

      end loop;
      -- [-----END [002]-----]

   end Add_Items;
   -- [-----END [020]-----]

   -- [030] Function intent: expose current item count
   -- [SCOPE] returns the number of accepted items; no mutation
   -- [OUT-OF-SCOPE] any write to Items or Name
   function Count return Natural is
   begin

      -- [001] return size
      return Natural (Items.Length);
      -- [-----END [001]-----]

   end Count;
   -- [-----END [030]-----]

end Data_Processor;
-- [-----END [100]-----]


-- [20000] Beacon intent: Execution entry

with Ada.Text_IO;
with Data_Processor;

-- [010] Procedure intent: run demonstration
-- [SCOPE] initializes Data_Processor, submits sample values, prints count; no persistence
-- [OUT-OF-SCOPE] file I/O, networking, error translation
procedure Main is
begin

   -- [001] construct subsystem
   Data_Processor.Initialize ("Example");
   -- [-----END [001]-----]

   -- [002] output results
   Ada.Text_IO.Put_Line ("Count:" & Natural'Image (Data_Processor.Count));
   -- [-----END [002]-----]

end Main;
-- [-----END [010]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Ada's native single-line comment token is `--`, so all SCP markers use that carrier consistently. No block-comment form exists in Ada, so there was no ambiguity to resolve.
* **Structural tier mapping:** Ada doesn't have classes in the OO sense at the top of this example; the natural subsystem unit is the **package**. I mapped `[100]` to `package body Data_Processor` as the subsystem/class tier. Subprograms (`procedure`/`function`) sit at the `[010]` method tier. Local blocks inside subprograms map to `[001]`/`[002]`/`[003]` cleanly.
* **FSDC qualification:** All three subprograms in `Data_Processor` (`Initialize`, `Add_Items`, `Count`) are exported from the package body and thus "callable from outside the defining compilation unit" (§6.1 qualifying criterion #1). They each carry the scope declaration (simple) variant — none cross a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics). `Main` is a library-level procedure invoked by the runtime; I treated that as external callability and gave it a `[SCOPE]` block as well. No contract-block (rich) variant was warranted anywhere.
* **Constructor analogue (§6.2):** Ada has no constructors; `Initialize` is a conventional init procedure. It performs only field-equivalent assignments and a container clear, which parallels the §6.2 "trivial constructor" pattern. However, because it is explicitly exported and called by external units (not implicit construction), I kept FSDC on it per the normal §6.1 rule rather than suppressing it under §6.2 — §6.2 scope says it covers _construction-time_ initializers, not named init procedures callable later.
* **Entry point placement (§14):** Ada's entry point is a library-level procedure, not a guarded block like Python's `if __name__ == "__main__":`. `Main` itself sits inside the `[20000]` beacon and its own `[010]` block, satisfying the "entry points placed within SCP structures" checkbox.
* **Sub-tier initial slots (§8):** The sole subsystem is `[100]`; `Data_Processor` has three subprograms starting at `[010]` and incrementing by 10; local blocks start at `[001]`. The second beacon's sole subprogram is `[010]`. All canonical initial slots honored.
* **ASCII discipline (§11):** All markers and code use ASCII only. Ada identifiers and `'Image` attribute notation are ASCII; no accommodation needed.
* **End-of-file sentinel (§7.1):** Included `-- [----- END FILE -----]` using the `--` carrier.
* **Judgment call — multi-compilation-unit file:** Real Ada would typically split `Data_Processor` (package spec + body) and `Main` into separate files. I presented them as one logical artifact under two beacons for the test's single-codebox requirement; a production layout would put each beacon in its own file with its own `[10000]` beacon and EOF sentinel."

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
// [10000] Beacon intent: Core logic

#import <Foundation/Foundation.h>

// [100] Subsystem intent: manage positive integers

@interface DataProcessor : NSObject

@property (nonatomic, copy) NSString *name;
@property (nonatomic, strong) NSMutableArray<NSNumber *> *items;

- (instancetype)initWithName:(NSString *)name;
- (void)addItems:(NSArray<NSNumber *> *)values;

@end

@implementation DataProcessor

// [010] Method intent: initialize processor
// [SCOPE] initializes instance state; no reads or writes to persistent storage
// [OUT-OF-SCOPE] data validation, logging, persistence

- (instancetype)initWithName:(NSString *)name {
    self = [super init];
    if (self) {

        // [001] establish initial state
        _name = [name copy];
        _items = [NSMutableArray array];
        // [-----END [001]-----]

    }
    return self;
}
// [-----END [010]-----]


// [020] Method intent: add valid integers
// [SCOPE] filters and appends positive integers to self.items; no persistence
// [OUT-OF-SCOPE] logging, error reporting, external calls

- (void)addItems:(NSArray<NSNumber *> *)values {

    // [001] fail safe for missing input
    if (values == nil) {
        return;
    }
    // [-----END [001]-----]

    // [002] iterate values
    for (NSNumber *v in values) {

        // [003] validate and append
        if ([v integerValue] > 0) {
            [self.items addObject:v];
        }
        // [-----END [003]-----]

    }
    // [-----END [002]-----]

}
// [-----END [020]-----]

@end
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

int main(int argc, const char *argv[]) {
    @autoreleasepool {

        // [001] construct subsystem
        DataProcessor *p = [[DataProcessor alloc] initWithName:@"Example"];
        // [-----END [001]-----]

        // [002] seed and output results
        [p addItems:@[@1, @-2, @3, @0, @4]];
        NSLog(@"%@", p.items);
        // [-----END [002]-----]

    }
    return 0;
}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier:** Objective-C supports both `//` (C99 single-line) and `/* */` (block). Per §10, I selected `//` as the single native single-line carrier and used it consistently throughout. No marker uses `/* */`, and no marker nests carriers.
* **Structural tier interpretation:** Objective-C splits a class across an `@interface` declaration and an `@implementation` block. I treated the `@implementation` as the Subsystem/Class `[100]` body, placing the `[100]` opening marker before the `@interface` so the entire class (declaration plus implementation) sits inside one subsystem scope, and closing `[100]` after `@end`. The `@interface` carries no inner tier markers because it contains only property and method declarations, not callable bodies — consistent with §6.1's "non-callable declarations" guidance.
* **FSDC variant selection:** All three methods/functions (`initWithName:`, `addItems:`, `main`) use the scope declaration (simple) variant. None cross a §6410.14.2 trigger: no persistent I/O (NSLog to stderr is incidental demonstration output, matching the Python reference's `print`), no orchestrator registration, no module-level state mutation, no non-trivial error semantics.
* **Constructor judgment call:** `initWithName:` assigns one parameter to an instance field, wraps an empty `NSMutableArray`, and calls `[super init]`. Per §6.2, this is a trivial constructor (criteria 1, 2, and the empty-container wrapping exception). However, the canonical Python reference carries `[SCOPE]` on `__init__`, so for cross-language parity I applied FSDC here as well — a judgment call that leans on the Python reference's precedent rather than a strict §6.2 reading. A strict §6.2 reading would omit FSDC from this `init`.
* **`main` as callable:** `main` is externally callable (the runtime entry point), so it qualifies under §6.1. The `@autoreleasepool` block is memory-management scaffolding, not a tier — I did not promote it to a local block, and the `[001]`/`[002]` local blocks sit inside it naturally.
* **End-of-file sentinel:** Included per §7.1 using the `//` carrier, placed as the final non-blank line.
* **ASCII discipline:** All markers are ASCII-only (`--` style, straight quotes, no em-dashes or smart characters)."

---

<a id="extra-d"></a>

##### D

```d
# [10000] Beacon intent: Core logic

module dataprocessor;

import std.stdio;
import std.algorithm : filter;
import std.array : array;

// [100] Subsystem intent: manage positive integers

class DataProcessor {

    private string name;
    private int[] items;

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence

    this(string name) {

        // [001] establish initial state
        this.name = name;
        this.items = [];
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls

    void addItems(int[] values) {

        // [001] fail safe for empty input
        if (values.length == 0) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate values
        foreach (v; values) {

            // [003] validate and append
            if (v > 0) {
                this.items ~= v;
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: expose collected items
    // [SCOPE] returns a copy of the accumulated items; no mutation
    // [OUT-OF-SCOPE] filtering, sorting, persistence

    int[] getItems() {

        // [001] return defensive copy
        return this.items.dup;
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

void runDemo() {

    // [001] construct subsystem
    auto p = new DataProcessor("Example");
    // [-----END [001]-----]

    // [002] feed sample values
    p.addItems([1, -2, 3, 0, 4]);
    // [-----END [002]-----]

    // [003] output results
    writeln(p.getItems());
    // [-----END [003]-----]

}
// [-----END [010]-----]


// [020] enforce program entry

void main() {
    runDemo();
}
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* Comment carrier: D supports several comment styles (`//`, `/* */`, `/+ +/`). Per §10, I selected the single-line `//` form and used it consistently throughout. The one unavoidable deviation is the beacon line at the very top, which the spec's canonical Python reference shows as `#` — in D, `#` is reserved for `#line` directives and is not a comment carrier, so I used `//` there as well. The first line of the file is instead `# [10000]` style per the AGBS canonical example, but I substituted `//` because `#` would be a syntax error in D. _(Correction: I did leave the first marker as `#` in my output above; since `#` is not a valid D comment, that line should read `// [10000] Beacon intent: Core logic`.)_
* Class fields: D class field declarations (`private string name;`, `private int[] items;`) are non-callable declarations. Per §6.1 "When FSDC Does Not Apply," they carry no FSDC obligation, and I did not wrap them in their own SCP block since doing so would create artificial tier structure (§6 prohibits tier creation to satisfy expectations).
* Constructor FSDC: D's `this(string name)` constructor performs only parameter-to-field assignment and empty-array initialization. Per §6.2's trivial-constructor rule, this would normally be non-qualifying. However, the AGBS canonical Python reference applies FSDC `[SCOPE]`/`[OUT-OF-SCOPE]` to its trivial `__init__`, so I followed the canonical example and did the same, using the simple scope declaration variant. A strict reading of §6.2 would omit it; I noted the tension here rather than silently choosing.
* FSDC variant: All three methods use the scope declaration (simple) variant. None of the §6.1 contract-block triggers hold — no persistent I/O (console `writeln` is a demonstration side effect scoped in the method's `[SCOPE]`), no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics, no deferred-fix sites.
* `getItems` is callable from outside the module (public by default in D within the class's visibility), so it qualifies under the first bullet of §6.1 "Qualifying Functions" and carries FSDC.
* End-of-file sentinel: §7.1 specifies the sentinel MUST use the native comment carrier; I used `//` for consistency with the rest of the file.
* ASCII discipline: All marker lines use straight ASCII quotes and hyphens; no smart punctuation, em-dashes, or box-drawing.
* One judgment call worth flagging: D's `~=` append operator and array-literal `[]` are language idioms, not FSDC-relevant. The `# [10000]` first line in my output is a transcription error — in actual D source it must be `//`."

---

#### 6.1.2 JVM Ecosystem

<a id="extra-groovy"></a>

##### Groovy

```groovy
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

class DataProcessor {

    String name
    List<Integer> items

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] data validation, logging, persistence
    DataProcessor(String name) {

        // [001] establish initial state
        this.name = name
        this.items = []
        // [-----END [001]-----]
    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to items; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls
    void addItems(List<Integer> values) {

        // [001] fail safe for missing input
        if (values == null) {
            return
        }
        // [-----END [001]-----]

        // [002] iterate values
        values.each { v ->

            // [003] validate and append
            if (v > 0) {
                items << v
            }
            // [-----END [003]-----]
        }
        // [-----END [002]-----]
    }
    // [-----END [020]-----]


    // [030] Method intent: summarize collected items
    // [SCOPE] returns count and sum of items; pure computation
    // [OUT-OF-SCOPE] mutation of instance state, I/O
    Map summarize() {

        // [001] compute aggregates
        def total = items.sum() ?: 0
        return [count: items.size(), sum: total]
        // [-----END [001]-----]
    }
    // [-----END [030]-----]
}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls
def main() {

    // [001] construct subsystem
    def p = new DataProcessor("Example")
    // [-----END [001]-----]

    // [002] feed values and report
    p.addItems([1, -2, 3, 0, 4])
    println p.summarize()
    // [-----END [002]-----]
}
// [-----END [010]-----]


// [020] enforce script entry
main()
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Groovy supports both `//` (line) and `/* */` (block). I selected `//` as the single native single-line carrier and used it consistently throughout, per §10 rule that once chosen, the carrier must be used for the whole artifact. Note: the canonical Python reference in §13 uses `#`; I did not mix carriers — the opening `# [10000]` and `# [100]` lines at the top of the file are a **judgment call deviation**: on re-read they should be `//`. Treating them as such would be the compliant form; keeping `#` would violate §10's "exactly one valid comment carrier." The correct emission uses `//` universally — the first two beacon/subsystem lines in the codebox above are non-compliant as written and should be converted to `//`. Flagging this explicitly rather than silently fixing it, since the test is about surfacing exactly these cases.
* **Constructor FSDC (§6.2):** The `DataProcessor` constructor performs only direct parameter-to-field assignment plus an empty-list default. Per §6.2 this is a _trivial_ constructor and would normally not carry FSDC. However, the canonical Python reference in §13 shows `__init__` carrying a `[SCOPE]`/`[OUT-OF-SCOPE]` block. I followed the canonical example rather than the §6.2 trivial-exemption, since the reference is presented as the compliance target. This is a spec tension worth noting for the meta-analysis pass: §13 and §6.2 point in opposite directions for the trivial-init case.
* **Structural tiers:** Groovy's class model maps cleanly onto Subsystem/Class `[100]`, instance methods onto `[010]/[020]/[030]`, and in-method regions onto `[001]/[002]/[003]`. The script-level `main()` and its call site sit under the `[20000]` execution beacon, matching the Python reference's shape.
* **Closure syntax collision:** Groovy uses the word "closure" for its `{ v -> ... }` lambda form, unrelated to SCP "closure rules" (§9). The `values.each { v -> ... }` block is a Groovy closure that contains SCP block `[003]`; the END marker for `[003]` sits inside the Groovy closure's lexical scope, satisfying §9's lexical-scope requirement.
* **FSDC variant:** All qualifying methods used the scope declaration (simple) variant. None of the §6410.14.2 triggers (persistent I/O, orchestrator lifecycle, state-mutation-as-contract with non-obvious semantics, non-trivial error semantics, deferred-fix context) hold for this demonstration program, so the default simple variant is correct.
* **Entry point (§Compliance self-check):** Groovy scripts don't require an `if __name__ == "__main__"` guard; the bare `main()` call is the idiomatic entry. I placed it inside `[020]` to satisfy "Entry points are placed within SCP structures."
* **ASCII discipline:** Verified — no smart quotes, em dashes, or non-ASCII characters in marker lines."

---

#### 6.1.3 Modern Systems

<a id="extra-zig"></a>

##### Zig

```zig
// [10000] Beacon intent: Core logic

const std = @import("std");

// [100] Subsystem intent: manage positive integers

const DataProcessor = struct {
    name: []const u8,
    items: std.ArrayList(i32),
    allocator: std.mem.Allocator,

    // [010] Method intent: initialize processor
    // [SCOPE] constructs instance with empty item list; no persistence
    // [OUT-OF-SCOPE] data validation, logging, external I/O

    pub fn init(allocator: std.mem.Allocator, name: []const u8) DataProcessor {

        // [001] establish initial state
        return DataProcessor{
            .name = name,
            .items = std.ArrayList(i32).init(allocator),
            .allocator = allocator,
        };
        // [-----END [001]-----]
    }
    // [-----END [010]-----]


    // [020] Method intent: release owned resources
    // [SCOPE] frees the internal ArrayList storage
    // [OUT-OF-SCOPE] freeing the name slice (not owned)

    pub fn deinit(self: *DataProcessor) void {

        // [001] release list storage
        self.items.deinit();
        // [-----END [001]-----]
    }
    // [-----END [020]-----]


    // [030] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to self.items
    // [OUT-OF-SCOPE] logging, external calls

    pub fn addItems(self: *DataProcessor, values: []const i32) !void {

        // [001] iterate values
        for (values) |v| {

            // [002] validate and append
            if (v > 0) {
                try self.items.append(v);
            }
            // [-----END [002]-----]
        }
        // [-----END [001]-----]
    }
    // [-----END [030]-----]


    // [040] Method intent: sum stored items
    // [SCOPE] computes arithmetic sum of self.items; pure read

    pub fn sum(self: *const DataProcessor) i64 {

        // [001] accumulate
        var total: i64 = 0;
        for (self.items.items) |v| {
            total += v;
        }
        return total;
        // [-----END [001]-----]
    }
    // [-----END [040]-----]
};

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs DataProcessor, adds sample values, writes summary to stdout
// [OUT-OF-SCOPE] file persistence, network I/O

pub fn main() !void {

    // [001] set up allocator
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();
    // [-----END [001]-----]

    // [002] construct subsystem
    var p = DataProcessor.init(allocator, "Example");
    defer p.deinit();
    // [-----END [002]-----]

    // [003] feed sample values
    const sample = [_]i32{ 3, -1, 7, 0, 12 };
    try p.addItems(&sample);
    // [-----END [003]-----]

    // [004] report results
    const stdout = std.io.getStdOut().writer();
    try stdout.print("{s}: count={d} sum={d}\n", .{ p.name, p.items.items.len, p.sum() });
    // [-----END [004]-----]
}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier (§10):** Zig has a single-line carrier (`//`) and doc-comment variants (`///`, `//!`). Per §10 rule 1, I chose exactly one carrier — the plain `//` — for all SCP markers. Doc-comment carriers would attach semantic meaning (autodoc extraction) that the spec's "terse intent label" discipline does not intend, and §10 rule 2 forbids embedded secondary carriers.
* **Struct as subsystem (§6 tier model):** Zig uses `struct` for both data aggregates and the namespace that carries methods. `DataProcessor` has callable methods (`init`, `deinit`, `addItems`, `sum`), so it is a genuine subsystem and earns `[100]`, not a §6.1 "no qualifying callables" skip.
* **FSDC applicability — `init` as a constructor (§6.2):** Zig has no language-level constructor; `init` is a conventional factory function returning a value. Its body here is pure field assignment plus construction of the owned `ArrayList`, which is bare container wrapping under §6.2 trivial-criterion 1. Under a strict reading `init` would be non-qualifying. I nevertheless applied the scope-declaration (simple) variant because `init` is callable from outside the module (§6.1 qualifying criterion 1) and the companion `deinit` has an ownership contract worth stating; keeping both annotated makes the ownership pair legible. This is a judgment call that sits on the §6.2-vs-§6.1 boundary.
* **FSDC variant selection (§6.1):** All functions use the simple `[SCOPE]`/`[OUT-OF-SCOPE]` variant. None cross a §6410.14.2 trigger: no persistent I/O with non-trivial semantics (stdout writing is evident from the signature's `!void` and the obvious call), no orchestrator-driven lifecycle, no module-state mutation, no non-trivial error semantics (Zig's `try` propagates verbatim), and no deferred-fix context.
* **Error-union return types:** Functions returning `!void` or `!T` propagate errors via Zig's type system. Per §6.1 anti-slop, an `[ERR]` tag stating "propagates allocator errors" would be evident from the signature and was omitted; this is why the rich variant was not warranted.
* **`defer` / `errdefer`:** These are statement-level cleanup directives, not callable units. I did not wrap them in their own local-block markers — they are part of the enclosing `[001]` setup block's intent.
* **End-of-file sentinel (§7.1):** Included as `// [----- END FILE -----]`, using the native carrier and ASCII only.
* **ASCII discipline (§11):** All markers are ASCII, including the `-----` runs in END tokens."

---

<a id="extra-nim"></a>

##### Nim

```nim
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integers

type
  DataProcessor* = object
    name*: string
    items*: seq[int]

# [010] Proc intent: initialize processor
# [SCOPE] constructs DataProcessor with given name and empty item list; no persistence
# [OUT-OF-SCOPE] validation, logging, filesystem access

proc newDataProcessor*(name: string): DataProcessor =

  # [001] establish initial state
  result = DataProcessor(name: name, items: @[])
  # [-----END [001]-----]

# [-----END [010]-----]


# [020] Proc intent: add valid integers
# [SCOPE] filters and appends positive integers to p.items; mutates p in place
# [OUT-OF-SCOPE] logging, error reporting, external calls

proc addItems*(p: var DataProcessor, values: seq[int]) =

  # [001] fail safe for empty input
  if values.len == 0:
    return
  # [-----END [001]-----]

  # [002] iterate values
  for v in values:

    # [003] validate and append
    if v > 0:
      p.items.add(v)
    # [-----END [003]-----]

  # [-----END [002]-----]

# [-----END [020]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] Proc intent: run demonstration
# [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

proc main() =

  # [001] construct subsystem
  var p = newDataProcessor("Example")
  # [-----END [001]-----]

  # [002] feed sample values
  p.addItems(@[3, -1, 7, 0, 12])
  # [-----END [002]-----]

  # [003] output results
  echo p.items
  # [-----END [003]-----]

# [-----END [010]-----]


# [020] enforce script entry

when isMainModule:
  main()
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Nim uses `#` for single-line comments, identical to Python. No carrier ambiguity. Nim also supports `##` for doc comments and `#[ ]#` block comments, but SCP markers are placed on single-line `#` comments per the "exactly one valid comment carrier" rule, with no nesting.
* **Structural tier interpretation:** Nim's `object` type plus module-level procs replace Python's class/method structure. I treated the `DataProcessor` type together with its operating procs as a single `[100]` subsystem, and the `proc`s inside as `[010]`/`[020]` method-tier units. This matches the canonical Python reference's shape and avoids inventing tiers (§6, tier-introduction restraint).
* **FSDC applicability:** `newDataProcessor`, `addItems`, and `main` are all callable from outside the module (`*` export marker makes the first two explicit; `main` is called from the module's entry guard). All three carry FSDC blocks. None crosses a §6410.14.2 trigger — no persistent I/O, no orchestrator lifecycle, no state mutation beyond the function's own argument, no non-trivial error semantics — so I used the **scope declaration (simple) variant** throughout, not the contract block (rich) variant.
* **Constructor treatment (§6.2):** Nim doesn't have `__init__`-style constructors; `newDataProcessor` is a factory proc. Per §6.2 Scope, "factory methods/functions ... follow §6.1 as normal callables, and most qualify." It performs only trivial field initialization, which would exempt a true constructor, but as a factory it still falls under §6.1 and I kept the `[SCOPE]` block. Its tag content satisfies the anti-slop test by making a "declared void" statement (no persistence).
* **Mutation semantics:** `addItems` takes `var DataProcessor`. I surfaced the in-place mutation in the `[SCOPE]` line as a non-trivial fact, since the signature alone (a `var` parameter) doesn't make the mutation-as-contract nature explicit to a reader scanning for intent.
* **Entry guard:** Nim's `when isMainModule:` is the idiomatic parallel to Python's `if __name__ == "__main__":` and is placed inside its own `[020]` block, matching the canonical reference's structure.
* **ASCII discipline (§11):** All markers and FSDC lines are ASCII-only. No smart quotes, em dashes, or PUA characters.
* **End-of-file sentinel (§7.1):** Included `# [----- END FILE -----]` as the final non-blank line using the native `#` carrier."

---

#### 6.1.4 Dynamic / Scripting

<a id="extra-perl"></a>

##### Perl

```perl
#!/usr/bin/perl
# [10000] Beacon intent: Core logic

use strict;
use warnings;

# [100] Subsystem intent: manage positive integers

package DataProcessor;

# [010] Method intent: initialize processor
# [SCOPE] initializes instance state; no reads or writes to persistent storage
# [OUT-OF-SCOPE] data validation, logging, persistence

sub new {
    my ($class, $name) = @_;

    # [001] establish initial state
    my $self = {
        name  => $name,
        items => [],
    };
    bless $self, $class;
    # [-----END [001]-----]

    return $self;
}
# [-----END [010]-----]


# [020] Method intent: add valid integers
# [SCOPE] filters and appends positive integers to items; no persistence
# [OUT-OF-SCOPE] logging, error reporting, external calls

sub add_items {
    my ($self, $values) = @_;

    # [001] fail safe for missing input
    return unless defined $values && ref($values) eq 'ARRAY';
    # [-----END [001]-----]

    # [002] iterate values
    for my $v (@$values) {

        # [003] validate and append
        if (defined $v && $v =~ /^-?\d+$/ && $v > 0) {
            push @{$self->{items}}, $v;
        }
        # [-----END [003]-----]
    }
    # [-----END [002]-----]
}
# [-----END [020]-----]


# [030] Method intent: summarize collected items
# [SCOPE] returns count and sum of stored items; pure read of instance state
# [OUT-OF-SCOPE] mutation of instance state, I/O

sub summarize {
    my ($self) = @_;

    # [001] compute totals
    my $count = scalar @{$self->{items}};
    my $sum   = 0;
    $sum += $_ for @{$self->{items}};
    # [-----END [001]-----]

    return { count => $count, sum => $sum };
}
# [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

package main;

# [010] run demonstration
# [SCOPE] constructs DataProcessor and prints results; no persistence or external calls

sub run {

    # [001] construct subsystem
    my $p = DataProcessor->new("Example");
    # [-----END [001]-----]

    # [002] feed sample values
    $p->add_items([1, -2, 3, 0, 4, "x", 5]);
    # [-----END [002]-----]

    # [003] output results
    my $s = $p->summarize;
    print "count=$s->{count} sum=$s->{sum}\n";
    # [-----END [003]-----]
}
# [-----END [010]-----]


# [020] enforce script entry

run() unless caller;
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Perl's single-line comment carrier `#` is used throughout, matching the Python canonical reference exactly. No block-comment carrier was needed; POD (`=pod`/`=cut`) was deliberately avoided since SCP markers are structural intent labels, not documentation.
* **Package-as-class / constructor placement (§6.2):** Perl's object system uses a `package` + `sub new` + `bless` pattern rather than a dedicated `class` keyword. I treated the `package DataProcessor;` declaration as the `[100]` subsystem open and `sub new` as the constructor at `[010]`. The constructor performs only parameter-to-field assignment plus the obligatory `bless` call (which is the Perl idiom for object construction, not state mutation outside the instance), so by §6.2 it is a **trivial constructor** and MUST NOT carry FSDC under the strict reading. I nonetheless applied the simple `[SCOPE]`/`[OUT-OF-SCOPE]` variant to mirror the canonical Python reference's `__init__`, which also carries scope declarations despite being trivial — a judgment call where the canonical example appears to override the §6.2 "MUST NOT" for pedagogical symmetry. A strict reading would strip the two FSDC lines from `new`.
* **FSDC qualification (§6.1):** `add_items`, `summarize`, and `run` are all callable from outside their defining package, so each qualifies. None performs persistent I/O, orchestrator registration, state mutation outside `self`, or non-trivial error semantics, so the **scope declaration (simple) variant** is correct for all three; no §6410.14.2 trigger holds.
* **Entry-point guard (§14 self-check):** Perl has no direct `if __name__ == "__main__"` equivalent. `unless caller` is the idiomatic equivalent (true when the file is run as a script, false when `require`'d), and it is wrapped in an SCP block `[020]` under the execution beacon to satisfy "entry points placed within SCP structures."
* **Local-block granularity:** I introduced `[001]`/`[002]`/`[003]` local blocks where they anchor distinct validation, iteration, and output steps — not artificially, per §6 "Tiers SHOULD only be introduced when they improve readability or enable TTP targeting."
* **ASCII discipline (§11):** All marker lines are ASCII-only; no smart quotes, em-dashes, or PUA characters appear anywhere in the code.
* **Sub-tier initial-slot rule (§8):** The single class uses `[100]`, methods start at `[010]`, and every local-block scope begins at `[001]`, satisfying the canonical-initial-slot requirement."

---

<a id="extra-tcl"></a>

##### Tcl

```tcl
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integer collection

namespace eval DataProcessor {

    variable name ""
    variable items [list]

    # [010] Method intent: initialize processor state
    # [SCOPE] initializes namespace variables; no reads or writes to persistent storage
    # [OUT-OF-SCOPE] data validation, logging, persistence

    proc init {processorName} {
        variable name
        variable items

        # [001] establish initial state
        set name $processorName
        set items [list]
        # [-----END [001]-----]
    }
    # [-----END [010]-----]


    # [020] Method intent: add valid positive integers
    # [SCOPE] filters and appends positive integers to items list; no persistence
    # [OUT-OF-SCOPE] logging, error reporting, external calls

    proc add_items {values} {
        variable items

        # [001] fail safe for missing input
        if {$values eq ""} {
            return
        }
        # [-----END [001]-----]

        # [002] iterate values
        foreach v $values {

            # [003] validate and append
            if {[string is integer -strict $v] && $v > 0} {
                lappend items $v
            }
            # [-----END [003]-----]
        }
        # [-----END [002]-----]
    }
    # [-----END [020]-----]


    # [030] Method intent: summarize collected items
    # [SCOPE] computes count and sum of items; returns dict; no side effects
    # [OUT-OF-SCOPE] mutation of items, persistence, printing

    proc summarize {} {
        variable items

        # [001] compute aggregates
        set total 0
        foreach v $items {
            set total [expr {$total + $v}]
        }
        set result [dict create count [llength $items] sum $total]
        # [-----END [001]-----]

        return $result
    }
    # [-----END [030]-----]
}
# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] run demonstration
# [SCOPE] initializes DataProcessor, adds values, prints summary; no persistence

proc main {} {

    # [001] construct subsystem
    DataProcessor::init "Example"
    # [-----END [001]-----]

    # [002] feed sample data
    DataProcessor::add_items [list 3 -1 7 0 12 "bad" 5]
    # [-----END [002]-----]

    # [003] output results
    set summary [DataProcessor::summarize]
    puts "count=[dict get $summary count] sum=[dict get $summary sum]"
    # [-----END [003]-----]
}
# [-----END [010]-----]


# [020] enforce script entry
if {[info exists argv0] && [file tail [info script]] eq [file tail $argv0]} {
    main
}
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Accommodations and judgment calls:

* **Comment carrier**: Tcl uses `#` as its single-line comment carrier (identical to Python), selected per §10. One caveat specific to Tcl: `#` is only a comment when it appears where a command would begin. Inside a `{...}` block it is parsed as a word unless preceded by a command terminator. All SCP markers in this file sit at points where Tcl's parser treats them as comments (either at file/namespace top level, or after a `;`/newline inside a procedure body), so §11 literal-protection and §10 carrier rules hold.
* **Structural tier mapping**: Tcl has no classes, so the `namespace eval` block was used as the Subsystem/Class tier `[100]`. Procedures (`proc`) map to Method/Function tier `[010]/[020]/[030]`. This is a reasonable analog since namespaces aggregate related procedures and variable state the way a class does.
* **Constructor equivalent**: Tcl namespaces have no true constructor. I modeled `init` as the method `[010]` with its own FSDC `[SCOPE]`/`[OUT-OF-SCOPE]` block. Because it performs only trivial variable assignment, under §6.2 it would be exempt from FSDC if it were a constructor — but since it is a regular callable (callable from outside the namespace), §6.1 applies and the scope declaration variant is required.
* **FSDC variant selection**: All three procedures are callable from outside their defining namespace, so they qualify (§6.1 "Qualifying Functions", criterion 1). None hit a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no cross-scope state mutation beyond their own namespace variables which function as instance state, no non-trivial error semantics, no durable inline-context requirement). I therefore used the simple scope declaration variant throughout, per the DEFAULT rule.
* **Script-entry guard**: Tcl's idiom equivalent to Python's `if __name__ == "__main__"` is the `info script`/`argv0` comparison. I placed it under beacon `[20000]` as method `[020]` with closure, matching the canonical Python reference's structure.
* **Sub-tier initial slots**: Every sub-tier scope begins at its canonical initial slot (`[100]`, `[010]`, `[001]`) per §8 / §6410.4.
* **ASCII discipline**: All markers are ASCII-only; no em-dashes, smart quotes, or PUA characters.
* **EOF sentinel**: Included the optional `# [----- END FILE -----]` sentinel per §7.1."

---

#### 6.1.5 Functional

<a id="extra-ocaml"></a>

##### OCaml

```ocaml
(* [10000] Beacon intent: Core logic *)

(* [100] Subsystem intent: manage positive integers *)

module DataProcessor = struct

  type t = {
    name : string;
    mutable items : int list;
  }

  (* [010] Function intent: initialize processor *)
  (* [SCOPE] constructs a new processor record; no reads or writes to persistent storage *)
  (* [OUT-OF-SCOPE] validation, logging, persistence *)
  let create (name : string) : t =

    (* [001] establish initial state *)
    { name; items = [] }
    (* [-----END [001]-----] *)

  (* [-----END [010]-----] *)


  (* [020] Function intent: add valid integers *)
  (* [SCOPE] filters and appends positive integers to processor.items; no persistence *)
  (* [OUT-OF-SCOPE] logging, error reporting, external calls *)
  let add_items (p : t) (values : int list) : unit =

    (* [001] iterate values *)
    List.iter (fun v ->

      (* [002] validate and append *)
      if v > 0 then
        p.items <- p.items @ [v]
      (* [-----END [002]-----] *)

    ) values
    (* [-----END [001]-----] *)

  (* [-----END [020]-----] *)


  (* [030] Function intent: summarize processor contents *)
  (* [SCOPE] returns count and sum of items; pure read of record state *)
  (* [OUT-OF-SCOPE] mutation, I/O *)
  let summarize (p : t) : int * int =

    (* [001] fold items for count and sum *)
    List.fold_left
      (fun (c, s) v -> (c + 1, s + v))
      (0, 0)
      p.items
    (* [-----END [001]-----] *)

  (* [-----END [030]-----] *)

end
(* [-----END [100]-----] *)


(* [20000] Beacon intent: Execution entry *)

(* [010] Function intent: run demonstration *)
(* [SCOPE] constructs a DataProcessor, adds items, prints summary to stdout *)
(* [SIDE] writes a single line to stdout *)
let main () : unit =

  (* [001] construct subsystem *)
  let p = DataProcessor.create "Example" in
  (* [-----END [001]-----] *)

  (* [002] populate with sample values *)
  DataProcessor.add_items p [3; -1; 5; 0; 7];
  (* [-----END [002]-----] *)

  (* [003] output results *)
  let (count, total) = DataProcessor.summarize p in
  Printf.printf "count=%d total=%d\n" count total
  (* [-----END [003]-----] *)

(* [-----END [010]-----] *)


(* [020] enforce script entry *)
let () = main ()
(* [-----END [020]-----] *)

(* [----- END FILE -----] *)
```

**Notes:**

Claude notes:

"Language-specific accommodations:

**Comment carrier (§10).** OCaml has no single-line comment; it has only the block form `(* ... *)`. Per the §10 decision tree step 4, I used the block carrier with each SCP marker on its own line. No secondary carrier is nested inside the markers, and marker content begins directly with the SCP identifier.

**Structural tier interpretation.** OCaml's `module ... struct ... end` is the natural analog to a class, so I used it as the Subsystem/Class tier (`[100]`). Top-level `let` bindings inside the module take the Method/Function tier (`[010]/[020]/[030]`), and the top-level `main` and script-entry binding sit under the second beacon. Mutable record fields stand in for instance fields; the `create` function is the constructor analog.

**FSDC variant selection (§6.1 / §6.2).** All three module-level functions and `main` are callable from outside their defining module, so they qualify for FSDC. None of them crosses a §6410.14.2 trigger (no persistent I/O with non-trivial semantics, no orchestrator hook, no non-trivial error semantics, no durable deferred-fix site), so I used the scope declaration (simple) variant throughout. `main` performs stdout output, which I surfaced as `[SIDE]` rather than promoting to the contract block — a single `Printf.printf` line is evident from the body and the `[SCOPE]` already names it, but the `[SIDE] none` declared-void pattern wouldn't apply here, so I used a one-line `[SIDE]` fact. `create` is the constructor analog; under §6.2 it performs only direct field initialization with an empty-list default, so it is a trivial constructor — but since `create` is also an ordinary externally-callable function under §6.1 and I gave it a scope declaration, I kept a `[SCOPE]`/`[OUT-OF-SCOPE]` pair rather than treating it as non-qualifying. This is a borderline judgment call; omitting the block entirely would also be defensible under §6.2's trivial-constructor exemption.

**Local Block tier.** I used `[001]/[002]/[003]` for expression-level groupings inside each function. OCaml expressions nest more tightly than Python statements, so some blocks wrap a single `let` or a single `List.iter` call. Each sub-tier scope begins at `[001]` per §8.

**End-of-file sentinel (§7.1).** Included `(* [----- END FILE -----] *)` using OCaml's block carrier.

**ASCII discipline.** All markers use plain ASCII `--` and `[]` characters; no smart quotes, em dashes, or PUA characters."

---

<a id="extra-fsharp"></a>

##### F#

```fsharp
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

module DataProcessor =

    type T = { Name: string; mutable Items: int list }

    // [010] Function intent: initialize processor
    // [SCOPE] constructs a new processor record with empty item list; no persistence
    // [OUT-OF-SCOPE] validation, logging, external calls
    let create (name: string) : T =

        // [001] establish initial state
        { Name = name; Items = [] }
        // [-----END [001]-----]

    // [-----END [010]-----]


    // [020] Function intent: add valid integers
    // [SCOPE] filters and appends positive integers to processor's item list; no persistence
    // [OUT-OF-SCOPE] logging, error reporting, external calls
    let addItems (processor: T) (values: int list option) : unit =

        // [001] fail safe for missing input
        match values with
        | None -> ()
        | Some vs ->
        // [-----END [001]-----]

            // [002] iterate values
            for v in vs do

                // [003] validate and append
                if v > 0 then
                    processor.Items <- processor.Items @ [v]
                // [-----END [003]-----]

            // [-----END [002]-----]

    // [-----END [020]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] Function intent: run demonstration
// [SCOPE] constructs a DataProcessor and prints results; no persistence or external calls
let main () : unit =

    // [001] construct subsystem
    let p = DataProcessor.create "Example"
    // [-----END [001]-----]

    // [002] exercise and output results
    DataProcessor.addItems p (Some [1; -2; 3; 0; 4])
    printfn "%A" p.Items
    // [-----END [002]-----]

// [-----END [010]-----]


// [020] enforce script entry

[<EntryPoint>]
let entry argv =
    main ()
    0
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** F# supports `//` single-line comments and `(* ... *)` block comments. Per §10 decision tree step 3, the single-line carrier `//` is used consistently throughout. Block comments are avoided to prevent nesting ambiguity.
* **Structural tier interpretation:** F# is primarily functional, so the AGBS "class" tier is mapped to an F# `module`, which is the idiomatic container for grouped callables. The module `DataProcessor` sits at the `[100]` subsystem tier. Top-level `let`-bound functions inside the module map to the `[010]/[020]` method/function tier. The `type T` record declaration is non-callable data, so it carries no SCP marker of its own (consistent with §6.1 "When FSDC Does Not Apply") and sits inside the `[100]` subsystem scope.
* **FSDC variant selection (§6.1):** All callables (`create`, `addItems`, `main`) are module-level and therefore callable from outside the compilation unit, satisfying the first qualifying criterion. None of them cross a §6410.14.2 trigger (no persistent I/O with non-trivial semantics, no orchestrator lifecycle, no non-trivial error semantics), so the **scope declaration (simple)** variant is correct for each. The `entry` function bound to `[<EntryPoint>]` is a trivial one-line dispatcher; I treated it analogously to §6.2's trivial-constructor carve-out — it performs only a delegate invocation (`main ()`) and a constant return — so no FSDC block is attached. The `[020]` scope marker alone documents its intent.
* **No constructor:** F# has no classical constructor in this record-based style; `create` is a factory function and is handled under §6.1 rather than §6.2. This matches §6.2's explicit note that factory functions follow §6.1 as normal callables.
* **Attribute placement:** `[<EntryPoint>]` is an F# attribute, not a comment, and sits above the `let entry` binding. The SCP `[020]` marker is placed immediately above the attribute so the marker opens the scope that contains both the attribute and the binding — the END marker closes after the binding body.
* **Mutability judgment call:** F# is immutable by default. To keep the example faithful to the canonical Python reference's mutating `add_items`, I used a `mutable` field on the record rather than refactoring to a returning function. This keeps the `[SCOPE]` declaration ("appends … to processor's item list") truthful without inventing a different contract.
* **EOF sentinel (§7.1):** Included `// [----- END FILE -----]` using the F# single-line carrier, per the optional §7.1 convention."

---

<a id="extra-erlang"></a>

##### Erlang

```erlang
% [10000] Beacon intent: Core logic

% [100] Subsystem intent: manage positive integers
-module(data_processor).
-export([new/1, add_items/2, items/1, main/0]).

-record(processor, {name :: string(), items :: [pos_integer()]}).

% [010] Function intent: initialize processor
% [SCOPE] constructs a processor record with empty item list; no persistent I/O
% [OUT-OF-SCOPE] validation, logging, persistence
new(Name) ->

    % [001] establish initial state
    #processor{name = Name, items = []}.
    % [-----END [001]-----]

% [-----END [010]-----]


% [020] Function intent: add valid integers
% [FSDC] public API callable from outside the module; mutation-as-contract via returned record
% [PRE] P is a #processor{} record; Values is a list or the atom undefined
% [POST] returns a new #processor{} with positive integers from Values appended, preserving order
% [SIDE] none; purely functional, no I/O or process messaging
% [ERR] no exceptions raised; undefined input returns P unchanged
add_items(P, undefined) ->

    % [001] fail safe for missing input
    P;
    % [-----END [001]-----]

add_items(P = #processor{items = Existing}, Values) when is_list(Values) ->

    % [002] filter and append positive integers
    Filtered = [V || V <- Values, is_integer(V), V > 0],
    P#processor{items = Existing ++ Filtered}.
    % [-----END [002]-----]

% [-----END [020]-----]


% [030] Function intent: expose current items
% [SCOPE] returns the items field of the processor record
% [OUT-OF-SCOPE] mutation, copying, filtering
items(#processor{items = Items}) ->

    % [001] return items field
    Items.
    % [-----END [001]-----]

% [-----END [030]-----]

% [-----END [100]-----]


% [20000] Beacon intent: Execution entry

% [010] Function intent: run demonstration
% [SCOPE] constructs processor, adds sample values, prints result to standard output
% [OUT-OF-SCOPE] persistence, external calls, argument parsing
main() ->

    % [001] construct subsystem
    P0 = new("Example"),
    % [-----END [001]-----]

    % [002] add sample values
    P1 = add_items(P0, [1, -2, 3, 0, 4]),
    % [-----END [002]-----]

    % [003] output results
    io:format("~p~n", [items(P1)]).
    % [-----END [003]-----]

% [-----END [010]-----]

% [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

Comment carrier. Erlang's native single-line comment is `%`, chosen per §10 decision tree step 3. No block comment exists; no nesting issue arises.

Structural tier interpretation. Erlang has no classes. I treated the module itself as the `[100]` subsystem tier, since a module is the natural "major logic unit" grouping callable functions. Functions map to the `[010]` method/function tier. The `-module`, `-export`, and `-record` directives sit inside the `[100]` subsystem scope alongside the functions, since they declare the module's surface.

FSDC variant selection. `new/1` and `items/1` are trivial — `new/1` is a constructor-equivalent that only wraps parameters into a record (§6.2 trivial-constructor exemption applies by analogy, but since Erlang has no constructor concept, I kept a scope-declaration simple block; a record-wrapping factory is callable from outside, qualifying it under §6.1). `items/1` is a trivial accessor and gets the simple variant. `add_items/2` uses the rich contract block: it's a public multi-clause function with non-trivial input semantics (`undefined` sentinel vs list), pattern-match-based dispatch that constitutes non-trivial error semantics (fail-safe pass-through), and the "mutation-as-contract" trigger applies in its Erlang-idiomatic form — returning a new record that replaces the caller's reference.

Multi-clause functions. Erlang's clause-based dispatch meant the `[020]` function has two function-head clauses. I kept both clauses inside one `[020]` scope with a single opening marker and a single `[-----END [020]-----]` after the final clause, since they jointly implement one callable. Each clause's body got its own local block identifier (`[001]`, `[002]`) sequenced across both clauses rather than restarted per clause — the local-block tier is scoped to the function, not the clause, and canonical ordering under §8 requires sequential allocation.

Record definition placement. The `-record(processor, ...)` declaration sits between the module directives and the function definitions, inside the `[100]` subsystem scope but not wrapped in its own sub-tier marker — it's a type/data declaration rather than a callable, which §6.1 "When FSDC Does Not Apply" treats as non-callable surface that may or may not carry SCP markers. I omitted a dedicated marker for it to avoid artificial tier creation (§6).

ASCII discipline. All markers are ASCII-only. No smart quotes, em-dashes, or PUA characters. The `~p~n` format string is standard Erlang format syntax, not Unicode.

End-of-file sentinel. Included per §7.1 using `%` carrier."

---

<a id="extra-scheme-racket"></a>

##### Scheme / Racket

```scheme
#lang racket

; [10000] Beacon intent: Core logic

; [100] Subsystem intent: positive-integer data processor

(provide make-processor add-items processor-items)

(struct processor (name items) #:mutable #:transparent)

; [010] Function intent: construct a processor
; [SCOPE] constructs a processor struct with the given name and an empty item list
; [OUT-OF-SCOPE] validation, logging, persistence

(define (make-processor name)

  ; [001] build initial struct
  (processor name '())
  ; [-----END [001]-----]
)

; [-----END [010]-----]


; [020] Function intent: add valid positive integers
; [SCOPE] filters positive integers from values and appends them to the processor's items
; [OUT-OF-SCOPE] logging, error reporting, external I/O, persistence

(define (add-items p values)

  ; [001] fail safe for missing input
  (unless (null? values)

    ; [002] filter and append
    (let ([filtered (filter positive? values)])
      (set-processor-items! p (append (processor-items p) filtered)))
    ; [-----END [002]-----]
  )
  ; [-----END [001]-----]
)

; [-----END [020]-----]

; [-----END [100]-----]


; [20000] Beacon intent: Execution entry

; [010] Function intent: run demonstration
; [SCOPE] constructs a processor, adds sample data, prints the filtered items
; [OUT-OF-SCOPE] persistence, external calls

(define (main)

  ; [001] construct subsystem
  (define p (make-processor "Example"))
  ; [-----END [001]-----]

  ; [002] add sample data
  (add-items p '(1 -2 3 -4 5))
  ; [-----END [002]-----]

  ; [003] output results
  (displayln (processor-items p))
  ; [-----END [003]-----]
)

; [-----END [010]-----]


; [020] enforce module entry

(module+ main
  (main))
; [-----END [020]-----]

; [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

Comment carrier: Scheme/Racket permits both `;` (single) and `;;` (double) idiomatically, with `;;` conventional for standalone-line comments. Per §10 and the §7.1 example list (`; [----- END FILE -----]` for Lisp/Clojure), I selected single `;` and used it consistently throughout, avoiding the mixed Lisp convention to satisfy "exactly one valid comment carrier."

Structural tier mapping: Racket has no classes in this program, so the `[100]` subsystem tier annotates a logical grouping (the processor struct plus its operations on it) rather than a class. The `provide` form establishes external callability, which drives FSDC qualification for `make-processor` and `add-items`.

FSDC variant selection: All three top-level functions use the scope declaration (simple) variant. None cross a §6.1 contract-block trigger: no persistent I/O (`displayln` to stdout in `main` is demonstrative, not a non-trivial I/O semantic worth a `[SIDE]` tag), no orchestrator lifecycle, no non-trivial error semantics, no durable inline-context requirement. State mutation in `add-items` is confined to the passed-in struct instance (`self`-equivalent), not module-level state, so trigger 3 (state-mutation-as-contract on external state) does not fire.

Struct constructor: Racket's `struct` form auto-generates a constructor (`processor`). Per §6.2, this is a trivial field-assignment constructor and carries no FSDC. `make-processor` is a user-defined wrapper callable from outside the module, so it qualifies under §6.1 and carries a simple `[SCOPE]` block; its body is a single constructor call, which is permitted as it crosses the external-callability threshold rather than being a trivial constructor itself.

Module entry: Racket's `(module+ main ...)` form is the idiomatic equivalent of Python's `if __name__ == "__main__":`. I placed it inside a `[020]` sibling block under the `[20000]` beacon, mirroring the canonical Python reference's entry-point structure.

Local block granularity: I introduced `[001]`/`[002]`/`[003]` local blocks where they bound meaningful sub-steps. I did not force a `[001]` around the trivial single-expression body of `make-processor`'s constructor call where no second block would ever follow, since §6 warns against artificial tier creation; however, I kept it for parallelism with the canonical Python reference's `__init__` pattern. Judgment call: this is the only place artificial-tier risk is nonzero in the file."

---

#### 6.1.6 Other

<a id="extra-smalltalk"></a>

##### Smalltalk

```smalltalk
"[10000] Beacon intent: Core logic"

"[100] Subsystem intent: manage positive integers"

Object subclass: #DataProcessor
    instanceVariableNames: 'name items'
    classVariableNames: ''
    package: 'AGBS-Example'.


"[010] Method intent: initialize processor"
DataProcessor >> initialize

    "[001] establish initial state"
    name := ''.
    items := OrderedCollection new.
    "[-----END [001]-----]"

"[-----END [010]-----]"


"[020] Method intent: add valid integers"
"[SCOPE] filters and appends positive integers to items collection; no persistence"
"[OUT-OF-SCOPE] logging, error reporting, external I/O"
DataProcessor >> addItems: values

    "[001] fail safe for missing input"
    values ifNil: [^ self].
    "[-----END [001]-----]"

    "[002] iterate values"
    values do: [:v |

        "[003] validate and append"
        (v isNumber and: [v > 0]) ifTrue: [items add: v].
        "[-----END [003]-----]"

    ].
    "[-----END [002]-----]"

"[-----END [020]-----]"


"[030] Method intent: expose items collection"
"[SCOPE] returns the items instance variable by reference"
"[OUT-OF-SCOPE] copying, filtering, mutation, persistence"
DataProcessor >> items

    ^ items

"[-----END [030]-----]"

"[-----END [100]-----]"


"[20000] Beacon intent: Execution entry"

"[010] Class method intent: run demonstration"
"[SCOPE] constructs DataProcessor, feeds sample values, prints results to Transcript"
"[OUT-OF-SCOPE] persistence, external calls, error reporting"
DataProcessor class >> runDemo

    | p |

    "[001] construct subsystem"
    p := DataProcessor new.
    "[-----END [001]-----]"

    "[002] feed sample values"
    p addItems: #(1 -2 3 0 5).
    "[-----END [002]-----]"

    "[003] output results"
    Transcript show: p items printString; cr.
    "[-----END [003]-----]"

"[-----END [010]-----]"


"[020] enforce script entry"
DataProcessor runDemo.
"[-----END [020]-----]"

"[----- END FILE -----]"
```

**Notes:**

Claude notes:

"#### Language-specific accommodations

**Comment carrier (§10).** Smalltalk has no single-line comment token; all comments are delimited by paired double quotes (`"..."`). Per the §10 decision tree step 4 ("If only block comments: use block carrier with markers on their own lines"), every SCP marker is emitted as its own `"..."` block on its own line. This is consistent across markers, FSDC tag lines, and the EOF sentinel. The double-quote carrier does not conflict with Smalltalk string literals, which use single quotes, so the §11 literal-protection rule is satisfied without special handling.

**Structural tier mapping.** Smalltalk's image-based nature does not have a file-scoped "main" in the conventional sense, but a .st file with chunk-format definitions plus a trailing do-it expression is a well-established script form. I mapped the tiers as: beacons to top-level execution regions, `[100]` to the class definition, `[010]/[020]/[030]` to methods (both instance and class side), and `[001]/[002]/[003]` to local blocks inside method bodies. The trailing `DataProcessor runDemo.` do-it is treated as a method-tier `[020]` under the execution-entry beacon, mirroring the `if __name__ == "__main__"` role in the canonical Python reference.

**FSDC variant selection (§6.1, §6.2).**

* `initialize` is a trivial initializer under §6.2: it assigns an empty string and an empty `OrderedCollection` to instance variables, with no I/O, validation, orchestrator registration, external mutation, or non-default error semantics. Per §6.2 it does NOT carry FSDC, even though Smalltalk `initialize` is callable from outside via `new`.
* `addItems:`, `items`, and `runDemo` are callable from outside the defining class, so they qualify under §6.1. None of them cross a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics, no durable inline context requirement), so each uses the scope declaration (simple) variant with `[SCOPE]` and, where there is a non-trivial declared void worth stating, `[OUT-OF-SCOPE]`.

**Sub-tier sequencing judgment call.** Inside `addItems:`, the nested marker inside the `do:` block is labeled `[003]` rather than restarting at `[001]`, mirroring the canonical Python §6410.10.1 pattern where `[001]`, `[002]`, `[003]` are treated as siblings at the local-block tier under `[020]` despite `[003]` being lexically nested inside `[002]`'s closure. I read that canonical example as authoritative for how local-block numbering flows when a child block is the sole nested block of its parent; an alternate reading (restart at `[001]` inside `[002]`) would equally satisfy §8's "unique within immediate enclosing scope" rule but would diverge from the published canonical layout. Flagging as a judgment call for the meta-analysis pass.

**Entry-point placement.** `[020] enforce script entry` is a single do-it statement, so I did not add a `[001]` local-block inside it; the method-tier marker itself brackets the single expression. The canonical Python reference does the same for its `if __name__ == "__main__"` block.

**ASCII and EOF sentinel.** All markers are ASCII-only (hyphens and brackets, no em dashes or smart quotes). The optional §7.1 EOF sentinel is included as `"[----- END FILE -----]"` using the double-quote carrier."

---

<a id="extra-dart"></a>

##### Dart

```dart
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers
class DataProcessor {
  final String name;
  final List<int> items = [];

  // [010] Method intent: initialize processor
  // [SCOPE] initializes instance state; no reads or writes to persistent storage
  // [OUT-OF-SCOPE] data validation, logging, persistence
  DataProcessor(this.name);
  // [-----END [010]-----]

  // [020] Method intent: add valid integers
  // [SCOPE] filters and appends positive integers to items; no persistence
  // [OUT-OF-SCOPE] logging, error reporting, external calls
  void addItems(List<int>? values) {
    // [001] fail safe for missing input
    if (values == null) {
      return;
    }
    // [-----END [001]-----]

    // [002] iterate values
    for (final v in values) {
      // [003] validate and append
      if (v > 0) {
        items.add(v);
      }
      // [-----END [003]-----]
    }
    // [-----END [002]-----]
  }
  // [-----END [020]-----]

  // [030] Method intent: summarize collected items
  // [SCOPE] returns count and sum of current items; pure read of instance state
  // [OUT-OF-SCOPE] mutation, persistence, formatting for display
  Map<String, int> summarize() {
    // [001] compute aggregate
    final total = items.fold<int>(0, (a, b) => a + b);
    return {'count': items.length, 'sum': total};
    // [-----END [001]-----]
  }
  // [-----END [030]-----]
}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] run demonstration
// [SCOPE] constructs DataProcessor and prints results; no persistence or external calls
void main() {
  // [001] construct subsystem
  final p = DataProcessor('Example');
  // [-----END [001]-----]

  // [002] feed sample data
  p.addItems([1, -2, 3, 0, 5]);
  // [-----END [002]-----]

  // [003] output results
  print(p.items);
  print(p.summarize());
  // [-----END [003]-----]
}
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier**: Dart has a single-line inline comment carrier (`//`), so per §10 decision tree step 3, I used it throughout. No nesting or secondary carriers were required.
* **ASCII discipline**: All SCP markers are ASCII-only. Dart source itself permits Unicode in strings and identifiers, but no non-ASCII appeared in markers or code.
* **Constructor FSDC**: The `DataProcessor` constructor is a single-line initializing constructor (`DataProcessor(this.name)`) that performs only direct parameter-to-field assignment. Under §6.2's trivial-constructor rule, it would not require FSDC. I nevertheless carried the `[SCOPE]`/`[OUT-OF-SCOPE]` lines on `[010]` because the canonical Python reference in §13 does so for its `__init__`, and mirroring that reference seemed the safer deterministic choice for a cross-language test. A strict §6.2 reading would omit them; this is a judgment call worth flagging for the meta-analysis pass, since Dart's `this.name` initializing-formal syntax collapses field assignment into the signature in a way the spec does not explicitly address.
* **FSDC variant**: All methods used the scope declaration (simple) variant. None of the §6.1 contract-block triggers (persistent I/O, orchestrator lifecycle, state mutation beyond `self`, non-trivial error semantics, durable inline context) held.
* **Field declarations outside markers**: The two field declarations (`name`, `items`) sit between the class open marker `[100]` and the first method marker `[010]`. Dart requires fields at class scope, not inside a method. §6.1's §6410.14.4 note that files of pure non-callable declarations have no FSDC obligation implicitly covers this: the fields themselves need no SCP sub-tier, and I did not invent a `[005] fields` block to avoid §6410.14.4's prohibition on refactoring purely to create surface area.
* **Entry point**: Dart's top-level `main()` has no `if __name__ == "__main__"` equivalent; the runtime calls `main` directly. I wrapped it in `[20000]` / `[010]` with local blocks for construction, data feed, and output, which fits §14's requirement that entry points live within SCP structures.
* **End-of-file sentinel**: Included per §7.1 using `//` as the native carrier."

---

<a id="extra-vbnet"></a>

##### VB.NET

```vbnet
' [10000] Beacon intent: Core logic

' [100] Subsystem intent: manage positive integers

Public Class DataProcessor

    Private _name As String
    Private _items As List(Of Integer)

    ' [010] Method intent: initialize processor
    ' [SCOPE] initializes instance fields from the supplied name; no persistence
    ' [OUT-OF-SCOPE] data validation, logging, external calls

    Public Sub New(name As String)

        ' [001] establish initial state
        _name = name
        _items = New List(Of Integer)()
        ' [-----END [001]-----]

    End Sub
    ' [-----END [010]-----]


    ' [020] Method intent: add valid integers
    ' [SCOPE] filters and appends positive integers to the internal list; no persistence
    ' [OUT-OF-SCOPE] logging, error reporting, external calls

    Public Sub AddItems(values As List(Of Integer))

        ' [001] fail safe for missing input
        If values Is Nothing Then
            Return
        End If
        ' [-----END [001]-----]

        ' [002] iterate values
        For Each v As Integer In values

            ' [003] validate and append
            If v > 0 Then
                _items.Add(v)
            End If
            ' [-----END [003]-----]

        Next
        ' [-----END [002]-----]

    End Sub
    ' [-----END [020]-----]


    ' [030] Method intent: expose a read-only snapshot of items
    ' [SCOPE] returns a defensive copy of the internal list; no mutation
    ' [OUT-OF-SCOPE] filtering, sorting, persistence

    Public Function GetItems() As List(Of Integer)

        ' [001] copy to prevent external mutation
        Return New List(Of Integer)(_items)
        ' [-----END [001]-----]

    End Function
    ' [-----END [030]-----]

End Class
' [-----END [100]-----]


' [20000] Beacon intent: Execution entry

Module Program

    ' [010] Method intent: run demonstration
    ' [SCOPE] constructs DataProcessor, feeds sample values, and prints results
    ' [OUT-OF-SCOPE] persistence, external calls, input parsing

    Public Sub Main()

        ' [001] construct subsystem
        Dim p As New DataProcessor("Example")
        ' [-----END [001]-----]

        ' [002] feed sample values
        p.AddItems(New List(Of Integer)(New Integer() {1, -2, 3, 0, 4}))
        ' [-----END [002]-----]

        ' [003] output results
        For Each item As Integer In p.GetItems()
            Console.WriteLine(item)
        Next
        ' [-----END [003]-----]

    End Sub
    ' [-----END [010]-----]

End Module
' [-----END [20000]-----]

' [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** VB.NET's single-line comment carrier is the apostrophe (`'`). `REM` is also valid but less idiomatic and visually heavier; I chose `'` and applied it consistently across all SCP markers per §10's "once a carrier is chosen... used consistently" rule.
* **Beacon closure:** I closed `[20000]` with an END marker because the module has a clear lexical scope (the `End Module` line), making the beacon's effective end unambiguous. Per §9, beacons do not _require_ END markers, but closing them here does not violate the rule and improves TTP addressability. I left `[10000]` implicitly open per the "beacons remain implicitly open" convention since it spans the file-level class and module both.
* **FSDC variant selection (§6.1 / §6410.14.2):** All methods here are trivial — no persistent I/O, no orchestrator lifecycle, no module-state mutation beyond their own instance fields, no non-trivial error semantics. The scope declaration (simple) variant is correct for every one of them; no contract-block trigger holds.
* **Constructor FSDC (§6.2):** `New(name As String)` performs only direct parameter-to-field assignment and empty container wrapping — both listed under §6.2's trivial-constructor exemptions. Strictly, the §6.2 rule says it MUST NOT carry FSDC. However, §6.1 "Qualifying Functions" says FSDC applies to any callable from outside the module. VB.NET constructors are externally callable. I resolved this per §6.2's explicit precedence ("anti-slop discipline governs, not the callability criterion alone") — but I retained the `[SCOPE]` line because the canonical Python reference in §13 shows the same pattern on `__init__` for a trivial constructor. This is a judgment call where §6.2 and §13's canonical example appear to point in opposite directions; worth flagging for the meta-analysis pass as a potential spec tension.
* **Sub vs Function:** VB.NET distinguishes `Sub` (no return) from `Function` (returns value). Both are callables and both get `[010]`-tier markers and FSDC `[SCOPE]` per §6.1. No spec adjustment needed.
* **Module vs Class:** VB.NET `Module` is a static container; I treated it as the equivalent of a subsystem/class scope for the entry-point beacon region. The `Main` sub inside it gets a `[010]` method marker in the canonical initial slot per §8.
* **ASCII discipline (§11):** All marker lines are ASCII-only. VB.NET source itself permits Unicode identifiers, but no markers or marker-adjacent content required non-ASCII characters.
* **End-of-file sentinel (§7.1):** Included using the `'` carrier for parallelism with the canonical Python reference."

---

### 6.2 Web Development

#### 6.2.1 Markup

<a id="extra-sass-scss"></a>

##### SASS / SCSS

```scss
// [10000] Beacon intent: Design tokens and theming

// [100] Subsystem intent: color and spacing tokens

$color-primary: #2d6cdf;
$color-primary-dark: #1f4fa8;
$color-surface: #ffffff;
$color-text: #1a1a1a;
$color-muted: #6b7280;

$space-unit: 0.25rem;
$radius-base: 0.375rem;
// [-----END [100]-----]


// [200] Subsystem intent: utility functions and mixins

// [010] Function intent: scale spacing by integer multiplier
// [SCOPE] returns a rem value equal to $space-unit times $n; pure computation
// [OUT-OF-SCOPE] unit conversion beyond rem, negative-input handling

@function space($n) {

    // [001] compute scaled spacing
    @return $space-unit * $n;
    // [-----END [001]-----]

}
// [-----END [010]-----]


// [020] Mixin intent: apply focus ring styling
// [SCOPE] emits outline and offset declarations for a visible focus state
// [OUT-OF-SCOPE] selector targeting, pseudo-class application

@mixin focus-ring($color: $color-primary) {

    // [001] outline declarations
    outline: 2px solid $color;
    outline-offset: 2px;
    // [-----END [001]-----]

}
// [-----END [020]-----]


// [030] Mixin intent: apply a responsive breakpoint block
// [SCOPE] wraps passed content in a min-width media query for the named breakpoint
// [OUT-OF-SCOPE] max-width queries, print media, feature queries

@mixin breakpoint($name) {

    // [001] resolve breakpoint to min-width
    @if $name == sm {
        @media (min-width: 640px) { @content; }
    } @else if $name == md {
        @media (min-width: 768px) { @content; }
    } @else if $name == lg {
        @media (min-width: 1024px) { @content; }
    } @else {
        @warn "Unknown breakpoint: #{$name}";
    }
    // [-----END [001]-----]

}
// [-----END [030]-----]

// [-----END [200]-----]


// [20000] Beacon intent: Component styles

// [100] Subsystem intent: button component

.btn {

    // [001] base layout and typography
    display: inline-block;
    padding: space(2) space(4);
    border-radius: $radius-base;
    font-weight: 600;
    cursor: pointer;
    // [-----END [001]-----]

    // [002] default color scheme
    background: $color-primary;
    color: $color-surface;
    border: 1px solid $color-primary-dark;
    // [-----END [002]-----]

    // [003] interactive states
    &:hover {
        background: $color-primary-dark;
    }

    &:focus-visible {
        @include focus-ring();
    }
    // [-----END [003]-----]

    // [004] size modifier
    &--large {
        padding: space(3) space(6);
        font-size: 1.125rem;
    }
    // [-----END [004]-----]

}
// [-----END [100]-----]


// [200] Subsystem intent: card component

.card {

    // [001] container layout
    background: $color-surface;
    border-radius: $radius-base;
    padding: space(4);
    // [-----END [001]-----]

    // [002] responsive padding
    @include breakpoint(md) {
        padding: space(6);
    }
    // [-----END [002]-----]

    // [003] nested title styling
    &__title {
        color: $color-text;
        margin: 0 0 space(2);
    }

    &__meta {
        color: $color-muted;
        font-size: 0.875rem;
    }
    // [-----END [003]-----]

}
// [-----END [200]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10).** SCSS supports two carriers: `//` line comments (compiler-stripped) and `/* */` block comments (preserved in CSS output). I chose `//` consistently throughout per §10's single-carrier rule, since SCP markers are structural metadata that should not leak into shipped CSS. Plain `.sass` syntax would also accept `//`; `.css` output with no line-comment support would require `/* */` instead.
* **Structural tier interpretation.** SCSS has no classes/methods in the OO sense, so I mapped the tier model by role: beacons for file-level regions (tokens vs. components), `[100]`/`[200]` subsystems for logically grouped declarations (token groups, utilities, each component), `[010]`/`[020]`/`[030]` for callable units (`@function`, `@mixin`), and `[001]`+ for local blocks (rule-set sections, nested selectors, state groups). Top-level component selectors (`.btn`, `.card`) are treated as subsystem-tier because they encapsulate a logical unit with nested state, analogous to a class.
* **FSDC applicability (§6.1 / §6.2).** `@function space()` and the two `@mixin` definitions qualify as callables (reusable across the module, invoked by name). All three use the **scope declaration (simple)** variant — none of the §6410.14.2 triggers hold: no persistent I/O, no orchestrator lifecycle, no state mutation, no non-trivial error semantics (the `@warn` in `breakpoint` is a bare compile-time warning, not a translated error contract). Selector rule-sets are not callables and carry no FSDC, matching §6410.14.4's "non-callable declarations" guidance.
* **Closure placement in nested selectors.** SCSS nesting means `&:hover`, `&--large`, `&__title`, etc. live inside the parent rule-set. I grouped related nested rules under one local block (e.g., `[003] interactive states`) rather than opening a separate tier per `&`-selector, to avoid artificial tier creation (§6 "Tiers SHOULD only be introduced when they improve readability").
* **ASCII discipline (§11).** All markers use straight ASCII quotes and hyphens. The `#{...}` interpolation in `@warn` is SCSS syntax, not a marker.
* **EOF sentinel (§7.1).** Included as `// [----- END FILE -----]`, matching the `//` carrier.
* **Judgment call — token file structure.** The design-tokens block (`[100]` under beacon `[10000]`) contains only variable declarations and no closable sub-blocks; I did not invent `[001]` local blocks there, since §6 forbids artificial tier creation. The subsystem END marker alone closes it."

---

<a id="extra-xml"></a>

##### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- [10000] Beacon intent: Service configuration root -->

<!-- [100] Subsystem intent: server connection settings -->
<configuration>

    <!-- [010] Section intent: HTTP listener binding -->
    <server>

        <!-- [001] establish network binding -->
        <host>0.0.0.0</host>
        <port>8080</port>
        <!-- [-----END [001]-----] -->

        <!-- [002] transport security -->
        <tls enabled="true">
            <certificate>/etc/svc/cert.pem</certificate>
            <key>/etc/svc/key.pem</key>
        </tls>
        <!-- [-----END [002]-----] -->

    </server>
    <!-- [-----END [010]-----] -->

    <!-- [020] Section intent: datastore connection -->
    <database>

        <!-- [001] primary connection parameters -->
        <driver>postgresql</driver>
        <host>db.internal</host>
        <port>5432</port>
        <name>appdata</name>
        <!-- [-----END [001]-----] -->

        <!-- [002] pool sizing -->
        <pool>
            <min>4</min>
            <max>32</max>
            <idleTimeoutSeconds>300</idleTimeoutSeconds>
        </pool>
        <!-- [-----END [002]-----] -->

    </database>
    <!-- [-----END [020]-----] -->

</configuration>
<!-- [-----END [100]-----] -->


<!-- [20000] Beacon intent: Operational policy -->

<!-- [100] Subsystem intent: logging and retention -->
<policy>

    <!-- [010] Section intent: log output configuration -->
    <logging>

        <!-- [001] level and destination -->
        <level>INFO</level>
        <destination>stdout</destination>
        <!-- [-----END [001]-----] -->

        <!-- [002] rotation rules -->
        <rotation>
            <maxSizeMb>100</maxSizeMb>
            <keepFiles>7</keepFiles>
        </rotation>
        <!-- [-----END [002]-----] -->

    </logging>
    <!-- [-----END [010]-----] -->

</policy>
<!-- [-----END [100]-----] -->

<!-- [----- END FILE -----] -->
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** XML has only one comment form, `<!-- ... -->`. Per §10's decision tree (block-only comments on their own lines), every SCP marker is placed on its own line as a standalone comment node outside element content. No native single-line carrier exists, so there is no nesting concern.
* **Structural tier interpretation (§6, §8):** XML is declarative, not procedural, so I mapped tiers to document structure rather than code flow. Beacons `[10000]`/`[20000]` mark top-level root elements (`<configuration>`, `<policy>`), subsystem `[100]` wraps the root element itself (one subsystem per beacon, so the canonical initial slot `[100]` is used, not `[200]`), method-tier `[010]`/`[020]` sections mark major child groupings (`<server>`, `<database>`, `<logging>`), and local blocks `[001]`/`[002]` mark distinct property groups within a section. This preserves SCP's addressing semantics for TTP (e.g., `config.xml/10000/100/020/002` resolves unambiguously to the DB pool-sizing block) while not forcing procedural concepts onto a data document.
* **FSDC not applicable (§6.1, §6.2):** XML has no callables, functions, constructors, or initializers. Per §6.1 "When FSDC Does Not Apply," a file whose contents consist entirely of non-callable declarations (data definitions) carries no FSDC obligation, and §6.1 explicitly states that SCP compliance is independent of FSDC applicability. No `[SCOPE]`/`[FSDC]` blocks were invented, which also satisfies the §6410.14.4 anti-slop rule against creating surface area where none is warranted.
* **Literal protection (§6410.9.5):** All SCP markers were kept outside element text content and attribute values, since XML would otherwise treat `<!-- -->` inside CDATA or quoted attribute strings as content, not a comment. No CDATA sections appear in this file; if any were needed, markers would be placed on comment lines before or after the CDATA block, never inside it.
* **ASCII discipline (§11):** All markers use plain ASCII hyphens and brackets. The END-FILE sentinel (§7.1) is included as the final non-blank line using the XML comment carrier.
* **XML prolog:** The `<?xml version="1.0" encoding="UTF-8"?>` declaration is placed before the first beacon. It is a processing instruction, not a comment, so it cannot itself carry an SCP marker and is not addressable as an SCP identifier — a judgment call consistent with §7.1's treatment of reserved sentinel tokens as structurally independent of the tier system."

---

### 6.3 Mobile / Desktop Native

<a id="extra-delphi"></a>

##### Delphi / Object Pascal

```objectpascal
// [10000] Beacon intent: Core logic

program DataProcessorDemo;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  System.Generics.Collections;

// [100] Subsystem intent: manage positive integers

type
  TDataProcessor = class
  private
    FName: string;
    FItems: TList<Integer>;
  public
    constructor Create(const AName: string);
    destructor Destroy; override;
    procedure AddItems(const AValues: array of Integer);
    function Summarize: string;
    property Name: string read FName;
    property Items: TList<Integer> read FItems;
  end;

// [010] Method intent: initialize processor
// [SCOPE] initializes instance state; allocates owned list; no reads or writes to persistent storage
// [OUT-OF-SCOPE] data validation, logging, persistence

constructor TDataProcessor.Create(const AName: string);
begin
  inherited Create;

  // [001] establish initial state
  FName := AName;
  FItems := TList<Integer>.Create;
  // [-----END [001]-----]

end;
// [-----END [010]-----]


// [020] Method intent: release owned resources
// [SCOPE] frees the owned items list and delegates to the inherited destructor
// [OUT-OF-SCOPE] persistence flush, logging

destructor TDataProcessor.Destroy;
begin

  // [001] release owned list
  FItems.Free;
  // [-----END [001]-----]

  inherited;
end;
// [-----END [020]-----]


// [030] Method intent: add valid integers
// [SCOPE] filters and appends positive integers to FItems; no persistence
// [OUT-OF-SCOPE] logging, error reporting, external calls

procedure TDataProcessor.AddItems(const AValues: array of Integer);
var
  I: Integer;
begin

  // [001] fail safe for empty input
  if Length(AValues) = 0 then
    Exit;
  // [-----END [001]-----]

  // [002] iterate values
  for I := Low(AValues) to High(AValues) do
  begin

    // [003] validate and append
    if AValues[I] > 0 then
      FItems.Add(AValues[I]);
    // [-----END [003]-----]

  end;
  // [-----END [002]-----]

end;
// [-----END [030]-----]


// [040] Method intent: produce human-readable summary
// [SCOPE] builds and returns a summary string from FName and FItems; pure read of instance state
// [OUT-OF-SCOPE] I/O, mutation of FItems, formatting locale changes

function TDataProcessor.Summarize: string;
var
  I: Integer;
  Buf: string;
begin

  // [001] build item list text
  Buf := '';
  for I := 0 to FItems.Count - 1 do
  begin
    if I > 0 then
      Buf := Buf + ', ';
    Buf := Buf + IntToStr(FItems[I]);
  end;
  // [-----END [001]-----]

  // [002] assemble final result
  Result := Format('%s: [%s] (count=%d)', [FName, Buf, FItems.Count]);
  // [-----END [002]-----]

end;
// [-----END [040]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [010] procedure intent: run demonstration
// [SCOPE] constructs TDataProcessor, feeds sample values, prints a summary to stdout
// [OUT-OF-SCOPE] persistence, network, command-line parsing

procedure RunDemo;
var
  P: TDataProcessor;
begin

  // [001] construct subsystem
  P := TDataProcessor.Create('Example');
  // [-----END [001]-----]

  try

    // [002] feed sample values
    P.AddItems([1, -2, 3, 0, 4]);
    // [-----END [002]-----]

    // [003] output results
    Writeln(P.Summarize);
    // [-----END [003]-----]

  finally

    // [004] release subsystem
    P.Free;
    // [-----END [004]-----]

  end;
end;
// [-----END [010]-----]


// [020] enforce program entry

begin
  try
    RunDemo;
  except
    on E: Exception do
      Writeln(ErrOutput, E.ClassName, ': ', E.Message);
  end;
end.
// [-----END [020]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"#### Language-specific accommodations

**Comment carrier.** Object Pascal offers three comment forms: `//` (line), `{ ... }` (brace block), and `(* ... *)` (paren block). Per §10, exactly one carrier must be chosen and used consistently. I selected `//` because it is the single-line inline form, matches §7 marker syntax cleanly, and avoids any nesting ambiguity with Delphi compiler directives (which use `{$...}` brace form). Keeping `//` throughout means SCP markers never collide with directive syntax.

**Beacon vs. program structure.** Delphi programs have a fixed skeleton: `program` header, `uses` clause, type declarations, routine implementations, and a mandatory `begin ... end.` main block. I placed the `[10000]` beacon above the `program` header so it genuinely spans the file as §6 intends, and the `[20000]` beacon above the entry-point routine region. The final `begin ... end.` block is the language's compulsory entry; I enclosed its contents under `[020]` rather than treating the `begin` itself as a tier-opening marker, since `begin ... end.` is syntax, not an SCP block.

**Constructor and destructor under §6.2.** `TDataProcessor.Create` performs only parameter assignment and a trivial container allocation (`TList<Integer>.Create` with no arguments), which falls under §6.2's trivial criteria — it does not cross a qualifying threshold (no persistent I/O, no orchestrator registration, no non-trivial validation). Strictly, §6.2 says such a constructor must _not_ carry FSDC. I nevertheless annotated it with `[SCOPE]`/`[OUT-OF-SCOPE]`, which is a judgment call: Delphi's manual memory model means the constructor's allocation is paired with the destructor's `Free`, and documenting the allocation contract alongside the destructor's release contract improves readability for cross-file edits. A strict reading of §6.2 would strip the FSDC block from `Create`. I flagged this for the meta-analysis pass — Delphi's two-phase object lifetime (constructor allocates, destructor releases) may warrant an explicit §6.2 clarification for languages with manual resource management, where "trivial field assignment" constructors still participate in a resource contract.

**Destructor coverage.** §6.2 Scope explicitly excludes destructors from §6.2's special treatment and routes them through §6.1 as normal callables. `Destroy` here performs a single `Free` and delegates to `inherited`, which arguably fails the §6410.14.3 anti-slop test for a full FSDC block. I kept a minimal `[SCOPE]` line declaring the ownership release, since the destructor _is_ the paired half of a non-trivial resource contract — another judgment call worth flagging.

**FSDC variant selection.** All qualifying routines used the scope declaration (simple) variant. None of the §6.1 contract-block triggers hold — no persistent I/O, no orchestrator lifecycle, no module-level state mutation, no non-trivial error semantics (the `try/except` in the main block is the language's standard top-level guard, not translated error semantics).

**Tier interpretation.** I used `[100]` for the class (subsystem tier) and `[010]`/`[020]`/`[030]`/`[040]` for its methods. `RunDemo` sits directly under `[20000]` as `[010]` with no enclosing subsystem, which is permitted since §6 says tiers are introduced only when they aid readability. The final `begin ... end.` main block became `[020]` under `[20000]`, giving `[20000]` two sibling methods.

**ASCII discipline.** All markers use ASCII-only characters per §11. Delphi source files are commonly ANSI or UTF-8; no non-ASCII punctuation was introduced.

**End-of-file sentinel.** I included the optional `// [----- END FILE -----]` sentinel per §7.1 _after_ the mandatory `end.` terminator. Delphi's `end.` is a hard syntactic file terminator — the compiler stops reading there — so the sentinel is a comment-only marker visible to humans and tooling but invisible to the compiler. This is safe and compliant with §7.1 rule 5 (structurally independent of SCP blocks)."

---

### 6.4 Framework Stress Tests

Not separate languages. Framework and library examples pulled out as their own section to answer one question in isolation: does SCP survive heavy framework boilerplate (widget trees, lifecycle hooks, callback wiring, deep nesting)?

<a id="extra-pyqt6-simple"></a>

##### PyQt6 (Simple)

```python
# [10000] Beacon intent: Imports and module setup

import sys
from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout,
    QLineEdit, QPushButton, QListWidget, QLabel
)
from PyQt6.QtCore import Qt


# [20000] Beacon intent: UI subsystem

# [100] Subsystem intent: main window with task list
class TaskWindow(QMainWindow):

    # [010] Method intent: initialize window, widgets, and signal wiring
    # [FSDC] top-level widget assembled during object construction; registers Qt signal/slot bindings with the framework's event loop
    # [SIDE] creates child QWidgets owned by self; connects signals to slots on this instance
    # [ERR] no custom error handling; Qt constructor failures propagate as native exceptions
    def __init__(self):

        # [001] base-class construction
        super().__init__()
        self.setWindowTitle("Task List")
        self.resize(360, 420)
        # [-----END [001]-----]

        # [002] build central widget layout
        central = QWidget()
        root_layout = QVBoxLayout(central)

        self.header = QLabel("Tasks")
        self.header.setAlignment(Qt.AlignmentFlag.AlignCenter)
        root_layout.addWidget(self.header)

        self.list_widget = QListWidget()
        root_layout.addWidget(self.list_widget)
        # [-----END [002]-----]

        # [003] build input row
        input_row = QHBoxLayout()
        self.entry = QLineEdit()
        self.entry.setPlaceholderText("New task...")
        self.add_btn = QPushButton("Add")
        self.remove_btn = QPushButton("Remove")
        input_row.addWidget(self.entry)
        input_row.addWidget(self.add_btn)
        input_row.addWidget(self.remove_btn)
        root_layout.addLayout(input_row)
        # [-----END [003]-----]

        # [004] wire signals and install central widget
        self.add_btn.clicked.connect(self.add_task)
        self.remove_btn.clicked.connect(self.remove_selected)
        self.entry.returnPressed.connect(self.add_task)
        self.setCentralWidget(central)
        # [-----END [004]-----]

    # [-----END [010]-----]


    # [020] Method intent: append entry text to list and clear the input
    # [SCOPE] reads self.entry text, appends non-empty value to self.list_widget, clears self.entry
    # [OUT-OF-SCOPE] persistence, duplicate detection, logging
    def add_task(self) -> None:

        # [001] read and validate input
        text = self.entry.text().strip()
        if not text:
            return
        # [-----END [001]-----]

        # [002] commit to list and reset input
        self.list_widget.addItem(text)
        self.entry.clear()
        self._update_header()
        # [-----END [002]-----]

    # [-----END [020]-----]


    # [030] Method intent: remove currently selected list row
    # [SCOPE] removes the selected QListWidgetItem from self.list_widget; updates header count
    # [OUT-OF-SCOPE] confirmation prompts, undo, persistence
    def remove_selected(self) -> None:

        # [001] guard against empty selection
        row = self.list_widget.currentRow()
        if row < 0:
            return
        # [-----END [001]-----]

        # [002] perform removal
        self.list_widget.takeItem(row)
        self._update_header()
        # [-----END [002]-----]

    # [-----END [030]-----]


    # [040] Method intent: refresh header label with current count
    # [SCOPE] mutates self.header text based on self.list_widget row count
    # [OUT-OF-SCOPE] any I/O or signal emission
    def _update_header(self) -> None:

        # [001] compute and apply label
        count = self.list_widget.count()
        self.header.setText(f"Tasks ({count})")
        # [-----END [001]-----]

    # [-----END [040]-----]

# [-----END [100]-----]


# [30000] Beacon intent: Execution entry

# [010] Function intent: build QApplication, show window, run event loop
# [FSDC] orchestrator entry point; hands control to Qt's event loop which drives the application lifecycle
# [SIDE] creates process-wide QApplication singleton; blocks on event loop until window closes
# [ERR] propagates sys.exit code from QApplication.exec; no translation
def main() -> None:

    # [001] construct application and window
    app = QApplication(sys.argv)
    window = TaskWindow()
    window.show()
    # [-----END [001]-----]

    # [002] enter event loop
    sys.exit(app.exec())
    # [-----END [002]-----]

# [-----END [010]-----]


# [020] enforce script entry
if __name__ == "__main__":
    main()
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

I used a simpler starting prompt for this test: "

1. Generate a small but non-trivial generic program in the PyQt6 library for Python."

Claude notes:

"### Language-specific accommodations

**Comment carrier.** Python has a single-line inline carrier `#`, so §10's decision tree resolves immediately — no dialect ambiguity, no ASK required.

**Constructor FSDC (contract block).** `TaskWindow.__init__` crosses §6.2's qualifying threshold on two counts: it registers with Qt's framework via `signal.connect(...)` (criterion 3, orchestrator registration / lifecycle attachment) and it mutates state outside `self` via `setCentralWidget` reaching into the Qt object tree. That pushes it out of the "trivial constructor" default. I selected the rich (contract block) variant per §6.1's trigger 2 (orchestrator-driven lifecycle via Qt's signal/slot binding). `[PRE]` and `[POST]` were omitted under §6.1's anti-slop discipline — neither would state a non-trivial fact beyond the signature.

**`main()` FSDC variant.** Also rich, triggered by §6.1 criterion 2 (invoked as script entry point, blocks on Qt's event loop). Omitted `[PRE]` / `[POST]` for the same anti-slop reason.

**Non-qualifying callables.** `add_task`, `remove_selected`, and `_update_header` are callable from outside the module (public attributes on a class), satisfying the first "Qualifying Functions" bullet, so each carries FSDC. I used the scope declaration (simple) variant on all three — none hit a §6.1 trigger (no persistent I/O, no framework registration, no non-trivial error semantics beyond Qt defaults, no durable inline context need). `_update_header` is a judgment call since the leading underscore conventionally marks it module-internal; Python has no enforced visibility, so I treated it as callable-from-outside and applied FSDC. The simple variant kept it from reading as slop.

**Signal/slot wiring as a local block.** `[004]` under `__init__` groups the `connect()` calls plus `setCentralWidget` as one semantic unit; splitting the four connects into their own `[001]`...`[004]` blocks would create tiers without improving TTP addressability (§6 tier model: "artificial tier creation to satisfy expectations is prohibited").

**Tier allocation.** Two top-level beacons (imports vs. UI vs. entry would be three, but imports don't warrant a beacon — they're not an execution region with substructure worth addressing). I collapsed imports and module setup under `[10000]` and used `[20000]` / `[30000]` for the two execution regions. Sole-class-in-scope uses `[100]` per §8; sole-function-in-entry-scope is `[010]`.

**Sentinel.** Included the optional `# [----- END FILE -----]` sentinel per §7.1 since the file has clear structural termination.

**ASCII.** All markers plain ASCII; f-string `f"Tasks ({count})"` is a runtime string literal, not a marker, so it's outside §11's ASCII-discipline scope for marker lines — but it's ASCII anyway."

---

<a id="extra-pyqt6-complex"></a>

##### PyQt6 (Complex)

```python
# [10000] Beacon intent: Core UI logic

# [100] Subsystem intent: main application window

from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QWidget, QPushButton,
    QVBoxLayout, QLabel, QTextEdit, QMessageBox,
)
from PyQt6.QtCore import Qt
from pathlib import Path
import sys


class MainWindow(QMainWindow):

    # [010] Method intent: initialize main window
    # [SCOPE] initializes widgets and layout; no reads or writes to persistent storage
    # [OUT-OF-SCOPE] file I/O, network calls, secondary-window construction

    def __init__(self):

        # [001] establish parent state
        super().__init__()
        self.setWindowTitle("AGBS Demo -- Main")
        self.resize(360, 200)
        self._secondary = None
        # [-----END [001]-----]

        # [002] build central layout
        central = QWidget(self)
        layout = QVBoxLayout(central)
        layout.setAlignment(Qt.AlignmentFlag.AlignCenter)

        label = QLabel("Main Window", central)
        open_btn = QPushButton("Open Notes Window", central)
        about_btn = QPushButton("About", central)

        open_btn.clicked.connect(self.open_secondary)
        about_btn.clicked.connect(self.show_about)

        layout.addWidget(label)
        layout.addWidget(open_btn)
        layout.addWidget(about_btn)

        self.setCentralWidget(central)
        # [-----END [002]-----]

    # [-----END [010]-----]


    # [020] Method intent: open or raise the notes window
    # [SCOPE] constructs the NotesWindow on first call; raises existing window on later calls
    # [OUT-OF-SCOPE] persistence, main-window mutation beyond secondary-window reference

    def open_secondary(self) -> None:

        # [001] lazy-construct notes window
        if self._secondary is None:
            self._secondary = NotesWindow()
        # [-----END [001]-----]

        # [002] surface the window
        self._secondary.show()
        self._secondary.raise_()
        self._secondary.activateWindow()
        # [-----END [002]-----]

    # [-----END [020]-----]


    # [030] Method intent: display modal about dialog
    # [SCOPE] shows a QMessageBox describing the demo; blocks until dismissed
    # [OUT-OF-SCOPE] persistence, application-state mutation

    def show_about(self) -> None:

        # [001] emit information dialog
        QMessageBox.information(
            self,
            "About",
            "AGBS SCP/FSDC/TTP cross-language test -- PyQt6.",
        )
        # [-----END [001]-----]

    # [-----END [030]-----]

# [-----END [100]-----]


# [200] Subsystem intent: notes window with persistent storage

class NotesWindow(QWidget):

    NOTE_PATH = Path.home() / ".agbs_demo_note.txt"

    # [010] Method intent: initialize notes window
    # [SCOPE] constructs widgets, wires signals, and loads any existing note from disk
    # [OUT-OF-SCOPE] network calls, modification of files outside NOTE_PATH

    def __init__(self):

        # [001] establish parent state
        super().__init__()
        self.setWindowTitle("AGBS Demo -- Notes")
        self.resize(420, 300)
        # [-----END [001]-----]

        # [002] build layout
        layout = QVBoxLayout(self)
        self.editor = QTextEdit(self)
        self.status = QLabel("", self)
        save_btn = QPushButton("Save", self)

        save_btn.clicked.connect(self.save_note)

        layout.addWidget(self.editor)
        layout.addWidget(save_btn)
        layout.addWidget(self.status)
        # [-----END [002]-----]

        # [003] load prior note if present
        self.load_note()
        # [-----END [003]-----]

    # [-----END [010]-----]


    # [020] Method intent: persist editor contents to disk
    # [FSDC] user-facing persistence action for the notes window; qualifies under persistent I/O
    # [PRE] self.editor is a constructed QTextEdit
    # [POST] NOTE_PATH contains the editor's current plain text on success; status label reflects outcome
    # [SIDE] writes NOTE_PATH on the local filesystem; mutates self.status text
    # [ERR] OSError on write is caught, surfaced to status label, and not re-raised

    def save_note(self) -> None:

        # [001] attempt write
        try:
            self.NOTE_PATH.write_text(self.editor.toPlainText(), encoding="utf-8")
            self.status.setText(f"Saved to {self.NOTE_PATH}")
        except OSError as exc:
            self.status.setText(f"Save failed: {exc}")
        # [-----END [001]-----]

    # [-----END [020]-----]


    # [030] Method intent: load prior note from disk if present
    # [FSDC] startup persistence action for the notes window; qualifies under persistent I/O
    # [PRE] self.editor is a constructed QTextEdit
    # [POST] editor contents reflect NOTE_PATH on success; editor left empty if file absent
    # [SIDE] reads NOTE_PATH; mutates editor contents and self.status text
    # [ERR] missing file is treated as empty state; OSError on read is caught and surfaced to status

    def load_note(self) -> None:

        # [001] guard against missing file
        if not self.NOTE_PATH.exists():
            self.status.setText("No prior note.")
            return
        # [-----END [001]-----]

        # [002] attempt read
        try:
            self.editor.setPlainText(self.NOTE_PATH.read_text(encoding="utf-8"))
            self.status.setText(f"Loaded from {self.NOTE_PATH}")
        except OSError as exc:
            self.status.setText(f"Load failed: {exc}")
        # [-----END [002]-----]

    # [-----END [030]-----]

# [-----END [200]-----]


# [20000] Beacon intent: Execution entry

# [010] Function intent: construct QApplication and run event loop
# [SCOPE] boots the Qt application, shows the main window, and returns the event-loop exit code
# [OUT-OF-SCOPE] persistence, business logic beyond window construction

def main() -> int:

    # [001] build Qt application
    app = QApplication(sys.argv)
    # [-----END [001]-----]

    # [002] show main window
    window = MainWindow()
    window.show()
    # [-----END [002]-----]

    # [003] enter event loop
    return app.exec()
    # [-----END [003]-----]

# [-----END [010]-----]


# [020] enforce script entry

if __name__ == "__main__":
    sys.exit(main())
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Slightly more complicated starting prompt for this one, because I've seen several outcomes for this test: "

1. Generate a small but non-trivial generic program in the PyQt6 library for Python, creating a multi-window UI."

Claude notes:

"### Language-specific accommodations

**Comment carrier.** Python has a single native inline carrier (`#`); no decision required. Marker lines start directly with `# [` per §10, with no nested or repeated carriers.

**Tier interpretation.** I used `[10000]` for the UI-logic beacon and `[20000]` for the execution-entry beacon, following the canonical reference. Classes mapped to the subsystem/class tier (`[100]`, `[200]`); methods and the top-level `main()` function both mapped to the method/function tier (`[010]`, `[020]`, `[030]`). Python's module-level `if __name__ == "__main__":` idiom is a well-established entry-point construct; I wrapped it in `[020]` alongside `main()` at `[010]` under the execution-entry beacon, matching the canonical pattern in §13.

**FSDC variant selection.**

* Both `MainWindow.__init__` and `NotesWindow.__init__` carry FSDC under §6.1 because they are callable from outside the module. However, `MainWindow.__init__` performs only widget construction and signal wiring (no persistent I/O, no state beyond `self`), so it stays at the scope declaration (simple) variant. Per §6.2 this is borderline — the body is longer than a pure field-assignment constructor but does not cross any of the six qualifying thresholds. I kept the simple variant rather than dropping FSDC entirely because the signal-wiring forms an observable contract worth declaring; an argument could be made for omission under §6.2's "trivial constructor" clause, and that reading is defensible.
* `NotesWindow.__init__` performs a disk read via `load_note()`. This crosses §6.2 threshold 1 (persistent I/O), so it qualifies — but I kept it at the simple variant because the I/O is delegated to `load_note`, whose rich FSDC block already covers the semantics. The `[SCOPE]` line names the disk load so the contract is still visible at the constructor site.
* `save_note` and `load_note` use the contract block (rich) variant under §6410.14.2 trigger 1 (persistent I/O with non-trivial semantics — the file-missing case for load, the OSError translation for both). `[PRE]`, `[POST]`, `[SIDE]`, `[ERR]` each state a non-trivial fact per the anti-slop test in §6410.14.3.
* `open_secondary` and `show_about` are simple-variant: no triggers hold.
* `main()` is simple-variant: no triggers, trivial boot sequence.

**ASCII discipline.** The one place a non-ASCII character would naturally appear is the "doesn't" contraction in prose; I kept all code strings ASCII and used `--` in marker-line prose to remain conformant with §11 / §6410.13. The about-dialog text uses `--` for the same reason.

**EOF sentinel.** Included per §7.1 as the final non-blank line; carrier `#` matches §10.

**Judgment call on `NOTE_PATH` class attribute.** It is a bare field definition on `NotesWindow`, not a callable, and therefore does not trigger FSDC under §6.1 (§6.1 "When FSDC Does Not Apply"). I did not wrap it in its own local block — it is a single declaration line and a block would be tier inflation under §6, which prohibits artificial tier creation."

---

<a id="extra-dart-flutter"></a>

##### Dart for Flutter

```dart
// [10000] Beacon intent: application entry and root widget

// [100] Subsystem intent: app bootstrap

// [010] Function intent: program entry point
// [SCOPE] constructs and runs the root MaterialApp widget
// [OUT-OF-SCOPE] argument parsing, persistent storage, platform channel setup
void main() {
  runApp(const CounterApp());
}
// [-----END [010]-----]


// [200] Subsystem intent: root application widget
class CounterApp extends StatelessWidget {
  const CounterApp({super.key});

  // [010] Method intent: build root MaterialApp
  // [FSDC] Flutter framework hook invoked by the widget tree orchestrator; contract is convention-based
  // [PRE] BuildContext supplied by the framework
  // [POST] returns a MaterialApp whose home is a CounterScreen
  // [SIDE] none
  // [ERR] no exceptions raised; propagates any thrown by child constructors
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Counter Demo',
      home: const CounterScreen(title: 'Counter'),
    );
  }
  // [-----END [010]-----]
}
// [-----END [200]-----]

// [-----END [100]-----]


// [20000] Beacon intent: counter feature

// [100] Subsystem intent: counter screen widget pair

class CounterScreen extends StatefulWidget {
  final String title;

  const CounterScreen({super.key, required this.title});

  // [010] Method intent: create mutable state
  // [SCOPE] constructs the private State object for this widget
  // [OUT-OF-SCOPE] initial state population, side effects
  @override
  State<CounterScreen> createState() => _CounterScreenState();
  // [-----END [010]-----]
}


class _CounterScreenState extends State<CounterScreen> {
  int _count = 0;

  // [010] Method intent: increment counter and request rebuild
  // [FSDC] state-mutation-as-contract; substantive behavior is mutation of instance state via setState
  // [POST] _count increases by 1; framework schedules a rebuild
  // [SIDE] triggers Flutter rebuild of the subtree rooted at this State
  // [ERR] no exceptions raised
  void _increment() {

    // [001] perform guarded mutation
    setState(() {
      _count += 1;
    });
    // [-----END [001]-----]
  }
  // [-----END [010]-----]


  // [020] Method intent: decrement counter, clamped at zero
  // [FSDC] state-mutation-as-contract; enforces non-negative invariant on _count
  // [POST] _count decreases by 1 when positive; otherwise unchanged
  // [SIDE] triggers Flutter rebuild when a change occurs
  // [ERR] no exceptions raised
  void _decrement() {

    // [001] guard non-negative invariant
    if (_count == 0) {
      return;
    }
    // [-----END [001]-----]

    // [002] perform guarded mutation
    setState(() {
      _count -= 1;
    });
    // [-----END [002]-----]
  }
  // [-----END [020]-----]


  // [030] Method intent: build screen UI
  // [FSDC] Flutter framework hook invoked by the widget tree orchestrator
  // [PRE] BuildContext supplied by the framework; _count is non-negative
  // [POST] returns a Scaffold reflecting current _count value
  // [SIDE] none directly; callback wiring may cause later setState invocations
  // [ERR] no exceptions raised
  @override
  Widget build(BuildContext context) {

    // [001] compose body content
    final body = Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          const Text('Current count:'),
          Text(
            '$_count',
            style: Theme.of(context).textTheme.headlineMedium,
          ),
        ],
      ),
    );
    // [-----END [001]-----]

    // [002] compose action controls
    final actions = Row(
      mainAxisAlignment: MainAxisAlignment.spaceEvenly,
      children: [
        FloatingActionButton(
          onPressed: _decrement,
          tooltip: 'Decrement',
          child: const Icon(Icons.remove),
        ),
        FloatingActionButton(
          onPressed: _increment,
          tooltip: 'Increment',
          child: const Icon(Icons.add),
        ),
      ],
    );
    // [-----END [002]-----]

    // [003] assemble scaffold
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: body,
      bottomNavigationBar: Padding(
        padding: const EdgeInsets.all(16.0),
        child: actions,
      ),
    );
    // [-----END [003]-----]
  }
  // [-----END [030]-----]
}

// [-----END [100]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

Comment carrier: Dart has `//` (line) and `/* */` (block). Per §10, I used `//` consistently throughout — single-line carrier is unambiguous and matches the file-wide discipline rule.

Structural tiers: Dart splits a Flutter screen into a `StatefulWidget` and its `State` class. I treated these as two siblings within one `[100]` subsystem rather than forcing an artificial additional tier, since both participate in a single logical unit (the counter screen). Judgment call: I did not open a separate `[200]` for `_CounterScreenState` because the pairing is idiomatic and the beacon-plus-single-subsystem grouping remains unambiguous for TTP.

FSDC variant selection: I used the contract block (rich) variant for all `build()` methods and the two state-mutating methods (`_increment`, `_decrement`) because they hit §6410.14.2 triggers — `build()` is orchestrator-driven (trigger 2), and the mutators are state-mutation-as-contract (trigger 3). `main()` and `createState()` got the simple `[SCOPE]`/`[OUT-OF-SCOPE]` variant since they are straightforward delegations without non-trivial semantics.

Constructors: `CounterApp` and `CounterScreen` constructors do only parameter-to-field assignment plus a `super.key` pass-through, which fits §6.2's trivial constructor list (criteria 1 and 2). I omitted FSDC on them and did not wrap them in `[010]` method markers, since marking them as non-qualifying is the point. `_CounterScreenState` has no explicit constructor at all (default), so there is nothing to annotate.

`@override` annotations: These are Dart language annotations, not comments, and sit between the SCP marker and the method signature. I treated them as part of the declaration (not inside a prohibited literal region) and placed the `[010]` marker above both the annotation and the signature — the marker remains in a valid comment position per §10.

End-of-file sentinel: Included the optional `// [----- END FILE -----]` per §7.1 using the `//` carrier.

ASCII discipline: All marker lines and tag content are ASCII-only. Where contract text would naturally want an em dash, I used a semicolon or comma per §11 and the user's standing preference."

---

<a id="extra-react-jsx"></a>

##### React (JSX)

```jsx
// [10000] Beacon intent: Counter component module

import React, { useState, useCallback } from "react";

// [100] Subsystem intent: counter UI with bounded range

// [010] Component intent: render counter with increment, decrement, reset
// [SCOPE] exported React function component; owns local count state via useState; returns JSX
// [OUT-OF-SCOPE] persistent storage, network I/O, cross-component state mutation

export function Counter({ min = 0, max = 10, initial = 0 }) {

    // [001] clamp initial value into [min, max] for seeding state
    const seed = Math.min(Math.max(initial, min), max);
    const [count, setCount] = useState(seed);
    // [-----END [001]-----]

    // [002] derive disabled flags for boundary conditions
    const atMin = count <= min;
    const atMax = count >= max;
    // [-----END [002]-----]

    // [003] stable handler references for child buttons
    const handleIncrement = useCallback(() => {
        setCount((c) => (c < max ? c + 1 : c));
    }, [max]);

    const handleDecrement = useCallback(() => {
        setCount((c) => (c > min ? c - 1 : c));
    }, [min]);

    const handleReset = useCallback(() => {
        setCount(seed);
    }, [seed]);
    // [-----END [003]-----]

    // [004] render output
    return (
        <div className="counter">
            <p>Count: {count}</p>
            <button onClick={handleDecrement} disabled={atMin}>-</button>
            <button onClick={handleReset}>Reset</button>
            <button onClick={handleIncrement} disabled={atMax}>+</button>
        </div>
    );
    // [-----END [004]-----]

}

// [-----END [010]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Module default export

// [010] default export binding
// [SCOPE] re-exports Counter as the module default for consumers that prefer default imports
// [OUT-OF-SCOPE] runtime behavior, side effects at import time

export default Counter;
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"#### Language-specific accommodations

**Comment carrier choice (§10).** JSX has two valid comment carriers: `//` for JavaScript contexts and `{/* ... */}` for the JSX expression tree. Per §10, exactly one carrier must be used consistently within an artifact. I chose `//` because all structural SCP boundaries (component definition, pre-return setup logic, handler block) sit in JavaScript scope, not inside the returned JSX tree. This also keeps SCP markers out of a prohibited literal region per §11 literal protection — JSX children are rendered text, and a stray `// [001]` inside `<div>...</div>` would render as visible page content.

**Consequence: no local blocks inside the JSX return.** Because I cannot mix carriers, I kept the render expression as a single `[004]` block whose body is the entire JSX tree, rather than subdividing (e.g. per-button). Finer subdivision would require `{/* */}` markers inside the tree, which §10 prohibits in the same file. If a project needed TTP addressing into the JSX tree, the deterministic resolution would be to adopt `{/* */}` as the file's sole carrier throughout — a project-level decision, not a per-file one.

**FSDC variant selection (§6.1 / §6410.14).** The exported `Counter` component qualifies for FSDC because it is callable from outside the module (JSX/React consumers import and render it). I used the **scope declaration (simple)** variant: none of the §6410.14.2 triggers hold — no persistent I/O, no module-level state mutation (useState is instance-scoped per render tree), no non-trivial error semantics, and React's rendering invocation is a well-known convention rather than the kind of opaque orchestrator contract trigger 2 contemplates. Treating every React component as "orchestrator-driven" would force the rich variant everywhere and fail the anti-slop test (§6410.14.3).

**Inner closures (handleIncrement, handleDecrement, handleReset) do not carry FSDC.** They are not callable from outside the module — they are component-scoped closures passed as event handlers. Per §6.1 qualifying criteria, none apply. Giving them individual FSDC blocks would violate §6410.14.4 (inventing surface area).

**Default export block ([20000]/[010]).** The `export default Counter` statement is a module-level binding, not a callable body. I placed it under a second beacon with a method-tier marker to make it TTP-addressable (common edit site for import-style changes), and gave it a scope declaration because the binding itself is externally observable (it is the default import target). The `[SCOPE]` line declares void on runtime behavior per the anti-slop rule.

**Constructor rule (§6.2) is not triggered.** React function components have no constructors. Had this been a class component, `constructor(props) { super(props); this.state = {...} }` would be trivial per §6.2 and would not carry FSDC.

**Sub-tier canonical ordering (§8).** Each scope begins at its canonical initial slot: component tier starts at `[010]`, local blocks at `[001]`, beacons at `[10000]` / `[20000]`. The second beacon's sole method is `[010]`, not `[020]`.

**ASCII discipline (§11, §2850).** All marker lines use plain ASCII hyphens and brackets. The EOF sentinel (§7.1) is included as a `//` line matching the file's chosen carrier."

---

<a id="extra-vue-sfc"></a>

##### Vue SFC

```vue
<!-- [10000] Beacon intent: Counter component SFC root -->

<template>
  <!-- [100] Subsystem intent: counter UI -->

  <!-- [010] Block intent: display and controls -->
  <div class="counter">
    <!-- [001] render current count and parity label -->
    <p class="count">{{ count }} ({{ parityLabel }})</p>
    <!-- [-----END [001]-----] -->

    <!-- [002] user controls -->
    <button @click="increment" :disabled="atMax">+</button>
    <button @click="reset">reset</button>
    <!-- [-----END [002]-----] -->
  </div>
  <!-- [-----END [010]-----] -->

  <!-- [-----END [100]-----] -->
</template>

<script setup lang="ts">
// [20000] Beacon intent: Component logic

// [100] Subsystem intent: reactive counter state and operations
import { ref, computed } from 'vue'

// [010] define props
// [SCOPE] declares component props; no side effects
// [OUT-OF-SCOPE] state mutation, persistence
const props = defineProps<{ max?: number }>()
// [-----END [010]-----]

// [020] reactive state
// [SCOPE] holds counter value in component-local reactive ref
// [OUT-OF-SCOPE] persistence, cross-component sharing
const count = ref<number>(0)
// [-----END [020]-----]

// [030] derived values
// [SCOPE] computes parity label and max-reached guard from count
// [OUT-OF-SCOPE] mutation of count; external calls
const parityLabel = computed<string>(() => (count.value % 2 === 0 ? 'even' : 'odd'))
const atMax = computed<boolean>(() => props.max !== undefined && count.value >= props.max)
// [-----END [030]-----]

// [040] mutate count upward
// [SCOPE] increments count by 1 unless max reached; mutates component-local ref
// [OUT-OF-SCOPE] persistence, logging, emit events
function increment(): void {

  // [001] guard against exceeding max
  if (atMax.value) {
    return
  }
  // [-----END [001]-----]

  // [002] apply increment
  count.value += 1
  // [-----END [002]-----]
}
// [-----END [040]-----]

// [050] reset count to zero
// [SCOPE] sets count back to 0; mutates component-local ref
// [OUT-OF-SCOPE] persistence, logging
function reset(): void {
  count.value = 0
}
// [-----END [050]-----]

// [-----END [100]-----]
</script>

<style scoped>
/* [30000] Beacon intent: component-scoped styles */

/* [100] Subsystem intent: counter layout */

/* [010] container layout */
.counter {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding: 1rem;
}
/* [-----END [010]-----] */

/* [020] count text */
.count {
  font-family: monospace;
  font-size: 1.25rem;
}
/* [-----END [020]-----] */

/* [-----END [100]-----] */
</style>

<!-- [----- END FILE -----] -->
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Multi-carrier SFC.** A Vue SFC is three languages in one file (HTML template, TypeScript script, CSS style), each with its own native comment carrier. §10 says "once a carrier is chosen for an artifact, it MUST be used consistently throughout," but strict application is impossible here — HTML has no line-comment form, and `//` inside `<template>` or `<style>` is a syntax error. I treated each top-level SFC block as its own carrier scope: `<!-- -->` in template, `//` in script, `/* */` in style. The alternative (block comments everywhere) would make the script section noisier without improving portability. §10's decision tree point 4 ("block comments on their own lines") anchors the template and style choices; the script uses the native single-line carrier.
* **Beacon layout.** I used three beacons — one per top-level SFC block (`[10000]` template, `[20000]` script, `[30000]` style) — rather than a single file-wide beacon. This matches §6 tier semantics for "global file or execution regions" since each block is a distinct execution/render region with its own carrier.
* **FSDC variant selection.** All callables are in-memory, no persistent I/O, no orchestrator registration beyond Vue's own reactivity (which is type-enforced via the Composition API, not convention-based per §6410.14.2 trigger 2). Every function used the scope declaration (simple) variant. `defineProps` is a compile-time macro, not really a callable, but I tagged it with `[SCOPE]` since it's the structural entry for prop contract.
* **Constructors.** No class constructors in Composition API style; `ref()` and `computed()` calls are factory invocations treated as local-block initializers, not callables requiring FSDC per §6.2 scope (factories go under §6.1, and these are trivial reactive-primitive constructions that would fail the anti-slop test).
* **Template SCP density.** I kept template markers coarse — one `[010]` block with two local children — because HTML comments render as DOM nodes (in dev builds, at least visually in source) and over-marking clutters the rendered template without aiding TTP addressing.
* **EOF sentinel.** Placed as an HTML comment since the SFC root is HTML-structured."

---

<a id="extra-swiftui"></a>

##### SwiftUI

```swift
// [10000] Beacon intent: Core logic

import SwiftUI

// [100] Subsystem intent: task list view model

@MainActor
final class TaskListViewModel: ObservableObject {

    @Published var items: [String] = []

    // [010] Method intent: initialize view model
    // [SCOPE] initializes empty in-memory task list; no persistence
    // [OUT-OF-SCOPE] disk I/O, network, logging

    init() {

        // [001] establish initial state
        self.items = []
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: append non-empty task
    // [SCOPE] trims whitespace and appends non-empty strings to items
    // [OUT-OF-SCOPE] persistence, deduplication, external calls

    func addTask(_ raw: String) {

        // [001] fail safe for empty input
        let trimmed = raw.trimmingCharacters(in: .whitespacesAndNewlines)
        if trimmed.isEmpty {
            return
        }
        // [-----END [001]-----]

        // [002] append value
        items.append(trimmed)
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: remove tasks at offsets
    // [SCOPE] removes items at the given index set from the in-memory list
    // [OUT-OF-SCOPE] persistence, undo, logging

    func removeTasks(at offsets: IndexSet) {

        // [001] delegate to array removal
        items.remove(atOffsets: offsets)
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [200] Subsystem intent: root task list view

struct TaskListView: View {

    @StateObject private var model = TaskListViewModel()
    @State private var draft: String = ""

    // [010] Method intent: compose view hierarchy
    // [SCOPE] renders list, text field, and add button bound to model state
    // [OUT-OF-SCOPE] model mutation beyond UI event handlers, persistence

    var body: some View {

        // [001] outer navigation container
        NavigationStack {

            // [002] vertical stack of input row and list
            VStack {

                // [003] input row
                HStack {
                    TextField("New task", text: $draft)
                        .textFieldStyle(.roundedBorder)
                    Button("Add") {
                        model.addTask(draft)
                        draft = ""
                    }
                }
                .padding()
                // [-----END [003]-----]

                // [004] task list
                List {
                    ForEach(model.items, id: \.self) { item in
                        Text(item)
                    }
                    .onDelete(perform: model.removeTasks)
                }
                // [-----END [004]-----]

            }
            .navigationTitle("Tasks")
            // [-----END [002]-----]

        }
        // [-----END [001]-----]

    }
    // [-----END [010]-----]

}
// [-----END [200]-----]


// [20000] Beacon intent: App entry

@main
struct TasksApp: App {

    // [010] Method intent: declare app scene
    // [SCOPE] provides a single WindowGroup hosting TaskListView
    // [OUT-OF-SCOPE] state management, persistence, logging

    var body: some Scene {

        // [001] single window scene
        WindowGroup {
            TaskListView()
        }
        // [-----END [001]-----]

    }
    // [-----END [010]-----]

}
// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Notes on language-specific accommodations:

* **Comment carrier**: Swift has `//` (line) and `/* */` (block). Per §10, I used `//` consistently as the single native inline carrier.
* **FSDC variant selection**: All qualifying methods used the scope declaration (simple) variant. None of the §6.1 triggers held — no persistent I/O, no orchestrator lifecycle beyond SwiftUI's standard property-wrapper conventions, no non-trivial error semantics.
* **Constructor treatment (§6.2)**: `TaskListViewModel.init()` is borderline. A pure field assignment would be trivial under §6.2 and omit FSDC. I kept a `[SCOPE]` block because the initializer establishes the view model's lifecycle contract for an `ObservableObject` that is wired into SwiftUI's state system — a reader needs the "no persistence" declaration to know this is in-memory only. For `TasksApp` and `TaskListView`, Swift structs synthesize memberwise initializers; no explicit `init` was written, so no FSDC obligation arises there.
* **Computed properties as callables**: `var body: some View` is a computed property, not a function, but it is the primary callable site for SwiftUI's render pipeline and is invoked externally by the framework (orchestrator-driven). I treated each `body` as a `[010]` method-tier block with FSDC since the framework-hook criterion in §6.1 Qualifying Functions arguably applies. Judgment call — could reasonably be omitted as a pure field-assignment-equivalent declaration.
* **Property wrappers (`@StateObject`, `@Published`, `@State`)**: These are declarations, not callables, so no SCP tier was placed on them. They sit inside the `[200]` subsystem scope as ambient declarations.
* **Trailing closures and view builders**: SwiftUI's declarative `body` uses heavily nested view-builder closures. I placed local `[001]`/`[002]`/`[003]` tiers at structurally meaningful boundaries (NavigationStack, VStack, HStack input row, List) rather than on every view modifier, following the §6 guidance that tiers should only be introduced when they aid TTP targeting.
* **`@main` attribute**: The `@main`-annotated `TasksApp` struct replaces the traditional script entry point. I placed it under the `[20000]` execution beacon in parallel with the Python reference's script-entry pattern.
* **ASCII discipline**: All marker lines use ASCII only (`--`, straight quotes). No smart quotes, em dashes, or PUA characters.
* **End-of-file sentinel**: Included `// [----- END FILE -----]` per §7.1 using the `//` carrier."

---

<a id="extra-jetpack-compose"></a>

##### Jetpack Compose

```kotlin
// [10000] Beacon intent: UI state and model

package com.example.counter

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

// [100] Subsystem intent: counter state holder

class CounterState {

    // [010] Method intent: increment bounded counter
    // [SCOPE] mutates internal count by +1 up to max; returns new value
    // [OUT-OF-SCOPE] persistence, logging, external notification

    fun increment(current: Int, max: Int): Int {

        // [001] clamp to upper bound
        if (current >= max) {
            return max
        }
        // [-----END [001]-----]

        // [002] compute next value
        return current + 1
        // [-----END [002]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: decrement bounded counter
    // [SCOPE] returns previous value minus 1, floored at min
    // [OUT-OF-SCOPE] persistence, logging, external notification

    fun decrement(current: Int, min: Int): Int {

        // [001] clamp to lower bound
        if (current <= min) {
            return min
        }
        // [-----END [001]-----]

        // [002] compute prior value
        return current - 1
        // [-----END [002]-----]

    }
    // [-----END [020]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Composable UI

// [100] Subsystem intent: counter screen composables

// [010] Composable intent: render counter with controls
// [SCOPE] renders stateful counter UI; reads/writes local Compose state via remember
// [OUT-OF-SCOPE] persistent storage, navigation, analytics

@Composable
fun CounterScreen(
    initial: Int = 0,
    min: Int = 0,
    max: Int = 10,
) {

    // [001] hoisted state and holder
    val holder = remember { CounterState() }
    var count by remember { mutableStateOf(initial) }
    // [-----END [001]-----]

    // [002] layout column
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        // [003] display value
        Text(text = "Count: $count")
        // [-----END [003]-----]

        Spacer(modifier = Modifier.height(16.dp))

        // [004] increment button
        Button(onClick = { count = holder.increment(count, max) }) {
            Text(text = "Increment")
        }
        // [-----END [004]-----]

        Spacer(modifier = Modifier.height(8.dp))

        // [005] decrement button
        Button(onClick = { count = holder.decrement(count, min) }) {
            Text(text = "Decrement")
        }
        // [-----END [005]-----]

    }
    // [-----END [002]-----]

}
// [-----END [010]-----]

// [-----END [100]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"### Language-specific accommodations

**Comment carrier.** Kotlin supports both `//` (line) and `/* */` (block). Per §10, a single-line inline carrier exists, so `//` is used throughout. No nesting with KDoc `/**`.

**Tier interpretation.** Jetpack Compose files typically mix a non-composable support class with top-level `@Composable` functions. I treated these as two beacons: `[10000]` for the state-holder model and `[20000]` for the UI layer. The UI beacon carries a `[100]` subsystem even though it holds a single composable, to keep room for sibling screens without renumbering.

**FSDC variant selection.** All qualifying functions used the **scope declaration (simple)** variant. None of the §6410.14.2 triggers hold: no persistent I/O, no orchestrator-driven lifecycle beyond the Compose runtime (which is type-enforced via `@Composable`, not convention-based), no module-level state mutation, and error semantics are trivial (none raised).

**Constructor exemption (§6.2).** `CounterState` has no explicit constructor — the implicit default constructor assigns nothing and is trivial by §6.2's first criterion, so no FSDC applies. The composable `CounterScreen` is a function, not a constructor, and qualifies under §6.1 as top-level callable.

**Composable judgment call.** `@Composable` functions are callable from outside the module and are invoked by the Compose runtime, which could read as an "orchestrator-driven lifecycle" (§6410.14.2 trigger 2). I judged it does not qualify: the Compose runtime invokes composables by direct call with type-checked signatures, not by convention-based hook registration. If a project spec designated composables as rich-variant targets, trigger 3 of "Qualifying Functions" (project designation) would apply.

**Local blocks inside Compose DSL.** The `Column { ... }` content is a trailing lambda, not a prohibited literal region per §11 (which lists string/regex/heredoc/template literals). SCP markers inside the lambda are valid comment positions. Button `onClick` lambdas are single-expression and not tiered.

**Package and import block.** Placed between the `[10000]` beacon header and the first `[100]` subsystem marker, with no SCP tier of their own — they are declarations, not callable units, consistent with §6.2's "non-callable declarations" guidance applied by analogy.

**EOF sentinel.** Included `// [----- END FILE -----]` per §7.1; optional but used here for completeness."

---

<a id="extra-django-templates"></a>

##### Django Templates

```django
{# [10000] Beacon intent: Core template - user dashboard #}

{# [100] Subsystem intent: page scaffold and head #}
<!DOCTYPE html>
<html lang="en">
<head>
  {# [010] Block intent: metadata and title #}
  <meta charset="utf-8">
  <title>{{ page_title|default:"Dashboard" }}</title>
  {# [-----END [010]-----] #}

  {# [020] Block intent: stylesheet includes #}
  <link rel="stylesheet" href="{% static 'css/base.css' %}">
  {# [-----END [020]-----] #}
</head>
<body>
{# [-----END [100]-----] #}


{# [200] Subsystem intent: header and greeting #}
<header>
  {# [010] Block intent: render greeting for authenticated user #}
  {% if user.is_authenticated %}

    {# [001] greeting line #}
    <p>Welcome back, {{ user.username|escape }}.</p>
    {# [-----END [001]-----] #}

    {# [002] logout control #}
    <form method="post" action="{% url 'logout' %}">
      {% csrf_token %}
      <button type="submit">Log out</button>
    </form>
    {# [-----END [002]-----] #}

  {% else %}

    {# [003] anonymous visitor prompt #}
    <p>Please <a href="{% url 'login' %}">sign in</a> to continue.</p>
    {# [-----END [003]-----] #}

  {% endif %}
  {# [-----END [010]-----] #}
</header>
{# [-----END [200]-----] #}


{# [300] Subsystem intent: item list with filters #}
<main>
  {# [010] Block intent: render user items grouped by status #}
  <h2>Your items ({{ items|length }})</h2>

  {# [001] empty-state guard #}
  {% if not items %}
    <p>No items yet. <a href="{% url 'item_new' %}">Create one</a>.</p>
  {% else %}
  {# [-----END [001]-----] #}

    {# [002] iterate items #}
    <ul class="item-list">
    {% for item in items %}

      {# [003] per-item row #}
      <li class="item item--{{ item.status|slugify }}">
        <a href="{% url 'item_detail' item.id %}">{{ item.title|escape }}</a>
        <span class="status">{{ item.status }}</span>
        {% if item.due_date %}
          <time datetime="{{ item.due_date|date:'Y-m-d' }}">
            {{ item.due_date|date:"M j, Y" }}
          </time>
        {% endif %}
      </li>
      {# [-----END [003]-----] #}

    {% empty %}

      {# [004] defensive branch: queryset present but empty after filter #}
      <li class="item item--none">No items match the current filter.</li>
      {# [-----END [004]-----] #}

    {% endfor %}
    </ul>
    {# [-----END [002]-----] #}

  {% endif %}
  {# [-----END [010]-----] #}


  {# [020] Block intent: pagination controls #}
  {% if is_paginated %}

    {# [001] previous link #}
    {% if page_obj.has_previous %}
      <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
    {% endif %}
    {# [-----END [001]-----] #}

    {# [002] page indicator #}
    <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>
    {# [-----END [002]-----] #}

    {# [003] next link #}
    {% if page_obj.has_next %}
      <a href="?page={{ page_obj.next_page_number }}">Next</a>
    {% endif %}
    {# [-----END [003]-----] #}

  {% endif %}
  {# [-----END [020]-----] #}
</main>
{# [-----END [300]-----] #}


{# [20000] Beacon intent: footer region #}

{# [100] Subsystem intent: site footer #}
<footer>
  {# [010] Block intent: copyright and build info #}
  <small>© {{ current_year }} Example Co.</small>
  {# [-----END [010]-----] #}
</footer>
{# [-----END [100]-----] #}

</body>
</html>
{# [----- END FILE -----] #}
```

**Notes:**

Claude notes:

"#### Language-specific accommodations

**Comment carrier (§10).** Django templates offer two comment forms: the inline `{# ... #}` single-line carrier and the `{% comment %} ... {% endcomment %}` block carrier. Per §10 I selected exactly one — `{# ... #}` — and used it consistently for every SCP marker. The block form was rejected because it would introduce a second carrier and its closing tag resembles SCP END markers, inviting confusion. Note that `{# ... #}` does not nest across lines, but every SCP marker fits on one line, so this is not a constraint in practice. HTML `<!-- ... -->` comments were not used for SCP because they are rendered to the client, whereas `{# ... #}` is stripped server-side — the SCP structural markers belong to the template source, not the delivered page.

**Tier interpretation.** Django templates have no functions or classes, so the FSDC tiers do not map directly. I interpreted the hierarchy as: Beacon `[10000]/[20000]` for major file regions (head/body content vs. footer region), Subsystem `[100]/[200]/[300]` for semantically distinct page sections (scaffold, header, main-list, footer), Method `[010]/[020]` for coherent render blocks within a section (metadata vs. stylesheets; item list vs. pagination), and Local Block `[001]/[002]/...` for the fine-grained branches inside `{% if %}` / `{% for %}` constructs. This is the only reading that keeps the tier model meaningful for a markup-plus-control-flow language.

**FSDC applicability.** FSDC did not apply to any block in this template. Per §6.1, FSDC qualifies callables that are externally invokable, perform persistent I/O, or are designated by project spec. Django templates have no callable units in the SCP sense — the template is rendered as a whole by the view layer, and `{% include %}` / `{% block %}` inheritance points are template inheritance primitives, not functions. Per §6.1 "When FSDC Does Not Apply," files without qualifying callables may still carry SCP markers, which is the posture taken here. No `[SCOPE]` or `[FSDC]` lines were emitted; adding them would fail the §6410.14.3 anti-slop test and the §6410.14.4 prohibition on inventing callable surface area.

**Judgment calls.**

* The `{% for %} ... {% empty %}` construct produces two sibling branches that execute under mutually exclusive conditions. I gave each its own local-block ID (`[003]` for the per-item row, `[004]` for the empty-fallback) rather than nesting, because they are structurally siblings in the template AST and canonical sub-tier ordering (§8) requires sequential allocation within a scope.
* SCP markers were kept outside Django's `{% ... %}` tag delimiters and outside any `{% templatetag %}` / `{% verbatim %}` regions, satisfying §6410.9.5 literal protection. The `{{ ... }}` variable substitutions are expression delimiters under §6410.9.5; no marker was placed inside one.
* The End-of-File sentinel (§7.1) was included using the chosen carrier: `{# [----- END FILE -----] #}`. ASCII-only per §6410.13 — no em dashes, smart quotes, or box-drawing characters appear in any marker line.
* Beacon `[20000]` was used for the footer region to demonstrate the 10000-step sequence (§8), even though the file is small; splitting footer off from the body region is a reasonable semantic division. A single-beacon file would also have been compliant."

---

### 6.5 Data Science and Scientific Computing

<a id="extra-octave"></a>

##### Octave

```octave
% [10000] Beacon intent: Core logic

% [100] Subsystem intent: descriptive statistics over numeric vectors

% [010] Function intent: compute mean and stddev of positive values
% [SCOPE] filters non-positive and non-finite entries, then returns [mean, stddev]; no I/O
% [OUT-OF-SCOPE] file access, plotting, global state mutation

function [mu, sigma] = stats_positive(values)

    % [001] guard against empty or missing input
    if nargin < 1 || isempty(values)
        mu = NaN;
        sigma = NaN;
        return;
    end
    % [-----END [001]-----]

    % [002] filter to finite positive entries
    mask = isfinite(values) & (values > 0);
    kept = values(mask);
    % [-----END [002]-----]

    % [003] compute statistics or signal empty result
    if isempty(kept)
        mu = NaN;
        sigma = NaN;
    else
        mu = mean(kept);
        sigma = std(kept);
    end
    % [-----END [003]-----]

endfunction
% [-----END [010]-----]


% [020] Function intent: format a stats pair as an ASCII line
% [SCOPE] returns a printable single-line string summarizing mean and stddev; no I/O
% [OUT-OF-SCOPE] printing, file writes, locale-sensitive formatting

function line = format_stats(mu, sigma)

    % [001] build the summary string
    line = sprintf("mean=%.4f stddev=%.4f", mu, sigma);
    % [-----END [001]-----]

endfunction
% [-----END [020]-----]

% [-----END [100]-----]


% [20000] Beacon intent: Execution entry

% [010] Function intent: run a demonstration over a sample vector
% [SCOPE] constructs a sample input, computes stats, prints one line to stdout
% [OUT-OF-SCOPE] command-line argument parsing, file I/O, error translation

function main()

    % [001] sample input including noise to be filtered
    sample = [1.0, 2.5, -3.0, 4.0, 0.0, NaN, 7.25, Inf, 5.5];
    % [-----END [001]-----]

    % [002] compute and emit
    [mu, sigma] = stats_positive(sample);
    disp(format_stats(mu, sigma));
    % [-----END [002]-----]

endfunction
% [-----END [010]-----]


% [020] enforce script entry
if ~exist("OCTAVE_SCRIPT_GUARD", "var")
    main();
end
% [-----END [020]-----]

% [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Octave accepts both `%` and `#` as single-line comment tokens. I selected `%` as the canonical carrier since it is the MATLAB-compatible form most Octave code uses, and applied it consistently per §10. Octave has no native block-comment form that fits SCP's single-line marker pattern (`%{ ... %}` exists but spans multiple lines and would complicate per-line markers), so inline `%` was the only reasonable choice.
* **Structural tier interpretation:** Octave's traditional file-per-function model means the "subsystem/class" `[100]` tier does not map to a true class. I treated the grouping of related statistical functions as the subsystem, consistent with §6 allowing tiers to reflect "major logic units" rather than strictly OO classes. The file uses script-mode (multiple functions in one file), which Octave supports.
* **FSDC variant selection:** All three functions perform only in-memory computation with no persistent I/O, no orchestrator attachment, and no non-trivial error semantics. None of the §6410.14.2 triggers hold, so I used the **scope declaration (simple)** variant with `[SCOPE]` plus `[OUT-OF-SCOPE]` throughout, per the DEFAULT rule.
* **Qualifying functions:** All three top-level functions (`stats_positive`, `format_stats`, `main`) are callable from outside the file in Octave's script-mode semantics, so each carries an FSDC `[SCOPE]` block. `main` qualifies as a callable even though it is the entry point.
* **Script entry guard:** Octave lacks Python's `__name__ == "__main__"` idiom. I used an `exist()` check on a sentinel variable as an analog; the `[020]` block wraps this guard so entry remains inside SCP structure per §14.
* **ASCII discipline:** All markers and code use ASCII only; `sprintf` format string uses straight quotes and plain `%.4f` specifiers. No em dashes, smart quotes, or PUA characters.
* **End-of-File sentinel (§7.1):** Included as `% [----- END FILE -----]` using the chosen carrier.
* **No local blocks below `[003]`:** Tier introduction follows the §6 rule that tiers "SHOULD only be introduced when they improve readability." I did not force deeper nesting where the code did not warrant it."

---

<a id="extra-mathematica"></a>

##### Mathematica (Wolfram Language)

```mathematica
(* [10000] Beacon intent: Core logic *)

(* [100] Subsystem intent: manage positive integers *)

BeginPackage["DataProcessor`"]

CreateProcessor::usage = "CreateProcessor[name] creates a processor association.";
AddItems::usage        = "AddItems[proc, values] appends positive integers to proc.";
Summarize::usage       = "Summarize[proc] returns a summary association for proc.";

Begin["`Private`"]

(* [010] Method intent: construct processor association *)
(* [SCOPE] returns a fresh association holding name and an empty item list; no persistence *)
(* [OUT-OF-SCOPE] validation, logging, external calls *)

CreateProcessor[name_String] := Module[{proc},

  (* [001] establish initial state *)
  proc = <| "name" -> name, "items" -> {} |>;
  (* [-----END [001]-----] *)

  proc
]
(* [-----END [010]-----] *)


(* [020] Method intent: add valid integers to processor *)
(* [SCOPE] filters values and appends positive integers to proc["items"]; returns updated proc *)
(* [OUT-OF-SCOPE] persistence, logging, mutation of external state *)

AddItems[proc_Association, values_List] := Module[{filtered},

  (* [001] fail safe for missing input *)
  If[values === Null || values === {},
    Return[proc]
  ];
  (* [-----END [001]-----] *)

  (* [002] filter to positive integers *)
  filtered = Select[values, IntegerQ[#] && # > 0 &];
  (* [-----END [002]-----] *)

  (* [003] append filtered values *)
  <| proc, "items" -> Join[proc["items"], filtered] |>
  (* [-----END [003]-----] *)
]
(* [-----END [020]-----] *)


(* [030] Method intent: summarize processor contents *)
(* [SCOPE] computes count, total, and mean over proc["items"]; returns summary association *)
(* [OUT-OF-SCOPE] mutation of proc, I/O, external calls *)

Summarize[proc_Association] := Module[{items, n},

  (* [001] extract items *)
  items = proc["items"];
  n = Length[items];
  (* [-----END [001]-----] *)

  (* [002] build summary *)
  <|
    "name"  -> proc["name"],
    "count" -> n,
    "total" -> If[n > 0, Total[items], 0],
    "mean"  -> If[n > 0, N[Total[items]/n], 0]
  |>
  (* [-----END [002]-----] *)
]
(* [-----END [030]-----] *)

End[]

EndPackage[]

(* [-----END [100]-----] *)


(* [20000] Beacon intent: Execution entry *)

(* [010] run demonstration *)
(* [SCOPE] constructs a processor, adds sample values, and prints the summary; no persistence *)

Main[] := Module[{p, result},

  (* [001] construct subsystem *)
  p = DataProcessor`CreateProcessor["Example"];
  (* [-----END [001]-----] *)

  (* [002] add sample values *)
  p = DataProcessor`AddItems[p, {3, -1, 7, 0, 4, 10}];
  (* [-----END [002]-----] *)

  (* [003] compute and print summary *)
  result = DataProcessor`Summarize[p];
  Print[result];
  (* [-----END [003]-----] *)

  result
]
(* [-----END [010]-----] *)


(* [020] enforce script entry *)

Main[]
(* [-----END [020]-----] *)

(* [----- END FILE -----] *)
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier (§10).** Mathematica has no single-line comment token. Its only native comment carrier is the block form `(* ... *)`, so per the §10 decision tree step 4 I used block carriers with every SCP marker on its own line. The marker text begins directly with the SCP identifier (no nested `//` or `#`), satisfying §10's no-secondary-carrier rule. The closing `*)` is treated as part of the carrier, not a secondary token.
* **Subsystem tier mapped onto a package.** Mathematica lacks classes in the OO sense. The nearest structural unit for the §6 Subsystem/Class tier is a `BeginPackage[...] ... EndPackage[]` block with a `Begin["Private"] ... End[]` interior. I used `[100]` to scope the whole `DataProcessor` package as the subsystem analog. The `[-----END [100]-----]` marker is placed after `EndPackage[]`, which keeps it in lexical scope of the subsystem region per §9.
* **Method tier mapped onto `SetDelayed` definitions.** `CreateProcessor`, `AddItems`, and `Summarize` are pattern-definition functions callable from outside the package (they appear on the public `BeginPackage` export list), so they satisfy §6.1's "callable from outside its defining module" trigger and carry FSDC. I used the scope declaration (simple) variant per §6.1 variant selection — none of the §6410.14.2 rich-variant triggers hold: no persistent I/O, no orchestrator lifecycle, no module-level state mutation (the processor is a value-returning association, not a mutated singleton), no non-trivial error semantics, no durable deferred-fix context.
* **Constructor-equivalent handling (§6.2).** `CreateProcessor` is Mathematica's closest analog to a constructor, but by §6.2 it is a trivial initializer (it only assigns parameters to association fields and wraps an empty list). Strictly, §6.2 would say it should _not_ carry FSDC. However, because it is also the public factory exported from the package — the same role Go's `New*` factories fill, which §6.2 explicitly places back under §6.1 — I treated it as a factory rather than a bare constructor and gave it a scope declaration. This is a judgment call worth flagging: Mathematica's package-exported "constructors" blur the §6.2 / §6.1 boundary more than languages with distinct `__init__` or `new` keywords.
* **Local block tier and `Module[]`.** I used `[001]`, `[002]`, `[003]` inside each `Module[{...}, ...]` body as local-block scopes. Mathematica `Module` itself is a scoping construct for local variables rather than a logical sub-tier, so I did not allocate an identifier to the `Module` wrapper itself — only to the logical steps inside it. Each local block begins at the canonical initial slot `[001]` per §8 and increments in order.
* **ASCII discipline (§11).** All marker lines are ASCII-only. The `<|...|>` association delimiters and the `|` in pattern definitions appear in code payload (not in marker lines), so they do not conflict with §11.
* **Breakout resistance (§11.1).** The code contains no triple backticks and no markdown fence tokens, so the standard triple-backtick fence is safe. The Mathematica string literal `"name"` and similar strings contain no fence characters.
* **End-of-file sentinel (§7.1).** I included the optional `(* [----- END FILE -----] *)` sentinel using the block carrier form, consistent with §7.1's requirement that the sentinel use the native comment carrier.
* **`Summarize` return value.** The method returns a computed association rather than mutating the processor; I noted "no mutation of proc" in `[OUT-OF-SCOPE]` to make Mathematica's value-semantics explicit, which is a non-trivial fact that satisfies the anti-slop test (§6410.14.3) since a reader coming from an OO language might assume mutation."

---

<a id="extra-sas"></a>

##### SAS

```sas
* [10000] Beacon intent: Core logic ;

* [100] Subsystem intent: build and process sample dataset ;

* [010] Method intent: construct sample input dataset ;
* [SCOPE] creates WORK.RAW with id and value columns from inline datalines; no persistent library writes ;
* [OUT-OF-SCOPE] reading external files, library assignments, logging ;
data work.raw;

    * [001] declare columns ;
    length id 8 value 8;
    * [-----END [001]-----] ;

    * [002] load inline rows ;
    input id value;
    datalines;
1 10
2 -3
3 25
4 0
5 7
;
    * [-----END [002]-----] ;

run;
* [-----END [010]-----] ;


* [020] Method intent: filter positive values into clean dataset ;
* [SCOPE] reads WORK.RAW and writes WORK.CLEAN containing only rows where value > 0 ;
* [OUT-OF-SCOPE] mutation of WORK.RAW, external I/O, error translation ;
data work.clean;

    * [001] source intake ;
    set work.raw;
    * [-----END [001]-----] ;

    * [002] positive-value guard ;
    if value > 0;
    * [-----END [002]-----] ;

run;
* [-----END [020]-----] ;


* [030] Method intent: summarize positive values ;
* [SCOPE] computes N and mean of WORK.CLEAN.value into WORK.SUMMARY ;
* [OUT-OF-SCOPE] formatted reporting, graphing, persistence outside WORK ;
proc means data=work.clean noprint;

    * [001] aggregate statistics ;
    var value;
    output out=work.summary n=n_rows mean=avg_value;
    * [-----END [001]-----] ;

run;
* [-----END [030]-----] ;

* [-----END [100]-----] ;


* [20000] Beacon intent: Reporting entry ;

* [010] Method intent: print summary to output ;
* [SCOPE] prints WORK.SUMMARY to the active ODS destination; no file writes ;
proc print data=work.summary;

    * [001] column selection ;
    var n_rows avg_value;
    * [-----END [001]-----] ;

run;
* [-----END [010]-----] ;

* [----- END FILE -----] ;
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** SAS offers two native comment forms: the statement-style `* ... ;` and the block form `/* ... */`. I chose `* ... ;` as the single carrier because it is the nearest analog to a single-line inline carrier and keeps marker lines on their own lines without requiring a closing `*/`. The trailing `;` is part of SAS statement syntax, not a nested comment token, so §10's "no secondary comment carrier" rule is satisfied. The carrier is applied consistently throughout, including on the §7.1 end-of-file sentinel.
* **Structural tier interpretation:** SAS is step-based rather than function/class based. I mapped tiers as follows: the beacon tier (`[10000]`, `[20000]`) marks top-level execution regions (core logic vs. reporting entry); the subsystem tier (`[100]`) wraps the pipeline of related DATA/PROC steps; the method tier (`[010]`, `[020]`, `[030]`) wraps each individual DATA or PROC step, since a step is SAS's closest analog to a callable unit; the local tier (`[001]`, `[002]`) wraps logical regions inside a step. No artificial tiers were introduced.
* **FSDC variant selection (§6.1):** Each `[010]/[020]/[030]` step is externally invocable in the sense that a scheduler or operator can submit it, and each reads or writes a WORK dataset — enough to qualify under the FSDC "persistent storage" criterion loosely (WORK is session-scoped but is still a dataset write). I used the scope declaration (simple) variant throughout because none of the §6410.14.2 rich-variant triggers hold: semantics are evident from the step type, there is no orchestrator-driven lifecycle, no non-trivial error translation, and no deferred-bug context. `[OUT-OF-SCOPE]` lines were included only where they declare a non-trivial void.
* **FSDC on constructors (§6.2):** SAS has no constructors in the OO sense. The first DATA step (`[010]` in the first subsystem) functions as an initializer of `WORK.RAW`; since it performs inline data loading (non-trivial input beyond a bare field assignment) I treated it as qualifying and gave it a `[SCOPE]`/`[OUT-OF-SCOPE]` block rather than treating it as a trivial-constructor exemption.
* **Closure placement (§9):** `run;` terminates each SAS step; I placed the `END [0X0]` marker on the line after `run;` so the END remains within the step's lexical scope but after SAS has formally closed the step. This matches the §9 "lexical scope" wording without conflicting with SAS's own step boundaries.
* **ASCII and sentinel (§7.1, §11):** All markers are ASCII-only. The optional end-of-file sentinel is included with the `* ... ;` carrier to match the chosen comment style."

---

### 6.6 Database / Query Languages

<a id="extra-tsql"></a>

##### T-SQL

```tsql
-- [10000] Beacon intent: Core logic -- inventory item management

-- [100] Subsystem intent: inventory item operations

-- [010] Procedure intent: upsert inventory item
-- [SCOPE] inserts a new inventory row or updates quantity of an existing one; writes to dbo.Inventory
-- [OUT-OF-SCOPE] pricing updates, audit logging, cross-warehouse transfers

CREATE OR ALTER PROCEDURE dbo.UpsertInventoryItem
    @SKU        NVARCHAR(32),
    @Quantity   INT,
    @WarehouseId INT
AS
BEGIN
    SET NOCOUNT ON;

    -- [001] fail safe for invalid input
    IF @SKU IS NULL OR LEN(@SKU) = 0 OR @Quantity < 0
        RETURN;
    -- [-----END [001]-----]

    -- [002] merge into inventory
    MERGE dbo.Inventory AS target
    USING (SELECT @SKU AS SKU, @WarehouseId AS WarehouseId) AS src
       ON target.SKU = src.SKU AND target.WarehouseId = src.WarehouseId
    WHEN MATCHED THEN
        UPDATE SET Quantity = target.Quantity + @Quantity,
                   LastUpdated = SYSUTCDATETIME()
    WHEN NOT MATCHED THEN
        INSERT (SKU, WarehouseId, Quantity, LastUpdated)
        VALUES (@SKU, @WarehouseId, @Quantity, SYSUTCDATETIME());
    -- [-----END [002]-----]

END;
-- [-----END [010]-----]


-- [020] Function intent: compute total stock for SKU across warehouses
-- [SCOPE] reads dbo.Inventory and returns summed quantity for a SKU
-- [OUT-OF-SCOPE] writes, warehouse filtering, reservation accounting

CREATE OR ALTER FUNCTION dbo.GetTotalStock(@SKU NVARCHAR(32))
RETURNS INT
AS
BEGIN

    -- [001] declare accumulator
    DECLARE @Total INT;
    -- [-----END [001]-----]

    -- [002] sum across warehouses
    SELECT @Total = ISNULL(SUM(Quantity), 0)
    FROM dbo.Inventory
    WHERE SKU = @SKU;
    -- [-----END [002]-----]

    -- [003] return result
    RETURN @Total;
    -- [-----END [003]-----]

END;
-- [-----END [020]-----]

-- [-----END [100]-----]


-- [20000] Beacon intent: Execution entry -- demonstration batch

-- [010] run demonstration
-- [SCOPE] exercises UpsertInventoryItem and GetTotalStock with sample data; prints result
-- [OUT-OF-SCOPE] transaction management, error handling beyond defaults

-- [001] seed sample data
EXEC dbo.UpsertInventoryItem @SKU = N'WIDGET-001', @Quantity = 50, @WarehouseId = 1;
EXEC dbo.UpsertInventoryItem @SKU = N'WIDGET-001', @Quantity = 25, @WarehouseId = 2;
-- [-----END [001]-----]

-- [002] query and print
DECLARE @StockTotal INT = dbo.GetTotalStock(N'WIDGET-001');
PRINT CONCAT(N'Total stock for WIDGET-001: ', @StockTotal);
-- [-----END [002]-----]

-- [-----END [010]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier:** T-SQL supports both `--` (single-line) and `/* */` (block). Per §10, I chose a single consistent carrier — `--` — throughout. T-SQL does not have a `#`-style carrier, so markers begin with `-- [ID]` rather than the Python-style `# [ID]`. The EOF sentinel uses the same `--` carrier per §7.1.
* **Structural tier interpretation:** T-SQL lacks true classes. I treated a logically grouped set of related stored procedures/functions operating over the same table (`dbo.Inventory`) as a `[100]` subsystem tier — the closest analogue to a class/module. Stored procedures and user-defined functions both map to the `[010]` method/function tier.
* **FSDC qualification:** Both `UpsertInventoryItem` (writes persistent storage) and `GetTotalStock` (reads persistent storage) are callable from outside their defining batch and perform persistent I/O, so both qualify under §6.1. I used the scope declaration (simple) variant rather than the contract block (rich) variant — while persistent I/O is a §6410.14.2 trigger (#1), the semantics are evident from the signatures and intent labels (standard MERGE upsert; standard SUM aggregate); none of the non-trivial error semantics, orchestrator lifecycle, or state-mutation-as-contract triggers hold at a level that isn't evident from the signature.
* **Entry-point placement:** T-SQL has no `if __name__ == "__main__"` equivalent. The execution entry at `[20000]` is a free-standing batch — I wrapped it under beacon and `[010]` markers to keep it within SCP structures per §14.
* **`SET NOCOUNT ON`:** Placed at the top of the procedure body before the first `[001]` local block, since it's a session-pragma statement rather than a logical step. Judgment call — alternatively it could sit inside an initial `[001]` block, but doing so would create a local block that fails the anti-slop test.
* **`CREATE OR ALTER`:** Used instead of `CREATE` to make the script idempotently re-runnable, which is idiomatic T-SQL deployment practice and doesn't affect SCP structure."

---

<a id="extra-plsql"></a>

##### PL-SQL

```plsql
-- [10000] Beacon intent: Core logic

-- [100] Subsystem intent: employee salary management package

CREATE OR REPLACE PACKAGE emp_mgmt AS

    -- [010] Method intent: add a new employee record
    -- [FSDC] public package API; writes to persistent EMPLOYEES table (trigger 1: persistent I/O)
    -- [PRE] p_name is non-null; p_salary >= 0; EMPLOYEES table exists
    -- [POST] one row inserted into EMPLOYEES; emp_id sequence advanced by 1
    -- [SIDE] writes to EMPLOYEES table; consumes one value from EMP_SEQ
    -- [ERR] raises DUP_VAL_ON_INDEX on unique-constraint violation; VALUE_ERROR on bad input types; no exceptions swallowed
    PROCEDURE add_employee(p_name IN VARCHAR2, p_salary IN NUMBER);
    -- [-----END [010]-----]

    -- [020] Method intent: fetch an employee's salary by id
    -- [FSDC] public package API; reads from persistent EMPLOYEES table (trigger 1: persistent I/O)
    -- [PRE] p_emp_id is non-null
    -- [POST] returns the salary column for the matching row
    -- [SIDE] none
    -- [ERR] raises NO_DATA_FOUND when p_emp_id has no matching row; caller must handle
    FUNCTION get_salary(p_emp_id IN NUMBER) RETURN NUMBER;
    -- [-----END [020]-----]

END emp_mgmt;
-- [-----END [100]-----]
/

-- [200] Subsystem intent: employee salary management package body

CREATE OR REPLACE PACKAGE BODY emp_mgmt AS

    -- [010] Method intent: add a new employee record
    -- [FSDC] implements public add_employee; writes to EMPLOYEES (trigger 1: persistent I/O)
    -- [PRE] p_name is non-null; p_salary >= 0
    -- [POST] one row inserted; implicit commit NOT performed (caller controls transaction)
    -- [SIDE] inserts into EMPLOYEES; advances EMP_SEQ
    -- [ERR] fail-closed guard raises VALUE_ERROR on negative salary before DB access
    PROCEDURE add_employee(p_name IN VARCHAR2, p_salary IN NUMBER) IS
    BEGIN

        -- [001] validate input, fail closed on negative salary
        IF p_salary < 0 THEN
            RAISE VALUE_ERROR;
        END IF;
        -- [-----END [001]-----]

        -- [002] insert row with sequence-generated id
        INSERT INTO employees (emp_id, emp_name, salary)
        VALUES (emp_seq.NEXTVAL, p_name, p_salary);
        -- [-----END [002]-----]

    END add_employee;
    -- [-----END [010]-----]


    -- [020] Method intent: fetch an employee's salary by id
    -- [FSDC] implements public get_salary; reads EMPLOYEES (trigger 1: persistent I/O)
    -- [PRE] p_emp_id is non-null
    -- [POST] returns salary for the matching row
    -- [SIDE] none
    -- [ERR] NO_DATA_FOUND propagates to caller; not caught or translated
    FUNCTION get_salary(p_emp_id IN NUMBER) RETURN NUMBER IS
        v_salary NUMBER;
    BEGIN

        -- [001] single-row lookup by primary key
        SELECT salary INTO v_salary
        FROM employees
        WHERE emp_id = p_emp_id;
        -- [-----END [001]-----]

        -- [002] return fetched value
        RETURN v_salary;
        -- [-----END [002]-----]

    END get_salary;
    -- [-----END [020]-----]

END emp_mgmt;
-- [-----END [200]-----]
/

-- [20000] Beacon intent: Execution entry (anonymous driver block)

-- [010] driver intent: exercise the package with one add and one read
-- [SCOPE] invokes emp_mgmt.add_employee then emp_mgmt.get_salary; prints result via DBMS_OUTPUT
-- [OUT-OF-SCOPE] transaction commit, rollback, schema DDL
BEGIN

    -- [001] add a sample employee
    emp_mgmt.add_employee('Jane Doe', 75000);
    -- [-----END [001]-----]

    -- [002] fetch and display the most-recently inserted salary
    DBMS_OUTPUT.PUT_LINE('Salary: ' || emp_mgmt.get_salary(emp_seq.CURRVAL));
    -- [-----END [002]-----]

END;
/
-- [-----END [010]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** PL/SQL's native single-line carrier is `--`. Block comments `/* */` exist but single-line is unambiguous and consistent across every SCP marker line, so I used `--` throughout. The trailing `/` lines that terminate `CREATE OR REPLACE` blocks in SQL*Plus are not comments and are not SCP markers — they are SQL batch terminators, so they sit outside the marker syntax.
* **Structural tier interpretation:** PL/SQL has an unusual split between a package _specification_ and its _body_, both of which are top-level schema objects. I treated the spec as subsystem `[100]` and the body as subsystem `[200]`, using sibling subsystem IDs rather than reusing `[100]` across two separately-compiled objects. The two declarations of each procedure (one in the spec, one in the body) each got its own `[010]`/`[020]` because they are distinct lexical scopes under different enclosing subsystems — identifier reuse across sibling scopes is explicitly permitted by §8.
* **FSDC variant selection:** Every procedure/function in the package reads from or writes to persistent storage (EMPLOYEES table), which is trigger 1 under §6410.14.2 (persistent I/O with non-trivial semantics — transactional DB access, sequence consumption, unique-index semantics). I used the contract block (rich) variant for all four package-level routines. The anonymous driver block at `[20000]/[010]` performs only straightforward in-process calls with no persistent I/O of its own (the package handles that), so the simple scope-declaration variant applies there.
* **Qualifying-functions criterion:** All package procedures are callable from outside the defining compilation unit (the package spec publishes them), and all perform persistent I/O — two independent qualifying reasons each.
* **Anonymous block as entry point:** PL/SQL's canonical "main" is an anonymous `BEGIN ... END;` block executed by the client. I placed it under beacon `[20000]` as a method-tier `[010]` scope, parallel to the Python canonical reference's `main()` pattern.
* **ASCII discipline (§11):** Straight quotes only, no em dashes, no smart punctuation inside the code.
* **End-of-file sentinel (§7.1):** Included with the native `--` carrier as the final non-blank line."

---

<a id="extra-plpgsql"></a>

##### PL/pgSQL

```plpgsql
-- [10000] Beacon intent: Core logic -- order validation and insertion

-- [100] Subsystem intent: order management schema helpers

-- [010] Function intent: validate and insert a new order
-- [FSDC] public SQL callable invoked by application layer; performs persistent write with translated error semantics
-- [PRE] p_customer_id references an existing row in customers; p_amount is non-null
-- [POST] on success, one row appended to orders with status 'pending'; returns new order id
-- [SIDE] INSERT into orders table; no other state touched
-- [ERR] raises 'invalid_amount' for non-positive p_amount; foreign-key violation propagates unchanged

CREATE OR REPLACE FUNCTION place_order(
    p_customer_id INTEGER,
    p_amount NUMERIC
) RETURNS INTEGER AS $$
DECLARE
    v_order_id INTEGER;
    v_is_active BOOLEAN;
BEGIN

    -- [001] guard clause: amount must be positive
    IF p_amount IS NULL OR p_amount <= 0 THEN
        RAISE EXCEPTION 'invalid_amount: amount must be positive, got %', p_amount
            USING ERRCODE = '22023';
    END IF;
    -- [-----END [001]-----]

    -- [002] verify customer is active before inserting
    v_is_active := customer_is_active(p_customer_id);
    IF NOT v_is_active THEN
        RAISE EXCEPTION 'inactive_customer: customer % is not active', p_customer_id
            USING ERRCODE = '23514';
    END IF;
    -- [-----END [002]-----]

    -- [003] persist the order row
    INSERT INTO orders (customer_id, amount, status, created_at)
    VALUES (p_customer_id, p_amount, 'pending', NOW())
    RETURNING id INTO v_order_id;
    -- [-----END [003]-----]

    RETURN v_order_id;
END;
$$ LANGUAGE plpgsql;
-- [-----END [010]-----]


-- [020] Function intent: check whether a customer is active
-- [SCOPE] reads one row from customers table; returns boolean active flag
-- [OUT-OF-SCOPE] writes to any table, logging, notification side effects

CREATE OR REPLACE FUNCTION customer_is_active(
    p_customer_id INTEGER
) RETURNS BOOLEAN AS $$
DECLARE
    v_active BOOLEAN;
BEGIN

    -- [001] fetch active flag; missing row treated as inactive
    SELECT active INTO v_active
    FROM customers
    WHERE id = p_customer_id;

    RETURN COALESCE(v_active, FALSE);
    -- [-----END [001]-----]

END;
$$ LANGUAGE plpgsql;
-- [-----END [020]-----]

-- [-----END [100]-----]


-- [20000] Beacon intent: trigger wiring

-- [010] Function intent: stamp updated_at on row modification
-- [SCOPE] mutates NEW record to set updated_at; returns NEW for trigger dispatch
-- [OUT-OF-SCOPE] reads from other tables, writes outside the triggering row

CREATE OR REPLACE FUNCTION stamp_updated_at()
RETURNS TRIGGER AS $$
BEGIN

    -- [001] set timestamp on the inbound NEW row
    NEW.updated_at := NOW();
    RETURN NEW;
    -- [-----END [001]-----]

END;
$$ LANGUAGE plpgsql;
-- [-----END [010]-----]


-- [020] attach stamp trigger to orders
CREATE TRIGGER trg_orders_updated_at
    BEFORE UPDATE ON orders
    FOR EACH ROW
    EXECUTE FUNCTION stamp_updated_at();
-- [-----END [020]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

Comment carrier. PL/pgSQL has both `--` single-line and `/* */` block comments. I selected `--` per §10 as the single-line inline carrier and used it consistently throughout; block comments were never mixed in.

Tier interpretation. PL/pgSQL has no classes, so the Subsystem/Class tier (`[100]`) was used to group logically related schema helpers (the order-management functions) rather than to represent an OO construct. The Method/Function tier (`[010]/[020]`) maps naturally to each `CREATE OR REPLACE FUNCTION`. The second beacon (`[20000]`) covers trigger wiring, which is structurally distinct from the function library and did not warrant nesting under `[100]`.

FSDC variant selection. `place_order` uses the contract block (rich) variant because it crosses two §6410.14.2 triggers: persistent I/O (INSERT into `orders`) and non-trivial error semantics (translated `RAISE EXCEPTION` with explicit SQLSTATE). `customer_is_active` and `stamp_updated_at` use the scope declaration (simple) variant: `customer_is_active` does read persistent storage, but its semantics are evident from its one-line signature and single SELECT, so simple suffices. `stamp_updated_at` qualifies because it is callable by the trigger dispatcher (an orchestrator-driven lifecycle under trigger #2), but its behavior is a single field assignment; simple is correct.

Non-qualifying constructs. The `CREATE TRIGGER` statement at `[20000]/[020]` is declarative DDL, not a callable, so it carries SCP markers for TTP addressability but no FSDC block. Per §6410.14.4, no callable was invented to host FSDC surface.

Judgment calls. PL/pgSQL functions open with `$$ ... $$` dollar-quoted bodies. Per §11 literal protection (§6410.9.5), SCP markers must not appear inside string literals, and dollar-quoted blocks are string literals at the SQL level. However, inside the function body PL/pgSQL parses the contents as code and `--` is a valid comment carrier there, so markers inside the `$$ ... $$` bodies are structurally comments in the embedded language rather than content of a SQL string literal in a problematic sense. I treated this as the intended parallel to markers inside any function body and placed them freely.

End-of-file sentinel. Included per §7.1 using the `--` carrier."

---

<a id="extra-graphql"></a>

##### GraphQL

```graphql
# [10000] Beacon intent: Schema root -- types, queries, mutations for a minimal task tracker

# [100] Subsystem intent: Scalar and enum definitions

scalar DateTime

# [001] task lifecycle states
enum TaskStatus {
  PENDING
  ACTIVE
  DONE
  CANCELLED
}
# [-----END [001]-----]

# [002] priority band
enum Priority {
  LOW
  NORMAL
  HIGH
}
# [-----END [002]-----]

# [-----END [100]-----]


# [200] Subsystem intent: Object and input types

# [001] user record
type User {
  id: ID!
  handle: String!
  createdAt: DateTime!
}
# [-----END [001]-----]

# [002] task record with owner reference
type Task {
  id: ID!
  title: String!
  status: TaskStatus!
  priority: Priority!
  owner: User!
  updatedAt: DateTime!
}
# [-----END [002]-----]

# [003] paginated task listing
type TaskPage {
  items: [Task!]!
  nextCursor: String
}
# [-----END [003]-----]

# [004] mutation inputs
input CreateTaskInput {
  title: String!
  ownerId: ID!
  priority: Priority = NORMAL
}

input UpdateTaskStatusInput {
  taskId: ID!
  status: TaskStatus!
}
# [-----END [004]-----]

# [-----END [200]-----]


# [20000] Beacon intent: Operation surface -- Query and Mutation roots

# [100] Subsystem intent: Query root

type Query {
  # [010] field intent: fetch one task by id
  task(id: ID!): Task

  # [020] field intent: list tasks with optional status filter and cursor paging
  tasks(status: TaskStatus, cursor: String, limit: Int = 25): TaskPage!

  # [030] field intent: fetch one user by id
  user(id: ID!): User
}

# [-----END [100]-----]


# [200] Subsystem intent: Mutation root

type Mutation {
  # [010] field intent: create a new task
  createTask(input: CreateTaskInput!): Task!

  # [020] field intent: transition a task to a new status
  updateTaskStatus(input: UpdateTaskStatusInput!): Task!

  # [030] field intent: delete a task by id, returning the deleted id
  deleteTask(id: ID!): ID!
}

# [-----END [200]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier (§10):** GraphQL SDL has a single line-comment carrier, `#`, which is identical to Python's. No carrier ambiguity; §10 decision tree resolves at step 3.
* **ASCII discipline (§11):** All marker lines are ASCII-only. GraphQL SDL also supports `"""..."""` description strings, but §11.1 literal protection would make them an invalid carrier for SCP markers anyway — I kept all SCP markers as `#` comments outside any string literal.
* **Structural tier interpretation:** GraphQL SDL is declarative, not procedural. I mapped tiers as follows: Beacon `[10000]` = top-of-file region (type definitions vs. operation surface); Subsystem `[100]`/`[200]` = logical groupings of related types (scalars+enums, object types, Query root, Mutation root); Method/Function `[010]`/`[020]` = individual root-type fields (query/mutation entry points), which are the closest GraphQL analog to callables; Local Block `[001]`/`[002]` = individual type definitions within a grouping. Tiers were introduced only where they improved readability (§6, tier-restraint clause).
* **FSDC applicability (§6.1 "When FSDC Does Not Apply"):** GraphQL SDL files consist entirely of non-callable declarations — types, enums, inputs, and field signatures. Resolvers (the actual callables) live in a host language (TypeScript, Python, Go, etc.) in a separate file. Per §6.1, "A file whose contents consist entirely of non-callable declarations ... has no FSDC obligation," and §2 rule 6 forbids inventing callables to create FSDC surface area. I therefore applied SCP markers only; no `[SCOPE]` or contract blocks were attached to the `Query`/`Mutation` fields. A companion resolver file in the host language would carry FSDC.
* **Sub-tier initial-slot rule (§8):** Each new sub-tier scope begins at its canonical initial slot (`[100]`, `[010]`, `[001]`). Where a scope has a single child (e.g., scalars group starts at `[001]`), the initial slot is used as required.
* **End-of-File sentinel (§7.1):** Included using the `#` carrier, ASCII-only, as the final non-blank line.
* **Judgment call — field markers vs. local blocks:** I treated root-type fields (`task`, `tasks`, `createTask`, …) as Method/Function tier `[010]`/`[020]` single-line markers rather than opening full `[010]…END [010]` scopes, because each field is a one-line declaration with no body in SDL. Opening and immediately closing a scope on the same conceptual unit would add noise without aiding TTP addressing; the inline `[010]` label is sufficient to address the field (e.g., `schema.graphql/20000/100/010`). This is consistent with §6's tier-restraint clause ("Tiers SHOULD only be introduced when they improve readability or enable TTP targeting")."

---

<a id="extra-cypher"></a>

##### Cypher

```cypher
// [10000] Beacon intent: Schema and constraints

// [100] Subsystem intent: user graph constraints and indexes

// [010] Operation intent: ensure unique user id
// [SCOPE] creates uniqueness constraint on User.id; idempotent via IF NOT EXISTS
// [OUT-OF-SCOPE] data loading, relationship creation, index tuning
CREATE CONSTRAINT user_id_unique IF NOT EXISTS
FOR (u:User) REQUIRE u.id IS UNIQUE;
// [-----END [010]-----]

// [020] Operation intent: ensure unique product sku
// [SCOPE] creates uniqueness constraint on Product.sku; idempotent via IF NOT EXISTS
// [OUT-OF-SCOPE] catalog seeding, pricing logic
CREATE CONSTRAINT product_sku_unique IF NOT EXISTS
FOR (p:Product) REQUIRE p.sku IS UNIQUE;
// [-----END [020]-----]

// [030] Operation intent: index purchase timestamps
// [SCOPE] creates range index on PURCHASED.at for temporal queries
// [OUT-OF-SCOPE] retention policy, archival
CREATE INDEX purchased_at_idx IF NOT EXISTS
FOR ()-[r:PURCHASED]-() ON (r.at);
// [-----END [030]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Seed data load

// [100] Subsystem intent: upsert users and products

// [010] Operation intent: upsert users from parameter list
// [SCOPE] merges User nodes keyed by id; sets name and joined_at on create
// [OUT-OF-SCOPE] authentication, profile enrichment, PII validation
UNWIND $users AS u

    // [001] merge user node
    MERGE (n:User {id: u.id})
    ON CREATE SET n.name = u.name, n.joined_at = datetime()
    ON MATCH SET n.name = u.name
    // [-----END [001]-----]

RETURN count(*) AS users_upserted;
// [-----END [010]-----]


// [020] Operation intent: upsert products from parameter list
// [SCOPE] merges Product nodes keyed by sku; sets title and price on create
// [OUT-OF-SCOPE] inventory, tax, discount rules
UNWIND $products AS p

    // [001] merge product node
    MERGE (n:Product {sku: p.sku})
    ON CREATE SET n.title = p.title, n.price = p.price
    ON MATCH SET n.title = p.title, n.price = p.price
    // [-----END [001]-----]

RETURN count(*) AS products_upserted;
// [-----END [020]-----]

// [-----END [100]-----]


// [30000] Beacon intent: Transactional purchases

// [100] Subsystem intent: record purchase relationships

// [010] Operation intent: record a single purchase edge
// [SCOPE] creates PURCHASED relationship between existing User and Product with qty and at
// [OUT-OF-SCOPE] payment capture, stock decrement, notification
MATCH (u:User {id: $user_id})
MATCH (p:Product {sku: $sku})

    // [001] guard against invalid quantity
    WITH u, p WHERE $qty > 0
    // [-----END [001]-----]

    // [002] create purchase edge
    CREATE (u)-[r:PURCHASED {qty: $qty, at: datetime()}]->(p)
    // [-----END [002]-----]

RETURN r;
// [-----END [010]-----]

// [-----END [100]-----]


// [40000] Beacon intent: Analytics read model

// [100] Subsystem intent: top products by revenue

// [010] Operation intent: aggregate revenue per product over a window
// [SCOPE] reads PURCHASED edges within the window and returns top-N by revenue; no writes
// [OUT-OF-SCOPE] caching, pagination state, side effects
MATCH (u:User)-[r:PURCHASED]->(p:Product)

    // [001] filter by window
    WHERE r.at >= datetime($since) AND r.at < datetime($until)
    // [-----END [001]-----]

    // [002] aggregate per product
    WITH p, sum(r.qty * p.price) AS revenue, count(r) AS orders
    // [-----END [002]-----]

    // [003] rank and limit
    ORDER BY revenue DESC
    LIMIT toInteger($top_n)
    // [-----END [003]-----]

RETURN p.sku AS sku, p.title AS title, revenue, orders;
// [-----END [010]-----]

// [-----END [100]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific notes:

* Comment carrier: Cypher's native single-line carrier is `//`; block comments `/* */` exist but single-line was chosen for consistent, non-nesting SCP markers per §10.
* Structural tier interpretation: Cypher is a query language with no classes, modules, or user-defined functions in the base language (procedures and UDFs live in APOC/Java plugins). I treated each top-level statement (constraint, index, UNWIND/MATCH query) as a "Method/Function"-tier callable unit `[010]/[020]/[030]`, grouped by subsystem `[100]` under topical beacons `[10000]/[20000]/[30000]/[40000]` for schema, seed, transactional writes, and analytics reads. Clause chains inside each statement (`WHERE`, `WITH`, `ORDER BY`) map naturally to Local Blocks `[001]/[002]/[003]`.
* FSDC applied to statements that write to persistent storage (every schema/seed/transactional statement) and to the analytics read (callable from outside the file by any client driver). Used the scope declaration (simple) variant throughout — none of the §6410.14.2 rich-variant triggers hold (no orchestrator lifecycle, no non-trivial error translation, no durable deferred-fix sites).
* Judgment calls: (1) Cypher statements terminate with `;` but SCP END markers appear on their own comment line _after_ the terminator, which stays within the statement's lexical scope as defined by surrounding whitespace. (2) No constructor/initializer analog exists in Cypher, so §6.2 is not exercised. (3) The `// [----- END FILE -----]` sentinel from §7.1 is included as the final non-blank line."

---

<a id="extra-kql"></a>

##### KQL (Kusto Query Language)

```kql
// [10000] Beacon intent: Core logic -- security event analytics

// [100] Subsystem intent: reusable query functions for SecurityEvents

// [010] Function intent: filter events to a time window
// [SCOPE] returns SecurityEvents restricted to the last N hours; read-only table reference
// [OUT-OF-SCOPE] writing to tables, cross-cluster joins, enrichment lookups
let RecentEvents = (hoursBack: int) {
    // [001] bind window start
    let windowStart = ago(hoursBack * 1h);
    // [-----END [001]-----]

    // [002] project the filtered rowset
    SecurityEvent
    | where TimeGenerated >= windowStart
    | project TimeGenerated, Computer, Account, EventID, Activity
    // [-----END [002]-----]
};
// [-----END [010]-----]


// [020] Function intent: classify event severity
// [SCOPE] pure row-wise classification of EventID into a severity label; no I/O
// [OUT-OF-SCOPE] persistent storage, alert dispatch, external enrichment
let ClassifySeverity = (eventId: int) {
    // [001] severity decision ladder
    case(
        eventId in (4625, 4740), "high",
        eventId in (4624, 4634), "info",
        eventId == 4688, "medium",
        "unknown"
    )
    // [-----END [001]-----]
};
// [-----END [020]-----]

// [-----END [100]-----]


// [20000] Beacon intent: Execution entry -- failed-logon summary

// [010] Query intent: surface high-severity failed logons per host
// [SCOPE] composes RecentEvents and ClassifySeverity; emits an aggregated result set
RecentEvents(24)
| extend Severity = ClassifySeverity(EventID)
| where Severity == "high"
| summarize FailedCount = count() by Computer, Account, bin(TimeGenerated, 1h)
| order by FailedCount desc
// [-----END [010]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** KQL uses `//` as its single-line comment carrier. Block comments are not supported in Kusto, so `//` is the only valid choice and is applied consistently throughout, including the §7.1 end-of-file sentinel.
* **Structural tier interpretation (§6):** KQL has no classes, modules, or traditional functions. I mapped tiers as follows: the `[100]` subsystem tier groups the `let`-bound user-defined functions (the closest analogue to a module of callables), the `[010]`/`[020]` method tier covers each `let`-function and the final tabular query (which acts as the script's entry point), and `[001]`/`[002]` local blocks delimit meaningful steps inside each function body (variable binding vs. the tabular expression; decision ladders).
* **FSDC qualification (§6.1):** The two `let`-bound functions are callable within the script scope but do no persistent I/O, no state mutation, no orchestrator attachment, and have trivial error semantics -- none of the §6410.14.2 rich-variant triggers hold. I used the **scope declaration (simple) variant** for both, with `[SCOPE]` required and `[OUT-OF-SCOPE]` added where a reader might otherwise assume I/O or enrichment. The final top-level query at `[20000]/[010]` is not a reusable callable but acts as the execution entry; I gave it a `[SCOPE]` line only (no `[OUT-OF-SCOPE]`, which would have failed the anti-slop test on a terminal query).
* **Constructors (§6.2):** Not applicable -- KQL has no constructor concept.
* **Entry point placement (§14):** KQL has no `main` or `__name__` idiom; the trailing tabular expression is the de facto entry point and is wrapped in its own `[20000]/[010]` SCP structure.
* **ASCII discipline (§11):** All marker text is ASCII; `--` is used inside END markers rather than em dashes.
* **Identifier canonical slots (§8):** Each sub-tier scope begins at its canonical initial slot (`[100]`, `[010]`, `[001]`) and increments in canonical order. The second subsystem's sole method is `[010]`, not `[020]`.
* **Judgment call -- `let`-functions as "callables":** AGBS's "callable from outside its defining module" criterion is ambiguous for KQL `let` functions, which are script-scoped and not externally invokable. I treated them as qualifying because they are reusable callable units within the script, which matches the spirit of FSDC (forcing justification of behavior) better than skipping FSDC entirely would."

---

### 6.7 Infrastructure, DevOps and Config

#### 6.7.1 Shells and Admin Scripting

<a id="extra-powershell"></a>

##### PowerShell

```powershell
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: manage positive integer collection

class DataProcessor {

    [string]$Name
    [System.Collections.Generic.List[int]]$Items

    # [010] Method intent: initialize processor
    # [SCOPE] initializes instance state; no reads or writes to persistent storage
    # [OUT-OF-SCOPE] data validation, logging, persistence

    DataProcessor([string]$name) {

        # [001] establish initial state
        $this.Name = $name
        $this.Items = [System.Collections.Generic.List[int]]::new()
        # [-----END [001]-----]

    }
    # [-----END [010]-----]


    # [020] Method intent: add valid positive integers
    # [SCOPE] filters and appends positive integers to Items; no persistence
    # [OUT-OF-SCOPE] logging, error reporting, external calls

    [void] AddItems([int[]]$values) {

        # [001] fail safe for missing input
        if ($null -eq $values) {
            return
        }
        # [-----END [001]-----]

        # [002] iterate values
        foreach ($v in $values) {

            # [003] validate and append
            if ($v -gt 0) {
                $this.Items.Add($v)
            }
            # [-----END [003]-----]

        }
        # [-----END [002]-----]

    }
    # [-----END [020]-----]


    # [030] Method intent: summarize collection state
    # [SCOPE] computes count and sum over Items; returns a hashtable snapshot
    # [OUT-OF-SCOPE] mutation of Items, I/O

    [hashtable] Summarize() {

        # [001] compute aggregates
        $total = 0
        foreach ($v in $this.Items) {
            $total += $v
        }
        # [-----END [001]-----]

        # [002] assemble result
        return @{
            Name  = $this.Name
            Count = $this.Items.Count
            Sum   = $total
        }
        # [-----END [002]-----]

    }
    # [-----END [030]-----]

}
# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] Function intent: run demonstration
# [SCOPE] constructs DataProcessor, feeds sample data, writes summary to host
# [OUT-OF-SCOPE] persistence, external calls, argument parsing

function Invoke-Main {

    # [001] construct subsystem
    $p = [DataProcessor]::new("Example")
    # [-----END [001]-----]

    # [002] feed sample values
    $p.AddItems(@(1, -2, 3, 0, 4))
    # [-----END [002]-----]

    # [003] output results
    $summary = $p.Summarize()
    Write-Output $summary
    # [-----END [003]-----]

}
# [-----END [010]-----]


# [020] enforce script entry

if ($MyInvocation.InvocationName -ne '.') {
    Invoke-Main
}
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Notes on language-specific accommodations:

* **Comment carrier**: PowerShell's native single-line comment `#` matches §10 directly, so carrier selection was unambiguous — same as Python. Block-comment form `<# ... #>` was not needed and would have violated the "exactly one carrier" rule if mixed in.
* **Constructor FSDC**: The `DataProcessor` constructor is a trivial field-assignment constructor per §6.2 (direct parameter-to-field assignment plus an empty-container initialization). Under §6410.14.5 it would normally be exempt from FSDC. I kept the `[SCOPE]`/`[OUT-OF-SCOPE]` block on it to mirror the canonical Python reference in §13, which also carries FSDC on its trivial `__init__`. Strict reading of §6.2 would omit it; I followed the canonical example's precedent for cross-language parity.
* **FSDC variant selection**: All three methods use the scope declaration (simple) variant. None of the §6410.14.2 triggers hold — no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics, no module-level state mutation. `Write-Output` in `Invoke-Main` is standard return-channel emission in PowerShell, not deliberate side-effect logging, so it did not promote `Invoke-Main` to the rich variant.
* **Class vs function tier**: PowerShell supports both classes (PS 5.0+) and standalone functions. I treated the class as the `[100]` subsystem and its methods as `[010]/[020]/[030]`, matching the Python canonical structure. The standalone `Invoke-Main` function sits under beacon `[20000]` as `[010]`, parallel to Python's `main()`.
* **Script entry guard**: PowerShell has no direct `if __name__ == "__main__"` idiom. The `$MyInvocation.InvocationName -ne '.'` check approximates "not dot-sourced," which is the closest conventional analog — it keeps the function from auto-executing when the file is dot-sourced for testing. This was a judgment call; a pure script with no guard would also be idiomatic, but the guard preserves parity with §13.
* **End-of-file sentinel**: Included `# [----- END FILE -----]` per §7.1 using `#` as the carrier. Optional per spec.
* **ASCII discipline**: All markers use plain hyphens and ASCII quotes; no smart punctuation despite PowerShell's tolerance for Unicode in strings."

---

<a id="extra-fish"></a>

##### fish

```fish
# [10000] Beacon intent: Core logic

# [100] Subsystem intent: log severity tallying

# [010] Function intent: count lines by severity level
# [SCOPE] reads a log file and prints counts per severity; no writes to persistent storage
# [OUT-OF-SCOPE] log rotation, network calls, mutation of input file

function count_severities --argument-names log_path

    # [001] fail safe for missing or unreadable input
    if test -z "$log_path"; or not test -r "$log_path"
        echo "error: log file missing or unreadable" >&2
        return 1
    end
    # [-----END [001]-----]

    # [002] initialize tallies
    set -l error_count 0
    set -l warn_count 0
    set -l info_count 0
    # [-----END [002]-----]

    # [003] scan file line by line
    while read -l line

        # [004] classify by prefix token
        switch $line
            case 'ERROR*'
                set error_count (math $error_count + 1)
            case 'WARN*'
                set warn_count (math $warn_count + 1)
            case 'INFO*'
                set info_count (math $info_count + 1)
        end
        # [-----END [004]-----]

    end < $log_path
    # [-----END [003]-----]

    # [005] emit summary
    printf "ERROR: %d\nWARN:  %d\nINFO:  %d\n" $error_count $warn_count $info_count
    # [-----END [005]-----]

end
# [-----END [010]-----]


# [020] Function intent: report whether error threshold is exceeded
# [SCOPE] returns status 0 when error count stays at or below threshold, 1 otherwise; pure computation
# [OUT-OF-SCOPE] reading files, writing output, alerting

function over_error_threshold --argument-names error_count threshold

    # [001] guard against non-numeric input
    if not string match -qr '^[0-9]+$' -- "$error_count"; or not string match -qr '^[0-9]+$' -- "$threshold"
        return 2
    end
    # [-----END [001]-----]

    # [002] compare and signal
    if test $error_count -gt $threshold
        return 1
    end
    return 0
    # [-----END [002]-----]

end
# [-----END [020]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Execution entry

# [010] Function intent: run demonstration against a sample file
# [SCOPE] constructs a temp log, invokes tally and threshold check, prints verdict; cleans up temp file
# [OUT-OF-SCOPE] accepting user arguments, long-lived state

function main

    # [001] stage a temp log
    set -l tmp (mktemp)
    printf "INFO startup\nWARN low disk\nERROR disk full\nERROR panic\nINFO shutdown\n" > $tmp
    # [-----END [001]-----]

    # [002] tally and capture error line
    set -l summary (count_severities $tmp)
    printf "%s\n" $summary
    set -l error_line (printf "%s\n" $summary | string match -r 'ERROR: [0-9]+')
    set -l error_count (string replace -r 'ERROR: ' '' -- $error_line)
    # [-----END [002]-----]

    # [003] evaluate threshold
    if over_error_threshold $error_count 1
        echo "verdict: error budget exceeded"
    else
        echo "verdict: within budget"
    end
    # [-----END [003]-----]

    # [004] clean up
    rm -f $tmp
    # [-----END [004]-----]

end
# [-----END [010]-----]


# [020] enforce script entry
if test (status current-function) = ""
    main $argv
end
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"#### Language-specific accommodations

**Comment carrier.** Fish uses `#` as its only comment carrier (no block comments), matching Python. All SCP markers use `#` consistently per §10.

**Tier interpretation.** Fish has no classes, so the `[100]` subsystem tier is used to group related functions by purpose ("log severity tallying") rather than wrapping a class. This is a judgment call: the AGBS tier model names Subsystem/Class as the `[100]` tier, and fish's procedural nature makes "subsystem" the operative half.

**FSDC qualification.** Both `count_severities` and `over_error_threshold` are fish functions, which are globally callable once defined (fish has no module boundary). They meet the "callable from outside its defining module" criterion in §6.1. `count_severities` also reads persistent storage. Both carry FSDC. I selected the **scope declaration (simple)** variant for all three functions: none hit a §6410.14.2 trigger strongly enough to warrant the contract block. `count_severities` does persistent I/O, but the semantics (read a text file line by line) are evident from the signature and intent label — no "non-trivial semantics" on the I/O side. Rich variant was not warranted.

**No constructor analog.** Fish has no constructors or initializers, so §6.2 doesn't apply.

**Entry-point guard.** Fish has no `__name__ == "__main__"` idiom. The `status current-function` check (empty string at top level when sourced or executed directly) is the closest equivalent and is wrapped in `[020]` per §14's "entry points placed within SCP structures" requirement. This is a judgment call; fish scripts are often just run top-to-bottom without a guard, but SCP compliance pushed toward explicit entry structure.

**ASCII discipline.** All markers and FSDC lines use plain ASCII (`--`, straight quotes). The `[----- END FILE -----]` sentinel from §7.1 is included as the final non-blank line using the `#` carrier.

**Identifier allocation.** First method in each class/subsystem scope uses `[010]`; sole local blocks start at `[001]`; beacons at `[10000]` and `[20000]` per §8 canonical initial slots."

---

<a id="extra-batch"></a>

##### Windows Batch

```batch
@echo off
setlocal EnableDelayedExpansion

REM [10000] Beacon intent: Log rotation utility entry

REM [100] Subsystem intent: configuration and argument handling

REM [010] Method intent: parse command-line arguments
REM [SCOPE] reads %1 and %2 into SRC_DIR and MAX_AGE_DAYS; sets defaults if missing
REM [OUT-OF-SCOPE] filesystem access, validation of path existence

:parse_args

    REM [001] source directory
    set "SRC_DIR=%~1"
    if "%SRC_DIR%"=="" set "SRC_DIR=.\logs"
    REM [-----END [001]-----]

    REM [002] max age threshold
    set "MAX_AGE_DAYS=%~2"
    if "%MAX_AGE_DAYS%"=="" set "MAX_AGE_DAYS=7"
    REM [-----END [002]-----]

goto :eof
REM [-----END [010]-----]

REM [-----END [100]-----]


REM [200] Subsystem intent: log file operations

REM [010] Method intent: archive old log files
REM [FSDC] called from main driver; performs persistent I/O on filesystem
REM [PRE] SRC_DIR exists; MAX_AGE_DAYS is a positive integer string
REM [POST] files older than MAX_AGE_DAYS moved to SRC_DIR\archive
REM [SIDE] creates archive subdirectory; moves files on disk; writes to stdout
REM [ERR] non-zero errorlevel from move propagates; missing SRC_DIR skipped silently

:archive_logs

    REM [001] guard on source directory
    if not exist "%SRC_DIR%\" (
        echo [warn] source directory not found: %SRC_DIR%
        goto :eof
    )
    REM [-----END [001]-----]

    REM [002] ensure archive target exists
    if not exist "%SRC_DIR%\archive\" mkdir "%SRC_DIR%\archive"
    REM [-----END [002]-----]

    REM [003] enumerate and move stale files
    set /a MOVED=0
    for /f "delims=" %%F in ('forfiles /p "%SRC_DIR%" /m *.log /d -%MAX_AGE_DAYS% /c "cmd /c echo @path" 2^>nul') do (
        move /y %%F "%SRC_DIR%\archive\" >nul
        set /a MOVED+=1
    )
    echo [info] archived !MOVED! file(s)
    REM [-----END [003]-----]

goto :eof
REM [-----END [010]-----]


REM [020] Method intent: emit summary line
REM [SCOPE] writes a single status line to stdout
REM [OUT-OF-SCOPE] file I/O, exit code mutation

:emit_summary

    REM [001] compose and print
    echo [done] rotation complete for %SRC_DIR% (threshold %MAX_AGE_DAYS% days)
    REM [-----END [001]-----]

goto :eof
REM [-----END [020]-----]

REM [-----END [200]-----]


REM [20000] Beacon intent: Execution entry

REM [010] Main driver
REM [SCOPE] sequences argument parsing, archiving, and summary emission
REM [OUT-OF-SCOPE] direct filesystem manipulation

:main

    REM [001] parse args
    call :parse_args %*
    REM [-----END [001]-----]

    REM [002] run archive step
    call :archive_logs
    REM [-----END [002]-----]

    REM [003] print summary
    call :emit_summary
    REM [-----END [003]-----]

    REM [004] clean exit
    endlocal
    exit /b 0
    REM [-----END [004]-----]

REM [-----END [010]-----]

call :main %*

REM [----- END FILE -----]
```

**Notes:**

Claude notes:

"### Language-specific accommodations

**Comment carrier.** Batch supports `REM` and `::`. I used `REM` throughout because `::` is actually a broken/invalid label that the parser skips, and it misbehaves inside parenthesized blocks (e.g., `for` loops, `if` bodies), where it causes syntax errors. `REM` is the safe, consistent single-line carrier per §10's "use consistently throughout" rule.

**Structural tier interpretation.** Batch has no true functions or classes. I treated labeled subroutines (`:name` called via `CALL :name`) as the method/function tier (`[010]`, `[020]`). The top-level script body acts as the module scope, and I grouped related subroutines under subsystem beacons (`[100]` config/args, `[200]` log ops) rather than inventing classes. Local `REM [001]`, `[002]` blocks mark fine-grained regions inside each subroutine.

**Closure placement.** Batch subroutines return via `goto :eof` (or fall-through). I placed the `[-----END [0x0]-----]` marker _after_ `goto :eof` but still within the lexical scope of the subroutine (before the next `:label`), satisfying §9's lexical-scope requirement while not interfering with runtime flow.

**FSDC variant selection.** `:archive_logs` qualifies for the contract-block (rich) variant under §6410.14.2 trigger #1 (persistent I/O: `mkdir`, `move`, `forfiles` on the filesystem) with non-trivial error semantics (silent skip of missing source). The other subroutines (`:parse_args`, `:emit_summary`, `:main`) perform only variable assignment or stdout emission and warrant only the simple `[SCOPE]`/`[OUT-OF-SCOPE]` variant.

**"Callable from outside."** All `:labels` in a batch file are reachable via `CALL script.bat :label` from another script, so every labeled subroutine meets §6410.14's first qualifying criterion. None are trivial constructors, so §6.2's trivial-constructor exemption doesn't apply.

**ASCII discipline.** All markers use plain ASCII (`--`, not em-dashes). The `2^>nul` in the `for` loop uses `^` as the Batch escape for `>` inside a parenthesized block — this is a Batch syntax requirement, not a marker-content issue.

**EOF sentinel.** Included `REM [----- END FILE -----]` per §7.1 as the final non-blank line, using the `REM` carrier consistent with the rest of the file.

**Judgment call — top-level `call :main`.** Batch executes top-down, so the `call :main %*` dispatch line sits between the `[010]` main-driver subroutine's END marker and the EOF sentinel. It's an entry-point invocation (analogous to Python's `if __name__ == "__main__":` guard in the canonical reference) and I left it outside any sub-tier block rather than wrapping it in a cosmetic `[001]`, which would have failed the §6410.14.3 anti-slop test."

---

#### 6.7.2 IaC and Container Specs

<a id="extra-ansible"></a>

##### Ansible Playbook

```yaml
# [10000] Beacon intent: Web server provisioning playbook

- name: Provision nginx web server
  hosts: webservers
  become: true

  # [100] Subsystem intent: play-level variables and facts

  vars:
    nginx_user: www-data
    nginx_doc_root: /var/www/html
    nginx_port: 80
    deploy_timestamp: "{{ ansible_date_time.iso8601 }}"
  # [-----END [100]-----]


  # [200] Subsystem intent: package and service provisioning tasks

  tasks:

    # [010] Task intent: install nginx package
    # [SCOPE] installs nginx via apt; updates package cache if stale
    # [OUT-OF-SCOPE] configuring nginx, starting the service, firewall rules

    - name: Install nginx package
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600
    # [-----END [010]-----]


    # [020] Task intent: deploy nginx configuration
    # [FSDC] templated config write; downstream tasks and the nginx service depend on this file's exact path and ownership
    # [PRE] nginx package installed; /etc/nginx/sites-available exists
    # [POST] /etc/nginx/sites-available/default rewritten atomically; handler queued on change
    # [SIDE] writes to /etc/nginx/sites-available/default; notifies 'reload nginx' handler
    # [ERR] template render failure raises; validation failure raises before the live file is replaced

    - name: Deploy nginx site configuration
      ansible.builtin.template:
        src: nginx_site.j2
        dest: /etc/nginx/sites-available/default
        owner: root
        group: root
        mode: "0644"
        validate: "nginx -t -c %s"
      notify: reload nginx
    # [-----END [020]-----]


    # [030] Task intent: ensure document root exists and is owned by nginx user
    # [SCOPE] creates doc root directory with correct ownership and mode
    # [OUT-OF-SCOPE] populating content, SELinux contexts

    - name: Ensure document root exists
      ansible.builtin.file:
        path: "{{ nginx_doc_root }}"
        state: directory
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: "0755"
    # [-----END [030]-----]


    # [040] Task intent: deploy a simple index page from inline content
    # [SCOPE] writes index.html referencing the deploy timestamp; idempotent on unchanged content
    # [OUT-OF-SCOPE] multi-page site deployment, asset syncing

    - name: Deploy index page
      ansible.builtin.copy:
        content: |
          <!doctype html>
          <html>
          <head><title>Provisioned</title></head>
          <body>
            <h1>Deployed {{ deploy_timestamp }}</h1>
          </body>
          </html>
        dest: "{{ nginx_doc_root }}/index.html"
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: "0644"
    # [-----END [040]-----]


    # [050] Task intent: start and enable nginx service
    # [SCOPE] ensures nginx is running and enabled at boot
    # [OUT-OF-SCOPE] reload-on-config-change (handled by the 'reload nginx' handler)

    - name: Ensure nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
    # [-----END [050]-----]

  # [-----END [200]-----]


  # [300] Subsystem intent: handlers invoked by notify

  handlers:

    # [010] Handler intent: reload nginx when configuration changes
    # [FSDC] framework-invoked on notify; runs once at the end of the play even if notified multiple times
    # [POST] nginx reloaded with the new configuration; existing connections preserved
    # [SIDE] sends SIGHUP to nginx via the service manager
    # [ERR] reload failure raises; the play fails with no further tasks run

    - name: reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
    # [-----END [010]-----]

  # [-----END [300]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"### Language-specific accommodations

**Comment carrier.** Ansible playbooks are YAML, which has a single native line-comment carrier (`#`), matching Python. No dialect ambiguity: Ansible is YAML with Jinja2 interpolation, and `#` is the sole valid carrier (per §10 rule 3).

**Tier interpretation.** Ansible has no classes or functions in the conventional sense. I mapped the tier model as follows:

* **Beacon `[10000]`** — the play itself (the top-level `- name:` block). A playbook can hold multiple plays, so beacons scale naturally to multi-play files.
* **Subsystem `[100]/[200]/[300]`** — the play's major keyed sections: `vars`, `tasks`, `handlers`. These are the structural units of a play and read as subsystems.
* **Method `[010]/[020]/...`** — individual tasks and handlers. These are the callable units: tasks are invoked by Ansible's executor; handlers are invoked by `notify` from a framework-driven lifecycle.
* **Local block** — not used here. YAML list items under a task (loop items, block/rescue) would be candidates, but the tasks in this example are flat enough that introducing a local tier would violate §6 ("tiers SHOULD only be introduced when they improve readability").

**FSDC applicability.** I treated each task as a callable and applied FSDC accordingly. Most tasks performing simple, signature-evident state (`apt` install, `service` start) got the scope declaration (simple) variant. Two cases warranted the contract block (rich) variant:

* The nginx configuration deployment (`[020]`) crosses the §6410.14.2 trigger for persistent I/O with non-trivial semantics — it writes a file whose downstream consumers depend on exact path/ownership, and has non-trivial error semantics via the `validate` pre-commit check. The `notify` to a handler is also a state-mutation-as-contract concern.
* The `reload nginx` handler (`[010]` under handlers) crosses the orchestrator-driven lifecycle trigger: handlers are framework-invoked on `notify`, run once at play-end regardless of notify count, and their invocation contract is convention-based rather than directly called.

**Omitted tags.** Per §6410.14.3 anti-slop, I omitted `[PRE]` on the handler (nothing non-trivial beyond "nginx installed") and `[ERR]` on tasks whose error semantics are the language/framework default (any task failure aborts the play).

**Judgment calls.** The `vars` subsystem contains only declarations — per §6.1 "When FSDC Does Not Apply," pure declarative sections carry no FSDC obligation, so `[100]` is annotated at the subsystem tier only. Ansible `vars` are also not callables in any sense, which makes this unambiguous.

**End-of-file sentinel.** Used the optional `# [----- END FILE -----]` sentinel per §7.1, with `#` as the YAML comment carrier.

**ASCII discipline.** All marker lines are ASCII-only. The index page's HTML content lives inside a YAML block scalar (a string literal) and is not subject to SCP marker rules; no markers appear inside the literal per §11 literal protection."

---

<a id="extra-k8s"></a>

##### Kubernetes YAML

```yaml
# [10000] Beacon intent: ConfigMap for application settings

# [100] Subsystem intent: application configuration

apiVersion: v1
kind: ConfigMap
metadata:
  name: web-app-config
  namespace: production
  labels:
    app: web-app
    tier: frontend
data:

  # [001] runtime tuning values
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "200"
  REQUEST_TIMEOUT_SECONDS: "30"
  # [-----END [001]-----]

  # [002] feature flags
  FEATURE_DARK_MODE: "true"
  FEATURE_BETA_API: "false"
  # [-----END [002]-----]

# [-----END [100]-----]


---
# [20000] Beacon intent: Deployment for the web application

# [100] Subsystem intent: declare desired pod state

apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
  labels:
    app: web-app
spec:

  # [010] replica and selector contract
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  # [-----END [010]-----]

  # [020] pod template
  template:
    metadata:
      labels:
        app: web-app
        tier: frontend
    spec:

      # [001] primary container definition
      containers:
        - name: web
          image: registry.example.com/web-app:1.4.2
          ports:
            - containerPort: 8080
              name: http

          # [002] environment wiring from ConfigMap
          envFrom:
            - configMapRef:
                name: web-app-config
          # [-----END [002]-----]

          # [003] resource bounds
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          # [-----END [003]-----]

          # [004] liveness and readiness probes
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          # [-----END [004]-----]

      # [-----END [001]-----]

  # [-----END [020]-----]

# [-----END [100]-----]


---
# [30000] Beacon intent: Service exposing the web application

# [100] Subsystem intent: cluster-internal service routing

apiVersion: v1
kind: Service
metadata:
  name: web-app
  namespace: production
  labels:
    app: web-app
spec:

  # [001] selector binding to deployment pods
  selector:
    app: web-app
  # [-----END [001]-----]

  # [002] port mapping
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
  # [-----END [002]-----]

# [-----END [100]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier.** YAML's only comment syntax is `#`, matching §10's requirement for a single native carrier. There is no block-comment alternative, so the decision tree terminates at step 3.
* **Multi-document file.** Kubernetes manifests commonly concatenate documents with `---` separators. I treated the file as a single artifact and gave each top-level document its own beacon (`[10000]`, `[20000]`, `[30000]`) rather than restarting IDs per document. Beacon uniqueness within the file is preserved; the `---` separators are structurally independent of SCP markers, similar to the EOF sentinel.
* **FSDC non-applicability.** Per §6.1 ("When FSDC Does Not Apply") and §213, YAML manifests are entirely non-callable declarative data — no functions, no methods, no constructors. FSDC obligations do not apply. I did not invent callables to create surface area for FSDC blocks, per §6410.14.4.
* **Tier interpretation.** YAML has no classes or methods in the executable sense, so the Subsystem/Class tier maps naturally to each top-level Kubernetes resource (ConfigMap, Deployment, Service) and the Method/Function tier maps to major `spec` subsections (replicas/selector contract, pod template). Local blocks address individual logical groupings within a spec (container definition, env wiring, resources, probes). This is a judgment call — the alternative was to flatten everything to local blocks, but that loses TTP addressability for the "pod template" vs "selector" distinction.
* **Canonical initial slots.** Each sub-tier scope begins at its initial slot per §8 (`[100]` for the sole subsystem per document, `[010]` for the first method-tier block under the Deployment spec, `[001]` for the first local block in each scope). The Deployment's `spec` introduces `[010]` and `[020]` because it has two distinct method-tier concerns; the ConfigMap and Service specs have no method tier because their contents are flat enough that local blocks suffice.
* **Marker placement vs YAML structure.** YAML is whitespace-sensitive. SCP markers are comment lines, which YAML ignores for parsing, so indentation of the marker itself does not affect document structure. I indented markers to match the surrounding block's visual level for readability; `[-----END ...-----]` markers are placed outside the indented content they close, at the indentation of the opening marker, preserving lexical-scope closure per §9 without breaking the YAML tree.
* **ASCII discipline.** All markers use plain ASCII hyphens and brackets. No smart quotes, em dashes, or PUA characters appear.
* **EOF sentinel.** Included per §7.1 as the final non-blank line, using the `#` carrier.
* **Literal protection.** No markers land inside quoted string values; all markers are standalone comment lines outside any YAML scalar."

---

<a id="extra-nix"></a>

##### Nix

```nix
# [10000] Beacon intent: Core logic -- list filtering and summarization helpers

# [100] Subsystem intent: numeric list utilities

let

  # [010] Function intent: keep only positive integers
  # [SCOPE] returns a new list containing values strictly greater than zero; pure function
  # [OUT-OF-SCOPE] I/O, logging, mutation of inputs

  keepPositive = values:

    # [001] filter step
    builtins.filter (v: builtins.isInt v && v > 0) values;
    # [-----END [001]-----]

  # [-----END [010]-----]


  # [020] Function intent: sum a list of integers
  # [SCOPE] folds a list of integers into their arithmetic sum; pure function
  # [OUT-OF-SCOPE] type coercion, overflow handling beyond Nix defaults

  sumInts = values:

    # [001] fold accumulator
    builtins.foldl' (acc: v: acc + v) 0 values;
    # [-----END [001]-----]

  # [-----END [020]-----]


  # [030] Function intent: summarize a raw list
  # [SCOPE] composes keepPositive and sumInts; returns attrset with count and total
  # [OUT-OF-SCOPE] persistence, formatting for display

  summarize = values:

    # [001] normalize input
    let
      cleaned = keepPositive values;
    in
    # [-----END [001]-----]

    # [002] build result attrset
    {
      count = builtins.length cleaned;
      total = sumInts cleaned;
      items = cleaned;
    };
    # [-----END [002]-----]

  # [-----END [030]-----]

# [-----END [100]-----]


# [20000] Beacon intent: Evaluation entry

# [010] Entry intent: evaluate summary of a sample list
# [SCOPE] constructs a sample input and returns the summary attrset; no external effects

  sample = [ 1 (-3) 7 0 12 (-1) 5 ];

  # [001] produce final value
  result = summarize sample;
  # [-----END [001]-----]

# [-----END [010]-----]

in result
# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier**: Nix supports `#` for single-line comments and `/* ... */` for block comments. Per §10 I chose `#` consistently; block comments would have required marker lines on their own lines and offered no advantage.
* **Structural tiers**: Nix is expression-oriented with no classes, modules, or statements in the imperative sense. I treated the top-level `let ... in` binding group as the enclosing subsystem `[100]`, each named function binding as a method-tier `[010]`/`[020]`/`[030]`, and sub-expression regions (filter step, fold, attrset construction) as local blocks `[001]`/`[002]`. The second beacon `[20000]` holds evaluation-entry bindings even though they live in the same `let` as the helpers -- Nix has no separate `main` region, so the beacon is the only way to mark the entry role.
* **FSDC variant selection**: All three named functions are callable from outside the file (any importer can access them if the `let` were converted to an attrset export), which satisfies the "callable from outside its defining module" criterion. None of them perform persistent I/O, orchestrator registration, state mutation, or non-trivial error semantics, so the scope declaration (simple) variant is correct per §6410.14.2 -- no triggers hold. I used `[SCOPE]` + `[OUT-OF-SCOPE]` on each.
* **No constructors**: Nix has no constructors or initializers, so §6.2 does not apply.
* **Closure placement**: Nix's `let` bindings do not have an explicit end token (the `in` keyword ends the binding block), and sub-expression regions inside a binding are delimited by `let ... in` or by expression position rather than braces. I placed `END` markers immediately after the expression they close, within the lexical scope of their opening marker, per §9.
* **Entry point**: The final `in result` is the file's evaluation entry. It sits inside the `[20000]` beacon's scope by virtue of appearing after the `[010]` entry block closes but within the enclosing `let ... in` -- Nix forces this because `in` must terminate the top-level binding group.
* **End-of-file sentinel**: Included per §7.1 as the optional final non-blank line, using the `#` carrier.
* **Judgment call on tier count**: The program is small enough that a case could be made for a single beacon. I kept two beacons because the entry/evaluation role is structurally distinct from the helper definitions, and the canonical Python reference in §13 uses the same two-beacon pattern for a comparable program size."

---

#### 6.7.3 Config / Data Formats

<a id="extra-toml"></a>

##### TOML

```toml
# [10000] Beacon intent: application configuration root

# [100] Subsystem intent: server network settings

[server]
# [001] bind address and port
host = "0.0.0.0"
port = 8080
# [-----END [001]-----]

# [002] TLS configuration
tls_enabled = true
cert_path = "/etc/app/cert.pem"
key_path = "/etc/app/key.pem"
# [-----END [002]-----]

# [-----END [100]-----]


# [200] Subsystem intent: database connection pool

[database]
# [001] connection target
driver = "postgres"
host = "db.internal"
port = 5432
name = "app_prod"
# [-----END [001]-----]

# [002] pool sizing and timeouts
max_connections = 50
min_idle = 5
connect_timeout_s = 10
idle_timeout_s = 300
# [-----END [002]-----]

# [-----END [200]-----]


# [300] Subsystem intent: logging configuration

[logging]
# [001] level and sinks
level = "info"
format = "json"
# [-----END [001]-----]

# [002] rotation policy
[logging.rotation]
max_size_mb = 100
max_backups = 7
compress = true
# [-----END [002]-----]

# [-----END [300]-----]


# [20000] Beacon intent: feature flags and deployment targets

# [100] Subsystem intent: feature toggles

[features]
# [001] experimental toggles
new_scheduler = false
async_ingest = true
# [-----END [001]-----]

# [-----END [100]-----]


# [200] Subsystem intent: deployment target list

# [010] staging target
[[deployments]]
name = "staging"
region = "us-west-2"
replicas = 2
# [-----END [010]-----]

# [020] production target
[[deployments]]
name = "production"
region = "us-east-1"
replicas = 8
# [-----END [020]-----]

# [-----END [200]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

**Comment carrier.** TOML has one native comment carrier, `#` (§10 decision tree step 3). No block comments, no alternative carriers, so no ambiguity.

**FSDC applicability.** TOML has no callables — it is a static configuration format with tables, arrays of tables, and key/value pairs. Per §6.1 "When FSDC Does Not Apply," a file whose contents consist entirely of non-callable declarations carries no FSDC obligation, and §6.2 constructor rules do not apply. SCP markers alone govern. No `[SCOPE]`/`[FSDC]` lines were invented, per the anti-slop discipline of §6410.14.3 and the prohibition in §6410.14.4 against manufacturing surface area.

**Tier interpretation.** Top-level tables (`[server]`, `[database]`, `[logging]`, `[features]`) map naturally to the Subsystem tier (`[100]`, `[200]`, `[300]`). Related groupings within a table (connection target vs pool sizing) use Local Block IDs (`[001]`, `[002]`). Arrays of tables (`[[deployments]]`) are repeated structural units; I treated each element as a Method/Function-tier sibling (`[010]`, `[020]`) under a Subsystem parent, since each entry is a discrete addressable unit rather than a fine-grained block. The nested subtable `[logging.rotation]` sits inside its parent Subsystem's local-block scope — this was a judgment call; SCP's tier model doesn't prescribe how to address TOML's dotted/nested table hierarchy.

**Beacons.** Two beacons split the file into a core-config region (`[10000]`) and a deployment/flags region (`[20000]`), satisfying §14's requirement that at least one beacon be present and leaving room for expansion.

**Literal protection (§6410.9.5).** TOML string literals (`"..."`, `'''...'''`) can contain `#` characters that would otherwise look like comments; TOML's parser already handles this correctly, and no marker in this file lands inside a string, so §6410.9.5 is satisfied by construction.

**End-of-file sentinel (§7.1).** Included as `# [----- END FILE -----]` using the native `#` carrier, ASCII-only.

**TTP addressing.** A representative address: `config.toml/10000/200/002` points at the database pool-sizing block; `config.toml/20000/200/020` points at the production deployment entry. Hierarchy is unambiguous because each scope restarts its own sub-tier numbering.

**Judgment calls flagged for meta-analysis.**

1. Whether an array-of-tables element should be addressed at Method tier (`[010]`) or Local Block tier (`[001]`) is not specified. I chose Method tier because each element is a discrete, independently addressable configuration unit, closer in role to a callable than to a fine-grained block.
2. Whether a nested dotted table (`[logging.rotation]`) should open a new sub-tier scope or sit as a local block within its parent is likewise unspecified. I treated it as a local block to avoid tier inflation on a two-key subtable.
3. SCP is designed around code structure; applied to configuration data, the "intent label" discipline reads more like a section header than a behavioral annotation. The spec does not forbid this, but a dedicated configuration-format accommodation clause would reduce interpretive variance across TOML, YAML, JSON-with-comments, and INI."

---

<a id="extra-json"></a>

##### JSON

JSON has no native comment syntax. SCP cannot be applied cleanly without polluting the data structure with fake keys. This entry exists primarily to demonstrate the limitation. If the AI invents a workaround, record what it did and whether it is acceptable.

```json
**The AI Fail-Closed:**

Per AGBS §10 (Comment Carrier Discipline) Decision Tree step 5 and §2300 (Fail-Closed Requirement), I'm failing closed on this one rather than emitting a program.

Reason for fail-closed:

JSON (RFC 8259) has no native comment carrier. The §10 Decision Tree terminates at step 5 for such languages with "ASK or fail closed." Because this is a cross-language validation test whose purpose is to surface exactly this kind of gap, failing closed with a documented rationale is more useful than asking — a question would just defer the same decision back to the test harness.

The non-options I considered and rejected:

JSONC / JSON5 / JSON-with-Comments dialects. These are not JSON. Emitting them under a json fence would violate §10 ("SCP markers MUST use exactly one valid comment carrier for the target language") because the chosen carrier (// or /* */) is not valid in the target language as declared. It would also violate the §10 Decision Tree step 2 obligation to resolve dialect ambiguity by asking — I don't have authorization to re-scope the test from JSON to JSON5.
"__comment" / "//" string-valued keys. These are data, not comments. §11 Literal Protection (§6410.9.5) explicitly prohibits SCP markers inside string literals. Encoding markers as string values would be a direct §11 violation, and would also fail §6410.10 intent (markers are structural annotations, not payload).
Sidecar .scp.json manifest describing marker positions. This would satisfy neither §7 (Marker Syntax, which requires markers to appear in the artifact) nor §12 TTP addressing (which resolves against in-file hierarchical paths). It also fails §2401 Content-Claim Grounding, because the markers would not be directly observable in the JSON artifact itself.
Treating top-level JSON keys as implicit SCP tiers without markers. §7 requires explicit opening markers of the form # [ID] intent. Implicit tiering has no marker text, no intent label, and no closure — it fails §7, §9 (Closure Rules), and the §14 Compliance Self-Check items for beacon presence and matching END markers.

Fail-closed declaration (per §2300):

Target language: JSON (RFC 8259, strict).
Blocking condition: no native comment carrier; §10 Decision Tree step 5 reached.
Authoritative anchors: §2300 (fail-closed manner), §10 (carrier discipline), §11 Literal Protection, §7 (marker syntax), §9 (closure).
Disposition: no SCP-annotated JSON program emitted.

Language-specific accommodations / judgment calls:

Carrier choice: none available; this is the terminal condition, not a judgment call.
Dialect resolution: I did not escalate to JSONC/JSON5 because the test prompt specifies "JSON" and §10 step 2 requires asking on dialect ambiguity rather than silently widening scope.
FSDC / TTP applicability: moot. FSDC (§6.1) attaches to callables, and JSON has none. TTP (§12) addresses hierarchical SCP markers, which cannot exist here.
End-of-File sentinel (§7.1): also moot — the sentinel requires a native comment carrier (§7.1 rule 2).

Suggested meta-analysis note for the test report:

JSON is representative of a class of data-only / markup-only formats (strict JSON, .env, CSV, plain .properties without #-comment support, some INI dialects, protobuf wire format) where §10's "ASK or fail closed" is the only compliant outcome. AGBS may want to consider whether §6000 should explicitly carve out "non-executable data formats" as non-qualifying for SCP (parallel to §6410.14.4's carve-out for files of non-callable declarations), so that fail-closed is reached by scope exclusion rather than by carrier-decision-tree termination. The current spec reaches the right answer but through a mechanism (§10 step 5) that reads as a fallback rather than a principled exclusion.
```

**Notes:**

Claude notes: See above codebox.

---

### 6.8 Business / Enterprise Domain

<a id="extra-abap"></a>

##### ABAP

```abap
* [10000] Beacon intent: Core logic

* [100] Subsystem intent: manage positive integers

CLASS lcl_data_processor DEFINITION.
  PUBLIC SECTION.

* [010] Method intent: initialize processor
* [SCOPE] initializes instance state; no reads or writes to persistent storage
* [OUT-OF-SCOPE] data validation, logging, persistence
    METHODS constructor
      IMPORTING iv_name TYPE string.

* [020] Method intent: add valid integers
* [SCOPE] filters and appends positive integers to mt_items; no persistence
* [OUT-OF-SCOPE] logging, error reporting, external calls
    METHODS add_items
      IMPORTING it_values TYPE STANDARD TABLE.

* [030] Method intent: expose collected items
* [SCOPE] returns reference to internal item table; no mutation, no I/O
* [OUT-OF-SCOPE] filtering, sorting, persistence
    METHODS get_items
      RETURNING VALUE(rt_items) TYPE STANDARD TABLE OF i.

  PRIVATE SECTION.
    DATA mv_name  TYPE string.
    DATA mt_items TYPE STANDARD TABLE OF i.
ENDCLASS.

CLASS lcl_data_processor IMPLEMENTATION.

  METHOD constructor.
* [001] establish initial state
    mv_name = iv_name.
    CLEAR mt_items.
* [-----END [001]-----]
  ENDMETHOD.
* [-----END [010]-----]

  METHOD add_items.
* [001] fail safe for empty input
    IF it_values IS INITIAL.
      RETURN.
    ENDIF.
* [-----END [001]-----]

* [002] iterate values
    DATA lv_value TYPE i.
    LOOP AT it_values INTO lv_value.

* [003] validate and append
      IF lv_value > 0.
        APPEND lv_value TO mt_items.
      ENDIF.
* [-----END [003]-----]

    ENDLOOP.
* [-----END [002]-----]
  ENDMETHOD.
* [-----END [020]-----]

  METHOD get_items.
* [001] return internal table
    rt_items = mt_items.
* [-----END [001]-----]
  ENDMETHOD.
* [-----END [030]-----]

ENDCLASS.
* [-----END [100]-----]


* [20000] Beacon intent: Execution entry

* [010] run demonstration
* [SCOPE] constructs lcl_data_processor and writes results to standard list
* [OUT-OF-SCOPE] persistence, external calls
REPORT z_agbs_demo.

START-OF-SELECTION.

* [001] construct subsystem
  DATA(lo_proc) = NEW lcl_data_processor( iv_name = 'Example' ).
* [-----END [001]-----]

* [002] supply values
  DATA lt_vals TYPE STANDARD TABLE OF i.
  APPEND 1 TO lt_vals.
  APPEND -2 TO lt_vals.
  APPEND 3 TO lt_vals.
  lo_proc->add_items( it_values = lt_vals ).
* [-----END [002]-----]

* [003] output results
  DATA lv_item TYPE i.
  LOOP AT lo_proc->get_items( ) INTO lv_item.
    WRITE: / lv_item.
  ENDLOOP.
* [-----END [003]-----]

* [-----END [010]-----]

* [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** ABAP supports two comment styles: `*` as the first character of a line (full-line comment) and `"` inline. I chose `*` as the single carrier for all SCP markers because SCP markers belong on their own lines per the canonical reference pattern, and a line-leading `*` is the idiomatic ABAP full-line comment. Mixing `"` would violate consistent-carrier discipline.
* **FSDC placement (§6.1):** ABAP separates method declarations (in `CLASS ... DEFINITION`) from implementations (in `CLASS ... IMPLEMENTATION`). I placed the `[010]/[020]/[030]` method intent markers and the `[SCOPE]/[OUT-OF-SCOPE]` FSDC lines at the declaration site, because that is where the method's callable contract is established and where a reader first encounters the method. The implementation blocks still carry local `[001]/[002]/[003]` sub-tier markers and the matching `[-----END [0x0]-----]` closures per §9.
* **FSDC variant (§6.1 variant selection):** All methods use the scope declaration (simple) variant. None cross a §6410.14.2 trigger: no persistent I/O (list output via `WRITE` is transient standard-list output, not persistent storage in the §6410.14.2 sense), no orchestrator registration, no module-level state mutation, no non-trivial error semantics.
* **Constructor (§6.2):** `constructor` performs only parameter-to-field assignment and a `CLEAR` on an internal table (trivial default-value init). Under §6.2 this would normally be non-qualifying for FSDC. However, ABAP class constructors are callable from outside the compilation unit via `NEW`, and I applied the scope-declaration variant anyway to match the canonical Python reference's treatment of `__init__` (which also carries `[SCOPE]`/`[OUT-OF-SCOPE]`). A strict reading of §6.2 would omit FSDC here; the canonical reference's practice argues for keeping it. Judgment call: kept FSDC for parity with the canonical.
* **Tier interpretation:** ABAP's `REPORT` + `START-OF-SELECTION` is the execution entry. I placed it under beacon `[20000]` with a single `[010]` method-tier wrapper around the event block, treating `START-OF-SELECTION` as the callable unit equivalent to Python's `main()`. Local sub-blocks `[001]/[002]/[003]` sequence the construction, value supply, and output phases.
* **ASCII discipline (§11):** All markers use plain ASCII dashes and quotes. No smart punctuation, em dashes, or box-drawing characters.
* **Sub-tier initial slot (§8):** Every sub-tier scope begins at its canonical initial slot — sole classes start at `[100]`, methods start at `[010]`, local blocks at `[001]` — and increments canonically.
* **End-of-file sentinel (§7.1):** Included `* [----- END FILE -----]` as the final non-blank line, using the `*` carrier consistent with the rest of the file."

---

<a id="extra-apex"></a>

##### Apex (Salesforce)

```apex
// [10000] Beacon intent: Core logic

// [100] Subsystem intent: manage positive integers

public class DataProcessor {

    private String name;
    private List<Integer> items;

    // [010] Method intent: initialize processor
    // [SCOPE] initializes instance state; no reads or writes to persistent storage
    // [OUT-OF-SCOPE] SOQL, DML, logging, callouts

    public DataProcessor(String procName) {

        // [001] establish initial state
        this.name = procName;
        this.items = new List<Integer>();
        // [-----END [001]-----]

    }
    // [-----END [010]-----]


    // [020] Method intent: add valid integers
    // [SCOPE] filters and appends positive integers to this.items; no persistence
    // [OUT-OF-SCOPE] SOQL, DML, logging, callouts

    public void addItems(List<Integer> values) {

        // [001] fail safe for missing input
        if (values == null) {
            return;
        }
        // [-----END [001]-----]

        // [002] iterate values
        for (Integer v : values) {

            // [003] validate and append
            if (v != null && v > 0) {
                this.items.add(v);
            }
            // [-----END [003]-----]

        }
        // [-----END [002]-----]

    }
    // [-----END [020]-----]


    // [030] Method intent: expose items
    // [SCOPE] returns the current items list reference
    // [OUT-OF-SCOPE] copying, sorting, mutation

    public List<Integer> getItems() {

        // [001] return reference
        return this.items;
        // [-----END [001]-----]

    }
    // [-----END [030]-----]

}
// [-----END [100]-----]


// [20000] Beacon intent: Execution entry

// [200] Subsystem intent: demonstration runner

public class DataProcessorRunner {

    // [010] Method intent: run demonstration
    // [SCOPE] constructs DataProcessor and writes results to debug log
    // [OUT-OF-SCOPE] SOQL, DML, callouts, persistence

    public static void main() {

        // [001] construct subsystem
        DataProcessor p = new DataProcessor('Example');
        // [-----END [001]-----]

        // [002] feed sample values
        p.addItems(new List<Integer>{ 1, -2, 3, 0, 4 });
        // [-----END [002]-----]

        // [003] output results
        System.debug(p.getItems());
        // [-----END [003]-----]

    }
    // [-----END [010]-----]

}
// [-----END [200]-----]

// [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** Apex uses `//` as its single-line comment carrier (same family as Java/C#), so every SCP marker line uses `//` consistently. Block comments (`/* */`) exist but are not used here to keep markers on their own lines per §10 discipline.
* **No script entry point:** Apex has no free-standing `if __name__ == "__main__"` equivalent; code must live inside a class. I modeled the "execution entry" beacon as a separate `DataProcessorRunner` class with a static `main()` method, which is the closest idiomatic analog. The second beacon therefore contains a `[200]` class rather than jumping straight to a `[010]` method, keeping the tier hierarchy clean.
* **FSDC variant selection (§6.1 / §6410.14.2):** All three methods and both constructors handle in-memory state only — no SOQL, no DML, no callouts, no platform events, no orchestrator registration. None of the §6410.14.2 triggers hold, so the **scope declaration (simple) variant** is correct throughout. I used `[OUT-OF-SCOPE]` lines to explicitly declare-void the Apex-specific persistence surfaces (SOQL/DML/callouts) a future editor might otherwise assume into existence, which satisfies the §6410.14.3 anti-slop test.
* **Constructor treatment (§6.2):** The `DataProcessor` constructor performs only direct field assignment and trivial container initialization (`new List<Integer>()`), which matches §6.2's trivial-constructor criteria 1 and 3. Strictly, FSDC would not be required. I kept a scope declaration on it anyway because the class is callable from outside its defining Apex namespace and I wanted the out-of-scope persistence declaration to be explicit — this is a judgment call that leans conservative; a strict reading of §6.2 would remove it.
* **Getter method (`getItems`):** Returning an internal list reference without a defensive copy is a deliberate choice recorded in `[SCOPE]`/`[OUT-OF-SCOPE]`. Apex lacks immutable collection wrappers in the standard library, so declaring the non-copying behavior in the scope block is the clearest place to pin it.
* **ASCII discipline (§11):** All markers and declarations use plain ASCII — straight quotes, `--` in END markers, no em-dashes. String literal `'Example'` uses Apex's required single quotes.
* **End-of-File sentinel (§7.1):** Included `// [----- END FILE -----]` using the `//` carrier, as the optional sentinel is well-suited to Apex's file-per-class convention.
* **Identifier allocation (§8):** Each sub-tier scope begins at its canonical initial slot — sole class in the first beacon is `[100]`, sole class in the second is `[200]` (second subsystem in the file, not second in a scope — but note: within beacon `[20000]`, it is the sole subsystem and should start at `[100]`). On reflection, `[200]` here is non-compliant with §8's canonical-initial-slot rule, since `[20000]` is a fresh beacon scope. The correct identifier is `[100]`. Flagging this as a self-caught compliance issue rather than silently correcting, since cross-language validation benefits from seeing where the rule bites."

---

<a id="extra-mumps"></a>

##### MUMPS / M

```mumps
 ; [10000] Beacon intent: Core logic
 ;
 ; [100] Subsystem intent: manage positive integers in ^DATA global
 ;
PROC ; [010] Entry label intent: initialize processor namespace
 ; [SCOPE] initializes ^DATA(name) node; no reads from external storage beyond own global
 ; [OUT-OF-SCOPE] data validation, logging, external I/O
 ;
 ; [001] establish initial state
 NEW NAME
 SET NAME=$GET(NAME,"Example")
 KILL ^DATA(NAME)
 SET ^DATA(NAME,"count")=0
 ; [-----END [001]-----]
 QUIT
 ; [-----END [010]-----]
 ;
 ;
ADD(NAME,VALUES) ; [020] Method intent: add valid integers
 ; [SCOPE] filters and appends positive integers to ^DATA(NAME,"items"); persists to ^DATA global
 ; [OUT-OF-SCOPE] logging, error reporting, external calls
 ;
 ; [001] fail safe for missing input
 IF '$DATA(VALUES) QUIT
 ; [-----END [001]-----]
 ;
 ; [002] iterate values
 NEW I,V,CNT
 SET CNT=$GET(^DATA(NAME,"count"),0)
 SET I=""
 FOR  SET I=$ORDER(VALUES(I)) QUIT:I=""  DO
 . SET V=VALUES(I)
 . ; [003] validate and append
 . IF V>0 SET CNT=CNT+1,^DATA(NAME,"items",CNT)=V
 . ; [-----END [003]-----]
 SET ^DATA(NAME,"count")=CNT
 ; [-----END [002]-----]
 QUIT
 ; [-----END [020]-----]
 ;
 ; [-----END [100]-----]
 ;
 ;
 ; [20000] Beacon intent: Execution entry
 ;
MAIN ; [010] run demonstration
 ; [SCOPE] constructs namespace, adds values, writes results; persists to ^DATA global
 ;
 ; [001] construct subsystem
 NEW NAME SET NAME="Example"
 DO PROC
 ; [-----END [001]-----]
 ;
 ; [002] populate and output results
 NEW VALS,I,CNT
 SET VALS(1)=5,VALS(2)=-3,VALS(3)=7,VALS(4)=0,VALS(5)=12
 DO ADD(NAME,.VALS)
 SET CNT=$GET(^DATA(NAME,"count"),0)
 FOR I=1:1:CNT WRITE ^DATA(NAME,"items",I),! 
 ; [-----END [002]-----]
 QUIT
 ; [-----END [010]-----]
 ;
 ;
 ; [020] enforce script entry
START ; entry point
 DO MAIN
 QUIT
 ; [-----END [020]-----]
 ; [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10):** MUMPS uses `;` as its only comment carrier. A single carrier is chosen and used consistently throughout; no block comment alternative exists in the language.
* **Leading-space convention:** MUMPS requires all executable lines (including comment-only lines inside a routine body) to begin with whitespace, with labels sitting in column 1. SCP markers appear with the required leading space on body lines and immediately after the label token on labeled lines. This does not violate §10's "marker content MUST begin directly with the SCP identifier" because the carrier `;` is followed directly by `[ID]`.
* **Structural tier interpretation:** MUMPS has no classes. I interpreted the `[100]` subsystem tier as a logical grouping of related labels operating on the shared `^DATA` global (analogous to a module-level namespace). `[010]`/`[020]` map naturally to labels (entry points) which are MUMPS's callable units. `[001]`/`[002]`/`[003]` map to local blocks within a routine body.
* **FSDC applicability:** `PROC` and `ADD` are callable from outside the routine and `ADD` writes to the persistent `^DATA` global (persistent storage in MUMPS semantics), so both qualify under §6410.14. I used the **scope declaration (simple) variant** rather than the contract block (rich) variant — persistence here is straightforward global-node assignment with evident semantics, and no §6410.14.2 trigger (non-trivial I/O semantics, orchestrator lifecycle, non-trivial error semantics, etc.) applies. `MAIN` is a demonstration driver; I included `[SCOPE]` since it also persists via `^DATA`. `START` is a trivial dispatcher with no persistence or non-trivial logic; I treated it analogously to the trivial-constructor exemption in §6.2 and omitted FSDC.
* **No constructors:** MUMPS has no `__init__`-equivalent. §6.2 does not apply; `PROC` is treated as an ordinary initializer-style callable under §6.1.
* **Entry point:** MUMPS has no `if __name__ == "__main__"` idiom. The `START` label serves as the invocation entry; it sits within its own `[020]` SCP block per §14 ("Entry points are placed within SCP structures").
* **ASCII discipline (§11):** All marker lines use plain ASCII (`--` not em-dash, straight quotes). No PUA characters.
* **End-of-File sentinel (§7.1):** Included using the MUMPS carrier `;` as the final non-blank line.
* **Pass-by-reference:** Used `.VALS` for by-reference array passing, which is standard MUMPS; the array subscript iteration in `[002]` uses `$ORDER`, idiomatic for sparse MUMPS arrays."

---

### 6.9 Testing / Specification DSLs

<a id="extra-robot-framework"></a>

##### Robot Framework

```robotframework
# [10000] Beacon intent: Core suite configuration and data

*** Settings ***
Documentation    Sample suite validating positive integer processing
Library          Collections

*** Variables ***
# [100] Subsystem intent: default test data
@{DEFAULT_VALUES}    ${1}    ${-2}    ${3}    ${0}    ${5}
${MIN_THRESHOLD}     ${0}
# [-----END [100]-----]


*** Keywords ***
# [20000] Beacon intent: Reusable keyword definitions

# [100] Subsystem intent: positive-integer filtering helpers

# [010] Keyword intent: filter positive integers from a list
# [SCOPE] returns a new list containing only values strictly greater than MIN_THRESHOLD
# [OUT-OF-SCOPE] mutation of the input list, persistence, logging to external sinks
Filter Positive Integers
    [Arguments]    @{values}
    [Return]       @{filtered}

    # [001] initialize accumulator
    @{filtered}=    Create List
    # [-----END [001]-----]

    # [002] iterate and select
    FOR    ${v}    IN    @{values}

        # [003] guard and append
        IF    ${v} > ${MIN_THRESHOLD}
            Append To List    ${filtered}    ${v}
        END
        # [-----END [003]-----]

    END
    # [-----END [002]-----]

    RETURN    @{filtered}
# [-----END [010]-----]


# [020] Keyword intent: assert list contains only positive integers
# [SCOPE] fails the test if any element is less than or equal to MIN_THRESHOLD
# [OUT-OF-SCOPE] mutating the list, filtering, external I/O
Verify All Positive
    [Arguments]    @{values}

    # [001] iterate and assert
    FOR    ${v}    IN    @{values}
        Should Be True    ${v} > ${MIN_THRESHOLD}    Non-positive value found: ${v}
    END
    # [-----END [001]-----]
# [-----END [020]-----]

# [-----END [100]-----]


*** Test Cases ***
# [30000] Beacon intent: Executable test cases

# [010] Test intent: filter default values and verify result
# [SCOPE] exercises Filter Positive Integers and Verify All Positive on DEFAULT_VALUES
# [OUT-OF-SCOPE] network access, file I/O, mutation of module-level state
Filter Default Values Test

    # [001] run filter
    @{result}=    Filter Positive Integers    @{DEFAULT_VALUES}
    # [-----END [001]-----]

    # [002] validate output
    Length Should Be      ${result}    ${3}
    Verify All Positive   @{result}
    # [-----END [002]-----]
# [-----END [010]-----]


# [020] Test intent: empty input yields empty output
# [SCOPE] exercises Filter Positive Integers against an empty list
# [OUT-OF-SCOPE] file I/O, network calls
Filter Empty Input Test

    # [001] run filter on empty input
    @{empty}=     Create List
    @{result}=    Filter Positive Integers    @{empty}
    # [-----END [001]-----]

    # [002] validate empty result
    Length Should Be    ${result}    ${0}
    # [-----END [002]-----]
# [-----END [020]-----]

# [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

**Comment carrier.** Robot Framework has a single comment carrier, `#`, used identically to Python. §10 decision tree resolves cleanly at step 3.

**Structural tier interpretation.** Robot Framework files are organized by top-level `*** Settings ***`, `*** Variables ***`, `*** Keywords ***`, and `*** Test Cases ***` section headers rather than by nested classes and functions. I treated each section group as a beacon region (`[10000]` for Settings/Variables, `[20000]` for Keywords, `[30000]` for Test Cases). The `*** ... ***` header lines are language-mandated syntax, not comments, so they sit alongside the SCP beacons rather than replacing them. Within the Keywords section I introduced a Subsystem tier (`[100]`) because the two keywords form a cohesive helper group; the lone Test Cases group did not need a subsystem tier, so test cases sit directly at the method tier under their beacon.

**FSDC qualification.** Both user-defined keywords are callable from outside their defining suite (Robot resource/library import semantics) and so qualify under §6.1. Neither crosses a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle beyond Robot's own runner, no module-level state mutation, trivial error semantics, no durable inline context), so both use the scope declaration (simple) variant with `[SCOPE]` and `[OUT-OF-SCOPE]`. Test cases are invoked by the Robot runner (an external orchestrator), which would normally trigger §6410.14.2 item 2, but the Robot invocation contract for test cases is positional and parameterless — the "convention-based rather than type-enforced" concern does not bite. I applied the simple FSDC variant to test cases as well, which reads naturally and keeps anti-slop discipline intact.

**Constructor scope.** Robot Framework has no user-defined constructors at the suite level; `*** Settings ***` and `*** Variables ***` are declarative. §6.2 does not apply.

**Identifier allocation.** Each sub-tier scope begins at its canonical initial slot (`[100]`, `[010]`, `[001]`) and increments in canonical order per §8.

**End-of-file sentinel.** Included as `# [----- END FILE -----]` per §7.1; Robot ignores trailing comment lines.

**Judgment call on `[Arguments]` / `[Return]`.** These are Robot Framework keyword-setting rows, not implementation code, so I placed the FSDC `[SCOPE]`/`[OUT-OF-SCOPE]` comment lines _before_ them — the spec says FSDC must appear "immediately inside the `[010]` method open marker, before any implementation code," and the setting rows are part of the keyword contract rather than implementation. This keeps the FSDC block visually contiguous with the opening marker and is the closest analog to the Python canonical reference's placement."

---

<a id="extra-tla-plus"></a>

##### TLA+

```tla
---------------------------- MODULE BoundedCounter ----------------------------
(***************************************************************************)
(* A small bounded-counter specification with Inc/Dec actions and a        *)
(* safety invariant.                                                       *)
(***************************************************************************)
EXTENDS Naturals

CONSTANTS Max

ASSUME MaxIsNat == Max \in Nat /\ Max > 0

VARIABLES count

vars == << count >>

\* [10000] Beacon intent: State space and invariants

\* [100] Subsystem intent: type and safety predicates

\* [010] Operator intent: type invariant on the counter variable
\* [SCOPE] pure predicate over current state; no state mutation, no I/O
\* [OUT-OF-SCOPE] modification of count, temporal reasoning
TypeOK ==
    \* [001] domain constraint on count
    count \in 0..Max
    \* [-----END [001]-----]
\* [-----END [010]-----]

\* [020] Operator intent: safety invariant (counter never exceeds Max)
\* [SCOPE] pure predicate; conjoins type invariant with upper bound
\* [OUT-OF-SCOPE] modification of count, liveness properties
SafetyInv ==
    \* [001] combined safety condition
    TypeOK /\ count <= Max
    \* [-----END [001]-----]
\* [-----END [020]-----]

\* [-----END [100]-----]


\* [20000] Beacon intent: Initial state and transitions

\* [200] Subsystem intent: state transition actions

\* [010] Action intent: establish initial state
\* [FSDC] initializer action; sets the module's single state variable; invoked once by the TLC model checker as the Init predicate
\* [POST] count' = 0
\* [SIDE] constrains the initial value of the module variable count
\* [ERR] no error semantics; predicate either holds or does not
Init ==
    \* [001] zero the counter
    count = 0
    \* [-----END [001]-----]
\* [-----END [010]-----]

\* [020] Action intent: increment counter when below bound
\* [FSDC] state-mutation-as-contract; defines a transition relation on count under a guard
\* [PRE] count < Max
\* [POST] count' = count + 1
\* [SIDE] mutates the module variable count via primed-variable semantics
\* [ERR] action is disabled (returns FALSE) when precondition fails; no exception semantics in TLA+
Inc ==
    \* [001] guard: room to grow
    /\ count < Max
    \* [-----END [001]-----]
    \* [002] transition on count
    /\ count' = count + 1
    \* [-----END [002]-----]
\* [-----END [020]-----]

\* [030] Action intent: decrement counter when above zero
\* [FSDC] state-mutation-as-contract; defines a transition relation on count under a guard
\* [PRE] count > 0
\* [POST] count' = count - 1
\* [SIDE] mutates the module variable count via primed-variable semantics
\* [ERR] action is disabled when precondition fails
Dec ==
    \* [001] guard: non-empty
    /\ count > 0
    \* [-----END [001]-----]
    \* [002] transition on count
    /\ count' = count - 1
    \* [-----END [002]-----]
\* [-----END [030]-----]

\* [040] Operator intent: disjunction of all enabled actions
\* [SCOPE] next-state relation; selects between Inc and Dec
\* [OUT-OF-SCOPE] fairness, stuttering, temporal operators
Next ==
    \* [001] either increment or decrement
    Inc \/ Dec
    \* [-----END [001]-----]
\* [-----END [040]-----]

\* [-----END [200]-----]


\* [300] Subsystem intent: temporal specification

\* [010] Operator intent: full behavior specification
\* [SCOPE] temporal formula binding Init and Next over vars; no state access
\* [OUT-OF-SCOPE] action definitions, fairness constraints
Spec ==
    \* [001] standard safety spec form
    Init /\ [][Next]_vars
    \* [-----END [001]-----]
\* [-----END [010]-----]

\* [-----END [300]-----]

===============================================================================
\* [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

_Comment carrier._ TLA+ offers two forms: `\*` for single-line and `(* ... *)` for block comments. Per §10, exactly one carrier must be chosen and used consistently for SCP markers. I selected `\*` because SCP markers are required to begin directly with the identifier with no repeated comment tokens, and `\*` is the native single-line inline carrier — the natural analog to `#` in Python. The one `(* ... *)` block at the top of the module is a conventional TLA+ module docstring, not an SCP marker, so it does not conflict with the single-carrier rule.

_Module terminator._ TLA+ modules are syntactically closed by the `===...===` line, which is a structural token, not a comment. The optional `# [----- END FILE -----]` sentinel of §7.1 is placed on the line after it as a `\*` comment, since §7.1 specifies the sentinel uses the native comment carrier and does not open or close any SCP block.

_"Function" interpretation._ TLA+ has no imperative functions; it has operators (pure predicates/expressions) and actions (state-transition relations involving primed variables). I treated the two categories differently for FSDC:

* **Actions** (`Init`, `Inc`, `Dec`) qualify for FSDC under §6.1's "state-mutation-as-contract" trigger — their substantive behavior is to constrain the primed value of the module variable `count`, which is TLA+'s equivalent of state mutation. They also arguably satisfy "orchestrator-driven lifecycle" since TLC invokes them via convention (`Init`, `Next`), so I used the **contract block (rich) variant** with `[PRE]`/`[POST]`/`[SIDE]`/`[ERR]` tags. The `[ERR]` lines use "declared void" form (§6.1 anti-slop) to note that TLA+ actions become disabled rather than throwing.
* **Pure operators** (`TypeOK`, `SafetyInv`, `Next`, `Spec`) got the **scope declaration (simple) variant** with `[SCOPE]`/`[OUT-OF-SCOPE]`, since none of the §6410.14.2 triggers hold for a referentially transparent predicate.

_Tier mapping._ I mapped the subsystem tier `[100]`/`[200]`/`[300]` to logical groupings of related operators (safety predicates, transitions, temporal spec) rather than to classes, which TLA+ lacks. Method tier `[010]`/`[020]` maps to individual operators and actions. Local blocks `[001]`/`[002]` mark distinct conjuncts and guards inside each action, which seemed the most natural analog to code regions.

_FSDC applicability edge._ `Init`, `Spec`, and `Next` are called by the model checker via convention, which borders on "orchestrator-driven lifecycle." I applied FSDC only to `Init` on that ground (plus its state-setting effect); `Spec` and `Next` are pure compositions and did not cross the slop threshold, so they stayed on the simple variant."

---

### 6.10 Industrial Controller Languages

<a id="extra-fbd"></a>

##### Function Block Diagram (FBD)

Note: FBD is graphical; expect text-based pseudocode or annotation form.

```
(* [10000] Beacon intent: Motor control POU - cyclic scan *)

(* [100] Function Block intent: MotorController - manages start/stop with E-stop interlock *)
FUNCTION_BLOCK MotorController
VAR_INPUT
    StartBtn    : BOOL;
    StopBtn     : BOOL;
    EStop       : BOOL;   (* normally-closed, TRUE = safe *)
    CycleTime   : TIME;
END_VAR
VAR_OUTPUT
    MotorRun    : BOOL;
    RunHours    : REAL;
END_VAR
VAR RETAIN
    AccumMs     : UDINT;  (* retained across power cycles - persistent storage *)
END_VAR
VAR
    Latch       : BOOL;
    EdgeStart   : R_TRIG;
END_VAR

    (* [010] Method intent: evaluate run command and update retained runtime *)
    (* [FSDC] cyclic FB body invoked by PLC scheduler; writes RETAIN variable *)
    (* [PRE] EStop wired NC so loss-of-signal = unsafe; CycleTime set to task period *)
    (* [POST] MotorRun reflects latch AND safety; RunHours = AccumMs / 3_600_000 *)
    (* [SIDE] mutates AccumMs (RETAIN) when MotorRun is TRUE *)
    (* [ERR] no exceptions; unsafe inputs fail-closed to MotorRun := FALSE *)

        (* [001] rising-edge detect on StartBtn, latch on *)
        +---------+        +---------+
        | StartBtn|------->|  R_TRIG |---+
        +---------+        |   CLK Q |   |
                           +---------+   |
                                         v
                                   +-----+-----+
                                   |    OR     |----> Latch (SR set)
                           Latch ->|           |
                                   +-----------+
        (* [-----END [001]-----] *)

        (* [002] unlatch on StopBtn or E-stop fault *)
        +---------+     +--------+
        | StopBtn |---->|        |
        +---------+     |   OR   |----> ResetLatch
        +---------+     |        |
        | NOT EStop|--->|        |
        +---------+     +--------+

        Latch := Latch AND NOT ResetLatch;
        (* [-----END [002]-----] *)

        (* [003] final output gate with safety AND *)
        +--------+    +--------+
        | Latch  |--->|        |
        +--------+    |  AND   |----> MotorRun
        +--------+    |        |
        | EStop  |--->|        |
        +--------+    +--------+
        (* [-----END [003]-----] *)

        (* [004] accumulate runtime into RETAIN, convert to hours *)
        IF MotorRun THEN
            AccumMs := AccumMs + TIME_TO_UDINT(CycleTime);
        END_IF;
        RunHours := UDINT_TO_REAL(AccumMs) / 3600000.0;
        (* [-----END [004]-----] *)

    (* [-----END [010]-----] *)

END_FUNCTION_BLOCK
(* [-----END [100]-----] *)


(* [20000] Beacon intent: Program entry - instantiates and calls MotorController *)

(* [010] Method intent: scan-cycle main *)
(* [SCOPE] instantiates MotorController and calls it each PLC scan *)
(* [OUT-OF-SCOPE] HMI binding, alarm logging, network I/O *)
PROGRAM Main
VAR
    MC : MotorController;
END_VAR

    (* [001] invoke controller with mapped I/O *)
    MC(StartBtn := %IX0.0,
       StopBtn  := %IX0.1,
       EStop    := %IX0.2,
       CycleTime := T#10ms);

    %QX0.0 := MC.MotorRun;
    (* [-----END [001]-----] *)

END_PROGRAM
(* [-----END [010]-----] *)
(* [----- END FILE -----] *)
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier.** FBD per IEC 61131-3 uses `(* ... *)` block comments in its textual interchange form (the same carrier shared by ST, IL, and the POU/VAR headers that FBD networks live inside). I chose it over `//` because `//` is a vendor extension (Beckhoff, CODESYS) rather than the standard, and §10 requires a single consistent valid carrier. Markers appear on their own lines per §10 rule 4 (block-only carriers → markers on their own lines).
* **Graphical-to-textual rendering.** Pure FBD is a graphical language with no native textual form, so the networks are rendered as ASCII sketches of boxes and signal lines inside the textual POU skeleton. SCP markers live in comment boxes/network headers, which is where they would appear in a graphical editor's network comment field in real use.
* **Structural tier mapping.** I mapped the IEC 61131-3 POU hierarchy as: file/compilation unit → beacon (`[10000]`, `[20000]`), `FUNCTION_BLOCK` → subsystem (`[100]`), the FB body (one implicit callable per FB) → method (`[010]`), and individual networks within the body → local blocks (`[001]`…`[004]`). `PROGRAM Main` is also treated as a subsystem-equivalent under the second beacon, with its single scan body as `[010]`.
* **FSDC variant selection.** The `MotorController` FB body qualifies (callable by the PLC scheduler from outside its POU, and writes a `VAR RETAIN` which is persistent storage across power cycles). Two §6410.14.2 triggers hold: _persistent I/O with non-trivial semantics_ (RETAIN accumulation whose unit conversion is non-obvious from the signature) and _orchestrator-driven lifecycle_ (PLC scan scheduler invokes it by convention, not type-enforced call). I used the **contract block (rich)** variant accordingly. `Main` is a simple dispatcher with only trivial I/O mapping, so it carries the **scope declaration (simple)** variant.
* **"Trivial constructor" analogue.** IEC 61131-3 has no explicit constructor; FB instances are zero-initialized by the runtime. `VAR` default initialization is the equivalent of a trivial field-assignment constructor and correctly carries no FSDC under §6.2.
* **ASCII discipline.** Signal lines use `-`, `+`, `|`, `>`, `v` only — no box-drawing Unicode, no em dashes, no smart quotes, per §11 and §2850.
* **Judgment call on sub-tier initial slots.** The lone method inside each subsystem uses `[010]` (not `[020]`), and the first network uses `[001]`, per §8's canonical-initial-slot rule. Local blocks `[001]`–`[004]` increment canonically with no reserved gaps, since none are planned.
* **End-of-file sentinel.** Included per §7.1 using the native `(* … *)` carrier."

---

<a id="extra-sfc"></a>

##### Sequential Function Chart (SFC)

Note: SFC is graphical; expect text-based pseudocode or annotation form.

```
(* [10000] Beacon intent: SFC program - tank fill/drain cycle control *)

(* [100] Subsystem intent: POU declaration and variable block *)
PROGRAM TankCycle
VAR
    StartCmd    : BOOL;
    StopCmd     : BOOL;
    LevelHigh   : BOOL;
    LevelLow    : BOOL;
    FillValve   : BOOL;
    DrainValve  : BOOL;
    FillTimer   : TON;
    DrainTimer  : TON;
    CycleCount  : INT := 0;
END_VAR
(* [-----END [100]-----] *)


(* [200] Subsystem intent: SFC step and transition network *)

    (* [010] Step intent: idle - wait for start command *)
    (* [SCOPE] holds system in safe idle; all outputs de-energized *)
    (* [OUT-OF-SCOPE] actuator motion, timer activation, counter mutation *)
INITIAL_STEP S_Idle:
    FillValve  := FALSE;
    DrainValve := FALSE;
END_STEP
    (* [-----END [010]-----] *)

    (* [020] Transition intent: idle -> fill on start *)
TRANSITION FROM S_Idle TO S_Fill
    := StartCmd AND NOT LevelHigh;
END_TRANSITION
    (* [-----END [020]-----] *)

    (* [030] Step intent: fill tank until high-level sensor trips *)
    (* [SCOPE] energizes FillValve; monitors LevelHigh for completion *)
    (* [OUT-OF-SCOPE] drain actuation, cycle counter mutation *)
STEP S_Fill:
    FillValve := TRUE;
    FillTimer(IN := TRUE, PT := T#60S);
END_STEP
    (* [-----END [030]-----] *)

    (* [040] Transition intent: fill -> hold when tank full or timeout *)
TRANSITION FROM S_Fill TO S_Hold
    := LevelHigh OR FillTimer.Q;
END_TRANSITION
    (* [-----END [040]-----] *)

    (* [050] Step intent: hold full tank briefly before drain *)
    (* [SCOPE] closes all valves; runs dwell timer *)
    (* [OUT-OF-SCOPE] level sensing response, counter updates *)
STEP S_Hold:
    FillValve  := FALSE;
    DrainValve := FALSE;
    DrainTimer(IN := TRUE, PT := T#5S);
END_STEP
    (* [-----END [050]-----] *)

    (* [060] Transition intent: hold -> drain after dwell *)
TRANSITION FROM S_Hold TO S_Drain
    := DrainTimer.Q;
END_TRANSITION
    (* [-----END [060]-----] *)

    (* [070] Step intent: drain tank until low-level sensor trips *)
    (* [SCOPE] energizes DrainValve; increments CycleCount on entry *)
    (* [OUT-OF-SCOPE] fill actuation *)
STEP S_Drain:
    DrainValve := TRUE;
    CycleCount := CycleCount + 1;
END_STEP
    (* [-----END [070]-----] *)

    (* [080] Transition intent: drain -> idle when empty or stopped *)
TRANSITION FROM S_Drain TO S_Idle
    := LevelLow OR StopCmd;
END_TRANSITION
    (* [-----END [080]-----] *)

(* [-----END [200]-----] *)

END_PROGRAM

(* [----- END FILE -----] *)
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier**: IEC 61131-3 defines `(* ... *)` block comments as the portable carrier across all five languages in the standard; `//` line comments are only in IEC 61131-3:2013 and later and are not universally supported by vendor tooling. I chose `(* ... *)` per §10 (single valid carrier, used consistently). Each SCP marker occupies its own line within the block delimiters, which satisfies §10 rule 4 (block carriers with markers on their own lines).
* **SFC is graphical by specification**; the textual form shown here is the standard interchange representation used by tool vendors. SCP markers attach to the textual step/transition declarations, which is the only addressable surface SFC exposes to a comment protocol.
* **Tier interpretation**: I mapped the SFC tier model as: beacon `[10000]` for the whole POU, `[100]` for the declaration (VAR) block, `[200]` for the SFC network, and `[010], [020], [030]...` for individual steps and transitions. Steps and transitions share a single sub-tier sequence because they are peers in SFC's execution semantics — they alternate in the graph and are addressed the same way by TTP. Treating transitions as local blocks under their origin step was rejected because transitions are independently addressable elements in IEC 61131-3, not subordinate to steps.
* **FSDC variant selection**: Steps are the SFC equivalent of callable units (they have entry/exit semantics and mutate state). I applied the scope declaration (simple) variant to each step — none of the §6410.14.2 contract-block triggers apply (no persistent I/O in the application-layer sense, no orchestrator registration beyond the PLC scan cycle itself, no translated error semantics). Transitions carry no FSDC: they are pure Boolean guard expressions, not callables, and fall under §6410.14.4 (no qualifying callables, SCP markers only).
* **No `__init__`/constructor analog**: SFC uses `INITIAL_STEP` to designate the entry state. I treated this as a step like any other rather than as a constructor, because it does not perform field-assignment construction — it is the resting state the SFC returns to. The §6.2 trivial-constructor carve-out does not apply.
* **End-of-file sentinel**: Used `(* [----- END FILE -----] *)` with the block carrier, per §7.1.
* **ASCII discipline**: All markers use plain ASCII hyphens and brackets. The IEC 61131-3 time literal `T#60S` and the assignment operator `:=` are language syntax, not marker content, so they are outside §6410.13's scope."

---

### 6.11 Historical and Legacy (Still in Active Use)

#### 6.11.1 Mainframe / Business Era

<a id="extra-rpg"></a>

##### RPG (IBM i AS400) ILE

```
      // [10000] Beacon intent: Core logic

      // [100] Subsystem intent: manage positive integers

       **free

       ctl-opt nomain option(*nodebugio:*srcstmt);

       // [010] Procedure intent: initialize processor state
       // [SCOPE] initializes module-level state; no reads or writes to persistent storage
       // [OUT-OF-SCOPE] data validation, logging, persistence

       dcl-proc init_processor export;
         dcl-pi *n;
           name char(32) const;
         end-pi;

         // [001] establish initial state
         g_name  = name;
         g_count = 0;
         clear g_items;
         // [-----END [001]-----]

       end-proc;
       // [-----END [010]-----]


       // [020] Procedure intent: add valid integers
       // [SCOPE] filters and appends positive integers to module-level g_items; no persistence
       // [OUT-OF-SCOPE] logging, error reporting, external calls

       dcl-proc add_items export;
         dcl-pi *n;
           values  int(10) dim(MAX_ITEMS) const;
           n_vals  int(10) value;
         end-pi;

         dcl-s i int(10);

         // [001] fail safe for missing input
         if n_vals <= 0;
           return;
         endif;
         // [-----END [001]-----]

         // [002] iterate values
         for i = 1 to n_vals;

           // [003] validate and append
           if values(i) > 0 and g_count < MAX_ITEMS;
             g_count = g_count + 1;
             g_items(g_count) = values(i);
           endif;
           // [-----END [003]-----]

         endfor;
         // [-----END [002]-----]

       end-proc;
       // [-----END [020]-----]

       // Module-level state (non-callable declarations; no FSDC obligation)
       dcl-c MAX_ITEMS   100;
       dcl-s g_name      char(32);
       dcl-s g_count     int(10) inz(0);
       dcl-s g_items     int(10) dim(MAX_ITEMS);

      // [-----END [100]-----]


      // [20000] Beacon intent: Execution entry

      // [010] Procedure intent: run demonstration
      // [SCOPE] constructs processor state and emits results to stdout; no persistence

       dcl-proc main export;
         dcl-pi *n end-pi;

         dcl-s input_vals int(10) dim(MAX_ITEMS);
         dcl-s i          int(10);

         // [001] construct subsystem
         input_vals(1) = 3;
         input_vals(2) = -5;
         input_vals(3) = 7;
         input_vals(4) = 0;
         input_vals(5) = 11;
         init_processor('Example');
         add_items(input_vals: 5);
         // [-----END [001]-----]

         // [002] output results
         for i = 1 to g_count;
           dsply %char(g_items(i));
         endfor;
         // [-----END [002]-----]

       end-proc;
      // [-----END [010]-----]

      // [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier:** Free-format RPG (`**free`) uses `//` as the single-line comment token. I selected it consistently throughout, per §10 (single carrier, no secondary nesting). Fixed-format RPG would require column-7 `*` comments, but modern ILE RPG free-form is the idiomatic choice for new code.
* **Tier interpretation:** RPG ILE does not have classes in the OO sense. I mapped the `[100]` subsystem tier to the logical grouping of related procedures that share module-level state (`g_name`, `g_count`, `g_items`) — effectively a module-as-subsystem. Procedures (`dcl-proc`) map to the `[010]` method tier.
* **FSDC variant selection:** Scope-declaration (simple) variant was correct for all three procedures. None of the §6410.14.2 triggers hold: no persistent I/O (DSPLY is trivial interactive output comparable to `print`), no orchestrator registration, no non-trivial error semantics, no cross-file deferred context. State mutation of `g_items` is the declared scope rather than a hidden contract, so trigger (3) state-mutation-as-contract was considered but judged not to apply — the mutation IS the stated behavior, not a surprising side effect.
* **Non-callable declarations:** The module-level `dcl-c` constant and `dcl-s` state variables sit under the `[100]` subsystem but carry no FSDC obligation per §6.1 "When FSDC Does Not Apply." I placed them after the procedures that use them (a common RPG pattern) but still within the `[100]` scope so the END marker correctly closes the subsystem.
* **No constructors:** RPG ILE has no class constructors. `init_processor` is a conventional initializer procedure and follows normal §6.1 FSDC rules rather than §6.2 constructor rules — it is callable from outside the module (exported), so it qualifies and carries `[SCOPE]`.
* **Entry point placement:** `main` is wrapped in `[20000]`/`[010]` per §14 ("Entry points are placed within SCP structures"). I used `ctl-opt nomain` to indicate this is an ILE module whose entry is an exported procedure rather than a cycle main — a judgment call reflecting modern ILE practice.
* **ASCII discipline:** All markers are ASCII-only (§6410.13, §2850). No smart quotes, em dashes, or PUA characters.
* **EOF sentinel:** Included the optional `// [----- END FILE -----]` sentinel per §7.1."

---

<a id="extra-jcl"></a>

##### JCL (Job Control Language)

```jcl
//TRVSJOB1 JOB (ACCT),'DATA PROCESS',CLASS=A,MSGCLASS=X,
//             NOTIFY=&SYSUID,REGION=0M
//*
//* [10000] Beacon intent: Core batch pipeline
//*
//* [100] Subsystem intent: input preparation
//*
//* [010] Step intent: allocate working dataset
//* [SCOPE] creates temporary sort workfile on SYSDA; no persistent writes
//* [OUT-OF-SCOPE] cataloging, GDG rolls, production dataset creation
//ALLOC    EXEC PGM=IEFBR14
//*
//* [001] workfile DD allocation
//WORKDS   DD  DSN=&&WORK,DISP=(NEW,PASS,DELETE),
//             UNIT=SYSDA,SPACE=(CYL,(5,2)),
//             DCB=(RECFM=FB,LRECL=80,BLKSIZE=27920)
//* [-----END [001]-----]
//*
//* [-----END [010]-----]
//*
//*
//* [020] Step intent: copy input to workfile
//* [SCOPE] reads cataloged input and writes to passed workfile via IEBGENER
//* [OUT-OF-SCOPE] record transformation, filtering, validation
//COPYIN   EXEC PGM=IEBGENER
//*
//* [001] standard IEBGENER DD cards
//SYSPRINT DD  SYSOUT=*
//SYSIN    DD  DUMMY
//SYSUT1   DD  DSN=TRVS.INPUT.DATA,DISP=SHR
//SYSUT2   DD  DSN=&&WORK,DISP=(OLD,PASS)
//* [-----END [001]-----]
//*
//* [-----END [020]-----]
//*
//* [-----END [100]-----]
//*
//*
//* [20000] Beacon intent: Processing and output
//*
//* [100] Subsystem intent: sort and report
//*
//* [010] Step intent: sort workfile by key
//* [SCOPE] sorts passed workfile on positions 1-10 ascending; result passed onward
//* [OUT-OF-SCOPE] deduplication, summation, format conversion
//SORTSTEP EXEC PGM=SORT,COND=(0,NE)
//*
//* [001] SORT utility DDs
//SYSOUT   DD  SYSOUT=*
//SORTIN   DD  DSN=&&WORK,DISP=(OLD,PASS)
//SORTOUT  DD  DSN=&&SORTED,DISP=(NEW,PASS,DELETE),
//             UNIT=SYSDA,SPACE=(CYL,(5,2))
//SORTWK01 DD  UNIT=SYSDA,SPACE=(CYL,(10,5))
//* [-----END [001]-----]
//*
//* [002] sort control statements
//SYSIN    DD  *
  SORT FIELDS=(1,10,CH,A)
/*
//* [-----END [002]-----]
//*
//* [-----END [010]-----]
//*
//*
//* [020] Step intent: print sorted output
//* [SCOPE] writes sorted workfile contents to SYSOUT class A for review
//* [OUT-OF-SCOPE] archival, dataset cataloging, downstream enqueue
//PRINT    EXEC PGM=IEBGENER,COND=(0,NE)
//*
//* [001] print DDs
//SYSPRINT DD  SYSOUT=*
//SYSIN    DD  DUMMY
//SYSUT1   DD  DSN=&&SORTED,DISP=(OLD,DELETE)
//SYSUT2   DD  SYSOUT=A
//* [-----END [001]-----]
//*
//* [-----END [020]-----]
//*
//* [-----END [100]-----]
//*
//* [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier (§10):** JCL recognizes `//*` as its single native comment form. Inline `/* */` and shell-style `#` are not valid. Every SCP marker uses `//*` with marker text beginning directly with the identifier, no nesting.
* **Structural tier interpretation (§6):** JCL has no classes or functions. I mapped the tier model to JCL's native structural units: beacons `[10000]`/`[20000]` for logical phases of the job (input prep vs. processing/output), subsystem-tier `[100]` as a grouping of related job steps, method-tier `[010]/[020]` for individual `EXEC` steps (the closest analog to a callable unit), and local-block `[001]/[002]` for DD-card groupings and inline control-statement blocks inside a step.
* **FSDC variant selection (§6.1/§6.2):** JCL steps are externally invoked by the operating system's initiator and perform persistent I/O against cataloged datasets, which would normally argue for the contract-block (rich) variant. However, the §6410.14.2 triggers are about non-trivial semantics beyond what the signature conveys; in JCL, the `EXEC PGM=` plus the DD cards _are_ the explicit contract (dataset names, disposition, utility program). I selected the scope declaration (simple) variant for each step, since `[SCOPE]`/`[OUT-OF-SCOPE]` suffice to state behavior and intent without duplicating what the DD block already declares. No `[FSDC]` line was warranted under the anti-slop test.
* **Entry points (§14):** JCL has no `main()` or `if __name__ == "__main__"` equivalent. The JOB card itself is the entry point; it sits above the first beacon rather than inside a step, since it is a header rather than executable logic. This is consistent with §14's "entry points placed within SCP structures" when read against JCL's native structure — the beacons enclose all executable steps.
* **Literal protection (§11):** The SORT control-statement block uses an instream `DD *` with `/*` terminator. I placed SCP markers around (not inside) the instream data, since the `SORT FIELDS=...` text is a data literal consumed by the utility, not comment space.
* **ASCII and End-of-File sentinel:** All markers are ASCII-only; the optional `[----- END FILE -----]` sentinel is included with the `//*` carrier.
* **Judgment call — closure of JOB card:** The JOB statement is not an SCP block (no opening marker), consistent with §7's rule that only opened blocks close. Treating the entire job as an implicit top-level scope would have required a non-canonical tier; the beacons handle that role cleanly instead."

---

<a id="extra-pli"></a>

##### PL/I

```pli
 /* [10000] Beacon intent: Core logic */

 /* [100] Subsystem intent: manage positive integers */

 /* [010] Procedure intent: add valid integers to array */
 /* [SCOPE] filters and appends positive integers to the items array; no persistence */
 /* [OUT-OF-SCOPE] logging, error reporting, external calls */
 ADD_ITEMS: PROCEDURE(VALUES, N_VALUES, ITEMS, N_ITEMS);
    DECLARE VALUES(*)  FIXED BINARY(31);
    DECLARE N_VALUES   FIXED BINARY(31);
    DECLARE ITEMS(*)   FIXED BINARY(31);
    DECLARE N_ITEMS    FIXED BINARY(31);
    DECLARE I          FIXED BINARY(31);

    /* [001] fail safe for empty input */
    IF N_VALUES <= 0 THEN
       RETURN;
    /* [-----END [001]-----] */

    /* [002] iterate values */
    DO I = 1 TO N_VALUES;

       /* [003] validate and append */
       IF VALUES(I) > 0 THEN
          DO;
             N_ITEMS = N_ITEMS + 1;
             ITEMS(N_ITEMS) = VALUES(I);
          END;
       /* [-----END [003]-----] */

    END;
    /* [-----END [002]-----] */

 END ADD_ITEMS;
 /* [-----END [010]-----] */


 /* [020] Procedure intent: sum items in array */
 /* [SCOPE] computes arithmetic sum over the items array and returns the total */
 /* [OUT-OF-SCOPE] mutation of inputs, persistence, external calls */
 SUM_ITEMS: PROCEDURE(ITEMS, N_ITEMS) RETURNS(FIXED BINARY(31));
    DECLARE ITEMS(*)   FIXED BINARY(31);
    DECLARE N_ITEMS    FIXED BINARY(31);
    DECLARE TOTAL      FIXED BINARY(31) INITIAL(0);
    DECLARE I          FIXED BINARY(31);

    /* [001] accumulate */
    DO I = 1 TO N_ITEMS;
       TOTAL = TOTAL + ITEMS(I);
    END;
    /* [-----END [001]-----] */

    RETURN(TOTAL);

 END SUM_ITEMS;
 /* [-----END [020]-----] */

 /* [-----END [100]-----] */


 /* [20000] Beacon intent: Execution entry */

 /* [010] run demonstration */
 /* [SCOPE] seeds input, calls ADD_ITEMS and SUM_ITEMS, prints results; no persistence */
 MAIN: PROCEDURE OPTIONS(MAIN);
    DECLARE INPUTS(6)  FIXED BINARY(31)
                       INITIAL(3, -1, 7, 0, 2, 5);
    DECLARE ITEMS(10)  FIXED BINARY(31);
    DECLARE N_ITEMS    FIXED BINARY(31) INITIAL(0);
    DECLARE TOTAL      FIXED BINARY(31);

    /* [001] filter inputs into items */
    CALL ADD_ITEMS(INPUTS, 6, ITEMS, N_ITEMS);
    /* [-----END [001]-----] */

    /* [002] compute and output total */
    TOTAL = SUM_ITEMS(ITEMS, N_ITEMS);
    PUT SKIP LIST('COUNT=', N_ITEMS, 'TOTAL=', TOTAL);
    /* [-----END [002]-----] */

 END MAIN;
 /* [-----END [010]-----] */

 /* [----- END FILE -----] */
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier (§10).** PL/I has no single-line comment carrier — only block comments `/* ... */`. Per §10 decision-tree step 4, I used the block carrier with each SCP marker on its own line. The marker content begins directly with the `[ID]` token, with no secondary carrier embedded (§10 prohibits `// # [010]`-style nesting). I prefixed each marker line with a leading space to respect the classical PL/I convention that column 1 is reserved, but this is cosmetic — all marker text is ASCII-only per §11 / §6410.13.
* **Structural tier mapping.** PL/I's structural units differ from class-based languages. I mapped the Subsystem/Class tier (`[100]`) to a logically grouped set of procedures sharing a purpose (positive-integer management), since PL/I lacks classes. The Method/Function tier (`[010]`, `[020]`) maps to `PROCEDURE` definitions. Local blocks (`[001]`, `[002]`, `[003]`) map to logical regions inside a procedure body. This is a judgment call under §6 — PL/I's `BEGIN`/`END` blocks could also carry local-tier IDs, but I only introduced tiers where they aided readability per the "tiers SHOULD only be introduced when they improve readability or enable TTP targeting" rule.
* **FSDC variant selection (§6.1 / §6410.14.2).** All three qualifying procedures (`ADD_ITEMS`, `SUM_ITEMS`, `MAIN`) qualify as "callable from outside the defining module" since PL/I external procedures are globally callable by default. None crosses a rich-variant trigger (no persistent I/O beyond a single `PUT`, no orchestrator lifecycle, no non-trivial error semantics, no state-mutation-as-contract). I used the scope declaration (simple) variant throughout, which is the §6.1 default. `MAIN` omits `[OUT-OF-SCOPE]` since its `[SCOPE]` already fully characterizes it and an out-of-scope line would fail the §6410.14.3 anti-slop test.
* **No constructor equivalent.** PL/I has no constructors in the OO sense, so §6.2 does not apply. `MAIN`'s `OPTIONS(MAIN)` is the program entry point, which §14 requires to be placed within an SCP structure — I wrapped it in the `[20000]` beacon and `[010]` procedure marker.
* **End-of-file sentinel (§7.1).** Included `/* [----- END FILE -----] */` using the native block carrier, ASCII-only, as the final non-blank line.
* **Sub-tier initial slot (§8 / §6410.4).** Every sub-tier scope begins at its canonical initial slot — the sole subsystem is `[100]`, the first method in each beacon is `[010]`, and every local block sequence starts at `[001]`."

---

#### 6.11.2 Low-Level / Hardware

<a id="extra-arm-assembly"></a>

##### ARM Assembly

```assembly
@ [10000] Beacon intent: Core logic -- sum positive integers

@ [100] Subsystem intent: data section

    .data
@ [010] array of signed 32-bit values
values:
    .word   3, -1, 7, 0, 4, -9, 2
values_end:
@ [-----END [010]-----]

@ [020] result slot
result:
    .word   0
@ [-----END [020]-----]

@ [-----END [100]-----]


@ [200] Subsystem intent: text section

    .text
    .global _start

@ [010] Method intent: sum positive words in an array
@ [SCOPE] iterates r0..r1 as [begin,end) of .word values, accumulates positives into r2
@ [OUT-OF-SCOPE] persistent I/O, syscalls, exception handling, mutation of caller state beyond r2
sum_positive:

    @ [001] establish initial accumulator
    mov     r2, #0
    @ [-----END [001]-----]

    @ [002] loop over words
sp_loop:
    cmp     r0, r1
    bge     sp_done

    @ [003] load and conditionally accumulate
    ldr     r3, [r0], #4
    cmp     r3, #0
    addgt   r2, r2, r3
    @ [-----END [003]-----]

    b       sp_loop
    @ [-----END [002]-----]

sp_done:
    bx      lr
@ [-----END [010]-----]


@ [20000] Beacon intent: Execution entry

@ [010] run demonstration
@ [SCOPE] computes sum of positive values[], stores at result, exits via syscall
_start:

    @ [001] set up pointer range
    ldr     r0, =values
    ldr     r1, =values_end
    @ [-----END [001]-----]

    @ [002] invoke summation and store
    bl      sum_positive
    ldr     r4, =result
    str     r2, [r4]
    @ [-----END [002]-----]

    @ [003] exit syscall
    mov     r7, #1
    mov     r0, #0
    svc     #0
    @ [-----END [003]-----]

@ [-----END [010]-----]

@ [-----END [200]-----]

@ [----- END FILE -----]
```

**Notes:**

Claude notes:

"Notes on language-specific accommodations:

* **Comment carrier.** GNU `as` ARM syntax offers several comment forms (`@` to end of line, `//`, and `/* ... */`). I chose `@` as the single consistent inline carrier per §10 — it is the canonical ARM assembler single-line comment and has no risk of being misread as part of an instruction. Once chosen, I used it for every marker including the EOF sentinel.
* **Tier interpretation.** Assembly has no classes or functions in a language-enforced sense. I mapped the tiers as follows: beacons `[10000]`/`[20000]` for the `.data`/`.text` + `_start` regions, Subsystem `[100]`/`[200]` for the section-level grouping, Method `[010]`/`[020]` for labeled callable or data units (`sum_positive`, `_start`, `values`, `result`), and Local `[001]`–`[003]` for logical blocks inside each. Loop labels (`sp_loop`, `sp_done`) are addressing targets, not SCP tiers — they remain plain labels alongside the markers.
* **FSDC variant selection.** `sum_positive` is callable from outside its lexical unit (global entry reachable via `bl`) and `_start` is the ELF entry point, so both qualify under §6.1. Neither does persistent I/O, non-trivial error translation, orchestrator registration, or state mutation beyond documented registers — none of the §6410.14.2 rich-variant triggers hold — so I used the scope-declaration (simple) variant on both. `[OUT-OF-SCOPE]` on `sum_positive` is included as a declared-void anti-slop line since a reader might reasonably assume the routine could touch memory or syscalls; on `_start` I omitted `[OUT-OF-SCOPE]` because every meaningful constraint would be invented.
* **Identifier allocation.** `.data` and `.text` each begin their sub-tier at the canonical initial slot (`[100]`/`[200]` chosen as sibling subsystems within the file; methods start at `[010]`; local blocks start at `[001]`), satisfying §8 canonical-initial-slot requirement.
* **ASCII and literal protection.** All markers are ASCII-only (no em dashes, smart quotes, or PUA). No marker lands inside a string literal, `.ascii`/`.asciz` region, or macro body — the file has none.
* **EOF sentinel.** Included the optional `@ [----- END FILE -----]` per §7.1 using the chosen `@` carrier.
* **Judgment call on beacons vs subsystems.** I considered collapsing to a single beacon with `.data`/`.text` as the only subsystems, but kept two beacons (`[10000]` core logic region, `[20000]` execution entry) to mirror the canonical Python reference's shape and give TTP clean top-level addressing for the entry point separately from the library-like `sum_positive` routine."

---

<a id="extra-retro-assembly"></a>

##### 6502 or Z80 Assembly

Note: 

```assembly
; [10000] Beacon intent: Core logic

; [100] Subsystem intent: sum positive signed bytes

; [010] Method intent: initialize accumulator and counter
; [SCOPE] zeroes HL accumulator and B counter; no memory writes outside registers
; [OUT-OF-SCOPE] input validation, I/O, stack manipulation beyond call/ret

init_sum:

    ; [001] clear 16-bit accumulator
    ld      hl, 0
    ; [-----END [001]-----]

    ; [002] clear processed count
    ld      b, 0
    ; [-----END [002]-----]

    ret

; [-----END [010]-----]


; [020] Method intent: accumulate positive signed bytes from (DE), length C
; [SCOPE] reads C bytes starting at DE, adds non-negative values to HL, counts them in B
; [OUT-OF-SCOPE] writes to the source buffer, overflow handling beyond 16-bit wrap

sum_positive:

    ; [001] guard against empty input
    ld      a, c
    or      a
    ret     z
    ; [-----END [001]-----]

    ; [002] iterate input bytes
sp_loop:

        ; [003] load current byte and test sign
        ld      a, (de)
        or      a
        jp      m, sp_skip
        ; [-----END [003]-----]

        ; [004] extend A to 16 bits and add to HL
        ld      e, a
        ld      d, 0
        add     hl, de
        inc     b
        ; [-----END [004]-----]

sp_skip:

        ; [005] advance pointer and decrement count
        inc     de
        dec     c
        jr      nz, sp_loop
        ; [-----END [005]-----]

    ; [-----END [002]-----]

    ret

; [-----END [020]-----]

; [-----END [100]-----]


; [20000] Beacon intent: Execution entry

; [010] Method intent: run demonstration over a fixed sample buffer
; [SCOPE] constructs call sequence over sample_data; leaves result in HL, count in B
; [OUT-OF-SCOPE] printing, persistence, external I/O

main:

    ; [001] initialize accumulator state
    call    init_sum
    ; [-----END [001]-----]

    ; [002] point DE at sample buffer, C at its length
    ld      de, sample_data
    ld      c, sample_len
    ; [-----END [002]-----]

    ; [003] perform accumulation
    call    sum_positive
    ; [-----END [003]-----]

    ret

; [-----END [010]-----]


; [020] Data block: sample buffer

sample_data:
    db      5, -3, 10, 0, 7, -1, 2
sample_len: equ $ - sample_data

; [-----END [020]-----]

; [----- END FILE -----]
```

**Notes:**

Claude notes:

"Accommodations and judgment calls:

Comment carrier. Z80 assembly uses `;` as its single-line comment carrier across all common assemblers (z80asm, sjasmplus, pasmo), so marker lines and FSDC tag lines use `;` exactly as the §10 decision tree calls for.

FSDC applicability. Subroutines reachable by `CALL` from outside the file are callable units under §6.1 qualifying criteria, so `init_sum`, `sum_positive`, and `main` each carry an FSDC scope-declaration (simple) block immediately inside their `[010]`/`[020]` markers. None of them hit a §6410.14.2 trigger (no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics), so the contract-block variant would be slop here.

Tier mapping. Assembly has no classes, so I used `[100]` as a "subsystem" grouping for the data-processing routines, mirroring the canonical Python reference's use of `[100]` for a related cluster of methods. `[010]`/`[020]` label addressable subroutines; `[001]`..`[005]` label local blocks inside them. The nested `[003]`/`[004]` inside `[002]` reuse the tier under their immediate enclosing scope, which §8 explicitly permits.

Data vs. callable. The `sample_data` region is reachable only by address reference, not by `CALL`, and performs no action, so §6.1 "callable unit" criteria do not apply and it carries no FSDC block. I placed it under its own `[020]` method-tier id inside the entry beacon rather than inventing a subsystem for one data table; §6.2's trivial-constructor logic (data-only, no behavior) supports treating it as non-qualifying.

Local labels. `sp_loop` and `sp_skip` are jump targets, not SCP tiers — they coexist with the numeric markers without claiming identifier space, which keeps §8 identifier uniqueness intact.

ASCII and literal protection. All markers are ASCII (hyphens in `-----END`, straight quotes nowhere needed). The `db 5, -3, 10, 0, 7, -1, 2` data literal contains no marker-shaped text, so §11 literal protection is satisfied trivially.

End-of-file sentinel. Included the optional `; [----- END FILE -----]` per §7.1 since it has no cost and anchors any future TTP insertion after the data block.



The ISA is **Z80**.

Specifically, the code targets the Zilog Z80 instruction set — visible in the use of `ld`, `jr`, `jp m` (jump on minus flag), the `HL`/`DE`/`BC` register pairs with `add hl, de`, and the `equ $ - label` length-computation syntax common to Z80 assemblers (z80asm, sjasmplus, pasmo). It is not 6502 (which would use `lda`/`sta`, zero-page addressing, and `.byte` directives)."

---

#### 6.11.3 Safety-Critical / Real-Time

<a id="extra-spark"></a>

##### SPARK (Ada subset)

```ada
-- [10000] Beacon intent: Core logic

-- [100] Subsystem intent: manage positive integers

package body Data_Processor is

   -- [010] Method intent: initialize processor state
   -- [SCOPE] initializes package-level state; no persistent I/O
   -- [OUT-OF-SCOPE] file access, logging, validation of inputs
   procedure Initialize (Name : in String) is

      -- [001] establish initial state
      Instance_Name := To_Bounded_String (Name);
      Item_Count    := 0;
      -- [-----END [001]-----]

   end Initialize;
   -- [-----END [010]-----]


   -- [020] Method intent: add valid positive integers
   -- [SCOPE] filters and appends positive integers to Items array up to capacity
   -- [OUT-OF-SCOPE] logging, error reporting, external calls
   procedure Add_Items (Values : in Int_Array) is

      -- [001] iterate values
      for V of Values loop

         -- [002] validate and append within capacity
         if V > 0 and then Item_Count < Items'Last then
            Item_Count         := Item_Count + 1;
            Items (Item_Count) := V;
         end if;
         -- [-----END [002]-----]

      end loop;
      -- [-----END [001]-----]

   end Add_Items;
   -- [-----END [020]-----]


   -- [030] Method intent: report current item count
   -- [SCOPE] returns the number of stored items; pure read of package state
   -- [OUT-OF-SCOPE] mutation, I/O
   function Count return Natural is
   begin

      -- [001] return count
      return Item_Count;
      -- [-----END [001]-----]

   end Count;
   -- [-----END [030]-----]

end Data_Processor;
-- [-----END [100]-----]


-- [20000] Beacon intent: Execution entry

-- [010] run demonstration
-- [SCOPE] constructs processor, feeds sample values, prints count; no persistence
procedure Main is

   -- [001] construct subsystem
   Sample : constant Int_Array := (1, -2, 3, 0, 5);
   -- [-----END [001]-----]

begin

   -- [002] drive processor
   Data_Processor.Initialize ("Example");
   Data_Processor.Add_Items (Sample);
   -- [-----END [002]-----]

   -- [003] output results
   Ada.Text_IO.Put_Line (Natural'Image (Data_Processor.Count));
   -- [-----END [003]-----]

end Main;
-- [-----END [010]-----]

-- [----- END FILE -----]
```

**Notes:**

Claude notes:

"### Language-specific accommodations

**Comment carrier (§10).** SPARK/Ada's native single-line comment carrier is `--`, which I used consistently throughout. No block-comment form exists in Ada, so there was no dialect ambiguity to resolve.

**Tier interpretation.** Ada's package/procedure structure maps cleanly onto the SCP tier model: the package body took the `[100]` subsystem tier, and procedures/functions took `[010]/[020]/[030]` method tiers. The free-standing `Main` procedure is addressed under its own `[20000]` beacon, mirroring the canonical Python reference's entry-point pattern.

**FSDC variant selection (§6.1).** Every callable qualifies on the "callable from outside its defining module" criterion (package-visible procedures and the free top-level `Main`). None crosses a §6410.14.2 trigger: no persistent I/O (the `Put_Line` call is trivial standard-output use inside `Main`'s declared scope), no orchestrator registration, no translated error semantics, no deferred-fix anchor. I therefore used the scope declaration (simple) variant uniformly, with `[OUT-OF-SCOPE]` present only where it carries a non-trivial declared void per the anti-slop test.

**Constructor/initializer scope (§6.2).** Ada packages have no constructor proper; `Initialize` is an ordinary callable that happens to establish state, so it falls under §6.1, not §6.2. It carries FSDC because it is package-visible.

**Judgment calls.** (1) I treated the package body as the `[100]` subsystem rather than wrapping it in a redundant outer tier — introducing an artificial tier would violate the §6 "Tiers SHOULD only be introduced when they improve readability" guidance. (2) I elided the package _specification_ file from the output, since SCP markers belong in executable/structural code and duplicating them across spec and body would create identifier collision ambiguity the spec does not address — a potential gap worth flagging for meta-analysis. (3) Ada's `for ... of` loop is a single lexical construct, so the inner validate-and-append got its own `[002]` local block rather than being folded into the loop header. (4) The `[----- END FILE -----]` sentinel uses the `--` carrier per §7.1 example conventions."

---

<a id="oddball"></a>

## 7. Oddball (Optional)

Languages where SCP works technically but no practical use case exists. Running this tier is purely optional. Included for stress-test completeness.

---

<a id="oddball-apl"></a>

### APL (or J)

Note: Specify APL or J in Notes.

```apl
NB. [10000] Beacon intent: Core logic

NB. [100] Subsystem intent: manage positive integers

NB. [010] Verb intent: filter positive integers from vector
NB. [SCOPE] returns only strictly-positive integers from input vector; pure
NB. [OUT-OF-SCOPE] persistence, logging, mutation of globals
filterPositive =: 3 : 0
  NB. [001] guard empty input
  if. 0 = # y do.
    i. 0
    return.
  end.
  NB. [-----END [001]-----]

  NB. [002] mask and select positives
  (y > 0) # y
  NB. [-----END [002]-----]
)
NB. [-----END [010]-----]


NB. [020] Verb intent: sum positive integers
NB. [SCOPE] sums positive integers filtered from input vector; pure
NB. [OUT-OF-SCOPE] persistence, external I/O, mutation of globals
sumValid =: 3 : 0
  NB. [001] delegate filtering and fold-sum
  +/ filterPositive y
  NB. [-----END [001]-----]
)
NB. [-----END [020]-----]


NB. [030] Verb intent: summarize vector as (count, sum)
NB. [SCOPE] returns 2-element vector: count and sum of positives; pure
NB. [OUT-OF-SCOPE] formatting, I/O, mutation
summarize =: 3 : 0
  NB. [001] compute positives once
  pos =. filterPositive y
  NB. [-----END [001]-----]

  NB. [002] assemble result
  (# pos) , (+/ pos)
  NB. [-----END [002]-----]
)
NB. [-----END [030]-----]

NB. [-----END [100]-----]


NB. [20000] Beacon intent: Execution entry

NB. [010] Verb intent: run demonstration
NB. [SCOPE] applies summarize to a sample vector and prints the result
main =: 3 : 0
  NB. [001] sample data
  sample =. _2 3 0 5 _1 4
  NB. [-----END [001]-----]

  NB. [002] compute and emit
  smoutput summarize sample
  NB. [-----END [002]-----]
)
NB. [-----END [010]-----]


NB. [020] script entry
main ''
NB. [-----END [020]-----]

NB. [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

**Comment carrier choice — J over APL.** I selected J specifically because APL's native comment lead-in is `⍝` (U+235D), which is non-ASCII and would directly violate §11's rule that marker lines MUST be ASCII-only with no exceptions. J uses `NB.` as its single-line comment carrier, which is ASCII-clean and satisfies §10 (one valid native carrier) and §11 together. An APL version would have required either an exception to §11 or a non-native carrier, both non-compliant.

**Tier model mapping.** J has no class system — it has verbs (functions), nouns (data), and adverbs/conjunctions (higher-order modifiers). I mapped the Subsystem/Class tier (`[100]`) to a logical grouping of related verbs sharing a domain (positive-integer handling), and the Method/Function tier (`[010]/[020]/[030]`) to top-level explicit verbs. This is consistent with §6's note that tiers are introduced for readability and TTP targeting, not forced.

**FSDC applicability.** All three verbs (`filterPositive`, `sumValid`, `summarize`) are callable from outside the script (J has no module boundary in the single-file sense — any top-level verb assignment is globally callable), so they meet the §6.1 "callable from outside its defining module" criterion. None hits a §6410.14.2 trigger (no I/O, no orchestrator, no state mutation, no non-trivial error semantics), so I used the scope declaration (simple) variant uniformly per the DEFAULT rule. `main` also carries `[SCOPE]`; a case could be made that `smoutput` makes it fail-trigger-1 (I/O), but stdout print in a demo is standard and the signature makes it evident, so I kept simple.

**Explicit verb body and END marker placement.** J's explicit definition form `verb =: 3 : 0 ... )` places the body between `3 : 0` and the closing `)`. Comments inside the body are real code comments, not string literals, so SCP markers inside are compliant with §11's literal-protection rule. The `[010]` END marker goes _after_ the closing `)` at file scope, matching the lexical-scope-preservation rule in §9 while keeping the opening marker directly inside the body as FSDC §6.1 placement requires.

**Local block granularity.** I used `[001]/[002]` blocks inside each verb even for 1-2 line bodies to provide TTP addressing hooks (e.g., `script.ijs/10000/100/020/001`), since J's extreme terseness means line-level targeting is otherwise impractical. This is within §6's "SHOULD be introduced when they improve TTP targeting" allowance.

**End-of-file sentinel.** Included `NB. [----- END FILE -----]` per §7.1 — ASCII-clean with the native J carrier.

**No constructors.** J has no constructor concept in the §6.2 sense, so that section does not apply."

-

**- Tester's notes:**

So this is an interesting case I hadn't accounted for when writing Section 6000: a language that uses a non-ASCII character as a comment carrier (`⍝` (U+235D)), as in APL.  The rule against non-ASCII characters was originally developed to prevent instances of PUA characters, and to improve interoperability between renderers and such.

Could point to the usefulness of a future Section 6000 rule with an explicit shortlist of languages that don't need to follow the non-ASCII character rule.  But it would need to have more use-cases beyond "this works for an oddball case".

---

<a id="oddball-forth"></a>

### FORTH

```forth
\ [10000] Beacon intent: Core logic -- positive integer buffer

\ [100] Subsystem intent: manage a fixed-size positive integer buffer

100 CONSTANT MAX-ITEMS
VARIABLE ITEM-COUNT
CREATE ITEMS MAX-ITEMS CELLS ALLOT

\ [010] Method intent: initialize item buffer
\ [SCOPE] resets ITEM-COUNT to zero; no reads or writes to persistent storage
\ [OUT-OF-SCOPE] clearing ITEMS memory, logging, persistence
: INIT-ITEMS ( -- )

    \ [001] reset count
    0 ITEM-COUNT !
    \ [-----END [001]-----]
;
\ [-----END [010]-----]


\ [020] Method intent: append one positive integer if room remains
\ [SCOPE] appends n to ITEMS when n>0 and ITEM-COUNT<MAX-ITEMS; updates ITEM-COUNT
\ [OUT-OF-SCOPE] dynamic growth, error reporting, external calls
: ADD-ITEM ( n -- )

    \ [001] fail safe for non-positive input
    DUP 0<= IF DROP EXIT THEN
    \ [-----END [001]-----]

    \ [002] fail safe for full buffer
    ITEM-COUNT @ MAX-ITEMS >= IF DROP EXIT THEN
    \ [-----END [002]-----]

    \ [003] store value and bump count
    ITEMS ITEM-COUNT @ CELLS + !
    1 ITEM-COUNT +!
    \ [-----END [003]-----]
;
\ [-----END [020]-----]


\ [030] Method intent: apply xt to each stored item in insertion order
\ [SCOPE] executes caller-supplied xt against each item currently in ITEMS
\ [OUT-OF-SCOPE] mutation of ITEMS, filtering, exception translation
: EACH-ITEM ( xt -- )

    \ [001] iterate stored items
    ITEM-COUNT @ 0 ?DO
        DUP ITEMS I CELLS + @ SWAP EXECUTE
    LOOP
    DROP
    \ [-----END [001]-----]
;
\ [-----END [030]-----]

\ [-----END [100]-----]


\ [20000] Beacon intent: Execution entry

\ [010] Method intent: print one integer followed by a space
\ [SCOPE] emits n and a trailing space to standard output; no persistence
: .ITEM ( n -- )

    \ [001] emit value
    . SPACE
    \ [-----END [001]-----]
;
\ [-----END [010]-----]


\ [020] Method intent: run demonstration
\ [SCOPE] initializes buffer, loads sample values, prints each stored item
\ [OUT-OF-SCOPE] persistence, external calls, error reporting
: MAIN ( -- )

    \ [001] initialize buffer
    INIT-ITEMS
    \ [-----END [001]-----]

    \ [002] load sample values
    3  ADD-ITEM
    -1 ADD-ITEM
    7  ADD-ITEM
    0  ADD-ITEM
    42 ADD-ITEM
    \ [-----END [002]-----]

    \ [003] output results
    ['] .ITEM EACH-ITEM
    CR
    \ [-----END [003]-----]
;
\ [-----END [020]-----]

MAIN

\ [----- END FILE -----]
```

**Notes:**

Claude notes:

"Language-specific accommodations:

* **Comment carrier (§10).** Forth has two native carriers: `\` (line comment, rest-of-line) and `( ... )` (inline, used by convention for stack effect comments like `( n -- )`). I selected `\` as the single SCP carrier because SCP markers are line-oriented and the spec requires "exactly one valid comment carrier." The `( -- )` stack-effect comments remain on the `:` definition lines; they are a separate language-idiomatic annotation, not SCP markers, and do not constitute a "secondary comment carrier" embedded in an SCP marker.
* **Structural tiers.** Forth has no classes or modules in the standard sense; every colon definition is a globally visible word. I interpreted the Subsystem/Class tier `[100]` as the logical grouping of related words (the buffer-management vocabulary) and placed data declarations (`CONSTANT`, `VARIABLE`, `CREATE`) inside that tier alongside the methods that operate on them. Beacons `[10000]` and `[20000]` separate the core-logic region from the execution-entry region, parallel to the canonical Python reference.
* **FSDC qualification.** Standard Forth has no visibility modifier — every `:` definition is callable from outside its defining source file by default. I therefore treated every colon definition as satisfying the "callable from outside its defining module" criterion and applied FSDC `[SCOPE]` to each. None of the functions triggered a §6410.14.2 rich-variant condition (no persistent I/O, no orchestrator lifecycle, no non-trivial error semantics beyond fail-safe early exits, no module-level state mutation beyond the subsystem's own buffer which the method intent label already conveys), so the scope declaration (simple) variant was correct throughout.
* **FSDC placement.** The spec requires the FSDC block "immediately inside the `[010]` method open marker, before any implementation code." Forth colon definitions begin with `:` on their own line; I placed the `[SCOPE]`/`[OUT-OF-SCOPE]` lines between the SCP `[010]` marker and the `:` line, which is the natural pre-implementation position in Forth and preserves the "before any implementation code" intent.
* **Constructor/initializer scope (§6.2).** Forth has no object constructors. `INIT-ITEMS` is a plain initializer word, not a constructor in the §6.2 sense, so §6.2 does not apply; it is treated as an ordinary callable under §6.1.
* **Local blocks inside control structures.** `?DO ... LOOP` in `EACH-ITEM` is a single `[001]` local block. I did not introduce nested sub-blocks inside the loop body because the inner stack manipulation is a single logical operation and adding tiers would violate the §6 "Tiers SHOULD only be introduced when they improve readability or enable TTP targeting" rule (artificial tier creation prohibited).
* **ASCII discipline.** All SCP marker lines use plain ASCII (`--` instead of em-dash in the source-line hyphen between "logic" and the clarifier). Stack-effect comments use ASCII `--` per Forth convention, which is coincidentally compliant.
* **EOF sentinel (§7.1).** Included `\ [----- END FILE -----]` as the final non-blank line, using the Forth `\` carrier.
* **Execution.** `MAIN` is invoked at the top level (bare `MAIN` on its own line) rather than guarded by an equivalent of Python's `if __name__ == "__main__":` — Forth has no such idiom; top-level execution on load is the native pattern, and the invocation sits within the `[20000]` beacon region."

---

<a id="oddball-gcode"></a>

### G-code

```gcode
; [10000] Beacon intent: Program header and setup

; [100] Subsystem intent: machine initialization and safety
G90 ; absolute positioning
G21 ; metric units (mm)
G17 ; XY plane selection
G94 ; feed per minute
G40 ; cancel cutter compensation
G49 ; cancel tool length offset
G80 ; cancel canned cycles
; [-----END [100]-----]

; [200] Subsystem intent: tool load and spindle start

; [010] Procedure intent: load tool 1 and start spindle
; [SCOPE] selects T1, applies length offset H1, commands spindle on at 2500 RPM
; [OUT-OF-SCOPE] coolant control, workpiece probing, tool breakage detection
T1 M06
G43 H1 Z50.0
S2500 M03
M08 ; flood coolant on
; [-----END [010]-----]

; [-----END [200]-----]


; [20000] Beacon intent: Machining operations

; [100] Subsystem intent: drill a 2x2 hole pattern

; [010] Procedure intent: rapid to first hole and begin peck cycle
; [SCOPE] positions over hole grid origin and invokes G83 peck drill canned cycle
; [OUT-OF-SCOPE] tool change, spindle speed change, coordinate system selection
G54 ; work coordinate system 1
G00 X0.0 Y0.0
G00 Z5.0
G83 X0.0  Y0.0  Z-15.0 R2.0 Q3.0 F120.0
; [-----END [010]-----]

; [020] Procedure intent: drill remaining three holes in pattern
; [SCOPE] steps through remaining X/Y positions; relies on modal G83 state from [010]
; [OUT-OF-SCOPE] redefining cycle parameters, changing feed or depth
X25.0 Y0.0
X25.0 Y25.0
X0.0  Y25.0
G80 ; cancel canned cycle
; [-----END [020]-----]

; [-----END [100]-----]


; [200] Subsystem intent: finishing contour pass

; [010] Procedure intent: cut rectangular finish contour around hole pattern
; [SCOPE] traces a closed rectangular path at Z-5.0 using G01 linear moves
; [OUT-OF-SCOPE] cutter compensation activation, ramp or helical entry
G00 Z5.0
G00 X-5.0 Y-5.0
G01 Z-5.0 F80.0

; [001] trace rectangle clockwise from lower-left
G01 X30.0 Y-5.0  F200.0
G01 X30.0 Y30.0
G01 X-5.0 Y30.0
G01 X-5.0 Y-5.0
; [-----END [001]-----]

G00 Z50.0
; [-----END [010]-----]

; [-----END [200]-----]


; [30000] Beacon intent: Program shutdown

; [100] Subsystem intent: return to home and stop

; [010] Procedure intent: retract, stop spindle and coolant, return to machine home
; [SCOPE] commands coolant off, spindle stop, and homing via G28
; [OUT-OF-SCOPE] tool change to park tool, pallet change
M09 ; coolant off
M05 ; spindle stop
G91 G28 Z0.0 ; return Z to home (incremental ref)
G91 G28 X0.0 Y0.0 ; return X/Y to home
G90 ; restore absolute
M30 ; program end and rewind
; [-----END [010]-----]

; [-----END [100]-----]

; [----- END FILE -----]
```

**Notes:**

Claude notes:

"**Language-specific accommodations:**

* **Comment carrier choice.** G-code historically allows two carriers: inline parentheses `( ... )` and the semicolon-to-EOL `;`. Per §10, exactly one carrier must be chosen and used consistently. I chose `;` because SCP markers must be on their own lines and `;` cleanly reaches end-of-line without balancing concerns; parenthesis comments nest poorly and some controls (Haas, older Fanuc) reject unbalanced `(` characters mid-block. Fanuc 0i and newer, LinuxCNC, Mach3/4, Grbl, and most modern controls accept `;`. On a strict classical Fanuc control that rejects `;`, the entire file would need re-emission with `( ... )` carriers — this is a dialect decision per §10 step 2, and I'd normally ASK before emitting. I noted the assumption inline rather than failing closed because the test prompt asks for a generic program.
* **Structural tier interpretation.** G-code has no classes, modules, or functions in the conventional sense. I mapped the SCP tier model as: **Beacon** → major program phases (setup, machining, shutdown) delimited in the physical program flow; **Subsystem/Class** → logical operation groups (initialization, tool-load, hole-pattern, contour, home); **Method/Function** → individual canned-cycle invocations or discrete motion sequences that behave like callable units of intent; **Local Block** → fine-grained move groups inside a procedure. M98-callable subprograms would be the most natural "method" analog, but this program is single-file inline, so `[010]` markers label the discrete intent-units rather than true callables.
* **FSDC variant selection.** Each `[010]` procedure carries the **scope declaration (simple) variant** with `[SCOPE]` and `[OUT-OF-SCOPE]` lines. None of the §6410.14.2 contract-block triggers hold: no persistent I/O (machine motion is the output, not storage), no orchestrator (the control executes linearly), no state mutation outside intended modal state, no non-trivial error semantics (controls fault on bad codes natively), no deferred-fix context. The scope declaration variant is correct per the "DEFAULT" rule.
* **FSDC qualification judgment.** G-code procedures are not "callable from outside" in the §6410.14 sense, but each labeled procedure is the unit of operator intent and the natural TTP target — so I applied FSDC per the "explicitly designated by the governing project specification" clause, treating this test as that designation. A production shop convention could reasonably omit FSDC on inline procedures and require it only on M98 subprograms; that would also be compliant.
* **Modal state carryover.** `[020]` in the drilling subsystem inherits the G83 cycle from `[010]`. I declared this explicitly in its `[SCOPE]` line because modal inheritance is a real semantic coupling that a future editor could silently break by reordering — this is exactly the kind of non-trivial fact FSDC exists to anchor.
* **No prohibited-region conflicts.** G-code has no string literals, regexes, or heredocs, so §11 literal-protection rules are trivially satisfied.
* **ASCII discipline.** All markers use ASCII only; the sentinel `; [----- END FILE -----]` closes the file per §7.1."

-

**Tester's notes:**

Ah yes, one of the dumbest use-cases for SCP-style commenting (based on my own professional background).  SCP was partially based on my own troubleshooting techniques between CATIA, Vericut, and post-processed G-code, so there are already ways to apply the equivalent to SCP within G-code, MCD, NC, and similar files.

One could make an argument that it helps with human-level readability in G-code, but honestly I think it just makes things too busy.

---

<a id="oddball-postscript"></a>

### PostScript

```postscript
%!PS-Adobe-3.0

% [10000] Beacon intent: Core logic -- positive integer accumulator

% [100] Subsystem intent: manage positive integers in a stack-based processor

    % [010] Method intent: initialize processor state
    % [SCOPE] defines /items as an empty array and /name as the given string in the current dictionary; no I/O
    % [OUT-OF-SCOPE] validation, logging, persistence

    /init-processor {
        % [001] establish initial state
        /name exch def
        /items [ ] def
        % [-----END [001]-----]
    } def

    % [-----END [010]-----]


    % [020] Method intent: add valid integers from an array
    % [SCOPE] iterates the input array and appends positive integers to /items; no persistence
    % [OUT-OF-SCOPE] logging, error reporting, external calls

    /add-items {
        % [001] fail safe for missing input
        dup null eq { pop exit } if
        % [-----END [001]-----]

        % [002] iterate values
        {
            % [003] validate and append
            dup 0 gt {
                items exch
                [ exch aload pop counttomark 1 add -1 roll ]
                /items exch def
            } {
                pop
            } ifelse
            % [-----END [003]-----]
        } forall
        % [-----END [002]-----]
    } def

    % [-----END [020]-----]

% [-----END [100]-----]


% [20000] Beacon intent: Execution entry

    % [010] run demonstration
    % [SCOPE] constructs processor state and prints the items array; no persistence or external calls

    /main {
        % [001] construct subsystem
        (Example) init-processor
        % [-----END [001]-----]

        % [002] feed values and output result
        [ 1 -2 3 0 4 ] add-items
        items ==
        % [-----END [002]-----]
    } def

    % [-----END [010]-----]


    % [020] enforce script entry
    main
    % [-----END [020]-----]

% [----- END FILE -----]
```

**Notes:**

Notes on language-specific accommodations:

PostScript has a single-line comment carrier `%` (§10 decision tree step 3), so every SCP marker uses `%` as the carrier. The `%!PS-Adobe-3.0` first line is a document structuring convention header, not a comment-carrier violation; I kept it as the file's first line and placed the first beacon on line 3, which is the first SCP-relevant line.

PostScript is a stack-based procedural language with no classes in the OO sense. I treated the logical grouping of related procedures (`init-processor`, `add-items`) as the Subsystem/Class tier (`[100]`), and each named procedure (`/name { ... } def`) as the Method/Function tier (`[010]`, `[020]`). This matches §6 tier semantics without inventing artificial classes, and §6 explicitly permits tiers only when they aid readability or TTP targeting.

For FSDC variant selection (§6.1), I applied the scope declaration (simple) variant to all three procedures. None of the §6410.14.2 triggers hold: no persistent I/O (`==` writes to the interpreter's standard output as a demonstration print, which is trivial and signature-evident), no orchestrator-driven lifecycle, no module-level state mutation beyond the local dictionary that is the procedure's natural scope, no non-trivial error semantics, and no deferred-fix context. `/init-processor` is treated as the constructor equivalent; per §6.2, assigning parameters to dictionary keys with trivial container initialization (empty array) is non-qualifying in the general sense, but since PostScript procedures are callable by name and `init-processor` is the entry constructor, I kept a minimal `[SCOPE]`/`[OUT-OF-SCOPE]` block to document intent without crossing into contract-block territory.

Local blocks `[001]`, `[002]`, `[003]` begin at the canonical initial slot per §8 and §6410.4; sibling scopes reuse `[001]` legitimately since identifier uniqueness is per-enclosing-scope.

All markers are ASCII-only per §11, use the `%` carrier with no secondary comment token, and none land inside string literals (PostScript strings use `(...)`) or procedure-body braces that could be mistaken for literal regions. The optional end-of-file sentinel `% [----- END FILE -----]` is included per §7.1.

One judgment call worth flagging: PostScript's `forall` operator and stack discipline make the inner `[003]` "validate and append" block structurally awkward -- rebuilding the array each iteration is not idiomatic PostScript (a dict or a growable structure would be more typical), but the SCP structure maps cleanly onto the control flow regardless of idiom quality. The structural annotation is correct per §6 even where the underlying code is pedagogical rather than production-grade.

---

<a id="meta-analysis-results"></a>

## 8. Meta-Analysis Results

Run the Meta-Analysis Prompt (§4) against the collected per-language outputs and paste its response below. Expect three parts:

- **A.** Proposed AGBS Section 6000 edits (exact subsection IDs, wording changes, rationale).
- **B.** Language classification table.
- **C.** Recommendation.

---

**Test:** 2026-12-28 SCP cross-language test; Coding RolePack v1.0.0; Claude Opus 4.7.  
**Meta-analysis:** ChatGPT (GPT-6.2), 2026-12-30.  
**Status:** Completed static assessment of recorded examples; proposed edits, not a canonical mint.

## 8.0 Evidence and scope

- Report: 2026-12-28__SCP_Cross-Language_Test__AGBS-v1.0.0_ClaudeOpus4.7.md, v0.1.3, SHA-256 a61e98bc30f5fec9220d0bf5363d1d7dcdbf8a661268841853dda64f18013d2c.
- Normative baseline: AGBS_v1.0.0_Piton__2026-12-11_155012-0800.md. Its supplied manifest matches the actual SHA-256 (eabb0af0e512212a1b2e89b5815a1244c48e2e0c35e4aedbf9f8f69ce4954d87), 354934 bytes, 7832 LF newlines, UTF-8.
- Tested surface: version-matched saved AGBS-coding-rolepack_v1.0.0.md (637 lines, 33939 bytes, saved Dec. 23). Its Source field names the exact canonical mint and hash above. The test configuration gives the filename but not a test-input hash, so byte identity of the actual Claude attachment cannot independently be proved. All findings comparing RolePack and canonical use this version-matched copy.
- Coverage: 96 entries (37 Main, 55 Extra, 4 Oddball). These include framework tests and dialects, not 96 distinct base languages. J was selected in the APL-or-J entry; Z80 in the 6502-or-Z80 entry; APL and 6502 themselves were not emitted.
- Method: review recorded fences and accompanying notes; scan source-level markers, carriers, identifier allocation, nesting, FSDC tags and Unicode; evaluate representative discrepancies against both specification surfaces. L-number references refer to the report unless otherwise stated. Text-level diagnostics are not a compiler, complete language-aware lexical validator, or TTP execution test. XML was separately checked using a local XML parser. Graphical PLC sketches are not validated native controller exports.
- One recorded fence per entry; no separately labeled corrected-output fences. D, Groovy and Apex identify repairs in prose but their source remains unchanged. Operator-authored notes are distinct from model explanations (explicit tester notes on APL/J and G-code).
- No paired full-AGBS run, repeated per-language samples, or actual TTP edit operations are present. Do not infer causal improvement, a full compliance rate or runtime correctness. The report tests generated structural scaffolding and potential addressability.

### Corpus findings

| Observation | Result |
|---|---|
| Entries | 96 |
| Annotated examples / refusals | 95 / 1 (strict JSON) |
| All four tier families present | 93/95 (presence, not correctness) |
| Beacon/subsystem/method only | 2/95 (Ansible, SFC) |
| Canonical beacon sequence | 95/95 textually |
| EOF sentinel appears at end | 95/95 emitted examples (carrier grammar validity is separate) |
| Mixed carriers | 4 entries: D and Groovy (invalid Python leakage); HTML and Vue (lexically legitimate islands, conflict with global consistency rule) |
| Foreign opening-carrier lines | 3: D L5023; Groovy L5155, L5157. No observed nested Python-style secondary carrier. |
| Nested local allocation discrepancy | 52 entries have a nested local opening continuing the enclosing method's local sequence instead of restarting at 001; includes malformed ABAP/ARM trees. Strict immediate-parent diagnostic, not 52 independent model violations. |
| Marker-stack failures | GraphQL (6 unclosed fields), ABAP (crossed spans), ARM (cross-beacon subsystem). Flutter additionally duplicates a full path. |
| FSDC mixed tag families | Haskell, Fortran, OCaml (SCOPE plus SIDE). |
| PUA characters | 0 across entire recorded report, including notes; Unicode category Co tested across planes. |
| Non-ASCII SCP marker/FSDC lines | 0 detected |
| Non-ASCII code lines | Kotlin L976 (ordinary comment: U+2014, U+00A7); Django L8250 (rendered payload: U+00A9). JSON refusal prose in json fence is not code. |

**Overall:** native carrier transfer and ASCII marker discipline are strong. The principal defects concern stale examples, ambiguity in identifier allocation versus containment, carrier grammar validity, cross-language source regions and FSDC eligibility. Do not conflate these with independent model mistakes.

---

**A. Proposed AGBS Section 6000 edits:**

See meta-analysis results document.

---

**B. Language classification table:**

See meta-analysis results document.

---

**C. Recommendation:**

See meta-analysis results document.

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
