# search-log.md — IEEE Xplore (SP27-W4-05, Tuong Minh Huan)

- **Nguồn được phân công:** IEEE Xplore (`https://ieeexplore.ieee.org/search/advanced/command`)
- **Thời điểm tìm kiếm chính:** `2026-12-07T16:38:00+07:00` → `2026-12-07T17:16:00+07:00`
- **Search string gốc (String A):** `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection"))`
- **Trạng thái:** HOÀN TẤT phễu chính + Snowballing 2 seed (`R020` → `0` INCLUDE; `Bao_R231` → `3` INCLUDE → dừng), chuẩn hóa cấu trúc file theo mẫu 2026-12-10.

---

## 1. Chuỗi đã chạy trên IEEE Xplore Command Search (All Metadata)

### String A (RQ baseline, 3 blocks: P AND I AND O)
- Date: `2026-12-07T16:38:00+07:00`
- Hits: `0` (có dấu ngoặc kép) · `10` khi bỏ ngoặc kép (9 Conferences, 1 Standards — không xuất để giữ quy tắc cụm từ chính xác)
- Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Quá hẹp (`0` hits); bỏ khối O và mở rộng từ đồng nghĩa/số nhiều theo RBL-1 Step 2.
- Query: `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection"))`

### B1 (2 blocks: P AND I, O dropped)
- Date: `2026-12-07T17:15:00+07:00`
- Hits: `2` (2 Conferences) · Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Vẫn `< 20` hits; mở rộng tiếp bằng B2.
- Query: `(("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation"))`

### B2 (2 blocks: P AND I, expanded synonyms — **EXPORTED**)
- Date: `2026-12-07T16:47:44+07:00`
- Hits: `26` (26/26 Conferences) · Collected: `26` (xuất qua `Export -> Results -> CSV`)
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Chọn làm tập dữ liệu cho `00_raw_records.csv` và `01_all_records.csv` (`> 20` hits, toàn bộ là hội nghị có phản biện, phủ các bài nền tảng như RestTestGen, DeepREST, KAT, TrainTicket Benchmark).
- Query: `(("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI" OR "Swagger") AND ("equivalence partitioning" OR "equivalence class" OR "equivalence classes" OR "invalid input" OR "invalid inputs" OR "black-box testing" OR "black-box test generation" OR "black-box test" OR "negative testing"))`

### B3 (3 blocks: P AND I AND O, expanded synonyms — pilot check)
- Date: `2026-12-07T17:16:00+07:00`
- Hits: `16` (15 Conferences, 1 Book) · Collected: `0`
- Scope: Command Search (All Metadata) · Limit: None
- Reason: Kiểm tra độ phủ khi giữ khối O (`< 20` hits); không gộp vào `01_all_records.csv`.
- Query: `(("REST API" OR "REST APIs" OR "RESTful API" OR "RESTful APIs" OR "web API" OR "OpenAPI") AND ("test case generation" OR "test generation" OR "automated testing" OR "black-box testing" OR "equivalence partitioning" OR "invalid input") AND ("mutation score" OR "mutation testing" OR "fault detection" OR "bug detection"))`

---

## 2. Số bản ghi (hộp đầu phễu PRISMA)

| Nguồn | Query xuất | Kết quả trang web | Đã lấy về | Trùng đã loại | Sau bỏ trùng |
| :--- | :--- | :---: | :---: | :---: | :---: |
| IEEE Xplore | B2 | 26 | 26 | 0 | 26 |

- **Trước khi bỏ trùng (`00_raw_records.csv`):** `26` bản ghi.
- **Bản ghi trùng đã loại:** `0` (theo DOI: `0`, theo tiêu đề chuẩn hóa + năm: `0`). Quan hệ mở rộng giữa `R001` (ICSME 2022) và `R004` (ICST 2020) được kiểm tra ở vòng đọc toàn văn (cả hai đều bị loại `IC-I`).
- **Sau khi bỏ trùng (`01_all_records.csv`):** `26` bản ghi.
- **Kiểm 1 phút (ô trống sau bỏ trùng):** `doi` = `1` (`R008`, không có DOI trong bản xuất IEEE; giữ IEEE URL và đối chiếu theo tiêu đề chuẩn hóa + năm), `abstract` = `0`, `year` = `0`.

