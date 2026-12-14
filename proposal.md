# Research Proposal — SP27-W4-05

## 1. Project Metadata & Research Question

* **Project Code:** `SP27-W4-05`
* **Working Title:** *Evaluating the Causal Impact of Invalid Equivalence Classes on Requirement-Based Mutation Score in Black-Box REST API Testing: A Controlled Study on RESTestBench*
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
| **C (Comparator)** | Deterministic script-based **Valid-only Equivalence Partitioning (`valid-only EP`)** executed using the exact same script, generator rules, and specifications (no AI/LLM). |
| **O (Outcome)** | **Requirement-based mutation score ($\text{MS}_{\text{req}}$)** computed by RESTestBench. |
| **S (Study Design)** | Controlled paired experiment across 20 requirements, repeated across **5 independent random seeds** and evaluated with a **two-sided Wilcoxon signed-rank test** ($\alpha = 0.05$). |

---

## 2. Background & Research Gaps (RBL-2 Literature Synthesis)

From our team-wide Systematic Literature Review (SLR) synthesizing **$N = 22$ unique peer-reviewed studies (`M01`–`M22`)** after cross-member deduplication, plus a 12-month forward-citation sweep (2025–2026) and negative-result verification, we establish **three core research gaps**:

### Gap 1 (`GAP-M` / `GAP-O` — Core Metric Gap)
* **Gap Statement:** Across the $N = 22$ merged studies, **19/22 papers** evaluate black-box REST API testing effectiveness solely via structural coverage proxies (endpoint, status-code, or line coverage) and technical failure signals (HTTP `500` crashes or OpenAPI schema mismatches), without measuring a **requirement-based mutation score** that quantifies specification-level fault detection per requirement.
* **Supporting Evidence:**
  * `R246` (*EmRest*, FSE 2025, Sec. 4.1, p. 12) evaluates all tools using operation coverage, line coverage, and unique HTTP `500` error counts.
  * `R020` (*TrainTicket*, SOSE 2025) and `R126` (*APIDiffer*, OOPSLA 2026) measure real historical/client bugs and code coverage rather than requirement-level mutants.
  * `R001` (*HttpMutator*, TOSEM 2026) mutates HTTP responses rather than requirement logic, while `R007` (*Req2Test*, SAC 2026) measures white-box Java unit-level PIT mutation scores.

### Gap 2 (`GAP-C` — Controlled Comparator Gap)
* **Gap Statement:** Across all **$N = 22$ merged studies** (`0/22` exact matches on `C`), no study conducts a controlled ablation isolating **valid-only equivalence partitioning (`valid-only EP`)** against **valid-plus-invalid equivalence partitioning (`valid + invalid EP`)** on identical requirement specifications and deterministic scripts.
* **Supporting Evidence:**
  * `R230` (ICST 2020) and `R235` (STVR 2022) separate *Nominal* and *Error* testers in RESTTESTGEN, but generate error cases via post-hoc random mutation of `2xx` requests rather than systematic equivalence partitioning.
  * `R094` (ICSOC 2020) and `R194` (ESEC/FSE 2022) compare Constraint-Based Testing against Random Testing or run unequal call budgets across online bots (`DP`/`FD` bots received $4\times$ fewer calls).
  * `R119` (*RESTestBench*, EASE 2026) and *Req2REST-Guard* (EITCE 2026) benchmark LLM-generated test suites on RESTestBench without evaluating deterministic EP or isolating invalid equivalence classes.

### Gap 3 (`GAP-T` / `GAP-V` — Determinism & Specification Sensitivity Gap)
* **Gap Statement:** In **15/22 merged studies**, test generation relies on stochastic LLM prompting, reinforcement learning, or random dictionary sampling, introducing run-to-run variance, API token costs, and sensitivity to terse or ambiguous descriptions.
* **Supporting Evidence:**
  * `R126` (OOPSLA 2026, Sec. 6.2, p. 111:24) notes that LLM stochasticity risks misclassifying true bugs as false positives.
  * `R049` (IJAIML 2026, Sec. 6.1, p. 1476) reports predictable degradation in boundary inference when description fields contain fewer than 5 tokens.
  * `R119` (*RESTestBench*, 2026, Abstract) shows that LLM test effectiveness drops substantially when interacting with mutated code, motivating a deterministic, rule-based EP investigation.

