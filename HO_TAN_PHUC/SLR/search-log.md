# Systematic Literature Review Search & Screening Log

## 1. Primary Database Search Details
- **Database**: Google Scholar (`database = Scholar`)
- **Source Type**: `search`
- **Retrieval Date**: 2026-12-08T07:55:18.062Z
- **Search Query**:
  ```text
  ("REST API" OR "web API" OR RESTestBench OR "OpenAPI")
AND
("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation")
AND
("mutation score" OR "mutation testing" OR "fault detection")
  ```
- **Total Hits / Records Collected**: 200

## 2. Metadata Quality & Completeness Audit
- **Total Collected Records**: 200
- **Missing DOIs**: 154 / 200 (77.0%)
- **Missing Abstracts**: 200 / 200 (100.0%)
- **Missing Publication Years**: 20 / 200 (10.0%)

> ⚠️ **WARNING (CRITICAL METADATA ALERT)**:
> Abstract completeness is **0.0%** (100.0% missing). Per PRISMA protocol Section 8.4, because missing abstracts exceed 50%, metadata enrichment via publisher API / Crossref / Unpaywall is strongly recommended prior to Round 2 full-text screening.

## 3. Deduplication Log (EC-D)
- **Total Records Before Deduplication**: 200
- **Total Duplicate Records Removed (`EC-D`)**: 6
- **Total Unique Records Retained (`01_all_records.csv`)**: 194

### Mapping of Removed Duplicate Records:
| Removed Record ID | Retained Record ID | Removal Reason | Evidence / Match Basis |
| :--- | :--- | :--- | :--- |
| **R004** | **R003** | `EC-D` | Duplicate title / book chapter version of R003 |
| **R024** | **R011** | `EC-D` | Duplicate title / bitstream of R011 |
| **R123** | **R118** | `EC-D` | Duplicate institutional report record of R118 |
| **R130** | **R129** | `EC-D` | Duplicate thesis title of R129 |
| **R167** | **R154** | `EC-D` | Duplicate title (JepREST 2.0) of R154 |
| **R168** | **R152** | `EC-D` | Duplicate thesis title of R152 |

## 4. Screening Round 1 Summary (`02_after_screening_v1.csv`)
- **Total Screened Records**: 194
- **Evaluation Order**: `IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`
- **Decision Breakdown**:
  - `INCLUDE`: 37 records
  - `EXCLUDE`: 156 records
  - `Unsure`: 1 record (`R139` — missing publication year)
- **Total Records Proceeding to Round 2**: **38** (`INCLUDE` + `Unsure`)

### Exclusion Reasons Breakdown (`EXCLUDE`):
- `IC-T` (Non-peer-reviewed / Thesis / Unpublished Preprint): 63
- `IC-P` (Out of population — non-API domain): 51
- `IC-Y` (Publication year prior to 2020): 21
- `EC-O` (Out-of-scope task): 15
- `IC-I` (Out of intervention — no test generation/fuzzing): 3
- `IC-L` (Non-English language): 3

## 5. File Deliverables Verification
1. `DANG_NHAT_THIEN_BAO/SLR/01_all_records.csv` (194 rows, 13 standard columns)
2. `DANG_NHAT_THIEN_BAO/SLR/02_after_screening_v1.csv` (194 rows, 15 standard columns)
3. `DANG_NHAT_THIEN_BAO/SLR/search-log.md` (Complete search execution & audit log)