---

## 3. Cấu trúc file đã xuất (theo hướng dẫn mới 2026-12-10)

- `00_raw_records.csv`: 26 bản ghi trước bỏ trùng (13 cột chuẩn, UTF-8 có BOM).
- `01_all_records.csv`: 26 bản ghi sau bỏ trùng + 4 cột vòng 1 (`v1_decision`, `v1_reason`, `v1_evidence`, `v1_explanation`; tổng 17 cột). **`v1_decision` chỉ gồm `INCLUDE` hoặc `EXCLUDE` (không dùng `Unsure`).**
- `02_after_screening_v1.csv`: chỉ gồm 4 bản ghi `v1_decision = INCLUDE` đi vào đọc toàn văn + 5 cột vòng 2 (`v2_decision`, `v2_reason`, `near_rq`, `v2_evidence`, `v2_explanation`; tổng 22 cột).
- `03_final_included.csv`: chỉ gồm 1 bản ghi `v2_decision = INCLUDE` (`R020`; tổng 22 cột).
- `SNOWBALL/01_all_records.csv`, `SNOWBALL/02_after_screening_v1.csv`, `SNOWBALL/03_final_included.csv`: bộ file riêng cho nhánh snowballing (thêm cột `seed_id` ngay sau `seed`: 18 cột cho `01`, 23 cột cho `02` và `03`).
- `prisma-flow.md`: sơ đồ PRISMA tách phễu chính và nhánh snowballing kèm bảng đối chiếu `XX`–`KK`.
- *(Các bản PDF mở tải về để đọc toàn văn lưu trong `papers/` và được đưa lên GitHub theo yêu cầu giảng viên; xem danh mục đối chiếu DOI tại `evidence-table.md` mục 1.)*

---

## 4. Lọc vòng 1 (title + abstract + metadata) → `01_all_records.csv`

- **Ngày thực hiện & cập nhật:** 2026-12-09 (lọc lại theo `README.md` mục 8.1, 8.2, 8.3, 8.6, 8.9); 2026-12-11 (chuẩn hóa sang cấu trúc mới 2026-12-10, bỏ nhãn `Unsure` theo yêu cầu của cô).
- **Công cụ:** NotebookLM (gợi ý) + người làm rà soát toàn bộ 26 bản ghi và kiểm tra toàn văn 11 bài nghi ngờ theo yêu cầu của giảng viên.
- **Thứ tự xét:** `IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`. Không áp dụng tiêu chí vòng 2 (`IC-E`, `EC-S`, `EC-N`, `EC-A`) ở vòng 1.
- **Mốc năm `IC-Y >= 2017`:** cả 26 bản ghi đều từ 2017–2026 nên `0` bản ghi bị loại bởi `IC-Y`.
- **Quy tắc quyết định (không dùng `Unsure`):** `EXCLUDE` khi title/abstract/metadata thể hiện rõ vi phạm tiêu chí; `INCLUDE` (chuyển sang đọc toàn văn ở `02`) khi đạt tiêu chí hoặc abstract chưa đủ thông tin để loại.
- **Rà soát false negative (`R020`):** trong đợt kiểm tra chéo toàn văn 11 bài ban đầu loại (`R003, R005, R006, R007, R008, R009, R010, R013, R015, R020, R024`), 10 bài được xác nhận đúng là `EXCLUDE`, riêng `R020` (Gregor et al., IEEE SOSE 2025) cho thấy abstract không đủ chi tiết để loại vì toàn văn kiểm thử black-box REST API microservices và áp dụng phân hoạch lớp tương đương (equivalence class-based selection), nên được xếp `INCLUDE` ở vòng 1 để đưa vào vòng 2.
- **Kiểm chứng trích dẫn nguyên văn (`v1_evidence`):** đã kiểm tra tự động bằng script — `26/26` chuỗi `v1_evidence` tồn tại nguyên văn trong `title + abstract + venue + year + doi` của bản ghi tương ứng.
- **Kết quả vòng 1 (`01_all_records.csv`):**
  - **INCLUDE: `4`** (`R001`, `R004`, `R020`, `R023`) → chuyển sang `02_after_screening_v1.csv`.
  - **EXCLUDE: `22`** (`IC-I`: `11`, `EC-O`: `10`, `IC-P`: `1` [`R015`]).

