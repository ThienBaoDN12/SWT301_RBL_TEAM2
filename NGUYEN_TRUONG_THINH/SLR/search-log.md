# search-log.md

- Công cụ: SLR Metadata Collector 1.1.0 (extension trình duyệt, chế độ "trang đang mở": đọc danh sách kết quả trên trang nguồn bạn đã search, lấy metadata qua API Crossref/IEEE/Semantic Scholar, bổ sung abstract qua OpenAlex/Semantic Scholar)
- Thời điểm chạy: 2026-12-07T14:27:25.714Z → 2026-12-07T14:28:09.678Z
- Search string gốc: `("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection")`
- Nguồn đã chọn (theo thứ tự chạy): ACM Digital Library
- Số bản ghi tối đa mỗi nguồn: ACM: tất cả kết quả trên trang; IEEE/Semantic Scholar: 1000
- Cách lấy ACM: đọc trang kết quả ACM DL đang mở (tự tải các trang kết quả tiếp theo), metadata qua Crossref theo DOI; Bổ sung abstract thiếu từ OpenAlex theo DOI: có; Tìm abstract còn thiếu theo tiêu đề: có
- Trạng thái: HOÀN TẤT, không có lỗi.
- API key: không ghi vào log (trong URL đã thay bằng ***).

## 1. Chuỗi đã gửi đi cho từng nguồn

| Nguồn | Chuỗi đã gửi | Request đầu tiên (đã che key) | Lấy lúc |
|---|---|---|---|
| ACM Digital Library | `("REST API" OR "web API" OR RESTestBench OR "OpenAPI") AND ("equivalence partitioning" OR "equivalence class" OR "invalid input" OR "black-box test generation") AND ("mutation score" OR "mutation testing" OR "fault detection")` | https://dl.acm.org/action/doSearch?AllField=%28%22REST+API%22+OR+%22web+API%22+OR+RESTestBench+OR+%22OpenAPI%22%29+AND+%28%22equivalence+partitioning%22+OR+%22equivalence+class%22+OR+%22invalid+input%22+OR+%22black-box+test+generation%22%29+AND+%28%22mutation+score%22+OR+%22mutation+testing%22+OR+%22fault+detection%22%29&startPage=1&pageSize=50 | 2026-12-07T14:27:25.714Z |

## 2. Số bản ghi (hộp đầu phễu PRISMA)

| Nguồn | API báo tổng | Đã lấy về | Số request |
|---|---|---|---|
| ACM Digital Library | 80 | 80 | 2 |

