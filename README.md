# Software Testing Research Project

## 1. Project Overview

This academic research project focuses on software testing and follows the Research-Based Learning (RBL) methodology. The project aims to conduct a systematic literature review (SLR), formulate and validate research questions (RQs), design experiments, analyze empirical results, and produce a research paper.

## 2. Team Members

| No. | Full Name | Student ID | Role |
|---|---|---|---|
| 1 | Dang Nhat Thien Bao | SE200031 | Team Leader |
| 2 | Le Kim Cuong | SE200933 | Member |
| 3 | Ho Tan Phuc | SE196705 | Member |
| 4 | Tuong Minh Huan | SE194409 | Member |
| 5 | Nguyen Truong Thinh | SE194340 | Member |

## 3. Repository Structure

```text
team-repository/
├── README.md
├── member-name/
│   └── SLR/
│       ├── papers/
│       ├── search-log.md
│       ├── 01_all_records.csv
│       ├── 02_after_screening_v1.csv
│       ├── 03_final_included.csv
│       ├── prisma-flow.md
│       ├── evidence-table.md
│       ├── crosscheck.md
│       └── rq-check.md
├── team-synthesis/
│   ├── ie_criteria.md
│   ├── review-protocol.md
│   ├── authorship.md
│   ├── evidence-table-merged.md
│   ├── prisma-team.md
│   ├── rq-evidence-map.md
│   ├── rq-validation.md
│   └── proposal.md
├── data/
│   ├── raw/
│   │   └── README.md
│   ├── pilot_sample.csv
│   ├── pilot_ground_truth.csv
│   └── full_ground_truth.csv
├── scripts/
│   ├── test_api.py
│   ├── run_experiment.py
│   └── compute_metric.py
├── results/
│   ├── pilot_llm_output.csv
│   ├── pilot_api_log.txt
│   ├── pilot_analysis.ipynb
│   ├── full_llm_output.csv
│   ├── full_api_log.txt
│   ├── full_analysis.ipynb
│   └── summary.csv
├── figures/
│   ├── fig1_distribution.png
│   └── fig2_comparison.png
├── paper/
│   ├── main.tex
│   ├── references.bib
│   ├── sections/
│   ├── figures/
│   ├── output/paper_final.pdf
│   └── quality/ai_check_log.md
├── presentation/
│   ├── slides_proposal.pptx
│   ├── slides_proposal.pdf
│   ├── slides_final.pptx
│   └── slides_final.pdf
└── notes.md
```

This tree represents the planned deliverables. Each member maintains a separate directory using their real name without spaces or diacritics. Do not create fabricated results to fill incomplete deliverables. Figures must be at least 300 DPI. The raw dataset must remain unchanged and its README must document its source and license.

## 4. Research Roadmap

- [ ] RBL-1: Systematic Literature Review (SLR)
- [ ] RBL-2: Research Question Validation
- [ ] RBL-3: Research Proposal
- [ ] RBL-4: Experiment and Data Analysis
- [ ] RBL-5: Research Paper and Final Presentation

## 5. Git Workflow

All team members work directly on the `main` branch, subject to the team's repository permissions.

### Initial Setup

```bash
git clone <repository-url>
cd <repository-name>
code .
```

Create a personal directory named `YourFullName/SLR/`.

### Daily Workflow

1. Run `git pull origin main` before starting work.
2. Create or modify assigned files.
3. Run `git status` to inspect changes.
4. Stage only the intended files.
5. Commit with a meaningful message.
6. Push changes to GitHub.

```bash
git pull origin main
# Work on your assigned files.
git status
git add YourFullName/SLR/
git commit -m "docs(slr): update screening results"
git push origin main
```

If a push is rejected because the remote branch has new commits, integrate the changes with `git pull origin main`, resolve any conflicts carefully, and push again. Never force push.

## 6. Team Guidelines

- Always pull the latest changes before starting work.
- Follow the agreed repository structure and file naming conventions.
- Do not modify or delete another member's files without permission.
- Write clear and meaningful commit messages.
- Do not commit API keys, passwords, credentials, or sensitive information.
- Do not modify original datasets in `data/raw/`.
- Do not fabricate research data, experimental results, or references.
- Do not use force push.
- Communicate with affected members when resolving merge conflicts.
- Document significant research decisions, technical changes, and errors in the appropriate logs.

