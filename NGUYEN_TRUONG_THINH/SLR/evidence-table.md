# Evidence table — Nguyễn Trường Thịnh (SE194340)

**RQ (SP27-W4-05):** Trên 20 requirement của RESTestBench, thêm lớp tương đương *không hợp lệ* vào EP có làm tăng *requirements-based mutation score* so với EP chỉ có lớp hợp lệ không?

| PICO | Giá trị trong RQ |
|---|---|
| **P** | Sinh test hộp đen cho REST API từ requirement + đặc tả OpenAPI |
| **I** | EP có cả lớp hợp lệ và không hợp lệ, một đại diện mỗi lớp, sinh bằng script |
| **C** | EP chỉ có lớp hợp lệ, cùng script và đặc tả, không dùng AI |
| **O** | Requirements-based mutation score trên RESTestBench |

**Quy ước:** `N/A` = bài không có thông tin này; `Không so` = bài không có đối chứng. Cột *Gần RQ* chép từ cột `near_rq` của `03_final_included.csv`.

---

## 1. Số bài qua từng bước

| Nhánh | Bản ghi ban đầu | Sau bỏ trùng | Giữ sau vòng 1 (đọc abstract) | Giữ sau vòng 2 (đọc toàn văn) |
|---|:---:|:---:|:---:|:---:|
| Tìm kiếm ACM | 80 | 80 | 9 | **3** (R001, R007, R018) |
| Snowballing seed R007 (41 tham khảo + 3 trích dẫn) | 44 | — | 1 | **0** |
| Snowballing seed R001 (87 tham khảo + 0 trích dẫn) | 87 | — | 6 | **3** (R177, R178, R179) |
| Snowballing (cả 2 seed) | 131 | 126 (loại 5 trùng) | 7 | **3** |
| **Tổng giữ lại** | | | | **6 bài** |

- Sau snowballing còn **126** bản ghi mới (131 trừ 5 bản trùng), giữ lại **3** bài; cộng 3 bài của phễu chính thành **6 bài INCLUDE**.
- Bài bị loại ở vòng 2 của snowballing: R081 (IC-I); R143, R147, R204 (EC-A tạm thời, chưa lấy được toàn văn).
- Chi tiết số liệu xem `prisma-flow.md`.

### Danh sách PDF đã tải

Đã tải 21 PDF, lưu ở máy trong `PAPERS/`. **Không đưa PDF lên GitHub** theo README nhóm (mục 8.7: không đưa PDF khi chưa có quyền chia sẻ). Ai cần đọc thì mở theo link DOI.

