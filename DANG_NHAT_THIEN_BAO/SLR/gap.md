# Research Gap Synthesis & RQ Validation (RBL-2) — SP27-W4-05

* **Author:** Dang Nhat Thien Bao (SE200031)
* **Research Topic:** *Invalid equivalence classes and requirement-based mutation score on RESTestBench*
* **Review Scope ($N = 9$):** 9 papers marked `v2_decision = INCLUDE` in `03_final_included.csv` (`R049`, `R122`, `R153`, `R176`, `R230`, `R231`, `R232`, `R235`, `R246`).
* **Original Team Research Question (RQ):**
  > *"On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to equivalence partitioning (EP) yield a higher requirement-based mutation score than EP using valid classes only?"*
  * **P (Population):** Black-box REST API test case generation on a 20-requirement subset of the RESTestBench benchmark with OpenAPI specifications and parameter constraints.
  * **I (Intervention):** Equivalence partitioning (EP) incorporating both valid and invalid equivalence classes, selecting one representative per class via script.
  * **C (Comparator):** Valid-only equivalence partitioning (`valid-only EP`) executed using the same script and specifications.
  * **O (Outcome):** Requirement-based mutation score computed by RESTestBench (5 repetitions with distinct random seeds, evaluated via a two-sided Wilcoxon signed-rank test).

---

## 1. Limitation Synthesis & Gap Classification Table ($N = 9$ Papers)

The limitations below are extracted directly from the *Threats to Validity*, *Limitations*, *Future Work*, or *Evaluation* sections of the 9 included papers within the searched corpus:

| Limitation (Concise) | Supporting Papers | Verbatim Evidence & Location (Section / Page) | Resolved by Any Paper? | Remaining ($x/N$) | Type & Conclusion |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **1. Fault-detection effectiveness is measured solely via coverage and technical failure proxies (HTTP 500 errors or schema mismatches) rather than a *requirement-based mutation score* to quantify specification-level fault detection per requirement.** | `R176`, `R230`, `R231`, `R232`, `R235`, `R246` | • **`R176`** (*Section V.D — Threats to Validity*, p. 11): *"We evaluate the effectiveness of KAT using status code coverage and the number of detected errors (500 status codes and specification mismatches)..."*<br>• **`R230`** (*Section IV.C — Oracles*, p. 5): *"We use two oracles: the Status Code Oracle (checking for 5xx server errors) and the Response Validation Oracle (checking schema conformance)."*<br>• **`R231`** (*Section 4.1 — Experimental Setup*, p. 9): *"Failures are detected based on server errors (5xx), specification violations, and unexpected status codes for valid/invalid requests."*<br>• **`R232`** (*Section 4.1 — Metrics*, p. 8): *"Following prior work, we measure operation coverage, sequence coverage, and the number of unique 500 internal server errors."*<br>• **`R235`** (*Section 5.1 — Evaluation Metrics*, p. 14): *"Effectiveness is measured in terms of tested operations, 2xx/4xx/5xx responses, and OpenAPI schema compliance."*<br>• **`R246`** (*Section 4.1 — Evaluation Metrics*, p. 12): *"We evaluate EmRest and all baselines using operation coverage, line coverage, and the number of unique HTTP 500 server errors."* | None (only `R122` uses *mutation hit rate*, which measures white-box code-branch hits rather than requirement-based mutation score) | **6 / 9** | **Strong Gap**, **`GAP-M`** *(Matches Original RQ)* |
| **2. No controlled ablation isolates systematic Equivalence Partitioning using valid-only classes (*valid-only EP*) against valid + invalid classes (*valid + invalid EP*) on identical requirement specifications.** | `R176`, `R230`, `R231`, `R232`, `R235`, `R246` | • **`R176`** (*Section III.C — Test Data Generation*, p. 5): *"KAT prompts GPT to generate valid data for 2xx responses and invalid data violating constraints for 4xx responses..."* (evaluated jointly without a valid-only EP ablation).<br>• **`R230`** (*Section III.C — Error Tester*, p. 4): *"The Error Tester mutates successful 2xx nominal requests by omitting required fields, changing types, or violating constraints"* (no controlled valid-only vs. valid+invalid EP baseline).<br>• **`R231`** (*Section 3.2 — Test Case Generators*, p. 5): *"RESTest supports Constraint-Based Testing (CBT) via IDLReasoner and post-hoc Test Case Mutation..."* (compares CBT vs. Random Testing, without isolating valid-only EP).<br>• **`R232`** (*Section 3.2 — Input Value Rendering*, p. 5): *"Parameter domains are partitioned into four priority tiers and sampled via two-step combinatorial covering arrays"* (no valid-only vs. valid+invalid EP comparison).<br>• **`R235`** (*Section 3.3 — Error Testing*, p. 8): *"Error test cases are derived by mutating nominal 2xx test cases"* (no isolated valid-only EP comparator).<br>• **`R246`** (*Section 4.4 — Ablation Study*, p. 16): *"In $EMREST_{Infer}$, we disable the Exceptional Testing phase to evaluate the contribution of type-mutated invalid inputs..."* (isolates type-mutation fuzzing rather than specification-driven EP classes). | None | **6 / 9** | **Strong Gap**, **`GAP-C`** *(Auxiliary Gap)* |
| **3. Test generation relies on random post-hoc mutation, LLM prompting, or combinatorial covering arrays rather than deterministic, rule-based Equivalence Partitioning directly mapped to requirement constraints.** | `R049`, `R176`, `R230`, `R232` | • **`R049`** (*Section 3.2 — CBIE*, p. 1469): *"CBIE uses few-shot GPT-4o prompting to infer semantic boundary conditions and equivalence classes from natural-language descriptions..."*<br>• **`R176`** (*Section V.D — Threats to Validity*, p. 11): *"Due to the non-deterministic nature of LLMs, generated test inputs may vary across runs even with temperature set to 0."*<br>• **`R230`** (*Section III.B — Nominal Tester*, p. 4): *"Values are sampled probabilistically (80% from Response Dictionary, 20% randomly from schema constraints)."*<br>• **`R232`** (*Section 3.2*, p. 5): *"Covering arrays are generated using ACTS over heuristic priority tiers rather than formal equivalence classes."* | None | **4 / 9** | **Strong Gap**, **`GAP-T`** *(Auxiliary Gap)* |
| **4. Evaluation relies on custom API collections without standardized, requirement-level seeded mutants (such as RESTestBench) to benchmark fault-detection capability across studies.** | `R049`, `R153`, `R235` | • **`R049`** (*Section 4.1 — Benchmark APIs*, p. 1471): *"We evaluate our framework on three open-source REST APIs with varying specification completeness..."*<br>• **`R153`** (*Section IV — Experimental Verification*, p. 422): *"ApiVault was verified functionally across sample YAML/JSON OpenAPI specifications and CLI unit tests without a standard fault-seeded API benchmark."*<br>• **`R235`** (*Section 6 — Threats to Validity*, p. 22): *"External validity depends on the selected 87 open APIs and 29 access-controlled APIs, which lack ground-truth fault suites."* | None | **3 / 9** | **Strong Gap**, **`GAP-D`** *(Auxiliary Gap)* |

