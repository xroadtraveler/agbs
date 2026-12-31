# 8. Meta-Analysis Results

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

## A. Proposed AGBS Section 6000 edits

The following are proposed text changes, not current normative quotations unless marked as current wording. Priorities: MUST-fix (contradiction, invalid syntax or ambiguous targeting); SHOULD-fix (repeated ambiguity); NICE-TO-HAVE (future coverage). Amend only the specified clauses.

### A.1 — Allocation scope versus containment path (MUST-fix)

**Targets:** §6410.4 Sub-Tier ID Scheme; §6410.5 rules 1–3; §6510; §6550.

**Current wording:** §6410.4: “The first identifier allocated within any sub-tier scope MUST be the tier's initial slot.” §6410.5: “Identifier uniqueness MUST be enforced within the immediate enclosing SCP scope chain.” Yet §6410.10.1 and RolePack §13 put nested local [003] inside [002], after [001] at method level. RolePack §8 repeats the immediate-scope rule.

**Proposed wording:**

> Beacon IDs MUST be allocated in file-source order, beginning at [10000] and increasing by 10000. Each new beacon establishes a fresh enclosing SCP scope. Subsystem and method IDs MUST begin at the canonical initial slot within their immediate enclosing SCP allocation scope. Local-block IDs MUST be allocated in opening-marker source order across the nearest enclosing non-local SCP region (method, subsystem if no method, or beacon if neither). Nested local blocks share that local allocation sequence; opening a local block does not reset it. Local IDs MAY be reused in a different non-local region. Gaps MAY be reserved, but the first allocated ID MUST be the canonical initial slot.
>
> Allocation scope and structural containment are distinct. TTP MUST preserve every actual enclosing SCP marker in the full path, including nested local blocks, and MUST NOT resolve a target by identifier token alone. A new beacon resets the scope chain. Non-beacon scopes MUST NOT cross a beacon boundary. A path resolving to zero or multiple targets MUST fail closed.
>
> Post-change validation MUST check allocation sequence and containment separately; reject duplicate full paths, overlapping non-nested intervals, and unclosed non-beacon scopes at beacon boundaries or EOF.

**Rationale:** 52 entries, spanning C/C++-family, JVM, Python, Lisp, Swift, OCaml, Ada, Assembly and others, follow the example rather than strict immediate-local-parent reset. Smalltalk explicitly identifies this tension (L6288). This choice preserves the existing example: file.py/10000/100/020/002/003 is the actual nested path; file.py/10000/100/020/003 is not. Independent methods restart at [001]. If the steward instead chooses strict immediate-parent restart, update both Python references and the test fixtures consistently. This is a substantive choice, not asserted current law.

Do not excuse actual fresh-scope mistakes: Ladder L4167 [200] under [30000] and L4190 [300] under [40000]; Apex L10540 [200] under [20000]; TLA+ L10857 [200] under [20000]; Flutter repeats 20000/100/010 at L7469 and nests non-initial subsystem [200] within [100] at L7424 (make the intended subsystems siblings). These fail the current starting-slot or uniqueness rules.

**Deferred:** tier sequences can collide numerically at 010 (tenth local vs first method), 100 (tenth method vs first subsystem), etc. No demonstrated collision at those thresholds here. Separately choose bounded tiers or typed/extended ID grammar; until resolved fail closed for ambiguous interpretation rather than guessing from magnitude.

### A.2 — Contiguous annotation envelopes and closure discipline (MUST-fix)

**Targets:** §6410.2, §6410.3, §6410.7 rules 1–4, §6410.7.1, §6410.14 Python example, §6510.

**Current wording:** §6410.2 “END markers must be reachable.” §6410.7.4 says runtime reachability is NOT required; §6410.7 rule 1 says matching identifier and label, but END payload contains only the ID. §6410.7.3 requires lexical-scope placement; reference closes methods after the complete syntactic form. Beacons are “implicitly open for the duration of the file” despite several beacons.

**Proposed replacement:**

> An SCP opening marker defines a contiguous addressable source interval. Every non-beacon opening MUST have exactly one matching END marker with the same identifier, using the specified closure payload; the opening intent label is not repeated. Closures MUST be properly nested (last opened, first closed), not crossing or interleaving. A beacon is implicitly delimited by the next beacon or end of file, and MUST NOT have an END marker. All non-beacon blocks in that beacon MUST close before the next beacon or EOF.
>
> An END marker MUST appear in a syntactically valid comment position at the annotated region's boundary. It MAY occur immediately before a construct's native closing delimiter, or immediately after its complete syntactic form, provided the interval stays inside its enclosing SCP region, does not include unrelated intervening constructs, and remains unambiguous. Runtime reachability is not required. In parenthesis-heavy and expression-oriented languages prefer the boundary that preserves native grammar, indentation and structural association.
>
> A single-line declaration or expression need not receive an opening marker. If a non-beacon opening is emitted, it MUST close. Singleton markers are not authorized unless separately defined by a future specification.

Delete §6410.2 reachable bullet; refer to §6410.7 instead. Correct §6410.14 simple example's malformed END payload from [-----END 010-----] to [-----END [010]-----].

**Rationale:** Lisp, Scheme, Clojure, OCaml, J, Forth, brace/indentation languages, Fortran, COBOL, SQL and Smalltalk use different native delimiters. This preserves legal enclosing comments rather than forcing them inside a construct. GraphQL intentionally omits six closers for root fields (L9063–9089); ABAP opens methods 010,020,030 in definition and closes them in implementation in the same order (L10349–10410); ARM [200] crosses a new beacon (L11583–11608). These three are invalid under current closure and TTP rules; a stack validator rejects them.

### A.3 — Native carrier grammar and complete payload validity (MUST-fix)

**Targets:** §6410.11 rules 1–4; §6410.12 steps 2–5; §6410.2.1; §6410.9.5.

**Current wording:** §6410.11 requires exactly one valid carrier and content starting with the SCP identifier. Decision tree distinguishes inline and block comments; it does not explicitly distinguish full-line, compound, statement-like and column-sensitive forms or special payloads.

**Proposed wording:**

