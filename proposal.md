# Research Proposal — SP27-W4-05

## 1. Project Metadata & Research Question

* **Project Code:** `SP27-W4-05`
* **Working Title:** *Isolating the Causal Impact of Invalid Equivalence Classes in Deterministic REST API Equivalence Partitioning: A Controlled Study on RESTestBench*
* **Team Members (Group 2):**
  * Dang Nhat Thien Bao (`SE200031`) — Team Leader
  * Le Kim Cuong (`SE200933`)
  * Ho Tan Phuc (`SE196705`)
  * Tuong Minh Huan (`SE194409`)
  * Nguyen Truong Thinh (`SE194340`)
* **Primary Research Question (RQ):**
  > *"On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to equivalence partitioning (EP) yield a higher requirement-based mutation score than EP using valid classes only?"*

| PICOS Element | Operational Definition |
| :--- | :--- |
| **P (Population)** | Black-box REST API test case generation from natural-language requirements, OpenAPI specifications, and parameter constraints on a 20-requirement subset of **RESTestBench**. |
| **I (Intervention)** | Deterministic script-based **Equivalence Partitioning (EP)** incorporating **both valid and invalid equivalence classes**, selecting one representative value per class (no AI/LLM). |
| **C (Comparator)** | Deterministic script-based **Valid-only Equivalence Partitioning (`valid-only EP`)** executed using the the exact same script, generator rules, and specifications (no AI/LLM). |
| **O (Outcome)** | **Requirement-based mutation score ($\text{MS}_{\text{req}}$)** computed by RESTestBench. |
| **S (Study Design)** | Controlled paired experiment across 20 requirements, repeated across **5 independent random seeds** and evaluated with a **two-sided Wilcoxon signed-rank test** ($\alpha = 0.05$). |

---

## 2. Literature Synthesis, Supporting Evidence Analysis & Final Gap Selection

From our team-wide Systematic Literature Review (SLR) synthesizing **$N = 22$ unique peer-reviewed studies (`M01`–`M22`)** in `evidence-table-merged.md`, we identified three candidate gap dimensions across the literature. Below, we evaluate the **strengths (benefits)** and **limitations** of every supporting study strictly drawn from `M01`–`M22` under each candidate gap before selecting **one single primary gap** to govern our experimental design.

### 2.1. Evaluation of Candidate Gaps & Supporting Evidence (`M01`–`M22`)