- **Trước khi bỏ trùng: 80 bản ghi**
- Bản ghi trùng đã loại: 0 (theo DOI: 0, theo tiêu đề đã chuẩn hoá: 0)
- **Sau khi bỏ trùng: 80 bản ghi**
- Kiểm 1 phút (ô trống sau bỏ trùng): doi 0, abstract 64, year 0. Cột abstract trống quá nửa: cần lấy abstract từ OpenAlex/Semantic Scholar theo DOI.
- Ghi chú (người làm): 64 ô abstract trống đều là cả cuốn kỷ yếu (không phải bài báo, không có abstract); 16/16 bài báo đều có abstract. Các cuốn này bị loại ở vòng 1 theo IC-T.
- Bổ sung 2026-12-08 (theo yêu cầu điền đủ abstract): mở trang của từng cuốn kỷ yếu trên ACM DL (`https://dl.acm.org/doi/proceedings/<DOI>`) và lấy đoạn mô tả đầu cuốn (front matter, thường là lời chào mừng của ban tổ chức). Lấy được 23/64 cuốn; 41 cuốn trang ACM không có đoạn mô tả nên vẫn để trống. Các đoạn này được ghép theo DOI, giữ nguyên record_id và quyết định vòng 1, và có tiền tố `[ACM proceedings front matter, not a paper abstract]` trong cột abstract vì đây KHÔNG phải abstract của một bài báo. Sau bổ sung: abstract trống 41/80 (đều là cuốn kỷ yếu), 16/16 bài báo có abstract.
- Quy tắc bỏ trùng: khoá chính là DOI (đã bỏ tiền tố https://doi.org/, viết thường); bản ghi không có DOI thì so tiêu đề đã chuẩn hoá (chữ thường, bỏ dấu câu, gộp khoảng trắng). Giữ bản xuất hiện trước theo thứ tự chạy nguồn; trường trống được bổ sung từ bản trùng.
- Bổ sung abstract: 2/3 bản ghi thiếu abstract (có DOI) đã được bổ sung từ OpenAlex.
- Tìm abstract theo tiêu đề: 1 bản ghi cần tìm; tìm được 1 (OpenAlex 0, Semantic Scholar 1); không tìm thấy 0; lỗi 0.
- Quy tắc nhận: tiêu đề trả về phải giống tiêu đề bản ghi sau chuẩn hoá (chữ thường, bỏ dấu câu, gộp khoảng trắng), hoặc một bên là phần đầu của bên kia và dài ≥ 90%. Cột Abstract Source ghi "OpenAlex (title match)" hoặc "Semantic Scholar (title match)".

## 3. Ghi chú từng nguồn

**ACM Digital Library**

- Đọc từ trang ACM: 80 kết quả (theo loại: research-article 16, proceeding 61, (không ghi loại) 3).
- Metadata lấy qua API Crossref theo DOI (4 request): 78/80 DOI có trên Crossref. Không có trên Crossref (giữ thông tin đọc từ trang ACM): 10.5555/3606010, 10.5555/3571885.
- 0 kết quả trên trang không có DOI (giữ thông tin đọc từ trang ACM).
- 64 kết quả là CẢ CUỐN KỶ YẾU/SÁCH (ACM tìm cả toàn văn nên một bài bên trong khớp là cả cuốn hiện ra). Các mục này không có abstract; nên loại ở bước sàng lọc.
- Khớp: ACM báo 80 kết quả, extension lấy đủ 80.

## 4. Kiểm chứng trước khi dùng kết quả

### 4.1. Số bản ghi công cụ lấy được so với số kết quả trang web của nguồn

Mở link "Trang web" với cùng query, điền số trang web báo vào cột trống; nếu lệch thì ghi lý do.

| Nguồn | API báo | Công cụ lấy | Trang web (mở để so) | Số trên trang web (điền tay) | Nhận xét tự động / lý do lệch |
|---|---|---|---|---|---|
| ACM Digital Library | 80 | 80 | https://dl.acm.org/action/doSearch?AllField=%28%22REST+API%22+OR+%22web+API%22+OR+RESTestBench+OR+%22OpenAPI%22%29+AND+%28%22equivalence+partitioning%22+OR+%22equivalence+class%22+OR+%22invalid+input%22+OR+%22black-box+test+generation%22%29+AND+%28%22mutation+score%22+OR+%22mutation+testing%22+OR+%22fault+detection%22%29&startPage=1&pageSize=50 |  | Khớp: ACM báo 80 kết quả, extension lấy đủ 80. |

### 4.2. Mở ngẫu nhiên 5 bản ghi, đối chiếu tiêu đề, năm, DOI với trang gốc

Công cụ đã tự tra DOI ở cơ quan đăng ký DOI (Crossref/DataCite). Bạn vẫn nên mở URL và đánh dấu [x] khi đã tự đối chiếu.

| Tự kiểm | record_id | Tiêu đề (công cụ) | Năm | DOI | Tra DOI | Tiêu đề khớp | Năm khớp (±1) | Kết quả |
|---|---|---|---|---|---|---|---|---|
| [ ] | R012 | AST '24: Proceedings of the 5th ACM/IEEE International Conference on Automation of Software Test (AST 2024) | 2024 | 10.1145/3644032 | Crossref: "Proceedings of the 5th ACM/IEEE International Conference on Automation of Software Test (AST 2024)" (2024) | có | có | Khớp |
| [ ] | R040 | ASIA CCS '26: Proceedings of the ACM Asia Conference on Computer and Communications Security | 2026 | 10.1145/3779208 | Crossref: "Proceedings of the ACM Asia Conference on Computer and Communications Security" (2026) | có | có | Khớp |
| [ ] | R022 | MODELS '26: Proceedings of the ACM/IEEE 29th International Conference on Model Driven Engineering Languages and Systems | 2026 | 10.1145/3822455 | Crossref: "Proceedings of the ACM/IEEE 29th International Conference on Model Driven Engineering Languages and Systems" (2026) | có | có | Khớp |
| [ ] | R001 | Black-Box Mutation Testing of Web APIs | 2026 | 10.1145/3861082 | Crossref: "Black-Box Mutation Testing of Web APIs" (2026) | có | có | Khớp |
| [ ] | R009 | Open Problems in Fuzzing RESTful APIs: A Comparison of Tools | 2023 | 10.1145/3597205 | Crossref: "Open Problems in Fuzzing RESTful APIs: A Comparison of Tools" (2023) | có | có | Khớp |

### 4.3. Chạy lại cùng query ra cùng số bản ghi

| Nguồn | Lần trước | API báo (trước → nay) | Lấy về (trước → nay) | Kết quả |
|---|---|---|---|---|
| ACM Digital Library | 2026-12-07T14:20:44.090Z | 80 → 80 | 80 → 80 | Giống nhau |

## 5. Các bản ghi trùng đã loại

(Không có.)

## 6. File đã xuất

- Cấu trúc file theo hướng dẫn của cô (2026-12-10): `01_all_records.csv` = tất cả bản ghi kèm quyết định vòng 1 (`v1_decision` INCLUDE/EXCLUDE); `02_after_screening_v1.csv` = các bản ghi đọc toàn văn kèm `v2_decision`; `03_final_included.csv` = chỉ các bài INCLUDE cuối cùng. Snowballing là một bộ 01/02 riêng trong thư mục `SNOWBALL/`. Cập nhật 2026-12-11 (theo cô): chỉ có **một** file `03_final_included.csv` chứa tất cả bài INCLUDE của phễu chính và snowballing; đã gộp và xóa `SNOWBALL/03_final_included.csv`.
- Lần xuất đầu (2026-12-07):

- `SLR_papers_2026-12-07.xls`: 80 bản ghi sau bỏ trùng, đúng định dạng file mẫu (14 cột).
- `00_raw_records.csv`: 80 bản ghi trước bỏ trùng, 13 cột chuẩn, UTF-8 có BOM.
- `01_all_records.csv`: 80 bản ghi sau bỏ trùng, 13 cột chuẩn, UTF-8 có BOM.

## 7. Bản ghi chưa tìm được abstract theo tiêu đề

- (không có)

## 9. Lọc vòng 1 (title + abstract + metadata) → ghi trong `01_all_records.csv`

- Ngày: 2026-12-09 (làm lại theo README cập nhật ngày 2026-12-09 của nhóm trưởng, mục 8.1, 8.2, 8.3, 8.6, 8.9); chuyển sang cấu trúc file mới ngày 2026-12-10.
- Công cụ: NotebookLM (chỉ là gợi ý; người làm chịu trách nhiệm xem lại). Nguồn đưa vào: `README.md` và 80 bản ghi. Chạy theo lô 20 bản ghi, yêu cầu trả `v1_evidence` (trích nguyên văn) và `v1_explanation`.
- Thứ tự xét: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I. Không xét IC-E, EC-S, EC-N, EC-A ở vòng này.
- IC-Y: mốc 2017 (người làm xác nhận ngày 2026-12-09 theo thống nhất của nhóm).
- Quy tắc quyết định: EXCLUDE khi title/abstract/metadata cho thấy rõ bản ghi vi phạm một tiêu chí; INCLUDE (đi tiếp sang đọc toàn văn) khi bản ghi đạt các tiêu chí hoặc abstract chưa đủ để loại. Không còn nhãn "Unsure" theo yêu cầu của cô; các bản ghi trước đây ghi Unsure nay là INCLUDE ở vòng 1.
- `v1_reason` chỉ ghi một mã chính; `v1_evidence` là cụm từ trích nguyên văn từ title/abstract/metadata (đã kiểm tra bằng máy: cả 80 câu trích đều có thật trong bản ghi).
- Kiểm tra lại ngày 2026-12-09 (theo yêu cầu của cô: xem lại các quyết định có thể sai): R007 và R018 chuyển từ EXCLUDE IC-P sang đọc toàn văn vì abstract không đủ để loại (R007: "with a particular focus on domain-driven RESTful API services"; R018: "APIDiffer transforms API specifications into comprehensive test suites").
- Kết quả vòng 1 (cột `v1_decision` trong 01): **INCLUDE 9** (R001, R004, R005, R007, R009, R018, R019, R025, R034); **EXCLUDE 71** (IC-T 62, IC-P 5, IC-Y 3, EC-O 1).

## 10. Bổ sung abstract cho 64 cuốn kỷ yếu (2026-12-08)

- 23/64 cuốn: đoạn giới thiệu đầu cuốn (front matter) lấy trên trang của cuốn ở ACM DL, ghi rõ "[ACM proceedings front matter, not a paper abstract]".
- 41/64 cuốn còn trống: đã kiểm tra nguồn thứ ba nhưng không có đoạn mô tả nào chính xác, nên để trống, không tự viết. Cụ thể:
  - ACM DL: trang của 41 cuốn này không có front matter.
  - Crossref: không có trường abstract cho 41 cuốn.
  - DBLP: không lưu abstract.
  - OpenAlex: có chữ cho 10/41 cuốn nhưng đều sai. 6 cuốn mang abstract của một bài lẻ khác (MODELS '26, ICSE '26, ICSE-NIER '24, SAC '23, RAID '23, CHI '23). 3 cuốn chỉ lặp lại tên cuốn hoặc ISBN (ACSAC '22, ARES '23, CPS-IoT Week '23). R040 ASIA CCS '26 mang lời chào của ASIACCS 2019 (Auckland), không phải bản 2026.
- Lấy các bài bên trong cuốn (theo hướng dẫn của cô: cuốn kỷ yếu gồm nhiều bài, vào DOI của cuốn để lấy từng bài và abstract):
  - Cách làm: DOI của bài trong cuốn ACM bắt đầu bằng DOI của cuốn (vd cuốn 10.1145/3644032 có bài 10.1145/3644032.3644443). Tìm trên OpenAlex với `filter=doi_starts_with:<DOI cuốn>.` và cùng search string (String A), rồi chỉ giữ bài có search string trong tiêu đề + abstract. Công cụ: SLR Metadata Collector 1.2.0, chạy 2026-12-08T08:26Z, có OpenAlex API key, 64 request.
  - Kết quả: OpenAlex chỉ có 3 bài khớp search string (ở tiêu đề, abstract hoặc toàn văn), mỗi bài trong một cuốn: R024 ICSE '26, R047 ASE '22, R071 CCS '24. Cả 3 không có đủ 3 khối của search string trong tiêu đề + abstract nên không giữ. 61 cuốn còn lại không có bài nào khớp.
  - Hai cuốn có DOI 10.5555 (R032 ICSE '23, R078 SC '22) không có trên Crossref; OpenAlex không trả bài nào theo tiền tố DOI này.
  - Kết luận: không có bài mới nào từ bên trong 64 cuốn. `01_all_records.csv` và `02_after_screening_v1.csv` giữ nguyên 80 bản ghi; lần chạy lại cho cùng 80 kết quả ACM (xem kiểm chứng 4.3: 80 → 80, giống nhau).

## 11. Lọc vòng 2 (đọc toàn văn) → `02_after_screening_v1.csv` và `03_final_included.csv`

- Ngày: 2026-12-09. Đầu vào: 9 bản ghi INCLUDE ở vòng 1. Đã tải đủ PDF của 16 bài báo trong 80 kết quả (PDF giữ ở máy, không đưa lên repo vì chưa có quyền chia sẻ, README 8.7).
- Tiêu chí: xét lại IC-P, IC-I trên toàn văn, sau đó IC-E → EC-S → EC-N → EC-A. IC-I đọc theo nghĩa rộng như cô hướng dẫn: bài có khái niệm của khối I trong search string (equivalence partitioning / equivalence class / invalid input) hoặc cơ chế chia giá trị đầu vào thành nhóm hợp lệ và không hợp lệ cho request gửi tới API.
- Công cụ:
  - NotebookLM (2026-12-09): nguồn gồm README, file quy tắc lọc và PDF của 16 bài; yêu cầu trả quyết định + mã + câu trích nguyên văn có số trang.
  - Người làm (có Claude hỗ trợ đọc PDF) kiểm tra lại từng câu trích với PDF. Lỗi của NotebookLM đã sửa: R018 bị loại IC-P với lý do "chỉ JSON-RPC", nhưng toàn văn ghi các API được kiểm thử "are RESTful APIs rather than JSON-RPC" (p. 111:7); R007 bị loại theo abstract nhưng toàn văn có "Input selection uses equivalence partitioning and boundary value analysis" (p. 3); sai số trang của R001 và R004; câu trích của R025 thiếu chữ "Therefore,".
- `02_after_screening_v1.csv` (9 dòng, thêm cột `v2_decision`, `v2_reason`, `near_rq`, `v2_evidence`, `v2_explanation`):
  - INCLUDE 3: R001 (near_rq P I O), R007 (P I O), R018 (P I; đo bằng số lỗi tìm được, không dùng mutation score nên thiếu O).
  - EXCLUDE 6, đều IC-I: R004, R005, R009, R019, R025, R034 (sinh test bằng search-based/fuzzing/white-box, không có cơ chế chia lớp giá trị hợp lệ/không hợp lệ).
- `03_final_included.csv`: 3 bài INCLUDE của phễu chính (R001, R007, R018), `source` = search. Từ 2026-12-11 file này chứa thêm 3 bài INCLUDE của snowballing (xem mục 12), tổng 6 dòng.
- Lưu ý: không bài nào trong 3 bài có C (đường cơ sở chỉ dùng lớp hợp lệ); đã kiểm tra trong PDF.

## 12. Snowballing → bộ file riêng `SNOWBALL/01_all_records.csv`, `SNOWBALL/02_after_screening_v1.csv`; bài INCLUDE ghi vào file chung `03_final_included.csv`

- Cách làm theo hướng dẫn của cô (2026-12-10): chọn 1 seed, đưa **tất cả** tài liệu tham khảo (đi lùi) và các bài trích dẫn seed (đi tới) vào 01, lọc 2 vòng giống phễu chính. Nếu seed cho 0 bài INCLUDE thì chọn seed khác và làm lại; nếu vẫn 0 thì dừng. Hai seed dùng chung một bộ file, phân biệt bằng cột `seed` (DOI của seed), cột `seed_id` (R007 hoặc R001, thêm theo yêu cầu của người làm cho dễ lọc) và cột `query` (ghi số thứ tự tài liệu tham khảo trong PDF của seed).
- Cột: 01 = 13 cột chuẩn + `seed_id` (ngay sau `seed`) + `v1_decision`, `v1_reason`, `v1_evidence`, `v1_explanation`; 02 = cột của 01 + `v2_decision`, `v2_reason`, `near_rq`, `v2_evidence`, `v2_explanation`; 03 (file chung `SLR/03_final_included.csv`) = cột của 02, chỉ dòng INCLUDE; 3 dòng của phễu chính để trống `seed_id`. `source` = snowball-back (tài liệu tham khảo) hoặc snowball-fwd (bài trích dẫn seed).
- Metadata và abstract: OpenAlex (theo `referenced_works` của seed, trường `abstract_inverted_index`), Semantic Scholar khi OpenAlex thiếu abstract, trang của nhà xuất bản/kho mở (Springer, idUS, CEUR) khi cả hai thiếu. Mục web/công cụ/tài liệu không có trên OpenAlex lấy theo danh sách tham khảo của seed (`database` = "Seed reference list"). Khi năm/venue trên OpenAlex khác danh sách tham khảo, dùng theo danh sách tham khảo.
- Mọi `v1_evidence` đã được kiểm tra bằng máy là có thật trong title + abstract + venue + year + doi của dòng đó.

### 12.1. Chọn seed 1: R007

- Seed: R007, Req2Test (DOI 10.1145/3748522.3780013).
  - Ứng viên: 3 bài INCLUDE của phễu chính. R001 và R007 có near_rq P I O (3/4), cùng khớp cả I và O; R018 chỉ P I.
  - Phá hoà theo thứ tự của cô: số citation/năm. Semantic Scholar (xem ngày 2026-12-10): R007 có 3 citation, R001 có 0 (ACM DL: R007 1, R001 0). Cả hai xuất bản 2026 nên R007 = 3 > R001 = 0. Chọn R007.
  - Lưu ý: cả 3 bài INCLUDE đều xuất bản năm 2026 nên chưa bài nào đạt 10–200 citation; chọn bài tốt nhất theo các tiêu chí còn lại.

### 12.2. Seed R007: kết quả

- Đi lùi: 41 mục trong danh sách tham khảo của PDF seed (Semantic Scholar ghi "48 References" nhưng chỉ hiện 36 mục, nên dùng danh sách trong PDF). Đi tới: 3 bài trích dẫn seed (Semantic Scholar Citations, 2026-12-10). Tất cả 44 mục được đưa vào 01.
- ID: giữ R081–R087 đã cấp trước đó, các mục còn lại R088–R124.
- Vòng 1: **INCLUDE 1** (R081, AutoRestTest: công cụ black-box cho REST API, abstract chưa cho biết cách chọn đầu vào); **EXCLUDE 43**: IC-Y 17, IC-P 13, EC-O 7, IC-T 4, EC-D 2 (tham khảo [11] trùng [10]; [12] là gói dữ liệu Zenodo của chính seed).
  - R106 (tham khảo [24], Computer Standards & Interfaces): trang ScienceDirect bị chặn với công cụ; abstract do người làm chép từ ScienceDirect ngày 2026-12-10 → EXCLUDE IC-P.
- Vòng 2: R081 → EXCLUDE IC-I. Bộ mutator chỉ sinh request không hợp lệ một cách ngẫu nhiên: "The mutator’s purpose is to generate invalid requests to uncover unexpected behaviors (e.g., 500 responses)." (p. 7).
- Kết quả seed R007: **0 bài INCLUDE** → chọn seed tiếp theo.

### 12.3. Seed R001: kết quả

- Seed 2: R001, Black-Box Mutation Testing of Web APIs (DOI 10.1145/3861082), bài INCLUDE còn lại có near_rq P I O.
- Đi lùi: 87 mục trong danh sách tham khảo của PDF seed (OpenAlex `referenced_works` có 63 mục, 61 tra được; các mục còn lại là trang web, công cụ, tài liệu). Đi tới: 0 bài trích dẫn R001 (OpenAlex cited_by_count 0, Semantic Scholar 0, ngày 2026-12-10).
- ID: R125–R211, theo thứ tự tài liệu tham khảo (record_id = R(124 + số tham khảo), ví dụ tham khảo [53] là R177).
- Vòng 1: **INCLUDE 6**: R143 [19], R147 [23], R177 [53], R178 [54], R179 [55], R204 [80]. **EXCLUDE 81**: IC-I 26, IC-T 25, IC-Y 13, IC-P 8, EC-O 5, EC-D 3 ([6] = R025, [87] = R009 của phễu chính; [45] = R081 của seed R007), IC-L 1 ([77] tiếng Tây Ban Nha, JISBD 2022).
  - R198 [74] APIACE → EXCLUDE IC-T: DOI 10.1109/ICSA53651.2022.00025 trong danh sách tham khảo không được đăng ký ở doi.org (responseCode 100); không có trên Crossref, OpenAlex, Semantic Scholar (2026-12-10). Không xác minh được đây là một bài báo có thật nên người làm quyết định loại ngay ở vòng 1 theo IC-T (2026-12-10), thay vì đưa sang vòng 2.
- Vòng 2 (đọc toàn văn):
  - R177 [53] RESTest ICSOC 2020, R178 [54] RESTest ISSTA 2021, R179 [55] Online testing FSE 2022: đọc bản mở trên kho idUS (Universidad de Sevilla) → **INCLUDE, near_rq P I**. Cả 3 chia request thành hợp lệ (nominal) và không hợp lệ (faulty, mong đợi lỗi 4XX); kết quả đo bằng số lỗi/bug, không phải mutation score (thiếu O); không có đường cơ sở chỉ dùng lớp hợp lệ (thiếu C).
  - R143 [19] STVR 2022, R204 [80] RESTTESTGEN ICST 2020, R147 [23] EDOC 2018: **EXCLUDE EC-A (tạm thời)**. Bản của nhà xuất bản (Wiley/IEEE) phải trả phí; OpenAlex và Semantic Scholar ghi "closed"; trên kho IRIS Verona, [19] có stvr2022.pdf và main.pdf (pre-print), [80] có main.pdf (post-print) nhưng đều "Accesso ristretto", chỉ người dùng được cấp quyền mới mở được (người làm kiểm tra trên trình duyệt, 2026-12-10); [23] không có bản trên kho nào. Có thể bấm "Richiedi una copia" để xin tác giả; nếu nhận được PDF sẽ đọc và cập nhật.
- Kết quả seed R001: **3 bài INCLUDE** (R177, R178, R179) → dừng snowballing.

### 12.4. Bảng tổng hợp snowballing

| Seed (DOI) | Hướng | Số mục | Thêm vào 01 | INCLUDE vòng 1 | Đọc toàn văn (02) | Include cuối (03) |
|---|---|---|---|---|---|---|
| R007 (10.1145/3748522.3780013) | backward | 41 | 41 | 1 | 1 | 0 |
| R007 (10.1145/3748522.3780013) | forward | 3 | 3 | 0 | 0 | 0 |
| R001 (10.1145/3861082) | backward | 87 | 87 | 6 | 6 | 3 |
| R001 (10.1145/3861082) | forward | 0 | 0 | 0 | 0 | 0 |
| **Tổng** | | **131** | **131** | **7** | **7** | **3** |

- Công cụ AI đã dùng: Claude (2026-12-10). Việc đã làm: lấy metadata/abstract qua OpenAlex, Semantic Scholar, idUS, CEUR; đề xuất quyết định vòng 1 và vòng 2 kèm câu trích; đọc toàn văn bản mở của [53], [54], [55] (idUS) và [82] (CEUR). Người làm đã xem lại và quyết định từng bài.

## 13. Rà nghiên cứu mạnh nhất 12 tháng gần đây (RBL-2, Bước 2 việc 4) — 2026-12-14

- Nguồn: OpenAlex API (truy cập ngày 2026-12-14).
- Truy vấn nguyên văn: `title_and_abstract.search: ("REST API" OR "RESTful" OR "web API" OR OpenAPI) AND (test OR testing) AND ("mutation" OR "equivalence partitioning" OR "invalid input" OR "requirement")`, lọc `from_publication_date: 2025-12-01`, sắp theo `cited_by_count` giảm dần.
- Số kết quả: 214.
- Thứ tự chọn: cùng bài toán/metric (REST API + requirement + mutation score) → venue/benchmark lớn → mới nhất.
- Ứng viên tìm được (2026-12-15: **không** đưa vào `gap.md`, gap chỉ dùng 6 bài của evidence table):
  - RESTestBench (Kogler et al., EASE 2026, arXiv 2604.25862): đúng benchmark và metric của RQ; đã đọc toàn văn bản HTML trên arXiv.
  - Req2REST-Guard (EITCE 2026, 10.1109/eitce70137.2026.11634323): đo mutation score trên RESTestBench; chỉ đọc abstract (IEEE trả phí).
  - APITestGenie (AST 2026, 10.1145/3793654.3793743): sinh test từ requirement + OpenAPI; chỉ đọc abstract.
- Loại: MioHint (ICSE 2026, hộp trắng), LRASGen (sinh đặc tả, không sinh test), các kết quả còn lại không về sinh test REST API.
- Có phản chứng không: không (cao nhất giống 2/4 yếu tố).