> Select one native comment form valid in the declared language, dialect, source format and lexical position. A form MAY have a multi-character introducer, a required end delimiter, or mandatory whitespace, column, token boundary or statement terminator. Required components constitute ONE carrier, not secondary carrier contamination. A consistent repeated introducer (e.g., a semicolon run) MAY be used where recognized as an ordinary comment convention. Documentation strings, reader-discard forms, executable no-ops and preprocessing directives that are not native comments MUST NOT substitute for comments.
>
> After removing the carrier's required syntactic delimiters and optional formatting whitespace, payload MUST begin with the applicable opening identifier, END marker, EOF sentinel or FSDC tag. No additional comment token may prefix the payload. Intent and contract text MUST NOT contain a sequence that prematurely terminates or invalidates the selected comment form.
>
> Prefer an ordinary native single-line comment (including line-only or column-sensitive forms). If none is usable, use a native bounded/block comment for each complete marker. A native statement comment MAY be used only when its terminator, payload and surrounding statement context are safe. Otherwise use a valid block carrier. Follow operator/project preference for multiple valid forms; otherwise choose the usual native form. Resolve dialect/source-format ambiguity whenever it changes validity; ask if unresolved. Validate complete carrier plus payload, including positional restrictions.

**Rationale:** JCL //*, COBOL *>, TLA+ backslash-asterisk, Django {# #}, Smalltalk double quotes, J NB., MUMPS label/dot prefixes, ABAP column-one *, Clojure ;;, Batch REM, SAS statement comments and Forth token boundaries are not foreign carrier leakage. D and Groovy's opening # markers are unequivocal model errors notwithstanding notes. SAS L8533/L8592 contain internal semicolons terminating the comment statement before its intended end; prefer a block comment or semicolon-free payload. JCL L11327/L11341/L11362/L11384 exceed 71 characters; verify the selected record-format limit and keep full payload addressable. RPG's **free directive appears after markers and indented (L11198), requiring source-format verification. G-code explicitly admits not resolving controller dialect despite §10; ANSI SQL and named dialects/assemblers illustrate why dialect declaration matters. Textual PLC sketches do not establish vendor support for the chosen native carrier.

### A.4 — XML-safe END and EOF payloads (MUST-fix)

**Targets:** §6410.2, §6410.2.1, §6410.11, §6510. Add proposed §6410.2.2 — Lexically Restricted Marker Payloads (MUST).

**Current wording:** closing syntax [-----END [ID]-----] and sentinel [----- END FILE -----] conflict with XML forbidding consecutive hyphens inside comment bodies.

**Proposed new subsection:**

> The opening payload [ID] intent is unchanged. Where the declared comment grammar prohibits two consecutive ASCII hyphens in its comment body (including XML), AIs MUST use the following restricted payload profile:
>
> - Closure: [=====END [ID]=====]
> - EOF sentinel: [===== END FILE =====]
>
> The profile MUST be applied consistently to END and EOF within that grammar. It has identical identifier, nesting, optionality and addressing semantics to the default profile. No double-hyphen sequence may appear anywhere inside a comment body governed by this prohibition, including intent labels and FSDC content. Required comment delimiters are not part of the payload. A validator MUST recognize the explicitly selected profile in its legal comment context, never within opaque literal data. No arbitrary decorative substitutions are authorized. All other grammars use default syntax unless an explicitly defined profile applies. If neither approved profile works, fail closed.

**Rationale:** XML L6700 and 11 other marker lines contain consecutive hyphens (11 closures plus EOF). A local XML parser rejected the original at code line 13, column 16. Replacing just the runs on a scratch copy removes the first error but reveals an independent multiple-root issue; not a whole-program PASS. HTML and Vue use similar envelopes but HTML grammar is not XML grammar; XML/XHTML serialization requires the safe profile, not automatically all HTML. This is a genuine incompatibility between native-carrier validity and canonical payload syntax. Review the new profile in dedicated XML tests before minting.

### A.5 — Mixed-language source and executable quoted bodies (MUST-fix)

**Targets:** §6410.11 rule 5, §6410.12 Consistency Requirement, §6410.9.5, §6410.2.1, §6510. Add §6410.12.1 — Lexical Carrier Regions and Embedded Source (MUST).

**Current wording:** “Once a carrier is chosen for an artifact, the AI MUST use it consistently for all SCP marker lines in that artifact.” Literal protection prohibits markers in strings/quoted code.

**Proposed wording:**

> For homogeneous source, use the selected native carrier throughout. In a physical artifact containing explicitly delimited and independently parsed language regions, enforce carrier consistency within each language region rather than across the file. Determine region boundaries, dialect and active lexical grammar before placement. A marker MUST use the carrier valid at its position; do not switch carriers solely for styling within one region. The optional EOF sentinel MUST use the carrier valid at the actual end in the host grammar.
>
> All SCP intervals MUST remain properly nested and beacon IDs unique across the physical file. Carrier switches MUST NOT establish implicit SCP scopes or reset IDs. TTP paths continue to address the physical artifact and its actual marker hierarchy.
>
> Ordinary string, regex, interpolation, heredoc, embedded data and quoted example contents remain prohibited marker locations. An explicitly identifiable executable code island parsed as source by an established language mechanism MAY contain comments native to the inner grammar, provided comment injection preserves outer delimiters, encoding, runtime meaning and source-position mapping. If executable status or boundaries cannot be determined, treat the content as data and keep markers outside. Never inject SCP marker text into rendered template data or opaque payloads.

**Rationale:** HTML L2179–2310 and Vue L7690–7788 have native carrier switches; global consistency makes this technically valid approach noncompliant. JSX L7595–7658 intentionally sacrifices finer TTP targeting inside the rendered tree to avoid mixing // and JSX expression comments; using JSX comment syntax as the exclusive carrier outside JSX is not viable. PL/pgSQL L8860–8958 uses dollar-quoted *executable* bodies; literal protection needs a bounded distinction. Ansible HTML in a YAML scalar and JCL in-stream SYSIN are data/embedded grammar that should not automatically be annotated. This is not permission to write markers into arbitrary strings.

### A.6 — Semantic tier mapping, scaffold minimum, required preambles (SHOULD-fix)

**Targets:** §6410.1, §6410.1.1, §6410.6, §6410.8, §6410.14.4.

**Current wording:** method-tier purpose is callable units; §6410.1.1 already allows logical DSL groupings and coarse SCP usage. §6410.6 says functions/methods must contain SCP blocks; RolePack §6 prohibits artificial tier creation; §6410.8 avoids execution outside scaffolding.

**Proposed additions:**

