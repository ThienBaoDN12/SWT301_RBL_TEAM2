# search-log.md — IEEE Xplore (SP27-W4-05, Tuong Minh Huan, SE194409)

- **Assigned source:** IEEE Xplore (`https://ieeexplore.ieee.org/search/advanced/command`)
- **Primary search window:** `2026-12-07T16:38:00+07:00` → `2026-12-07T17:16:00+07:00`
- **Baseline search string (String A):** `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection"))`
- **Status:** COMPLETED — main search funnel + 2-seed snowballing (`R020` → `0` INCLUDE; `Bao_R231` → `3` INCLUDE → stopped) + RBL-2 recent 12-month & negative-result verification; standardized per 2026-12-10 course structure.

---

## 1. Queries Executed on IEEE Xplore Command Search (All Metadata)

### String A (RQ baseline, 3 blocks: P AND I AND O)
- Date: `2026-12-07T16:38:00+07:00`
- Hits: `0` (with exact phrase quotes) · `10` without quotes (9 Conferences, 1 Standard — not exported to preserve exact-phrase precision)
- Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Too narrow (`0` hits); dropped the O block and expanded synonyms/plurals per RBL-1 Step 2.
- Query: `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection"))`

### B1 (2 blocks: P AND I, O dropped)
- Date: `2026-12-07T17:15:00+07:00`
- Hits: `2` (2 Conferences) · Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Still `< 20` hits; expanded synonyms further into B2.
- Query: `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation"))`

### B2 (2 blocks: P AND I, expanded synonyms — **EXPORTED**)
- Date: `2026-12-07T16:47:44+07:00`
- Hits: `26` (26/26 Conferences) · Collected: `26` (exported via `Export -> Results -> CSV`)
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Selected as the dataset for `00_raw_records.csv` and `01_all_records.csv` (`> 20` hits, 100% peer-reviewed conferences, covering core REST API testing studies such as RestTestGen, DeepREST, KAT, and TrainTicket Benchmark).
- Query: `(("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI" OR "Swagger") AND ("equivalence partitioning" OR "equivalence class" OR "equivalence classes" OR "invalid input" OR "invalid inputs" OR "black-box testing" OR "black-box test generation" OR "black-box test" OR "negative testing"))`

### B3 (3 blocks: P AND I AND O, expanded synonyms — pilot check)
- Date: `2026-12-07T17:16:00+07:00`
- Hits: `16` (15 Conferences, 1 Book) · Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Pilot coverage check retaining the O block (`< 20` hits); not merged into `01_all_records.csv`.
- Query: `(("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI") AND ("test case generation" OR "test generation" OR "automated testing" OR "black-box testing" OR "equivalence partitioning" OR "invalid input") AND ("mutation score" OR "mutation testing" OR "fault detection" OR "bug detection"))`

---

## 2. Record Counts (Top of PRISMA Funnel)

| Source | Exported Query | Web Hits | Collected | Duplicates Removed | After Deduplication |
| :--- | :--- | :---: | :---: | :---: | :---: |
| IEEE Xplore | B2 | 26 | 26 | 0 | 26 |

- **Before deduplication (`00_raw_records.csv`):** `26` records.
- **Duplicates removed:** `0` (by DOI: `0`; by normalized title + year: `0`). The extension relationship between `R001` (ICSME 2022) and `R004` (ICST 2020) was inspected during full-text screening (both excluded under `IC-I`).
- **After deduplication (`01_all_records.csv`):** `26` records.
- **1-minute metadata check (missing values after deduplication):** `doi` = `1` (`R008`, no DOI in IEEE export; IEEE URL retained and verified by normalized title + year), `abstract` = `0`, `year` = `0`.

---

## 3. Exported File Structure (2026-12-10 Course Standard)