| Bài | Vòng 1 | Vòng 2 | Link |
|---|---|---|---|
| R001 | INCLUDE | INCLUDE | [10.1145/3861082](https://doi.org/10.1145/3861082) |
| R002 | EXCLUDE EC-O | — | [10.1145/3183519.3183537](https://doi.org/10.1145/3183519.3183537) |
| R003 | EXCLUDE IC-Y | — | [10.1145/2594368.2594377](https://doi.org/10.1145/2594368.2594377) |
| R004 | INCLUDE | EXCLUDE IC-I | [10.1145/3652157](https://doi.org/10.1145/3652157) |
| R005 | INCLUDE | EXCLUDE IC-I | [10.1145/3593801](https://doi.org/10.1145/3593801) |
| R006 | EXCLUDE IC-P | — | [10.1145/3656340](https://doi.org/10.1145/3656340) |
| R007 | INCLUDE | INCLUDE | [10.1145/3748522.3780013](https://doi.org/10.1145/3748522.3780013) |
| R008 | EXCLUDE IC-P | — | [10.1145/3832214](https://doi.org/10.1145/3832214) |
| R009 | INCLUDE | EXCLUDE IC-I | [10.1145/3597205](https://doi.org/10.1145/3597205) |
| R011 | EXCLUDE IC-P | — | [10.1145/3832105](https://doi.org/10.1145/3832105) |
| R015 | EXCLUDE IC-P | — | [10.1145/3609427](https://doi.org/10.1145/3609427) |
| R018 | INCLUDE | INCLUDE | [10.1145/3798219](https://doi.org/10.1145/3798219) |
| R019 | INCLUDE | EXCLUDE IC-I | [10.1145/3477271](https://doi.org/10.1145/3477271) |
| R025 | INCLUDE | EXCLUDE IC-I | [10.1145/3293455](https://doi.org/10.1145/3293455) |
| R028 | EXCLUDE IC-P | — | [10.1145/3448977](https://doi.org/10.1145/3448977) |
| R034 | INCLUDE | EXCLUDE IC-I | [10.1145/3491038](https://doi.org/10.1145/3491038) |
| R081 (snowball) | INCLUDE | EXCLUDE IC-I | [10.1109/icse55347.2025.00179](https://doi.org/10.1109/icse55347.2025.00179) |
| R177 (snowball) | INCLUDE | INCLUDE | [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) |
| R178 (snowball) | INCLUDE | INCLUDE | [10.1145/3460319.3469082](https://doi.org/10.1145/3460319.3469082) |
| R179 (snowball) | INCLUDE | INCLUDE | [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) |
| R206 (snowball, tham khảo [82] của R001) | EXCLUDE IC-I | — | [CEUR Vol-2072 paper3](https://ceur-ws.org/Vol-2072/paper3.pdf) |

---

## 2. Kiểm tra PICO đủ 4 yếu tố (đã có ai làm RQ này chưa?)

Mỗi bài được đối chiếu trong toàn văn PDF. ✓ = có, ✗ = không có, ~ = có một phần.

| Paper | P | I | C | O | Ghi chú khi đọc toàn văn |
|---|:---:|:---:|:---:|:---:|---|
| **R001** | ✓ | ~ | ✗ | ~ | Đo black-box mutation score cho test REST API, chọn 3 giá trị đại diện mỗi tham số; không dùng EP, không có lớp không hợp lệ riêng, không so với EP chỉ hợp lệ. |
| **R007** | ✓ | ✓ | ✗ | ~ | Dùng EP + phân tích giá trị biên (lớp hợp lệ và không hợp lệ) cho REST API, đo mutation score mức mã nguồn (PIT); đối chứng là EvoSuite, không phải EP chỉ hợp lệ. |
| **R018** | ✓ | ~ | ✗ | ✗ | Sinh request hợp lệ và không hợp lệ từ đặc tả; đo coverage và số bug, không đo mutation score. |
| **R177** | ✓ | ~ | ✗ | ✗ | Test nominal và test faulty (vi phạm ràng buộc); so random với constraint-based; đo số failure. |
| **R178** | ✓ | ~ | ✗ | ✗ | Bản demo của RESTest; đo số failure. |
| **R179** | ✓ | ~ | ✗ | ✗ | Test online 13 API; có bot làm hỏng dữ liệu đầu vào; đo failure và fault. |

**Kiểm tra bằng từ khóa trong toàn văn cả 6 PDF:** "RESTestBench" 0 lần; "requirement(s)-based mutation" 0 lần; "valid-only" / "only valid" 0 lần.

**Kết luận:** **Không bài nào có đủ 4 yếu tố P, I, C, O.** Không bài nào có C (so với EP chỉ lớp hợp lệ), và không bài nào đo requirements-based mutation score trên RESTestBench. Như vậy RQ của nhóm chưa có người làm. Bài gần nhất là **R007** (P, I và một phần O), nên dùng làm bài nền và so sánh khi đề xuất hướng nghiên cứu (xem mục 7).

---

## 3. Bảng bằng chứng

| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|:---:|:---:|
| **R001**<br>Black-Box Mutation Testing of Web APIs<br>TOSEM 2026<br>[DOI](https://doi.org/10.1145/3861082) | HttpMutator, Pitest, EvoMaster, Schemathesis; không LLM | 30 operation / 19 REST API | Black-box mutation score | Pitest (MS mã nguồn); EvoMaster vs Schemathesis | ρ = 0.68 với MS mã nguồn; MS 0.73 / 0.50 / 0.13 | [GitHub](https://github.com/isa-group/JSONmutator) | 30 operation; chỉ 2 công cụ ở RQ3 | P I O | Cao |
| **R007**<br>Req2Test<br>SAC 2026<br>[DOI](https://doi.org/10.1145/3748522.3780013) | Req2Test + GPT-4 | 4 dự án REST API, 34 người; 24 QuixBugs | Mutation score (PIT), coverage | EvoSuite; test viết tay QuixBugs | MS 81.91%; UseCase 71.8 vs 22.9 (EvoSuite) | [GitHub](https://github.com/specgentest/req2test-tool) | 4 dự án nhỏ; LLM ngẫu nhiên | P I O | Cao |
| **R018**<br>APIDiffer (Ethereum API)<br>PACMPL 2026<br>[DOI](https://doi.org/10.1145/3798219) | APIDiffer + GPT-5 | 11 client Ethereum | Coverage, số bug, tỉ lệ dương tính giả | EtherDiffer, rpctestgen, EvoMaster v4.0.0 | 72 bug; coverage cao hơn tới 89.67% | [Zenodo](https://doi.org/10.5281/zenodo.18809463) | Phụ thuộc đặc tả; LLM có thể lọc sai | P I | Cao |
| **R177**<br>RESTest constraint-based<br>ICSOC 2020<br>[DOI](https://doi.org/10.1007/978-3-030-65310-1_33) | RESTest + IDLReasoner; không LLM | 9 operation / 6 API thương mại | % test hợp lệ, số failure | Random testing (RT) | Hợp lệ: RT TB 40.1%, CBT tới 100%; failure 4,278 vs 2,920 | [GitHub](https://github.com/isa-group/icsoc-2020-supplementary-material) | Không lặp, không kiểm định thống kê | P I | Cao |
| **R178**<br>RESTest (demo)<br>ISSTA 2021<br>[DOI](https://doi.org/10.1145/3460319.3469082) | RESTest; không LLM | 3 dịch vụ (offline); 15 dịch vụ / 7 API (online) | Số failure | Random testing (RT) | RT/CBT: 0/535, 67/161, 0/513 | [GitHub](https://github.com/isa-group/RESTest) | N/A | P I | Cao |
| **R179**<br>Online Testing of RESTful APIs<br>ESEC/FSE 2022<br>[DOI](https://doi.org/10.1145/3540250.3549144) | RESTest (228 bot); không LLM | 13 API công nghiệp, 189 operation, 15 ngày | Failure, FDR, số fault, coverage | So nội bộ: RT, CBT, ART | ~390K failure; 147 fault (65 xác nhận) | [Zenodo](https://doi.org/10.5281/zenodo.6941292) | 13 API; gom cụm fault có thể sai | P I | Cao |

---

## 4. Chi tiết từng bài

### R001 — Xu et al. (2026), *Black-Box Mutation Testing of Web APIs*
- **Venue / DOI:** ACM TOSEM, [10.1145/3861082](https://doi.org/10.1145/3861082)
- **Tool/LLM:** HttpMutator (23 toán tử đột biến trên HTTP response); Pitest; EvoMaster (REG, SC), Schemathesis; AGORA+, RESTest, PICT. Không dùng LLM. Bài không ghi phiên bản.
- **Dataset:** 30 API operation từ 19 API (20 operation từ benchmark WFD và REST-GO, còn lại là API thương mại). Budget 10k request (API mở), 1k (API thương mại).
- **Metric:** black-box mutation score; tương quan Spearman/Pearson với MS mức mã nguồn; coverage hộp đen.
- **Đối chứng:** MS mã nguồn của Pitest (RQ2); sinh mutant vét cạn so với ngẫu nhiên; EvoMasterREG, EvoMasterSC, Schemathesis (RQ3).
- **Kết quả:**
  - RQ2: Spearman ρ = 0.68 (p < 0.001) giữa MS hộp đen và MS mã nguồn; ρ = 0.99 giữa vét cạn và ngẫu nhiên.
  - RQ3: MS trung bình EvoMasterREG 0.73, Schemathesis 0.50, EvoMasterSC 0.13; coverage trung bình 0.63 đến 0.77.
- **Code:** [github.com/isa-group/JSONmutator](https://github.com/isa-group/JSONmutator); gói tái lập [10.5281/zenodo.18320298](https://doi.org/10.5281/zenodo.18320298)
- **Hạn chế (Threats):** 30 operation có thể chưa đại diện; RQ3 chỉ có Schemathesis và EvoMaster; budget khác nhau giữa API mở và thương mại; chất lượng invariant phụ thuộc AGORA+.

### R007 — França & Benitti (2026), *Req2Test: Automatic Generation of Unit Tests from User Stories Using LLMs*
- **Venue / DOI:** SAC 2026, [10.1145/3748522.3780013](https://doi.org/10.1145/3748522.3780013)
- **Tool/LLM:** Req2Test Tool + OpenAI GPT-4 (Gpt4Adapter). Baseline EvoSuite (tham số mặc định). JaCoCo, PIT. Bài không ghi phiên bản.
- **Dataset:** 4 dự án RESTful API (P1–P4, 95–155 LOC, 6–12 class, mỗi dự án 4 user story); 34 người tham gia; 24/40 thuật toán QuixBugs. Dataset: github.com/specgentest/dataset-api.
- **Metric:** M7 mutation score (PIT); M8 code coverage; M16/M17 pass rate; Likert M1–M15.
- **Đối chứng:** EvoSuite (Phase II); bộ test viết tay của QuixBugs (Phase III).
- **Kết quả:**
  - Phase I: coverage TB 85.97%, MS TB 81.91% *(abstract ghi coverage 91.75%; chép theo mục 4.1)*.
  - Phase II (Table 5): MS gói Model 91.2 vs 95.7 (tương đương theo TOST); gói UseCase 71.8 vs 22.9 (g = 3.48); Controller: EvoSuite không sinh được test.
  - Phase III: pass rate 96.0% vs 99.4% (Table 6); bản lỗi phát hiện 54.5% vs 74.9%, tức khoảng 72.8% (Table 7).
- **Code:** [github.com/specgentest/req2test-tool](https://github.com/specgentest/req2test-tool)
- **Hạn chế (Threats):** LLM ngẫu nhiên; EvoSuite chạy mặc định và phải chỉnh nhỏ cho Spring Boot; chỉ 4 dự án nhỏ cùng kiểu; chỉ 24/40 thuật toán QuixBugs hợp với DSL.

### R018 — Ma et al. (2026), *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*
- **Venue / DOI:** PACMPL (OOPSLA1), [10.1145/3798219](https://doi.org/10.1145/3798219)
- **Tool/LLM:** APIDiffer (Python 3) + OpenAI GPT-5 (temperature 0). Baseline: EtherDiffer (commit c8c13a3), rpctestgen (commit 77b37aa), EvoMaster v4.0.0.
- **Dataset:** 11 client Ethereum chính (execution và consensus layer), testnet cục bộ (kurtosis); đặc tả JSON-RPC API và Beacon-API.
- **Metric:** code coverage (function/statement); bộ nhớ; số bug thật; tỉ lệ dương tính giả.
- **Đối chứng:** EtherDiffer, rpctestgen, EvoMaster (Table 4); ablation.
- **Kết quả:** 72 bug, 90.28% đã được xác nhận hoặc sửa; coverage gói API 43.20% và 40.40%, cao hơn baseline tới 77.77% và 89.67% (Table 4); coverage toàn client 32.40%; giảm dương tính giả 37.38%.
- **Code:** artifact trên Zenodo [10.5281/zenodo.18809463](https://doi.org/10.5281/zenodo.18809463) (không thấy GitHub của tác giả).
- **Hạn chế (Threats):** phụ thuộc chất lượng đặc tả; khó sinh tham số mật mã hợp lệ; LLM có thể phân loại sai nên số bug có thể bị đếm thiếu; không dùng phản hồi coverage lúc chạy.

### R177 — Martin-Lopez et al. (2020), *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*
- **Venue / DOI:** ICSOC 2020, [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33)
- **Tool/LLM:** RESTest + IDLReasoner; Java JDK 8. Không dùng LLM.
- **Dataset:** 9 operation của 6 API thương mại (GitHub, Foursquare, Stripe, Tumblr, Yelp, YouTube), 5–31 tham số; mỗi SUT 1.000 test nominal + 1.000 test faulty.
- **Metric:** % test hợp lệ; thời gian sinh; số failure theo 5 oracle (5XX, OAS, 2XXP, 2XXD, 4XX).
- **Đối chứng:** random testing (RT) so với constraint-based testing (CBT).
- **Kết quả:**
  - Table 2: RT sinh 1.3% (Stripe) đến 89% (Foursquare) test hợp lệ, TB 40.1%; CBT đạt 100% ở GitHub, Tumblr, YouTube-GV (và ở Foursquare, Stripe, YouTube-S sau khi bổ sung ràng buộc).
  - Table 3: CBT 4,278 failure ở cả 9 dịch vụ; RT 2,920 failure ở 5/9.
- **Code:** [github.com/isa-group/icsoc-2020-supplementary-material](https://github.com/isa-group/icsoc-2020-supplementary-material)
- **Hạn chế (Threats):** không lặp và không kiểm định thống kê vì quota API; 9 dịch vụ có thể chưa đại diện; tự viết OAS cho 3 dịch vụ.

### R178 — Martin-Lopez et al. (2021), *RESTest: Automated Black-Box Testing of RESTful Web APIs* (demo)
- **Venue / DOI:** ISSTA 2021, [10.1145/3460319.3469082](https://doi.org/10.1145/3460319.3469082)
- **Tool/LLM:** RESTest (generator fuzzing, random, constraint-based). Không dùng LLM. Không ghi phiên bản.
- **Dataset:** offline 3 dịch vụ (Stripe, Yelp, YouTube), 2.000 test mỗi dịch vụ; online 15 dịch vụ của 7 API trong 5 ngày.
- **Metric:** số failure.
- **Đối chứng:** RT so với CBT (offline).
- **Kết quả:** Table 1 (RT / CBT): Stripe 0 / 535, Yelp 67 / 161, YouTube 0 / 513 failure. Online: hơn 90K test, 30% phát hiện failure.
- **Code:** [github.com/isa-group/RESTest](https://github.com/isa-group/RESTest)
- **Hạn chế:** N/A (bài demo 4 trang, không có mục Threats to Validity).

### R179 — Martin-Lopez et al. (2022), *Online Testing of RESTful APIs: Promises and Challenges*
- **Venue / DOI:** ESEC/FSE 2022, [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144)
- **Tool/LLM:** RESTest trong kiến trúc nhiều bot (75 test bot, 228 bot tổng). Không dùng LLM.
- **Dataset:** 13 API công nghiệp (189 operation), chạy 15 ngày (378 giờ), hơn 1 triệu test case.
- **Metric:** số failure, failure detection ratio (FDR), số fault, API coverage.
- **Đối chứng:** so giữa các chiến lược trong cùng công cụ: RT, CBT, ART và các kiểu sinh dữ liệu.
- **Kết quả:** khoảng 390K failure; FDR 0.04–0.79; 147 fault ở 11 API (65 đã xác nhận/sửa); fault riêng: RT 63, CBT 31, ART 4; 52 fault do input không hợp lệ được xử lý như hợp lệ. *(Abstract ghi 254 bug, mục Threats ghi 139; chép theo phần tóm tắt RQ2.)*
- **Code:** Zenodo [10.5281/zenodo.6941292](https://doi.org/10.5281/zenodo.6941292); RESTest trên GitHub.
- **Hạn chế (Threats):** công cụ có thể có bug; cách RESTest cài đặt kỹ thuật ảnh hưởng kết quả; gom cụm fault có thể sai; 13 API có thể chưa đại diện.

---

## 5. Cách chấm "Tin cậy"

4 câu hỏi của cô: **Q1** thiết kế rõ, **Q2** có dataset và cỡ mẫu, **Q3** có baseline, **Q4** metric được định nghĩa.
Thang điểm: 3–4 = Cao, 2 = Vừa, 0–1 = Thấp. Không dùng để loại bài.

| Paper | Q1 | Q2 | Q3 | Q4 | Điểm |
|---|:---:|:---:|:---:|:---:|:---:|
| R001 | ✓ | ✓ | ✓ | ✓ | 4 (Cao) |
| R007 | ✓ | ✓ | ✓ | ✓ | 4 (Cao) |
| R018 | ✓ | ✓ | ✓ | ✓ | 4 (Cao) |
| R177 | ✓ | ✓ | ✓ | ✓ | 4 (Cao) |
| R178 | ✗ | ✓ | ✓ | ✓ | 3 (Cao) |
| R179 | ✓ | ✓ | ✓ | ✓ | 4 (Cao) |

R178 Q1 = ✗ vì bài demo chỉ mô tả 2 thí nghiệm, không nêu RQ.

---

## 6. Ứng viên phản chứng (Gần RQ ≥ 3 yếu tố)

**R001** và **R007** (P I O). Cả hai đo mutation score, nhưng không phải requirements-based mutation score trên RESTestBench, và không có đối chứng EP chỉ lớp hợp lệ.

---

## 7. Đề xuất gap

| Mã | Yếu tố RQ | 6 bài đã có | Còn thiếu |
|---|---|---|---|
| **GAP-C** | C: EP chỉ lớp hợp lệ | Đối chứng là công cụ khác (Pitest, EvoSuite, EvoMaster, Schemathesis, EtherDiffer, rpctestgen) hoặc RT so với CBT | Không bài nào so EP có lớp invalid với EP chỉ lớp valid |
| **GAP-O** | O: requirements-based MS trên RESTestBench | R001: MS hộp đen; R007: MS mã nguồn; R177–R179: failure/fault; R018: coverage, bug | Không bài nào đo MS theo requirement, không bài nào dùng RESTestBench |
| **GAP-I** | I: EP valid + invalid, một đại diện mỗi lớp | Có input invalid ở R177, R018, R179; R001 chọn 3 giá trị đại diện mỗi tham số | Không bài nào đo riêng đóng góp của lớp invalid lên mutation score |
| **GAP-S** | S: 20 requirement ghép cặp, Wilcoxon, 5 seed | R007 có TOST/Wilcoxon nhưng trên unit test; R177 không lặp, không kiểm định | Chưa có thiết kế ghép cặp theo requirement cho REST API |

> **Câu gap gợi ý:** Các nghiên cứu sinh test hộp đen cho REST API đã dùng input không hợp lệ và đo mutation score (R001, R007), nhưng chưa nghiên cứu nào so EP có lớp không hợp lệ với EP chỉ lớp hợp lệ, cũng chưa ai đo requirements-based mutation score trên RESTestBench.

---

## 8. Checklist Bước 10

- [x] Mọi dòng có DOI/URL.
- [x] Ít nhất 50% dòng có số thật ở cột Kết quả (6/6).
- [x] Gần RQ, Tin cậy, Đối chứng điền đủ cả 6 dòng.
