# Evidence Table — Hồ Tấn Phúc (SE196705)

**RQ (SP27-W4-05):** On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to EP increase the requirements-based mutation score compared with valid-only EP?

| PICO | Value in the RQ | 
| ----- | ----- | 
| **P** | Black-box test generation for REST APIs from requirements + OpenAPI specification | 
| **I** | EP with both valid and invalid classes, one representative per class, script-generated | 
| **C** | EP with valid classes only, same script and specification, no AI | 
| **O** | Requirements-based mutation score on RESTestBench | 

**Conventions:** `N/A` = the paper does not report this information or no verified public URL was retrieved beyond the attached PDF; `No comparison` = the paper has no comparator. The `Near RQ` column strictly records exact matches to the core RQ components (`P`, `I`, `C`, `O`).

## 1. Papers and Links

This extraction covers the **9 papers** provided in the attached PDF set (`R049_2`, `R054_2`, `R115_2`, `R120_2`, `R142_2`, `R144_2`, `R145_2`, `R157_2`, `R176_2`). Verified DOIs/URLs are listed where confirmed; papers without a verified public URL on search results are marked with their attached PDF reference (`N/A` public link).

| Paper | Title / Focus | Link | 
| ----- | ----- | ----- | 
| `R049_2` | Khadke (2026) — Hybrid LLM & RL Framework for REST API Testing | https://doi.org/10.51483/IJAIML.6.9s.2026.1466-1477 | 
| `R054_2` | Karlsson et al. (2019) — QuickREST: Property-based Test Generation of OpenAPI-Described RESTful APIs | https://arxiv.org/html/1912.09686v1 | 
| `R115_2` | Kochanovskis & Slotkienė (2026) — From Requirements to Executable Tests: LLM-Based System Test Generation for REST APIs | https://www.researchgate.net/scientific-contributions/Asta-Slotkiene-2349477801 | 
| `R120_2` | Stennett et al. (2025) — AutoRestTest: Automated REST API Testing Using LLMs and MARL | https://arxiv.org/abs/2501.08600 | 
| `R142_2` | Dias et al. (2024) — Fuzz TheREST (`R142_2.pdf`) | N/A (attached `R142_2.pdf`) | 
| `R144_2` | Corradini et al. (2024) — DeepREST: Automated Test Case Generation for REST APIs Exploiting Deep Reinforcement Learning | https://arxiv.org/html/2408.08594v1 | 
| `R145_2` | Kim et al. (2025) — LlamaRestTest: Effective REST API Testing with Small Language Models | https://arxiv.org/abs/2501.08598 | 
| `R157_2` | Hegde et al. (2025) — Symbolic Execution & API Mocking for Contract-Specified APIs (`R157_2.pdf`) | N/A (attached `R157_2.pdf`) | 
| `R176_2` | Le et al. (2024) — KAT: Dependency-aware Automated API Testing with Large Language Models | https://doi.org/10.1109/ICST60714.2024.00017 | 

## 2. Evidence table