## 7. Research Integrity

All research activities must follow academic integrity principles. Search strategies, screening decisions, experimental procedures, and findings must be documented for transparency, reproducibility, and traceability. AI-assisted outputs must be verified by human reviewers before acceptance. Record limitations accurately and do not describe a limited pilot search as exhaustive.

## 8. Inclusion and Exclusion Criteria (IC/EC)

All members must apply the approved criteria consistently. The authoritative RQ-specific criteria and their justification belong in `team-synthesis/ie_criteria.md`; the agreed protocol belongs in `team-synthesis/review-protocol.md`.

### 8.1. Fixed Inclusion Criteria

| Code | Criterion | Operational definition |
|---|---|---|
| IC-L | Language | The main text must be written in English. Do not infer language from author names, affiliations, or country. If language is uncertain, verify it rather than excluding on assumption. |
| IC-T | Publication type | An individual paper published in an academic conference or journal. Exclude standalone theses, blogs, unpublished preprints, datasets, replication packages, software artifacts, and complete proceedings volumes containing multiple papers. Individual conference papers remain eligible; verify the published version when metadata is ambiguous. |
| IC-E | Quantitative evidence | At least one numerical empirical result in a table or figure. Relevant examples include requirement-based mutation score, conventional mutation score, killed mutants, fault detection, coverage, test effectiveness, test-suite size, and execution cost. Apply only during full-text screening. |

### 8.2. Project-Specific Criteria — SP27-W4-05

**Research title:** Invalid equivalence classes and requirement-based mutation score on RESTestBench

**Research question:** On a 20-requirement subset of RESTestBench, does adding invalid equivalence classes to equivalence partitioning (EP) yield a higher requirement-based mutation score than EP using valid classes only?

| PICOS | Definition |
|---|---|
| P | Black-box REST API test generation from requirements, OpenAPI specifications, and parameter constraints. |
| I | Equivalence partitioning with valid and invalid input classes, selecting one representative per class using a script. |
| C | Valid-only equivalence partitioning using the same script and specifications. |
| O | Requirement-based mutation score calculated by RESTestBench. |
| S | Paired experiment on 20 requirements; five repetitions with different random seeds and a two-sided Wilcoxon signed-rank test. |

| Code | Criterion | Operational definition |
|---|---|---|
| IC-Y | Publication year | Published in or after 2017 (proposed cutoff, pending supervisor approval), to focus on modern specification-based REST API testing. Record the approved year and justification before formal screening. Do not apply an unapproved cutoff. |
| IC-P | Population and task | Studies black-box test-case design, generation, selection, or evaluation at REST API level, including OpenAPI-, requirement-, and parameter-constraint-based testing. Hybrid methods qualify if they include a relevant black-box REST API component. Exclude studies confined to unit-level, UI, GraphQL, SOAP, or RPC testing without a relevant REST API component. |
| IC-I | Intervention | Uses equivalence partitioning (EP/ECP), input domain or input space partitioning, or a demonstrably equivalent mechanism that systematically divides input values into classes and selects test values from them. Valid-only and invalid-class approaches are eligible, including EP combined with boundary value analysis. Constraint-based or negative testing qualifies only when the underlying partitioning mechanism is established. Random testing, fuzzing, mutation testing, or LLM-based generation alone does not establish eligibility. If the mechanism is unclear, mark Unsure (IC-I?) rather than automatically excluding. |
| EC-O | Out-of-scope task | Exclude API implementation or backend development without an API-testing contribution; debugging, fault localization, program repair, or code generation rather than test generation; performance optimization or security exploitation without relevant REST API test design or evaluation; and unrelated testing tasks. Security or performance contexts alone are not grounds for exclusion if IC-P and IC-I are met. |

The exact RESTestBench benchmark, 20-requirement subset, valid-only comparator, five repetitions, script-only implementation, and statistical test are features of the proposed experiment, not mandatory SLR eligibility criteria. AI-assisted methods are eligible if they meet IC-P and IC-I. Do not require every included study to report the exact requirement-based mutation score or match all four PICO components.