### Why This Gap Remains Open & Impact Statement
* **Why Open:** Public benchmarks pairing natural-language REST API requirements with per-requirement functional mutants did not exist prior to **RESTestBench** (2026), and earlier studies testing live commercial APIs (`R094`, `R194`) faced strict rate quotas (e.g., 100 requests/day) that prevented repeated paired mutation experiments.
* **Impact Statement:** The team wants to know whether adding invalid equivalence classes to deterministic EP yields a higher requirement-based mutation score than valid-only EP on a 20-requirement subset of RESTestBench, helping REST API QA engineers and test-tool developers decide whether to enforce negative equivalence partitions in specification-driven test generators—a decision currently lacking empirical evidence because prior studies (`19/22`) rely on coverage or HTTP `500` counts rather than requirement-level fault detection. If adding invalid equivalence classes yields a statistically significant increase in $\text{MS}_{\text{req}}$, engineers gain rigorous justification to include negative partitions in automated generators; if no significant improvement is observed, teams can deploy leaner valid-only EP suites without sacrificing requirement-level defect detection.

---

## 3. Novelty & Closest-Paper Alignment

| PICO Element | `R246` (*EmRest*, FSE 2025) | `R007` (*Req2Test*, SAC 2026) | `R119` (*RESTestBench*, EASE 2026) | Team RQ (`SP27-W4-05`) |
| :--- | :--- | :--- | :--- | :--- |
| **P (Population)** | Black-box REST APIs from OpenAPI (16 services). | REST APIs from user stories (4 small projects). | Black-box REST APIs from NL requirements + OpenAPI on **RESTestBench** (3 services). | Black-box REST APIs on a **20-requirement subset of RESTestBench**. |
| **I (Intervention)** | Parameter partitioning + *Exceptional Testing* (type mutation). | EP + BVA generated via **GPT-4**. | LLM-based test generation (single-step vs. iterative refinement). | **Deterministic script-based EP** with valid + invalid classes (1 representative/class, no AI). |
| **C (Comparator)** | $EMREST_{Infer}$ ablation + 6 fuzzing tools. | EvoSuite & manual QuixBugs tests. | Alternative LLM prompting/refinement settings. | **`Valid-only EP`** using the exact same script and specifications. |
| **O (Outcome)** | Operation/line coverage & HTTP `500` errors. | Source-code mutation score (PIT). | **Requirement-based mutation score** on RESTestBench. | **Requirement-based mutation score** on RESTestBench (5 seeds, Wilcoxon test). |
| **PICO Overlap** | `2/4` (`P I`) | `2/4` (`P I`) | `2/4` (`P O`) | **Novelty: `New` / `Extension`** (no single study matches $\ge 3/4$ elements under strict RQ criteria). |

---

## 4. Hypotheses & Experimental Methodology

### 4.1. Statistical Hypotheses
* **Null Hypothesis ($H_0$):** Adding invalid equivalence classes to EP does not change the requirement-based mutation score compared to valid-only EP across the 20 requirements ($\text{Median}(\text{MS}_{\text{Valid+Invalid}} - \text{MS}_{\text{ValidOnly}}) = 0$).
* **Alternative Hypothesis ($H_1$):** Adding invalid equivalence classes to EP yields a statistically significant difference (expected increase) in requirement-based mutation score compared to valid-only EP ($\text{Median}(\text{MS}_{\text{Valid+Invalid}} - \text{MS}_{\text{ValidOnly}}) \neq 0$).