| Paper | Tool/LLM | Dataset | Metric | Comparator | Results | Code | Limitations | Near RQ | Reliability | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `R049_2` | Hybrid LLM (`gpt-4o-2024-11-20`, $T=0$) + Q-learning (`CARTS`) + `SSG` + `CBIE` + `DOS` | 3 open-source REST APIs across 3 spec-completeness levels | Endpoint coverage, boundary coverage, oracle accuracy/FPR, CI overhead | `B0` (schema/random), `B1` (`RESTler`), `B2` (`EvoMaster`), `B3` (LLM-only ablation) | Higher avg. endpoint coverage than `B0–B3` ($p < 0.05$ over `B3`); higher AUC within first 30% budget | Not stated in PDF | Plot-level reporting; no valid-only EP baseline or RESTestBench MS | `P I` | High | 
| `R054_2` | `QuickREST` (`Clojure.spec` + `TestCheck`); no LLM | Real-world OpenAPI 2.0 REST APIs | Failing/shrunk test cases, HTTP status & schema violations | Spec-compliant vs. non-spec / free generation & shrinking | Automated shrinking of failing inputs; exposed status-code, schema, and server errors | Not stated in PDF | OpenAPI 2.0 focus; no valid-only EP baseline or RESTestBench MS | `P I` | High | 
| `R115_2` | LLM agent (`openai:gpt-5.2` via `PydanticAI`) + syntax/structure check & retry | 2 real-world REST APIs with OpenAPI + natural-language requirements | `pytest` pass/fail outcomes, endpoint reachability coverage | No comparison | Generated runnable `pytest` test suites with full endpoint reachability coverage and retry validation | Not stated in PDF | No external baseline or EP ablation; no RESTestBench MS | `P` | Medium | 
| `R120_2` | `AutoRestTest`: `SPDG` + `MARL` (4 agents) + `GPT-3.5 Turbo` + 20% request mutator | Real-world REST APIs (including `Ohsome` and standard benchmarks) | Operation/code coverage, HTTP 500 error counts | Baseline black-box REST API testing / ablation settings | Improved coverage and HTTP 500 detection via dynamic `SPDG`, `MARL`, LLM values, and mutation | Not stated in PDF | No controlled valid-only vs. invalid EP ablation or RESTestBench MS | `P` | High | 
| `R142_2` | `Fuzz TheREST`: multi-table Q-learning + 8 mutation operators + scenarios; no LLM | REST APIs with HTTP status & `JaCoCo` coverage monitoring | `JaCoCo` code coverage, HTTP `2XX/3XX/4XX/5XX` counts, server exceptions | Fuzzing configurations / baselines | Triggered `5XX` and `4XX` responses and uncovered framework/serialization faults | Not stated in PDF | Fuzzing mutations rather than systematic EP; no RESTestBench MS | `P I` | High | 
| `R144_2` | `DeepREST`: curiosity-driven `PPO` + multi-armed bandit + local LLM (`wizardlm-13b`) + 10 mutators | Real-world RESTful APIs with OAS specifications | Code coverage, `2XX` operation coverage, unique `5XX` errors, AUC | Baseline REST API testing tools / PPO & strategy variants | Higher coverage, unique `5XX` bugs, and AUC; uncovered implicit call ordering | Not stated in PDF | No valid-only EP ablation; evaluated on coverage/`5XX`/AUC rather than RESTestBench MS | `P I` | High | 
| `R145_2` | `LlamaRestTest`: `QLoRA`-tuned & quantized (2/4/8-bit) `Llama3-8B` (`LlamaREST-IPD`, `LlamaREST-EX`) + `ARAT-RL` | Real-world REST APIs (including `Ohsome` and `Spotify`) | Code coverage, operation coverage, unique HTTP 500 errors | `ARAT-RL`, baseline tools, and quantization variants | Strong coverage and unique 500 errors with lower cost/latency than large commercial LLM prompts | Not stated in PDF | No valid-only EP ablation; no requirement-based MS on RESTestBench | `P I` | High | 
| `R157_2` | Symbolic execution (`ExpoSE`, `Z3`) + API mocking on Design-by-Contract specs; no LLM | Contract-specified APIs and stateful interaction sequences | Contract condition/assertion satisfaction, constraint-solved test cases | Contract/symbolic & mocked execution workflows | Generated valid, boundary, and invalid contract tests via `Z3` with mocked state transitions | Not stated in PDF | Contract/symbolic execution rather than EP; no RESTestBench MS | `P` | Medium | 
| `R176_2` | `KAT`: `GPT` (`gpt-3.5-turbo-1106`, $T=0$) + `ODG` + valid (`2xx`) & invalid (`4xx`) data/Python checks + Groovy | 12 real-world REST services (avg. 17.3 ops, 115.8 params) incl. 6 `GitLab` services | Documented `2xx`/`4xx` status coverage, TC efficiency, `500` errors, undocumented codes, mismatches | `RestTestGen` (`RTG v23.09`) | Status coverage `74.9%` vs. `59.2%` (`+15.7%`); `245` undocumented codes vs. `221`; mismatches `94` vs. `119` | Not stated in PDF | LLM prompting rather than controlled EP ablation; no RESTestBench MS | `P I` | High | 

## 3. Per-paper details

### `R049_2` — Khadke (2026), Hybrid LLM and Reinforcement Learning Framework for REST API Testing