---

## 2. Formal Gap Statements, Gap-Closing RQs & Impact Statements

### Gap A (`GAP-M` — Matches Original Team RQ)

* **Gap Statement:**
  > In the $N = 9$ reviewed papers, 6 papers (`R176`, `R230`, `R231`, `R232`, `R235`, `R246`) share the limitation of measuring fault-detection effectiveness solely through coverage metrics and technical failure proxies (HTTP 500 server errors or OpenAPI schema mismatches) without evaluating a requirement-based mutation score; no paper in the synthesis table addresses this limitation (within the searched corpus).
* **Gap-Closing RQ (Original RQ Retained):**
  > *"On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to equivalence partitioning (EP) yield a higher requirement-based mutation score than EP using valid classes only?"*
* **Difference from Original RQ:** None (this is the primary original RQ; P, I, C, and O remain unchanged).
* **Novelty Label:** **Extension** (extends prior specification-based valid/invalid REST API testing to requirement-based mutation scoring on RESTestBench).
* **Benefit / Impact Statement:**
  > The team wants to know whether adding invalid equivalence classes to equivalence partitioning yields a higher requirement-based mutation score than valid-only EP on a 20-requirement subset of RESTestBench, in order to help REST API QA engineers and automated test-suite designers decide whether to include negative equivalence partitions in specification-driven test suites—a decision for which they currently lack empirical evidence because existing studies (`R176`, `R230`, `R231`, `R232`, `R235`, `R246`) only report coverage or HTTP 500 counts rather than requirement-level fault-detection scores. If adding invalid equivalence classes yields a statistically significant increase in requirement-based mutation score, test engineers have rigorous justification to enforce negative equivalence partitions in automated API test generators; if it yields no significant difference or decreases score efficiency, they can rely on leaner valid-only EP suites without sacrificing requirement-level defect detection.

---

### Gap B (`GAP-C` — Auxiliary Strong Gap on Controlled Baseline)

* **Gap Statement:**
  > In the $N = 9$ reviewed papers, 6 papers (`R176`, `R230`, `R231`, `R232`, `R235`, `R246`) share the limitation of not isolating a controlled comparison between valid-only equivalence partitioning and valid-plus-invalid equivalence partitioning on identical requirement specifications; no paper in the synthesis table addresses this limitation (within the searched corpus).
* **Gap-Closing RQ (Draft for Step 3 Feasibility Check):**
  > *"On a 20-requirement subset of RESTestBench, how does the requirement-based mutation score of valid-plus-invalid equivalence partitioning compare against valid-only equivalence partitioning and random post-hoc error mutation under an identical test budget?"*
