# OpenAlex Search & Screening Log — SP27-W4-05 (Dang Nhat Thien Bao)

## 1. Pilot & Expanded Search Queries (OpenAlex)

- **Raw collected records (`XX`):** 300 (6 expanded queries A2–F2, 50 most relevant records collected per query).
- **Initial deduplication (DOI / OpenAlex ID):** 69 duplicates removed; 231 unique records remained before full-text availability verification.
- **Full-text availability & secondary deduplication (`YY`):** 162 records without retrievable full text (and secondary title/author/year duplicates) were excluded, retaining **69 records with verified full text** in root `01_all_records.csv` (`source = search`).

Initial A–F title/abstract pilot: 0,0,0,0,2,0 hits (user screenshot); exact timestamps unavailable. Expanded queries: broad search, not title/abstract only; 50 most relevant per query.

### A2
- Date: 2026-12-07T08:45:05.286556+00:00
- Hits: 496
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("REST API" OR "RESTful API" OR "RESTful web services") AND ("equivalence partitioning" OR "equivalence class" OR "input domain partitioning")

### B2
- Date: 2026-12-07T08:45:07.499542+00:00
- Hits: 3239
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("REST API" OR "RESTful API" OR "web API") AND ("negative testing" OR "invalid input" OR "constraint violation" OR "input validation")

### C2
- Date: 2026-12-07T08:45:09.437881+00:00
- Hits: 2178
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("REST API" OR "RESTful API" OR "OpenAPI") AND ("mutation testing" OR "mutation score" OR "fault detection" OR "mutation analysis")

### D2
- Date: 2026-12-07T08:45:11.584652+00:00
- Hits: 628
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("REST API" OR "RESTful API" OR "OpenAPI") AND ("automated testing" OR "test generation" OR "black-box testing") AND ("fault detection" OR "test effectiveness" OR "mutation testing")

### E2
- Date: 2026-12-07T08:45:13.741392+00:00
- Hits: 1187
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("REST API" OR "RESTful API" OR "OpenAPI") AND ("constraint-based testing" OR "test case generation" OR "input generation" OR "specification-based testing")

### F2
- Date: 2026-12-07T08:45:15.821185+00:00
- Hits: 1635
- Collected: 50
- Scope: Broad search
- Limit: 50
- Query: ("equivalence partitioning" OR "equivalence classes" OR "input domain partitioning") AND ("mutation testing" OR "mutation score" OR "fault detection" OR "test effectiveness")

---

## 2. Metadata Completeness & Full-Text Baseline (`YY = 69`)

- **Retained search records (`source = search` in `01_all_records.csv`):** 69 (only records with verified downloadable/accessible full text were retained).
- **Missing DOI after deduplication & full-text filter:** 0 / 69
- **Missing abstract after deduplication & full-text filter:** 2 / 69
- **Missing year after deduplication & full-text filter:** 0 / 69

---

## 3. Primary Search Screening Summary (`source = search`)

- **Screening rule:** Binary decision (`INCLUDE` / `EXCLUDE` only; any uncertain records at Round 1 are resolved directly as `EXCLUDE`).
- **Round 1 (`01_all_records.csv`):** 69 screened $\rightarrow$ **45 `EXCLUDE`** (`IC-L`: 23, `EC-O`: 10, `IC-P`: 8, `IC-T`: 3, `EC-N`: 1), **24 `INCLUDE`** (`WW = 24`).
- **Round 2 (`02_after_screening_v1.csv` $\rightarrow$ `03_final_included.csv`):** 24 full-text assessed $\rightarrow$ **20 `EXCLUDE`** (`IC-I`: 20), **4 `INCLUDE`** (`UU = 4`: `R049`, `R122`, `R153`, `R176`).

---

## 4. Snowballing Log (1 Turn — OpenAlex API)

- **Selected Seed:** `R176` — *KAT: Dependency-Aware Automated API Testing with Large Language Models* (ICST 2024, DOI: `10.1109/icst60714.2024.00017`)
- **Selection Rationale:**
  1. Verified `INCLUDE` in Round 2 (`03_final_included.csv`).
  2. Highest PICO relevance overlap (`near_rq = P I`, 2/4 elements).
  3. Published in 2024 (within 2024–2026, supporting forward citations) with **36 citations** (within the 10–200 benchmark range).
  4. Tie-breaker among `P I` papers (`R176`, `R049`, `R153`): highest citation velocity ($36 / (2026 - 2024 + 1) = 12.0$ citations/year).
- **Extraction Method:** OpenAlex API (`referenced_works` for backward snowballing; `cites` filtered by `publication_year >= 2017` per `IC-Y` for forward snowballing). All candidate records retained in `SNOWBALL/01_all_records.csv` (`R228`–`R252`) have accessible full text via Open Access or institutional publisher access.

| Seed (DOI) | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `10.1109/icst60714.2024.00017` | 1 | lùi | 38 (36 mới, 2 trùng `EC-D`) | 16 | 4 |
| `10.1109/icst60714.2024.00017` | 1 | tiến | 36 (33 mới, 3 trùng `EC-D`) | 9 | 1 |

- **Snowballing Screening Summary (`R228`–`R252`, `SS = 25`):**
  - **Round 1 (`SNOWBALL/01_all_records.csv`):** 19 `EXCLUDE` (`IC-I`: 12, `IC-T`: 3, `IC-P`: 2, `EC-O`: 2; all `Unsure` candidates resolved directly to `EXCLUDE`), **6 `INCLUDE`** (`R230`, `R231`, `R232`, `R235`, `R240`, `R246`) $\rightarrow$ **6** proceeding to Round 2 (`S2 = 6`).
  - **Round 2 (`SNOWBALL/02_after_screening_v1.csv` $\rightarrow$ `03_final_included.csv`):** 1 `EXCLUDE` (`R240`: `EC-N`), **5 `INCLUDE`** (`KK = 5`: `R230`, `R231`, `R232`, `R235` from backward; `R246` from forward).

---

## 5. Final Combined Totals

- **Total records across primary & snowball sets:** 94 (`69` in root `01_all_records.csv` + `25` in `SNOWBALL/01_all_records.csv`; missing DOI: 0, missing abstract: 3, missing year: 0).
- **Total final included studies (`03_final_included.csv`):** **9** (`UU + KK = 4 + 5 = 9`).
