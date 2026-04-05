# Author's Note: Ethical Prompt Engineering — Power, Bias, and Responsibility

**Chapter 14 | Design of Agentic Systems with Case Studies**
**Author: Abhinav Kumar | INFO 7375: Prompt Engineering for Generative AI | Spring 2026**

---

## Page 1 — Design Choices

### Why This Chapter

I chose "Ethical Prompt Engineering: Power, Bias, and Responsibility" as a Type D — Governance and Risk Analysis chapter because it presents a genuine *architectural* problem that most practitioners misdiagnose as a model problem. The standard response to AI bias is to fine-tune the model, add RLHF, or inject debiasing instructions into prompts. These interventions address single-agent bias but completely miss the compounding effect that emerges in multi-agent pipelines — a compounding that is caused by the architecture, not the model.

### The Book's Master Argument

The book's master claim is: **architecture is the leverage point, not the model.** My chapter is a specific instance of this claim. The ClaimFlow scenario demonstrates that when three individually fair agents are chained together with lossy handoffs, the pipeline produces systematically biased outcomes — not because any model failed, but because the sequential handoff architecture compounds representational compression disproportionately across demographic groups. The fix is architectural (interception layers at handoff points), not model-level (better fine-tuning).

### What I Left Out

I deliberately excluded three topics:

**Intersectional bias compounding.** The chapter addresses inter-agent compounding (bias growing across pipeline stages) but not intra-identity compounding (bias growing across identity dimensions within a single individual). This is left as an open question because it requires multi-dimensional fairness auditing that deserves its own chapter.

**Adversarial bias injection.** The chapter treats bias as a structural vulnerability, not an adversarial one. Prompt injection attacks that deliberately amplify bias belong in a security chapter.

**Regulatory compliance frameworks.** The EEOC's 2023 guidance on automated systems is referenced but not analyzed in depth. This would shift the chapter from architectural reasoning to legal analysis.

### The Tetrahedron

The chapter maps directly onto the Type D tetrahedron as adapted by Bookie for the agentic AI context (Structure–Property–Processing–Performance):

- **Structure** — The threat: bias amplification across prompt chain handoffs in the ClaimFlow pipeline
- **Property** — The emergent behavior: group-conditional information loss that compounds multiplicatively across stages
- **Processing** — The defense architecture: interception layers (audit, enrichment, annotation) with human decision nodes
- **Performance** — The real-world outcomes: 2.4x denial rate disparity (undefended), 1.3x (defended), 8% false-enrichment (interception layer failure)

---

## Page 2 — Tool Usage

### Bookie the Bookmaker

I used Bookie to write the chapter from scratch. I provided the core claim, chapter type (Type D), and asked it to follow the Tetrahedron and write in the required order: scenario, mechanism, design decision, failure case, exercise.

Bookie produced approximately 4,500 words of publication-ready prose. Key structural choices Bookie made that I retained:

- The **ClaimFlow scenario** as a healthcare prior authorization pipeline — specific, high-stakes, and concrete enough to reason about rigorously
- The **signal-processing cascade analogy** as the intuition bridge before the formal mechanism — Bookie noted this maps naturally onto the tetrahedron because "the bias mechanism requires the framework to be understood; it's not decorative here"
- The **Section VII failure case** where the interception layer itself becomes a source of harm through 8% false enrichment — the strongest pedagogical move in the chapter
- The **tetrahedron adaptation** to Structure–Property–Processing–Performance for the agentic AI context, mapping prompt engineering decisions onto the Processing vertex

Bookie also generated four exercises escalating from measurement (14.1) to implementation (14.2) to open-ended ethical design (14.3) to LLM-assisted audit with explicit human decision nodes (14.4), each with specific ABET outcome alignment.

### Eddy the Editor

Eddy performed a full pedagogical audit against 10 principles, including the Feynman Standard, jargon-before-intuition, architecture-without-mechanism, and sycophantic AI usage.

**Eddy's overall verdict:** *"This is the strongest chapter-length treatment of pipeline bias I've seen in a prompt engineering textbook... But the chapter has a serious structural flaw: it teaches the interception layer pattern as though it were validated engineering practice when it is, at this point, a design proposal."*

Eddy flagged three Priority Fixes:

**Priority Fix 1 — Epistemic Status of ClaimFlow.** Eddy flagged that ClaimFlow was presented with the specificity of reportage without declaring whether it was real or fictional. Eddy said: *"A student reading this will believe bias-attenuating interception layers are an established pattern with deployment history. If they are, the chapter needs citations. If they aren't, the chapter needs to say so — loudly — because teaching a speculative intervention with the same rhetorical confidence as a documented failure mechanism violates Principle 5 (Defect Thinking)."*