**Operational examples (assuming preceding criteria are satisfied):**

| Study description | Round 1 decision | Primary reason |
|---|---|---|
| REST API testing using valid and invalid equivalence classes | INCLUDE | |
| REST API test generation combining EP and boundary value analysis | INCLUDE | |
| Constraint-based REST API testing with unclear input partitioning | Unsure | IC-I? |
| REST API fuzzing with confirmed random generation and no partitioning | EXCLUDE | IC-I |
| Equivalence partitioning for unit tests only, without REST API testing | EXCLUDE | IC-P |
| REST API development without a testing contribution | EXCLUDE | EC-O |
| Relevant study available only as a confirmed unpublished thesis | EXCLUDE | IC-T |

These operational definitions are specific to SP27-W4-05. Members with other RQs must use their own approved IC-Y, IC-P, IC-I, and EC-O definitions while retaining the fixed criteria and common screening procedure. Record approved definitions in the team criteria file. Because an initial pilot screening has already been performed, retain its results, document this protocol revision, confirm the cutoff, and re-screen consistently before finalizing eligibility.

### 8.3. Fixed Exclusion Criteria

| Code | Criterion | Operational definition |
|---|---|---|
| EC-D | Duplicate study | Same normalized DOI, matching normalized title, authors and year, or confirmed versions of the same study. Keep the more complete or officially published record; prefer the extended journal version over its conference predecessor. Handle in deduplication only. |
| EC-A | Full text unavailable | Full text remains unavailable after the required authorized retrieval attempts and deadline have been documented. Missing PDF URL or publisher authentication alone is insufficient. |
| EC-S | Short paper | The paper is shorter than four pages, including short abstracts or posters. Verify actual page count during full-text screening. |
| EC-N | No empirical experiment | No empirical evaluation is reported, such as a vision paper, tutorial or unevaluated conceptual proposal. Verify from full text. |

### 8.4. Search and Record Preparation

- Record the exact search string, database, search scope, filters, date, hit count, actual collected count, and reasons for modifications in `search-log.md`.
- Use the approved P/I/O search structure; record any approved four-block or exploratory variants.
- Assign stable record IDs (R001, R002, etc.) before deduplication.
- Normalize DOI values by removing the DOI URL prefix.
- Count missing DOI, abstract, and year values. Retrieve missing metadata where possible; never fabricate it.
- If more than half the abstracts are missing, obtain them through an appropriate export or metadata API before screening.
- Reference papers supplied with the RQ must pass both screening rounds.
- AI discovery tools may help evaluate search coverage but do not replace the designated databases or count as database-search records.

The standardized CSV fields are:

```text
record_id,database,source,title,year,doi,abstract,authors,venue,url,query,retrieved_date,seed
```

Use `search` for ordinary database records and leave `seed` empty. For snowballing records, use `snowball-back` or `snowball-fwd` and record the originating paper's DOI in `seed`. Preserve these fields and stable IDs in later screening files.

### 8.5. Deduplication

- Identify duplicates by normalized DOI or matching normalized title, authors, and publication year.
- Do not treat missing DOIs as duplicate identifiers.
- Retain the record with more complete metadata.
- For confirmed conference and extended journal versions of the same study, retain the journal version.
- Log removed duplicate records under EC-D and preserve a mapping to retained records.
- Record counts before and after deduplication in `search-log.md`.
- Use the deduplicated records in `01_all_records.csv`.

### 8.6. Round 1 — Title and Abstract Screening

Evaluate titles, abstracts, and metadata in this order:

`IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`

Do not apply IC-E, EC-S, EC-N, or EC-A during Round 1. EC-D is handled during deduplication.

Preserve all records and original columns in `02_after_screening_v1.csv` and append:

- `v1_decision`
- `v1_reason`

A missing abstract alone is not grounds for exclusion. If the method, experiment, dataset, or metric is unclear and no failure is established, mark the record Unsure.

### 8.7. Full-Text Retrieval

Retrieve full text for Round 1 INCLUDE and Unsure records using publisher access, institutional access, Unpaywall, legitimate repositories, authorized preprints, or author-provided copies. Store permitted copies in `papers/` using `Author_Year_Keyword.pdf`.