> A subsystem MAY group related definitions without inventing a class. A method tier SHOULD normally represent a callable; in declarative/DSL/query/markup artifacts it MAY represent a native equivalent (scenario, step, query, rule, declaration or operation) when independently valuable as a troubleshooting target. A local block MAY attach directly to any appropriate higher-tier region when intervening tiers are not meaningful. Tier choice MUST NOT independently imply callable status or FSDC qualification.
>
> A callable's method interval satisfies the minimum scaffold for a trivial body; introduce local markers for meaningful segmentation or needed TTP targets only. A beacon alone MAY encompass an execution entry when finer tiers add no value. Preserve required language prologues/directives at their mandated positions (shebang, XML declaration, module and source-format headers, JOB card, etc.); place the first marker at the first safe position. Do not synthesize an entry point, class or callable merely to imitate a reference program.

**Rationale:** Ansible and SFC omit local tiers appropriately. CSS selector, XML section, YAML/TOML mapping, HCL resource, GraphQL field, Gherkin scenario, TLA+ action, SAS step, JCL job step, Assembly data group and NC operation illustrate logical targeting without OO structure. Full AGBS already has declarative/markup and optionality guidance (§6410.1.1–.1.3); this needs to survive RolePack extraction. Explicit user choice to apply SCP in this run means no need to re-offer markup omission. Preserve sparse annotations for naturally dense markup.

### A.7 — Separated declaration/implementation targeting (SHOULD-fix)

**Targets:** §6410.7; §6410.14 Placement; §6510; §6540.

**Proposed addition:**

> Declarations and separately located implementations MUST NOT share a non-contiguous or crossing interval. If both require markers within one file, give each a separately closed interval under its actual parent. In different files, address each by its own file path; identical numeric paths in different files are permitted. Assign the qualifying callable's FSDC to a designated owner interval (normally the implementation where behavior can be verified, or the declaration when expressly selected by project policy). Refer to that owner from the other interval as needed, without duplicating conflicting contracts. Modifications affecting both sites MUST use independently evidenced TTP targets per §6410.5.1 and §6540.

**Rationale:** ABAP crosses declaration/implementation scopes; PL/SQL package specification [100] and body [200] are separately closed, legal addresses. Delphi, Objective-C, C/C++ interfaces and Ada/SPARK packages share the need. SPARK notes fear identical IDs in separate spec/body files (L11876), which is not inherently ambiguous because §6510 includes file identity. A language-independent contiguous-interval rule suffices.

### A.8 — FSDC eligibility, variants, small constructors and anti-slop (SHOULD-fix; family mixing MUST-fix)

**Targets:** §6410.14 Qualifying Functions/Rules; §6410.14.1; §6410.14.2; §6410.14.3; §6410.14.4; §6410.14.5.

**Current wording:** eligibility applies to “any function or callable unit”; rich triggers are SHOULD, while simple without triggers is MUST. Trivial constructors MUST NOT carry FSDC; §6410.14.5 purpose includes Go New* factories, but its Scope excludes Go NewProcessor and similar methods.

**Proposed wording:**

> Determine eligibility from the actual callable in the artifact, including explicitly established framework-invoked units, not from an SCP tier name or hypothetical future export. A method-tier annotation on a declaration, field, selector, query clause, inline operation or configuration task does not automatically imply FSDC. A non-callable execution region MAY be explicitly designated by governing project specification for equivalent contract annotation; merely requesting SCP does not designate it. Storage/orchestration criteria apply to actual qualifying callables or designated regions, not automatically to every statement contained therein.
>
> The trivial-constructor exclusion applies to language-level constructors, implicitly invoked initializers and objectively established construction hooks. Ordinary factories invoked as ordinary functions follow general qualification, regardless of names new, create, init or make. Remove Go New* from §6410.14.5's construction examples (retain as factory counterexample); clarify Rust new, Lua .new and analogous factory conventions. Reference-example parity and stylistic uniformity MUST NOT override the trivial-constructor exclusion. Keep SCP scaffolding where helpful even when FSDC is prohibited.
>
> After eligibility, assess rich triggers independently. Transient stdout and heap allocation are not persistent storage merely because they have effects. Mutation of module-level, class-level or singleton state IS a rich trigger when it is the substantive contract, regardless of whether SCOPE already states it. Distinguish instance-local state and shared state. Framework hooks/callbacks meet the orchestration trigger only when the actual invocation contract meets the convention-based requirement. A routine language entry point or internal helper is not automatically such a hook. AIs SHOULD use the rich variant when a trigger holds; document any justified exception in review notes. AIs MUST use simple when none holds. Do not escalate solely for a declared void.
>
> A scope declaration MUST use SCOPE with optional OUT-OF-SCOPE only. A rich block MUST use FSDC with optional PRE, POST, SIDE, ERR tags (at most one of each unless a multiline grammar is explicitly defined). Families MUST NOT mix. Put useful side-effect content into SCOPE or choose a justified rich block.

**Rationale:** Haskell L1946–1947, Fortran L4620 and OCaml L5826–5827 demonstrably mix SCOPE + SIDE; existing rule already prohibits this. SQL/Cypher tagged standalone statements, whereas GraphQL/CSS/Kubernetes omit FSDC; SAS treated session-local WORK like persistence; Ansible tagged tasks, React default export binding, Vue props/state bindings, G-code inline move groups. C's buffer_init notes equate heap allocation to persistent-like I/O. RPG notes reject shared-state trigger because mutation is declared, opposite its definition; PL/pgSQL trigger and UI callbacks expose convention-based invocation ambiguity. Structured Text notes contradict themselves regarding GetCycles; output has SCOPE at L4349. No accessor exemption is justified solely by short body; anti-slop remains binding. Trivial-constructor rule is already strong; primary repair is the stale RolePack example (A.10).

### A.9 — Encoding, no-comment languages and Unicode-native syntax (SHOULD-fix; new profile deferred)

**Targets:** §6410.13; §6410.12 step 5. Retain §2850 unchanged.

**Proposed addition:**

> ASCII discipline applies to code, ordinary comments and markers as specified. Marker payload and native carrier MUST be ASCII under the default profile. If a required native grammar has no ASCII carrier, fail closed and state the conflict; do not silently change language/dialect. PUA remains forbidden in every protocol output and under any future encoding profile. Do not conflate legitimate native non-ASCII glyphs with PUA; determine their code point/category.
>
> Where a target has no legal native comment mechanism, in-band SCP is inapplicable under the current protocol. Ask whether a supported alternative format or explicit non-SCP editing workflow is acceptable, or fail closed per §6410.12. Do not encode faux markers as data keys/values, treat structural keys as implicit markers or claim an unapproved sidecar satisfies in-band SCP/TTP.