- `00_raw_records.csv`: 26 raw records before deduplication (13 standard columns, UTF-8 with BOM).
- `01_all_records.csv`: 26 deduplicated records + 4 Round 1 columns (`v1_decision`, `v1_reason`, `v1_evidence`, `v1_explanation`; 17 columns total). **`v1_decision` uses `INCLUDE` or `EXCLUDE` only (no `Unsure`).**
- `02_after_screening_v1.csv`: 4 records with `v1_decision = INCLUDE` advancing to full-text screening + 5 Round 2 columns (`v2_decision`, `v2_reason`, `near_rq`, `v2_evidence`, `v2_explanation`; 22 columns total).
- `03_final_included.csv`: 1 record with `v2_decision = INCLUDE` (`R020`; 22 columns total).
- `SNOWBALL/01_all_records.csv`, `SNOWBALL/02_after_screening_v1.csv`, `SNOWBALL/03_final_included.csv`: dedicated snowballing files (adds `seed_id` immediately after `seed`: 18 columns for `01`, 23 columns for `02` and `03`).
- `prisma-flow.md`: PRISMA diagram separating main funnel and snowballing branch with `XX`–`KK` verification table.
- *(Permitted open-access full-text PDFs are stored in `papers/` and pushed to GitHub per instructor request; see the DOI/PDF inventory in `evidence-table.md` Section 1.)*

---

## 4. Round 1 Screening (Title + Abstract + Metadata) → `01_all_records.csv`

- **Dates:** 2026-12-09 (re-screened under `README.md` Sections 8.1, 8.2, 8.3, 8.6, 8.9); 2026-12-11 (standardized to the 2026-12-10 format, removing `Unsure` per instructor directive).
- **Tools:** NotebookLM (initial assistance) + manual human verification across all 26 records and full-text audit of 11 borderline records per instructor request.
- **Evaluation order:** `IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`. Round 2 criteria (`IC-E`, `EC-S`, `EC-N`, `EC-A`) were not applied in Round 1.
- **Publication-year cutoff (`IC-Y >= 2017`):** All 26 records span 2017–2026, so `0` records were excluded under `IC-Y`.
- **Decision rule (no `Unsure`):** Mark `EXCLUDE` when title/abstract/metadata confirm a criterion failure; mark `INCLUDE` (forwarding to full-text screening in `02`) when criteria are met or the abstract lacks sufficient detail to exclude.
- **False-negative audit (`R020`):** During full-text auditing of 11 initially excluded records (`R003, R005, R006, R007, R008, R009, R010, R013, R015, R020, R024`), 10 exclusions were confirmed, whereas `R020` (Gregor et al., IEEE SOSE 2025) revealed that its abstract lacked detail to exclude because the full text performs black-box REST API microservice testing using equivalence class-based selection; it was therefore reclassified as Round 1 `INCLUDE` and evaluated in Round 2.
- **Verbatim evidence verification (`v1_evidence`):** Script-verified — `26/26` `v1_evidence` strings occur verbatim in `title + abstract + venue + year + doi`.
- **Round 1 summary (`01_all_records.csv`):**
  - **INCLUDE: `4`** (`R001`, `R004`, `R020`, `R023`) → forwarded to `02_after_screening_v1.csv`.
  - **EXCLUDE: `22`** (`IC-I`: `11`, `EC-O`: `10`, `IC-P`: `1` [`R015`]).

---

## 5. Round 2 Screening (Full Text) → `02_after_screening_v1.csv` & `03_final_included.csv`

- **Input:** 4 records with `v1_decision = INCLUDE` (`R001`, `R004`, `R020`, `R023`).
- **Full-text retrieval log (Step 5):**
  - `R001` (`10.1109/ICSME55016.2022.00068`): author/open PDF obtained (`5` pp.), saved as `papers/Corradini_2022_RestTestGenFramework.pdf` (2026-12-08).
  - `R004` (`10.1109/ICST46399.2020.00024`): full-text PDF obtained (`11` pp.), saved as `papers/Viglianisi_2020_RESTTESTGEN.pdf` (2026-12-08).
  - `R020` (`10.1109/SOSE67019.2025.00009`): author preprint of IEEE SOSE 2025 paper obtained (`12` pp., `© 2025 IEEE`), saved as `papers/Gregor_2025_TrainTicketBenchmark.pdf` (2026-12-10).
  - `R023` (`10.1109/ICKII58656.2023.10332662`): checked IEEE Xplore (paywalled), Unpaywall (`is_oa=false`), Google Scholar, NTUT repository, CORE, Semantic Scholar, and ResearchGate (*Request full-text PDF* only). Provisionally marked `EXCLUDE | EC-A`.
