# Gap — Kiểm chứng RQ, phần của Nguyễn Trường Thịnh (SE194340)

**Nguồn phụ trách:** ACM DL (+ snowballing từ seed R001)   **Lớp bổ sung:** không (chưa được phân công)   **Ngày:** 2026-12-14

**RQ (SP27-W4-05):** Trên 20 requirement của RESTestBench, thêm lớp tương đương không hợp lệ vào EP có làm tăng requirements-based mutation score so với EP chỉ có lớp hợp lệ không?

| Yếu tố | Giá trị trong RQ (dùng để so) |
|---|---|
| P | Sinh test hộp đen cho REST API từ requirement + đặc tả OpenAPI (RESTestBench) |
| I | EP có lớp hợp lệ + không hợp lệ, một đại diện mỗi lớp, sinh bằng script từ ràng buộc tham số |
| C | EP chỉ lớp hợp lệ, cùng script và đặc tả, không dùng AI |
| O | Requirements-based mutation score của RESTestBench |

**Cách chấm:** ✓ = giống giá trị trong RQ · ~ = gần giống nhưng khác điểm quan trọng (không tính là giống khi đếm) · ✗ = không có. Mỗi paper đếm riêng, không ghép yếu tố của nhiều paper.

---

## 1. Bảng đối chiếu paper (ứng viên từ nguồn của tôi)