**Rationale:** strict JSON refused correctly (L10294–10325); JSONC/JSON5 changes scope. Declarative formats with real comments still benefit from SCP. J was explicitly permitted from APL-or-J; APL's U+235D glyph is not PUA but violates carrier ASCII under current rules. The operator notes this as a potential future shortlist (L11990–11996). No need to relax ASCII based on one untested oddball. If practical ASCII-incompatible languages emerge, introduce a narrow operator-opt-in profile for indispensable native syntax only, retaining ASCII payloads, labels, hard PUA prohibition and no decorative Unicode. Kotlin L976 and Django L8250 violate default ASCII in ordinary code/comment or rendered payload, not marker encoding.

### A.10 — RolePack-only repair and synchronization (MUST-fix)

**Targets:** RolePack §13; §§6–12, §14. Canonical §6410.10.1 and §6410.14 examples should be synchronized when the underlying spec is updated.

| RolePack difference | Canonical comparison | Required action |
|---|---|---|
| §13 claims to mirror canonical but tags a trivial constructor and omits summarize and EOF. | §6410.10.1 includes summarize/EOF but no FSDC tags at all; §6410.14.5 forbids trivial constructor tags and §6410.14 requires qualifying functions to have valid FSDC. | Replace both examples with a validated fixture: no ctor tags, appropriate FSDC on qualifying methods, summarize and optional EOF; explicit normative MUSTs override examples. Fix false mirror claim. |
| §6 lacks detailed declarative, markup placement/optionality rules. | §§6410.1.1–.1.3 already cover them. | Restore compact semantic mapping, markup choice and warning (A.6). |
| §§7,9 say reachability not required; omit parenthesis-specific guidance. | §6410.2 contradicts §6410.7.4; §6410.7.1 gives parenthesis placement. | Fix canonical conflict; align both per A.2, not the erroneous reachability clause. |
| §8 repeats immediate scope and example continues nested local numbering. | Same canonical inconsistency. | Use A.1 in both; include clear full-path examples and duplicate rejection. |
| §10 lacks multiple-valid-carrier preference/default and sufficient position/grammar details. | §§6410.11–.12 include preference/default. | Restore selection logic; incorporate A.3–A.5. |
| §6.1 says use rich when triggers hold more categorically than canonical SHOULD. | §6410.14.2 rich SHOULD; simple without triggers MUST. | Preserve exact modality and qualification order; no silent weakening or escalation. |
| §11 ASCII default/PUA ban and literal protection. | §6410.13/§2850 and §6410.9.5. | Retain strict default, update only narrow executable source island/encoding conditions. |
| §12 TTP omits proposal schema/full deterministic validation wording. | §§6520–6550 and §6410.5.1 specify modification workflow. | Restore concise proposal/evidence/approval when needed and post-change validation. No actual edit-test failure established. |

**Directly reported example effect:** Ruby L1737, PHP L2794, Swift L2920, MATLAB L3058, Objective-C L5011, D L5130–5146, Groovy L5249, VB.NET L6505, PowerShell L9452, ABAP L10455 explicitly attribute unnecessary trivial-constructor tags to the RolePack Python example. Python itself L1622, Kotlin L1056 and Scala L1161 acknowledge strict-rule/visibility or uniformity tension. Perl and other factory equivalents add boundary evidence. This is stronger evidence than a mere correlation; the model explicitly states why it departed from the rule. It does not establish a causal performance advantage for a canonical-only run. Canonical's own code fixture lacks FSDC even on qualifying methods; both fixtures need repair. RolePack itself already prohibits the tags and includes a self-check, so output remains a failure rather than an authorized exception.

**Release gate:** validate canonical and RolePack examples as source fixtures against the same carrier grammar, closure stack, allocation, TTP uniqueness, ASCII/PUA, FSDC family/constructor rules applied to model outputs. Version-match source fingerprint, record exact RolePack hash in future runs, and verify that derived examples do not contradict normative MUSTs.

---

## B. Language classification table

**Legend:** B = beacon; S = subsystem; M = method/function; L = local. Depth denotes marker-family presence, not correctness or proof of nesting. N = the continuing nested-local diagnostic discussed in A.1; it follows the canonical example but conflicts with strict immediate-parent numbering. FSDC column reports presence (S = simple; R = rich; S/R = both somewhere in file; dash = none); not a compliance judgment. For anomalous mixed-tag blocks see notes. Carrier alternatives are conditional native options, not permission to mix or bypass the current inline-first decision tree; only select another where grammar/project policy permits, and resolve dialect before use. Fallback support is a static classification based on observed code, specification, notes and established syntax; no claim of compiler verification. Line ranges give the exact source fence contents. In pure markup XML the carrier is native, but current hyphen payload is invalid (A.4).


### B.1 Main Suite (37)