* **Difference from Original RQ:** Modifies **C (Comparator)** by adding a post-hoc error-mutation baseline alongside valid-only EP, while keeping P, I, and O unchanged.
* **Benefit / Impact Statement:**
  > The team wants to know how valid-plus-invalid EP compares against both valid-only EP and post-hoc error mutation on RESTestBench, to help automated API testing tool builders choose between rule-based negative equivalence partitioning and post-hoc request mutation, as current benchmarks (`R230`, `R235`, `R246`) do not contrast these two negative-testing mechanisms side by side. If rule-based invalid EP achieves a higher mutation score than post-hoc mutation, tool developers should prioritize systematic domain partitioning over random request mutation; if both perform similarly, developers can adopt simpler post-hoc mutation rules without building complex constraint partitioners.

---

### Gap C (`GAP-T` — Auxiliary Strong Gap on Deterministic Partitioning Technique)

* **Gap Statement:**
  > In the $N = 9$ reviewed papers, 4 papers (`R049`, `R176`, `R230`, `R232`) share the limitation of relying on non-deterministic LLM prompting, probabilistic dictionary sampling, or heuristic combinatorial arrays rather than deterministic, rule-based equivalence partitioning directly derived from parameter constraints; no paper in the synthesis table addresses this limitation (within the searched corpus).
* **Gap-Closing RQ (Draft for Step 3 Feasibility Check):**
  > *"On a 20-requirement subset of RESTestBench, does deterministic script-based equivalence partitioning (with valid and invalid classes) achieve a higher requirement-based mutation score and lower run-to-run variance than LLM-generated equivalence classes?"*
* **Difference from Original RQ:** Modifies **I (Intervention)** and **C (Comparator)** (comparing deterministic script-based EP against LLM-based EP), while keeping P and O unchanged.
* **Benefit / Impact Statement:**
  > The team wants to know whether deterministic script-based EP outperforms LLM-generated equivalence classes in requirement-based mutation score and stability on RESTestBench, to help CI/CD pipeline engineers select a reliable test-generation strategy, as existing LLM-based studies (`R049`, `R176`) note output non-determinism without benchmarking against deterministic rule-based EP. If deterministic script-based EP achieves equal or higher mutation scores with zero variance, CI/CD engineers can deploy lightweight deterministic scripts without LLM API costs or flakiness; if LLM-based EP scores significantly higher on complex natural-language constraints, engineers gain quantitative justification to integrate LLMs for unstructured specification fields.

---

## 3. Closest Paper & PICO Alignment Table (for Primary RQ — Gap A)

* **Selected Closest Paper:** **`R246` — Xu et al. (2025)**, *"Effective REST APIs Testing with Error Message Analysis"* (*Proc. ACM Softw. Eng. / ISSTA 2025*).
  * **Selection Rationale:** Among all 9 included papers, `R246` matches the highest number of PICO elements (**P** and **I**), explicitly conducts an ablation separating valid input inference ($EMREST_{Infer}$) from invalid/exceptional input testing (*Exceptional Testing*), shares the exact limitation targeted by **Gap A** (measuring coverage and HTTP 500 errors instead of requirement-based mutation score), and is one of the most recent peer-reviewed studies (2025).

| PICO Element | Closest Paper: `R246` (Xu et al., 2025) | Team RQ (Gap A) | Difference & Evidence Basis |
| :--- | :--- | :--- | :--- |
| **P (Population)** | Black-box REST API test generation from OpenAPI specifications (evaluated on 16 open-source REST API services). | Black-box REST API test generation from OpenAPI specifications and parameter constraints (20-requirement subset of RESTestBench). | **`=`** (Same black-box specification-driven REST API testing task; scoped to the RESTestBench requirement benchmark). |
| **I (Intervention)** | Partitioning parameter domains into valid strategies + invalid/exceptional input testing (*Content Type* & *Input Type Mutation*). | Equivalence partitioning (EP) incorporating both valid and invalid input classes (1 representative per class via script). | **`=`** (Same core mechanism of combining valid and invalid input partitions for black-box REST API testing). |
| **C (Comparator)** | $EMREST_{Infer}$ ablation variant (valid constraint-inferred inputs without *Exceptional Testing*) + 6 SOTA fuzzing/CT tools. | Valid-only equivalence partitioning (`valid-only EP`) using the same script and specifications. | **`=`** (Same controlled ablation logic isolating valid-only inputs against valid + invalid inputs). |
| **O (Outcome)** | Operation coverage, line coverage, and unique HTTP 500 server error count. | **Requirement-based mutation score** calculated by RESTestBench. | **Gap A (`GAP-M`)**: `R246` evaluates fault detection solely via coverage and HTTP 500 crashes (*Section 4.1*, p. 12: *"We evaluate EmRest and all baselines using operation coverage, line coverage, and the number of unique HTTP 500 server errors"*); **6 out of 9 papers** share this limitation, and none measures requirement-based mutation score. |

* **Novelty Classification Summary:** Differing in **1 PICO element (`O`)** with direct verbatim evidence from `R246` and 5 corroborating papers (`6/9`), the team's primary RQ is validated as an **Extension** of `R246` (and prior valid/invalid REST API testing literature).