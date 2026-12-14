# Search and Screening Log (SLR)

## 1. Database Search Protocol
- **Database**: Google Scholar (cột `database` ghi `Scholar` ở `01_all_records.csv` và `Google Scholar` ở `02_after_screening_v1.csv`, `03_final_included.csv`)
- **Search Scope**: Title, Abstract, Keywords / Search Query records
- **Date Executed**: 2026-12-08 (theo cột `retrieved_date` trong dữ liệu: `2026-12-08T07:55:18.062Z`)
- **Primary Search Queries**: Trích từ cột `query` trong dữ liệu (`01_all_records.csv`, `02_after_screening_v1.csv`, `03_final_included.csv`):
  1. `("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection")`
  2. Các biến thể truy vấn khác ghi nhận trong cột `query` của bộ dữ liệu hiện tại
- **Raw Records Identified**: `[Chưa có trong bộ CSV hiện tại]`
- **Collected / Current Records (`01_all_records.csv`)**: 181

---

## 2. Metadata Completion & Enrichment Log
Kiểm toán chất lượng metadata trên tệp `01_all_records.csv` (**181** bản ghi độc bản, `record_id` từ `R002` đến `R200`, không còn liên tục sau dọn dữ liệu):
- **Missing DOI count (`doi`)**: 149 / 181 (82.32%)
- **Missing Abstract count (`abstract`)**: 114 / 181 (62.98%)
- **Missing Year count (`year`)**: 15 / 181 (8.29%)
- **Missing Authors count (`authors`)**: 0 / 181 (0.00% — đầy đủ 100%)

---

## 3. Deduplication Log (`EC-D`)
- **Pre-deduplication Total**: `[Chưa có trong bộ CSV hiện tại]`
- **Removed Duplicates (`EC-D`)**: `[Chưa có trong bộ CSV hiện tại]`
- **Post-deduplication / Current Total (`01_all_records.csv` & `02_after_screening_v1.csv`)**: 181

---

## 4. Round 1 Title and Abstract Screening Summary
Kết quả sàng lọc Vòng 1 trên `02_after_screening_v1.csv` (**181** bản ghi):
- **`INCLUDE` (`v1_decision`)**: 0 records (0.00%)
- **`EXCLUDE` (`v1_decision`)**: 181 records (100.00%)
- **`Unsure` (`v1_decision`)**: 0 records (0.00%)
- **Total Round 1 Screened**: 181 records

Phân bố lý do loại bỏ Vòng 1 (`v1_reason`, gom theo mã chính):
- **`IC-T`**: 75 records (41.44%)
- **`IC-P`**: 52 records (28.73%)
- **`IC-DOI`**: 27 records (14.92%)
- **`IC-Y`**: 21 records (11.60%)
- **`IC-I`**: 5 records (2.76%)
- **`EC-O`**: 1 record (0.55%)

---

## 5. Round 2 Full-Text Cross-Check (`03_final_included.csv`)
Đối chiếu với `03_final_included.csv` (**18** bản ghi):
- **`INCLUDE` (`v2_decision = INCLUDE`)**: 9 records (`R049`, `R054`, `R115`, `R120`, `R142`, `R144`, `R145`, `R157`, `R176`)
- **`EXCLUDE` (`v2_decision = EXCLUDE`)**: 9 records (`IC-I`: 4, `IC-Y`: 3, `EC-O`: 2)

---

## 6. Sanity Check & Traceability Audit
- Tổng bản ghi sàng lọc Vòng 1 (`02_after_screening_v1.csv`): `0 (INCLUDE) + 181 (EXCLUDE) + 0 (Unsure) = 181`.
- Tổng lý do loại bỏ Vòng 1 (`v1_reason`): `75 (IC-T) + 52 (IC-P) + 27 (IC-DOI) + 21 (IC-Y) + 5 (IC-I) + 1 (EC-O) = 181`.
- Tổng bản ghi ở `03_final_included.csv`: `9 (INCLUDE) + 9 (EXCLUDE) = 18`.
- Tổng lý do loại ở Vòng 2 (`v2_reason`): `4 (IC-I) + 3 (IC-Y) + 2 (EC-O) = 9`.