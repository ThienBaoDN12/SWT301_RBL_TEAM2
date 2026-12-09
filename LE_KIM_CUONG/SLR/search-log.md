# Search and Screening Log (SLR)

## 1. Database Search Protocol

- **Database**: Google Scholar
- **Search Scope**: Title, Abstract, Keywords
- **Date Executed**: 2026-12-08
- **Primary Search Query**:
  ```text
  ("REST API" OR "RESTful API" OR "web API" OR "RESTestBench" OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence classes" OR "invalid input" OR "negative testing") AND ("requirement-based mutation testing" OR "requirement-based mutation score" OR "specification-based mutation testing" OR "mutation score" OR "mutation testing")
  ```
- **Raw Records Identified**: 200
- **Collected Records**: 194 (after removing 6 duplicates)

---

## 2. Metadata Completion & Enrichment Log

Metadata enrichment was conducted using OpenAlex API to recover missing abstracts and author details:
- **Missing DOI count**: 146 / 194
- **Missing Abstract count (Original)**: 108 / 194
- **Recovered Abstracts**: 86 records with full abstract text retained
- **Missing Year count**: 11
- **Missing Authors count**: 0 (100% complete)

---

## 3. Deduplication Log (`EC-D`)

Per Section 8.5 of `README.md`, duplicates were identified via title normalized strings, author lists, and publication year matching:

| Primary Record ID | Duplicate Record ID | Title | Reason for Removal |
| :--- | :--- | :--- | :--- |
| `R003` | `R143` | *FuzzTheREST: an intelligent automated black-box RESTful API fuzzer* | Duplicate entry in Google Scholar results (`EC-D`) |
| `R014` | `R015` | *Automated Test Data and Test Oracle Generation for REST APIs* | Duplicate entry in Google Scholar results (`EC-D`) |
| `R082` | `R096` | *Deep Learning-Based Prediction of Test Input Validity for RESTful APIs* | Duplicate entry in Google Scholar results (`EC-D`) |
| `R116` | `R158` | *Ant Bee Colony for Automated black-box testing of RESTful API* | Duplicate entry in Google Scholar results (`EC-D`) |
| `R180` | `R198` | *REST API to GraphQL for OpenTOSCA* | Duplicate entry in Google Scholar results (`EC-D`) |
| `R024` | `R030` | *Web API Fragility: How Robust is Your Web API Client* | Duplicate entry in Google Scholar results (`EC-D`) |

- **Pre-deduplication Total**: 200
- **Post-deduplication Total (`01_all_records.csv`)**: 194

---

## 4. Round 1 Title and Abstract Screening Summary

Screening was conducted strictly following the evaluation sequence specified in Section 8.6 of `README.md`:
$$\text{IC-Y} \longrightarrow \text{IC-L} \longrightarrow \text{IC-T} \longrightarrow \text{EC-O} \longrightarrow \text{IC-P} \longrightarrow \text{IC-I}$$

### 📊 Screening Decisions Summary
- **`INCLUDE`**: 63 records
- **`EXCLUDE`**: 131 records
- **`Unsure`**: 0 records
- **Total Round 1 Screened**: 194 records
- **Proceeding to Round 2 (`INCLUDE` + `Unsure`)**: 63 records

### 📋 Primary Exclusion Reasons Breakdown (`v1_reason`)
- **`IC-T`** (Non-peer-reviewed venue / Preprint / Thesis / Missing venue): 88 records
- **`IC-P`** (Not REST/Web/GraphQL API testing): 27 records
- **`IC-Y`** (Publication year prior to 2020): 21 records
- **`EC-O`** (Out-of-scope domain): 13 records
- **`IC-L`** (Non-English language): 4 records
- **`IC-I`** (No automated test case generation / fuzzing intervention): 3 records
- **`IC-Y?`** (Unsure due to unverified publication year): 0 record

---

## 5. Sanity Check & Traceability Audit

$$\text{Total Deduplicated Records} = N_{\text{INCLUDE}} + N_{\text{EXCLUDE}} + N_{\text{Unsure}} = 63 + 131 + 0 = 194$$
$$\text{Round 2 Full-Text Candidates} = N_{\text{INCLUDE}} + N_{\text{Unsure}} = 63 + 0 = 63$$

All records retain stable identifiers (`R001` - `R194`) across `01_all_records.csv` and `02_after_screening_v1.csv`.