#### Candidate Gap A (`GAP-C` — Selected Core Gap): Lack of Controlled Causal Isolation Between `Valid-only EP` and `Valid + Invalid EP`
* **Gap Definition:** Across all **$N = 22$ merged studies** (`0/22` exact matches on `C`), no study performs a controlled ablation isolating **valid-only equivalence partitioning (`valid-only EP`)** against **valid-plus-invalid equivalence partitioning (`valid + invalid EP`)** using the same deterministic generator script and identical requirement specifications.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to `GAP-C` |
| :--- | :--- | :--- | :--- |
| **`M02`** (`Thinh R177`, `Huan R094`) | Martin-Lopez et al. (2020) · *RESTest + IDLReasoner* (ICSOC) | Systematically generates both *nominal* (valid) and *faulty* (constraint-violating) requests via CSP solving (`85.4%–100%` valid rate vs. `40.1%` for Random Testing). | Compares Constraint-Based Testing (`CBT`) against Random Testing (`RT`), rather than isolating `valid-only EP` vs. `valid + invalid EP`; single-run evaluation due to commercial API quotas. |
| **`M03`** (`Bao R230`) | Viglianisi et al. (2020) · *RESTTESTGEN* (ICST) | Cleanly separates *Nominal Tester* (covering `2,560/2,612` ops) and *Error Tester* (uncovering `864` invalid requests erroneously accepted with `2xx`). | *Error Tester* mutates successful `2xx` requests post-hoc using 3 mutation operators rather than systematic EP partitions; no controlled `valid-only EP` baseline. |
| **`M04`** (`Bao R231`, `Thinh R178`) | Martin-Lopez et al. (2021) · *RESTest* (ISSTA) | Demonstrates strong failure discovery across offline (`Stripe`, `Yelp`, `YouTube`) and 24/7 online modes using IDL/CSP and 5 test-case mutators. | Combines CSP solving with post-hoc mutators and benchmarks `CBT` vs. `RT`; lacks per-requirement `valid-only EP` vs. `valid + invalid EP` ablation. |
| **`M05`** (`Bao R235`) | Corradini et al. (2022) · *RESTTESTGEN Extended* (STVR) | Adds authentication support, 10 repeated runs, and statistical testing (Wilcoxon & Cliff's $\delta$) across 116 REST APIs. | Evaluates *Nominal* and *Error* modules standalone via post-hoc mutation of `2xx` requests without a controlled `valid-only EP` comparator. |
| **`M06`** (`Thinh R179`, `Huan R194`) | Martin-Lopez et al. (2022) · *228-Bot RESTest Ecosystem* (FSE) | Large-scale 15-day industrial study comparing valid generators (`CDG, CD, SD`: 76 faults) and invalid generators (`DP, FD`: 81 faults, only 10 overlapping). | Observational multi-bot deployment with unequal call budgets (`DP`/`FD` bots ran $4\times$ less frequently); not a controlled paired EP experiment. |
| **`M08`** (`Bao R176`, `Phuc R176`) | Le et al. (2024) · *KAT* (ICST) | Uses LLM-guided dependency graphs to synthesize both `2xx` valid and `4xx` constraint-violating inputs (`+15.7%` status coverage over `RestTestGen`). | Generates valid and invalid inputs jointly via GPT-3.5 without ablating `valid-only` vs. `valid + invalid` partitions. |
| **`M11`** (`Huan R020`) | Gregor et al. (2025) · *TrainTicket Benchmark* (SOSE) | Categorizes 1,575 tests into *Happy Path* (`14` faults), *Edge Case* (`29` faults), and *Syntactic* (`0` faults) across 37 microservices, showing high value of invalid/edge inputs. | Manually authored test suites lacking formal business specs and an automated `valid-only EP` vs. `valid + invalid EP` script comparison. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Closest ablation design: disables *Exceptional Testing* in $EMREST_{Infer}$, showing unique bugs drop from `523` to `154` across 16 APIs. | Ablates PICT combinatorial inference + type-mutation fuzzing rather than deterministic per-requirement `valid-only EP` vs. `valid + invalid EP`. |
| **`M16`** (`Bao R049`, `Phuc R049`) | Khadke (2026) · *SSG + CBIE + CARTS + DOS* (IJAIML) | Explicitly infers *valid and invalid equivalence classes* via GPT-4o (`CBIE`) and achieves significant endpoint coverage gains ($p < 0.05$) over `RESTler` and `EvoMaster`. | Evaluates the full LLM+RL pipeline against external tools and an LLM-only baseline (`B3`), without isolating `valid-only EP` vs. `valid + invalid EP`. |
| **`M22`** (`Thinh R018`, `Huan R126`) | Ma et al. (2026) · *APIDiffer* (OOPSLA) | Partitions requests into `5` syntactic-invalid, `5` syntactic-valid, and `10` semantic-valid tests per round, uncovering `72` real bugs across 11 Ethereum clients. | Benchmarks against `EtherDiffer`/`EvoMaster` and ablates `FSG`/`FPF` modules rather than comparing `valid-only EP` against `valid + invalid EP`. |

---

#### Candidate Gap B (`GAP-M` / `GAP-O` — Auxiliary Metric Context): Reliance on Structural Coverage & HTTP 500 Proxies Over Requirement-Based Mutation Score
* **Gap Definition:** **19/22 merged studies** evaluate REST API test suites using endpoint/status/code coverage or HTTP `500`/schema mismatches rather than requirement-level fault detection (`0/22` use RESTestBench's requirement-based mutation score).
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to `GAP-M` / `GAP-O` |
| :--- | :--- | :--- | :--- |
| **`M01`** (`Phuc R054`) | Karlsson et al. (2020) · *QuickREST* (ICST) | Automatically shrinks failing property-based test cases to pinpoint OpenAPI 2.0 status-code and response-schema violations. | Evaluates solely via schema/status conformance and server errors; lacks any mutation-based fault-detection score tied to functional requirements. |
| **`M07`** (`Bao R232`) | Wu et al. (2022) · *RestCT* (ICSE) | Achieves `56%` operation coverage and `34%` 2-way sequence coverage vs. `3%`/`0%` for `RESTler` across 11 APIs. | Relies strictly on HTTP `5xx` crashes as fault oracles, missing silent business-logic violations that do not trigger server exceptions. |
| **`M14`** (`Bao R246`) | Xu et al. (2025) · *EmRest* (FSE) | Outperforms 6 SOTA tools in operation/line coverage (`+10.5%` line coverage) and discovers `523` unique HTTP `500` server errors across 16 APIs. | Measures fault-detection effectiveness strictly through structural coverage and HTTP `500` crash counts rather than requirement-level mutation scores. |
| **`M17`** (`Bao R122`) | Li et al. (2026) · *MioHint* (ICSE-Companion) | Boosts white-box *mutation hit rate* by $67\times$ (`22.17%` vs. `0.35%`) and hard-target branch coverage (`+47.72%`) on 16 Java APIs. | Requires white-box bytecode instrumentation and measures branch-hit precision rather than black-box requirement-based mutation scores. |
| **`M20`** (`Thinh R001`) | Xu et al. (2026) · *HttpMutator* (TOSEM) | Introduces 23 black-box HTTP-response mutation operators correlating strongly with `Pitest` source-code mutation ($\rho = 0.68, p < 0.001$). | Mutates outgoing HTTP responses (status/headers/JSON payloads) rather than functional service logic tied to individual requirements. |
| **`M21`** (`Thinh R007`) | França & Benitti (2026) · *Req2Test* (SAC) | Evaluates requirement-derived tests with `PIT` source-code mutation, reaching `81.91%` avg. mutation score (`71.8%` vs. `22.9%` for `EvoSuite`). | Measures white-box Java unit-level mutations on 4 small Spring projects (`95–155 LOC`) rather than black-box requirement-based mutation scores on RESTestBench. |

---

#### Candidate Gap C (`GAP-T` / `GAP-V` — Auxiliary Methodological Context): Stochasticity & Specification Sensitivity in LLM/Search-Based Generators
* **Gap Definition:** **15/22 merged studies** rely on probabilistic LLMs, reinforcement learning, or random sampling, introducing run-to-run variance, API token costs, and sensitivity to terse or ambiguous descriptions.
* **Strengths & Limitations of Supporting Evidence (from `evidence-table-merged.md`):**

| Merged ID (Member IDs) | Study & Approach | Strengths / Benefits Contributed | Limitations Relative to `GAP-T` / `GAP-V` |
| :--- | :--- | :--- | :--- |
| **`M09`** (`Phuc R144`) | Corradini et al. (2024) · *DeepREST* (arXiv) | Discovers implicit operation ordering via curiosity-driven `PPO` RL and local `wizardlm-13b` dictionaries without manual dependency annotations. | Depends on stochastic RL policy exploration and 10 fuzzing mutators rather than deterministic, reproducible equivalence partition rules. |
| **`M10`** (`Phuc R142`) | Dias et al. (2024) · *Fuzz TheREST* | Uses multi-table Q-learning (per data type) and 8 AFL-inspired mutation operators with zero LLM API cost to expose serialization faults. | Relies on probabilistic Q-learning exploration and random fuzzing mutations rather than systematic, constraint-mapped EP classes. |
| **`M12`** (`Phuc R145`) | Kim et al. (2025) · *LlamaRestTest* (arXiv) | Fine-tunes and quantizes (2/4/8-bit) `Llama3-8B` models (`LlamaREST-IPD`/`EX`) with `ARAT-RL`, reducing commercial LLM inference cost and latency. | Still exhibits SLM/RL stochastic variance across runs and lacks deterministic per-requirement equivalence class guarantees. |
| **`M13`** (`Phuc R120`) | Stennett et al. (2025) · *AutoRestTest* (arXiv) | Integrates `SPDG` semantic dependency graphs with 4-agent `MARL` and `GPT-3.5 Turbo` to improve dependency and value selection. | Combines LLM prompting, multi-agent RL, and a 20% random request mutator, introducing run-to-run variability and external API cost. |
| **`M15`** (`Phuc R157`) | Hegde et al. (2025) · *Symbolic Execution & API Mocking* | Uses `ExpoSE` + `Z3` constraint solving over Design-by-Contract specs to deterministically generate valid, boundary, and invalid tests without LLMs. | Requires formal Design-by-Contract pre/post-conditions and symbolic execution rather than black-box OpenAPI/NL requirement EP. |
| **`M18`** (`Bao R153`) | Rangari & Sartale (2026) · *ApiVault* (IJARSCT) | Pairs an LLM security risk planner with deterministic CLI dynamic scanning (`Schemathesis`) and AI triage across 7 workflow stages. | Validated only qualitatively via ~40 CLI unit tests without quantitative multi-run stability or mutation-score benchmarking. |
| **`M19`** (`Phuc R115`) | Kochanovskis & Slotkienė (2026) · *LMITT* | Uses a `PydanticAI` (`gpt-5.2`) agent pipeline with automated syntax/structure checks and retry loops to emit runnable `pytest` suites. | Evaluates only endpoint reachability on 2 APIs with no baseline comparison and relies on proprietary LLM calls subject to run-to-run variance. |

---

### 2.2. Final Selected Gap (`GAP-C`) & Justification

We **lock in `GAP-C` (Lack of Controlled Causal Isolation Between `Valid-only EP` and `Valid + Invalid EP`)** as the **single governing research gap** of this proposal:

1. **Direct Alignment with the Independent Variable (`I` vs. `C`):** Our RQ explicitly tests whether adding invalid equivalence classes (`I`) improves effectiveness over valid-only equivalence classes (`C`). Across all $N = 22$ studies in `evidence-table-merged.md`, **`0/22` studies** isolate this exact causal variable (`GAP-C`), whereas `M14` (*EmRest*) only ablates random type-mutation fuzzing and `M02`/`M03`/`M05` compare post-hoc `2xx` mutators without a `valid-only EP` baseline.
2. **Clean Experimental Control:** By holding the benchmark (`RESTestBench` 20 requirements), the metric (`requirement-based mutation score`), and the deterministic script (`no AI`) strictly constant, `GAP-C` turns the entire experiment into a single-factor controlled study where any observed difference in $\text{MS}_{\text{req}}$ is directly attributable to **invalid equivalence classes**.
3. **Practical Impact Statement:** REST API QA engineers and test-generator builders currently lack controlled empirical evidence on whether enforcing negative equivalence partitions justifies the added test suite size and maintenance cost—because prior studies either bundle valid and invalid inputs together (`M02`, `M08`, `M16`, `M22`) or test post-hoc random mutations (`M03`, `M05`, `M14`). Resolving `GAP-C` provides an actionable, statistically validated rule for specification-based API test design.

---

## 3. Novelty & Closest-Paper Alignment (Centered on `GAP-C`)

To establish novelty around **`GAP-C`**, we align our RQ against the closest studies from `evidence-table-merged.md` that separate valid and invalid input generation (`M14` *EmRest*, `M03` *RESTTESTGEN*, and `M16` *CBIE/CARTS*):

| PICO Element | `M14` (*EmRest*, FSE 2025) | `M03` (*RESTTESTGEN*, ICST 2020) | `M16` (*Khadke*, IJAIML 2026) | Team RQ (`SP27-W4-05` — `GAP-C`) |
| :--- | :--- | :--- | :--- | :--- |
| **P (Population)** | Black-box REST APIs from OpenAPI (16 services). | Black-box REST APIs from OpenAPI (87 services). | Black-box REST APIs from OpenAPI + NL descriptions (3 services). | Black-box REST APIs on a **20-requirement subset of RESTestBench**. |
| **I (Intervention)** | Combinatorial parameter partitioning (`PICT`) + *Exceptional Testing* (type mutation). | *Nominal Tester* (dictionary/schema) + *Error Tester* (3 post-hoc mutators). | LLM-inferred (`GPT-4o`) valid & invalid equivalence classes + Q-learning. | **Deterministic script-based EP** with valid + invalid classes (1 representative/class, no AI). |
| **C (Comparator)** | $EMREST_{Infer}$ (disables type-mutation fuzzing) + 6 SOTA tools. | Standalone module evaluation (no controlled `valid-only EP` baseline). | `RESTler`, `EvoMaster`, and LLM-only baseline (`B3`). | **`Valid-only EP`** executed with the exact same deterministic script and specifications. |
| **O (Outcome)** | Operation/line coverage & unique HTTP `500` errors. | Operation coverage, `5xx` errors & schema mismatches. | Endpoint/boundary coverage & differential oracle accuracy. | **Requirement-based mutation score** on RESTestBench (5 seeds, Wilcoxon test). |
| **Relation to `GAP-C`** | Ablates fuzzing-style type mutation, **not** rule-based EP classes. | Mutates `2xx` requests post-hoc; **no** `valid-only EP` baseline. | Generates valid/invalid classes via LLM; **no** `valid-only EP` ablation. | **Directly closes `GAP-C`** (`0/22` prior studies isolate `valid-only EP` vs. `valid + invalid EP`). |

* **Novelty Classification:** **`New` / `Controlled Extension`** — While prior work demonstrates that adding invalid inputs increases HTTP `500` crashes or `4xx` status coverage (`M03`, `M08`, `M14`), **no study in the 22-paper corpus isolates the causal effect of invalid equivalence classes against `valid-only EP`** under deterministic specification-based partitioning.

---

## 4. Controlled Experimental Design for `GAP-C`

Every design decision below is structured specifically to isolate **`GAP-C`** without confounding factors from LLM randomness (`M08`, `M16`, `M22`), unequal test budgets (`M06`), or ambiguous specifications (`M11`, `M22`).

### 4.1. Statistical Hypotheses
* **Null Hypothesis ($H_0$):** Adding invalid equivalence classes to deterministic EP yields no difference in requirement-based mutation score compared to `valid-only EP` across the 20 requirements:
  $$H_0: \text{Median}\left(\text{MS}_{\text{Valid+Invalid}} - \text{MS}_{\text{ValidOnly}}\right) = 0$$
* **Alternative Hypothesis ($H_1$):** Adding invalid equivalence classes to deterministic EP yields a statistically significant difference (expected increase) in requirement-based mutation score compared to `valid-only EP`:
  $$H_1: \text{Median}\left(\text{MS}_{\text{Valid+Invalid}} - \text{MS}_{\text{ValidOnly}}\right) \neq 0$$

### 4.2. Controlled Experimental Factors (Isolating `GAP-C`)

| Factor Role | Variable | Specification & Control Mechanism |
| :--- | :--- | :--- |
| **Independent Variable** | **Equivalence Class Scope** (`C` vs. `I`) | Two levels generated from the exact same partition rulebook (`dataset/20_requirements_ep_spec.json`):<br>• **Control (`C` — `Valid-only EP`):** 1 representative per valid equivalence class ($EC_{\text{valid}}$) only.<br>• **Treatment (`I` — `Valid + Invalid EP`):** Identical `Valid-only EP` test cases for seed $s$, augmented with 1 representative per invalid equivalence class ($EC_{\text{invalid}}$) using the **one-invalid-condition-per-test** rule. |
| **Dependent Variables** | **1. Primary Outcome (`O`):** $\text{MS}_{\text{req}}$<br>**2. Efficiency Secondary Metric:** $\eta_{\text{mut}}$ | • $\text{MS}_{\text{req}}(r_i, c, s) = \frac{\text{KilledMutants}(r_i, c, s)}{\text{TotalValidMutants}(r_i)} \times 100\%$<br>• $\eta_{\text{mut}}(r_i, c, s) = \frac{\text{MS}_{\text{req}}(r_i, c, s)}{|\text{TestSuite}(r_i, c, s)|}$ (mutation score per test case, quantifying the cost-benefit trade-off of adding invalid partitions). |
| **Controlled Constants** | Benchmark, Generator Logic, Seeds | • **Benchmark (`P`):** 20 **precise** (schema-aligned) functional requirements from **RESTestBench** (`github.com/casablancahotelsoftware/RESTestBench`, covering FastAPI, NestJS, and .NET services), stratified across `required`, `type/format`, `min/max` boundaries, `enum`, and inter-parameter rules.<br>• **Generator:** Pure deterministic Python script (`scripts/ep_generator.py`, `$0` LLM cost, zero prompt variance).<br>• **Random Seeds (`S`):** 5 identical seeds ($s \in \{1..5\}$) controlling only intra-class representative sampling so that `Valid-only EP` is a strict subset of `Valid + Invalid EP` on every seed. |

### 4.3. Execution & Statistical Analysis Protocol
1. **Dual-Reviewed Partition Rulebook:** Two team members independently derive $EC_{\text{valid}}$ and $EC_{\text{invalid}}$ rules for all 20 requirements and resolve any discrepancies prior to test generation.
2. **Pre-Experiment Oracle Sanity Check:** Run both generated test suites on the **unmutated** RESTestBench services to confirm 100% `2xx` responses for `Valid-only EP` cases and 100% `4xx` validation rejections for added `Invalid` cases (`M02`, `M06`).
3. **Paired Execution ($200$ Runs):** Execute all $20 \text{ requirements} \times 2 \text{ configurations} \times 5 \text{ seeds}$ against RESTestBench's requirement-based mutant harness.
4. **Statistical & Qualitative Evaluation:**
   * Compute the 5-seed mean $\text{MS}_{\text{req}}$ per requirement for `Valid-only EP` and `Valid + Invalid EP`.
   * Run a **two-sided paired Wilcoxon signed-rank test** ($\alpha = 0.05$) and compute **Cliff's $\delta$** effect size.
   * Perform a **mutant-level attribution analysis**: categorize mutants killed exclusively by `Valid + Invalid EP` vs. mutants killed by `Valid-only EP` vs. surviving mutants, directly explaining *which* requirement defects require invalid equivalence classes.

---

## 5. Feasibility, Threats to Validity & 4-Week Plan (Aligned to `GAP-C`)

### 5.1. Feasibility & Threats to Validity (Informed by `M01`–`M22`)
* **Zero API Quota & Zero Token Cost:** Unlike commercial API studies (`M02`, `M06`, `M20`) that were restricted to 1 run by daily request limits (e.g., 100 req/day) or paid LLM budgets (`M08`, `M16`, `M22`), RESTestBench runs locally in Docker with `$0` API cost, making 5-seed paired repetitions fully feasible.
* **Internal Validity — Confounding Suite Size:** Because `Valid + Invalid EP` inherently contains more test cases than `Valid-only EP`, we report both raw $\text{MS}_{\text{req}}$ and normalized efficiency ($\text{MS}_{\text{req}} / |\text{TestSuite}|$) to separate the effect of *invalid partition semantics* from sheer *test count*.
* **Internal Validity — Specification Ambiguity (`M11`, `M22`):** Selecting RESTestBench's **precise** requirement variant and enforcing a dual-reviewed partition rulebook prevents subjective interpretation of invalid input boundaries.
* **Statistical Conclusion Validity:** With $N = 20$ paired requirements, the Wilcoxon signed-rank test provides $\ge 80\%$ statistical power for large effect sizes ($d_z \ge 0.8$, requiring $N \approx 15\text{--}16$). A 3–5 requirement pilot in Week 1 will verify runtime stability and preliminary effect magnitude.

### 5.2. 4-Week Execution Plan & Deliverables

| Timeline | Key Activities (Focused on Closing `GAP-C`) | Concrete Deliverables |
| :--- | :--- | :--- |
| **Week 1** | Deploy RESTestBench Docker services; run a **3–5 requirement pilot** on FastAPI; finalize 20 *precise* requirements and dual-reviewed $EC_{\text{valid}} / EC_{\text{invalid}}$ partition rules. | `dataset/20_requirements_ep_spec.json` & pilot execution log. |
| **Week 2** | Implement deterministic `scripts/ep_generator.py` supporting paired `Valid-only EP` and `Valid + Invalid EP` generation across seeds $1..5$; pass 100% unmutated SUT sanity check (`2xx`/`4xx`). | `scripts/ep_generator.py` & verified test suites. |
| **Week 3** | Execute the controlled paired experiment ($20 \text{ requirements} \times 2 \text{ configurations} \times 5 \text{ seeds} = 200 \text{ runs}$); log per-mutant kill matrices for both configurations. | `results/summary.csv` & per-mutant kill matrix logs. |
| **Week 4** | Run Wilcoxon signed-rank test, Cliff's $\delta$, and efficiency ($\eta_{\text{mut}}$) analysis; classify mutants killed uniquely by invalid equivalence classes; finalize report and slides. | `results/full_analysis.ipynb`, `paper/main.tex`, `presentation/slides_final.pdf`. |