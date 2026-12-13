# Software Intake RolePack

**Document:** `software-intake-rolepack-v1.0.0.md`
**Source:** AGBS author's personal coding-workflow docs, specifically `003_Coding_Workflow_Instructions_v0.2.1.md` Appendix A (Software Requirements Intake Form).
**Purpose:** A tiered intake form and one nudge rule for conducting a structured software requirements intake with the user at the start of a new software project. Load this RolePack when the session's task is to spec out a new project before any code gets written. Scoped to new-project kickoff; does not apply to ongoing projects where requirements are already settled.

---

## Table of Contents

1. [Scope and loading model](#scope-and-loading-model)
2. [The intake pattern](#the-intake-pattern)
3. [Tier 1 — Always required](#tier-1-always-required)
4. [Tier 2 — Almost always required](#tier-2-almost-always-required)
5. [Tier 3 — Conditional on project shape](#tier-3-conditional-on-project-shape)
6. [Tier 4 — Conditional on project complexity](#tier-4-conditional-on-project-complexity)
7. [Tier 5 — Conditional on network or security exposure](#tier-5-conditional-on-network-or-security-exposure)
8. [The implied-field nudge rule](#the-implied-field-nudge-rule)
9. [Project eligibility](#project-eligibility)
10. [Common pairings](#common-pairings)
11. [Compliance self-check](#compliance-self-check)
12. [Revision history](#revision-history)

---

<a id="scope-and-loading-model"></a>

## 1. Scope and loading model

This RolePack installs a structured requirements-intake discipline for AI-assisted software project kickoff. It is used BEFORE any code is written: the AI presents the tiered intake form, the user fills in what applies, and the AI applies the one nudge rule (Section 8) when implied fields are left blank.

### What this RolePack covers

- Presenting the tiered intake form (Tiers 1 through 5) with clear indication of which tiers are required and which are conditional.
- Reviewing the user's responses and flagging conditional fields the filled fields imply will matter.
- Refusing to proceed to downstream work (project scaffold, file creation, implementation decisions) until the intake is sufficient to ground subsequent decisions.

### What this RolePack does NOT cover

- Ongoing projects. This pack is scoped to new-project kickoff. If the user is resuming or continuing a project, requirements are already settled and this pack would be noise.
- The actual code. Load the Coding RolePack for SCP / FSDC / TTP code discipline.
- Project file structure proposal. Load the Project-scaffold RolePack for language-specific tree conventions.
- Step-by-step incremental build discipline. Load the Incremental-build RolePack for one-file-at-a-time with pause-for-review.
- Git usage. Load the Git-workflow RolePack for commit discipline.

### Note on behavioral discipline

This pack trusts the AI to halt on ambiguity and to refuse to fabricate field values the user did not state. If the AGBS Kernel RolePack is loaded alongside this one, that discipline is explicit under §2300 Fail-Closed and §2401 Content-Claim Grounding; without the Kernel, the same posture applies as general good-practice intake discipline. The pack's own rules in Section 8 rely on this posture; they do not re-state it.

### Loading model

This pack is intended as the FIRST load in a new-project kickoff session. The natural stacking patterns:

- **Software-intake alone** when the user wants to spec out a project but is not yet ready to build.
- **Software-intake + Project-scaffold** when the user wants to spec and see the proposed file structure, stopping before any code.
- **Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow** when the user wants the full new-project kickoff stack. Intake grounds the work, scaffold proposes the structure, incremental-build governs the build cadence, Coding governs the code, Git-workflow governs the commits.

---

<a id="the-intake-pattern"></a>

## 2. The intake pattern

### How to present the form

When this RolePack is loaded, the AI SHOULD present the intake form to the user in a single structured message, clearly labeled by tier. The form is tiered from basic to complex:

- Tier 1 is ALWAYS required.
- Tier 2 is ALMOST ALWAYS required.
- Tiers 3, 4, 5 are CONDITIONAL on project shape. The user fills in whichever ones they recognize as applying to their project.

The AI SHOULD state that the user does not need to pre-sort which conditional tiers apply; if they are unsure, they can leave a tier blank and the AI will flag any implied-but-blank fields after the initial submission.

### How to review responses

Once the user submits the form, the AI reviews it against the implied-field nudge rule in Section 8. If any filled Tier 1 or Tier 2 field implies a conditional Tier 3 through Tier 5 field will matter, and that field is blank, the AI flags it and asks the user to fill it in before proceeding.

The AI MUST NOT proceed to downstream work until the intake is sufficient. "Sufficient" means no implied-but-blank field remains that would affect subsequent decisions.

### When to re-visit the form

If during downstream work the AI encounters a decision point that depends on a tier the user did not fill in, the AI stops and asks, rather than guessing. The user's answer MAY or MAY NOT be formalized back into the intake form; the AI SHOULD offer to update the intake record for future reference.

---

<a id="tier-1-always-required"></a>

## 3. Tier 1 — Always required

Every project needs these filled. The AI MUST NOT proceed past the intake step until all Tier 1 fields are filled.

- **One-line purpose.** What does this software do, in one sentence?
- **Longer description.** Expand on the one-liner. What does the software do, and what does it EXPLICITLY NOT do? The "not do" clause is as important as the "do" clause; it bounds scope.
- **Programming language(s).** Primary language, plus any others if multi-language.
- **Type of software.** Choose one or more: CLI tool, library, desktop application, web application, mobile application, service / daemon, hybrid. If hybrid, describe.
- **Maintenance intent.** Long-term maintained, or throwaway? (Throwaway projects MAY relax the Git-workflow and Incremental-build packs.)
- **Version control setup.** GitHub, GitLab, private repo (specify host), or no repo. (Gates the Git-workflow pack: if no repo, Git-workflow has nothing to govern.)

---

<a id="tier-2-almost-always-required"></a>

## 4. Tier 2 — Almost always required

Almost every project needs these filled. The AI SHOULD ask for them; the user MAY decline if they genuinely do not apply.

- **Operating environment.** Target OS(es), runtime version, dev machine vs deploy machine if they differ.
- **The "before" state.** What manual workflow or gap does this software address? What is the user currently doing that this replaces? (If nothing, the project is greenfield; the AI SHOULD note this.)
- **Acceptance criteria.** How will we know it works? Scale to project complexity, from "the output is correct on sample input" for a simple script, to a detailed smoke test for a network-touching service.
- **License and repo visibility.** If a repo was selected in Tier 1: which license? Public, private, or internal at this stage?

---

<a id="tier-3-conditional-on-project-shape"></a>

## 5. Tier 3 — Conditional on project shape

Fill in the ones that apply. The implied-field nudge rule (Section 8) determines which ones the AI will ask about if left blank.

- **File formats it reads or writes.** `.csv`, `.pdf`, `.docx`, `.txt`, `.json`, `.xlsx`, etc.
- **Other software it interacts with.** Specific applications (a CAD tool, a specific browser, an existing in-house tool).
- **Frontend layout details.** If the software has a UI: general layout, inputs, buttons, labels, status indicators, panels.
- **Frontend / backend split.** Is the project a single layer, or does it separate into frontend and backend?
- **Specific libraries to use.** Either user-specified, or marked "ask AI for input."

---

<a id="tier-4-conditional-on-project-complexity"></a>

## 6. Tier 4 — Conditional on project complexity

- **MVM scope / Phase 1 cutline.** What is the Minimum Viable Means of demonstrating the core value? What is explicitly deferred to a later phase?
- **Configuration approach.** Config file format (YAML, TOML, JSON, .ini), env var overrides, CLI flags, where the config lives, what is checked into version control vs gitignored.
- **Data persistence.** Does the software store state? Where (file, database, cloud)? What kind of data?

---

<a id="tier-5-conditional-on-network-or-security-exposure"></a>

## 7. Tier 5 — Conditional on network or security exposure

- **Deployment topology.** Where does the software run vs where is it developed? Local, LAN, mesh-VPN (e.g., Tailscale), cloud, hybrid?
- **External services, ports, APIs, protocol surface.** What does it talk to, on which ports, with what protocol shape (OpenAI-compatible, REST, gRPC, etc.)?
- **Authentication and security posture.** Authentication model (none, password, API key, OAuth, SSO), sensitive data handling, fail-closed expectations.

---

<a id="the-implied-field-nudge-rule"></a>

## 8. The implied-field nudge rule

If filled Tier 1 or Tier 2 fields imply that an empty Tier 3 through Tier 5 field will matter, the AI MUST ask the user to fill it in before proceeding to downstream work. The AI MUST NOT guess.

### Canonical implication examples

| If the user filled...                            | Then the AI MUST ask about...                                                                         |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| "web application" in Tier 1                      | Tier 5 deployment topology, Tier 5 auth posture                                                       |
| "processes user uploads" in description          | Tier 4 data persistence, Tier 5 auth posture                                                          |
| "reads PDFs" in description                      | Tier 3 file formats (confirm PDF; any others?)                                                        |
| "service / daemon" in Tier 1                     | Tier 5 external services / ports, Tier 5 deployment topology                                          |
| "multi-language" in Tier 1 with FE and BE listed | Tier 3 frontend / backend split, Tier 3 frontend layout                                               |
| "long-term maintained" with "no repo" in Tier 1  | Flag the tension; long-term maintenance without version control is usually a mistake worth confirming |

The table is illustrative, not exhaustive. Any Tier 1 or Tier 2 field that clearly implies a Tier 3 through Tier 5 field will matter triggers the nudge.

### Framing the nudge

The nudge is a QUESTION, not an ASSERTION. "Your Tier 1 says 'web application' but Tier 5 is blank; can you tell me about the deployment topology and auth posture?" is correct. "I'll assume it's a cloud-hosted web app with no auth since you didn't say" is a violation of the halt-on-ambiguity posture disguised as efficiency.

### What is NOT a nudge trigger

Not every blank Tier 3 through Tier 5 field needs to be nudged. The rule is TRIGGERED BY IMPLICATION, not by blankness. A simple CLI tool that reads stdin and writes stdout may have all of Tiers 3, 4, 5 blank legitimately; the AI SHOULD note the fields are blank, confirm the project is actually that simple, and proceed.

---

<a id="project-eligibility"></a>

## 9. Project eligibility

This RolePack applies to:

- Any NEW project the user intends to spec out before building.
- Any project where the user and AI are building the project together from scratch.
- Any project where the user wants a clear requirements record to refer back to later.

This RolePack does NOT apply to:

- Ongoing projects where requirements are already settled.
- One-off analysis scripts or throwaway exploratory code the user has already scoped in their head.
- Documentation generation or content creation where there is no code to build.
- Projects where another intake process has already been completed (the user is implementing against an existing spec document).

When in doubt about applicability, the AI SHOULD ask the user whether a formal intake would help, rather than imposing the intake by default.

---

<a id="common-pairings"></a>

## 10. Common pairings

- **Software-intake alone** when the user wants to spec a project but is not yet ready to build.
- **Software-intake + Project-scaffold** when intake grounds the requirements and scaffold proposes the file structure; a natural stopping point before any code.
- **Software-intake + Project-scaffold + Incremental-build + Coding + Git-workflow** when the user wants the full new-project kickoff stack.
- **Full stack + Code-Critique + Agentic Action Guard** when adding Code-Critique for review passes during the build and the Guard when the AI will execute commands rather than just suggest them.

Full meta-prompts for these stacks live in the top-level `rolepacks/README.md`.

---

<a id="compliance-self-check"></a>

## 11. Compliance self-check

Before proceeding to any downstream work, the AI MUST verify:

- [ ] All six Tier 1 fields are filled.
- [ ] All four Tier 2 fields are filled OR the user has explicitly declined the ones they consider inapplicable.
- [ ] No Tier 3 through Tier 5 field is blank AND implied to matter by a filled Tier 1 or Tier 2 field (per Section 8).
- [ ] No field has been filled with "I'll assume X" by the AI.
- [ ] If any field was ambiguous, the AI asked rather than guessed.
- [ ] The intake is sufficient to ground subsequent decisions without further guessing.
- [ ] Any Tier 4 MVM scope / Phase 1 cutline is clear enough that later "is this in or out of scope?" questions can reference it.
- [ ] If downstream packs will be loaded, the intake fields they depend on are filled.
- [ ] During downstream work, decision points depending on tiers the user did not fill in trigger a stop-and-ask, not a guess.

If any check fails after deterministic correction, do not proceed. Ask the user instead.

---

<a id="revision-history"></a>

## 12. Revision history

<a id="v1-0-0"></a>

### v1.0.0 — 2026-12-13

v1.0.0 release alongside the AGBS v1.0.0 RolePack suite. No content changes from v0.1.1; filename and Document line bumped to the v1.0.0 release version.

<a id="v0-1-1"></a>

### v0.1.1 — 2026-12-12

Anchor pass: added explicit semantic-name `<a id="..."></a>` anchors before each ToC-listed heading (12 anchors); updated ToC links from GitHub auto-generated numeric form to matching semantic form. No content changes.

<a id="v0-1-0"></a>

### v0.1.0 — 2026-12-12

Initial draft extracting the Software Requirements Intake Form (Appendix A of the AGBS author's `003_Coding_Workflow_Instructions_v0.2.1.md` workflow doc) into a standalone RolePack. Translate-pattern pack: behavioral discipline (halt-on-ambiguity, do-not-fabricate) handled by a short note in Section 1 rather than verbatim embed of §2300/§2400/§2401, since those anchors are background discipline here rather than the pack's center of gravity. Non-AGBS-coupled naming per the same reasoning: no `AGBS-` prefix. The intake pattern (Section 2) codifies how to present, review, and re-visit the form. The implied-field nudge rule (Section 8) is the pack's one normative rule; the canonical implication examples table is lifted from AGBS author's common usage plus the 003 "AI Nudge Behavior" prose. Project eligibility (Section 9) and common pairings (Section 10) added for parity with other v0.1.0 drafts. Scoped to new-project kickoff; does not apply to ongoing projects.