### 4.2. Benchmark & Requirement Selection (`P`)
* **Benchmark:** Open-source **RESTestBench** (`github.com/casablancahotelsoftware/RESTestBench`), spanning three REST API tech stacks (**FastAPI/Python**, **NestJS/TypeScript**, and **.NET/C#**).
* **Requirement Subset ($N = 20$):** We will select **20 functional requirements** from the **precise** (schema-aligned) requirement variant to prevent specification-ambiguity bias (`R020`, `R119`, `R126`). Selection will stratify across constraint types:
  1. Missing/required field constraints (`required`);
  2. Data type and format constraints (`integer`, `number`, `boolean`, `date/email/UUID regex`);
  3. Numeric and string boundary constraints (`minimum`, `maximum`, `minLength`, `maxLength`);
  4. Enumerated domain constraints (`enum`);
  5. Inter-parameter and business-rule constraints specified in requirement descriptions.

### 4.3. Deterministic Script-Based EP Design (`I` vs. `C`)
To eliminate LLM non-determinism and token costs (`$0` API cost), we will implement a standalone Python test generator (`scripts/ep_generator.py`) driven by formal partition rules extracted from the OpenAPI specification and requirement constraints:
1. **Partition Rulebook:** Two team members will independently derive and cross-verify the equivalence partition specification (`dataset/20_requirements_ep_spec.json`) for all 20 requirements before running any experiment.
2. **Comparator (`C` — `Valid-only EP`):** For each requirement, partition every input parameter into valid equivalence classes ($EC_{\text{valid}}$) and sample **1 representative value** per valid class (using controlled random seed $s \in \{1..5\}$ for within-class representative selection) while keeping all other parameters valid.
3. **Intervention (`I` — `Valid + Invalid EP`):** Retain the exact `Valid-only EP` test cases for seed $s$ and augment them with **1 representative test case per invalid equivalence class ($EC_{\text{invalid}}$)** (e.g., null/missing required field, wrong primitive type, below-minimum / above-maximum value, invalid enum/format, or violated inter-parameter rule), following the **one-invalid-condition-per-test** principle to avoid fault masking.
4. **Pre-Experiment Sanity Check:** Execute all generated test suites against the **unmutated** RESTestBench services to verify that 100% of valid-class requests receive expected `2xx` responses and 100% of invalid-class requests trigger expected `4xx` validation rejections (`R094`, `R194`).

### 4.4. Metrics & Statistical Analysis Protocol (`O` & `S`)
* **Primary Metric — Requirement-Based Mutation Score ($\text{MS}_{\text{req}}$):** For each requirement $r_i \in \{1..20\}$, configuration $c \in \{\text{ValidOnly}, \text{Valid+Invalid}\}$, and seed $s \in \{1..5\}$:
  $$\text{MS}_{\text{req}}(r_i, c, s) = \frac{\text{KilledMutants}(r_i, c, s)}{\text{TotalValidMutants}(r_i)} \times 100\%$$
* **Secondary Efficiency Metric:** Mutant-killing efficiency normalized by test suite size ($\text{MS}_{\text{req}} / |\text{TestSuite}|$) to quantify the trade-off between additional invalid test cases and mutation score gain.
* **Statistical Testing:** Aggregate the mean $\text{MS}_{\text{req}}$ across the **5 random seeds** for each of the 20 requirements, then apply a **two-sided paired Wilcoxon signed-rank test** ($\alpha = 0.05$) along with **Cliff's $\delta$** (non-parametric effect size) and 95% bootstrap confidence intervals.

---

## 5. Feasibility, Risks & 4-Week Execution Plan

### 5.1. Feasibility & Risk Mitigation
* **Infrastructure & Cost Feasibility:** All 3 RESTestBench services run locally via Docker with zero external API quotas (`R094`, `R194`) and `$0` LLM cost (`R126`).
* **Statistical Power Note:** With $N = 20$ paired requirements, a two-sided Wilcoxon test achieves $\ge 80\%$ power for large effect sizes ($d_z \ge 0.8$, requiring $N \approx 15\text{--}16$). If pilot runs indicate a smaller effect size ($d_z \approx 0.5$), we will either expand the subset to 30 requirements or explicitly frame the findings as exploratory.
* **Docker Multi-Stack Risk (`R020`, `R126`):** We will execute a 3–5 requirement pilot on the FastAPI service first to validate local RAM consumption and mutation execution speed before scaling to NestJS and .NET.

### 5.2. Work Plan & Deliverables

| Timeline | Key Activities | Concrete Deliverables |
| :--- | :--- | :--- |
| **Week 1** | Deploy RESTestBench Docker containers; execute a **3–5 requirement pilot** on FastAPI; select 20 *precise* requirements and complete dual-reviewed $EC_{\text{valid}} / EC_{\text{invalid}}$ partition rules. | `dataset/20_requirements_ep_spec.json` & pilot execution log. |
| **Week 2** | Implement `scripts/ep_generator.py` for `Valid-only EP` and `Valid + Invalid EP`; run sanity checks on unmutated SUTs to verify `2xx`/`4xx` Oracle alignment. | `scripts/ep_generator.py` & verified test suites. |
| **Week 3** | Execute full experiment ($20 \text{ requirements} \times 2 \text{ configurations} \times 5 \text{ seeds} = 200 \text{ runs}$); record per-mutant kill/survive logs. | `results/summary.csv` & raw mutation execution logs. |
| **Week 4** | Perform Wilcoxon signed-rank test and Cliff's $\delta$ analysis; inspect surviving/stubborn mutants qualitatively; finalize paper and presentation slides. | `results/full_analysis.ipynb`, `paper/main.tex`, `presentation/slides_final.pdf`. |