- **Round 2 summary (`02_after_screening_v1.csv`, verified via NotebookLM + direct PDF inspection):**
  - **INCLUDE: `1`** — **`R020`** (`near_rq = P I`): 12 pp., functional black-box REST API endpoint testing across 37 TrainTicket microservices (pp. 2–4), applying *equivalence class-based selection* with valid and invalid classes (pp. 3–4), with quantitative fault results (51 faults in Tables I–V, Figs. 2–3). Missing `C` and `O`.
  - **EXCLUDE: `3`**: `R001` (`IC-I`), `R004` (`IC-I`), `R023` (`EC-A`, provisional).
- **`03_final_included.csv`:** contains `1` final `INCLUDE` paper (`R020`).

---

## 6. Snowballing → `SNOWBALL/01_all_records.csv`, `SNOWBALL/02_after_screening_v1.csv`, `SNOWBALL/03_final_included.csv`

- **Procedure (per 2026-12-10 guidelines):** Select 1 seed, collect **all** backward references (`snowball-back`) and **all** forward citing papers (`snowball-fwd`) into `SNOWBALL/01_all_records.csv`, and apply the same two-round IC/EC screening. If Seed 1 yields `0` `INCLUDE` studies, select a second seed from the team's shared `INCLUDE` pool and repeat; stop after obtaining results or reaching at most 2 seeds. Both seeds share one `SNOWBALL/01–03` file set, distinguished by `seed` (DOI) and `seed_id` (`R020` or `Bao_R231`).
- **Column schema:** Matches team standard — `SNOWBALL/01` has 18 columns (13 standard + `seed_id` after `seed` + 4 Round 1); `SNOWBALL/02` and `SNOWBALL/03` have 23 columns (+ 5 Round 2).
- **Metadata & abstract sources:** Seed PDF reference list / Crossref, Semantic Scholar Graph API (forward citations and backward references, queried 2026-12-11), OpenAlex API, arXiv API, Universidad de Sevilla idUS repository (`11441/133642`, `11441/165697`), and author PDF (`andrehora.github.io/pub/2024-fse-test-polarity.pdf`).
- **Verbatim evidence verification (`v1_evidence`):** Script-verified — `191/191` `v1_evidence` strings occur verbatim in `title + abstract + venue + year + doi`.

### 6.1. Seed 1 Selection: `R020`
- **Seed 1:** `R020` — *Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket* (Gregor, Skalski, Pretschner, IEEE SOSE 2025, DOI `10.1109/SOSE67019.2025.00009`, `near_rq = P I`).
- **Rationale:** The sole `INCLUDE` paper from the main IEEE Xplore funnel (`03_final_included.csv`), published in 2025 (45 backward references + 2 forward citations on Semantic Scholar as of 2026-12-11).

### 6.2. Seed 1 Results (`R020`)
- **Backward (`snowball-back`):** `45` records (`R027–R071`). **Forward (`snowball-fwd`):** `2` records (`R072–R073`). Total: `47` records.
- **Round 1:** **INCLUDE `2`** (`R032` Ref `[6]` Giamattei 2022 QRS; `R038` Ref `[12]` Smith 2023 SOSE); **EXCLUDE `45`** (`EC-D: 2` [`R033 = R015`, `R037 = R004`], `EC-O: 16`, `IC-T: 11`, `IC-Y: 9`, `IC-P: 4`, `IC-I: 3`).
- **Round 2:** `R038` (read open preprint `arXiv:2306.05895`, 7 pp.) → **`EXCLUDE | IC-P`** (Selenium UI + Gatling load testing); `R032` → **`EXCLUDE | EC-A`** (provisional; IEEE paywalled / IRIS UniNA HTTP 403 / ResearchGate request-only).
- **Seed 1 outcome (`R020`):** **`0` INCLUDE** → triggered the retry rule to select Seed 2 from the team's shared `INCLUDE` pool.

### 6.3. Seed 2 Selection: `Bao_R231` (from team shared `INCLUDE` pool, not yet snowballed)
- **Seed 2:** `Bao_R231` — *RESTest: automated black-box testing of RESTful web APIs* (Alberto Martin-Lopez, Sergio Segura, Antonio Ruiz-Cortés, ACM SIGSOFT ISSTA 2021, DOI `10.1145/3460319.3469082`, `near_rq = P I`).
- **Selection rationale (Step 7 four criteria):**
  1. **Round 2 `INCLUDE`:** Present in `DANG_NHAT_THIEN_BAO/SLR/03_final_included.csv` (`R231`, `v2_decision = INCLUDE`, `near_rq = P I`) and independently included in Thinh's snowballing (`R178`); not yet snowballed by any teammate (Thinh snowballed `R007` and `R001`).
  2. **RQ alignment (`near_rq`):** `P I`, directly introducing the **RESTest** framework tied to RQ `SP27-W4-05`.
  3. **Venue & recency:** Top-tier conference paper (ACM ISSTA 2021) with 25 backward references (Crossref) and 119 forward citations spanning 2021–2026 (including 30 papers from 2026 within the last 12 months).
  4. **Citation count:** `119` citations on Semantic Scholar (`19.8` citations/year), squarely within the recommended **10–200** range in Step 7 (higher than candidate `Bao_R232` at 58 citations / `11.6` citations/year).

