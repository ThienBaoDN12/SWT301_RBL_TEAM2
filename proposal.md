# Research Proposal — SP27-W4-05

## 1. Project Metadata & Research Question

* **Project Code:** `SP27-W4-05`
* **Working Title:** *Beyond Textbook Equivalence Partitioning: Isolating Schema-Invalid vs. Semantic-Invalid Classes on Requirement-Based Mutation Score in REST APIs*
* **Team Members (Group 2):**
  * Dang Nhat Thien Bao (`SE200031`) — Team Leader
  * Le Kim Cuong (`SE200933`)
  * Ho Tan Phuc (`SE196705`)
  * Tuong Minh Huan (`SE194409`)
  * Nguyen Truong Thinh (`SE194340`)
* **Primary Research Question (RQ):**
  > *"On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to equivalence partitioning (EP) yield a higher requirement-based mutation score than EP using valid classes only?"*
* **Decomposed Sub-Research Questions (Addressing the Framework Gatekeeper Effect & Constraint Attribution):**
  * **Sub-RQ1 (Overall Causal Gain & Efficiency):** What is the overall change in requirement-based mutation score ($MS_{req}$), per-test efficiency ($\eta_{mut}$), and end-to-end execution runtime ($T_{exec}$) when augmenting `valid-only EP` (`C0`) with invalid equivalence classes (`I3`)?
  * **Sub-RQ2 (Stratified Layer Isolation — `Schema-Invalid` vs. `Semantic-Invalid`):** Between OpenAPI schema-level invalid partitions (`I1`: wrong primitive types, missing required fields, malformed formats) and business-rule semantic invalid partitions (`I2`: domain constraint violations in requirements), which layer drives requirement-based mutant killing across FastAPI, NestJS, and .NET?
  * **Sub-RQ3 (Asymmetric Fault-Killing Profile):** Which categories of requirement mutants (e.g., input-validation guards vs. boundary operators vs. output calculations) are exclusively killed by invalid equivalence classes versus valid-only equivalence classes?
  * **Sub-RQ4 (Constraint-Type Attribution & SOTA Reference Comparison):** Across the five requirement constraint categories (`required`, `type/format`, `min/max boundaries`, `enum`, and `cross-parameter` rules), which invalid partitions provide the highest mutant-killing return, and how does our deterministic EP baseline compare in $MS_{req}$, suite size, and runtime against published LLM results on RESTestBench (e.g., *RESTestBench* EASE 2026 and *Req2REST-Guard* EITCE 2026)?

| PICOS Element | Operational Definition |
| :--- | :--- |
| **P (Population)** | Black-box REST API test case generation from natural-language requirements, OpenAPI specifications, and parameter constraints on a 20-requirement subset of **RESTestBench**. |
| **I (Intervention)** | Deterministic script-based **Equivalence Partitioning (EP)** incorporating valid and invalid classes, stratified into **Schema-Invalid (`I1`)**, **Semantic-Invalid (`I2`)**, and **Full Valid+Invalid (`I3`)** (one representative per class, no AI/LLM). |
| **C (Comparator)** | Deterministic script-based **Valid-only Equivalence Partitioning (`C0`)** executed using the exact same script, generator rules, and specifications (no AI/LLM). |
| **O (Outcome)** | **Requirement-based mutation score ($MS_{req}$)** computed by RESTestBench, paired with per-test efficiency ($\eta_{mut}$), runtime ($T_{exec}$), and mutant-kill attribution. |
| **S (Study Design)** | Controlled paired experiment across 20 requirements, repeated across **5 independent random seeds** and evaluated with a **two-sided Wilcoxon signed-rank test** ($\alpha = 0.05$). |

---

## 2. Literature Synthesis, Supporting Evidence Analysis & Final Gap Selection