---

## 5. Lọc vòng 2 (đọc toàn văn) → `02_after_screening_v1.csv` và `03_final_included.csv`

- **Đầu vào:** 4 bản ghi `v1_decision = INCLUDE` (`R001`, `R004`, `R020`, `R023`).
- **Nhật ký tìm PDF (Step 5):**
  - `R001` (`10.1109/ICSME55016.2022.00068`): tải được bản tác giả/mở (`5` trang), lưu cục bộ `papers/Corradini_2022_RestTestGenFramework.pdf` (2026-12-08).
  - `R004` (`10.1109/ICST46399.2020.00024`): tải được bản toàn văn (`11` trang), lưu cục bộ `papers/Viglianisi_2020_RESTTESTGEN.pdf` (2026-12-08).
  - `R020` (`10.1109/SOSE67019.2025.00009`): tải được bản tác giả bài báo IEEE SOSE 2025 (`12` trang, `© 2025 IEEE`), lưu cục bộ `papers/Gregor_2025_TrainTicketBenchmark.pdf` (2026-12-10).
  - `R023` (`10.1109/ICKII58656.2023.10332662`): đã kiểm tra IEEE Xplore (paywalled), Unpaywall (`is_oa=false`), Google Scholar, NTUT repository, CORE, Semantic Scholar, ResearchGate (chỉ có nút *Request full-text PDF*). Tạm ghi `EXCLUDE | EC-A`.
- **Kết quả vòng 2 (`02_after_screening_v1.csv`, verified với NotebookLM + đối chiếu trực tiếp PDF):**
  - **INCLUDE: `1`** — **`R020`** (`near_rq = P I`): 12 trang, kiểm thử chức năng black-box các endpoint REST API trên 37 microservices của TrainTicket (pp. 2–4), áp dụng *equivalence class-based selection* với cả lớp hợp lệ và không hợp lệ (pp. 3–4), có dữ liệu thực nghiệm định lượng (51 lỗi trong Tables I–V, Figs. 2–3). Thiếu `C` và `O`.
  - **EXCLUDE: `3`**: `R001` (`IC-I`), `R004` (`IC-I`), `R023` (`EC-A`, tạm thời).
- **`03_final_included.csv`:** chứa duy nhất `1` bài INCLUDE (`R020`).

---

## 6. Snowballing → `SNOWBALL/01_all_records.csv`, `SNOWBALL/02_after_screening_v1.csv`, `SNOWBALL/03_final_included.csv`

- **Quy trình (theo hướng dẫn 2026-12-10):** chọn 1 seed, đưa **toàn bộ** tài liệu tham khảo (đi lùi, `snowball-back`) và toàn bộ bài trích dẫn seed (đi tới, `snowball-fwd`) vào `SNOWBALL/01_all_records.csv`, lọc 2 vòng giống phễu chính. Nếu seed 1 cho `0` bài INCLUDE thì chọn seed khác từ tập INCLUDE chung của nhóm và làm lại; dừng sau khi có kết quả hoặc tối đa 2 seed. Hai seed dùng chung một bộ file `SNOWBALL/01–03`, phân biệt bằng cột `seed` (DOI) và `seed_id` (`R020` hoặc `Bao_R231`).
- **Cấu trúc cột:** khớp mẫu nhóm — `SNOWBALL/01` có 18 cột (13 cột chuẩn + `seed_id` ngay sau `seed` + 4 cột vòng 1); `SNOWBALL/02` và `SNOWBALL/03` có 23 cột (thêm 5 cột vòng 2).
- **Nguồn metadata & abstract:** danh sách tài liệu tham khảo trong PDF/Crossref, Semantic Scholar Graph API (trích dẫn đi tới và tham khảo đi lùi, truy vấn ngày 2026-12-11), OpenAlex API, arXiv API, kho mở idUS Universidad de Sevilla (`11441/133642`, `11441/165697`), và PDF tác giả (`andrehora.github.io/pub/2024-fse-test-polarity.pdf`).
- **Kiểm chứng trích dẫn nguyên văn (`v1_evidence`):** `191/191` chuỗi `v1_evidence` đã được kiểm tra bằng máy tồn tại nguyên văn trong `title + abstract + venue + year + doi`.

