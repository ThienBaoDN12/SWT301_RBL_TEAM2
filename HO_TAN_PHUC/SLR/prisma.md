# 1. Sơ đồ luồng PRISMA (Phễu chính + Nhánh Snowballing)

```text
+----------------------------------------------------------------------+
| Paper từ Google Scholar (thô): N = 300                               |
| (search-log.md: 6 truy vấn A2-F2, mỗi truy vấn lấy 50 kết quả)           |
+----------------------------------------------------------------------+
                |
                | Loại 231 bản (69 trùng DOI/OpenAlex ID + 162 lọc
                | trùng tiêu đề/tác giả/năm & kiểm tra nguồn tải hợp lệ)
                v
+----------------------------------------------------------------------+
| Sau bỏ trùng (Phễu chính): N = 69                                    |
| (số dòng trong 01_all_records.csv ở thư mục gốc)                     |
+----------------------------------------------------------------------+
                |
                | Vòng 1 • Title + Abstract (INCLUDE / EXCLUDE)
                |-------------------->+--------------------------------+
                |                     | Loại ở Vòng 1: N = 45          |
                |                     | EXCLUDE (02_after_screening_v1 |
                |                     | IC-L:23, EC-O:10, IC-P:8,      |
                |                     | IC-T:3, EC-N:1                 |
                |                     +--------------------------------+
                v
+----------------------------------------------------------------------+
| Đọc full-text (Phễu chính): N = 24                                   |
| (INCLUDE ở V1; toàn bộ dòng 02_after_screening_v1.csv)               |
+----------------------------------------------------------------------+
                |
                | Vòng 2 • Full-text
                |-------------------->+--------------------------------+
                |                     | Loại ở Vòng 2: N = 20          |
                |                     | EXCLUDE (03_final_included.csv |
                |                     | IC-I: 20                       |
                |                     +--------------------------------+
                v
+----------------------------------------------------------------------+
| Final phễu chính (UU): N = 4                                         |
| (v2_decision = INCLUDE từ 02_after_screening_v1.csv)                 |
+----------------------------------------------------------------------+
                |
                v
+----------------------------------------------------------------------+
| Snowballing (1 lượt • Google Scholar)                                |
| Seed R176 (DOI: 10.1109/icst60714.2024.00017)                        |
+----------------------------------------------------------------------+
                v
+----------------------------------------------------------------------+
| SNOWBALL/01: N = 25 (16 lùi + 9 tiến)                                |
+----------------------------------------------------------------------+
                |
                | V1 loại 19 (IC-I:12, IC-T:3, IC-P:2, EC-O:2)
                v
+----------------------------------------------------------------------+
| SNOWBALL/02: N = 6 (SNOWBALL/02_after_screening_v1.csv)              |
+----------------------------------------------------------------------+
                |
                | V2 loại 1 (EC-N: 1)
                v
+----------------------------------------------------------------------+
| Included snowball (KK): N = 5 (4 lùi + 1 tiến)                       |
+----------------------------------------------------------------------+
                |
                v
+----------------------------------------------------------------------+
| Final included tổng (UU + KK): 4 + 5 = 9                             |
| (tổng số dòng v2_decision = INCLUDE trong 03_final_included.csv)     |
+----------------------------------------------------------------------+
```

# 2. Bảng đối chiếu ô nhập kiểm số PRISMA cá nhân

| Ký hiệu | Tên ô trên hệ thống | Giá trị | Công thức / Nguồn đếm trên CSV |
| :--- | :--- | :---: | :--- |
| **XX** | Paper từ nguồn (XX) | `300` | Tổng kết quả thu thập thô trong `search-log.md` (6 × 50) |
| **YY** | Sau dedup (YY) | `69` | Tổng số dòng trong `01_all_records.csv` (thư mục gốc) |
| **ZZ** | Loại V1 (ZZ) | `45` | Số dòng `v1_decision = EXCLUDE` trong `01_all_records.csv` (thư mục gốc) |
| **WW** | Full-text đọc (WW) | `24` | Tổng số dòng trong `02_after_screening_v1.csv` (thư mục gốc, `69 - 45 = 24`) |
| **VV** | Loại V2 (VV) | `20` | Số dòng `v2_decision = EXCLUDE` trong `02_after_screening_v1.csv` (thư mục gốc) |
| **UU** | Final phễu chính (UU) | `4` | Số dòng `source = search` trong `03_final_included.csv` (`24 - 20 = 4`) |
| **SS** | Snowballing thêm vào 01 (SS) | `25` | Tổng số dòng trong `SNOWBALL/01_all_records.csv` (`16 lùi + 9 tiến`) |
| **S1** | Snowball: loại V1 (S1) | `19` | Số dòng `v1_decision = EXCLUDE` trong `SNOWBALL/01_all_records.csv` |
| **S2** | Snowball: full-text (S2) | `6` | Tổng số dòng trong `SNOWBALL/02_after_screening_v1.csv` (`25 - 19 = 6`) |
| **S3** | Snowball: loại V2 (S3) | `1` | Số dòng `v2_decision = EXCLUDE` trong `SNOWBALL/02_after_screening_v1.csv` |
| **KK** | Included từ snowballing (KK) | `5` | Số dòng `source = snowball-*` trong `03_final_included.csv` (`6 - 1 = 5`) |
| **Tổng** | Final included tổng | `9` | `UU + KK = 4 + 5 = 9` (tổng dòng `INCLUDE` trong `03_final_included.csv`) |

# 3. Kiểm khớp công thức

- **Phễu chính:** `300 - 231 = 69` · `69 - 45 = 24` · `24 - 20 = 4`
- **Nhánh snowballing:** `25 - 19 = 6` · `6 - 1 = 5`
- **Tổng hợp cuối cùng:** `4 + 5 = 9`