# Minimum Viable Means — An Engineering Philosophy

**Document:** `mvm-engineering-philosophy_v1.0.0.md`
**Status:** Stable (v1.0.0 release)
**Date:** 2026-12-13
**Original Author:** Travis Rillos
**License:** Apache License, Version 2.0
**Companion to:** AGBS (Agent Governance & Behavior Standards) §1350

---

## Table of Contents

- [1. The Principle](#the-principle)
- [2. The Negative Space — What MVM Is Not](#the-negative-space-what-mvm-is-not)
- [3. Origin and Heritage](#origin-and-heritage)
- [4. The MVM Family](#the-mvm-family)
  - [4.1 MVRS — Minimum Viable Rule Subset](#mvrs-minimum-viable-rule-subset)
  - [4.2 MVA — Minimum Viable Agent Selection](#mva-minimum-viable-agent-selection)
  - [4.3 MVS — Minimum Viable Scope](#mvs-minimum-viable-scope)
  - [4.4 MVCtx — Minimum Viable Context](#mvctx-minimum-viable-context)
  - [4.5 MVSu — Minimum Viable Surface](#mvsu-minimum-viable-surface)
- [5. The Industry Critique](#the-industry-critique)
- [6. Tradeoffs and Failure Modes](#tradeoffs-and-failure-modes)
- [7. Relationship to Adjacent Philosophies](#relationship-to-adjacent-philosophies)
- [8. Applying MVM in Practice](#applying-mvm-in-practice)
- [9. Relationship to AGBS](#relationship-to-agbs)
- [10. Closing — On Discipline](#closing-on-discipline)
- [11. Revision History](#revision-history)

---

<a id="the-principle"></a>

## 1. The Principle

**Minimum Viable Means (MVM):** the means employed to achieve an outcome should be calibrated to the requirements of that outcome rather than maximized as a default.

Most engineers will recognize the underlying intuition as **KISS** — "keep it simple, stupid." MVM is the disciplined articulation of that intuition: not "simple" as an aesthetic preference, but *minimum viable means* as an engineering calibration. Where KISS is folk wisdom invoked to dismiss complexity, MVM is the practice of asking *exactly how much* sophistication a given outcome justifies, and stopping there.

The principle is concrete in domains where waste is visible. Properly sizing an air conditioner or heat pump to a house is a textbook MVM problem: an oversized unit short-cycles, fails to dehumidify, wears out faster, and costs more to install and run; an undersized unit never reaches setpoint. The maximalist instinct ("get the biggest one to be safe") produces measurably worse outcomes than calibrated sizing. The same logic governs battery bank sizing for a solar installation: oversized banks waste capital that earns nothing, undersized banks fail during cloudy stretches, and the right size emerges from honest analysis of loads, generation profile, and acceptable risk. Both are MVM made physical. Neither is controversial in their respective fields. The principle is so well-established that building codes and electrical codes encode it.

The principle is straightforward and easy to nod at. The discipline of actually applying it is harder, because the ambient pressure in most engineering cultures runs the other way. The default reach is for the most sophisticated tool available, the largest model that fits, the most expressive framework, the richest abstraction. MVM resists that pull — not by demanding austerity, but by demanding *fit*.

The right amount of sophistication is the question. The maximum is a non-answer.

A useful test: if asked to justify the chosen approach to a careful reviewer who is not impressed by complexity for its own sake, can you defend each layer of sophistication on its own merits relative to the outcome required? If the answer is "well, that's what we always reach for" or "it gives us flexibility we might need someday" or "everyone uses it," the approach is probably not MVM-aligned. If the answer is "this much sophistication, no more, because the outcome demands exactly this," it is.

MVM is not a rule. It is a stance. The output of applying MVM looks different in every context because the outcomes differ. What stays constant is the discipline of asking the question — the deliberate calibration rather than the default reach.

---

<a id="the-negative-space-what-mvm-is-not"></a>

## 2. The Negative Space — What MVM Is Not

Misreadings of MVM cluster in predictable places. Naming them upfront prevents most of them.

**MVM is not minimalism.** Minimalism prefers fewer parts, simpler interfaces, less code, as aesthetic and ideological commitments. MVM has no such commitment. If an outcome genuinely requires a 70-billion-parameter model with elaborate orchestration, that is the MVM choice for that outcome. The principle constrains *unjustified* sophistication, not sophistication itself.

**MVM is not premature simplification.** Premature simplification is removing capability before understanding the requirements; it produces brittle systems that fail when reality exceeds the simplified model. MVM applies *after* the requirements are understood, not before. The phrase "viable outcome" is load-bearing — viability is established first, then means are calibrated to it.

**MVM is not anti-capability.** A team applying MVM does not refuse access to powerful tools. It refuses to reach for them by default. When a small model produces the required outcome reliably, MVM uses the small model. When only a large model can produce the required outcome, MVM uses the large model — and that is correct, not a violation of the principle. Capability is high; means are calibrated.

**MVM is not anti-intellectual.** It does not prefer naive solutions to sophisticated ones. It prefers solutions that are *exactly as sophisticated as required*, which often demands more design thinking than reaching for the maximalist option. A naive solution that fails to produce the required outcome is not MVM-aligned, because it is not viable.

**MVM is not YAGNI.** YAGNI ("You Aren't Gonna Need It") is a specific pattern about deferring features until evidence of need; it operates on the *feature axis*. MVM operates on the *means axis* — the sophistication of the approach used to deliver whatever features are in scope. The two are compatible and often co-applied, but they are different principles.

The discipline is in the *fit*. Matching means to outcomes. Not in austerity, not in withholding, not in suspicion of capability.

---

<a id="origin-and-heritage"></a>

## 3. Origin and Heritage

MVM is named here for the first time as a general engineering philosophy, but the principle did not originate with this document. It was carried forward from a tradition where its application is measurable, accountable, and economically visible: subtractive manufacturing.

The canonical example, and the one that crystallizes MVM more cleanly than any other, is **3-2-1 fixturing with dowel pins instead of machined datum edges**. When you need to index a block of stock onto a machine bed for repeatable positioning, the part has to be constrained in six degrees of freedom relative to three datum references: a primary reference (datum-A, typically the flat surface the part rests on), a secondary reference (datum-B, typically a long edge), and a tertiary reference (datum-C, an adjacent edge). The flat surface is already there — the machine bed itself provides datum-A. The question is how to establish datum-B and datum-C.

The sophisticated answer is to machine long datum edges into the fixture itself for the part to butt up against. The correct answer, in nearly every case, is **three dowel pins**: two pins along the length of datum-B (locating the long edge), and one pin against datum-C (locating the adjacent edge). Two points constrain a line; one additional point constrains the remaining rotational degree of freedom. The part is fully located.

The dowel pins win on every axis that matters. Tolerances are held by commodity dowel pins purchased from any supplier, rather than by machined surfaces that must be inspected, maintained, and re-trued over time. The contact patches are small, so contamination by chips and coolant is mechanically resisted — large machined surfaces accumulate debris and lose contact-line accuracy in ways that are hard to detect. Damage is trivially recoverable: if a pin gets bent or sheared, you replace the pin. Damage to a machined datum edge is a re-machining job. Verification is direct — you can see whether the part is seated against three pins. Verification of a datum edge requires inspection equipment and trust in upstream process discipline.

The dowel-pin fixture loses on exactly one axis: it doesn't look as sophisticated. That isn't a real axis.

The deeper MVM lesson sits underneath the example. You are not reinventing the reference frame for every part — datum-A already exists as the machine bed. The pins do *the minimum additional work* needed to constrain the remaining degrees of freedom, and no more. The maximalist alternative — machining long datum edges — would be redundant work that doesn't earn its keep, because the geometric job (constrain the part in six degrees of freedom relative to a known reference) is already complete with three pins. Adding more contact area doesn't make the part more located; it just makes the fixture more expensive, more fragile, and more demanding of process discipline.

This same pattern, applied across engineering decisions, is what MVM names. The "sophisticated" answer is often defensible in isolation but loses on cost, determinism, debuggability, and survivability when its full lifecycle is honestly accounted. The "dumber" answer wins because the properties that matter — geometric correctness, supply-chain robustness, verifiability, repairability — are properties of the simpler design. Three pins teach themselves; an apprentice machinist can see why they work and can reason from first principles about why two pins on the long edge plus one on the adjacent edge is sufficient. Datum surfaces require trust in invisible upstream process discipline.

A CNC machinist asked to produce a part to specification has to choose tooling, fixturing, feed rates, depth of cut, coolant strategy, finishing operations, inspection cadence, and a dozen other parameters. The maximalist choices — most expensive carbide insert, slowest feed rate for surface quality, most elaborate fixturing for repeatability, most thorough inspection — all *work*. They produce the part to spec. They also produce it slowly, at higher tooling cost, with longer setup, and at lower throughput. A shop that consistently makes maximalist choices loses to a shop that calibrates each parameter to the actual requirements of the part. The principle is enforced by visible accounting: every minute of cycle time, every dollar of tooling, every reject rate is tracked. Waste is legible.

The same discipline applies in machine programming. A toolpath that finishes the part in twelve operations when seven would suffice is not "more thorough" — it is wasteful, slower, and introduces seven extra opportunities for error. A skilled programmer asks, for each operation, whether the part *requires* it. If the answer is no, the operation comes out.

This habit — calibrating means to outcomes, with waste rendered visible by economic accountability — predates AI by decades and exists in many engineering disciplines. It is most visible in manufacturing because the feedback loops are tight and the costs are quantifiable. In HVAC and electrical engineering, the principle is so well-established that building codes encode it (see §1's sizing examples). In software engineering, especially in AI engineering, the feedback loops are slower and the costs are diffuse, so the discipline atrophies. MVM is the explicit articulation of the principle for domains where it would otherwise be lost.

The author's path through Boeing manufacturing engineering, CNC programming since 2003, and CAD/CAM work in Catia V5 since 2003 is not incidental to the formulation. MVM is what good machinists do without naming it. Naming it makes it transferable.

---

<a id="the-mvm-family"></a>

## 4. The MVM Family

MVM is a stance. It applies to every engineering decision, but it sharpens into specific applications when the decision is about a recurring axis. The MVM family names those applications. Each member of the family is MVM applied to a particular decision domain.

The family is open-ended. Alongside the five domain-specific members below, two alt-framings of the umbrella principle itself are recognized and used interchangeably. **Minimum Viable Mechanism** emphasizes the structural axis (what is the simplest mechanism that produces the outcome); **Minimum Viable Implementation (MVI)** emphasizes the realization axis (what is the simplest implementation that achieves it). Both reduce to the same discipline as MVM and are treated as interchangeable per AGBS v1.0.0 §1350. Which framing to use in a given discussion is a matter of emphasis, not a different principle. 

New members will be added as new decision domains become salient. The five articulated below are the ones currently in active use. They are domain-specific applications of one principle, not separate principles.

<a id="mvrs-minimum-viable-rule-subset"></a>

### 4.1 MVRS — Minimum Viable Rule Subset

**Decision domain:** behavioral governance. When configuring an agent or system to behave in a particular way for a particular role or context, what is the minimum set of rules required?

The maximalist failure mode is rule pile-up: every governance concern that has ever come up gets added to a master rule set, the rule set grows unboundedly, models behave badly under the cognitive load of too many directives, and edits to one rule create unforeseen interactions with others. MVRS asks: for *this* role, in *this* context, what subset of the full rule corpus is actually load-bearing? The rest stays cataloged but inactive.

Examples:

- A code-critique role does not need rules governing creative writing voice, tonal calibration for customer service, or output formatting for slide decks.
- A research-summarization role does not need rules governing destructive shell commands.
- A general-purpose assistant role needs a different rule subset than a specialized debugging role.

The discipline is in *minimizing*, not in *enumerating*. Adding a rule "just in case" is the failure mode. Removing a rule that turns out to be load-bearing is the recoverable failure (you add it back). Tolerating an oversized rule set produces drift and degraded behavior in ways that are harder to diagnose because no single rule is wrong — there are just too many.

As of AGBS v1.0.0, MVRS is formalized inside the AGBS protocol itself (§1350 Minimum Viable Means sub-framing; Appendix A canonical terminology entry), with reference implementations shipped as RolePacks at `rolepacks/<pack>/` in the AGBS repository. The philosophy articulated here applies whether or not AGBS is in use; AGBS provides one concrete instantiation, and additional implementations in other governance contexts are encouraged.

<a id="mva-minimum-viable-agent-selection"></a>

### 4.2 MVA — Minimum Viable Agent Selection

**Decision domain:** routing. When a task arrives, which agent — which model, which configured role, which capability tier — is the minimum that produces a viable outcome? ("Agent" rather than "Model" is used deliberately: the "M" initials in MVM / Minimum Viable Mechanism / Minimum Viable Implementation are already load-bearing, and MVA avoids the collision with cleaner acronym space.)

The maximalist failure mode is reflexive routing to the most capable available model. A 70-billion-parameter model can handle "what's two plus two," but routing arithmetic to a 70B model wastes compute, electricity, latency, and cost. Worse, it ratchets organizational expectations upward — once everything routes to the largest model, downsizing feels like a regression even when the outcomes don't degrade.

MVA asks: for *this* task, what tier produces a viable outcome? A small model for arithmetic. A medium model for routine code review. A large model for novel architecture work. A specialized model for domain-specific tasks where the specialization beats raw scale. The router decides; the user does not need to think about it.

MVA is the engineering counter-stance to the industry's structural pressure toward token maximization. Every routing decision is a small vote. A system architected around MVA votes against the maximalist default thousands of times per day.

<a id="mvs-minimum-viable-scope"></a>

### 4.3 MVS — Minimum Viable Scope

**Decision domain:** task definition. When defining what a task is, what is the smallest scope that satisfies the user's actual need?

The maximalist failure mode is scope creep at definition time. A user asks for a function that validates email addresses; the maximalist response is a full input-validation library with internationalization, accessibility helpers, and a configuration system. The user wanted a function. The library is larger, slower to build, harder to maintain, and introduces dependencies the user did not ask for.

MVS asks: what is the user's outcome, stated precisely? The scope is whatever produces that outcome, and no more. Larger ambitions, if relevant, become separate tasks with their own scope definitions — not silent expansions of the original task.

This member of the family is closest to YAGNI in software practice and to the manufacturing principle of building only what the drawing specifies. It maps directly to AGBS §1340 (Minimal Scope Expansion), which formalizes it as a normative requirement for AGBS-conformant agents.

<a id="mvctx-minimum-viable-context"></a>

### 4.4 MVCtx — Minimum Viable Context

**Decision domain:** context window assembly for large language model inference. What is the minimum context required for the model to produce a viable response to *this* request?

The maximalist failure mode is reflexive context maximization: stuff the entire conversation history, every retrievable document, every potentially-relevant memory, and every available tool description into the context window. Frontier-lab tooling actively encourages this pattern by making context windows larger and pricing it as a feature rather than a tax. The result is high token cost per request, lost-in-the-middle attention degradation, slower inference, and counterintuitively *worse* outputs because the model is asked to attend to noise alongside signal.

MVCtx asks: what does the model need, exactly, to produce a viable response? Recent turns, perhaps. A specific retrieved document, perhaps. A targeted memory, perhaps. A description of the tools relevant to *this* request. Not everything available; only what is load-bearing.

This is the most LLM-specific member of the family, and the one with the largest immediate efficiency gains in current AI systems. A context-management layer architected around MVCtx produces lower cost, lower latency, and often *better* responses than one that maximizes context. The empirical evidence is now substantial — research on context-window efficiency, attention degradation in long contexts, and lost-in-the-middle effects all converges on the same conclusion: more context is not better context.

MVCtx maps to implementation patterns including tiered hot/warm/cold context lifecycles and retrieval-on-demand rather than pre-load. Specific implementations are out of scope for this document; the principle is what matters.

<a id="mvsu-minimum-viable-surface"></a>

### 4.5 MVSu — Minimum Viable Surface

**Decision domain:** user interaction surface. What is the minimum user-facing surface required to satisfy the user's task?

The maximalist failure mode is feature accretion in user interfaces: every plausibly-useful affordance is added as a button, a menu item, a configuration option, a sidebar widget. The interface becomes a museum of past requirements. New users face a cognitive cliff. Existing users develop calcified usage patterns that ignore most of the surface.

MVSu asks: what does the user need to see, click, type, or configure, to accomplish *this* task? Everything else is hidden, deferred, or removed. Power users can be served by progressive disclosure (advanced options on request) rather than upfront expansion (advanced options on display).

MVSu is closest to the design discipline of "what would have to be true for this surface to be smaller?" It is a question, not a verdict. The answer is sometimes "nothing — this is already minimal." More often, the answer reveals affordances that were added speculatively and never earned their place.

---

<a id="the-industry-critique"></a>

## 5. The Industry Critique

Naming MVM as a stance requires naming the stance it opposes. This section does that carefully.

The mainstream of contemporary AI engineering operates under sustained structural pressure toward what can be called *maximalism*: the default to larger models, longer contexts, richer toolchains, more expensive inference, broader scope, greater architectural complexity. The pressure is not the result of any individual decision-maker's preference. It is structural — it emerges from the unit economics of frontier-lab business models, the academic incentive to demonstrate frontier capability, and the funding flows that connect the two.

Frontier labs profit per token. Every architectural choice that increases the number of tokens consumed per task increases their revenue. Larger models, longer contexts, more elaborate prompting strategies, multi-agent orchestration, retrieval-augmented generation that pulls more content into context — all of these increase token consumption. Some are genuine capability advances; some are not. Distinguishing the two is harder than it should be because the labs' marketing fuses them.

Academic AI research depends substantially on lab funding, lab compute access, and lab-released models for benchmarking. The result is an academic literature that disproportionately rewards work demonstrating frontier capability and disproportionately under-rewards work demonstrating efficient capability. The latter is harder to publish, harder to fund, and harder to credential despite often being more useful to the field. A graduate student who shows that a 7B model can match a 70B model on a particular benchmark has produced more practical value than one who shows that a 175B model can match a 70B model on the same benchmark, but the latter is more publishable.

Downstream practitioners inherit the framing. The default reach in industry tooling is for the largest available model, the longest available context, the richest available framework. Practitioners who push back are positioned as resource-constrained rather than principled. Maximalism is the unmarked case; efficiency must justify itself.

The harms are real and accumulating. Cost spirals make AI deployments financially fragile. Energy consumption produces measurable environmental impact (a topic AGBS Section 10000 addresses directly). Dependency on hyperscaler infrastructure creates strategic vulnerability — the supply chain attack on LiteLLM in March 2026 was a sharp reminder that maximalist toolchains accumulate attack surface. Interpretability degrades as systems grow more elaborate. Practitioners lose the ability to reason about their own systems because their own systems have become too complex to reason about.

MVM is one coherent counter-stance. It is not the only one. The llama.cpp community, the small-models community, the on-device-AI movement, the deterministic-routing skeptics, and various efficiency-focused research programs are all reaching toward something like the same principle from different angles. What they share is the recognition that *more is not the same as better*, and that the industry's structural pressure toward more is not a neutral force.

This document does not argue that the mainstream is malicious. It argues that the mainstream is *captured* — operating under incentive gradients that produce maximalist outputs as a default — and that explicit, named counter-stances are needed to give practitioners vocabulary for resisting capture. MVM is offered as one such vocabulary.

The point is not to win an argument with frontier labs. The point is to give engineers who build AI systems a coherent way to make different decisions, and a coherent way to defend those decisions to colleagues, managers, and reviewers who have inherited the maximalist defaults.

---

<a id="tradeoffs-and-failure-modes"></a>

## 6. Tradeoffs and Failure Modes

A philosophy that doesn't name its own failure modes is a marketing document. MVM has them. They are listed here so practitioners can recognize them.

**MVM demands more design thinking up front.** A maximalist solution often runs immediately. An MVM-aligned solution requires understanding the actual requirements first, calibrating means to those requirements, and defending the calibration. This is more work, especially in time-pressured environments. Teams that attempt MVM without budget for upfront design often produce incoherent half-measures that have neither the robustness of a maximalist approach nor the elegance of a properly-calibrated MVM approach.

**MVM does not demo well.** A five-minute pitch favors the maximalist approach because more sophistication looks more impressive. An MVM-aligned approach often looks like *less* — fewer features, smaller models, simpler architecture. The reviewer who is shopping for impressiveness will choose against MVM. This is not a failure of MVM; it is a failure of evaluation criteria. But practitioners need to recognize that they will be evaluated by the wrong criteria sometimes, and they need strategies for surfacing the evaluation criteria that actually matter.

**MVM can ossify into "we don't need that."** The discipline is in *calibration*, not in *refusal*. A team that has internalized MVM can drift into reflexive refusal of new capability — rejecting larger models, richer frameworks, or more expressive abstractions because they feel like maximalism. Sometimes the right MVM choice *is* the more sophisticated option. The principle requires honest re-evaluation as outcomes change, not adherence to a previous calibration that has become stale.

**MVM does not compose well with marketing-driven engineering culture.** Cultures that reward demos, feature counts, and "cutting-edge" framings will systematically devalue MVM-aligned work. Engineers operating in such cultures need either to change the culture (slow, hard) or to find venues where MVM is recognized as valuable (also slow, but more tractable). Pure technical excellence will not, by itself, win an argument with marketing-driven incentive structures.

**MVM can produce a false sense of completeness.** Calibrating means to current outcomes is correct; assuming current outcomes are stable is a separate, often wrong, assumption. Systems built with tight MVM discipline against today's requirements can be brittle when requirements expand. The countermeasure is to revisit the calibration as outcomes evolve — MVM is not "calibrate once and ossify" but "calibrate continuously and honestly."

**The principle can be wielded badly.** A senior engineer who invokes MVM to dismiss a junior engineer's proposal without engaging with its merits is not practicing MVM — they are practicing seniority. MVM is a discipline applied to one's own decisions, not a rhetorical weapon for shutting down others' decisions. Cultures where MVM becomes a put-down rather than a self-discipline corrupt the principle.

These failure modes are real. Naming them does not invalidate MVM; it sharpens it. A practitioner who recognizes these patterns can resist them.

---

<a id="relationship-to-adjacent-philosophies"></a>

## 7. Relationship to Adjacent Philosophies

MVM is not the first articulation of "calibrate means to outcomes" in engineering. It sits in a lineage with several adjacent philosophies, each addressing related concerns from different angles. Naming the lineage is part of how MVM becomes legible to engineers who already think this way.

**The Unix Philosophy** (McIlroy, Pike, Raymond, and others). Famously articulated as "do one thing and do it well," "make each program do one thing well," and "write programs that do one thing and do it well." The Unix Philosophy operates on the *composition axis* — how programs combine — and emphasizes small, focused tools that combine into larger workflows. MVM is compatible with the Unix Philosophy and often co-applied; the Unix Philosophy provides the composition discipline, MVM provides the calibration discipline. Both resist the maximalist pull toward monolithic do-everything systems.

**Worse Is Better** (Gabriel, 1989). Argues that simpler, less-elegant designs that ship and propagate often outcompete more-elegant designs that don't. MVM shares the suspicion of premature elegance but differs in motivation — Worse Is Better is descriptive and somewhat resigned (this is what wins), while MVM is prescriptive and disciplined (this is what should be chosen, deliberately, even when fancier options exist). They are compatible; an MVM-aligned design often looks like a Worse Is Better design from the outside, but the internal motivation is different.

**KISS (Keep It Simple, Stupid).** A folk principle widely understood across engineering, expressed many ways and attributed to U.S. Navy aircraft engineer Kelly Johnson in the 1960s. KISS captures the same intuition MVM articulates: that simpler solutions are usually better solutions. Most engineers will reach for KISS first when describing the underlying instinct. MVM is not a replacement — it is the disciplined articulation of what KISS gestures at. Where KISS is folk wisdom, often invoked as a verdict ("just keep it simple"), MVM provides the engineering machinery: a question to ask before committing (what is the minimum that produces a viable outcome?), a family of named applications for recurring decision domains (MVRS, MVA, MVS, MVCtx, MVSu), explicit failure modes to recognize, and concrete patterns for application. A practitioner steeped in KISS who encounters MVM should feel that the principle is familiar but the machinery is sharper. The two are compatible by design; MVM is what KISS becomes when you operationalize it.

**YAGNI (You Aren't Gonna Need It).** From extreme programming. Argues against speculative features. Operates on the *feature axis*. MVM operates on the *means axis*. The two are siblings — both resist speculative expansion — but address different decisions. A feature can be in scope (YAGNI passes) and still be implemented with maximalist means (MVM fails). Both principles are needed; neither subsumes the other.

**The Toyota Production System (TPS) and Lean Manufacturing.** Decades of accumulated discipline around eliminating waste (muda), standardizing only what needs standardization, and producing exactly what is required when it is required. MVM shares TPS's intellectual lineage and inherits the manufacturing tradition's discipline of rendering waste visible. TPS operates at the level of production systems; MVM operates at the level of individual engineering decisions. Both descend from the same conviction that maximalism is rarely the answer when accountability is genuine.

**Ockham's Razor.** "Entities should not be multiplied beyond necessity." A philosophical principle, not specifically engineering. MVM is the engineering application of the same idea — necessity is determined by outcomes, and means beyond necessity are the target of the discipline.

What MVM contributes that the others do not — or contributes more sharply — is the explicit framing of the *means axis* as the locus of discipline, and the family taxonomy that lets the principle be applied precisely to recurring decision domains. Where Unix Philosophy says "do one thing well" and TPS says "eliminate waste," MVM says "calibrate sophistication to outcome, recurringly, in these specific decision domains, with these specific failure modes." It is more explicit machinery for the same general orientation.

This document does not claim originality of the underlying intuition. It claims clearer articulation of the intuition for the specific context of contemporary AI engineering, and a family of named applications that practitioners can use as vocabulary.

---

<a id="applying-mvm-in-practice"></a>

## 8. Applying MVM in Practice

Theory without practice atrophies. This section gives concrete patterns for applying MVM in the contexts where the principle most often fails to be applied.

**The MVM check.** Before committing to an architectural choice, ask: *what is the minimum that produces a viable outcome here?* Write down the answer. If the proposed choice exceeds the minimum, write down the justification for the additional sophistication. If you cannot articulate the justification crisply, the choice probably exceeds MVM. Reduce until you can articulate the justification, or reduce until the proposed choice equals the minimum.

**The defensibility test.** Imagine presenting the choice to a careful reviewer who is not impressed by complexity for its own sake. Can you defend each layer of sophistication on its own merits relative to the outcome required? "It gives us flexibility" is not a defense — flexibility is potential, and potential is not viability. "We might need it later" is not a defense — later requirements get their own scope and their own calibration. "Everyone uses it" is not a defense — capture is everyone using a maximalist default. Defenses that pass: "this layer of sophistication is required because the outcome demands X, and lesser sophistication produces Y failure mode."

**The retrospective review.** Periodically — quarterly is reasonable for most teams — review the last set of architectural choices against MVM. Which ones, in retrospect, exceeded the minimum? Which ones were genuinely justified? Which ones were accreted out of habit or inherited maximalism? The point is not to relitigate every decision; it is to maintain calibration honesty over time. Teams that skip this review drift toward maximalism slowly, and the drift is visible only in retrospect.

**The teaching example.** When introducing MVM to a team or classroom, lead with a concrete example from a domain the audience already understands. For software audiences, the "context window stuffing" anti-pattern in modern LLM applications is a vivid teaching case. For manufacturing audiences, the "twelve-operation toolpath that should have been seven" is the analog. The principle generalizes; the examples don't, so use the example native to the audience.

**The vocabulary discipline.** Use the family names (MVRS, MVA, MVS, MVCtx, MVSu) when applying the principle to recurring decision domains. Vocabulary makes the discipline transferable. "Apply MVRS to this role definition" is clearer than "minimize the rules for this role" because the family name carries the full discipline by reference. Teams that adopt the vocabulary apply the discipline more consistently than teams that reinvent the framing each time.

**The honest re-evaluation.** When outcomes change, re-evaluate the calibration. A choice that was MVM-aligned for last quarter's outcomes may not be MVM-aligned for this quarter's. The principle is not "calibrate once and freeze" but "calibrate continuously and honestly." Teams that resist re-evaluation drift in the other direction — into ossified minimalism that under-serves expanded outcomes.

**The escalation path.** When MVM-aligned choices conflict with cultural pressures (demo-driven evaluation, feature-count metrics, marketing narratives), recognize that the conflict is not technical and cannot be resolved with technical arguments. Either find venues where MVM is recognized as valuable, or build the case for the cultural change separately, or accept that some battles are not winnable in the current culture and pick the ones that are. This is realism, not surrender. Practitioners who burn out trying to win every MVM argument in maximalist cultures stop being practitioners.

---

<a id="relationship-to-agbs"></a>

## 9. Relationship to AGBS

This document is the canonical articulation of MVM. AGBS (Agent Governance & Behavior Standards) §1350 establishes MVM as a core principle of the AGBS protocol and references this document for the full articulation.

The relationship is intentional and structural. AGBS is a normative protocol — a specification of required behaviors for AI-assisted work. The principles AGBS expresses (artifact-first authority, fail-closed handling, deterministic interpretation, minimal scope expansion) are MVM-aligned. They are MVM applied to specific governance domains. By naming MVM as a foundational principle, AGBS makes its underlying stance explicit and gives implementers a coherent frame for understanding why AGBS prefers what it prefers.

Specific AGBS sections that operationalize MVM include (non-exhaustive):

- **§1340 Minimal Scope Expansion** is MVM applied to the edit-scope decision domain (MVS).
- **§1330 Artifact-First Authority** reflects MVM applied to authority sources — canonical artifacts are the minimum viable authority basis, in contrast to the maximalist "use everything that might be relevant" alternative.
- **§5000 Output Authority Constraints** apply MVM to output behavior, requiring outputs to remain within the scope of authoritative inputs rather than expansively inventing.
- **§6000 SCP/TTP** disciplines apply MVM to code modification — targeted addressing rather than maximalist refactoring, structured commenting rather than freeform annotation.

A note on the §1370 Deterministic Fixturing Principle (DFP). AGBS §1350 names DFP as MVM's companion principle for systems whose architecture includes probabilistic components. The framing: MVM governs fixture *simplicity* (how elaborate a mechanism needs to be); DFP governs fixture *existence* (whether a deterministic mechanism is required at all). Together they cover the two halves of the fixture-design question. MVM alone, applied to a system that needs deterministic grounding but lacks it, would produce an elegantly minimal system that silently drifts; DFP alone, applied without MVM, would produce elaborate deterministic scaffolding where simpler would do. The two are intended to be read together, and AGBS's bias toward both reflects the engineering heritage both share.

This document is independent of AGBS in the sense that MVM as an engineering philosophy applies far beyond AGBS-conformant systems. A team building software in a domain that has nothing to do with AGBS can apply MVM and benefit from it. The companion-document relationship reflects this: AGBS canonizes MVM as one of its foundations, but does not own MVM.

The document is released under Apache License 2.0 alongside AGBS, UKOS, and EKOS. The MVM family names (MVRS, MVA, MVS, MVCtx, MVSu) are released as open vocabulary; specific implementations of family members may be subject to separate intellectual property arrangements, but the principles and the family names are open for use, citation, and extension.

---

<a id="closing-on-discipline"></a>

## 10. Closing — On Discipline

A philosophy is only as useful as the discipline of its application. MVM is easy to nod at and hard to practice, especially in cultures that reward maximalism. This document has tried to give the principle clear articulation, the family of applications a precise vocabulary, the failure modes honest naming, and the practice concrete patterns. None of that substitutes for the daily work of asking the question.

What is the minimum that produces a viable outcome here?

Asking the question consistently is the discipline. Answering it honestly is the engineering. Defending the answer to colleagues, managers, and reviewers who have inherited maximalist defaults is the political work. All three are required.

The reward, when MVM is practiced well, is systems that are smaller, faster, cheaper, more interpretable, more maintainable, and more honest than their maximalist alternatives — not because smaller is virtuous in itself, but because the discipline produces fit, and fit is what good engineering looks like.

The principle is old. The vocabulary is new. The work is ongoing.

---

<a id="revision-history"></a>

## Revision History

| Version | Date       | Author        | Summary                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------- | ---------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0.0   | 2026-12-13 | Travis Rillos | Version bump to v1.0.0 alongside AGBS/UKOS/EKOS v1.0.0 launch. Added acknowledgments in §4.1 and §9 that AGBS v1.0.0 has formalized MVRS and RolePack as named protocol concepts (§1350 and Appendix A), with reference RolePacks shipped in the AGBS repo at `rolepacks/<pack>/`. Philosophy and family structure unchanged; the version bump signals coordination with the AGBS v1.0.0 release, not any philosophical revision. |
| 0.1.2   | 2026-05-02 | Travis Rillos | Corrected the dowel-pin example in §3 to manufacturing-accurate 3-2-1 fixturing (datum-A as existing flat surface, two pins for datum-B, one pin for datum-C). Added the deeper MVM lesson the corrected version makes available: pins do the minimum additional work to constrain remaining degrees of freedom against an existing reference, rather than reinventing the reference frame.                                       |
| 0.1.1   | 2026-05-02 | Travis Rillos | Added KISS as folk-version reference and concrete sizing analogies (HVAC, solar batteries) to §1. Added canonical three-dowel-pin example to §3 as the lead manufacturing illustration. Repositioned §7's KISS subsection from dismissive to inviting framing. Removed Merkle-indexed context management reference from §4.4 to preserve trade-secret protection.                                                                 |
| 0.1.0   | 2026-05-02 | Travis Rillos | Initial draft. Establishes MVM as a named engineering philosophy with CNC manufacturing heritage. Defines the MVM family (MVRS, MVA, MVS, MVCtx, MVSu). Articulates the industry critique and the relationship to adjacent philosophies.                                                                                                                                                                                          |

---

*End of document*