### 6.1. Chọn Seed 1: `R020`
- **Seed 1:** `R020` — *Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket* (Gregor, Skalski, Pretschner, IEEE SOSE 2025, DOI `10.1109/SOSE67019.2025.00009`, `near_rq = P I`).
- **Lý do chọn:** bài `INCLUDE` duy nhất trong phễu chính IEEE Xplore (`03_final_included.csv`), xuất bản 2025 (45 tài liệu tham khảo + 2 bài trích dẫn đi tới trên Semantic Scholar ngày 2026-12-11).

### 6.2. Kết quả Seed 1 (`R020`)
- **Đi lùi (`snowball-back`):** `45` mục (`R027–R071`). **Đi tới (`snowball-fwd`):** `2` mục (`R072–R073`). Tổng: `47` bản ghi.
- **Vòng 1:** **INCLUDE `2`** (`R032` Ref `[6]` Giamattei 2022 QRS; `R038` Ref `[12]` Smith 2023 SOSE); **EXCLUDE `45`** (`EC-D: 2` [`R033 = R015`, `R037 = R004`], `EC-O: 16`, `IC-T: 11`, `IC-Y: 9`, `IC-P: 4`, `IC-I: 3`).
- **Vòng 2:** `R038` (đọc bản mở `arXiv:2306.05895`, 7 trang) → **`EXCLUDE | IC-P`** (Selenium UI + Gatling load testing); `R032` → **`EXCLUDE | EC-A`** (tạm thời, IEEE paywalled / IRIS UniNA HTTP 403 / ResearchGate request-only).
- **Kết quả Seed 1 (`R020`):** **`0` bài INCLUDE** → thực hiện quy tắc thử lại, chọn Seed 2 từ tập `INCLUDE` chung của nhóm.

### 6.3. Chọn Seed 2: `Bao_R231` (từ tập `INCLUDE` chung của nhóm, chưa ai snowball)
- **Seed 2:** `Bao_R231` — *RESTest: automated black-box testing of RESTful web APIs* (Alberto Martin-Lopez, Sergio Segura, Antonio Ruiz-Cortés, ACM SIGSOFT ISSTA 2021, DOI `10.1145/3460319.3469082`, `near_rq = P I`).
- **Lý do chọn (đối chiếu 4 điều kiện Bước 7):**
  1. **Đã INCLUDE ở vòng 2:** nằm trong `DANG_NHAT_THIEN_BAO/SLR/03_final_included.csv` (`R231`, `v2_decision = INCLUDE`, `near_rq = P I`) và cũng được xác nhận `INCLUDE` độc lập ở nhánh snowball của Thịnh (`R178`); chưa có thành viên nào trong nhóm chọn làm seed snowballing (Thịnh đã chọn `R007` và `R001`).
  2. **Sát RQ (`near_rq`):** `P I`, trực tiếp giới thiệu framework **RESTest** gắn với RQ `SP27-W4-05`.
  3. **Loại paper / năm:** bài báo hội nghị hạng A (ACM ISSTA 2021), có cả 25 tài liệu tham khảo (Crossref) lẫn 119 bài trích dẫn đi tới trải dài 2021–2026 (gồm 30 bài mới năm 2026 trong 12 tháng gần nhất).
  4. **Số trích dẫn:** `119` citations trên Semantic Scholar (`19.8` citation/năm), nằm trọn trong khoảng chuẩn **10–200** của Bước 7 (cao hơn ứng viên cùng tập `Bao_R232` 58 citations / `11.6` citation/năm).

