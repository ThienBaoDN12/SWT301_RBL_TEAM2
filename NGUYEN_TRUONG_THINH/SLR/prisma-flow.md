# PRISMA Flow Diagram — SP27-W4-05 (Individual: Nguyen Truong Thinh)

Cấu trúc file (theo cô, 2026-12-10): `01` = tất cả bản ghi + quyết định vòng 1 · `02` = bản ghi đọc toàn văn + quyết định vòng 2 · `03` = chỉ bài INCLUDE. Phễu chính dùng `SLR/01`, `SLR/02`; snowballing dùng bộ riêng `SLR/SNOWBALL/01`, `SLR/SNOWBALL/02`. Tất cả bài INCLUDE (phễu chính + snowballing) nằm chung trong một file `SLR/03_final_included.csv` (theo cô, 2026-12-11).

## 1. Sơ đồ luồng PRISMA (Phễu chính + Nhánh Snowballing)

```text
PHỄU CHÍNH (SLR/01, SLR/02)

    ┌────────────────────────────────────────────────┐
    │ Paper từ ACM Digital Library: N = 80           │
    │ search-log.md mục 2 (chưa bỏ trùng)            │
    └────────────────────────────────────────────────┘
                             │  bỏ 0 bản trùng
                             ▼
    ┌────────────────────────────────────────────────┐
    │ Sau bỏ trùng: N = 80                           │
    │ = số dòng trong 01                             │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Loại ở vòng 1: N = 71                    │
   Vòng 1 · title + abstract ├────► │ v1_decision = EXCLUDE trong 01           │
                             │      │ IC-T 62 · IC-P 5 · IC-Y 3 · EC-O 1       │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
    │ Đọc full-text: N = 9                           │
    │ = số dòng trong 02 (v1 INCLUDE)                │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Loại ở vòng 2: N = 6                     │
          Vòng 2 · full-text ├────► │ v2_decision = EXCLUDE trong 02           │
                             │      │ IC-I 6                                   │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
 ┌──┤ Final phễu chính (UU): N = 3                   │
 │  │ = dòng search trong 03: R001, R007, R018       │
 │  └────────────────────────────────────────────────┘
 │
 │  NHÁNH SNOWBALLING (SLR/SNOWBALL/01–02), cùng IC/EC, cùng 2 vòng
 │  Seed 1: R007 (10.1145/3748522.3780013) → 41 tham khảo + 3 trích dẫn → 0 INCLUDE
 │  Seed 2: R001 (10.1145/3861082)         → 87 tham khảo + 0 trích dẫn → 3 INCLUDE → dừng
 │
 │  ┌──────────────────────┐ bỏ trùng 5 ┌──────────────────────┐ V1 loại 119 ┌──────────────────────┐
 │  │ Snowballing: N = 131 ├───────────►│ Sau bỏ trùng: N = 126├────────────►│ Đọc full-text: N = 7 │
 │  │ = số dòng SNOWBALL/01│  (EC-D)    │                      │             │ = số dòng SNOWBALL/02│
 │  └──────────────────────┘            └──────────────────────┘             └──────────┬───────────┘
 │                                                                                     │ V2 loại 4
 │                                                                                     ▼
 │                                                                          ┌──────────────────────┐
 │                                                                          │ Included snowball    │
 │                                                                          │ (KK): N = 3          │
 │                                                                          │ R177, R178, R179     │
 │                                                                          └──────────┬───────────┘
 │  ┌────────────────────────────────────────────────┐                                 │
 └─►│ Final included tổng: UU + KK = 3 + 3 = 6       │◄────────────────────────────────┘
    │ = số dòng trong 03_final_included.csv          │
    └────────────────────────────────────────────────┘

Kiểm: 80 − 0 = 80 · 80 − 71 = 9 · 9 − 6 = 3 | 131 − 5 = 126 · 126 − 119 = 7 · 7 − 4 = 3 | 3 + 3 = 6 ✓
```

## 2. Bảng đối chiếu ô nhập kiểm số PRISMA cá nhân

| Ký hiệu | Tên ô trên hệ thống | Giá trị | Công thức / Nguồn đếm trên CSV |
| :--- | :--- | :---: | :--- |
| **XX** | Paper từ nguồn (XX) | `80` | Số kết quả ACM trong `search-log.md` mục 2 |
| **YY** | Sau dedup (YY) | `80` | Số dòng trong `01_all_records.csv` |
| **ZZ** | Loại V1 (ZZ) | `71` | Số dòng `v1_decision = EXCLUDE` trong `01` |
| **WW** | Full-text đọc (WW) | `9` | Số dòng trong `02_after_screening_v1.csv` (`80 - 71 = 9`) |
| **VV** | Loại V2 (VV) | `6` | Số dòng `v2_decision = EXCLUDE` trong `02` |
| **UU** | Final phễu chính (UU) | `3` | Số dòng `source` = search trong `03_final_included.csv` (`9 - 6 = 3`) |
| **SS** | Snowballing thêm vào 01 (SS) | `131` | Số dòng trong `SNOWBALL/01_all_records.csv` (R007: 44, R001: 87) |
| **S0** | Snowball: bỏ trùng (EC-D) | `5` | Số dòng `v1_reason = EC-D` trong `SNOWBALL/01` |
| **S1** | Snowball: loại V1 (S1) | `119` | Số dòng `v1_decision = EXCLUDE` trong `SNOWBALL/01`, trừ EC-D (`124 - 5`) |
| **S2** | Snowball: full-text (S2) | `7` | Số dòng trong `SNOWBALL/02` (`131 - 5 - 119 = 7`) |
| **S3** | Snowball: loại V2 (S3) | `4` | Số dòng `v2_decision = EXCLUDE` trong `SNOWBALL/02` (IC-I 1, EC-A 3) |
| **KK** | Included từ snowballing (KK) | `3` | Số dòng `source` = snowball-back/snowball-fwd trong `03_final_included.csv` (`7 - 4 = 3`) |
| **Tổng** | **Final included tổng** | **`6`** | **`UU + KK = 3 + 3 = 6` = số dòng trong `03_final_included.csv`** |

Ghi chú: nếu hệ thống chỉ có một ô "loại V1" cho snowball thì nhập `124` (gồm cả 5 bản trùng EC-D). 3 dòng EC-A của R143, R204, R147 là tạm thời (chưa có PDF); nếu tải được PDF thì S3 và KK có thể đổi.

## 3. Kiểm khớp công thức
* Phễu chính: `80 - 0 = 80` · `80 - 71 = 9` · `9 - 6 = 3`
* Nhánh snowballing: `131 - 5 = 126` · `126 - 119 = 7` · `7 - 4 = 3`
* Tổng hợp cuối cùng: `3 + 3 = 6`
