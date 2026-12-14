# PRISMA Flow Diagram — SP27-W4-05 (Individual: Tuong Minh Huan, SE194409)

File structure (per course guidelines, 2026-12-10): `01` = all deduplicated records + Round 1 screening decisions (`INCLUDE`/`EXCLUDE` only; no `Unsure`) · `02` = full-text screening records + Round 2 decisions · `03` = final `INCLUDE` studies only. The main search funnel uses `SLR/01–03`; snowballing uses a separate set `SLR/SNOWBALL/01–03`.

## 1. PRISMA Flow Diagram (Main Funnel + Snowballing Branch)

```text
MAIN FUNNEL (SLR/01–03)

    ┌────────────────────────────────────────────────┐
    │ Records from IEEE Xplore (Query B2): N = 26    │
    │ search-log.md Section 2 (before deduplication) │
    └────────────────────────────────────────────────┘
                             │  0 duplicates removed
                             ▼
    ┌────────────────────────────────────────────────┐
    │ After deduplication: N = 26                    │
    │ = rows in 01_all_records.csv                   │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Excluded at Round 1: N = 22              │
   Round 1 · title+abstract  ├────► │ v1_decision = EXCLUDE in 01              │
                             │      │ IC-I: 11 · EC-O: 10 · IC-P: 1            │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
    │ Full-text assessed: N = 4                      │
    │ = rows in 02_after_screening_v1.csv            │
    │ R001, R004, R020, R023                         │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Excluded at Round 2: N = 3               │
         Round 2 · full-text ├────► │ v2_decision = EXCLUDE in 02              │
                             │      │ IC-I: 2 (R001, R004) · EC-A: 1 (R023*)   │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
 ┌──┤ Final main funnel (UU): N = 1                  │
 │  │ = rows in 03_final_included.csv: R020          │
 │  └────────────────────────────────────────────────┘
 │
 │  SNOWBALLING BRANCH (SLR/SNOWBALL/01–03), same IC/EC, same 2 rounds
 │  Seed 1: R020     (10.1109/SOSE67019.2025.00009) → 45 refs +   2 cites → 0 INCLUDE → select Seed 2
 │  Seed 2: Bao_R231 (10.1145/3460319.3469082)      → 25 refs + 119 cites → 3 INCLUDE → stop
 │
 │  ┌──────────────────────┐ 10 dupes  ┌──────────────────────┐ R1 excl. 171 ┌──────────────────────┐
 │  │ Snowballing: N = 191 ├──────────►│ Deduplicated: N = 181├─────────────►│ Full-text: N = 10    │
 │  │ = rows in SNOWBALL/01│  (EC-D)   │                      │              │ = rows in SNOWBALL/02│
 │  └──────────────────────┘           └──────────────────────┘              └──────────┬───────────┘
 │                                                                                      │ R2 excl. 7
 │                                                                                      │ (IC-P: 1, EC-A: 6*)
 │                                                                                      ▼
 │                                                                           ┌──────────────────────┐
 │                                                                           │ Included snowball    │
 │                                                                           │ (KK): N = 3          │
 │                                                                           │ R094, R126, R194     │
 │                                                                           └──────────┬───────────┘
 │  ┌────────────────────────────────────────────────┐                                  │
 └─►│ Total final included: UU + KK = 1 + 3 = 4      │◄─────────────────────────────────┘
    │ = rows in 03 + rows in SNOWBALL/03             │
    │ R020, R094, R126, R194                         │
    └────────────────────────────────────────────────┘

Check: 26 − 0 = 26 · 26 − 22 = 4 · 4 − 3 = 1 | 191 − 10 = 181 · 181 − 171 = 10 · 10 − 7 = 3 | 1 + 3 = 4 ✓
```

## 2. PRISMA Verification Table (Individual Counts)

| Code | Field Name | Value | Formula / CSV Source Count |
| :--- | :--- | :---: | :--- |
| **XX** | Records from source (XX) | `26` | IEEE Xplore hits (Query B2) in `00_raw_records.csv` and `search-log.md` |
| **YY** | After deduplication (YY) | `26` | Rows in `01_all_records.csv` (`26 - 0 = 26`) |
| **ZZ** | Round 1 exclusions (ZZ) | `22` | Rows with `v1_decision = EXCLUDE` in `01_all_records.csv` (`IC-I: 11, EC-O: 10, IC-P: 1`) |
| **WW** | Full-text assessed (WW) | `4` | Rows in `02_after_screening_v1.csv` (`26 - 22 = 4`: `R001, R004, R020, R023`) |
| **VV** | Round 2 exclusions (VV) | `3` | Rows with `v2_decision = EXCLUDE` in `02_after_screening_v1.csv` (`IC-I: 2, EC-A: 1`) |
| **UU** | Final main funnel (UU) | `1` | Rows in `03_final_included.csv` (`4 - 3 = 1`: `R020`) |
| **SS** | Snowballing records added to 01 (SS) | `191` | Rows in `SNOWBALL/01_all_records.csv` (`R020`: 47, `Bao_R231`: 144) |
| **S0** | Snowballing duplicates removed (EC-D) | `10` | Rows with `v1_reason = EC-D` in `SNOWBALL/01` (`R020`: 2, `Bao_R231`: 8) |
| **S1** | Snowballing Round 1 exclusions (S1) | `171` | Rows with `v1_decision = EXCLUDE` in `SNOWBALL/01`, excluding `EC-D` (`181 - 10 = 171`: `EC-O: 65, IC-T: 42, IC-I: 36, IC-P: 16, IC-Y: 11, IC-L: 1`) |
| **S2** | Snowballing full-text assessed (S2) | `10` | Rows in `SNOWBALL/02_after_screening_v1.csv` (`191 - 10 - 171 = 10`) |
| **S3** | Snowballing Round 2 exclusions (S3) | `7` | Rows with `v2_decision = EXCLUDE` in `SNOWBALL/02` (`IC-P: 1 [R038], EC-A: 6*`) |
| **KK** | Included from snowballing (KK) | `3` | Rows in `SNOWBALL/03_final_included.csv` (`10 - 7 = 3`: `R094, R126, R194`) |
| **Total** | **Total final included** | **`4`** | **`UU + KK = 1 + 3 = 4`** (`R020, R094, R126, R194`) |

Notes:
* If a reporting form combines duplicates with Round 1 snowballing exclusions into a single field, enter `181` (including the 10 `EC-D` duplicates).
* `*` `EC-A` exclusions are provisional because full-text PDFs could not be obtained via authorized channels (`R023` in the main funnel; `R032, R088, R100, R141, R157, R212` in snowballing). If permitted copies are later obtained, `VV/UU` or `S3/KK` will be updated accordingly.

## 3. Arithmetic Consistency Check
* Main funnel: `26 - 0 = 26` · `26 - 22 = 4` · `4 - 3 = 1`
* Snowballing branch: `191 - 10 = 181` · `181 - 171 = 10` · `10 - 7 = 3`
* Combined total: `1 + 3 = 4`