Document retrieval methods, dates, and outcomes in `search-log.md`. A publisher login or missing PDF link alone does not justify EC-A. Apply EC-A only when the required authorized retrieval efforts and deadline are documented. Record the version actually read and cite the published DOI when applicable. Do not upload PDFs without permission to share them.

### 8.8. Round 2 — Full-Text Screening

Only Round 1 INCLUDE and Unsure records proceed. Re-evaluate criteria independently using the full text:

`IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N`

Apply EC-A only using documented retrieval failures. Do not infer page counts, experiments, or quantitative results without evidence.

Keep all records assessed at Round 2, including exclusions, in `03_final_included.csv`. Preserve the earlier columns and append:

- `v2_decision`
- `v2_reason`
- `near_rq`

Complete `near_rq` only for Round 2 INCLUDE records using verified PICO element codes (e.g., `P I O`). For SP27-W4-05, match P to black-box REST API test generation driven by requirements/specifications/constraints; I to equivalence partitioning involving invalid input classes; C to a valid-only EP baseline; and O to requirement-based mutation score. Record related but non-identical techniques and metrics in the Evidence Table, not as exact PICO matches. An unpublished preprint that fails IC-T but matches at least three PICO elements should be flagged separately as a potential counter-evidence candidate.

### 8.9. Screening Decision Rules

| Decision | Definition | Reason field |
|---|---|---|
| INCLUDE | Meets the criteria applicable to the round; final inclusion requires all criteria. | Empty |
| EXCLUDE | Clear evidence confirms an applicable criterion failure. | First confirmed primary IC/EC code |
| Unsure | No confirmed failure, but insufficient evidence to establish eligibility. | Unresolved code followed by a question mark, e.g., IC-I? |

- Record exactly one primary exclusion code per excluded record, following the evaluation order.
- Put additional explanations in separate audit notes if needed, rather than counting multiple reasons.
- If short explanations are appended to reason codes, confirm that this is permitted by the course format and extract only the primary code for PRISMA counts.
- Do not automatically convert Unsure into EXCLUDE.
- Resolve Round 2 Unsure records with additional evidence and the project lead before finalizing inclusion.
- Do not count EC-D again as a Round 1 or Round 2 exclusion.
- Do not exclude a paper solely because its findings contradict the hypothesis.

### 8.10. Snowballing and PRISMA

Select relevant seed papers based on verified PICO overlap. Backward snowballing examines references; forward snowballing examines citing papers. Document each seed, direction, date, records identified, duplicates, and screening outcomes. Apply the same screening criteria to new records and preserve their source provenance.

Maintain reconciled PRISMA counts for raw records collected, duplicates removed, records screened, Round 1 exclusions, full texts sought and unavailable, full texts assessed, Round 2 exclusions, and final inclusions. Separate database-search and snowballing branches by `source`. Count each exclusion once. Unsure records are not exclusions.

### 8.11. AI-Assisted Screening

- AI tools may assist with screening and evidence extraction.
- Human reviewers remain responsible for each decision.
- Verify evidence against the title, abstract, metadata, or full text as appropriate.
- Do not invent missing information, page numbers, citations, or quantitative results.
- Do not introduce unapproved eligibility criteria, including citation-count thresholds.
- Preserve AI-assisted decisions as provisional until verified.

### 8.12. Required SLR Documentation

| File | Purpose |
|---|---|
| `01_all_records.csv` | Standardized and deduplicated records |
| `02_after_screening_v1.csv` | Round 1 screening decisions |
| `03_final_included.csv` | Round 2 screening decisions and PICO relevance |
| `search-log.md` | Search and snowballing logs, deduplication and retrieval attempts |
| `prisma-flow.md` | Individual PRISMA flow and counts |
| `evidence-table.md` | Evidence extracted from included studies |
| `crosscheck.md` | Cross-review and verification results |
| `rq-check.md` | RQ validation (RBL-2) |
| `papers/` | Permitted full-text copies |

## 9. Repository Access

This is a private repository intended for academic research and internal team collaboration only.