### 6.4. Seed 2 Results (`Bao_R231`)
- **Backward (`snowball-back`):** `25` references from Crossref/Semantic Scholar (`R074–R098`).
- **Forward (`snowball-fwd`):** `119` citing papers on Semantic Scholar queried 2026-12-11 (`R099–R217`, including 30 papers from 2026). Total: `144` records.
- **Round 1 (`SNOWBALL/01_all_records.csv`):**
  - **INCLUDE: `8`** — `R088` (Ref `[15]` Ed-douibi 2018 EDOC), `R094` (Ref `[21]` RESTest ICSOC 2020), `R100` (Cite `[2]` HttpMutator TOSEM 2026), `R126` (Cite `[28]` APIDiffer PACMPL 2026), `R141` (Cite `[43]` EmRest FSE 2025), `R157` (Cite `[59]` REST API Functional Tester 2025), `R194` (Cite `[96]` Online Testing ESEC/FSE 2022), `R212` (Cite `[114]` RapiTest Procedia CS 2023).
  - **EXCLUDE: `136`** — `EC-D: 8` (`R084 = R035`, `R086 = R036`, `R098 = R004/R037`, `R101 = R072`, `R118 = R005`, `R121 = R013`, `R170 = R010`, `R207 = R171` duplicate of `arXiv:2402.05102`), `EC-O: 49`, `IC-I: 33`, `IC-T: 31`, `IC-P: 12`, `IC-Y: 2`, `IC-L: 1` (`R214`, Spanish).
- **Round 2 (`SNOWBALL/02_after_screening_v1.csv`):**
  - **INCLUDE: `3`** (all verified directly from full-text open PDFs with exact page citations):
    - **`R094`** (*RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*, ICSOC 2020, `10.1007/978-3-030-65310-1_33`, idUS Sevilla open PDF, 16 pp.) → **`INCLUDE`, `near_rq = P I`**: systematically generates valid (*nominal*, constraint-satisfying) and invalid (*faulty*, parameter/dependency-violating) test suites via IDLReasoner, uncovering 4,278 failures across 6 commercial APIs (Tables 1–3, pp. 3, 7, 11–12).
    - **`R126`** (*When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*, PACMPL / OOPSLA 2026, `10.1145/3798219`, open preprint `arXiv:2603.06029`, 31 pp.) → **`INCLUDE`, `near_rq = P I`**: specification-guided black-box testing of Ethereum RESTful Beacon APIs and JSON-RPC APIs, generating 5 syntactic-invalid (3 violation classes) + 5 syntactic-valid + 10 semantic-valid tests per API, detecting 72 real bugs across 11 Ethereum clients (pp. 111:7, 111:9, 111:14–17, 111:23).
    - **`R194`** (*Online Testing of RESTful APIs: Promises and Challenges*, ESEC/FSE 2022, `10.1145/3540250.3549144`, idUS Sevilla open PDF, 13 pp.) → **`INCLUDE`, `near_rq = P I`**: large-scale black-box online testing study with RESTest across 13 industrial APIs (1.1M tests, 389K failures, 147 confirmed faults in 11 APIs), combining valid (CDG/CD/CBT: 76 faults) and invalid (DP/FD: 81 faults) data generation strategies (pp. 411, 414–416).
  - **EXCLUDE: `5`** (`EC-A`, provisional — all retrieval attempts documented on 2026-12-11): `R088` (IEEE paywalled), `R157` (ACM paywalled), `R100` & `R141` (ACM DL returned HTTP 403 on automated retrieval; no arXiv preprint), `R212` (ScienceDirect & RUN UNL returned HTTP 403 on automated retrieval).
