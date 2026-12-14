# Evidence table — Nguyen Truong Thinh (SE194340)

**RQ (SP27-W4-05):** On a 20-requirement subset of RESTestBench, does adding *invalid* equivalence classes to EP increase the *requirements-based mutation score* compared with valid-only EP?

| PICO | Value in the RQ |
|---|---|
| **P** | Black-box test generation for REST APIs from requirements + OpenAPI specification |
| **I** | EP with both valid and invalid classes, one representative per class, script-generated |
| **C** | EP with valid classes only, same script and specification, no AI |
| **O** | Requirements-based mutation score on RESTestBench |

**Conventions:** `N/A` = the paper does not report this information; `No comparison` = the paper has no comparator. The *Near RQ* column is copied from the `near_rq` column of `03_final_included.csv`.

---

## 1. Papers per stage

| Branch | Initial records | After deduplication | Kept after round 1 (abstract) | Kept after round 2 (full text) |
|---|:---:|:---:|:---:|:---:|
| ACM search | 80 | 80 | 9 | **3** (R001, R007, R018) |
| Snowballing seed R007 (41 references + 3 citations) | 44 | — | 1 | **0** |
| Snowballing seed R001 (87 references + 0 citations) | 87 | — | 6 | **3** (R177, R178, R179) |
| Snowballing (both seeds) | 131 | 126 (5 duplicates removed) | 7 | **3** |
| **Total kept** | | | | **6 papers** |

- After snowballing, **126** new records remained (131 minus 5 duplicates) and **3** papers were kept; together with the 3 papers from the main funnel this gives **6 INCLUDE papers**.
- Papers excluded in snowballing round 2: R081 (IC-I); R143, R147, R204 (EC-A, provisional, full text not yet obtained).
- See `prisma-flow.md` for the detailed numbers.

### Downloaded PDFs