Gồm 6 paper INCLUDE (`03_final_included.csv`) và 3 paper mạnh nhất 12 tháng gần đây tìm thêm (việc 4, đánh dấu ★).

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết |
|---|:---:|:---:|:---:|:---:|---|---|
| **R001** Black-Box Mutation Testing of Web APIs (TOSEM 2026) | ✓ | ✗ | ✗ | ~ | "Our experiments were conducted on a benchmark of 30 REST API operations, and therefore our conclusions might not generalize beyond that." (§Threats to Validity, tr. PDF 34). "The results of RQ3 may not generalize to all REST API testing tools, as our study focuses on Schemathesis and EvoMaster." (§Threats, tr. 34) | Test REST API hộp đen (P). Không dùng EP; giá trị đầu vào là 3 giá trị đại diện mỗi tham số qua PICT (I ✗). So EvoMaster/Schemathesis/Pitest, không so EP chỉ hợp lệ (C ✗). Đo black-box mutation score trên HTTP response, không theo requirement (O ~). **Giống 1/4.** |
| **R007** Req2Test (SAC 2026) | ✓ | ✓ | ✗ | ~ | "Four experimental RESTful APIs of similar size and structure were used, representative of typical enterprise systems." (§6 Threats to Validity, tr. PDF 9). "Req2Test results may vary slightly due to the stochastic nature of the underlying LLM." (§6, tr. 9) | Sinh test cho REST API từ user story (P). Dùng EP + phân tích giá trị biên, có lớp hợp lệ và không hợp lệ: "Input selection uses equivalence partitioning and boundary value analysis" (tr. 3) (I ✓, nhưng do LLM sinh, không phải script). Đối chứng là EvoSuite và test viết tay QuixBugs (C ✗). Mutation score mức mã nguồn bằng PIT, không theo requirement (O ~). **Giống 2/4.** |
| **R018** APIDiffer – Ethereum API (PACMPL 2026) | ✓ | ~ | ✗ | ✗ | "Third, specifications provide syntactic requirements for parameters without semantic constraints or implementation details, creating ambiguities that lead to inconsistent implementations requiring developer discussions to resolve [62]." (§Threats to Validity, tr. PDF 23). "…there is a risk of misclassification, which may cause genuine bugs to be erroneously discarded as false positives." (§Threats, tr. 24) | Test API từ đặc tả (P). Sinh cả request hợp lệ và không hợp lệ nhưng không chia lớp tương đương (I ~). Đối chứng EtherDiffer, rpctestgen, EvoMaster (C ✗). Đo coverage, số bug (O ✗). **Giống 1/4.** |
| **R177** RESTest constraint-based (ICSOC 2020) | ✓ | ~ | ✗ | ✗ | "A thorough evaluation should have included more repetitions per experiment (e.g., 10-30) and statistical analysis." (§5 Threats to Validity, tr. PDF 13). "We tested 9 services from 6 highly popular web APIs, nevertheless, this might not be a sufficiently representative sample." (§5, tr. 14) | Test hộp đen REST API từ OAS (P). Có test nominal và test faulty vi phạm ràng buộc, không chia lớp EP (I ~). So random testing với constraint-based (C ✗). Đo % test hợp lệ, số failure (O ✗). **Giống 1/4.** |
| **R178** RESTest demo (ISSTA 2021) | ✓ | ~ | ✗ | ✗ | Không nêu (bài demo 4 trang, không có mục Threats to Validity). | Như R177 (P ✓, I ~). So RT với CBT (C ✗). Đo số failure (O ✗). **Giống 1/4.** |
| **R179** Online Testing of RESTful APIs (ESEC/FSE 2022) | ✓ | ~ | ✗ | ✗ | "We tested 13 industrial APIs comprising 189 operations in total, although this might not be a sufficiently representative sample." (§7 Threats to Validity, tr. PDF 11). "The use of RESTest as the selected test case generation tool may have influenced the results obtained in our experiments…" (§7, tr. 11) | Test REST API trong môi trường thật (P). Có bot làm hỏng dữ liệu đầu vào, không chia lớp EP (I ~). So các chiến lược RT/CBT/ART trong cùng công cụ (C ✗). Đo failure, fault, coverage (O ✗). **Giống 1/4.** |
| ★ **RESTestBench** (Kogler et al., EASE 2026; arXiv 2604.25862) | ✓ | ✗ | ✗ | ✓ | "Our benchmark includes only three services, which may not represent the full diversity and complexity of industrial software projects." (§6 Threats to Validity). "Each experiment was executed only three times, limiting the statistical robustness of our findings." (§6) | Chính là benchmark và metric của RQ (P ✓, O ✓). Chỉ đánh giá test do LLM sinh (một bước và có vòng tinh chỉnh), không có EP (I ✗), không có đối chứng EP chỉ hợp lệ (C ✗). Bài tự đề xuất hướng tiếp: "use the benchmark for comparing new test-generation strategies" (§7). Đã đọc toàn văn bản HTML trên arXiv. **Giống 2/4.** |
| ★ **Req2REST-Guard** – Requirement-Aware LLM Testing for Backend REST APIs (EITCE 2026, [10.1109/eitce70137.2026.11634323](https://doi.org/10.1109/eitce70137.2026.11634323)) | ✓ | ✗ | ✗ | ✓ | Chưa đọc được toàn văn (IEEE trả phí); abstract không nêu hạn chế. | Đánh giá trên 3 dịch vụ của RESTestBench, đạt mutation score 61.0% (P ✓, O ✓, theo abstract). Sinh test bằng LLM (I ✗). Đối chứng là LLM chỉ dùng đặc tả (C ✗). **Giống 2/4 (theo abstract).** |
| ★ **APITestGenie** (AST 2026, [10.1145/3793654.3793743](https://doi.org/10.1145/3793654.3793743)) | ✓ | ✗ | ✗ | ✗ | Chưa đọc toàn văn; abstract không nêu hạn chế. | Sinh test API từ requirement + OpenAPI bằng LLM (P ✓, I ✗). Không có đối chứng EP (C ✗). Đo tỉ lệ sinh được script hợp lệ (89%), không đo mutation score (O ✗). **Giống 1/4 (theo abstract).** |

**Kết luận phần của tôi:** **không có phản chứng.** Không paper nào giống từ 3/4 yếu tố trở lên; mức cao nhất là **2/4**:
- R007 (P, I): có EP với lớp hợp lệ và không hợp lệ, nhưng đối chứng là EvoSuite và đo mutation score mức mã nguồn.
- RESTestBench và Req2REST-Guard (P, O): dùng đúng benchmark và metric của RQ, nhưng sinh test bằng LLM, không có EP.
- Không paper nào có C (EP chỉ lớp hợp lệ).

Theo bảng kết quả của tài liệu (cao nhất 2/4), RQ là **mới (new)**, xác nhận trong phạm vi tài liệu đã tìm, không khẳng định tuyệt đối. Lưu ý: cột `near_rq` trong file 03 ghi R001, R007 là "P I O" vì ở vòng 2 chấm theo nghĩa rộng (có đo mutation score là tính O); ở đây chấm chặt theo giá trị cụ thể trong RQ. Nếu nhóm tính O theo nghĩa rộng thì R007 giống 3/4 và RQ là **mở rộng (extension)** so với R007, khác ở C.

---

## 2. Lớp tìm kiếm bổ sung (nếu được phân công)

Chưa được phân công lớp L1–L3.

Đã làm việc 4 (rà nghiên cứu mạnh nhất 12 tháng gần đây):
- Nguồn: OpenAlex API, ngày 2026-12-14.
- Truy vấn nguyên văn: `title_and_abstract.search: ("REST API" OR "RESTful" OR "web API" OR OpenAPI) AND (test OR testing) AND ("mutation" OR "equivalence partitioning" OR "invalid input" OR "requirement")`, lọc `from_publication_date: 2025-12-01`, sắp theo số trích dẫn.
- Số kết quả: 214.
- Cách chọn: cùng bài toán/metric trước (REST API + requirement + mutation score), rồi venue/benchmark lớn, rồi mới nhất. Chọn RESTestBench (EASE 2026, đúng benchmark + metric), Req2REST-Guard (đo trên RESTestBench), APITestGenie (AST 2026, requirement + OpenAPI).
- Loại: MioHint (ICSE 2026) vì là test hộp trắng; LRASGen vì sinh đặc tả, không sinh test; các bài còn lại không về sinh test REST API.
- Có phản chứng không: **không** (cao nhất 2/4).

---

## 3. Ghi chú khả thi từ các paper tôi đọc

| Paper | Code có sẵn | Cỡ mẫu họ dùng | Chi phí | Khó khăn họ báo |
|---|---|---|---|---|
| R001 | Có: github.com/isa-group/JSONmutator; Zenodo 10.5281/zenodo.18320298 | 30 operation, 19 API | Không dùng LLM | Budget khác nhau (10k / 1k request) vì quota API thương mại |
| R007 | Có: github.com/specgentest/req2test-tool, dataset-api | 4 dự án (P1–P4), 34 người, 24 QuixBugs; 5 lần chạy mỗi công cụ | Gọi GPT-4 API | LLM ngẫu nhiên; phải chỉnh nhỏ để chạy EvoSuite với Spring Boot |
| R018 | Zenodo 10.5281/zenodo.18809463 | 11 client Ethereum | Gọi GPT-5 API | Khó sinh tham số mật mã hợp lệ; LLM có thể lọc sai |
| R177 | Có: github.com/isa-group/icsoc-2020-supplementary-material | 9 operation, 6 API; 1.000 test nominal + 1.000 test faulty mỗi SUT | Không dùng LLM | Quota API (YouTube-S 100 request/ngày) nên không lặp được |
| R178 | Có: github.com/isa-group/RESTest | 3 dịch vụ; 2.000 test mỗi dịch vụ | Không dùng LLM | Không nêu |
| R179 | Zenodo 10.5281/zenodo.6941292 | 13 API, 189 operation, 15 ngày | Không dùng LLM; chạy 228 bot trên server | Bị DHL chặn ngày thứ 9 dù đúng quota; gom cụm fault phải xem tay |
| ★ RESTestBench | Có (benchmark công khai: github.com/casablancahotelsoftware/RESTestBench) | 3 dịch vụ; mỗi thí nghiệm chạy 3 lần | Có báo chi phí LLM (§4.3) | Đặc tả OpenAPI có thể lệch so với code; khó phân biệt test sai với lỗi tiềm ẩn |

**Điều rút ra cho RQ của nhóm:**
- Dataset và metric đã có sẵn (RESTestBench, công khai) và đã có bài khác dùng lại (Req2REST-Guard).
- EP sinh bằng script không cần LLM, nên không tốn chi phí API (khác R007, R018).
- RESTestBench chỉ chạy mỗi thí nghiệm 3 lần; RQ của nhóm dự kiến 5 seed và kiểm định Wilcoxon, chặt hơn.