From our team-wide Systematic Literature Review (SLR) synthesizing **$N = 22$ unique peer-reviewed studies (`M01`–`M22`)** in `evidence-table-merged.md`, alongside recent 2026 LLM benchmarking developments (*RESTestBench* EASE 2026, *Req2REST-Guard* EITCE 2026, *AutoRestTest* SBFT 2026, and *RESTOR* ISSTA 2026), we identified three candidate gap dimensions. Importantly, because modern LLM generators can now run cheaply (`~0.02 USD`/service in *AutoRestTest* SBFT 2026) and achieve strong mutation scores on RESTestBench (`61.0%` in *Req2REST-Guard*), we **do not claim cost superiority over LLMs**. Instead, each candidate gap is framed around a rigorous methodological question that remains unanswered even in the 2026 LLM literature. Below, we evaluate the **strengths (benefits)** and **limitations** of every supporting study drawn from `M01`–`M22` before selecting **Candidate GAP 1 (`GAP-C`)** as our single governing gap.

### 2.1. Evaluation of Candidate Gaps & Supporting Evidence (`M01`–`M22`)

#### Candidate GAP 1 (`GAP-C` — Selected Core Gap): Lack of Controlled Causal Isolation Between `Valid-only EP` and Stratified `Valid + Invalid EP` Under the Framework Gatekeeper Effect
* **Gap Definition:** Across all **$N = 22$ merged studies** (`0/22` exact matches on `C`), no study performs a controlled ablation isolating **valid-only equivalence partitioning (`C0`)** against **valid-plus-invalid equivalence partitioning** using the same deterministic generator script and identical requirement specifications.
* **Creative Research Angle (*Framework Gatekeeper Effect* & *Deterministic Causal Reference Baseline*):** In textbook testing, adding an invalid partition (e.g., `age = 16` for `age > 18`) trivially improves fault detection. However, modern REST frameworks (FastAPI/Pydantic, NestJS/Pipes, .NET/ModelState) enforce automatic outer schema validation that rejects malformed requests (`400`/`422`) before execution ever reaches business logic. Meanwhile, end-to-end 2026 LLM tools (*RESTestBench*, *Req2REST-Guard*) generate tests directly from prompts without isolating whether fault detection stems from valid inputs, schema violations, or semantic boundary violations. By stratifying deterministic EP into **Schema-Invalid (`I1`)** vs. **Semantic-Invalid (`I2`)**, we isolate the exact causal gain of each invalid partition layer across five constraint types and establish a **reproducible, zero-variance reference baseline** against which LLM approaches on RESTestBench can be benchmarked.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 1 (`GAP-C`) |
| :--- | :--- | :--- | :--- |
| **`M02`** (`Thinh R177`, `Huan R094`) | Martin-Lopez et al. (2020) · *RESTest + IDLReasoner* (ICSOC) | Systematically generates both *nominal* (valid) and *faulty* (constraint-violating) requests via CSP solving (averaging `85.4%` valid rate, reaching `100%` with complete constraints; `2XXD` and `4XX` oracles caught `2,063` failures across `8/9` services). | Compares Constraint-Based Testing (`CBT`) against Random Testing (`RT`), rather than isolating `valid-only EP` vs. `valid + invalid EP`; single-run evaluation due to commercial API quotas. |
| **`M03`** (`Bao R230`) | Viglianisi et al. (2020) · *RESTTESTGEN* (ICST) | Cleanly separates *Nominal Tester* (covering `2,560/2,612` ops) and *Error Tester* (uncovering `864` invalid requests erroneously accepted with `2xx`). | *Error Tester* mutates successful `2xx` requests post-hoc using 3 mutation operators rather than systematic EP partitions; no controlled `valid-only EP` baseline. |
| **`M04`** (`Bao R231`, `Thinh R178`) | Martin-Lopez et al. (2021) · *RESTest* (ISSTA) | Demonstrates strong failure discovery across offline (`Stripe`, `Yelp`, `YouTube`) and 24/7 online modes using IDL/CSP and 5 test-case mutators. | Combines CSP solving with post-hoc mutators and benchmarks `CBT` vs. `RT`; lacks per-requirement `valid-only EP` vs. `valid + invalid EP` ablation. |
| **`M05`** (`Bao R235`) | Corradini et al. (2022) · *RESTTESTGEN Extended* (STVR) | Adds authentication support, 10 repeated runs, and statistical testing (Wilcoxon & Cliff's $\delta$) across 116 REST APIs. | Evaluates *Nominal* and *Error* modules standalone via post-hoc mutation of `2xx` requests without a controlled `valid-only EP` comparator. |
| **`M06`** (`Thinh R179`, `Huan R194`) | Martin-Lopez et al. (2022) · *228-Bot RESTest Ecosystem* (FSE) | Large-scale 15-day industrial study comparing valid generators (`CDG, CD, SD`: 76 faults) and invalid generators (`DP, FD`: 81 faults, only 10 overlapping; 254 total bugs, 65 confirmed/fixed, 147 faults across 11 APIs). | Observational multi-bot deployment with unequal call budgets (`DP`/`FD` bots ran $4\times$ less frequently); not a controlled paired EP experiment. |
| **`M08`** (`Bao R176`, `Phuc R176`) | Le et al. (2024) · *KAT* (ICST) | Uses LLM-guided dependency graphs to synthesize both `2xx` valid and `4xx` constraint-violating inputs (`+15.7%` status coverage over `RestTestGen`). | Generates valid and invalid inputs jointly via GPT-3.5 without ablating `valid-only` vs. `valid + invalid` partitions or separating schema vs. semantic violations. |
| **`M11`** (`Huan R020`) | Gregor et al. (2025) · *TrainTicket Benchmark* (SOSE) | Categorizes 1,575 tests into *Happy Path* (`14` faults), *Edge Case* (`29` faults), and *Syntactic* (`0` faults) across 37 microservices, strongly motivating our schema vs. semantic invalid split. | Manually authored test suites lacking formal business specs and an automated `valid-only EP` vs. `valid + invalid EP` script comparison. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Closest ablation design: disables *Exceptional Testing* in $EMREST_{Infer}$, showing unique bugs drop from `523` to `154` across 16 APIs. | Ablates PICT combinatorial inference + type-mutation fuzzing rather than deterministic per-requirement `valid-only EP` vs. stratified `valid + invalid EP`. |
| **`M16`** (`Bao R049`, `Phuc R049`) | Khadke (2026) · *SSG + CBIE + CARTS + DOS* (IJAIML) | Explicitly infers *valid and invalid equivalence classes* via GPT-4o (`CBIE`) and achieves significant endpoint coverage gains ($p < 0.05$) over `RESTler` and `EvoMaster`. | Evaluates the full LLM+RL pipeline against external tools and an LLM-only baseline (`B3`), without isolating `valid-only EP` vs. `valid + invalid EP`. |
| **`M22`** (`Thinh R018`, `Huan R126`) | Ma et al. (2026) · *APIDiffer* (OOPSLA) | Separates requests into `5` syntactic-invalid, `5` syntactic-valid, and `10` semantic-valid tests per round, uncovering `72` real bugs across 11 Ethereum clients (`FPF` cut FDR by `34.82%` on Lighthouse and `37.38%` on Geth). | Benchmarks against `EtherDiffer`/`EvoMaster` and ablates `FSG`/`FPF` modules rather than comparing `valid-only EP` against `valid + invalid EP`. |

---

#### Candidate GAP 2 (`GAP-M` / `GAP-O` — Auxiliary Metric Context): Oracle Blind-Spots and Coverage–Mutation Decoupling in REST API Evaluation
* **Gap Definition:** **19/22 merged studies** evaluate REST API test suites using endpoint/status/code coverage or HTTP `500`/schema mismatches rather than requirement-level fault detection (`0/22` use RESTestBench's requirement-based mutation score).
* **Creative Research Angle (*Oracle Blind-Spot* & *Coverage–Mutation Decoupling*):** Echoing late-2026 oracle research (*RESTOR* ISSTA 2026; *ARMeta* 2026), a deeper investigation along this dimension quantifies the **Oracle Blind-Spot**—comparing a *Status-Only Oracle* (checking only `2xx`/`4xx`/`5xx`, as in `M01`, `M07`, `M14`) against a *Full Semantic Payload Oracle* on identical EP suites. This exposes the exact proportion of **Silent Business-Logic Mutants** (mutants that return `200 OK` with corrupted JSON payloads or wrong database states) and tests **Coverage–Mutation Decoupling**, where suites reach `100%` HTTP status coverage yet leave business-rule mutants unkilled.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 2 (`GAP-M` / `GAP-O`) |
| :--- | :--- | :--- | :--- |
| **`M01`** (`Phuc R054`) | Karlsson et al. (2020) · *QuickREST* (ICST) | Automatically shrinks failing property-based test cases to pinpoint OpenAPI 2.0 status-code and response-schema violations. | Evaluates solely via schema/status conformance and server errors; blind to semantic payload faults that pass structural schema checks. |
| **`M07`** (`Bao R232`) | Wu et al. (2022) · *RestCT* (ICSE) | Achieves `56%` operation coverage and `34%` 2-way sequence coverage vs. `3%`/`0%` for `RESTler` across 11 APIs. | Relies strictly on HTTP `5xx` crashes as fault oracles, missing silent business-logic violations that return `200 OK` without server exceptions. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Outperforms 6 SOTA tools in operation/line coverage (`+10.5%` line coverage) and discovers `523` unique HTTP `500` server errors across 16 APIs. | Measures fault-detection effectiveness strictly through structural coverage and HTTP `500` crash counts rather than semantic requirement-level mutation scores. |
| **`M17`** (`Bao R122`) | Li et al. (2026) · *MioHint* (ICSE-Companion) | Boosts white-box *mutation hit rate* by $67\times$ (`22.17%` vs. `0.35%`) and hard-target branch coverage (`+47.72%`) on 16 Java APIs. | Requires white-box bytecode instrumentation and measures branch-hit precision rather than black-box semantic oracle sensitivity. |
| **`M20`** (`Thinh R001`) | Xu et al. (2026) · *HttpMutator* (TOSEM) | Introduces 23 black-box HTTP-response mutation operators correlating strongly with `Pitest` source-code mutation ($\rho = 0.68, p < 0.001$). | Mutates outgoing HTTP responses (status/headers/JSON payloads) to evaluate test oracles rather than mutating requirement-level service logic. |
| **`M21`** (`Thinh R007`) | França & Benitti (2026) · *Req2Test* (SAC) | Uses GPT-4 to generate EP + BVA tests from user stories without source code, achieving `81.91%` avg. `PIT` mutation score in Phase I and `71.8%` vs. `22.9%` (`EvoSuite`) in Phase II. | Relies on LLM-generated EP against `EvoSuite` and evaluates white-box Java unit-level `PIT` mutation on 4 small Spring projects (`95–155 LOC`) rather than black-box RESTestBench mutants. |

---

#### Candidate GAP 3 (`GAP-T` / `GAP-V` — Auxiliary Methodological Context): Specification Degradation Stress-Testing & EP-Guided LLM Prompting
* **Gap Definition:** **15/22 merged studies** rely on probabilistic LLMs, reinforcement learning, or random sampling, introducing run-to-run variance and sensitivity to terse or ambiguous descriptions.
* **Creative Research Angle (*Specification Degradation Stress-Test* & *EP-Guided LLM Synergy*):** Because recent 2026 multi-agent LLM tools (*AutoRestTest* SBFT 2026) already achieve low per-run API costs (`~0.02 USD`), simply arguing that scripts are "cheaper than LLMs" is outdated. Instead, a novel angle here investigates **Specification Degradation** across RESTestBench's **Precise** vs. **Vague** requirement variants—mapping where deterministic rules break down on implicit natural-language constraints—and motivates **EP-Guided LLM Prompting**, where formal valid/invalid equivalence partitions derived from parameter constraints are injected into LLM prompts to guide test generation.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 3 (`GAP-T` / `GAP-V`) |
| :--- | :--- | :--- | :--- |
| **`M09`** (`Phuc R144`) | Corradini et al. (2024) · *DeepREST* (arXiv) | Discovers implicit operation ordering via curiosity-driven `PPO` RL and local `wizardlm-13b` dictionaries without manual dependency annotations. | Depends on stochastic RL policy exploration and 10 fuzzing mutators rather than deterministic, reproducible equivalence partition rules. |
| **`M10`** (`Phuc R142`) | Dias et al. (2024) · *Fuzz TheREST* | Uses multi-table Q-learning (per data type) and 8 AFL-inspired mutation operators with zero LLM API cost to expose serialization faults. | Relies on probabilistic Q-learning exploration and random fuzzing mutations rather than systematic, constraint-mapped EP classes. |
| **`M12`** (`Phuc R145`) | Kim et al. (2025) · *LlamaRestTest* (arXiv) | Fine-tunes and quantizes (2/4/8-bit) `Llama3-8B` models (`LlamaREST-IPD`/`EX`) with `ARAT-RL`, reducing commercial LLM inference cost and latency. | Still exhibits SLM/RL stochastic variance across runs and lacks deterministic per-requirement equivalence class guarantees. |
| **`M13`** (`Phuc R120`) | Stennett et al. (2025) · *AutoRestTest* (arXiv) | Integrates `SPDG` semantic dependency graphs with 4-agent `MARL` and `GPT-3.5 Turbo` to improve dependency and value selection. | Combines LLM prompting, multi-agent RL, and a 20% random request mutator, introducing run-to-run variability without explicit EP partition guidance. |
| **`M15`** (`Phuc R157`) | Hegde et al. (2025) · *Symbolic Execution & API Mocking* | Uses `ExpoSE` + `Z3` constraint solving over Design-by-Contract specs to deterministically generate valid, boundary, and invalid tests without LLMs. | Requires formal Design-by-Contract pre/post-conditions and symbolic execution rather than black-box OpenAPI/NL requirement EP. |
| **`M18`** (`Bao R153`) | Rangari & Sartale (2026) · *ApiVault* (IJARSCT) | Pairs an LLM security risk planner with deterministic CLI dynamic scanning (`Schemathesis`) and AI triage across 7 workflow stages. | Validated only qualitatively via ~40 CLI unit tests without quantitative multi-run stability or mutation-score benchmarking. |
| **`M19`** (`Phuc R115`) | Kochanovskis & Slotkienė (2026) · *LMITT* | Uses a `PydanticAI` (`gpt-5.2`) agent pipeline with automated syntax/structure checks and retry loops to emit runnable `pytest` suites. | Evaluates only endpoint reachability on 2 APIs with no baseline comparison and relies on proprietary LLM calls subject to run-to-run variance. |

---

### 2.2. Final Selected Gap: Candidate GAP 1 (`GAP-C`) & Justification

We **lock in Candidate GAP 1 (`GAP-C`: Lack of Controlled Causal Isolation Between `Valid-only EP` and Stratified `Valid + Invalid EP`)** as the **single governing research gap** of this proposal:

1. **Direct Alignment with the Independent Variable (`I` vs. `C`):** Our RQ explicitly tests whether adding invalid equivalence classes (`I`) improves effectiveness over valid-only equivalence classes (`C`). Across all $N = 22$ studies in `evidence-table-merged.md`, **`0/22` studies** isolate this exact causal variable (`GAP-C`), whereas `M14` (*EmRest*) only ablates random type-mutation fuzzing and `M02`/`M03`/`M05` compare post-hoc `2xx` mutators without a `valid-only EP` baseline.
2. **Non-Trivial Architectural Depth (*Framework Gatekeeper Effect*):** Even as 2026 LLM tools (*RESTestBench* EASE 2026, *Req2REST-Guard* EITCE 2026) demonstrate strong end-to-end mutation scores (`61.0%`), they bundle all generation mechanisms inside black-box prompts. Splitting deterministic EP into **Schema-Invalid (`I1`)** vs. **Semantic-Invalid (`I2`)** across FastAPI, NestJS, and .NET—and breaking down gains across **5 constraint types**—reveals *which* negative partitions actually penetrate framework gatekeepers to kill requirement mutants.
3. **Reproducible Reference Benchmark for 2026 LLM Tools:** By holding the benchmark (`RESTestBench` 20 *precise* requirements), outcome metric ($MS_{req}$), and deterministic script constant—while recording test count and runtime ($T_{exec}$)—our study establishes an exact, zero-variance baseline against which published LLM suites on RESTestBench can be directly compared.

---

## 3. Novelty & Closest-Paper Alignment (Centered on Candidate GAP 1 / `GAP-C`)

To establish novelty around **Candidate GAP 1 (`GAP-C`)**, we align our RQ against both the closest studies from `evidence-table-merged.md` (`M14` *EmRest*, `M11` *TrainTicket*, `M21` *Req2Test*) and the 2026 RESTestBench LLM literature (*RESTestBench* EASE 2026; *Req2REST-Guard* EITCE 2026):

| PICO Element | `M14` (*EmRest*, FSE 2025) | `M21` (*Req2Test*, SAC 2026) | *RESTestBench* & *Req2REST-Guard* (2026) | Team RQ (`SP27-W4-05` — Candidate GAP 1) |
| :--- | :--- | :--- | :--- | :--- |
| **P (Population)** | Black-box REST APIs from OpenAPI (16 services). | REST APIs from user stories (4 small Spring projects). | Black-box REST APIs from NL requirements + OpenAPI on **RESTestBench**. | Black-box REST APIs on a **20-requirement subset of RESTestBench** (FastAPI, NestJS, .NET). |
| **I (Intervention)** | Combinatorial partitioning (`PICT`) + *Exceptional Testing* (type mutation). | `GPT-4` generating EP + BVA tests without source code. | End-to-end LLM prompting / iterative refinement from NL requirements. | **Deterministic script-based EP** stratified into `Schema-Invalid` (`I1`), `Semantic-Invalid` (`I2`), and `Full Invalid` (`I3`). |
| **C (Comparator)** | $EMREST_{Infer}$ (disables type-mutation fuzzing) + 6 SOTA tools. | `EvoSuite` & hand-written QuixBugs tests. | Alternative LLM prompting / refinement configurations. | **`Valid-only EP` (`C0`)** executed with the exact same deterministic script and specifications. |
| **O (Outcome)** | Operation/line coverage & unique HTTP `500` errors. | White-box Java `PIT` unit mutation score (`81.91%` / `71.8%`). | **Requirement-based mutation score** on RESTestBench (`61.0%` in *Req2REST-Guard*). | **Requirement-based mutation score** ($MS_{req}$), per-test efficiency ($\eta_{mut}$), runtime ($T_{exec}$), & constraint-type attribution. |
| **Relation to Candidate GAP 1** | Ablates fuzzing-style type mutation, **not** rule-based EP classes. | Uses LLM-generated EP against `EvoSuite`, **no** `valid-only EP` ablation. | Evaluates end-to-end LLMs on RESTestBench, **no** EP invalid-class isolation. | **Directly closes Candidate GAP 1 (`GAP-C`)** (`0/22` prior studies isolate `valid-only EP` vs. stratified `valid + invalid EP`). |

* **Novelty Classification:** **`New` / `Controlled Extension`** — No study in the 22-paper corpus or the 2026 RESTestBench LLM papers isolates the causal impact of invalid equivalence classes against `valid-only EP` (`0/22`), nor quantifies the differential efficiency of **Schema-Invalid (`I1`)** versus **Semantic-Invalid (`I2`)** partitions across constraint categories and REST frameworks.

---

## 4. Controlled Experimental Design for Candidate GAP 1 (`GAP-C`)

Every design decision below is structured specifically to isolate **Candidate GAP 1 (`GAP-C`)** without confounding factors from LLM randomness (`M08`, `M16`, `M22`), unequal test budgets (`M06`), or ambiguous specifications (`M11`, `M22`).

### 4.1. Statistical Hypotheses

* **Primary Null Hypothesis ($H_{0,\text{main}}$):** Adding invalid equivalence classes (`I3`) to deterministic EP yields no difference in requirement-based mutation score compared to `valid-only EP` (`C0`) across the 20 requirements:

$$H_{0,\text{main}}: \text{Median}(MS_{I3} - MS_{C0}) = 0$$

* **Primary Alternative Hypothesis ($H_{1,\text{main}}$):** Adding invalid equivalence classes (`I3`) yields a statistically significant difference (expected increase) in requirement-based mutation score compared to `valid-only EP` (`C0`):

$$H_{1,\text{main}}: \text{Median}(MS_{I3} - MS_{C0}) \neq 0$$

* **Stratified Gatekeeper Hypothesis ($H_{1,\text{strat}}$):** Semantic-invalid partitions (`I2`) yield a significantly higher incremental mutation score over `valid-only EP` (`C0`) than schema-invalid partitions (`I1`):

$$H_{1,\text{strat}}: \text{Median}(MS_{I2} - MS_{C0}) > \text{Median}(MS_{I1} - MS_{C0})$$

### 4.2. Controlled Experimental Factors (Isolating Candidate GAP 1)

| Factor Role | Variable | Specification & Control Mechanism |
| :--- | :--- | :--- |
| **Independent Variable** | **Stratified Equivalence Class Scope** (`C0`, `I1`, `I2`, `I3`) | Four nested levels generated from the exact same partition rulebook (`dataset/20_requirements_ep_spec.json`):<br>• **`C0` (`Valid-only EP` — Baseline):** 1 representative per valid equivalence class ($EC_{valid}$) only.<br>• **`I1` (`Valid + Schema-Invalid EP`):** `C0` augmented with 1 representative per OpenAPI syntactic/schema invalid class ($EC_{invalid,\text{schema}}$: wrong data type, missing `required` field, invalid format/regex).<br>• **`I2` (`Valid + Semantic-Invalid EP`):** `C0` augmented with 1 representative per business-rule invalid class ($EC_{invalid,\text{semantic}}$: out-of-range domain values, invalid `enum` states, violated inter-parameter business rules) using the **one-invalid-condition-per-test** rule.<br>• **`I3` (`Valid + Full Invalid EP`):** Union of `C0` + `I1` + `I2`. |
| **Dependent Variables** | **1. Primary Outcome (`O`):** $MS_{req}$<br>**2. Efficiency Metric:** $\eta_{mut}$<br>**3. Operational Cost:** $T_{exec}, \lvert TestSuite \rvert$<br>**4. Attribution Profile:** $K_{\text{type}}$ | • $MS_{req}(r_i, c, s) = \frac{KilledMutants(r_i, c, s)}{TotalValidMutants(r_i)} \times 100\%$<br>• $\eta_{mut}(r_i, c, s) = \frac{MS_{req}(r_i, c, s)}{\lvert TestSuite(r_i, c, s) \rvert}$ (mutation score per test case, measuring whether `I1` inflates suite size without killing mutants).<br>• $T_{exec}$ & $\lvert TestSuite \rvert$: Wall-clock generation + execution time and test count for direct comparison against published RESTestBench LLM figures.<br>• $K_{\text{type}}$: Per-mutant and per-constraint-type attribution (*Validation/Guard*, *Boundary-Operator*, and *Calculation/State* mutants across the 5 constraint categories). |
| **Controlled Constants** | Benchmark, Generator Logic, Seeds | • **Benchmark (`P`):** 20 **precise** (schema-aligned) functional requirements from **RESTestBench** (`github.com/casablancahotelsoftware/RESTestBench`, spanning FastAPI, NestJS, and .NET services), balanced across the **5 constraint types** (`required`, `type/format`, `min/max` boundaries, `enum`, and `cross-parameter` rules).<br>• **Generator:** Pure deterministic Python script (`scripts/ep_generator.py`, zero prompt variance).<br>• **Random Seeds (`S`):** 5 identical seeds ($s \in \{1..5\}$) controlling intra-class representative sampling so that $C0 \subset I1 \subset I3$ and $C0 \subset I2 \subset I3$ on every seed. |

### 4.3. Execution & Statistical Analysis Protocol
1. **Dual-Reviewed Stratified Partition Rulebook:** Two team members independently derive $EC_{valid}$, $EC_{invalid,\text{schema}}$, and $EC_{invalid,\text{semantic}}$ rules for all 20 requirements (tagged by constraint type) and resolve any classification discrepancies prior to test generation.
2. **Pre-Experiment Oracle Sanity Check:** Run all generated test suites (`C0`, `I1`, `I2`, `I3`) on the **unmutated** RESTestBench services to confirm 100% `2xx` responses for `C0` cases and 100% `4xx` rejections for invalid cases (`M02`, `M06`).
3. **Paired Execution ($400$ Runs):** Execute all $20 \text{ requirements} \times 4 \text{ configurations} \times 5 \text{ seeds}$ against RESTestBench's requirement-based mutant harness, logging per-mutant kill matrices, test counts, and execution runtime ($T_{exec}$).
4. **Statistical, Constraint-Type & Reference Evaluation:**
   * Compute the 5-seed mean $MS_{req}$ and $\eta_{mut}$ per requirement across `C0`, `I1`, `I2`, and `I3`.
   * Run **two-sided paired Wilcoxon signed-rank tests** ($\alpha = 0.05$, with Holm-Bonferroni correction across pairwise comparisons) and compute **Cliff's $\delta$** effect sizes.
   * Stratify $\Delta MS_{req}$ across the **5 constraint types** (`required`, `type/format`, `min/max`, `enum`, `cross-parameter`) and **3 frameworks** (FastAPI, NestJS, .NET) to pinpoint where framework gatekeepers block `I1` vs. where `I2` kills mutants.
   * Place our deterministic $MS_{req}$, suite size, and runtime alongside published LLM benchmark metrics from *RESTestBench* (EASE 2026) and *Req2REST-Guard* (EITCE 2026, `61.0%` MS) to contextualize deterministic EP as a reference baseline.

---

## 5. Feasibility, Scope Governance & 4-Week Plan (Aligned to Candidate GAP 1)

### 5.1. Feasibility & Threats to Validity (Informed by `M01`–`M22`)
* **Local Execution & Reproducibility:** RESTestBench runs locally via Docker with zero external API rate limits (`M02`, `M06`, `M20`), making 5-seed paired repetitions across all 4 configurations (`400` runs) fast and fully reproducible.
* **Internal Validity — Confounding Suite Size:** Because `I1`, `I2`, and `I3` contain more test cases than `C0`, reporting normalized efficiency ($\eta_{mut} = MS_{req} / \lvert TestSuite \rvert$) alongside raw $MS_{req}$ directly isolates *partition semantic value* from sheer *test count*.
* **Internal Validity — Schema vs. Semantic Boundary Ambiguity (`M11`, `M22`):** Selecting RESTestBench's **precise** requirement variant and enforcing a dual-reviewed partition rulebook prevents subjective overlap between `I1` and `I2`.
* **Statistical Conclusion Validity:** With $N = 20$ paired requirements, the Wilcoxon signed-rank test provides $\ge 80\%$ statistical power for large effect sizes ($d_z \ge 0.8$, requiring $N \approx 15\text{--}16$). A 3–5 requirement pilot in Week 1 will verify runtime stability across all 3 tech stacks.

### 5.2. Scope Governance & Optional LLM-Guidance Extension
* **Preserving Approved PICO Scope:** We retain our current `P`, `I`, `C`, and `O` definitions so that our completed $N = 22$ SLR evidence synthesis (`evidence-table-merged.md`) remains 100% valid without changing the core experimental baseline.
* **Optional Week-4 Extension (*EP-Guided LLM Prompting*):** If time permits after completing the core `400`-run deterministic experiment—and subject to instructor approval—our structured JSON partition rulebook (`dataset/20_requirements_ep_spec.json`) can be fed directly into an LLM prompt as an auxiliary exploratory run (`LLM + Valid/Invalid EP Guidance` vs. vanilla `RESTestBench` LLM prompting), bridging deterministic EP with 2026 LLM test generation.

### 5.3. 4-Week Execution Plan & Deliverables

| Timeline | Key Activities (Focused on Closing Candidate GAP 1 / `GAP-C`) | Concrete Deliverables |
| :--- | :--- | :--- |
| **Week 1** | Deploy RESTestBench Docker services (FastAPI, NestJS, .NET); run a **3–5 requirement pilot**; finalize 20 *precise* requirements balanced across 5 constraint types and dual-reviewed $EC_{valid}$, $EC_{invalid,\text{schema}}$, and $EC_{invalid,\text{semantic}}$ rules. | `dataset/20_requirements_ep_spec.json` & pilot execution log. |
| **Week 2** | Implement deterministic `scripts/ep_generator.py` generating nested `C0`, `I1`, `I2`, `I3` suites across seeds $1..5$; pass 100% unmutated SUT sanity check (`2xx`/`4xx`). | `scripts/ep_generator.py` & verified test suites. |
| **Week 3** | Execute the controlled paired experiment ($20 \text{ requirements} \times 4 \text{ configurations} \times 5 \text{ seeds} = 400 \text{ runs}$); log per-mutant kill matrices, test counts, and runtime ($T_{exec}$). | `results/summary.csv` & per-mutant kill matrix logs. |
| **Week 4** | Run Wilcoxon signed-rank tests, Cliff's $\delta$, $\eta_{mut}$ efficiency, and 5-constraint-type attribution; compare against published *RESTestBench* / *Req2REST-Guard* baselines (plus optional EP-guided LLM exploratory run); finalize paper and slides. | `results/full_analysis.ipynb`, `paper/main.tex`, `presentation/slides_final.pdf`. |