# Meta-Analysis Prompt to ChatGPT

---

## Time-Span

Around 2026-02-10

---

## Prompt

```
begin agbs session

You are continuing AGBS SCP/TTP cross-language validation work using artifact-first continuity.

Artifact Handling Rules:

Artifacts are authoritative when provided.

If required artifacts are missing, DO NOT fail closed.

Instead, output a clearly labeled list of remaining required artifacts and stop.

Do not assume transcript continuity.

Do not proceed with analysis until required artifacts are received.

You will receive (possibly in multiple messages):

A state-first checkpoint artifact + its .manifest.json

The current canonical AGBS pair: 

AGBS .md

AGBS .manifest.json

Generic SCP-annotated program examples for various programming languages

Language Intake Rules:

Each program MUST be associated with a specific programming language.

If the user provides a program without clearly identifying the language,
you MUST stop and ask:
"Please confirm the programming language origin for this program."

Do NOT infer language unless it is unambiguous.

Do NOT analyze a program until its language is confirmed.

Task:

For each language program received:

Analyze comment syntax usage.

Analyze SCP tier depth structure.

Identify mismatches with current Section 6000 SCP/TTP rules.

Record: 

Inline comment leader used

Whether block comments were used

Structural depth pattern (OO, module, procedural, markup, query, assembly, etc.)

Any SCP drift patterns

Final Output (after all languages are analyzed):

A) Proposed AGBS Section 6000 edits:

Exact target subsection IDs

Proposed new subsection IDs (if needed)

Precise rule wording changes

B) Language classification table:

Language

Primary comment leader

Allowed fallbacks

Structural category

Special handling notes

C) Recommendation:

Are minor SCP edits sufficient?

Or is a dedicated canonical example section still warranted?

Execution Discipline:

Process languages incrementally as they are provided.

Do not assume all languages will be provided at once.

If analysis cannot proceed due to missing artifacts,
list missing artifacts and stop.

Otherwise continue iteratively.

Stop after each artifact-status report or language-analysis block
and wait for operator control.
```

---
