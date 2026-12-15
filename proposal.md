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
* **Decomposed Sub-Research Questions (Addressing the Framework Gatekeeper Effect):**
  * **Sub-RQ1 (Overall Causal Gain & Efficiency):** What is the overall change in requirement-based mutation score ($MS_{req}$) and per-test efficiency ($\eta_{mut}$) when augmenting `valid-only EP` (`C0`) with invalid equivalence classes (`I3`)?
  * **Sub-RQ2 (Stratified Layer Isolation — `Schema-Invalid` vs. `Semantic-Invalid`):** Between OpenAPI schema-level invalid partitions (`I1`: wrong primitive types, missing required fields, malformed formats) and business-rule semantic invalid partitions (`I2`: domain constraint violations in requirements), which layer drives requirement-based mutant killing across FastAPI, NestJS, and .NET?
  * **Sub-RQ3 (Asymmetric Fault-Killing Profile):** Which categories of requirement mutants (e.g., input-validation guards vs. boundary operators vs. output calculations) are exclusively killed by invalid equivalence classes versus valid-only equivalence classes?

| PICOS Element | Operational Definition |
| :--- | :--- |
| **P (Population)** | Black-box REST API test case generation from natural-language requirements, OpenAPI specifications, and parameter constraints on a 20-requirement subset of **RESTestBench**. |
| **I (Intervention)** | Deterministic script-based **Equivalence Partitioning (EP)** incorporating valid and invalid classes, stratified into **Schema-Invalid (`I1`)**, **Semantic-Invalid (`I2`)**, and **Full Valid+Invalid (`I3`)** (one representative per class, no AI/LLM). |
| **C (Comparator)** | Deterministic script-based **Valid-only Equivalence Partitioning (`C0`)** executed using the exact same script, generator rules, and specifications (no AI/LLM). |
| **O (Outcome)** | **Requirement-based mutation score ($MS_{req}$)** computed by RESTestBench, paired with per-test efficiency ($\eta_{mut}$) and mutant-kill attribution. |
| **S (Study Design)** | Controlled paired experiment across 20 requirements, repeated across **5 independent random seeds** and evaluated with a **two-sided Wilcoxon signed-rank test** ($\alpha = 0.05$). |

---

## 2. Literature Synthesis, Supporting Evidence Analysis & Final Gap Selection

From our team-wide Systematic Literature Review (SLR) synthesizing **$N = 22$ unique peer-reviewed studies (`M01`–`M22`)** in `evidence-table-merged.md`, we identified three candidate gap dimensions across the literature. To avoid trivial or textbook-obvious formulations, each candidate gap is paired with a concrete methodological extension grounded in the architecture of modern REST APIs and **RESTestBench**. Below, we evaluate the **strengths (benefits)** and **limitations** of every supporting study strictly drawn from `M01`–`M22` before selecting **Candidate GAP 1 (`GAP-C`)** as our single governing gap.

### 2.1. Evaluation of Candidate Gaps & Supporting Evidence (`M01`–`M22`)