### 6.4. Kết quả Seed 2 (`Bao_R231`)
- **Đi lùi (`snowball-back`):** `25` tài liệu tham khảo từ Crossref/Semantic Scholar (`R074–R098`).
- **Đi tới (`snowball-fwd`):** `119` bài trích dẫn `Bao_R231` trên Semantic Scholar ngày 2026-12-11 (`R099–R217`, gồm 30 bài năm 2026). Tổng: `144` bản ghi.
- **Vòng 1 (`SNOWBALL/01_all_records.csv`):**
  - **INCLUDE: `8`** — `R088` (Ref `[15]` Ed-douibi 2018 EDOC), `R094` (Ref `[21]` RESTest ICSOC 2020), `R100` (Cite `[2]` HttpMutator TOSEM 2026), `R126` (Cite `[28]` APIDiffer PACMPL 2026), `R141` (Cite `[43]` EmRest FSE 2025), `R157` (Cite `[59]` REST API Functional Tester 2025), `R194` (Cite `[96]` Online Testing ESEC/FSE 2022), `R212` (Cite `[114]` RapiTest Procedia CS 2023).
  - **EXCLUDE: `136`** — `EC-D: 8` (`R084 = R035`, `R086 = R036`, `R098 = R004/R037`, `R101 = R072`, `R118 = R005`, `R121 = R013`, `R170 = R010`, `R207 = R171` trùng `arXiv:2402.05102`), `EC-O: 49`, `IC-I: 33`, `IC-T: 31`, `IC-P: 12`, `IC-Y: 2`, `IC-L: 1` (`R214` tiếng Tây Ban Nha).
- **Vòng 2 (`SNOWBALL/02_after_screening_v1.csv`):**
  - **INCLUDE: `3`** (đều đọc trực tiếp toàn văn PDF mở với số trang trích dẫn chính xác):
    - **`R094`** (*RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*, ICSOC 2020, `10.1007/978-3-030-65310-1_33`, PDF mở trên idUS Sevilla 16 trang) → **`INCLUDE`, `near_rq = P I`**: sinh hệ thống cả bộ test hợp lệ (*nominal*, thỏa mãn ràng buộc IDL) và không hợp lệ (*faulty*, vi phạm tham số hoặc phụ thuộc liên tham số) với 4,278 lỗi phát hiện trên 6 API thương mại (Tables 1–3, pp. 3, 7, 11–12).
    - **`R126`** (*When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*, PACMPL 2026, `10.1145/3798219`, PDF mở `arXiv:2603.06029`, 31 trang) → **`INCLUDE`, `near_rq = P I`**: kiểm thử black-box theo đặc tả cho RESTful Beacon APIs & JSON-RPC APIs của Ethereum, sinh 5 syntactic-invalid + 5 syntactic-valid + 10 semantic-valid mỗi API theo 3 nhóm vi phạm hợp lệ/không hợp lệ, phát hiện 72 lỗi thật trên 11 Ethereum clients (pp. 111:7, 111:9, 111:14–17, 111:23).
    - **`R194`** (*Online testing of RESTful APIs: promises and challenges*, ESEC/FSE 2022, `10.1145/3540250.3549144`, PDF mở trên idUS Sevilla 13 trang) → **`INCLUDE`, `near_rq = P I`**: nghiên cứu thực nghiệm black-box online testing bằng RESTest trên 13 API công nghiệp (1.1M test cases, 389K failures, 147 lỗi xác nhận trong 11 APIs), kết hợp chiến lược sinh dữ liệu hợp lệ (CDG/CD/CBT: 76 lỗi) và không hợp lệ (DP/FD: 81 lỗi) (pp. 411, 414–416).
  - **EXCLUDE: `5`** (`EC-A`, tạm thời — đều đã ghi nhận chi tiết nỗ lực truy xuất ngày 2026-12-11): `R088` (IEEE paywalled), `R157` (ACM paywalled), `R100` & `R141` (ACM DL trả HTTP 403 với truy xuất tự động, chưa có bản arXiv), `R212` (ScienceDirect & RUN UNL trả HTTP 403 với truy xuất tự động).
- **Kết quả Seed 2 (`Bao_R231`):** **`3` bài INCLUDE** (`R094`, `R126`, `R194`) → **dừng snowballing**.

### 6.5. Bảng tổng hợp snowballing

| Seed (DOI) | Hướng | Số mục | Thêm vào 01 | INCLUDE vòng 1 | Đọc toàn văn (02) | Include cuối (03) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| R020 (`10.1109/SOSE67019.2025.00009`) | backward | 45 | 45 | 2 | 2 | 0 |
| R020 (`10.1109/SOSE67019.2025.00009`) | forward | 2 | 2 | 0 | 0 | 0 |
| Bao_R231 (`10.1145/3460319.3469082`) | backward | 25 | 25 | 2 | 2 | 1 |
| Bao_R231 (`10.1145/3460319.3469082`) | forward | 119 | 119 | 6 | 6 | 2 |
| **Tổng** | | **191** | **191** | **10** | **10** | **3** |