The PDFs are in the repo folder `PAPERS/` (uploaded to GitHub at the teacher's request, 2026-12-11). The table below lists only the 13 papers kept after round 1 (read in full text in round 2). DOI links are given for checking against the originals.

| Paper | Round 1 | Round 2 | Link |
|---|---|---|---|
| R001 | INCLUDE | INCLUDE | [10.1145/3861082](https://doi.org/10.1145/3861082) |
| R004 | INCLUDE | EXCLUDE IC-I | [10.1145/3652157](https://doi.org/10.1145/3652157) |
| R005 | INCLUDE | EXCLUDE IC-I | [10.1145/3593801](https://doi.org/10.1145/3593801) |
| R007 | INCLUDE | INCLUDE | [10.1145/3748522.3780013](https://doi.org/10.1145/3748522.3780013) |
| R009 | INCLUDE | EXCLUDE IC-I | [10.1145/3597205](https://doi.org/10.1145/3597205) |
| R018 | INCLUDE | INCLUDE | [10.1145/3798219](https://doi.org/10.1145/3798219) |
| R019 | INCLUDE | EXCLUDE IC-I | [10.1145/3477271](https://doi.org/10.1145/3477271) |
| R025 | INCLUDE | EXCLUDE IC-I | [10.1145/3293455](https://doi.org/10.1145/3293455) |
| R034 | INCLUDE | EXCLUDE IC-I | [10.1145/3491038](https://doi.org/10.1145/3491038) |
| R081 (snowball) | INCLUDE | EXCLUDE IC-I | [10.1109/icse55347.2025.00179](https://doi.org/10.1109/icse55347.2025.00179) |
| R177 (snowball) | INCLUDE | INCLUDE | [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) |
| R178 (snowball) | INCLUDE | INCLUDE | [10.1145/3460319.3469082](https://doi.org/10.1145/3460319.3469082) |
| R179 (snowball) | INCLUDE | INCLUDE | [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) |

---

## 2. Evidence table

| Paper | Tool/LLM | Dataset | Metric | Comparator | Results | Code | Limitations | Near RQ | Reliability |
|---|---|---|---|---|---|---|---|:---:|:---:|
| **R001**<br>Black-Box Mutation Testing of Web APIs<br>TOSEM 2026<br>[DOI](https://doi.org/10.1145/3861082) | HttpMutator, Pitest, EvoMaster, Schemathesis; no LLM | 30 operations / 19 REST APIs | Black-box mutation score | Pitest (source-code MS); EvoMaster vs Schemathesis | ρ = 0.68 with source-code MS; MS 0.73 / 0.50 / 0.13 | [GitHub](https://github.com/isa-group/JSONmutator) | 30 operations; only 2 tools in RQ3 | P I O | High |
| **R007**<br>Req2Test<br>SAC 2026<br>[DOI](https://doi.org/10.1145/3748522.3780013) | Req2Test + GPT-4 | 4 REST API projects, 34 participants; 24 QuixBugs | Mutation score (PIT), coverage | EvoSuite; hand-written QuixBugs tests | MS 81.91%; UseCase 71.8 vs 22.9 (EvoSuite) | [GitHub](https://github.com/specgentest/req2test-tool) | 4 small projects; LLM randomness | P I O | High |
| **R018**<br>APIDiffer (Ethereum API)<br>PACMPL 2026<br>[DOI](https://doi.org/10.1145/3798219) | APIDiffer + GPT-5 | 11 Ethereum clients | Coverage, number of bugs, false-positive rate | EtherDiffer, rpctestgen, EvoMaster v4.0.0 | 72 bugs; coverage up to 89.67% higher | [Zenodo](https://doi.org/10.5281/zenodo.18809463) | Depends on the specification; LLM may filter wrongly | P I | High |
| **R177**<br>RESTest constraint-based<br>ICSOC 2020<br>[DOI](https://doi.org/10.1007/978-3-030-65310-1_33) | RESTest + IDLReasoner; no LLM | 9 operations / 6 commercial APIs | % valid tests, number of failures | Random testing (RT) | Valid: RT avg 40.1%, CBT up to 100%; failures 4,278 vs 2,920 | [GitHub](https://github.com/isa-group/icsoc-2020-supplementary-material) | No repetitions, no statistical tests | P I | High |
| **R178**<br>RESTest (demo)<br>ISSTA 2021<br>[DOI](https://doi.org/10.1145/3460319.3469082) | RESTest; no LLM | 3 services (offline); 15 services / 7 APIs (online) | Number of failures | Random testing (RT) | RT/CBT: 0/535, 67/161, 0/513 | [GitHub](https://github.com/isa-group/RESTest) | N/A | P I | High |
| **R179**<br>Online Testing of RESTful APIs<br>ESEC/FSE 2022<br>[DOI](https://doi.org/10.1145/3540250.3549144) | RESTest (228 bots); no LLM | 13 industrial APIs, 189 operations, 15 days | Failures, FDR, number of faults, coverage | Internal comparison: RT, CBT, ART | ~390K failures; 147 faults (65 confirmed) | [Zenodo](https://doi.org/10.5281/zenodo.6941292) | 13 APIs; fault clustering may be wrong | P I | High |

---

## 3. Per-paper details

### R001 — Xu et al. (2026), *Black-Box Mutation Testing of Web APIs*
- **Venue / DOI:** ACM TOSEM, [10.1145/3861082](https://doi.org/10.1145/3861082)
- **Tool/LLM:** HttpMutator (23 mutation operators on HTTP responses); Pitest; EvoMaster (REG, SC), Schemathesis; AGORA+, RESTest, PICT. No LLM. The paper does not state versions.
- **Dataset:** 30 API operations from 19 APIs (20 operations from the WFD and REST-GO benchmarks, the rest from commercial APIs). Budget of 10k requests (open APIs) and 1k (commercial APIs).
- **Metric:** black-box mutation score; Spearman/Pearson correlation with source-code-level MS; black-box coverage.
- **Comparator:** Pitest source-code MS (RQ2); exhaustive vs random mutant generation; EvoMasterREG, EvoMasterSC, Schemathesis (RQ3).
- **Results:**
  - RQ2: Spearman ρ = 0.68 (p < 0.001) between black-box MS and source-code MS; ρ = 0.99 between exhaustive and random.
  - RQ3: average MS EvoMasterREG 0.73, Schemathesis 0.50, EvoMasterSC 0.13; average coverage 0.63 to 0.77.
- **Code:** [github.com/isa-group/JSONmutator](https://github.com/isa-group/JSONmutator); replication package [10.5281/zenodo.18320298](https://doi.org/10.5281/zenodo.18320298)
- **Limitations (Threats):** 30 operations may not be representative; RQ3 covers only Schemathesis and EvoMaster; budgets differ between open and commercial APIs; invariant quality depends on AGORA+.

### R007 — França & Benitti (2026), *Req2Test: Automatic Generation of Unit Tests from User Stories Using LLMs*
- **Venue / DOI:** SAC 2026, [10.1145/3748522.3780013](https://doi.org/10.1145/3748522.3780013)
- **Tool/LLM:** Req2Test Tool + OpenAI GPT-4 (Gpt4Adapter). Baseline EvoSuite (default parameters). JaCoCo, PIT. The paper does not state versions.
- **Dataset:** 4 RESTful API projects (P1–P4, 95–155 LOC, 6–12 classes, 4 user stories each); 34 participants; 24/40 QuixBugs algorithms. Dataset: github.com/specgentest/dataset-api.
- **Metric:** M7 mutation score (PIT); M8 code coverage; M16/M17 pass rate; Likert M1–M15.
- **Comparator:** EvoSuite (Phase II); QuixBugs hand-written test suite (Phase III).
- **Results:**
  - Phase I: average coverage 85.97%, average MS 81.91% *(the abstract states coverage 91.75%; values taken from Section 4.1)*.
  - Phase II (Table 5): MS for the Model package 91.2 vs 95.7 (equivalent by TOST); UseCase package 71.8 vs 22.9 (g = 3.48); Controller: EvoSuite could not generate tests.
  - Phase III: pass rate 96.0% vs 99.4% (Table 6); faulty versions detected 54.5% vs 74.9%, i.e. about 72.8% (Table 7).
- **Code:** [github.com/specgentest/req2test-tool](https://github.com/specgentest/req2test-tool)
- **Limitations (Threats):** LLM randomness; EvoSuite run with defaults and needed small adjustments for Spring Boot; only 4 small projects of the same kind; only 24/40 QuixBugs algorithms fit the DSL.

### R018 — Ma et al. (2026), *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*
- **Venue / DOI:** PACMPL (OOPSLA1), [10.1145/3798219](https://doi.org/10.1145/3798219)
- **Tool/LLM:** APIDiffer (Python 3) + OpenAI GPT-5 (temperature 0). Baselines: EtherDiffer (commit c8c13a3), rpctestgen (commit 77b37aa), EvoMaster v4.0.0.
- **Dataset:** 11 major Ethereum clients (execution and consensus layers), local testnet (kurtosis); JSON-RPC API and Beacon-API specifications.
- **Metric:** code coverage (function/statement); memory; number of real bugs; false-positive rate.
- **Comparator:** EtherDiffer, rpctestgen, EvoMaster (Table 4); ablation.
- **Results:** 72 bugs, 90.28% confirmed or fixed; API-package coverage 43.20% and 40.40%, up to 77.77% and 89.67% higher than the baselines (Table 4); whole-client coverage 32.40%; false positives reduced by 37.38%.
- **Code:** artifact on Zenodo [10.5281/zenodo.18809463](https://doi.org/10.5281/zenodo.18809463) (no author GitHub found).
- **Limitations (Threats):** depends on specification quality; hard to generate valid cryptographic parameters; the LLM may misclassify, so bugs may be undercounted; no runtime coverage feedback.

### R177 — Martin-Lopez et al. (2020), *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*
- **Venue / DOI:** ICSOC 2020, [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33)
- **Tool/LLM:** RESTest + IDLReasoner; Java JDK 8. No LLM.
- **Dataset:** 9 operations of 6 commercial APIs (GitHub, Foursquare, Stripe, Tumblr, Yelp, YouTube), 5–31 parameters; 1,000 nominal tests + 1,000 faulty tests per SUT.
- **Metric:** % valid tests; generation time; number of failures by 5 oracles (5XX, OAS, 2XXP, 2XXD, 4XX).
- **Comparator:** random testing (RT) vs constraint-based testing (CBT).
- **Results:**
  - Table 2: RT generated 1.3% (Stripe) to 89% (Foursquare) valid tests, average 40.1%; CBT reached 100% for GitHub, Tumblr, YouTube-GV (and for Foursquare, Stripe, YouTube-S after adding constraints).
  - Table 3: CBT 4,278 failures in all 9 services; RT 2,920 failures in 5/9.
- **Code:** [github.com/isa-group/icsoc-2020-supplementary-material](https://github.com/isa-group/icsoc-2020-supplementary-material)
- **Limitations (Threats):** no repetitions and no statistical tests because of API quotas; 9 services may not be representative; OAS written by the authors for 3 services.

### R178 — Martin-Lopez et al. (2021), *RESTest: Automated Black-Box Testing of RESTful Web APIs* (demo)
- **Venue / DOI:** ISSTA 2021, [10.1145/3460319.3469082](https://doi.org/10.1145/3460319.3469082)
- **Tool/LLM:** RESTest (fuzzing, random and constraint-based generators). No LLM. No version stated.
- **Dataset:** offline 3 services (Stripe, Yelp, YouTube), 2,000 tests per service; online 15 services of 7 APIs over 5 days.
- **Metric:** number of failures.
- **Comparator:** RT vs CBT (offline).
- **Results:** Table 1 (RT / CBT): Stripe 0 / 535, Yelp 67 / 161, YouTube 0 / 513 failures. Online: more than 90K tests, 30% revealed failures.
- **Code:** [github.com/isa-group/RESTest](https://github.com/isa-group/RESTest)
- **Limitations:** N/A (4-page demo paper, no Threats to Validity section).

### R179 — Martin-Lopez et al. (2022), *Online Testing of RESTful APIs: Promises and Challenges*
- **Venue / DOI:** ESEC/FSE 2022, [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144)
- **Tool/LLM:** RESTest in a multi-bot architecture (75 test bots, 228 bots in total). No LLM.
- **Dataset:** 13 industrial APIs (189 operations), run for 15 days (378 hours), more than 1 million test cases.
- **Metric:** number of failures, failure detection ratio (FDR), number of faults, API coverage.
- **Comparator:** comparison between strategies within the same tool: RT, CBT, ART and data-generation types.
- **Results:** about 390K failures; FDR 0.04–0.79; 147 faults in 11 APIs (65 confirmed/fixed); unique faults: RT 63, CBT 31, ART 4; 52 faults caused by invalid inputs handled as valid. *(The abstract states 254 bugs and the Threats section states 139; values taken from the RQ2 summary.)*
- **Code:** Zenodo [10.5281/zenodo.6941292](https://doi.org/10.5281/zenodo.6941292); RESTest on GitHub.
- **Limitations (Threats):** the tool may contain bugs; the way RESTest implements the techniques affects the results; fault clustering may be wrong; 13 APIs may not be representative.

---

## 4. "Reliability" scoring

The teacher's 4 questions: **Q1** clear design, **Q2** dataset and sample size reported, **Q3** baseline present, **Q4** metric defined.
Scale: 3–4 = High, 2 = Medium, 0–1 = Low. Not used to exclude papers.

| Paper | Q1 | Q2 | Q3 | Q4 | Score |
|---|:---:|:---:|:---:|:---:|:---:|
| R001 | ✓ | ✓ | ✓ | ✓ | 4 (High) |
| R007 | ✓ | ✓ | ✓ | ✓ | 4 (High) |
| R018 | ✓ | ✓ | ✓ | ✓ | 4 (High) |
| R177 | ✓ | ✓ | ✓ | ✓ | 4 (High) |
| R178 | ✗ | ✓ | ✓ | ✓ | 3 (High) |
| R179 | ✓ | ✓ | ✓ | ✓ | 4 (High) |

R178 Q1 = ✗ because the demo paper only describes 2 experiments and states no RQ.