* **Venue / DOI:** *IJAIML*, `10.51483/IJAIML.6.9s.2026.1466-1477` ([link](https://doi.org/10.51483/IJAIML.6.9s.2026.1466-1477))

* **Tool/LLM:** Custom 4-stage `pytest` plugin (`SSG` with Jaccard similarity, `CBIE` with `gpt-4o-2024-11-20` at $T=0$, `CARTS` Q-learning scheduler with $\alpha=0.05, \gamma=0.90, \epsilon=0.10$, and `DOS` differential oracle).

* **Dataset:** 3 open-source REST APIs representing three specification completeness profiles (benchmark API with ground-truth faults; medium-complexity API with 4–6 step dependency chains; description-rich API).

* **Metric:** Endpoint coverage, parameter boundary coverage, oracle accuracy, oracle false-positive rate (FPR), and CI overhead.

* **Comparator:** `B0` (pure schema-driven + random round-robin + 5xx oracle), `B1` (`RESTler`), `B2` (`EvoMaster`), and `B3` (LLM-only ablation without `SSG`, `CARTS`, and `DOS`).

* **Results:**

  * Outperformed `B0–B3` on average endpoint coverage, with statistically significant gains over `B3` ($p < 0.05$, Wilcoxon signed-rank test), strongest on 4–6 step dependency chains.

  * `CARTS` achieved higher coverage AUC than `B0` and `B3` across all 3 APIs, especially within the first 30% of the execution budget.

  * `CBIE` accuracy drops when descriptions contain fewer than 5 tokens.

* **Code:** Not stated in the attached PDF (`R049_2.pdf`).

* **Limitations (Threats):** Results are largely presented via plots/statistical summaries rather than raw per-API tables; does not isolate a valid-only EP baseline (`C`) or report requirement-based mutation score on RESTestBench (`O`).

### `R054_2` — Karlsson et al. (2019), QuickREST: Property-based Test Generation of OpenAPI-Described RESTful APIs

* **Venue / DOI:** arXiv (`1912.09686v1`), [link](https://arxiv.org/html/1912.09686v1)

* **Tool/LLM:** `QuickREST` built on `Clojure.spec` and `TestCheck` (spec generators, custom/free generators, shrinking, and response tracking for stateful calls). No LLM.

* **Dataset:** Real-world REST APIs described with OpenAPI 2.0 specifications.

* **Metric:** Failing/shrunk test cases, HTTP status-code conformance, response-schema violations, and server errors.

* **Comparator:** Spec-compliant generation vs. non-spec / free generation and shrinking configurations within `QuickREST`.

* **Results:**

  * Generated and shrank failing test cases automatically from OpenAPI 2.0 definitions and stateful response histories.

  * Detected status-code mismatches, schema violations, and server-side errors.

* **Code:** Not stated in the attached PDF (`R054_2.pdf`).

* **Limitations (Threats):** Depends on OpenAPI 2.0 specifications rather than natural-language requirements; lacks a valid-only EP comparison (`C`) and RESTestBench requirement-based mutation score (`O`).

### `R115_2` — Kochanovskis & Slotkienė (2026), From Requirements to Executable Tests: LLM-Based System Test Generation for REST APIs

* **Venue / DOI:** May 2026; [ResearchGate profile link](https://www.researchgate.net/scientific-contributions/Asta-Slotkiene-2349477801) (attached PDF `R115_2.pdf`)

* **Tool/LLM:** LLM agent pipeline (`openai:gpt-5.2` via `PydanticAI`) with automated syntax/structure validation and retry loops generating `pytest` tests.

* **Dataset:** 2 real-world REST APIs with OpenAPI specifications and natural-language functional requirements.

* **Metric:** `pytest` test execution pass/fail rates and endpoint reachability coverage.

* **Comparator:** No comparison.

* **Results:**

  * Generated runnable `pytest` suites from OpenAPI specifications and natural-language requirements with automated validation and retries, achieving full endpoint reachability coverage on evaluated APIs.

* **Code:** Not stated in the attached PDF (`R115_2.pdf`).

* **Limitations (Threats):** No external baseline or controlled valid-only vs. invalid EP ablation (`C`); evaluated via `pytest` pass/fail and endpoint reachability rather than requirement-based mutation score on RESTestBench (`O`).

### `R120_2` — Stennett et al. (2025), AutoRestTest: A Tool for Automated REST API Testing Using LLMs and MARL

* **Venue / DOI:** arXiv (`2501.08600`), [link](https://arxiv.org/abs/2501.08600)

* **Tool/LLM:** `AutoRestTest` combining `SPDG` (word-embedding similarity + dynamic response-weight updates), `MARL` (value-decomposition Q-learning across *Operation, Dependency, Parameter, Value* agents), `GPT-3.5 Turbo`, and a 20% request mutator.

* **Dataset:** Real-world RESTful API services (including constraint-heavy APIs such as `Ohsome` and standard benchmarks).

* **Metric:** Operation coverage, code coverage, and HTTP 500 server error counts.

* **Comparator:** Baseline black-box REST API testing approaches and internal ablation settings.

* **Results:**

  * Improved operation/dependency selection, coverage, and HTTP 500 error discovery through dynamic `SPDG` adaptation, `MARL`, LLM value generation, and request mutation.

* **Code:** Not stated in the attached PDF (`R120_2.pdf`).

* **Limitations (Threats):** Does not isolate systematic valid-only vs. invalid EP classes (`I`/`C`) or measure requirement-based mutation score on RESTestBench (`O`).

### `R142_2` — Dias et al. (2024), Fuzz TheREST

* **Venue / DOI:** Attached PDF (`R142_2.pdf`); public URL `N/A`.

* **Tool/LLM:** `Fuzz TheREST` using multi-table Q-learning (separate Q-tables per data type), 8 mutation operators (AFL/libFuzzer-inspired), scenario files, and response identifier/substring reuse. No LLM.

* **Dataset:** REST APIs evaluated with HTTP status monitoring and `JaCoCo` coverage instrumentation.

* **Metric:** `JaCoCo` code coverage, HTTP `2XX/3XX/4XX/5XX` response counts, and server exceptions.

* **Comparator:** Fuzzing configurations / baselines across HTTP status classes and code coverage.

* **Results:**

  * Triggered `5XX` and `4XX` responses alongside `2XX/3XX` responses and exposed server/serialization faults (e.g., Jackson/Spring errors).

* **Code:** Not stated in the attached PDF (`R142_2.pdf`).

* **Limitations (Threats):** Relies on fuzzing mutations rather than systematic valid+invalid EP (`I`/`C`); does not report requirement-based mutation score on RESTestBench (`O`).

### `R144_2` — Corradini et al. (2024), DeepREST: Automated Test Case Generation for REST APIs Exploiting Deep Reinforcement Learning

* **Venue / DOI:** arXiv (`2408.08594v1`), [link](https://arxiv.org/html/2408.08594v1)

* **Tool/LLM:** `DeepREST` using curiosity-driven `PPO` (`2XX` operation-count observation state), multi-armed bandit value selection with pre-generated dictionaries from local LLM `wizardlm-13b` (via `GPT4All`), and a 10-operator nominal/error mutation intensifier.

* **Dataset:** Real-world RESTful APIs described via OpenAPI specifications.

* **Metric:** Code coverage, `2XX` operation coverage, unique `5XX` errors, and coverage AUC over time.

* **Comparator:** Baseline REST API testing tools and internal `PPO`/strategy configurations.

* **Results:**

  * Improved code coverage, `2XX` operation coverage, unique `5XX` errors, and AUC over time, including implicit call sequences not explicit in OAS.

* **Code:** Not stated in the attached PDF (`R144_2.pdf`).

* **Limitations (Threats):** No controlled valid-only vs. invalid EP comparison (`C`); evaluated on coverage, unique `5XX` bugs, and AUC rather than RESTestBench mutation score (`O`).

### `R145_2` — Kim et al. (2025), LlamaRestTest: Effective REST API Testing with Small Language Models

* **Venue / DOI:** arXiv (`2501.08598`), [link](https://arxiv.org/abs/2501.08598)

* **Tool/LLM:** `LlamaRestTest` using `QLoRA`-tuned and 2/4/8-bit quantized (`llama.cpp`) `Llama3-8B` models (`LlamaREST-IPD` for inter-parameter dependencies via descriptions and `4xx` feedback; `LlamaREST-EX` for contextual parameter values) integrated with `ARAT-RL`.

* **Dataset:** Real-world RESTful APIs (including `Ohsome` and `Spotify`).

* **Metric:** Code coverage, operation coverage, and unique HTTP 500 errors.

* **Comparator:** `ARAT-RL`, baseline REST API testing tools, and quantization settings.

* **Results:**

  * Achieved strong code coverage, operation coverage, and unique HTTP 500 counts (notably on `Ohsome` and `Spotify`) while reducing LLM cost/latency compared with larger commercial LLM prompting.

* **Code:** Not stated in the attached PDF (`R145_2.pdf`).

* **Limitations (Threats):** No controlled valid-only vs. invalid EP ablation (`C`) or requirement-based mutation score on RESTestBench (`O`).

### `R157_2` — Hegde et al. (2025), Symbolic Execution & API Mocking

* **Venue / DOI:** Attached PDF (`R157_2.pdf`); public URL `N/A`.

* **Tool/LLM:** Symbolic execution (`ExpoSE` with constraint solving such as `Z3`) + API mocking over *Abstract Test Cases* derived from Design-by-Contract specifications (pre-conditions, post-conditions, invariants). No LLM.

* **Dataset:** API contract specifications and stateful call sequences.

* **Metric:** Contract condition/assertion coverage and constraint-solved test cases across valid, boundary, and invalid conditions.

* **Comparator:** Contract/symbolic and mocked stateful execution workflows analyzed in the study.

* **Results:**

  * Generated test cases covering valid, boundary, and invalid contract conditions via `Z3` and verified stateful transitions using API mocking.

* **Code:** Not stated in the attached PDF (`R157_2.pdf`).

* **Limitations (Threats):** Uses contract specifications and symbolic execution/mocking rather than black-box EP (`I`/`C`); no RESTestBench requirement-based mutation score (`O`).

### `R176_2` — Le et al. (2024), KAT: Dependency-aware Automated API Testing with Large Language Models

* **Venue / DOI:** *IEEE ICST 2024*, `10.1109/ICST60714.2024.00017` ([link](https://doi.org/10.1109/ICST60714.2024.00017))

* **Tool/LLM:** `KAT` using `GPT` (`gpt-3.5-turbo-1106`, $T=0$) to build an `ODG` (*Operation–Schema* & *Schema–Schema* dependencies), generate call sequences, synthesize valid (`2xx`) and invalid/constraint-violating (`4xx`) inputs + Python constraint checks, and emit `Groovy` test scripts.

* **Dataset:** 12 real-world RESTful API services (averaging 17.3 operations and 115.8 parameters/service): `ProShop`, `PetStore`, `Canada Holidays`, `Bills API`, `Genome Nexus`, `BingMap-Route`, and 6 `GitLab` services (`GitLab-Branch`, `GitLab-Commit`, `GitLab-Groups`, `GitLab-Issues`, `GitLab-Project`, `GitLab-Repository`).

* **Metric:** Documented `2xx`/`4xx` status-code coverage, test-case generation efficiency, HTTP `500` server errors, undocumented status codes, and specification mismatches.

* **Comparator:** `RestTestGen` (`RTG v23.09`).

* **Results:**

  * Overall documented status-code coverage increased by `+15.7` percentage points (`74.9%` vs. `59.2%`), `2xx` coverage by `+18.1%` (`74.5%` vs. `56.4%`), and `4xx` coverage by `+8.4%` (`75.9%` vs. `67.5%`).

  * Uncovered `245` undocumented status codes (`+24` over `RTG`'s `221`) and reduced specification mismatches from `119` to `94`.

* **Code:** Not stated in the attached PDF (`R176_2.pdf`).

* **Limitations (Threats):** Generates valid (`2xx`) and invalid (`4xx`) inputs via LLM prompting rather than isolating a valid-only EP baseline (`C`); does not measure requirement-based mutation score on RESTestBench (`O`).

## 4. "Reliability" scoring

The 4 reliability checks: `Q1` clear design, `Q2` dataset and sample size reported, `Q3` baseline present, `Q4` metric defined. Scale: `3–4 = High`, `2 = Medium`, `0–1 = Low`.

| Paper | Q1 | Q2 | Q3 | Q4 | Score | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| `R049_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R054_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R115_2` | ✓ | ✓ | ✗ | ✓ | `3 (High)` | 
| `R120_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R142_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R144_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R145_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 
| `R157_2` | ✓ | ✓ | ✗ | ✓ | `3 (High)` | 
| `R176_2` | ✓ | ✓ | ✓ | ✓ | `4 (High)` | 