#### Candidate GAP 1 (`GAP-C` — Selected Core Gap): Lack of Controlled Causal Isolation Between `Valid-only EP` and Stratified `Valid + Invalid EP` Under the Framework Gatekeeper Effect
* **Gap Definition:** Across all **$N = 22$ merged studies** (`0/22` exact matches on `C`), no study performs a controlled ablation isolating **valid-only equivalence partitioning (`C0`)** against **valid-plus-invalid equivalence partitioning** using the same deterministic generator script and identical requirement specifications.
* **Creative Research Angle (*Framework Gatekeeper Effect* & *Asymmetric Mutant-Killing Profile*):** In textbook testing, adding an invalid partition (e.g., `age = 16` for `age > 18`) trivially improves fault detection. However, modern REST frameworks (FastAPI/Pydantic, NestJS/Pipes, .NET/ModelState) enforce automatic outer schema validation that rejects malformed requests (`400`/`422`) before execution ever reaches business logic. By stratifying invalid classes into **Schema-Invalid (`I1`)** vs. **Semantic-Invalid (`I2`)**, we test the counter-intuitive hypothesis that schema-invalid tests inflate suite size with near-zero mutant-killing gain, whereas semantic-invalid tests drive nearly all requirement-level fault detection and kill an asymmetric class of guard/boundary mutants missed by `valid-only EP`.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 1 (`GAP-C`) |
| :--- | :--- | :--- | :--- |
| **`M02`** (`Thinh R177`, `Huan R094`) | Martin-Lopez et al. (2020) · *RESTest + IDLReasoner* (ICSOC) | Systematically generates both *nominal* (valid) and *faulty* (constraint-violating) requests via CSP solving (`85.4%–100%` valid rate vs. `40.1%` for Random Testing). | Compares Constraint-Based Testing (`CBT`) against Random Testing (`RT`), rather than isolating `valid-only EP` vs. `valid + invalid EP`; single-run evaluation due to commercial API quotas. |
| **`M03`** (`Bao R230`) | Viglianisi et al. (2020) · *RESTTESTGEN* (ICST) | Cleanly separates *Nominal Tester* (covering `2,560/2,612` ops) and *Error Tester* (uncovering `864` invalid requests erroneously accepted with `2xx`). | *Error Tester* mutates successful `2xx` requests post-hoc using 3 mutation operators rather than systematic EP partitions; no controlled `valid-only EP` baseline. |
| **`M04`** (`Bao R231`, `Thinh R178`) | Martin-Lopez et al. (2021) · *RESTest* (ISSTA) | Demonstrates strong failure discovery across offline (`Stripe`, `Yelp`, `YouTube`) and 24/7 online modes using IDL/CSP and 5 test-case mutators. | Combines CSP solving with post-hoc mutators and benchmarks `CBT` vs. `RT`; lacks per-requirement `valid-only EP` vs. `valid + invalid EP` ablation. |
| **`M05`** (`Bao R235`) | Corradini et al. (2022) · *RESTTESTGEN Extended* (STVR) | Adds authentication support, 10 repeated runs, and statistical testing (Wilcoxon & Cliff's $\delta$) across 116 REST APIs. | Evaluates *Nominal* and *Error* modules standalone via post-hoc mutation of `2xx` requests without a controlled `valid-only EP` comparator. |
| **`M06`** (`Thinh R179`, `Huan R194`) | Martin-Lopez et al. (2022) · *228-Bot RESTest Ecosystem* (FSE) | Large-scale 15-day industrial study comparing valid generators (`CDG, CD, SD`: 76 faults) and invalid generators (`DP, FD`: 81 faults, only 10 overlapping). | Observational multi-bot deployment with unequal call budgets (`DP`/`FD` bots ran $4\times$ less frequently); not a controlled paired EP experiment. |
| **`M08`** (`Bao R176`, `Phuc R176`) | Le et al. (2024) · *KAT* (ICST) | Uses LLM-guided dependency graphs to synthesize both `2xx` valid and `4xx` constraint-violating inputs (`+15.7%` status coverage over `RestTestGen`). | Generates valid and invalid inputs jointly via GPT-3.5 without ablating `valid-only` vs. `valid + invalid` partitions or separating schema vs. semantic violations. |
| **`M11`** (`Huan R020`) | Gregor et al. (2025) · *TrainTicket Benchmark* (SOSE) | Categorizes 1,575 tests into *Happy Path* (`14` faults), *Edge Case* (`29` faults), and *Syntactic* (`0` faults) across 37 microservices, strongly motivating our schema vs. semantic invalid split. | Manually authored test suites lacking formal business specs and an automated `valid-only EP` vs. `valid + invalid EP` script comparison. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Closest ablation design: disables *Exceptional Testing* in $EMREST_{Infer}$, showing unique bugs drop from `523` to `154` across 16 APIs. | Ablates PICT combinatorial inference + type-mutation fuzzing rather than deterministic per-requirement `valid-only EP` vs. stratified `valid + invalid EP`. |
| **`M16`** (`Bao R049`, `Phuc R049`) | Khadke (2026) · *SSG + CBIE + CARTS + DOS* (IJAIML) | Explicitly infers *valid and invalid equivalence classes* via GPT-4o (`CBIE`) and achieves significant endpoint coverage gains ($p < 0.05$) over `RESTler` and `EvoMaster`. | Evaluates the full LLM+RL pipeline against external tools and an LLM-only baseline (`B3`), without isolating `valid-only EP` vs. `valid + invalid EP`. |
| **`M22`** (`Thinh R018`, `Huan R126`) | Ma et al. (2026) · *APIDiffer* (OOPSLA) | Separates requests into `5` syntactic-invalid, `5` syntactic-valid, and `10` semantic-valid tests per round, uncovering `72` real bugs across 11 Ethereum clients. | Benchmarks against `EtherDiffer`/`EvoMaster` and ablates `FSG`/`FPF` modules rather than comparing `valid-only EP` against `valid + invalid EP`. |

---

#### Candidate GAP 2 (`GAP-M` / `GAP-O` — Auxiliary Metric Context): Oracle Blind-Spots and Coverage–Mutation Decoupling in REST API Evaluation
* **Gap Definition:** **19/22 merged studies** evaluate REST API test suites using endpoint/status/code coverage or HTTP `500`/schema mismatches rather than requirement-level fault detection (`0/22` use RESTestBench's requirement-based mutation score).
* **Creative Research Angle (*Oracle Blind-Spot* & *Coverage–Mutation Decoupling*):** Rather than merely adopting RESTestBench's built-in mutation score as a off-the-shelf metric, a deeper investigation along this dimension quantifies the **Oracle Blind-Spot**—comparing a *Status-Only Oracle* (checking only `2xx`/`4xx`/`5xx`, as in `M01`, `M07`, `M14`) against a *Full Semantic Payload Oracle* on identical EP suites. This exposes the exact proportion of **Silent Business-Logic Mutants** (mutants that return `200 OK` with corrupted JSON payloads or wrong database states) and tests **Coverage–Mutation Decoupling**, where suites reach `100%` HTTP status coverage yet leave business-rule mutants unkilled.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 2 (`GAP-M` / `GAP-O`) |
| :--- | :--- | :--- | :--- |
| **`M01`** (`Phuc R054`) | Karlsson et al. (2020) · *QuickREST* (ICST) | Automatically shrinks failing property-based test cases to pinpoint OpenAPI 2.0 status-code and response-schema violations. | Evaluates solely via schema/status conformance and server errors; blind to semantic payload faults that pass structural schema checks. |
| **`M07`** (`Bao R232`) | Wu et al. (2022) · *RestCT* (ICSE) | Achieves `56%` operation coverage and `34%` 2-way sequence coverage vs. `3%`/`0%` for `RESTler` across 11 APIs. | Relies strictly on HTTP `5xx` crashes as fault oracles, missing silent business-logic violations that return `200 OK` without server exceptions. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Outperforms 6 SOTA tools in operation/line coverage (`+10.5%` line coverage) and discovers `523` unique HTTP `500` server errors across 16 APIs. | Measures fault-detection effectiveness strictly through structural coverage and HTTP `500` crash counts rather than semantic requirement-level mutation scores. |
| **`M17`** (`Bao R122`) | Li et al. (2026) · *MioHint* (ICSE-Companion) | Boosts white-box *mutation hit rate* by $67\times$ (`22.17%` vs. `0.35%`) and hard-target branch coverage (`+47.72%`) on 16 Java APIs. | Requires white-box bytecode instrumentation and measures branch-hit precision rather than black-box semantic oracle sensitivity. |
| **`M20`** (`Thinh R001`) | Xu et al. (2026) · *HttpMutator* (TOSEM) | Introduces 23 black-box HTTP-response mutation operators correlating strongly with `Pitest` source-code mutation ($\rho = 0.68, p < 0.001$). | Mutates outgoing HTTP responses (status/headers/JSON payloads) to evaluate test oracles rather than mutating requirement-level service logic. |
| **`M21`** (`Thinh R007`) | França & Benitti (2026) · *Req2Test* (SAC) | Evaluates requirement-derived tests with `PIT` source-code mutation, reaching `81.91%` avg. mutation score (`71.8%` vs. `22.9%` for `EvoSuite`). | Measures white-box Java unit-level mutations on 4 small Spring projects (`95–155 LOC`) rather than black-box requirement-based mutation scores on RESTestBench. |

---

#### Candidate GAP 3 (`GAP-T` / `GAP-V` — Auxiliary Methodological Context): Specification Degradation Stress-Testing & Compile-Once Neuro-Symbolic EP
* **Gap Definition:** **15/22 merged studies** rely on probabilistic LLMs, reinforcement learning, or random sampling, introducing run-to-run variance, API token costs, and sensitivity to terse or ambiguous descriptions.
* **Creative Research Angle (*Specification Degradation Stress-Test* & *Compile-Once Neuro-Symbolic EP*):** Instead of simply asserting that deterministic scripts have zero variance, a novel angle here exploits RESTestBench's dual requirement variants (**Precise** vs. **Vague** natural-language descriptions) to map the **Capability Breakpoint** between deterministic rule-based EP and LLM-based EP (`M16`, `M19`). While deterministic scripts dominate on *Precise* schemas with zero variance, they degrade sharply when constraints become implicit in *Vague* descriptions—motivating a **Compile-Once Neuro-Symbolic EP** architecture where an LLM compiles natural-language requirements into a locked JSON partition rulebook once offline, followed by zero-cost deterministic script execution.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to Candidate GAP 3 (`GAP-T` / `GAP-V`) |
| :--- | :--- | :--- | :--- |
| **`M09`** (`Phuc R144`) | Corradini et al. (2024) · *DeepREST* (arXiv) | Discovers implicit operation ordering via curiosity-driven `PPO` RL and local `wizardlm-13b` dictionaries without manual dependency annotations. | Depends on stochastic RL policy exploration and 10 fuzzing mutators rather than deterministic, reproducible equivalence partition rules. |
| **`M10`** (`Phuc R142`) | Dias et al. (2024) · *Fuzz TheREST* | Uses multi-table Q-learning (per data type) and 8 AFL-inspired mutation operators with zero LLM API cost to expose serialization faults. | Relies on probabilistic Q-learning exploration and random fuzzing mutations rather than systematic, constraint-mapped EP classes. |
| **`M12`** (`Phuc R145`) | Kim et al. (2025) · *LlamaRestTest* (arXiv) | Fine-tunes and quantizes (2/4/8-bit) `Llama3-8B` models (`LlamaREST-IPD`/`EX`) with `ARAT-RL`, reducing commercial LLM inference cost and latency. | Still exhibits SLM/RL stochastic variance across runs and lacks deterministic per-requirement equivalence class guarantees. |
| **`M13`** (`Phuc R120`) | Stennett et al. (2025) · *AutoRestTest* (arXiv) | Integrates `SPDG` semantic dependency graphs with 4-agent `MARL` and `GPT-3.5 Turbo` to improve dependency and value selection. | Combines LLM prompting, multi-agent RL, and a 20% random request mutator, introducing run-to-run variability and external API cost. |
| **`M15`** (`Phuc R157`) | Hegde et al. (2025) · *Symbolic Execution & API Mocking* | Uses `ExpoSE` + `Z3` constraint solving over Design-by-Contract specs to deterministically generate valid, boundary, and invalid tests without LLMs. | Requires formal Design-by-Contract pre/post-conditions and symbolic execution rather than black-box OpenAPI/NL requirement EP. |
| **`M18`** (`Bao R153`) | Rangari & Sartale (2026) · *ApiVault* (IJARSCT) | Pairs an LLM security risk planner with deterministic CLI dynamic scanning (`Schemathesis`) and AI triage across 7 workflow stages. | Validated only qualitatively via ~40 CLI unit tests without quantitative multi-run stability or mutation-score benchmarking. |
| **`M19`** (`Phuc R115`) | Kochanovskis & Slotkienė (2026) · *LMITT* | Uses a `PydanticAI` (`gpt-5.2`) agent pipeline with automated syntax/structure checks and retry loops to emit runnable `pytest` suites. | Evaluates only endpoint reachability on 2 APIs with no baseline comparison and relies on proprietary LLM calls subject to run-to-run variance. |

---

### 2.2. Final Selected Gap: Candidate GAP 1 (`GAP-C`) & Justification

We **lock in Candidate GAP 1 (`GAP-C`: Lack of Controlled Causal Isolation Between `Valid-only EP` and Stratified `Valid + Invalid EP`)** as the **single governing research gap** of this proposal:

1. **Direct Alignment with the Independent Variable (`I` vs. `C`):** Our RQ explicitly tests whether adding invalid equivalence classes (`I`) improves effectiveness over valid-only equivalence classes (`C`). Across all $N = 22$ studies in `evidence-table-merged.md`, **`0/22` studies** isolate this exact causal variable (`GAP-C`), whereas `M14` (*EmRest*) only ablates random type-mutation fuzzing and `M02`/`M03`/`M05` compare post-hoc `2xx` mutators without a `valid-only EP` baseline.
2. **Non-Trivial Architectural Depth (*Framework Gatekeeper Effect*):** By splitting invalid partitions into **Schema-Invalid (`I1`)** vs. **Semantic-Invalid (`I2`)** across three distinct REST frameworks (FastAPI, NestJS, .NET) and pairing them with an **Asymmetric Mutant-Killing Profile**, Candidate GAP 1 transcends textbook equivalence partitioning and explains *why* and *where* invalid test cases kill requirement mutants.
3. **Clean Single-Factor Experimental Control:** Holding the benchmark (`RESTestBench` 20 *precise* requirements), the outcome metric ($MS_{req}$), and the deterministic script (`USD 0`, no AI) strictly constant ensures that any observed difference in $MS_{req}$ is causally attributable to the **type of invalid equivalence classes added**.

---

## 3. Novelty & Closest-Paper Alignment (Centered on Candidate GAP 1 / `GAP-C`)

To establish novelty around **Candidate GAP 1 (`GAP-C`)**, we align our RQ against the closest studies from `evidence-table-merged.md` that separate valid and invalid input generation (`M14` *EmRest*, `M11` *TrainTicket*, and `M22` *APIDiffer*):

| PICO Element | `M14` (*EmRest*, FSE 2025) | `M11` (*TrainTicket*, SOSE 2025) | `M22` (*APIDiffer*, OOPSLA 2026) | Team RQ (`SP27-W4-05` — Candidate GAP 1) |
| :--- | :--- | :--- | :--- | :--- |
| **P (Population)** | Black-box REST APIs from OpenAPI (16 services). | 37 TrainTicket REST microservices (manual suites). | 11 Ethereum clients (RESTful Beacon-API & JSON-RPC). | Black-box REST APIs on a **20-requirement subset of RESTestBench** (FastAPI, NestJS, .NET). |
| **I (Intervention)** | Combinatorial parameter partitioning (`PICT`) + *Exceptional Testing* (type mutation). | Manual *Happy Path*, *Edge Case*, and *Syntactic* test categories. | `5` syntactic-invalid, `5` syntactic-valid, and `10` semantic-valid tests/round. | **Deterministic script-based EP** stratified into `Schema-Invalid` (`I1`), `Semantic-Invalid` (`I2`), and `Full Invalid` (`I3`). |
| **C (Comparator)** | $EMREST_{Infer}$ (disables type-mutation fuzzing) + 6 SOTA tools. | Observational fault count per category (no automated `valid-only EP` baseline). | `EtherDiffer`, `EvoMaster`, and `FSG`/`FPF` module ablations. | **`Valid-only EP` (`C0`)** executed with the exact same deterministic script and specifications. |
| **O (Outcome)** | Operation/line coverage & unique HTTP `500` errors. | Real historical faults detected (`51` faults). | Real consensus/API bugs (`72` bugs) & package coverage. | **Requirement-based mutation score** ($MS_{req}$), per-test efficiency ($\eta_{mut}$), and mutant-kill attribution. |
| **Relation to Candidate GAP 1** | Ablates fuzzing-style type mutation, **not** rule-based EP classes. | Shows *Syntactic* tests find `0` faults vs. *Edge Case* (`29`), motivating our `I1` vs. `I2` split. | Separates syntactic vs. semantic inputs, but has **no** `valid-only EP` ablation. | **Directly closes Candidate GAP 1 (`GAP-C`)** (`0/22` prior studies isolate `valid-only EP` vs. stratified `valid + invalid EP`). |

* **Novelty Classification:** **`New` / `Controlled Extension`** — No study in the 22-paper corpus isolates the causal impact of invalid equivalence classes against `valid-only EP` (`0/22`), nor quantifies the differential efficiency of **Schema-Invalid (`I1`)** versus **Semantic-Invalid (`I2`)** partitions against framework-level input gatekeepers.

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
| **Dependent Variables** | **1. Primary Outcome (`O`):** $MS_{req}$<br>**2. Efficiency Secondary Metric:** $\eta_{mut}$<br>**3. Attribution Profile:** $K_{\text{type}}$ | • $MS_{req}(r_i, c, s) = \frac{KilledMutants(r_i, c, s)}{TotalValidMutants(r_i)} \times 100\%$<br>• $\eta_{mut}(r_i, c, s) = \frac{MS_{req}(r_i, c, s)}{\lvert TestSuite(r_i, c, s) \rvert}$ (mutation score per test case, measuring whether `I1` inflates suite size without killing mutants).<br>• $K_{\text{type}}$: Per-mutant classification into *Validation/Guard Mutants*, *Boundary-Operator Mutants*, and *Calculation/State Mutants*. |
| **Controlled Constants** | Benchmark, Generator Logic, Seeds | • **Benchmark (`P`):** 20 **precise** (schema-aligned) functional requirements from **RESTestBench** (`github.com/casablancahotelsoftware/RESTestBench`, spanning FastAPI, NestJS, and .NET services).<br>• **Generator:** Pure deterministic Python script (`scripts/ep_generator.py`, USD 0 LLM cost, zero prompt variance).<br>• **Random Seeds (`S`):** 5 identical seeds ($s \in \{1..5\}$) controlling intra-class representative sampling so that $C0 \subset I1 \subset I3$ and $C0 \subset I2 \subset I3$ on every seed. |

### 4.3. Execution & Statistical Analysis Protocol
1. **Dual-Reviewed Stratified Partition Rulebook:** Two team members independently derive $EC_{valid}$, $EC_{invalid,\text{schema}}$, and $EC_{invalid,\text{semantic}}$ rules for all 20 requirements and resolve any classification discrepancies prior to test generation.
2. **Pre-Experiment Oracle Sanity Check:** Run all generated test suites (`C0`, `I1`, `I2`, `I3`) on the **unmutated** RESTestBench services to confirm 100% `2xx` responses for `C0` cases and 100% `4xx` rejections for invalid cases (`M02`, `M06`).
3. **Paired Execution ($400$ Runs):** Execute all $20 \text{ requirements} \times 4 \text{ configurations} \times 5 \text{ seeds}$ against RESTestBench's requirement-based mutant harness.
4. **Statistical & Mutant-Attribution Evaluation:**
   * Compute the 5-seed mean $MS_{req}$ and $\eta_{mut}$ per requirement across `C0`, `I1`, `I2`, and `I3`.
   * Run **two-sided paired Wilcoxon signed-rank tests** ($\alpha = 0.05$, with Holm-Bonferroni correction across pairwise comparisons) and compute **Cliff's $\delta$** effect sizes.
   * Map the **Asymmetric Mutant-Killing Profile** across FastAPI, NestJS, and .NET to verify how each framework's outer validation layer filters `I1` vs. `I2`.

---

## 5. Feasibility, Threats to Validity & 4-Week Plan (Aligned to Candidate GAP 1)

### 5.1. Feasibility & Threats to Validity (Informed by `M01`–`M22`)
* **Zero API Quota & Zero Token Cost:** Unlike commercial API studies (`M02`, `M06`, `M20`) restricted to 1 run by daily request limits or paid LLM budgets (`M08`, `M16`, `M22`), RESTestBench runs locally in Docker with USD 0 API cost, making 5-seed paired repetitions across all 4 configurations (`400` runs) fully feasible.
* **Internal Validity — Confounding Suite Size:** Because `I1`, `I2`, and `I3` contain more test cases than `C0`, reporting normalized efficiency ($\eta_{mut} = MS_{req} / \lvert TestSuite \rvert$) alongside raw $MS_{req}$ directly isolates *partition semantic value* from sheer *test count*.
* **Internal Validity — Schema vs. Semantic Boundary Ambiguity (`M11`, `M22`):** Selecting RESTestBench's **precise** requirement variant and enforcing a dual-reviewed partition rulebook prevents subjective overlap between `I1` and `I2`.
* **Statistical Conclusion Validity:** With $N = 20$ paired requirements, the Wilcoxon signed-rank test provides $\ge 80\%$ statistical power for large effect sizes ($d_z \ge 0.8$, requiring $N \approx 15\text{--}16$). A 3–5 requirement pilot in Week 1 will verify runtime stability across all 3 tech stacks.

### 5.2. 4-Week Execution Plan & Deliverables

| Timeline | Key Activities (Focused on Closing Candidate GAP 1 / `GAP-C`) | Concrete Deliverables |
| :--- | :--- | :--- |
| **Week 1** | Deploy RESTestBench Docker services (FastAPI, NestJS, .NET); run a **3–5 requirement pilot**; finalize 20 *precise* requirements and dual-reviewed $EC_{valid}$, $EC_{invalid,\text{schema}}$, and $EC_{invalid,\text{semantic}}$ rules. | `dataset/20_requirements_ep_spec.json` & pilot execution log. |
| **Week 2** | Implement deterministic `scripts/ep_generator.py` generating nested `C0`, `I1`, `I2`, `I3` suites across seeds $1..5$; pass 100% unmutated SUT sanity check (`2xx`/`4xx`). | `scripts/ep_generator.py` & verified test suites. |
| **Week 3** | Execute the controlled paired experiment ($20 \text{ requirements} \times 4 \text{ configurations} \times 5 \text{ seeds} = 400 \text{ runs}$); log per-mutant kill matrices across all 3 frameworks. | `results/summary.csv` & per-mutant kill matrix logs. |
| **Week 4** | Run Wilcoxon signed-rank tests, Cliff's $\delta$, and $\eta_{mut}$ efficiency analysis; build the Asymmetric Mutant-Killing Profile; finalize report and slides. | `results/full_analysis.ipynb`, `paper/main.tex`, `presentation/slides_final.pdf`. |