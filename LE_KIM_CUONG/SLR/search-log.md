# Search & Screening Log

## 1. Primary Database Search Details

- **Database**: Google Scholar
- **Search Date**: 2026-12-08
- **Search Scope**: Title, Abstract, Keywords
- **Applied Filters**: Publication Year >= 2020, English Only
- **Search Query Structure**: Approved 3-Block P/I/O Search String
- **Actual Search Query**:
  `("REST API" OR "RESTful API" OR "web API" OR "RESTestBench" OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence classes" OR "invalid input" OR "negative testing") AND ("requirement-based mutation testing" OR "requirement-based mutation score" OR "specification-based mutation testing" OR "mutation score" OR "mutation testing")`
- **Hit Count (Total Found)**: 200
- **Collected Count (Total Downloaded)**: 200

## 2. Metadata Enrichment & Completeness

Metadata was enriched using the **OpenAlex API** based on DOIs and Titles to obtain full abstracts and complete author lists.

- **Missing DOI**: 151 / 200 (75.5%)
- **Missing Abstract (Before Enrichment)**: 200 / 200 (100.0%)
- **Missing Abstract (After OpenAlex Enrichment)**: 113 / 200 (56.5%)
- **Missing Year**: 13 / 200 (6.5%)
- **Missing Authors**: 0 / 200 (0.0% — complete author names restored)

## 3. Deduplication Log (`EC-D`)

- **Total Records Before Deduplication**: 200
- **Total Duplicate Records Removed (`EC-D`)**: 6
- **Total Unique Records Remaining (`01_all_records.csv`)**: 194

### Removed Duplicate Records Mapping
| Record ID | Title | Duplicate Of | Reason (`EC-D`) |
| :--- | :--- | :---: | :--- |
| **R015** | Automated Test Data and Test Oracle Generation for REST APIs | **R014** | Exact title match and identical author metadata |
| **R096** | Deep Learning-Based Prediction of Test Input Validity for RESTful APIs | **R082** | Exact title match, retained R082 with complete IEEE venue |
| **R143** | FuzzTheREST: an intelligent automated black-box RESTful API fuzzer | **R003** | Exact title match, retained published conference paper |
| **R158** | Ant Bee Colony for Automated black-box testing of RESTful API | **R116** | Duplicate entry of Artificial Bee Colony REST API testing study |
| **R180** | Transformation of REST API to GraphQL for OpenTOSCA | **R198** | Duplicate university repository thesis entry |
| **R198** | REST API to GraphQL for OpenTOSCA | **R180** | Duplicate server link entry |

## 4. Round 1 Screening Summary (`02_after_screening_v1.csv`)

Screening was conducted on all 194 deduplicated records in strict evaluation order:
`IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`

- **Total Deduplicated Records Screened**: 194
- **`INCLUDE`**: 55
- **`EXCLUDE`**: 138
- **`Unsure`**: 1 (`IC-Y?`)
- **Total Moving to Round 2 (`INCLUDE` + `Unsure`)**: 56

### Breakdown of Exclusion Reasons (`EXCLUDE`)
| Code | Primary Exclusion Reason | Count |
| :---: | :--- | :---: |
| **`IC-T`** | Non-peer-reviewed venue (unrefereed preprints, theses, missing venue) | **78** |
| **`IC-P`** | Out of problem scope (non-REST/Web/GraphQL API testing) | **19** |
| **`IC-Y`** | Publication year prior to 2020 | **18** |
| **`IC-I`** | No automated test generation, fuzzing, or mutation testing technique | **13** |
| **`EC-O`** | Out-of-scope domain (smart contracts, mobile, IoT, bioinformatics) | **8** |
| **`IC-L`** | Non-English publication language | **3** |
| **`IC-Y?`** | Missing publication year (`Unsure`) | **1** |
| **Total** | | **139** |

## 5. Audit & Sanity Check Formula

$$\text{Total Deduplicated} = N_{\text{INCLUDE}} + N_{\text{EXCLUDE}} + N_{\text{Unsure}} = 55 + 138 + 1 = 194$$
$$\text{Input to Round 2} = N_{\text{INCLUDE}} + N_{\text{Unsure}} = 55 + 1 = 56$$
