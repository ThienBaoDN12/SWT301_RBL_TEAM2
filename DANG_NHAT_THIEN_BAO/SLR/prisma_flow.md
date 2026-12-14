# PRISMA Flow Diagram — SP27-W4-05 (Individual: Dang Nhat Thien Bao)

## 1. PRISMA Flow Diagram (Main Funnel + Snowballing Branch)

```text
+-------------------------------------------------------------------+
| Raw records from OpenAlex: N = 300                                |
| (search-log.md: 6 queries A2–F2, 50 results retrieved per query)  |
+-------------------------------------------------------------------+
                 |
                 | Removed 231 records (69 duplicate DOIs/OpenAlex IDs + 162
                 | title/author/year duplicates & invalid source checks)
                 v
+-------------------------------------------------------------------+
| After deduplication (Main funnel): N = 69                         |
| (total rows in root 01_all_records.csv)                           |
+-------------------------------------------------------------------+
                 |
                 | Round 1 • Title + Abstract (INCLUDE / EXCLUDE)
                 +-------------------------------------> +-----------------------------------------------+
                 |                                       | Excluded at Round 1: N = 45                   |
                 |                                       | EXCLUDE in 02_after_screening_v1.csv          |
                 |                                       | (IC-L: 23, EC-O: 10, IC-P: 8, IC-T: 3, EC-N: 1)|
                 v                                       +-----------------------------------------------+
+-------------------------------------------------------------------+
| Full-text assessed (Main funnel): N = 24                          |
| (INCLUDE at V1; all rows in root 02_after_screening_v1.csv)       |
+-------------------------------------------------------------------+
                 |
                 | Round 2 • Full-text
                 +-------------------------------------> +-----------------------------------------------+
                 |                                       | Excluded at Round 2: N = 20                   |
                 |                                       | EXCLUDE in 03_final_included.csv              |
                 |                                       | (IC-I: 20)                                    |
                 v                                       +-----------------------------------------------+
+-------------------------------------------------------------------+
| Final main funnel included (UU): N = 4                            |
| (v2_decision = INCLUDE from root 02_after_screening_v1.csv)       |
+-------------------------------------------------------------------+
        |
        |   Separate snowballing branch (1 round from seed R176, DOI: 10.1109/icst60714.2024.00017)
        |   +--------------------+   V1 excl. 19   +--------------------+   V2 excl. 1   +--------------------+
        |   | SNOWBALL/01: N=25 | -------------> | SNOWBALL/02: N=6   | -------------> | Included snowball  |
        |   | (16 back + 9 fwd)  |   (IC-I: 12,    | (SNOWBALL/02_after_screening_v1.csv) |   (EC-N: 1)    | (KK): N = 5        |
        |   +--------------------+    IC-T: 3,     +--------------------+                | (4 back + 1 fwd)   |
        |                             IC-P: 2,                                             +--------------------+
        |                             EC-O: 2)
        v                                                                                            v
+---------------------------------------------------------------------------------------------------------+
| Total final included (UU + KK): 4 + 5 = 9                                                               |
| (total v2_decision = INCLUDE rows in 03_final_included.csv)                                             |
+---------------------------------------------------------------------------------------------------------+
```

## 2. Individual PRISMA Verification Table

| Code | System Field Name | Value | Formula / CSV Counting Source |
| :--- | :--- | :---: | :--- |
| **XX** | Records from source (XX) | `300` | Total raw search results logged in `search-log.md` (6 × 50) |
| **YY** | After deduplication (YY) | `69` | Total rows in root `01_all_records.csv` |
| **ZZ** | Excluded at V1 (ZZ) | `45` | Count of `v1_decision = EXCLUDE` rows in root `01_all_records.csv` |
| **WW** | Full-text assessed (WW) | `24` | Total rows in root `02_after_screening_v1.csv` (`69 - 45 = 24`) |
| **VV** | Excluded at V2 (VV) | `20` | Count of `v2_decision = EXCLUDE` rows in root `02_after_screening_v1.csv` |
| **UU** | Final main funnel included (UU) | `4` | Count of `source = search` rows in `03_final_included.csv` (`24 - 20 = 4`) |
| **SS** | Snowballing added to 01 (SS) | `25` | Total rows in `SNOWBALL/01_all_records.csv` (16 backward + 9 forward) |
| **S1** | Snowball: excluded at V1 (S1) | `19` | Count of `v1_decision = EXCLUDE` rows in `SNOWBALL/01_all_records.csv` |
| **S2** | Snowball: full-text assessed (S2) | `6` | Total rows in `SNOWBALL/02_after_screening_v1.csv` (`25 - 19 = 6`) |
| **S3** | Snowball: excluded at V2 (S3) | `1` | Count of `v2_decision = EXCLUDE` rows in `SNOWBALL/02_after_screening_v1.csv` |
| **KK** | Included from snowballing (KK) | `5` | Count of `source = snowball-*` rows in `03_final_included.csv` (`6 - 1 = 5`) |
| **Total** | **Total final included** | **`9`** | **`UU + KK = 4 + 5 = 9`** (total `INCLUDE` rows in `03_final_included.csv`) |

## 3. Formula Reconciliation Check
* Main funnel: `300 - 231 = 69` · `69 - 45 = 24` · `24 - 20 = 4`
* Snowballing branch: `25 - 19 = 6` · `6 - 1 = 5`
* Final combined total: `4 + 5 = 9`