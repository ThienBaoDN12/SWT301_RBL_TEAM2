# Evidence Table — SP27-W4-05 (Individual: Tuong Minh Huan, SE194409)

- **RQ (`SP27-W4-05`):** *On a 20-requirement subset of RESTestBench (P), does adding invalid equivalence classes to equivalence partitioning (EP) (I) yield a higher requirement-based mutation score (O) than EP using valid classes only (C)?*

| PICO | Value in the RQ |
| :--- | :--- |
| **P** | Black-box REST API test generation from natural-language requirements, OpenAPI specifications, and parameter constraints (on a 20-requirement subset of RESTestBench) |
| **I** | Equivalence partitioning (EP) with both valid and invalid input classes, selecting one representative per class via a deterministic script |
| **C** | Valid-only equivalence partitioning using the same script and specifications, without AI |
| **O** | Requirement-based mutation score computed by RESTestBench |

- **Scope:** Full-text evidence extraction for all **`4` `INCLUDE` papers** from the main search funnel (`SLR/03_final_included.csv`: `R020`) and snowballing branch (`SLR/SNOWBALL/03_final_included.csv`: `R094`, `R126`, `R194`).
- **Dates:** `2026-12-13` (initial extraction verified directly against full-text PDFs in `TUONG_MINH_HUAN/SLR/papers/`); `2026-12-14` (aligned with team format: added per-stage summary, Round 2 PDF/DOI inventory, per-paper breakdown, and English standardization).
- **Conventions:** `N/A` = not reported by the paper; `No comparison` = no external comparator/baseline. The *Near RQ* column is copied verbatim from `near_rq` in `03_final_included.csv` and `SNOWBALL/03_final_included.csv`.

---

## 1. Papers per Stage & Downloaded PDFs

| Branch | Initial Records | After Deduplication | Kept after Round 1 (Abstract) | Kept after Round 2 (Full Text) |
| :--- | :---: | :---: | :---: | :---: |
| Main search (IEEE Xplore, Query B2) | 26 | 26 | 4 (`R001, R004, R020, R023`) | **1** (`R020`) |
| Snowballing Seed 1 `R020` (45 refs + 2 cites) | 47 | 45 (`EC-D`: 2) | 2 (`R032, R038`) | **0** |
| Snowballing Seed 2 `Bao_R231` (25 refs + 119 cites) | 144 | 136 (`EC-D`: 8) | 8 (`R088, R094, R100, R126, R141, R157, R194, R212`) | **3** (`R094, R126, R194`) |
| Snowballing (both seeds combined) | 191 | 181 (`EC-D`: 10) | 10 | **3** |
| **Total kept** | | | | **4 papers** |

### Inventory of 14 Papers Advancing to Round 2 (Full-Text Screening)

Permitted open-access PDFs are stored in `TUONG_MINH_HUAN/SLR/papers/` (uploaded to GitHub per instructor request). The table below lists all 14 Round 2 candidates (`02_after_screening_v1.csv`: 4 papers; `SNOWBALL/02_after_screening_v1.csv`: 10 papers) with DOI links and local PDF status:

| Paper | Branch | Round 1 | Round 2 | PDF Status (`papers/`) | DOI Link |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **R001** | Main search | INCLUDE | EXCLUDE `IC-I` | Downloaded (`Corradini_2022_RestTestGenFramework.pdf`, 5 pp.) | [10.1109/ICSME55016.2022.00068](https://doi.org/10.1109/ICSME55016.2022.00068) |
| **R004** | Main search | INCLUDE | EXCLUDE `IC-I` | Downloaded (`Viglianisi_2020_RESTTESTGEN.pdf`, 11 pp.) | [10.1109/ICST46399.2020.00024](https://doi.org/10.1109/ICST46399.2020.00024) |
| **R020** | Main search | INCLUDE | **INCLUDE** | Downloaded (`Gregor_2025_TrainTicketBenchmark.pdf`, 12 pp.) | [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) |
| **R023** | Main search | INCLUDE | EXCLUDE `EC-A` | Unavailable (IEEE paywalled / ResearchGate request-only) | [10.1109/ICKII58656.2023.10332662](https://doi.org/10.1109/ICKII58656.2023.10332662) |
| **R032** | Snowball (`R020`) | INCLUDE | EXCLUDE `EC-A` | Unavailable (IEEE paywalled / IRIS HTTP 403) | [10.1109/QRS57517.2022.00070](https://doi.org/10.1109/QRS57517.2022.00070) |
| **R038** | Snowball (`R020`) | INCLUDE | EXCLUDE `IC-P` | Downloaded (`R038_Smith_2023_BenchmarksE2EMicroservices.pdf`, 7 pp.) | [10.1109/SOSE58276.2023.00013](https://doi.org/10.1109/SOSE58276.2023.00013) |
| **R088** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Unavailable (IEEE paywalled) | [10.1109/EDOC.2018.00031](https://doi.org/10.1109/EDOC.2018.00031) |
| **R094** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Downloaded (`R094_MartinLopez_2020_RESTest_ICSOC.pdf`, 16 pp.) | [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) |
| **R100** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Automated download blocked (ACM DL HTTP 403; teammate Thinh `R001` has PDF) | [10.1145/3861082](https://doi.org/10.1145/3861082) |
| **R126** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Downloaded (`R126_Ma_2026_APIDiffer_PACMPL.pdf`, 31 pp.) | [10.1145/3798219](https://doi.org/10.1145/3798219) |
| **R141** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Automated download blocked (ACM DL HTTP 403; teammate Bao `R246` has PDF) | [10.1145/3728964](https://doi.org/10.1145/3728964) |
| **R157** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Unavailable (ACM paywalled) | [10.1145/3717383.3717388](https://doi.org/10.1145/3717383.3717388) |
| **R194** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Downloaded (`R194_MartinLopez_2022_OnlineTesting_FSE.pdf`, 13 pp.) | [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) |
| **R212** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Automated download blocked (ScienceDirect / RUN UNL HTTP 403) | [10.1016/j.procs.2023.01.322](https://doi.org/10.1016/j.procs.2023.01.322) |

---

## 2. Evidence Table

| ID | Source | Paper | Tool / LLM | Dataset | Metric | Comparator | Results | Code | Limitations | Near RQ | Reliability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **R020** | Main search (IEEE Xplore) | Gregor, L., Skalski, M., & Pretschner, A. (2025). *Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket*. IEEE SOSE 2025. DOI: [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) | JUnit 5, Testcontainers, WireMock, Mockito (4 student teams + authors consolidated via equivalence-class and defect-based selection; no LLM) | TrainTicket v0.0.4 (41 microservices; 37 tested at component level and 19 at integration level; railway booking domain) + commit history through v1.0.0 | Test-suite size (component/integration); unique real faults & fault types; gaps across 3 fault taxonomies; fix rate v0.0.4→v1.0.0; fault breakdown by test level and type (Happy Path / Edge Case / Syntactic) | No comparison (no external automated test generator; internal breakdown by Component vs Integration, Happy Path vs Edge Case vs Syntactic, and 3 taxonomies) | 1,365 component + 210 integration tests (130 `FAILING`, 24 `FIXED_PREVIOUSLY_FAILING`, 1 `UNSTABLE`, Sec. III-C.3); 51 faults (27 fault types) + 8 untypical design decisions (Tables I–II, pp. 5–7); 11 new taxonomy categories (pp. 7–8); 9 directly resolved, 3 partially resolved, 6 indirectly resolved, 33 unresolved in v1.0.0 (Table V, p. 8); Component-only 36 faults, Integration-only 10, both 5 (Fig. 2, p. 9); Edge Case-only 29 faults, Happy Path-only 14, both 5, all three 3, Syntactic-only 0 (Fig. 3, p. 9) | [GitHub](https://github.com/tum-i4/train-ticket-with-test-suites) · [Zenodo](https://doi.org/10.5281/zenodo.15646869) | Internal: initial tests written by 15 students; TrainTicket lacks a formal business specification so expected behavior and the boundary between Happy Path and Edge Case inputs were inferred subjectively from code. External: single academic benchmark with no real users; generalizability to industrial microservices remains uncertain (Sec. V, p. 10). | `P I` | **High** (3/4) |
| **R094** | Snowballing (Seed `Bao_R231`, backward) | Martin-Lopez, A., Segura, S., & Ruiz-Cortés, A. (2020). *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*. ICSOC 2020 (LNCS). DOI: [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) | RESTest + IDLReasoner (MiniZinc CSP solver) + REST Assured (Java JDK 8; no LLM) | 9 operations across 6 commercial RESTful Web APIs (Foursquare, GitHub, Stripe [Create coupon, Create product], Tumblr, Yelp, YouTube [Get comment threads, Get videos, Search]; 5–31 params/op, 50%–81% dependent params; Table 1, p. 9) | Percentage of valid test cases (`Valid %`, 2XX responses); generation time per 1,000 tests (s); failures detected across 5 oracles (`5XX`, `OAS`, `2XX_P`, `2XX_D`, `4XX`) | Random Testing (RT) implemented within RESTest (equal budget: 1,000 nominal for Exp. 1; 1,000 nominal + 1,000 faulty for Exp. 2) | Exp. 1 (Table 2, p. 11): CBT averaged 85.4% valid tests (99.7% / 100% after adding undocumented constraints) vs 40.1% for RT (+59.9% avg, up to +99% on Stripe-CP: 100% vs 1.3%); generation time 104.5s (CBT) vs 2.0s (RT) per 1,000 tests. Exp. 2 (Table 3, p. 12): CBT uncovered 4,278 failures across 9/9 ops vs 2,920 across 5/9 for RT; novel oracles `2XX_D` (774) and `4XX` (1,289) detected 2,063 failures missed by RT. | [GitHub](https://github.com/isa-group/icsoc-2020-supplementary-material) | Internal: potential bugs in RESTest/IDLReasoner; OAS specs for 3 APIs (Foursquare, Tumblr, Yelp) manually authored from online docs; no 10–30 repetitions or statistical tests due to commercial API quotas (e.g., YouTube Search 100 req/day). External: only 9 single-request operations across 6 APIs (no multi-operation sequences) (Sec. 5, pp. 13–14). | `P I` | **High** (4/4) |
| **R126** | Snowballing (Seed `Bao_R231`, forward) | Ma, J., He, N., Xi, J., Xing, M., Liu, L., Luo, J., Fu, X., Wu, C., Wang, H., Gao, Y., & Yue, Y. (2026). *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*. Proc. ACM Program. Lang. (OOPSLA). DOI: [10.1145/3798219](https://doi.org/10.1145/3798219) | APIDiffer (Python 3, `hypothesis-jsonschema` + fact-based semantics-aware generator + Kurtosis 30-node differential testing) + OpenAI GPT-5 (`temperature=0`, false-positive filtering) | 11 Ethereum mainnet clients (5 EL JSON-RPC clients: Geth v1.15.12, Nethermind v1.31.11, Besu 25.6.0, Erigon v3.0.11, Reth v1.4.8; 6 CL RESTful Beacon-API clients: Lighthouse v7.0.1, Prysm v6.0.4, Teku 25.5.0, Nimbus v25.6.0, Lodestar v1.31.0, Grandine 1.1.1; 100% EL & 99.93% CL mainnet share; Table 2, p. 111:4) | Statement/function code coverage (API packages & whole codebase via Go cover / `llvm-cov`); memory footprint (Mean & Peak MB); confirmed real-world bugs (CWE & fix rate); False Discovery Rate (`FDR = FP / (TP + FP)`) | EtherDiffer (`commit c8c13a3`) and rpctestgen (`commit 77b37aa`) for EL API; EvoMaster v4.0.0 for CL RESTful Beacon-API; plus 2 ablations (`w/o FSG`, `w/o FPF`) | Coverage (Table 4, p. 111:15): Geth 32.40% total (`+9.83%` vs EtherDiffer 29.50%, `+11.72%` vs rpctestgen 29.00%), `ethapi` 43.20% (`+77.77%`), `catalyst` 40.40% (`+89.67%`); Lighthouse API packages 65.83% statement / 57.08% function (`+20.44%` / `+33.68%` vs EvoMaster 54.66% / 42.70%); mean RAM 41.84 MB (peak 70.16 MB) vs 4,284.61 MB (EtherDiffer) & 2,586.35 MB (EvoMaster). Real bugs (Tables 5–6, pp. 111:16–18): 72 bugs across all 11 clients (63 previously unknown, 65 confirmed = 90.28%, 53 fixed, including 3 spec bugs). Ablation (Tables 7–8, pp. 111:20–21): disabling FSG drops API-package coverage by 17.57%–20.69%; FPF cuts FDR from 65.38%→28.00% (Geth, `-37.38%`) and 50.94%→16.13% (Lighthouse, `-34.81%`). | [Zenodo](https://doi.org/10.5281/zenodo.18809463) | Internal: dependent on API specification quality; difficult to synthesize valid cryptographic inputs (e.g., BLS signatures); differential oracle misses bugs when all clients fail identically; no runtime coverage feedback; LLM stochasticity risks misclassifying true bugs as FPs. External: evaluated only on Ethereum JSON-RPC and RESTful Beacon-API, not GraphQL or non-blockchain APIs (Sec. 6.2, pp. 111:23–24). | `P I` | **High** (4/4) |
| **R194** | Snowballing (Seed `Bao_R231`, forward) | Martin-Lopez, A., Segura, S., & Ruiz-Cortés, A. (2022). *Online Testing of RESTful APIs: Promises and Challenges*. ESEC/FSE 2022, pp. 408–420. DOI: [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) | 228-bot ecosystem built on RESTest (75 test bots combining R/RW × FD/CDG/DP/SD/CD × RT/CBT/ART + 3 JS garbage collectors + 75 Allure reporters + 75 coverage computers; no LLM) | 13 production industrial & open-source RESTful Web APIs (Amadeus, DHL, FDIC, Foursquare, LanguageTool, Marvel, Ohsome, OMDb, RESTCountries, Spotify, Stripe, Yelp, YouTube [Comments & Search]; 189 operations, 1,694 parameters; Table 1, p. 410) | Total failures & unique faults across 6 oracles (`F_5XX_V`, `F_5XX_I`, `F_400`, `F_2XX_P`, `F_2XX_D`, `F_OAS`); Failure/Fault Detection Ratio (`FDR`, `FtDR`); `APFD`; OpenAPI specification coverage (%) | Internal comparison among 5 data-generation strategies (valid `CDG`, `CD`, `SD` vs invalid `DP`, `FD`) and 3 test-case generation techniques (`RT`, `CBT`, `ART`) across 75 bots (no external tool comparator) | Over 15 days (378 hours), 1,101,846 tests exposed 389,216 failures (`FDR` 0.04–0.79; 243,394 = 63% `F_OAS`), clustered into 4,818 potential faults and manually triaged to 254 reproducible bugs across 13 APIs (147 confirmed faults across 11 APIs excluding FDIC/Ohsome; 65 acknowledged/fixed by developers; Table 4, pp. 413–416). Valid vs invalid (Sec. 4.3, pp. 415–416): valid data uncovered 76 faults and invalid data uncovered 81 faults (10 overlap); `DP` found the most unique faults (`55` vs `27` for `CDG`); on YouTubeSearch, `CBT` matched `RT`'s 700-test coverage in ~50 tests (Fig. 5, p. 415). | [Zenodo](https://doi.org/10.5281/zenodo.6941292) | Internal: potential bugs in RESTest/Allure; NLD-based fault clustering misclassified 363/502 potential clusters (mitigated by manual inspection of all reported faults); FDIC (2,871 clusters) and Ohsome (1,445 clusters) were too large for full manual triage (sampled 42 clusters each). External: 13 APIs (189 operations) may not generalize to all RESTful APIs (Sec. 7, p. 418). | `P I` | **High** (4/4) |

---

## 3. Per-Paper Details

### R020 — Gregor et al. (2025), *Benchmarking Component and Integration Testing in Microservices*
- **Venue / DOI:** IEEE SOSE 2025, [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) (`12` pp.)
- **Tool / LLM:** JUnit 5, Testcontainers, WireMock, Mockito; no LLM.
- **Dataset:** TrainTicket v0.0.4 (41 microservices; 37 tested at component level, 19 at integration level), tracked across commits through v1.0.0.
- **Metric:** Test-suite size, unique real faults & taxonomy classification (F1–F27), fix rate, Venn distribution by test type (Happy Path / Edge Case / Syntactic).
- **Comparator:** No comparison against automated test generators; internal comparison by test level and test category.
- **Key results:** 1,365 component + 210 integration tests; 51 faults (27 fault types), 11 new categories across 3 taxonomies; Edge Case uniquely uncovered 29 faults vs Happy Path 14, both 5, all three 3, Syntactic-only 0 (Fig. 3, p. 9).
- **Code:** [github.com/tum-i4/train-ticket-with-test-suites](https://github.com/tum-i4/train-ticket-with-test-suites); [zenodo.15646869](https://doi.org/10.5281/zenodo.15646869).
- **Limitations (Sec. V, p. 10):** No formal business specification; subjective boundary for "typical" inputs (p. 9); single benchmark system without real users.

### R094 — Martin-Lopez et al. (2020), *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*
- **Venue / DOI:** ICSOC 2020 (LNCS), [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) (`16` pp.)
- **Tool / LLM:** RESTest + IDLReasoner (MiniZinc) + REST Assured (Java JDK 8); no LLM.
- **Dataset:** 9 operations across 6 commercial REST APIs (Foursquare, GitHub, Stripe, Tumblr, Yelp, YouTube; 5–31 parameters/op).
- **Metric:** `% valid tests`, generation time per 1,000 tests (s), failures across 5 oracles (`5XX`, `OAS`, `2XX_P`, `2XX_D`, `4XX`).
- **Comparator:** Constraint-Based Testing (`CBT`) vs Random Testing (`RT`), 1,000 nominal + 1,000 faulty tests/SUT.
- **Key results:** CBT achieved 85.4%–100% valid tests vs 40.1% for RT (Table 2, p. 11); exposed 4,278 failures across 9/9 ops vs 2,920 across 5/9 for RT; novel oracles `2XX_D` + `4XX` found 2,063 failures missed by RT (Table 3, p. 12).
- **Code:** [github.com/isa-group/icsoc-2020-supplementary-material](https://github.com/isa-group/icsoc-2020-supplementary-material).
- **Limitations (Sec. 5, pp. 13–14):** No 10–30 repetitions or statistical tests due to commercial API quotas (YouTube-S: 100 req/day); OAS written manually for 3 APIs; single-operation testing only.

### R126 — Ma et al. (2026), *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*
- **Venue / DOI:** PACMPL (OOPSLA 2026), [10.1145/3798219](https://doi.org/10.1145/3798219) (`31` pp., `arXiv:2603.06029`)
- **Tool / LLM:** APIDiffer (Python 3, `hypothesis-jsonschema`, Kurtosis 30-node testnet) + OpenAI GPT-5 (`temperature=0`).
- **Dataset:** 11 Ethereum mainnet clients (5 EL JSON-RPC + 6 CL RESTful Beacon-API), 14 rounds, 20 tests/API/round (5 syntactic-invalid, 5 syntactic-valid, 10 semantic-valid).
- **Metric:** Statement/function code coverage (API packages & whole codebase), RAM (Mean/Peak MB), confirmed real bugs by CWE, False Discovery Rate (`FDR`).
- **Comparator:** EtherDiffer, rpctestgen (EL); EvoMaster v4.0.0 (CL RESTful Beacon-API); ablations `w/o FSG` and `w/o FPF`.
- **Key results:** 72 real bugs (65 confirmed = 90.28%, 53 fixed, 3 spec bugs); API-package coverage up to +89.67% (EL) and +33.68% (CL); FPF lowered FDR from 65.38%→28.00% (Geth) and 50.94%→16.13% (Lighthouse); mean RAM 41.84 MB (Tables 4–8, pp. 111:15–21).
- **Code:** [zenodo.18809463](https://doi.org/10.5281/zenodo.18809463).
- **Limitations (Sec. 6.2, pp. 111:23–24):** Specification quality dependency (missing semantic constraints & error-handling definitions); differential oracle blind spot when all clients err identically; no runtime coverage feedback; LLM misclassification risk during FP filtering.

### R194 — Martin-Lopez et al. (2022), *Online Testing of RESTful APIs: Promises and Challenges*
- **Venue / DOI:** ESEC/FSE 2022, pp. 408–420, [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) (`13` pp.)
- **Tool / LLM:** 228-bot RESTest ecosystem (75 test bots + 3 JS garbage collectors + 75 Allure reporters + 75 coverage computers); no LLM.
- **Dataset:** 13 industrial RESTful APIs (189 operations, 1,694 parameters), 15 days non-stop (378 hours), 1,101,846 test cases.
- **Metric:** Failures & unique faults across 6 oracles, `FDR`, `FtDR`, `APFD`, OpenAPI coverage (%).
- **Comparator:** Internal comparison of 5 data-generation strategies (`CDG, CD, SD` vs `DP, FD`) and 3 test-case generation techniques (`RT, CBT, ART`) — explicitly not a controlled head-to-head comparison (Sec. 3.3.2, p. 411).
- **Key results:** 389,216 failures (`FDR` 0.04–0.79), 254 reproducible bugs (147 confirmed across 11 APIs, 65 acknowledged/fixed); valid data uncovered 76 faults vs invalid data 81 faults (10 overlap), with `DP` uncovering 55 unique faults (Sec. 4.3, pp. 415–416).
- **Code:** [zenodo.6941292](https://doi.org/10.5281/zenodo.6941292).
- **Limitations (Sec. 6–7, pp. 417–418):** NLD clustering misclassified 363/502 potential faults; FDIC/Ohsome too large for exhaustive manual triage; outcomes depend on RESTest's implementation of each strategy; 13 APIs may not represent all REST APIs.

---

## 4. Reliability Scoring (4 Questions)

Four course quality criteria: **Q1** clear experimental design, **Q2** dataset & sample size reported, **Q3** baseline/comparator present, **Q4** metric clearly defined & measured. Scale: **3–4 = `High`** · **2 = `Medium`** · **0–1 = `Low`**. Not used to exclude papers.

| ID | Q1: Clear Design | Q2: Dataset & Sample Size | Q3: Baseline / Comparator | Q4: Defined Metric | Score | Reliability |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **R020** | ✓ | ✓ | ✗ | ✓ | 3/4 | **High** |
| **R094** | ✓ | ✓ | ✓ | ✓ | 4/4 | **High** |
| **R126** | ✓ | ✓ | ✓ | ✓ | 4/4 | **High** |
| **R194** | ✓ | ✓ | ✓ | ✓ | 4/4 | **High** |

---

## 5. Research Gap Notes (Linked to `rq-check.md` — RBL-2)

* **All `4/4` `INCLUDE` studies (`R020`, `R094`, `R126`, `R194`) match only `2/4` PICO elements (`P I`)**:
  * **Missing `C` (GAP-C):** None conducts a controlled ablation comparing *full Equivalence Partitioning (valid + invalid classes)* against a *valid-only EP* baseline on the same specifications and script.
  * **Missing `O` (GAP-M / GAP-O):** None evaluates **requirement-based mutation score** — all four measure real fault/failure counts, code coverage, or OpenAPI specification coverage.
* **Strongest recent 12-month candidate studies (2025–2026, compared in `rq-check.md`):**
  * `R119` (`arXiv:2604.25862`, accepted EASE 2026): *RESTestBench* — matches `P O`, evaluates LLM test generation rather than deterministic EP.
  * `R100` (ACM TOSEM 2026, `10.1145/3861082`): *HttpMutator* — measures HTTP-response mutation score rather than requirement-based mutants; does not isolate valid-only vs valid+invalid EP.
  * `R141` (ACM FSE 2025, `10.1145/3728964`): *EmRest* — ablates *Exceptional Testing* within a PICT + 4xx/5xx error-feedback pipeline, measuring coverage and HTTP 5xx bugs rather than requirement-based mutation score.
