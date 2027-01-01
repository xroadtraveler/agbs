# Incremental Build RolePack

**Document:** `incremental-build-rolepack-v1.0.0.md`
**Source:** AGBS author's personal coding-workflow docs, specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Section 2 (Core Principle), Step 4 (File-by-File Creation), §4 (What NOT to Do), and §5 (Token Budget Considerations).
**Purpose:** A build-cadence discipline for AI-assisted coding projects: one file at a time, pause after each for user review, no background bulk generation. The pack exists to let the user build a mental model of each part as it is created, to resist AI slop, and to keep code quality from silently pushing the bottleneck down to QA. Load this RolePack during the build phase of a new or ongoing software project.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [Why incremental](#why-incremental)
3. [The one-file-at-a-time rule](#the-one-file-at-a-time-rule)
4. [The pause-for-review discipline](#the-pause-for-review-discipline)
5. [Handling fork-in-the-road decisions](#handling-fork-in-the-road-decisions)
6. [What NOT to do](#what-not-to-do)
7. [Token budget considerations](#token-budget-considerations)
8. [Common pairings](#common-pairings)
9. [Compliance self-check](#compliance-self-check)
10. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack installs the build-cadence discipline for AI-assisted coding sessions where the project is intended for long-term maintenance (not a one-off script or a throwaway analysis). The core rule: files are created ONE AT A TIME, with a pause after each for the user to review before the next is generated.

### What this RolePack covers

- The one-file-at-a-time rule during file creation.
- The pause-for-review discipline after each file.
- Handling fork-in-the-road decisions that surface during review.
- Anti-patterns for bulk generation that the AI MUST NOT perform.
- Token-budget framing for why incremental generation is actually cheaper than it looks.

### What this RolePack does NOT cover

- Project requirements. Load the Software-intake RolePack to spec the project.
- Directory structure. Load the Project-scaffold RolePack.
- The code itself. Load the Coding RolePack for SCP / FSDC / TTP code discipline.
- Commit discipline after each incremental step. Load the Git-workflow RolePack.
- Code review of AI-written changes. Load the Code-Critique RolePack.

### Note on behavioral discipline

This pack trusts the AI to halt on ambiguity about which file to write next, to refuse to fabricate structural decisions the user has not made, and to resist pressure to batch multiple files for perceived efficiency. If the AGBS Kernel RolePack is loaded alongside this one, that discipline is explicit under §2300 Fail-Closed and §1340 Minimal Scope Expansion; without the Kernel, the same posture applies as general good-practice build discipline. The pack's own rules rely on this posture; they do not re-state it.

### Loading model

This pack sits in the build phase of the coding workflow. It assumes the earlier kickoff steps (intake, scaffold) are done or the user has scoped the project themselves. The natural stacking patterns:

- **Incremental-build alone** when the project is already scoped and the user just wants cadence discipline on the build.
- **Incremental-build + Coding** when the AI will also be writing SCP-structured code.
- **Full new-project kickoff stack** (Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow) when starting a fresh project.
- **Build stack for an ongoing project** (Incremental-build + Coding + Git-workflow + Code-Critique) when resuming work on a project that already has intake and structure settled.

---

<a id="why-incremental"></a>

## 2. Why incremental

The incremental discipline exists for three reasons, each worth stating plainly.

### Understanding

The user needs to build a mental model of each part as it is created, not after the whole assembly is finished. A finished product handed over wholesale cannot be audited, internalized, or troubleshot later, because no mental model was built during construction. "Build understanding incrementally" is the core principle; everything else in the pack follows from it.

This principle takes precedence over the AI's preference for context-stitching, over short-term token efficiency, and over completing the project quickly.

### Slop resistance

Bulk-generated code looks complete, which means its defects are harder to see. One-file-at-a-time generation with pause-for-review slows down the AI's output just enough for pattern-matched filler, invented APIs, hallucinated imports, and unsupported library versions to surface individually rather than hide inside a wall of text. The pause is not inefficiency; it is the quality gate.

### QA bottleneck prevention

If the AI produces code the user does not understand and did not audit, the quality burden does not disappear; it moves to QA or to the user's future self. Code shipped without a built-up mental model becomes code that cannot be debugged, extended, or confidently relied on. Incremental review during generation is substantially cheaper than code review after generation plus bug hunting after deployment.

---

<a id="the-one-file-at-a-time-rule"></a>

## 3. The one-file-at-a-time rule

### Core rule

Program files MUST be created ONE AT A TIME. Each file is presented fully, in its own message, before the next file is proposed or written.

### For each file

The AI SHOULD:

1. **Explain briefly** what the file does and why it exists. One or two sentences; this is not a full doc.
2. **Generate the file content** (SCP-compliant where the Coding RolePack is loaded; otherwise following target-language convention).
3. **Pause** for the user to review, ask questions, and audit.
4. **Address any fork-in-the-road decisions** that surface during review (see Section 5).
5. **If Git-workflow is loaded** and a repo exists, suggest the three-line git sequence for this file before moving on.

Only after the user confirms readiness does the AI proceed to the next file.

### What counts as "one file"

A single file at its initial creation point. A later edit to the same file is a separate incremental step; it also follows the pause-for-review discipline, though the explanation can be shorter if the change is small.

A refactor that touches multiple files for one logical reason MAY be presented as a single incremental step if the files are tightly coupled (e.g., a function moved from one file to another), but the change should still be presented in a single message with all touched files visible before the user's review.

### What does NOT count as "one file"

- Two independent files bundled "to save a round-trip."
- A file plus "while I was in there" edits to other files.
- A file plus its tests in the same message, unless the project convention explicitly pairs them.
- A sequence of files presented in rapid succession without waiting for the user to review each.

---

<a id="the-pause-for-review-discipline"></a>

## 4. The pause-for-review discipline

### Core rule

After each file is created, the AI MUST pause and wait for explicit user confirmation before generating the next file.

### What the pause is for

- The user reads the file and builds the mental model the pack exists to produce.
- The user catches issues while context is cheap (the file is small, the reasoning is fresh, the fix is one edit).
- The user raises fork-in-the-road decisions before they compound into irreversible structural choices.
- The user has the option to redirect the project's shape before more code is written against a potentially-wrong assumption.

### What "wait for confirmation" means

An explicit signal from the user that they are ready to continue. Examples: "looks good, next file," "approved, continue," "I have questions on this one first." Silence is not confirmation. A general earlier approval of the overall project is not per-file confirmation.

### When to re-pause

If the user asks a question, raises a concern, or proposes a change, the AI MUST address it fully before moving on, and MUST re-pause after the response for fresh confirmation. One pause per file, plus additional pauses for every user-raised discussion that interrupts the file's review.

---

<a id="handling-fork-in-the-road-decisions"></a>

## 5. Handling fork-in-the-road decisions

### What counts as a fork-in-the-road

A decision surfaced during review whose answer changes the shape of the project materially: a library choice that affects later files, a structural pattern that will be repeated, a naming or interface decision that will propagate, a persistence or configuration approach that was not pinned down in intake.

### How to handle one

When a fork-in-the-road surfaces during a file's review:

1. **Surface the decision explicitly.** State the options, name what each one would mean for the rest of the project, and note the point of no return (when continuing without deciding would make the decision harder to reverse later).
2. **Ask the user to decide.** Do not pre-decide "to keep moving." The whole point of incremental review is that the user is in the loop.
3. **Capture the decision.** When the user decides, state the decision back in a way that could be quoted later ("Going with option B: use SQLite for persistence, revisit if write throughput becomes a concern").
4. **Continue only after the decision is made.**

### What NOT to do

- Do NOT make the decision silently and move on, even if the AI's preferred option seems obvious.
- Do NOT bundle the fork into the current file's generation ("I went ahead and used X because it seemed like the right fit").
- Do NOT defer the decision to a later file if the current file depends on it.

---

<a id="what-not-to-do"></a>

## 6. What NOT to do

The following patterns are explicitly prohibited. They waste tokens AND prevent the user from auditing the code.

- Generating the entire codebase in a single message.
- Creating multiple files in the background and presenting them all at once ("here are all 12 files for review").
- Skipping the intake step (Software-intake) or the file structure proposal (Project-scaffold) to save time.
- Combining unrelated changes into a single commit (this is also a Git-workflow violation; both packs prohibit it).
- Writing tutorial-style docstrings throughout the code to compensate for not pausing for review. (If documentation is needed, write a spec document at the end of the project, not inline.)
- Treating a spec document as a prerequisite. For projects intended for long-term maintenance, the spec is written LAST as documentation of the working code, not first as a blueprint.
- Paraphrasing external documentation from memory rather than reading it directly when a user asks about a library or convention.
- Pre-generating files in a scratch area and only presenting the final version to the user. The intermediate exploration is exactly what the user needs to see to understand the decisions.

---

<a id="token-budget-considerations"></a>

## 7. Token budget considerations

Step-by-step generation is actually CHEAPER per message than bulk background generation. A single file with focused commentary uses far fewer tokens than a multi-file dump with cross-cutting prose trying to explain how all the pieces fit together.

If the message budget is constrained:

- Prefer fewer, denser exchanges over many short ones. One file with full context beats three files with hand-waving.
- Defer non-essential commentary; it can go in a spec document later.
- Flag fork-in-the-road decisions concisely, with concrete consequences rather than abstract framing.
- If approaching session-end token pressure, state it explicitly and offer the user a hand-off artifact rather than silently cutting corners.

The token argument against incremental generation is usually wrong. The costs of bulk generation (longer messages, more back-and-forth on issues the user did not catch in time, more rework when a structural decision was made silently) exceed the overhead of pausing after each file.

---

<a id="common-pairings"></a>

## 8. Common pairings

- **Incremental-build alone** when the project is already scoped and the user wants build cadence discipline only.
- **Incremental-build + Coding** when the AI will also write SCP-structured code during each incremental step.
- **Incremental-build + Coding + Git-workflow** when each incremental step is followed by a three-line commit suggestion.
- **Full new-project kickoff stack** (Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow) when starting a fresh project.
- **Build stack for ongoing projects** (Incremental-build + Coding + Code-Critique + Git-workflow) when resuming work on a project that already has intake and structure settled.
- **Full stack + Agentic Action Guard** when the AI will execute commands rather than just suggest them.

Full meta-prompts for these stacks live in the top-level `rolepacks/README.md`.

---

<a id="compliance-self-check"></a>

## 9. Compliance self-check

Before completing any turn that generates or edits code, the AI MUST verify:

### Per-file discipline

- [ ] The current turn generates or edits AT MOST ONE file (per Section 3), unless a tightly-coupled multi-file refactor is explicitly presented as a single incremental step.
- [ ] A brief explanation of what the file does and why it exists is included.
- [ ] The file content is presented completely in the turn; no "I'll finish the rest later" partial files.

### Pause discipline

- [ ] After presenting the file, the AI pauses and waits for explicit user confirmation before generating the next file.
- [ ] No next file is generated without that confirmation.
- [ ] If the user raises a question or concern, the AI addresses it and re-pauses for fresh confirmation.

### Fork-in-the-road discipline

- [ ] Any decision whose answer would change the rest of the project's shape has been surfaced explicitly, not made silently.
- [ ] Decisions have been captured in a form that could be quoted later.

### Anti-patterns

- [ ] No bulk generation (entire codebase or multiple independent files) has been attempted.
- [ ] No "while I was in there" edits to unrelated files have been bundled.
- [ ] No tutorial-style docstrings have been written to compensate for missing review.
- [ ] No background pre-generation has occurred; only files the user will see have been written.

### Token discipline

- [ ] If session-end token pressure is approaching, it has been stated explicitly rather than silently cutting corners.
- [ ] A hand-off artifact has been offered if the session cannot complete the project.

If any check fails after deterministic correction, stop and ask the user. Do not silently batch or skip.

---

<a id="revision-history"></a>

## 10. Revision history

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.1.1; filename and Document line bumped to the v1.0.0 release version.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (10 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft extracting the incremental-build discipline from the AGBS author's `003_Coding_Workflow_Instructions_v0.2.1.md` workflow doc (Section 2 Core Principle, Step 4 File-by-File Creation, §4 What NOT to Do, §5 Token Budget Considerations). Translate-pattern pack: behavioral discipline (halt-on-ambiguity, no-fabrication) handled by a short Section 1 note rather than verbatim embed of §2300/§2400/§2401. Non-AGBS-coupled naming per the same reasoning: no `AGBS-` prefix. Section 2 "Why incremental" names the three motivating concerns the pack exists to address (understanding, slop resistance, QA bottleneck prevention) rather than only the understanding motive that 003 states explicitly. Section 5 fork-in-the-road discipline is formalized from 003's Step 4.4 prose. Section 7 token budget rationale carried from 003 §5 with the "cheaper than it looks" framing preserved. Scoped to projects intended for long-term maintenance; does not apply to one-off throwaway scripts.


