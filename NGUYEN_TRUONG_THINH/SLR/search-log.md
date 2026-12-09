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

- `SLR_papers_2026-12-07.xls`: 80 bản ghi sau bỏ trùng, đúng định dạng file mẫu (14 cột).
- `00_raw_records.csv`: 80 bản ghi trước bỏ trùng, 13 cột chuẩn, UTF-8 có BOM.
- `01_all_records.csv`: 80 bản ghi sau bỏ trùng, 13 cột chuẩn, UTF-8 có BOM.

## 7. Bản ghi chưa tìm được abstract theo tiêu đề

- (không có)

## 9. Lọc vòng 1 (title + abstract + metadata)

- Ngày: 2026-12-09 (làm lại theo README cập nhật ngày 2026-12-09 của nhóm trưởng, mục 8.1, 8.2, 8.3, 8.6, 8.9; thay cho lần lọc thử ngày 2026-12-07).
- Công cụ: NotebookLM (chỉ là gợi ý; người làm chịu trách nhiệm xem lại). Nguồn đưa vào: `README.md` mới và `01_all_records.csv` (80 bản ghi). Prompt của nhóm trưởng, thêm yêu cầu trả cột `v1_evidence` (trích nguyên văn) và `v1_explanation`. Chạy theo lô 20 bản ghi.
- Thứ tự xét: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I. Không xét IC-E, EC-S, EC-N, EC-A ở vòng này.
- IC-Y: áp dụng mốc 2017 (người làm xác nhận ngày 2026-12-09 theo thống nhất của nhóm; README ghi đề xuất 2017). Bản ghi trước 2017 bị loại với mã IC-Y vì IC-Y được xét đầu tiên: R003 (2014), R037 FSE 2016 và R053 ASE '16 (hai cuốn kỷ yếu, trước đó ghi IC-T).
- `v1_reason` chỉ ghi một mã chính; `v1_evidence` là cụm từ trích nguyên văn từ title/abstract/metadata (đã kiểm tra: cả 80 đều có thật trong bản ghi). Với 64 cuốn kỷ yếu, evidence là phần đầu tiêu đề có chữ "Proceedings".
- Kết quả: 80 bản ghi; INCLUDE 0; Unsure 7 (IC-I?: R001, R004, R005, R009, R019, R025, R034); EXCLUDE 73 (IC-T 62, IC-P 7, IC-Y 3, EC-O 1).
- Thay đổi so với lần lọc thử 2026-12-07: R011, R018 (RPC blockchain) và R015 (GraphQL) chuyển thành EXCLUDE IC-P vì README mới chỉ nhận nghiên cứu có thành phần REST API; R007, R008 (unit test) chuyển từ EC-O sang IC-P; R002 từ IC-P sang EC-O; R003 vẫn là IC-Y.
- Chuyển sang vòng 2 (cần full-text): 7 bản ghi Unsure.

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
