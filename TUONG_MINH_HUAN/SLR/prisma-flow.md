# PRISMA Flow Diagram — SP27-W4-05 (Individual: Tuong Minh Huan)

Cấu trúc file (theo cô, 2026-12-10): `01` = tất cả bản ghi + quyết định vòng 1 (chỉ `INCLUDE`/`EXCLUDE`, không dùng `Unsure`) · `02` = bản ghi đọc toàn văn + quyết định vòng 2 · `03` = chỉ bài INCLUDE. Phễu chính dùng `SLR/01–03`, snowballing dùng bộ riêng `SLR/SNOWBALL/01–03`.

## 1. Sơ đồ luồng PRISMA (Phễu chính + Nhánh Snowballing)

```text
PHỄU CHÍNH (SLR/01–03)

    ┌────────────────────────────────────────────────┐
    │ Paper từ IEEE Xplore (query B2): N = 26        │
    │ search-log.md mục 2 (chưa bỏ trùng)            │
    └────────────────────────────────────────────────┘
                             │  bỏ 0 bản trùng
                             ▼
    ┌────────────────────────────────────────────────┐
    │ Sau bỏ trùng: N = 26                           │
    │ = số dòng trong 01                             │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Loại ở vòng 1: N = 22                    │
   Vòng 1 · title + abstract ├────► │ v1_decision = EXCLUDE trong 01           │
                             │      │ IC-I 11 · EC-O 10 · IC-P 1               │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
    │ Đọc full-text: N = 4                           │
    │ = số dòng trong 02 (v1 INCLUDE)                │
    │ R001, R004, R020, R023                         │
    └────────────────────────────────────────────────┘
                             │      ┌──────────────────────────────────────────┐
                             │      │ Loại ở vòng 2: N = 3                     │
          Vòng 2 · full-text ├────► │ v2_decision = EXCLUDE trong 02           │
                             │      │ IC-I 2 (R001, R004) · EC-A 1 (R023*)     │
                             │      └──────────────────────────────────────────┘
                             ▼
    ┌────────────────────────────────────────────────┐
 ┌──┤ Final phễu chính (UU): N = 1                   │
 │  │ = số dòng trong 03: R020                       │
 │  └────────────────────────────────────────────────┘
 │
 │  NHÁNH SNOWBALLING (SLR/SNOWBALL/01–03), cùng IC/EC, cùng 2 vòng
 │  Seed 1: R020     (10.1109/SOSE67019.2025.00009) → 45 tham khảo +   2 trích dẫn → 0 INCLUDE → chọn seed 2
 │  Seed 2: Bao_R231 (10.1145/3460319.3469082)      → 25 tham khảo + 119 trích dẫn → 3 INCLUDE → dừng
 │
 │  ┌──────────────────────┐ bỏ trùng 10 ┌──────────────────────┐ V1 loại 171 ┌──────────────────────┐
 │  │ Snowballing: N = 191 ├────────────►│ Sau bỏ trùng: N = 181├────────────►│ Đọc full-text: N = 10│
 │  │ = số dòng SNOWBALL/01│   (EC-D)    │                      │             │ = số dòng SNOWBALL/02│
 │  └──────────────────────┘             └──────────────────────┘             └──────────┬───────────┘
 │                                                                                       │ V2 loại 7
 │                                                                                       │ (IC-P 1, EC-A 6*)
 │                                                                                       ▼
 │                                                                            ┌──────────────────────┐
 │                                                                            │ Included snowball    │
 │                                                                            │ (KK): N = 3          │
 │                                                                            │ R094, R126, R194     │
 │                                                                            └──────────┬───────────┘
 │  ┌────────────────────────────────────────────────┐                                   │
 └─►│ Final included tổng: UU + KK = 1 + 3 = 4       │◄──────────────────────────────────┘
    │ = dòng 03 + dòng SNOWBALL/03                   │
    │ R020, R094, R126, R194                         │
    └────────────────────────────────────────────────┘

Kiểm: 26 − 0 = 26 · 26 − 22 = 4 · 4 − 3 = 1 | 191 − 10 = 181 · 181 − 171 = 10 · 10 − 7 = 3 | 1 + 3 = 4 ✓
```