---

## 7. Rà soát bổ sung cho RBL-2 (Kiểm chứng RQ & GAP) → `rq-check.md`

### 7.1. Rà nghiên cứu mạnh nhất 12 tháng gần đây (2025–2026) — Việc 4 Bước 2
- **Ngày thực hiện:** `2026-12-14` (kết hợp dữ liệu trích dẫn đi tới từ Semantic Scholar đã truy vấn ngày `2026-12-11`).
- **Phạm vi & chuỗi truy vấn nguyên văn:**
  1. **Lớp L2 (Semantic Scholar forward citations của `Bao_R231` `10.1145/3460319.3469082`, 2026-12-11):** tổng `119` bài trích dẫn, trong đó lọc riêng cửa sổ 12 tháng gần đây thu được **`30` bài xuất bản năm 2026** và **`22` bài năm 2025** (toàn bộ metadata lưu trong `SNOWBALL/01_all_records.csv`, mã `R099–R160`).
  2. **Xác minh web học thuật bổ sung (2026-12-14):**
     - Query 1: `"RESTestBench" REST API benchmark arXiv 2026` → xác nhận thông tin bản `arXiv:2604.25862` (accepted EASE 2026) và kho mã nguồn `https://github.com/casablancahotelsoftware/RESTestBench`.
     - Query 2: `"Black-Box Mutation Testing of Web APIs" TOSEM 2026 Xu Martin-Lopez` → xác nhận thông tin bài báo `R100` (ACM TOSEM 2026, `10.1145/3861082`) và công cụ `HttpMutator`.
- **Các bài mạnh nhất 2025–2026 được chọn đưa vào bảng đối chiếu `rq-check.md` (4 bài):**
  - `R126` (Ma et al., PACMPL / OOPSLA 2026, `10.1145/3798219`) — *APIDiffer* (`INCLUDE` cá nhân; top venue OOPSLA 2026, sinh test hợp lệ + không hợp lệ từ đặc tả API).
  - `R119` (Kogler et al., `arXiv:2604.25862`, accepted EASE 2026) — *RESTestBench* (bị loại `IC-T` preprint ở SLR nhưng là benchmark gốc và metric `requirement-based mutation score` trực tiếp trong RQ).
  - `R100` (Xu et al., ACM TOSEM 2026, `10.1145/3861082`) — *Black-Box Mutation Testing of Web APIs (HttpMutator)* (top venue TOSEM 2026, gần nhất về chủ đề mutation testing black-box cho Web API).
  - `R141` (Xu et al., Proc. ACM Softw. Eng. / FSE 2025, `10.1145/3728964`) — *EmRest* (top venue FSE 2025, có ablation trực tiếp giữa test hợp lệ và *Exceptional Testing* không hợp lệ).
- **Lý do không chọn các bài 2026 khác vào bảng đối thủ gần nhất:** `R101` (*RESTberus*, benchmark trace microservice, không sinh input EP), `R112` (*APIPilot*, preprint LLM suy diễn dependency), `R114` (*RESTOR*, sinh test oracle/assertion bằng RL), `R115` (*BackendForge*, benchmark sinh mã backend), `R117` (*BACScout*, kiểm thử bảo mật phân quyền BAC), `R118` (*R005*, báo cáo kinh nghiệm triển khai công nghiệp).

### 7.2. Kiểm tra kết quả âm tính ("vì sao gap còn trống") — Bước 2
- **Ngày thực hiện:** `2026-12-14`
- **Query nguyên văn:** `"equivalence partitioning" "REST API" ("negative result" OR "did not improve" OR "no improvement" OR "mutation score")`
- **Nguồn:** Tìm kiếm web học thuật tổng hợp.
- **Kết quả:** Không phát hiện nghiên cứu nào công bố kết quả âm tính khẳng định việc thêm lớp tương đương không hợp lệ vào EP không cải thiện *requirement-based mutation score* trên REST API. Các bằng chứng gần nhất chỉ cho thấy mở rộng độ sâu tổ hợp $t$-wise vượt quá 1-wise trên cùng tập phân hoạch thường không cải thiện thêm mutation score do trùng lặp lớp tương đương. Kết quả đã ghi vào `rq-check.md` mục 2.
