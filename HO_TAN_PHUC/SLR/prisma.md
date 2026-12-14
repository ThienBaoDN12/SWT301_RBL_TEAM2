# 1. PRISMA Flow Diagram (Main Funnel + Snowballing Branch)

```text
+----------------------------------------------------------------------+
| Papers from Google Scholar (raw): N = 300                            |
| (search-log.md: 6 queries A2-F2, each query retrieving 50 results)   |
+----------------------------------------------------------------------+
                |
                | Excluded 231 records (69 duplicate DOI/OpenAlex ID + 162
                | title/author/year duplicates & valid download checks)
                v
+----------------------------------------------------------------------+
| After Deduplication (Main Funnel): N = 69                            |
| (total rows in 01_all_records.csv in root directory)                 |
+----------------------------------------------------------------------+
                |
                | Round 1 • Title + Abstract (INCLUDE / EXCLUDE)
                |-------------------->+--------------------------------+
                |                     | Excluded in Round 1: N = 45    |
                |                     | EXCLUDE (02_after_screening_v1 |
                |                     | IC-L:23, EC-O:10, IC-P:8,      |
                |                     | IC-T:3, EC-N:1                 |
                |                     +--------------------------------+
                v
+----------------------------------------------------------------------+
| Full-text Assessed (Main Funnel): N = 24                             |
| (INCLUDE in R1; total rows in 02_after_screening_v1.csv)             |
+----------------------------------------------------------------------+
                |
                | Round 2 • Full-text
                |-------------------->+--------------------------------+
                |                     | Excluded in Round 2: N = 20    |
                |                     | EXCLUDE (03_final_included.csv |
                |                     | IC-I: 20                       |
                |                     +--------------------------------+
                v
+----------------------------------------------------------------------+
| Final Main Funnel (UU): N = 4                                        |
| (v2_decision = INCLUDE from 02_after_screening_v1.csv)                |
+----------------------------------------------------------------------+
                |
                v
+----------------------------------------------------------------------+
| Snowballing (1 iteration • Google Scholar)                           |
| Seed R176 (DOI: 10.1109/icst60714.2024.00017)                         |
+----------------------------------------------------------------------+
                v
+----------------------------------------------------------------------+
| SNOWBALL/01: N = 25 (16 backward + 9 forward)                        |
+----------------------------------------------------------------------+
                |
                | R1 Excluded 19 (IC-I:12, IC-T:3, IC-P:2, EC-O:2)
                v
+----------------------------------------------------------------------+
| SNOWBALL/02: N = 6 (SNOWBALL/02_after_screening_v1.csv)              |
+----------------------------------------------------------------------+
                |
                | R2 Excluded 1 (EC-N: 1)
                v
+----------------------------------------------------------------------+
| Included Snowball (KK): N = 5 (4 backward + 1 forward)               |
+----------------------------------------------------------------------+
                |
                v
+----------------------------------------------------------------------+
| Total Final Included (UU + KK): 4 + 5 = 9                            |
| (total rows with v2_decision = INCLUDE in 03_final_included.csv)     |
+----------------------------------------------------------------------+
```

# 2. Individual PRISMA Check Table

| Symbol | System Field Name | Value | Formula / CSV Counting Source |
| :--- | :--- | :---: | :--- |
| **XX** | Papers from Source (XX) | `300` | Total raw collected results in `search-log.md` (6 × 50) |
| **YY** | After Dedup (YY) | `69` | Total rows in `01_all_records.csv` (root directory) |
| **ZZ** | Round 1 Exclusion (ZZ) | `45` | Number of rows with `v1_decision = EXCLUDE` in `01_all_records.csv` (root directory) |
| **WW** | Full-text Assessed (WW) | `24` | Total rows in `02_after_screening_v1.csv` (root directory, `69 - 45 = 24`) |
| **VV** | Round 2 Exclusion (VV) | `20` | Number of rows with `v2_decision = EXCLUDE` in `02_after_screening_v1.csv` (root directory) |
| **UU** | Final Main Funnel (UU) | `4` | Number of rows with `source = search` in `03_final_included.csv` (`24 - 20 = 4`) |
| **SS** | Snowballing Initial (SS) | `25` | Total rows in `SNOWBALL/01_all_records.csv` (`16 backward + 9 forward`) |
| **S1** | Snowball: Round 1 Exclusion (S1) | `19` | Number of rows with `v1_decision = EXCLUDE` in `SNOWBALL/01_all_records.csv` |
| **S2** | Snowball: Full-text (S2) | `6` | Total rows in `SNOWBALL/02_after_screening_v1.csv` (`25 - 19 = 6`) |
| **S3** | Snowball: Round 2 Exclusion (S3) | `1` | Number of rows with `v2_decision = EXCLUDE` in `SNOWBALL/02_after_screening_v1.csv` |
| **KK** | Included from Snowballing (KK) | `5` | Number of rows with `source = snowball-*` in `03_final_included.csv` (`6 - 1 = 5`) |
| **Total** | Total Final Included | `9` | `UU + KK = 4 + 5 = 9` (total `INCLUDE` rows in `03_final_included.csv`) |

# 3. Formula Verification

- **Main Funnel:** `300 - 231 = 69` · `69 - 45 = 24` · `24 - 20 = 4`
- **Snowballing Branch:** `25 - 19 = 6` · `6 - 1 = 5`
- **Total Final Synthesis:** `4 + 5 = 9`