- **Seed 2 outcome (`Bao_R231`):** **`3` INCLUDE** (`R094`, `R126`, `R194`) → **snowballing completed**.

### 6.5. Snowballing Summary Table

| Seed (DOI) | Direction | Total Items | Added to 01 | Round 1 INCLUDE | Full-Text Read (02) | Final Included (03) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| R020 (`10.1109/SOSE67019.2025.00009`) | backward | 45 | 45 | 2 | 2 | 0 |
| R020 (`10.1109/SOSE67019.2025.00009`) | forward | 2 | 2 | 0 | 0 | 0 |
| Bao_R231 (`10.1145/3460319.3469082`) | backward | 25 | 25 | 2 | 2 | 1 |
| Bao_R231 (`10.1145/3460319.3469082`) | forward | 119 | 119 | 6 | 6 | 2 |
| **Total** | | **191** | **191** | **10** | **10** | **3** |

---

## 7. Supplemental Searches for RBL-2 (RQ Validation & GAP) → `gap.md`

### 7.1. Strongest Recent Studies in the Last 12 Months (2025–2026) — Step 2, Job 4
- **Date:** `2026-12-14` (combining forward-citation data queried from Semantic Scholar on `2026-12-11`).
- **Scope & verbatim queries:**
  1. **Layer L2 (Semantic Scholar forward citations of `Bao_R231` `10.1145/3460319.3469082`, 2026-12-11):** `119` citing papers total; filtering to the last 12 months yielded **`30` papers from 2026** and **`22` papers from 2025** (all metadata preserved in `SNOWBALL/01_all_records.csv`, IDs `R099–R160`).
  2. **Supplemental academic web verification (2026-12-14):**
     - Query 1: `"RESTestBench" REST API benchmark arXiv 2026` → confirmed `R119` (`arXiv:2604.25862`, accepted EASE 2026) and repository `https://github.com/casablancahotelsoftware/RESTestBench`.
     - Query 2: `"Black-Box Mutation Testing of Web APIs" TOSEM 2026 Xu Martin-Lopez` → confirmed `R100` (ACM TOSEM 2026, `10.1145/3861082`) and `HttpMutator`.
- **4 strongest 2025–2026 papers identified in the sweep (`R126` included in `gap.md`; `R119`, `R100`, `R141` tracked for team-level synthesis):**
  - `R126` (Ma et al., PACMPL / OOPSLA 2026, `10.1145/3798219`) — *APIDiffer* (individual `INCLUDE`; top venue OOPSLA 2026, specification-guided valid + invalid input generation).
  - `R119` (Kogler et al., `arXiv:2604.25862`, accepted EASE 2026) — *RESTestBench* (excluded in SLR by `IC-T` preprint, but directly defines the RESTestBench benchmark and requirement-based mutation score in our RQ).
  - `R100` (Xu et al., ACM TOSEM 2026, `10.1145/3861082`) — *Black-Box Mutation Testing of Web APIs (HttpMutator)* (top venue TOSEM 2026; closest work on black-box mutation testing for Web APIs).
  - `R141` (Xu et al., Proc. ACM Softw. Eng. / FSE 2025, `10.1145/3728964`) — *EmRest* (top venue FSE 2025; performs an explicit ablation separating valid testing from *Exceptional Testing*).
- **Rationale for not selecting other 2026 papers as nearest competitors:** `R101` (*RESTberus*, microservice trace benchmark without EP input design), `R112` (*APIPilot*, LLM dependency-inference preprint), `R114` (*RESTOR*, RL-based oracle/assertion generation), `R115` (*BackendForge*, backend code-generation benchmark), `R117` (*BACScout*, broken access control security testing), and `R118` (`R005`, industrial tool adoption experience report).

### 7.2. Negative-Result Check ("Why Is This Gap Still Open?") — Step 2
- **Date:** `2026-12-14`
- **Verbatim query:** `"equivalence partitioning" "REST API" ("negative result" OR "did not improve" OR "no improvement" OR "mutation score")`
- **Source:** General academic web search.
- **Outcome:** No published study was found reporting a negative result that adding invalid equivalence classes to EP fails to improve requirement-based mutation score on REST APIs. The closest negative evidence pertains only to combinatorial $t$-wise interaction depth (beyond 1-wise) yielding diminishing mutation-score returns once core input partitions are covered. Logged in `gap.md` Section 2.
