# IEEE Xplore search

26 collected (from B2); 0 duplicates removed by DOI or normalized title + year; 26 retained. Potential conference/extension relationship between R001 (ICSME 2022) and R004 (ICST 2020) flagged for full-text check in Round 2.

Initial RQ String A pilot on IEEE Xplore Command Search (All Metadata): 0 hits (quoted); 10 hits when quotes were removed (9 Conferences, 1 Standards — not exported to preserve exact-phrase Boolean rules). Expanded queries tested in Command Search (All Metadata): B1 = 2 hits, B2 = 26 hits (exported to `01_all_records.csv`), B3 = 16 hits (15 Conferences, 1 Book — pilot check only, not exported).

## String A (RQ baseline, 3 blocks: P AND I AND O)
- Date: 2026-12-07T16:38:00+07:00
- Hits: 0
- Collected: 0
- Scope: Command Search (All Metadata)
- Limit: None
- Reason: Too narrow (0 hits); dropped O block and expanded plurals/synonyms per RBL-1 Step 2.
- Query: (("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection"))

## B1 (2 blocks: P AND I, O dropped)
- Date: 2026-12-07T17:15:00+07:00
- Hits: 2
- Collected: 0
- Scope: Command Search (All Metadata)
- Limit: None
- Reason: Still < 20 hits (2 Conferences); superseded by B2 with plural/synonym expansion.
- Query: (("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation"))

## B2 (2 blocks: P AND I, expanded synonyms — exported)
- Date: 2026-12-07T16:47:44+07:00
- Hits: 26
- Collected: 26
- Scope: Command Search (All Metadata)
- Limit: None (26/26 Conferences; exported via Export -> Results -> CSV)
- Reason: Selected for `01_all_records.csv` (> 20 hits, all peer-reviewed conferences, captures key baseline papers such as RestTestGen, DeepREST, KAT).
- Query: (("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI" OR "Swagger") AND ("equivalence partitioning" OR "equivalence class" OR "equivalence classes" OR "invalid input" OR "invalid inputs" OR "black-box testing" OR "black-box test generation" OR "black-box test" OR "negative testing"))

## B3 (3 blocks: P AND I AND O, expanded synonyms — pilot check)
- Date: 2026-12-07T17:16:00+07:00
- Hits: 16
- Collected: 0
- Scope: Command Search (All Metadata)
- Limit: None (15 Conferences, 1 Book)
- Reason: Coverage check with 3 blocks (< 20 hits); not merged into `01_all_records.csv`.
- Query: (("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI") AND ("test case generation" OR "test generation" OR "automated testing" OR "black-box testing" OR "equivalence partitioning" OR "invalid input") AND ("mutation score" OR "mutation testing" OR "fault detection" OR "bug detection"))

Missing doi after deduplication: 1 (R008 — no DOI in IEEE export; IEEE URL retained, deduplicated by normalized title + year)
Missing abstract after deduplication: 0
Missing year after deduplication: 0

Round 1 (re-screened on 2026-12-09 against updated README.md Section 8.2; audited on 2026-12-10): NotebookLM-assisted screening + human verification; 22 EXCLUDE (10 EC-O, 1 IC-P [R015], 11 IC-I), 3 Unsure (IC-I?: R001, R004; IC-P?: R020), 1 INCLUDE (R023). Note: IC-Y (>= 2017) is listed as proposed pending supervisor approval; all 26 records are from 2017–2026, so 0 records were excluded under IC-Y. Security-testing studies (R006, R012, R019) were evaluated past EC-O/IC-P per Section 8.2 and excluded under IC-I. During an instructor-requested full-text audit of 11 initially excluded records (R003, R005, R006, R007, R008, R009, R010, R013, R015, R020, R024), 10 were confirmed EXCLUDE while R020 was found to be a Round 1 false negative (its abstract omitted REST API and equivalence-class details) and was promoted to Unsure (`IC-P?`) for formal Round 2 assessment. Proceeding to full-text retrieval and Round 2 screening for R001, R004, R020, and R023 (4 records).

## Full-text retrieval log (Step 5)
- R001 (DOI: 10.1109/ICSME55016.2022.00068): Unpaywall not found -> retrieved author/open PDF (5 pp.), saved as `papers/Corradini_2022_RestTestGenFramework.pdf` (2026-12-08).
- R004 (DOI: 10.1109/ICST46399.2020.00024): Unpaywall/UniVr direct URL failed -> retrieved full-text PDF (11 pp.), saved as `papers/Viglianisi_2020_RESTTESTGEN.pdf` (2026-12-08).
- R020 (DOI: 10.1109/SOSE67019.2025.00009): Retrieved author preprint PDF of published IEEE SOSE 2025 paper (12 pp., `© 2025 IEEE`), saved as `papers/Gregor_2025_TrainTicketBenchmark.pdf` (2026-12-10).
- R023 (DOI: 10.1109/ICKII58656.2023.10332662): Checked Unpaywall, Google Scholar, NTUT repository, CORE, Semantic Scholar, ResearchGate (paywalled/request-only); pending full-text copy / author request (2026-12-08).

Round 2 (in progress in `03_final_included.csv`, verified 2026-12-09/10 with NotebookLM + manual full-text check): 4 full texts sought (R001, R004, R020, R023); 3 retrieved and assessed, 1 pending retrieval.
- R001 (5 pp., Table I) -> EXCLUDE (`IC-I`: dictionary/random providers + 3 mutation operators, no EP/input-space partitioning).
- R004 (11 pp., Tables I–III) -> EXCLUDE (`IC-I`: probabilistic response dictionary/random schema generation + fuzzing + 3 mutation operators, no EP/input-space partitioning).
- R020 (12 pp., Tables I–V, Figs. 2–3) -> **INCLUDE** (`near_rq = P I`: functional black-box component & integration test suites on 37 TrainTicket REST API microservices using equivalence-class-based selection with valid/invalid classes and defect-based selection; empirical fault analysis of 51 faults across Happy Path, Edge Case, and Syntactic tests).
- R023 -> Unsure (`EC-A?`: awaiting full-text PDF before Day 4 deadline).