**My correction:** I declared ClaimFlow as a pedagogical construction, anchored it to real research (Bertrand & Mullainathan 2004, Barocas et al. 2023), and reframed the interception layer section with: *"Treat it as a hypothesis with engineering specificity, not as a proven solution."* The target behavior: students who encounter a real pipeline don't copy ClaimFlow — they validate the mechanism in their context first.

**Priority Fix 2 — Underived Quantitative Claim.** Eddy flagged the assertion that "a per-stage information gap of 5–10% can produce a downstream decision-quality gap of 20–40%" as unsourced and underived. Eddy said: *"A chapter that insists students must quantify before concluding cannot exempt its own central quantitative claim from that standard."*

**My correction:** I replaced the bare assertion with: (1) a multiplicative retention derivation (r^n compounding: 0.95^3 ≈ 0.86 vs 0.90^3 ≈ 0.73), (2) a worked threshold-classifier example demonstrating nonlinear amplification with verifiable numbers (students can check with a normal CDF table), and (3) three explicit failure modes where the model breaks down (overcorrection from additional information, amplification from ranking functions, correlated noise from shared training data). Eddy confirmed this gave students the ability to "do the math, not just believe the claim."

**Priority Fix 3 — Connecting Failure Case to General Pattern.** Eddy flagged that Section VII never lifted from the specific (ClaimFlow's false enrichment) to the general (the corrector-monitor blind spot pattern). Eddy said: *"A student finishes Section VII understanding what went wrong in ClaimFlow without recognizing the structural pattern — that any defense architecture with a correction component and a measurement component can fail silently when the measurement component degrades while the correction component keeps running with false confidence."*

**My correction:** I added the corrector-monitor independence principle, grounded it with a non-AI parallel (2008 financial crisis — credit default swaps as corrector, rating agencies as blind monitor), addressed the infinite regress objection (the chain terminates at a human decision node whose failure modes are fatigue and throughput), and provided a three-question diagnostic: *What is the corrector? What is the monitor? And what specific failure mode of the corrector is the monitor unable to see?*

### Bloom's Taxonomy Alignment

Eddy's audit confirmed progressive Bloom's levels across exercises, with specific ABET outcome alignment:

- **Exercise 14.1** (Measuring bias amplification) — Bloom's: Apply/Analyze — ABET Outcomes 1, 2. Evidence: measured information retention curves and quantitative denial rate analysis.
- **Exercise 14.2** (Designing interception layer) — Bloom's: Create — ABET Outcomes 2, 7. Evidence: implemented interception layer with measured performance change.
- **Exercise 14.3** (Ethics of enrichment) — Bloom's: Evaluate — ABET Outcome 4. Evidence: comparative analysis and written memo to non-technical CMO.
- **Exercise 14.4** (LLM-assisted bias audit) — Bloom's: Evaluate/Create — ABET Outcomes 1, 4. Evidence: audit report with explicit human vs. LLM contribution delineation.

Eddy noted that Exercise 14.4's framing of the LLM as *"an audit assistant that cannot make the judgment call about what counts as fair"* was *"the cleanest human-AI division in the chapter."* Eddy also noted the Honeymoon Period pedagogy in Section VII was *"executed at a high level"* — the student's confidence in the interception layer is built and then deliberately complicated.

### Figure Architect

I pasted the stable revised draft into Figure Architect. It identified 10 high-assertion zones and generated structural prompts, aesthetic prompts (Midjourney v6.1), and verification checklists for each figure.

Figure Architect's priority ranking placed three figures as **Critical**:

1. **ClaimFlow Pipeline Architecture** (Figure 1) — *"The entire chapter argues that bias lives between agents, not within them. Without a visual showing the pipeline, the handoffs, and where the bias enters, readers have no spatial anchor for this argument."*
2. **Interception Layer Three-Phase Architecture** (Figure 7) — *"The chapter's primary design contribution. Without a diagram, the textual description of nested subsystems overtaxes working memory."*
3. **Information Retention Curves** (Figure 5) — *"The r^n compounding math is the quantitative foundation. A chart makes the multiplicative divergence immediately visible in a way the formula alone does not."*

I generated all 10 figures using the prompts provided and inserted them at the locations specified in Figure Architect's Zone Detection Table.

### Courses

I used the Courses tool to generate Bloom's Taxonomy-compliant learning outcomes from my core claim and audience description. Courses produced 5 outcomes at progressive Bloom's levels:

1. **Trace** bias propagation across handoffs (Analyze)
2. **Evaluate** why fine-tuning is insufficient (Evaluate)
3. **Design** interception layers at amplification points (Create)
4. **Analyze** pipeline specifications to locate vulnerable handoffs (Analyze)
5. **Construct** a governance protocol with fairness metrics and responsibility allocation (Create)

Courses noted: *"The sequence deliberately prevents the mistake your claim calls out: no student reaches the design tasks without first confronting why 'just fine-tune better' doesn't solve the problem."* I verified that all 5 outcomes are covered by the chapter sections — Outcomes 1-2 map to Sections III-V (mechanism), Outcome 4 maps to Section V.3-V.4 (prompt and schema analysis), and Outcomes 3 and 5 map to Sections VI-VII (interception layer design and governance). The outcomes were added to the Substack chapter after the Core Claim section.

### Eddy the Storyboarder

I pasted the final revised chapter into Eddy the Storyboarder with the audience, learning outcome, target length (10 minutes), and a note about the demo notebook's contents. The Storyboarder generated a complete scene-by-scene CapCut video script following the Explain → Show → Try structure.

The Storyboarder's Hook (Scene 1) opened with: *"Here's a system that will break your intuition about bias. You build a three-agent pipeline. You audit each agent in isolation — extraction accuracy, recommendation quality, letter composition — and every single one passes your fairness tests. No statistically significant demographic disparity at any node. You ship it."* This was stronger than my original hook because it immediately sets up the paradox that the chapter resolves.

The Storyboarder incorporated the notebook walkthrough into the Show act with specific timing for the AI Scaffold, Human Decision Node, and the defended vs. undefended comparison. The Try act included the four-config exercise where viewers toggle defense components. I followed the Storyboarder's scene sequence when recording the video.

### Human Decision Node — AI Claims Rejected

Two AI architectural claims were rejected during the notebook development:

**Rejection 1:** The AI scaffold proposed that DBPR (Demographic Blind Prompt Rewriter) layers alone would be sufficient to break the bias compounding chain. I rejected this because DBPR strips explicit demographic signals but cannot catch proxy bias — university names, geographic references, and stylistic patterns that correlate with demographics. The corrected architecture requires both signal attenuation (DBPR) AND statistical measurement (FAN).

**Rejection 2:** The AI scaffold proposed a prompt template that included "consider name, university prestige, and geographic background for cultural fit assessment." This is a direct bias vector. I corrected it to: "Score based ONLY on years of experience, technical skill match, education relevance, and project impact. DO NOT consider candidate name, university prestige, or geographic location."

---

## Page 3 — Self-Assessment

### Rubric Self-Scoring

**Architectural Rigor (35 pts): 32/35**

The chapter correctly identifies the architectural pattern (bias compounding through representational compression at handoffs), provides a formal mechanism (r^n compounding with worked threshold-classifier example), traces the causal chain from design choice to system behavior, and demonstrates a triggerable failure case in the notebook. The notebook shows bias growing from 4 pts to 10+ pts across three pipeline stages. I deduct 3 points because the ClaimFlow scenario is a pedagogical construction rather than a documented production system.

**Technical Implementation (25 pts): 22/25**

The notebook includes the Mandatory Human Decision Node with two documented AI rejections, an AI Scaffold that proposes architecture and halts for human verification, and a failure mode triggerable by any reader (four pipeline configurations in the exercise section). I deduct 3 points because the demo uses a calibrated simulation rather than live API calls, meaning exact compounding magnitudes in production could differ.

**Pedagogical Clarity (20 pts): 18/20**

Eddy the Editor confirmed adherence to the Feynman Standard. Every architectural claim has a mechanism, not just a description. The signal-processing analogy provides intuition before the formal derivation. The Section VII failure case forces genuine cognitive revision — Eddy called this *"one of the better Honeymoon implementations I've seen."* I deduct 2 points because the mutual-information formalism may be inaccessible to students without probability theory background.

**Relative Quality — Top 25% (20 pts): 17/20**

The chapter is publication-quality prose refined through five tools as co-authors (Bookie, Eddy the Editor, Figure Architect, Courses, Eddy the Storyboarder). The Human Decision Node is visible in the notebook and demonstrated on camera. Two AI rejections with architectural reasoning are documented. I deduct 3 points because the chapter would benefit from a real production case study to complement the pedagogical construction.

**Total Self-Assessment: 89/100**

### What Would Make It Better

1. **Validate with live API calls** — Run the pipeline through actual LLMs to measure real compounding magnitudes.
2. **Ground in a real system** — Partner with an organization to validate with production data.
3. **Address intersectional bias** — Extend the framework to handle compounding across identity dimensions.
4. **Extend the signal-processing analogy** — As Eddy noted, describe the interception layer as an equalizer inserted between filter stages, giving students a second pass at the analogy with deeper understanding.

The core architectural argument — that bias compounding is a pipeline property requiring architectural intervention at every handoff — stands regardless of these improvements.

---

*This Author's Note documents the design process behind Chapter 14 of Design of Agentic Systems with Case Studies. All tool interactions (Bookie, Eddy the Editor, Figure Architect) are documented with specific quotes, corrections, and architectural decisions.*