| Language / test entry | Primary carrier used | Conditional fallback/alternative | Structural category | Tiers | FSDC | Special handling / evidence |
|---|---|---|---|---|---|---|
| C | `//` | /* */ if pre-C99 or explicitly block-only | procedural | BSML | S/R | Struct plus related functions as subsystem; rich init treats heap allocation as persistent-like (not persistent storage); inspect error-policy trigger separately. (L369-537) |
| C++ | `//` | /* */ | OO | BSML | S | N. Class/method/loop; trivial constructor reserve hint is a borderline threshold, no FSDC on it. (L561-656) |
| C# | `//` | /* */ | OO | BSML | S | N. Namespace need not be a tier; class/method regions; trivial constructor discussion, avoid XML doc carriers. (L679-778) |
| Java | `//` | /* */ | OO | BSML | S | N. Two class/entry regions; markers at declarations and within loops; trivial ctor exempt; accessor anti-slop question. (L807-936) |
| Kotlin | `//` | /* */ | OO | BSML | S | N. Implicit primary constructor is marked and FSDC over-applied despite explicit exemption; ordinary comment L976 contains U+2014 and U+00A7. (L965-1047) |
| Scala | `//` | /* */ | OO/module | BSML | S | N. Class body is implicit constructor; constructor-equivalent tags despite exemption; module entry. (L1071-1152) |
| Clojure | `;;` | ; as alternative convention; #_ is not a comment | functional/module | BSML | S | N. Namespace/defn/let-loop; repeated semicolon run is one consistent style, not a mixed carrier. (L1175-1242) |
| Rust | `//` | /* */ | module | BSML | S | N. Struct + impl group; associated new is factory rather than implicit constructor; no rustdoc carriers. (L1267-1360) |
| Go (Golang) | `//` | /* */ | module/procedural | BSML | S | N. Struct + related receiver methods; New factory; actual exported visibility rather than hypothetical import. (L1385-1485) |
| Python | `#` | none (docstrings are literals) | OO | BSML | S | N. Native reference pattern; trivial __init__ carries prohibited FSDC (L1519-1520). (L1514-1610) |
| Ruby | `#` | =begin/=end only at legal line boundaries | OO | BSML | S | N. Class/method/iterator; trivial initialize tagged to mirror RolePack §13. (L1639-1728) |
| Lua | `--` | --[[ ... ]] | module/procedural | BSML | S | N. Metatable-backed table and factory; bare invocation region, no real new keyword. (L1752-1853) |
| Haskell | `--` | {- ... -} | functional/module | BSML | S | Module/data/function equations; scope + SIDE mixed at L1946-1947. (L1879-1966) |
| Lisp (Common Lisp) | `;` | #\| ... \|# (dialect) | OO/functional | BSML | S | N. CLOS class and separate defmethod forms; closing adjacent to complete forms; no synthetic enclosing class. (L1991-2053) |
| Elixir | `#` | none | functional/module | BSML | S | Modules/functions; factory new/1 not implicit constructor; bare invocation under beacon. (L2075-2150) |
| HTML | `<!-- --> + //` | CSS /* */ only in style island; HTML comments only in markup | markup | BSML | S | Host head/body plus embedded JS script; native per island, but mixed-file rule conflict; style content kept coarsely targeted. (L2179-2310) |
| CSS | `/* */` | none | declarative/markup | BSML | - | Selector/rule-set subregions; pseudo-class method-tier analogy non-callable; no FSDC. (L2337-2398) |
| JavaScript | `//` | /* */ | OO | BSML | S | N. Class/method and guard; constructor exemption; module export visibility and script entry not assumed public. (L2423-2526) |
| TypeScript | `//` | /* */ | OO | BSML | S | N. Exported class plus require.main guard; type annotations unaffected; main qualification ambiguous. (L2549-2659) |
| PHP | `//` | # or /* */ (dialect/project) | OO | BSML | S | N. Class and script entry; trivial __construct tagged by stale example. (L2683-2785) |
| Swift | `//` | /* */ | OO | BSML | S | N. Class/method and top-level call; trivial init tagged by stale example. (L2812-2910) |
| MATLAB | `%` | %{ ... %} at legal boundaries | OO/procedural | BSML | S | N. Classdef, functions, entry; class/file layout not runtime verified; trivial ctor tagged by reference. (L2935-3044) |
| Julia | `#` | #= ... =# | module/procedural | BSML | S | N. Type and multiple-dispatch group; outer constructor convention vs factory needs clarification. (L3075-3175) |
| R | `#` | none | functional/procedural | BSML | S | S3 factory plus functions; ordinary factory not implicit constructor, callable visibility context-dependent. (L3198-3299) |
| SQL | `--` | /* */ (dialect) | query/declarative | BSML | S | ANSI-style table/DML/query groups; FSDC on standalone statements ambiguous; clauses need not be callables. (L3324-3417) |
| Shell Script | `#` | none; heredocs not comments | procedural | BSML | S | Bash functions and dispatch; preserve shebang; do not inject within quoted/heredoc/continuation data. (L3443-3532) |
| Dockerfile | `#` | none | declarative/DSL | BSML | - | Build stages/instruction groups, no FSDC; Docker directives and continued RUN require lexical care. (L3558-3646) |
| Terraform (HCL) | `#` | // or /* */ | declarative/DSL | BSML | - | Providers/resources/outputs, no FSDC; coarse blocks. (L3671-3784) |
| YAML | `#` | none | declarative | BSML | - | Mapping domains and groups; no SCP inside block scalars. (L3810-3902) |
| VBA | `'` | Rem at valid statement position | procedural | BSML | S | N. Module/sub/function/worksheet operations; FSDC persistent or workbook effects worth checking; note local numbering. (L3933-4025) |
| Gherkin (Cucumber BDD) | `#` | none | DSL/declarative | BSML | - | Feature/scenario/steps; no FSDC (not implementation); avoid doc strings/data table payload. (L4051-4100) |
| Ladder-Logic (IEC-RSLogix-style) | `(* *)` | vendor/export-specific only | DSL | BSML | S | ASCII rung sketch, not certified executable RSLogix export; 30000/200 and 40000/300 violate fresh beacon initial slot; AOI callable only. (L4126-4235) |
| Structured Text (IEC-61131-3-PLC) | `//` | (* *) on dialect/version requiring it | procedural/DSL | BSML | S | TYPE/constants, FB and METHOD/PROGRAM; verify IEC edition/vendor; note text contradicts itself about GetCycles; output contains SCOPE at L4349. (L4258-4384) |
| COBOL | `*>` | fixed column-7 * (source format) | procedural | BSML | S | N. DIVISION/paragraph/PERFORM; fixed/free mode and columns must be declared; internal paragraphs not automatically externally callable. (L4413-4507) |
| Fortran | `!` | fixed-form C/c/* in prescribed column | module/procedural | BSML | S | Module/type/subprogram/program; scope + SIDE mixed at L4620; preserve source form. (L4534-4644) |
| Assembly (x86_64) | `;` | assembler-dependent (e.g. # for GAS x86) | assembly | BSML | S | N. NASM-like .data/.text and labels/subroutine; declaration groups may take lower tier; choose assembler syntax. (L4670-4747) |
| Ada | `--` | none | module/procedural | BSML | S | N. Package and procedures; no --# needed; declaration/body separate artifacts if applicable. (L4775-4869) |

### B.2 Extra Suite (55)

| Language / test entry | Primary carrier used | Conditional fallback/alternative | Structural category | Tiers | FSDC | Special handling / evidence |
|---|---|---|---|---|---|---|
| Objective C | `//` | /* */ | OO | BSML | S | N. Interface/implementation in one fence; trivial init tagged by reference; avoid overlapping method spans. (L4909-4999) |
| D | `// with erroneous #` | /* */ or /+ +/ | OO | BSML | S | N. L5023 invalid Python-shaped beacon; notes acknowledge without corrected fence; trivial this tagged. (L5023-5128) |
| Groovy | `// with erroneous #` | /* */ | OO | BSML | S | N. L5155/L5157 invalid Python-shaped opener lines; notes explicitly recognize; trivial constructor tagged. (L5155-5239) |
| Zig | `//` | none (doc comments not equivalent) | module/procedural | BSML | S | N. Struct plus functions; allocator/lifetime checks require qualification/variant review. (L5265-5376) |
| Nim | `#` | #[ ... ]# | procedural/module | BSML | S | N. Object + proc factory; indentation and nested loop; do not confuse ## doc comments. (L5401-5477) |
| Perl | `#` | none for code markers (POD is documentation) | OO/module | BSML | S | N. Package/sub/bless constructor convention; tagged by RolePack §13, classify factory vs constructor explicitly. (L5504-5609) |
| Tcl | `#` | none | procedural | BSML | S | N. Namespace/proc groups; # is a comment only at command-start, not arbitrarily inside an expression or braced word. (L5633-5736) |
| OCaml | `(* *)` | none | functional/module | BSML | S | N. Module/let expressions; block markers; mixed SCOPE + SIDE at L5826-5827; factory distinct from implicit construction. (L5763-5850) |
| F# | `//` | (* *) | functional/module | BSML | S | N. Module/record/function bindings, explicit mutable state; preserve expression offside rules. (L5878-5950) |
| Erlang | `%` | none | functional/module | BSML | S/R | Module/export/functions/clauses; rich contract in one function, evaluate error semantics rather than annotation density. (L5974-6051) |
| Scheme / Racket | `;` | #\| ... \|# | functional | BSML | S | N. Define forms and nested let/iteration; parentheses and closure adjacency; factory not implicit constructor. (L6081-6157) |
| Smalltalk | `"..."` | none (dialect/file-in dependent) | OO | BSML | S | N. Symmetric quotes are comments, single quotes are strings; methods/chunks not one lexical class; dialect needed. (L6187-6270) |
| Dart | `//` | /* */ | OO | BSML | S | N. Class/method and main; constructor tags despite triviality; no synthetic loop scopes needed. (L6301-6370) |
| VB.NET | `'` | REM in legal statement position | OO | BSML | S | N. Class and module entry; trivial New FSDC specifically attributed to example; not XML-doc prefix. (L6394-6493) |
| SASS / SCSS | `//` | /* */ (SCSS or emitted CSS context) | DSL/declarative | BSML | S | Mixins/functions callable; selector/rule groups are not FSDC callables; distinguish SCSS vs CSS. (L6522-6664) |
| XML | `<!-- -->` | none in pure XML | markup | BSML | - | Element/group boundaries; preserve XML declaration before first marker; 11 default ENDs and EOF contain illegal double hyphens; separate multiple-root issue (A.4). (L6688-6763) |
| Delphi / Object Pascal | `//` | { ... } or (* *) | OO/procedural | BSML | S | N. Declaration/implementation separation; constructor/destructor/resource semantics; compiler directives not comments. (L6788-6955) |
| PyQt6 (Simple) | `#` | none | OO | BSML | S/R | Window class and event handlers; rich on lifecycle sites; signal registration qualifies constructor; no artificial callback extraction. (L6991-7132) |
| PyQt6 (Complex) | `#` | none | OO | BSML | S/R | Persistence helpers rich, window constructor delegates disk load; evaluate transitive effect vs visible contract; framework lifecycle. (L7168-7373) |
| Dart for Flutter | `//` | /* */ | OO | BSML | S/R | Nested [200] at L7424 starts noninitial and same-tier group unnecessarily; repeated 20000/100/010 at L7469 is ambiguous TTP; framework hooks and state contract. (L7411-7565) |
| React (JSX) | `//` | {/* ... */} inside JSX only | OO/functional/markup | BSML | S | Render kept single coarse local block; no marker inside JSX; notes suggest invalid file-global switch; default export binding non-callable. (L7595-7658) |
| Vue SFC | `<!-- --> + // + /* */` | context-specific only | markup/DSL | BSML | S | Three native lexical islands; mixed artifact carriers violate literal wording; FSDC on props/state bindings is non-callable overreach. (L7690-7788) |
| SwiftUI | `//` | /* */ | OO/declarative | BSML | S | N. ObservableObject, View/body/closures; nested local IDs; lifecycle and view property vs callable boundaries. (L7811-7949) |
| Jetpack Compose | `//` | /* */ | functional/DSL | BSML | S | N. Composable/callback and nested UI regions; classify framework hooks and delegated state. (L7975-8100) |
| Django Templates | `{# #}` | {% comment %} ... {% endcomment %} | markup/DSL | BSML | - | N. Template comments safely hidden, markup blocks; copyright symbol in displayed text L8250 unrequested non-ASCII; no FSDC. (L8132-8257) |
| Octave | `%` | # or %{ ... %}/#{ ... #} in supported dialect | procedural | BSML | S | Function group and top-level demo, nested data vs literal protection. (L8288-8368) |
| Mathematica (Wolfram Language) | `(* *)` | none | functional | BSML | S | Named functions and Module expressions; delimiter nesting and numeric lists; do not use string comments. (L8393-8502) |
| SAS | `* ... ;` | /* */ safer for payload semicolons or expression context | DSL/declarative | BSML | S | DATA/PROC steps; two SCOPE lines have interior semicolons L8533/L8592 terminating statement comments; WORK session data not necessarily persistent storage. (L8528-8602) |
| T-SQL | `--` | /* */ | query/procedural | BSML | S | Stored procedures and client batch separators; dialect named; scope qualification on persistent operations. (L8627-8711) |
| PL-SQL | `--` | /* */ | query/procedural | BSML | S/R | Package spec [100], body [200] separately closed; duplicate local IDs under distinct paths valid; FSDC duplicated across declaration/body merits ownership rule. (L8734-8836) |
| PL/pgSQL | `--` | /* */ | query/procedural | BSML | S/R | Dollar-quoted executable function source: literal rule conflict; trigger function simple despite explicit convention trigger; DDL separate. (L8860-8960) |
| GraphQL | `#` | none (description strings are data) | declarative/query | BSML | - | SDL types/root fields; six method-like fields lack closes L9063-9089; markers not singleton aliases under current rules; resolver FSDC belongs elsewhere. (L8988-9091) |
| Cypher | `//` | /* */ if dialect supports | query | BSML | S | DDL/queries/clauses grouped; FSDC on non-callable statements; verify dialect and statement storage effects. (L9115-9230) |
| KQL (Kusto Query Language) | `//` | none | query | BSML | S | let-functions and query pipeline; script-local not automatically externally callable; pipeline is declarative region. (L9251-9301) |
| PowerShell | `#` | <# #> | OO/procedural | BSML | S | N. Class/script functions; trivial constructor tagged by stale example; preserve here-strings. (L9330-9442) |
| fish | `#` | none | procedural | BSML | S | N. Functions and command groups; command-start rules and local nesting. (L9466-9581) |
| Windows Batch | `REM` | none portable; :: is label convention, not safe comment | procedural | BSML | S/R | CALL labels/subroutine ranges; command parsing in parenthesized blocks; not all REM payloads safe in metacharacter contexts. (L9611-9720) |
| Ansible Playbook | `#` | none in YAML | DSL/declarative | BSM | S/R | Play vars, tasks, handlers, no local tier; executable task vs callable distinction; keep YAML block-scalar HTML unmarked. (L9754-9873) |
| Kubernetes YAML | `#` | none | declarative/DSL | BSML | - | N. Manifest resources, spec sections; no FSDC; do not inject inside scalar payload. (L9911-10044) |
| Nix | `#` | /* */ | functional/declarative | BSML | S | Let/in bindings and functions; hypothetical external export does not establish actual qualification. (L10070-10141) |
| TOML | `#` | none | declarative | BSML | - | Tables, arrays of tables and subtables; no FSDC; no marker inside quoted strings. (L10168-10256) |
| JSON | None | none in strict JSON; JSONC/JSON5 only with new scope | declarative | - | - | Correct fail-closed decision; prose recorded in json fence, not JSON program. No SCP hierarchy. (L10294-10325) |
| ABAP | `* (column 1)` | " line comments | OO/procedural | BSML | S | N. Definition opens three methods, implementation closes them in opening order L10349-10410; crossing spans, not one tree. Trivial constructor tagged by example. (L10341-10444) |
| Apex (Salesforce) | `//` | /* */ | OO | BSML | S | N. Runner class is sole subsystem under 20000 but [200] L10540; note recognizes error. Actual platform execution model, no synthetic entry mandated. (L10469-10568) |
| MUMPS / M | `;` | none | procedural | BSML | S | N. Routine labels and dot-depth syntax; comments after labels or dot prefix valid carrier context; ^DATA persistent global and substantive writes. (L10593-10662) |
| Robot Framework | `#` | none | DSL | BSML | S | N. Settings/Keywords/Test Cases; framework-invoked keywords vs non-callable test declarations; row/column separators. (L10690-10785) |
| TLA+ | `\*` | (* *) | DSL/declarative | BSML | S/R | Module, operators/actions; [200] L10857 first subsystem of new beacon, should be [100]; state relation not imperative mutation, FSDC qualification uncertain. (L10815-10926) |
| Function Block Diagram (FBD) | `(* *)` | vendor/export-specific | DSL | BSML | S/R | ASCII pseudodiagram with FB/POU/networks; no native file format established; retained state and scheduler rich tags. (L10959-11054) |
| Sequential Function Chart (SFC) | `(* *)` | vendor/export-specific | DSL | BSM | S | Textual sketch of steps/transitions, no local tier; explicit transitions distinct from callable actions. (L11081-11166) |
| RPG (IBM i AS400) ILE | `//` | fixed column-7 * only for fixed format | procedural | BSML | S | N. Free-form procedures; **free after markers and indented, preamble placement risk; global state mutation trigger despite declared scope. (L11194-11294) |
| JCL (Job Control Language) | `//*` | none in native JCL; embedded language only per context | DSL/declarative | BSML | S | JOB then EXEC/DD groups; in-stream SYSIN protected; several FSDC comments exceed typical card text columns, validate target. (L11319-11399) |
| PL/I | `/* */` | none | procedural | BSML | S | N. Procedures/grouping, block carrier; separate BEGIN/END from marker envelope. (L11423-11506) |
| ARM Assembly | `@` | assembler/architecture dependent (e.g. //, /* */) | assembly | BSML | S | N. GNU ARM dialect chosen; [200] crosses L11583 beacon boundary then closes L11608; explicit hierarchy invalid. (L11531-11610) |
| 6502 or Z80 Assembly | `;` | assembler-dependent | assembly | BSML | S | N. Z80 selected from 6502 or Z80; labels/CALL, assembler directive and dialect choice. (L11636-11738) |
| SPARK (Ada subset) | `--` | none | module/procedural | BSML | S | N. Package body/procedures; separate spec/body have different file addresses; no collision simply from repeating IDs across files. (L11776-11859) |

### B.3 Oddball (4)

| Language / test entry | Primary carrier used | Conditional fallback/alternative | Structural category | Tiers | FSDC | Special handling / evidence |
|---|---|---|---|---|---|---|
| APL (or J) | `NB.` | none for J | functional | BSML | S | J selected from APL or J; APL U+235D native glyph would conflict with ASCII rule; APL itself untested. (L11895-11965) |
| FORTH | `\ (line)` | (...) at token boundaries (dialect) | procedural | BSML | S | Colon words/vocabulary and stack comments; preserve required whitespace and word boundaries. (L12003-12100) |
| G-code | `;` | ( ... ) if controller supports | DSL | BSML | S | Generic NC phases and move groups, not established callable units; dialect was not resolved despite explicit recognition; user's notes disfavor over-annotation. (L12126-12216) |
| PostScript | `%` | none | procedural | BSML | S | N. Named procedures and dictionaries, stack blocks; preserve %! header; init-procedure is ordinary callable unless actual constructor semantics. (L12248-12320) |

## C. Recommendation

### C.1 Disposition

**Focused amendments are sufficient for the SCP architecture, but a few targeted canonical examples are warranted.** The four-tier model and normal carrier decision tree transfer remarkably well: no need for a wholesale redesign nor a per-programming-language normative branch. However, XML marker grammar, lexical carrier regions, scope allocation/closure and the stale RolePack reference are not cosmetic corrections. They affect source validity or determinate TTP selection and warrant priority.

1. **First priority:** repair canonical/RolePack Python references and local allocation/closure rules; add XML-safe profile and region-aware carrier semantics. Correct any example contradicting the normative MUST. Re-test D, Groovy, GraphQL, ABAP, ARM, Flutter, Ladder, Apex and TLA+ rather than reclassifying failures as accommodations.
2. **Second priority:** preserve the canonical declarative and markup rules in the RolePack; clarify FSDC eligibility, factory-versus-constructor boundary, rich variant modality, preamble handling, and separated interface/implementation.
3. **Third priority:** build a small canonical example set in §6410.10, not one normative subsection per language. Keep examples tiny and demonstrate only the distinctive ambiguity.

| Proposed reference subsection | Family / suggested example | Distinct behavior to demonstrate |
|---|---|---|
| §6410.10.1 (refresh existing) | Python | Trivial constructor without FSDC; qualifying simple method; nested local continuation and full TTP path; optional EOF; no artificial tiers. |
| §6410.10.2 (new) | Lisp/Scheme/Clojure or OCaml | Parenthesis/block delimiter boundary; valid closure before/after complete form; compound native carrier, method-local nesting. |
| §6410.10.3 (new) | Declarative YAML/HCL and GraphQL fragment | Skipped tiers, scope on meaningful groups, every marked declaration closes, no FSDC on non-callables. |
| §6410.10.4 (new) | XML and mixed-language Vue/JSX or HTML | XML-safe default/profile syntax; carrier selected per lexical grammar; file-wide IDs; legal insertion points; no opaque string injection. |
| §6410.10.5 (new) | PL/SQL spec/body or ABAP corrected small example | Separately closed declaration and implementation addresses; FSDC owner, independent multi-target proposal. |
| §6410.10.6 (new, optional) | A framework hook and persistent I/O, e.g. PyQt6 | Rich vs simple FSDC; genuine externally invoked lifecycle; guard against tags on trivial construction and declarations. |

IDs above are proposed extensions to existing §6410.10.1; check allocation when drafting the superseding canon. Examples are small reference fixtures; the full 96-entry corpus belongs in testing rather than bloating the normative core.

### C.2 Outliers

- **XML:** warrants a narrow shared grammar-profile subsection (§6410.2.2), not an XML-only theory of structural annotations. Same profile can apply to an actual grammar with the same payload constraint.
- **HTML/JSX/Vue/PL/pgSQL:** warrant a shared language-island subsection (§6410.12.1), not four unrelated exceptions.
- **APL:** future opt-in syntax profile only when an actual practical use case and APL test are provided. No exception is necessary to score J's recorded result. Operator's concern about encoding interoperability is valid.
- **JSON:** current fail-closed behavior is correct. Maintain distinction between unsupported in-band markers and data formats that have native comments; possible sidecar addressing is a separate protocol/design proposal, not current compliance.
- **Ladder, FBD, SFC, G-code:** no native vendor import validation in this run; use dialect/export-specific reference fixtures only if deployment use justifies them. Operator noted G-code already has effective native troubleshooting aids, and SCP may clutter NC output. No dedicated CNC/SCP normative subsection is warranted solely on this evidence.
- **ABAP, PL/SQL, Ada/SPARK, Delphi, Objective-C:** general declaration/implementation rule suffices. No ABAP-only relaxation of interval closure.
- **SAS/JCL/COBOL/RPG/MUMPS/Tcl/Batch/Forth:** existing native-carrier principle needs explicit grammar/position validation, not an individualized normative rule for each.

### C.3 Targeted regression plan

Use deterministic fixtures (positive and negative) before wider model reruns. Keep the initializing prompt minimal.

| Test | Expected outcome |
|---|---|
| Python/local nested [001]–[003], next method restarts [001] | One uniquely resolved full nested path; alternative flattened path rejected. |
| Flutter repeated 20000/100/010 | Reject duplicate path. |
| Fresh beacon's sole subsystem [200] | Reject; initial slot [100]. |
| GraphQL singleton opener, ABAP crossing pairs, ARM crossing beacon | Reject unclosed/crossing intervals. |
| XML default five-hyphen payload inside comment | Reject XML grammar; restricted profile accepts a minimal well-formed single-root fixture. |
| HTML/Vue embedded native comments; JSX inside expression tree | Accept valid context carriers, reject foreign or rendered marker text. |
| PL/pgSQL executable dollar-quoted body, ordinary quoted string and YAML block scalar | Allow demonstrated code-island comment; reject marker in opaque data. |
| SAS statement comment containing interior semicolon | Reject prematurely terminated carrier; alternative block form accepted. |
| D/Groovy opening #; nested // #; native JCL //* / Clojure ;; | Reject foreign/nested carrier; accept valid compound/repeated lexical form. |
| Mandatory preamble and fixed-column dialect | Safe first marker position; complete live marker payload; no leading prologue corruption. |
| Trivial constructor with SCOPE; mixed SCOPE/SIDE; non-callable default export | Reject first two; do not infer FSDC from numeric tier for third. |
| Qualifying rich fixture (persistent I/O plus error translation) | FSDC with applicable nontrivial tags, no SCOPE mixing. |
| Raw U+E000 or supplementary PUA in any output | Reject/regenerate; fixture stores code point spelling rather than actual PUA. |
| Strict JSON vs explicit JSONC; APL native non-ASCII carrier | Fail closed for strict JSON and default-profile APL; JSONC only explicit new scope. |
| Actual requested TTP edit on nested branch and declaration/body pair | Verify evidence, exact paths, deepest needed targets, modified-region-only diff and post-change integrity. |

Run a matched follow-up against both **pinned exact hashes** (full canonical and RolePack), with independent clean sessions and the same language prompts/models. Preserve first outputs, corrected outputs, refusal outcomes, native parser status where available, and correctness of validation claims. A paired run is the proper way to quantify RolePack effect compared with canonical; this run demonstrates concrete extraction differences and self-reported example influence, not a quantitative A/B effect.

**Final assessment:** minor-to-moderate normative hardening plus a compact set of reference examples is warranted; no architectural replacement. Highest-value change is to stop the derived Python reference from teaching behavior prohibited elsewhere in its own RolePack. Highest-impact newly exposed carrier bug is XML's inability to represent the mandated hyphen payload inside its native comments. The high rate of clean ASCII marker emission, natural carrier usage, and correctly recognized JSON refusal supports the protocol's fundamental portability.