## 2. Bảng đối chiếu ô nhập kiểm số PRISMA cá nhân

| Ký hiệu | Tên ô trên hệ thống | Giá trị | Công thức / Nguồn đếm trên CSV |
| :--- | :--- | :---: | :--- |
| **XX** | Paper từ nguồn (XX) | `26` | Số kết quả IEEE Xplore (query B2) trong `00_raw_records.csv` và `search-log.md` |
| **YY** | Sau dedup (YY) | `26` | Số dòng trong `01_all_records.csv` (`26 - 0 = 26`) |
| **ZZ** | Loại V1 (ZZ) | `22` | Số dòng `v1_decision = EXCLUDE` trong `01_all_records.csv` (`IC-I 11, EC-O 10, IC-P 1`) |
| **WW** | Full-text đọc (WW) | `4` | Số dòng trong `02_after_screening_v1.csv` (`26 - 22 = 4`: `R001, R004, R020, R023`) |
| **VV** | Loại V2 (VV) | `3` | Số dòng `v2_decision = EXCLUDE` trong `02_after_screening_v1.csv` (`IC-I 2, EC-A 1`) |
| **UU** | Final phễu chính (UU) | `1` | Số dòng trong `03_final_included.csv` (`4 - 3 = 1`: `R020`) |
| **SS** | Snowballing thêm vào 01 (SS) | `191` | Số dòng trong `SNOWBALL/01_all_records.csv` (`R020`: 47, `Bao_R231`: 144) |
| **S0** | Snowball: bỏ trùng (EC-D) | `10` | Số dòng `v1_reason = EC-D` trong `SNOWBALL/01` (`R020`: 2, `Bao_R231`: 8) |
| **S1** | Snowball: loại V1 (S1) | `171` | Số dòng `v1_decision = EXCLUDE` trong `SNOWBALL/01`, trừ `EC-D` (`181 - 10 = 171`: `EC-O 65, IC-T 42, IC-I 36, IC-P 16, IC-Y 11, IC-L 1`) |
| **S2** | Snowball: full-text (S2) | `10` | Số dòng trong `SNOWBALL/02_after_screening_v1.csv` (`191 - 10 - 171 = 10`) |
| **S3** | Snowball: loại V2 (S3) | `7` | Số dòng `v2_decision = EXCLUDE` trong `SNOWBALL/02` (`IC-P 1 [R038], EC-A 6*`) |
| **KK** | Included từ snowballing (KK) | `3` | Số dòng trong `SNOWBALL/03_final_included.csv` (`10 - 7 = 3`: `R094, R126, R194`) |
| **Tổng** | **Final included tổng** | **`4`** | **`UU + KK = 1 + 3 = 4`** (`R020, R094, R126, R194`) |

Ghi chú:
* Nếu hệ thống chỉ có một ô "loại V1" cho snowball thì nhập `181` (gồm cả 10 bản trùng `EC-D`).
* `*` Các dòng `EC-A` là tạm thời do chưa tải được bản toàn văn (`R023` ở phễu chính; `R032, R088, R100, R141, R157, R212` ở nhánh snowballing). Nếu tải được PDF thủ công sau này, `VV/UU` hoặc `S3/KK` có thể cập nhật lại.

## 3. Kiểm khớp công thức
* Phễu chính: `26 - 0 = 26` · `26 - 22 = 4` · `4 - 3 = 1`
* Nhánh snowballing: `191 - 10 = 181` · `181 - 171 = 10` · `10 - 7 = 3`
* Tổng hợp cuối cùng: `1 + 3 = 4`
