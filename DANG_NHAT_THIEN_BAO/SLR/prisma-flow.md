# PRISMA Flow Diagram — SP27-W4-05 (Individual: Dang Nhat Thien Bao)

## 1. Sơ đồ luồng PRISMA (Phễu chính + Nhánh Snowballing)

```text
+-------------------------------------------------------------------+
| Paper từ OpenAlex (thô): N = 300                                  |
| (search-log.md: 6 truy vấn A2–F2, mỗi truy vấn lấy 50 kết quả)   |
+-------------------------------------------------------------------+
                 |
                 | Loại 231 bản (69 trùng DOI/OpenAlex ID + 162 lọc
                 | trùng tiêu đề/tác giả/năm & kiểm tra nguồn tải hợp lệ)
                 v
+-------------------------------------------------------------------+
| Sau bỏ trùng (Phễu chính): N = 69                                 |
| (số dòng source = search trong 01_all_records.csv)                |
+-------------------------------------------------------------------+
                 |
                 | Vòng 1 • Title + Abstract
                 +-------------------------------------> +-----------------------------------------------+
                 |                                       | Loại ở Vòng 1: N = 45                         |
                 |                                       | EXCLUDE trong 02_after_screening_v1.csv       |
                 |                                       | (IC-L: 23, EC-O: 10, IC-P: 8, IC-T: 3, EC-N: 1)|
                 v                                       +-----------------------------------------------+
+-------------------------------------------------------------------+
| Đọc full-text (Phễu chính): N = 24                                |
| (INCLUDE + Unsure ở V1; dòng source = search trong 03)            |
+-------------------------------------------------------------------+
                 |
                 | Vòng 2 • Full-text
                 +-------------------------------------> +-----------------------------------------------+
                 |                                       | Loại ở Vòng 2: N = 20                         |
                 |                                       | EXCLUDE trong 03_final_included.csv           |
                 |                                       | (IC-I: 20)                                    |
                 v                                       +-----------------------------------------------+
+-------------------------------------------------------------------+
| Final phễu chính (UU): N = 4                                      |
| (v2_decision = INCLUDE, source = search)                          |
+-------------------------------------------------------------------+
        |
        |   Nhánh snowballing riêng (1 lượt từ seed R176, DOI: 10.1109/icst60714.2024.00017)
        |   +--------------------+   V1 loại 13   +--------------------+   V2 loại 7   +--------------------+
        |   | Snowballing: N=25 | -------------> | Đọc full-text: N=12| -------------> | Included snowball  |
        |   | (16 lùi + 9 tiến)  |   (IC-I: 7,     | (chỉ dòng snowball) |   (IC-I: 5,     | (KK): N = 5        |
        |   +--------------------+    IC-T: 3,     +--------------------+    EC-N: 1,     | (4 lùi + 1 tiến)   |
        |                             IC-P: 2,                                 EC-O: 1)     +--------------------+
        |                             EC-O: 1)                                                       |
        v                                                                                            v
+---------------------------------------------------------------------------------------------------------+
| Final included tổng (UU + KK): 4 + 5 = 9                                                               |
| (tổng số dòng v2_decision = INCLUDE trong 03_final_included.csv)                                        |
+---------------------------------------------------------------------------------------------------------+
```

## 2. Bảng đối chiếu ô nhập kiểm số PRISMA cá nhân

| Ký hiệu | Tên ô trên hệ thống | Giá trị | Công thức / Nguồn đếm trên CSV |
| :--- | :--- | :---: | :--- |
| **XX** | Paper từ nguồn (XX) | `300` | Tổng kết quả thu thập thô trong `search-log.md` (6 × 50) |
| **YY** | Sau dedup (YY) | `69` | Số dòng `source = search` trong `01_all_records.csv` |
| **ZZ** | Loại V1 (ZZ) | `45` | Số dòng `source = search`, `v1_decision = EXCLUDE` trong `02` |
| **WW** | Full-text đọc (WW) | `24` | Số dòng `source = search` trong `03_final_included.csv` (`69 - 45 = 24`) |
| **VV** | Loại V2 (VV) | `20` | Số dòng `source = search`, `v2_decision = EXCLUDE` trong `03` |
| **UU** | Final phễu chính (UU) | `4` | Số dòng `source = search`, `v2_decision = INCLUDE` trong `03` (`24 - 20 = 4`) |
| **SS** | Snowballing thêm vào 01 (SS) | `25` | Số dòng `source = snowball-*` trong `01_all_records.csv` (16 lùi + 9 tiến) |
| **S1** | Snowball: loại V1 (S1) | `13` | Số dòng `source = snowball-*`, `v1_decision = EXCLUDE` trong `02` |
| **S2** | Snowball: full-text (S2) | `12` | Số dòng `source = snowball-*` trong `03_final_included.csv` (`25 - 13 = 12`) |
| **S3** | Snowball: loại V2 (S3) | `7` | Số dòng `source = snowball-*`, `v2_decision = EXCLUDE` trong `03` |
| **KK** | Included từ snowballing (KK) | `5` | Số dòng `source = snowball-*`, `v2_decision = INCLUDE` trong `03` (`12 - 7 = 5`) |
| **Tổng** | **Final included tổng** | **`9`** | **`UU + KK = 4 + 5 = 9`** (tổng dòng `INCLUDE` trong `03_final_included.csv`) |

## 3. Kiểm khớp công thức
* Phễu chính: `300 - 231 = 69` · `69 - 45 = 24` · `24 - 20 = 4`
* Nhánh snowballing: `25 - 13 = 12` · `12 - 7 = 5`
* Tổng hợp cuối cùng: `4 + 5 = 9`
