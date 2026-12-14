# Evidence Table — SP27-W4-05 (Individual: Tuong Minh Huan, SE194409)

- **RQ (`SP27-W4-05`):** *On a 20-requirement subset of RESTestBench (P), does adding invalid equivalence classes to equivalence partitioning (EP) (I) yield a higher requirement-based mutation score (O) than EP using valid classes only (C)?*

| PICO | Giá trị trong RQ |
| :--- | :--- |
| **P** | Sinh ca kiểm thử black-box cho REST API từ yêu cầu + đặc tả OpenAPI + ràng buộc tham số (trên tập con 20 requirement của RESTestBench) |
| **I** | Phân hoạch lớp tương đương (EP) gồm cả lớp hợp lệ và lớp không hợp lệ, chọn 1 đại diện/lớp bằng script |
| **C** | EP chỉ dùng lớp hợp lệ, dùng cùng script và đặc tả, không dùng AI |
| **O** | Requirement-based mutation score tính trên RESTestBench |

- **Phạm vi bảng:** Trích xuất đầy đủ toàn bộ **`4` bài `INCLUDE`** của cá nhân sau phễu chính (`SLR/03_final_included.csv`: `R020`) và nhánh snowballing (`SLR/SNOWBALL/03_final_included.csv`: `R094`, `R126`, `R194`).
- **Ngày lập & cập nhật:** `2026-12-13` (lập bảng từ bản PDF toàn văn trong `TUONG_MINH_HUAN/SLR/papers/`); `2026-12-14` (bổ sung bảng theo giai đoạn, danh mục PDF + DOI, và chi tiết từng bài đồng bộ với mẫu nhóm).
- **Quy ước:** `N/A` = bài báo không công bố; `Không so` = không có baseline đối chứng. Cột `Gần RQ` lấy nguyên văn từ `near_rq` trong `03_final_included.csv` và `SNOWBALL/03_final_included.csv`.

---

## 1. Số bài theo từng giai đoạn & Danh sách PDF vòng 2

| Nhánh | Bản ghi ban đầu | Sau bỏ trùng | Giữ sau vòng 1 (abstract) | Giữ sau vòng 2 (full-text) |
| :--- | :---: | :---: | :---: | :---: |
| Phễu chính (IEEE Xplore, query B2) | 26 | 26 | 4 (`R001, R004, R020, R023`) | **1** (`R020`) |
| Snowballing Seed 1 `R020` (45 tham khảo + 2 trích dẫn) | 47 | 45 (`EC-D`: 2) | 2 (`R032, R038`) | **0** |
| Snowballing Seed 2 `Bao_R231` (25 tham khảo + 119 trích dẫn) | 144 | 136 (`EC-D`: 8) | 8 (`R088, R094, R100, R126, R141, R157, R194, R212`) | **3** (`R094, R126, R194`) |
| Snowballing (gộp cả 2 seed) | 191 | 181 (`EC-D`: 10) | 10 | **3** |
| **Tổng giữ cuối cùng** | | | | **4 bài** |

### Danh mục 14 bài qua Vòng 1 (đưa vào đọc toàn văn ở Vòng 2)

Các bản PDF mở đã tải được lưu trong `TUONG_MINH_HUAN/SLR/papers/` (push lên GitHub theo yêu cầu giảng viên). Bảng dưới liệt kê toàn bộ 14 bài ở `02_after_screening_v1.csv` (4 bài) và `SNOWBALL/02_after_screening_v1.csv` (10 bài) kèm DOI gốc và tình trạng PDF:

| Paper | Nhánh | Vòng 1 | Vòng 2 | Tình trạng PDF (`papers/`) | Link DOI |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **R001** | Phễu chính | INCLUDE | EXCLUDE `IC-I` | Đã tải (`Corradini_2022_RestTestGenFramework.pdf`, 5 pp.) | [10.1109/ICSME55016.2022.00068](https://doi.org/10.1109/ICSME55016.2022.00068) |
| **R004** | Phễu chính | INCLUDE | EXCLUDE `IC-I` | Đã tải (`Viglianisi_2020_RESTTESTGEN.pdf`, 11 pp.) | [10.1109/ICST46399.2020.00024](https://doi.org/10.1109/ICST46399.2020.00024) |
| **R020** | Phễu chính | INCLUDE | **INCLUDE** | Đã tải (`Gregor_2025_TrainTicketBenchmark.pdf`, 12 pp.) | [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) |
| **R023** | Phễu chính | INCLUDE | EXCLUDE `EC-A` | Chưa có bản mở (IEEE paywalled / ResearchGate request-only) | [10.1109/ICKII58656.2023.10332662](https://doi.org/10.1109/ICKII58656.2023.10332662) |
| **R032** | Snowball (`R020`) | INCLUDE | EXCLUDE `EC-A` | Chưa có bản mở (IEEE paywalled / IRIS HTTP 403) | [10.1109/QRS57517.2022.00070](https://doi.org/10.1109/QRS57517.2022.00070) |
| **R038** | Snowball (`R020`) | INCLUDE | EXCLUDE `IC-P` | Đã tải (`R038_Smith_2023_BenchmarksE2EMicroservices.pdf`, 7 pp.) | [10.1109/SOSE58276.2023.00013](https://doi.org/10.1109/SOSE58276.2023.00013) |
| **R088** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Chưa có bản mở (IEEE paywalled) | [10.1109/EDOC.2018.00031](https://doi.org/10.1109/EDOC.2018.00031) |
| **R094** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Đã tải (`R094_MartinLopez_2020_RESTest_ICSOC.pdf`, 16 pp.) | [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) |
| **R100** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Chưa tải tự động được (ACM DL HTTP 403; đồng đội Thịnh `R001` đã có PDF) | [10.1145/3861082](https://doi.org/10.1145/3861082) |
| **R126** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Đã tải (`R126_Ma_2026_APIDiffer_PACMPL.pdf`, 31 pp.) | [10.1145/3798219](https://doi.org/10.1145/3798219) |
| **R141** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Chưa tải tự động được (ACM DL HTTP 403; đồng đội Bảo `R246` đã có PDF) | [10.1145/3728964](https://doi.org/10.1145/3728964) |
| **R157** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Chưa có bản mở (ACM paywalled) | [10.1145/3717383.3717388](https://doi.org/10.1145/3717383.3717388) |
| **R194** | Snowball (`Bao_R231`) | INCLUDE | **INCLUDE** | Đã tải (`R194_MartinLopez_2022_OnlineTesting_FSE.pdf`, 13 pp.) | [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) |
| **R212** | Snowball (`Bao_R231`) | INCLUDE | EXCLUDE `EC-A` | Chưa tải tự động được (ScienceDirect/RUN UNL HTTP 403) | [10.1016/j.procs.2023.01.322](https://doi.org/10.1016/j.procs.2023.01.322) |

---

## 2. Bảng trích xuất bằng chứng (Evidence Table)

| ID | Nguồn | Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **R020** | Phễu chính (IEEE Xplore) | Gregor, L., Skalski, M., & Pretschner, A. (2025). *Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket*. IEEE SOSE 2025. DOI: [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) | JUnit 5, Testcontainers, WireMock, Mockito (4 nhóm sinh viên + tác giả hợp nhất theo chọn ca kiểm thử dựa trên lớp tương đương & lỗi; không dùng LLM) | TrainTicket v0.0.4 (41 microservices; kiểm thử 37 services ở mức component và 19 services ở mức integration; miền đặt vé tàu hỏa) + đối chiếu lịch sử commit đến v1.0.0 | Số ca kiểm thử (component/integration); số lỗi thật duy nhất & loại lỗi; khoảng trống trên 3 fault taxonomy; tỷ lệ sửa lỗi giữa v0.0.4–v1.0.0; phân bố lỗi theo mức & loại test (Happy Path / Edge Case / Syntactic) | Không so (không so với công cụ sinh test tự động; chỉ đối chiếu nội bộ Component vs Integration, Happy Path vs Edge Case vs Syntactic và 3 taxonomy) | 1,365 component + 210 integration tests (130 `FAILING`, 24 `FIXED_PREVIOUSLY_FAILING`, 1 `UNSTABLE`, Sec. III-C.3); 51 lỗi (27 loại lỗi) + 8 thiết kế bất thường (Tables I–II, pp. 5–7); 11 loại lỗi mới cho taxonomy (pp. 7–8); 9 sửa trực tiếp, 3 sửa một phần, 6 sửa gián tiếp, 33 chưa sửa ở v1.0.0 (Table V, p. 8); Component phát hiện riêng 36 lỗi, Integration riêng 10, cả hai 5 (Fig. 2, p. 9); Edge Case phát hiện riêng 29 lỗi, Happy Path riêng 14, cả hai 5, cả 3 loại 3, Syntactic riêng 0 (Fig. 3, p. 9) | [GitHub](https://github.com/tum-i4/train-ticket-with-test-suites) · [Zenodo](https://doi.org/10.5281/zenodo.15646869) | Internal: bộ test ban đầu do 15 sinh viên viết; TrainTicket thiếu đặc tả nghiệp vụ chính thức nên hành vi kỳ vọng và ranh giới Happy Path vs Edge Case phải suy diễn chủ quan từ mã nguồn. External: chỉ nghiên cứu 1 hệ thống benchmark học thuật không có người dùng thật, khó khái quát hóa cho mọi microservice công nghiệp (Sec. V, p. 10). | `P I` | **Cao** (3/4) |
| **R094** | Snowballing (Seed `Bao_R231`, backward) | Martin-Lopez, A., Segura, S., & Ruiz-Cortés, A. (2020). *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*. ICSOC 2020 (LNCS). DOI: [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) | RESTest + IDLReasoner (MiniZinc CSP solver) + REST Assured (Java; không dùng LLM) | 9 operations thuộc 6 RESTful Web APIs thương mại (Foursquare, GitHub, Stripe [Create coupon, Create product], Tumblr, Yelp, YouTube [Get comment threads, Get videos, Search]; 5–31 tham số/op, 50%–81% tham số có phụ thuộc; Table 1, p. 9) | Tỷ lệ sinh ca kiểm thử hợp lệ (`Valid %`, trả 2XX); thời gian sinh 1,000 test (giây); số failure phát hiện theo 5 oracle (`5XX`, `OAS`, `2XX_P`, `2XX_D`, `4XX`) | Random Testing (RT) cài đặt cùng trong RESTest (cùng ngân sách: 1,000 nominal cho TN1; 1,000 nominal + 1,000 faulty cho TN2) | TN1 (Table 2, p. 11): CBT đạt trung bình 85.4% test hợp lệ (99.7% / 100% khi bổ sung ràng buộc thiếu trong tài liệu) so với 40.1% của RT (tăng trung bình +59.9%, tối đa +99% ở Stripe-CP: 100% vs 1.3%); thời gian sinh 104.5s (CBT) vs 2.0s (RT)/1,000 test. TN2 (Table 3, p. 12): CBT phát hiện 4,278 failures trên 9/9 operations so với 2,920 failures trên 5/9 của RT; hai oracle mới `2XX_D` (774) và `4XX` (1,289) phát hiện 2,063 failures mà RT không phát hiện được. | [GitHub](https://github.com/isa-group/icsoc-2020-supplementary-material) | Internal: có thể tồn tại lỗi trong RESTest/IDLReasoner; đặc tả OAS cho 3 API (Foursquare, Tumblr, Yelp) phải tự viết từ tài liệu web; không chạy lặp lại 10–30 lần và kiểm định thống kê do giới hạn quota API (vd. YouTube Search 100 req/ngày). External: chỉ thử 9 operations trên 6 API ở mức đơn lẻ (chưa hỗ trợ chuỗi nhiều request) (Sec. 5, pp. 13–14). | `P I` | **Cao** (4/4) |
| **R126** | Snowballing (Seed `Bao_R231`, forward) | Ma, J., He, N., Xi, J., Xing, M., Liu, L., Luo, J., Fu, X., Wu, C., Wang, H., Gao, Y., & Yue, Y. (2026). *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*. Proc. ACM Program. Lang. (OOPSLA). DOI: [10.1145/3798219](https://doi.org/10.1145/3798219) | APIDiffer (Python 3, `hypothesis-jsonschema` + fact-based semantics-aware generator + Kurtosis 30-node differential testing) + OpenAI GPT-5 (`temperature=0`, lọc dương tính giả) | 11 Ethereum mainnet clients (5 EL JSON-RPC clients: Geth v1.15.12, Nethermind v1.31.11, Besu 25.6.0, Erigon v3.0.11, Reth v1.4.8; 6 CL RESTful Beacon-API clients: Lighthouse v7.0.1, Prysm v6.0.4, Teku 25.5.0, Nimbus v25.6.0, Lodestar v1.31.0, Grandine 1.1.1; phủ 100% EL & 99.93% CL mainnet; Table 2, p. 111:4) | Statement/function code coverage (gói API & toàn codebase bằng Go cover / `llvm-cov`); bộ nhớ RAM (Mean & Peak MB); số lỗi thật phát hiện (CWE & tỷ lệ xác nhận/sửa); False Discovery Rate (`FDR = FP / (TP + FP)`) | EtherDiffer (`commit c8c13a3`) và rpctestgen (`commit 77b37aa`) cho EL API; EvoMaster v4.0.0 cho CL RESTful Beacon-API; kèm 2 bản ablation (`w/o FSG`, `w/o FPF`) | Coverage (Table 4, p. 111:15): Geth đạt 32.40% tổng (`+9.83%` vs EtherDiffer 29.50%, `+11.72%` vs rpctestgen 29.00%), `ethapi` 43.20% (`+77.77%`), `catalyst` 40.40% (`+89.67%`); Lighthouse gói API đạt 65.83% statement / 57.08% function (`+20.44%` / `+33.68%` vs EvoMaster 54.66% / 42.70%); RAM trung bình 41.84 MB (peak 70.16 MB) vs 4,284.61 MB (EtherDiffer) & 2,586.35 MB (EvoMaster). Lỗi thật (Tables 5–6, pp. 111:16–18): 72 lỗi trên cả 11 clients (63 lỗi mới, 65 xác nhận = 90.28%, 53 đã sửa, gồm 3 lỗi đặc tả). Ablation (Tables 7–8, pp. 111:20–21): bỏ FSG làm giảm 17.57%–20.69% coverage gói API; FPF giảm FDR từ 65.38%→28.00% (Geth, `-37.38%`) và 50.94%→16.13% (Lighthouse, `-34.81%`). | [Zenodo](https://doi.org/10.5281/zenodo.18809463) | Internal: phụ thuộc chất lượng đặc tả API; khó sinh tham số mật mã hợp lệ (vd. chữ ký BLS); kiểm thử sai biệt bỏ sót lỗi nếu mọi client cùng sai giống nhau; không dùng phản hồi coverage lúc sinh input; rủi ro LLM phân loại nhầm ở bước lọc FP. External: chỉ đánh giá trên JSON-RPC và RESTful Beacon-API của Ethereum, chưa kiểm chứng trên GraphQL hay hệ thống ngoài blockchain (Sec. 6.2, pp. 111:23–24). | `P I` | **Cao** (4/4) |
| **R194** | Snowballing (Seed `Bao_R231`, forward) | Martin-Lopez, A., Segura, S., & Ruiz-Cortés, A. (2022). *Online Testing of RESTful APIs: Promises and Challenges*. ESEC/FSE 2022, pp. 408–420. DOI: [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) | Hệ sinh thái 228 bots chạy trên RESTest (75 test bots kết hợp R/RW × FD/CDG/DP/SD/CD × RT/CBT/ART + 3 JS garbage collectors + 75 Allure reporters + 75 coverage computers; không dùng LLM) | 13 RESTful Web APIs công nghiệp & mã nguồn mở chạy production (Amadeus, DHL, FDIC, Foursquare, LanguageTool, Marvel, Ohsome, OMDb, RESTCountries, Spotify, Stripe, Yelp, YouTube [Comments & Search]; 189 operations, 1,694 tham số; Table 1, p. 410) | Tổng failures & lỗi duy nhất theo 6 oracle (`F_5XX_V`, `F_5XX_I`, `F_400`, `F_2XX_P`, `F_2XX_D`, `F_OAS`); Failure/Fault Detection Ratio (`FDR`, `FtDR`); `APFD`; độ bao phủ đặc tả OpenAPI (%) | Đối chứng nội bộ giữa 5 chiến lược sinh dữ liệu (`CDG`, `CD`, `SD` hợp lệ vs `DP`, `FD` không hợp lệ) và 3 kỹ thuật sinh test (`RT`, `CBT`, `ART`) trên 75 bots (không so với tool ngoài RESTest) | Trong 15 ngày (378 giờ), 1,101,846 test cases phát hiện 389,216 failures (`FDR` 0.04–0.79; 243,394 = 63% `F_OAS`), gom thành 4,818 cụm và xác nhận thủ công 254 lỗi tái lập được trên 13 APIs (147 lỗi xác nhận trên 11 APIs trừ FDIC/Ohsome; 65 lỗi đã được developer xác nhận/sửa; Table 4, pp. 413–416). Hợp lệ vs không hợp lệ (Sec. 4.3, pp. 415–416): dữ liệu hợp lệ tìm 76 lỗi, dữ liệu không hợp lệ tìm 81 lỗi (10 trùng); `DP` tìm nhiều lỗi duy nhất nhất (`55` vs `27` của `CDG`); trên YouTubeSearch, `CBT` chỉ cần ~50 test để đạt coverage tương đương `RT` ở ~700 test (Fig. 5, p. 415). | [Zenodo](https://doi.org/10.5281/zenodo.6941292) | Internal: có thể có lỗi trong RESTest/Allure; thuật toán phân cụm lỗi (ngưỡng NLD) phân loại nhầm 363/502 cụm tiềm năng (đã rà thủ công toàn bộ cụm báo cáo); FDIC (2,871 cụm) và Ohsome (1,445 cụm) quá lớn nên chỉ rà mẫu. External: 13 APIs (189 operations) có thể chưa đại diện cho mọi RESTful API (Sec. 7, p. 418). | `P I` | **Cao** (4/4) |

---

## 3. Chi tiết từng bài báo (Per-paper details)

### R020 — Gregor et al. (2025), *Benchmarking Component and Integration Testing in Microservices*
- **Venue / DOI:** IEEE SOSE 2025, [10.1109/SOSE67019.2025.00009](https://doi.org/10.1109/SOSE67019.2025.00009) (`12` pp.)
- **Tool/LLM:** JUnit 5, Testcontainers, WireMock, Mockito; không dùng LLM.
- **Dataset:** TrainTicket v0.0.4 (41 microservices; kiểm thử 37 services component, 19 services integration), theo dõi commit đến v1.0.0.
- **Metric:** Số ca kiểm thử, số lỗi thật & phân loại (F1–F27), tỷ lệ sửa lỗi, Venn lỗi theo loại test (Happy Path / Edge Case / Syntactic).
- **Đối chứng:** Không so với công cụ tự động ngoài; so sánh nội bộ theo mức kiểm thử và loại ca kiểm thử.
- **Kết quả chính:** 1,365 component + 210 integration tests; 51 lỗi (27 loại), 11 loại mới cho 3 taxonomy; Edge Case tìm riêng 29 lỗi vs Happy Path 14 vs cả hai 5 vs cả ba 3 vs Syntactic riêng 0 (Fig. 3, p. 9).
- **Code:** [github.com/tum-i4/train-ticket-with-test-suites](https://github.com/tum-i4/train-ticket-with-test-suites); [zenodo.15646869](https://doi.org/10.5281/zenodo.15646869).
- **Hạn chế (Sec. V, p. 10):** Thiếu đặc tả nghiệp vụ chính thức; ranh giới "typical" input chủ quan (p. 9); chỉ 1 hệ thống benchmark không có người dùng thật.

### R094 — Martin-Lopez et al. (2020), *RESTest: Black-Box Constraint-Based Testing of RESTful Web APIs*
- **Venue / DOI:** ICSOC 2020 (LNCS), [10.1007/978-3-030-65310-1_33](https://doi.org/10.1007/978-3-030-65310-1_33) (`16` pp.)
- **Tool/LLM:** RESTest + IDLReasoner (MiniZinc) + REST Assured (Java JDK 8); không dùng LLM.
- **Dataset:** 9 operations / 6 REST APIs thương mại (Foursquare, GitHub, Stripe, Tumblr, Yelp, YouTube; 5–31 tham số/op).
- **Metric:** `% valid tests`, thời gian sinh 1,000 test (s), số failure theo 5 oracle (`5XX`, `OAS`, `2XX_P`, `2XX_D`, `4XX`).
- **Đối chứng:** Constraint-Based Testing (`CBT`) vs Random Testing (`RT`), 1,000 nominal + 1,000 faulty/SUT.
- **Kết quả chính:** CBT đạt 85.4%–100% test hợp lệ vs 40.1% của RT (Table 2, p. 11); phát hiện 4,278 failures trên 9/9 ops vs 2,920 trên 5/9 của RT; 2 oracle mới `2XX_D` + `4XX` phát hiện 2,063 failures mà RT bỏ sót (Table 3, p. 12).
- **Code:** [github.com/isa-group/icsoc-2020-supplementary-material](https://github.com/isa-group/icsoc-2020-supplementary-material).
- **Hạn chế (Sec. 5, pp. 13–14):** Không chạy lặp 10–30 lần & không kiểm định thống kê do giới hạn quota API (YouTube-S: 100 req/ngày); phải viết tay OAS cho 3 API; chỉ kiểm thử đơn operation.

### R126 — Ma et al. (2026), *When Specifications Meet Reality: Uncovering API Inconsistencies in Ethereum Infrastructure*
- **Venue / DOI:** PACMPL (OOPSLA 2026), [10.1145/3798219](https://doi.org/10.1145/3798219) (`31` pp., `arXiv:2603.06029`)
- **Tool/LLM:** APIDiffer (Python 3, `hypothesis-jsonschema`, Kurtosis 30-node testnet) + OpenAI GPT-5 (`temperature=0`).
- **Dataset:** 11 Ethereum mainnet clients (5 EL JSON-RPC + 6 CL RESTful Beacon-API), 14 vòng chạy, 20 test/API/vòng (5 syntactic-invalid, 5 syntactic-valid, 10 semantic-valid).
- **Metric:** Statement/function code coverage (gói API & toàn codebase), RAM (Mean/Peak MB), số lỗi thật theo CWE, False Discovery Rate (`FDR`).
- **Đối chứng:** EtherDiffer, rpctestgen (EL); EvoMaster v4.0.0 (CL RESTful Beacon-API); ablation `w/o FSG` và `w/o FPF`.
- **Kết quả chính:** 72 lỗi thật (65 xác nhận = 90.28%, 53 đã sửa, 3 lỗi đặc tả); coverage gói API tăng tới +89.67% (EL) và +33.68% (CL); FPF giảm FDR từ 65.38%→28.00% (Geth) và 50.94%→16.13% (Lighthouse); RAM chỉ 41.84 MB trung bình (Tables 4–8, pp. 111:15–21).
- **Code:** [zenodo.18809463](https://doi.org/10.5281/zenodo.18809463).
- **Hạn chế (Sec. 6.2, pp. 111:23–24):** Phụ thuộc chất lượng đặc tả (thiếu ràng buộc ngữ nghĩa & xử lý lỗi); hạn chế oracle differential testing khi mọi client cùng sai; không có phản hồi coverage lúc chạy; rủi ro LLM phân loại nhầm lỗi thật thành FP.

### R194 — Martin-Lopez et al. (2022), *Online Testing of RESTful APIs: Promises and Challenges*
- **Venue / DOI:** ESEC/FSE 2022, pp. 408–420, [10.1145/3540250.3549144](https://doi.org/10.1145/3540250.3549144) (`13` pp.)
- **Tool/LLM:** Hệ sinh thái 228 bots chạy trên RESTest (75 test bots + 3 JS garbage collectors + 75 Allure reporters + 75 coverage computers); không dùng LLM.
- **Dataset:** 13 RESTful APIs công nghiệp (189 operations, 1,694 tham số), chạy 15 ngày (378 giờ), 1,101,846 test cases.
- **Metric:** Failures & lỗi duy nhất theo 6 oracle, `FDR`, `FtDR`, `APFD`, OpenAPI coverage (%).
- **Đối chứng:** So sánh nội bộ 5 chiến lược sinh dữ liệu (`CDG, CD, SD` vs `DP, FD`) và 3 kỹ thuật sinh test (`RT, CBT, ART`) — không phải thí nghiệm so sánh đối chứng chặt (Sec. 3.3.2, p. 411).
- **Kết quả chính:** 389,216 failures (`FDR` 0.04–0.79), 254 lỗi tái lập (147 lỗi xác nhận trên 11 APIs, 65 được developer xác nhận/sửa); dữ liệu hợp lệ tìm 76 lỗi vs không hợp lệ tìm 81 lỗi (10 trùng), trong đó `DP` tìm 55 lỗi duy nhất (Sec. 4.3, pp. 415–416).
- **Code:** [zenodo.6941292](https://doi.org/10.5281/zenodo.6941292).
- **Hạn chế (Sec. 6–7, pp. 417–418):** Phân cụm lỗi NLD phân loại nhầm 363/502 cụm tiềm năng; FDIC/Ohsome quá lớn chỉ rà mẫu; kết quả phụ thuộc cách cài đặt kỹ thuật trong RESTest; 13 APIs có thể chưa đại diện toàn bộ miền REST API.

---

## 4. Chi tiết chấm cột `Tin cậy` (4 câu hỏi)

Quy ước 4 câu hỏi: **(1)** Thiết kế thực nghiệm rõ ràng? **(2)** Dataset và cỡ mẫu rõ? **(3)** Có baseline / đối chứng? **(4)** Metric có định nghĩa & cách đo rõ? → **3–4 = `Cao`** · **2 = `Vừa`** · **0–1 = `Thấp`**.

| ID | (1) Thiết kế rõ ràng | (2) Dataset & cỡ mẫu rõ | (3) Có baseline / đối chứng | (4) Metric có định nghĩa & cách đo | Tổng "có" | Mức `Tin cậy` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **R020** | Có | Có | Không | Có | 3/4 | **Cao** |
| **R094** | Có | Có | Có | Có | 4/4 | **Cao** |
| **R126** | Có | Có | Có | Có | 4/4 | **Cao** |
| **R194** | Có | Có | Có | Có | 4/4 | **Cao** |

---

## 5. Ghi chú khoảng trống RQ (liên kết sang `rq-check.md` — RBL-2)

* **Tất cả `4/4` bài `INCLUDE` (`R020`, `R094`, `R126`, `R194`) đều chỉ khớp `2/4` yếu tố (`P I`)**:
  * **Thiếu `C` (GAP-C):** Chưa bài nào thực hiện thí nghiệm đối chứng có kiểm soát giữa *Equivalence Partitioning đầy đủ (valid + invalid classes)* với đường cơ sở *Equivalence Partitioning chỉ dùng lớp hợp lệ (valid-only EP)*.
  * **Thiếu `O` (GAP-M / GAP-O):** Chưa bài nào đo **requirement-based mutation score** — cả 4 bài đều đo bằng số lỗi/failure thực tế, code coverage, hoặc OpenAPI coverage.
* **Ứng viên phản chứng / tài liệu nền 12 tháng gần đây (đã đối chiếu chi tiết trong `rq-check.md`):**
  * `R119` (`arXiv:2604.25862`, accepted EASE 2026): *RESTestBench* — khớp `P O`, không đánh giá EP xác định.
  * `R100` (ACM TOSEM 2026, `10.1145/3861082`): *HttpMutator* — đo HTTP-response mutation score, không cô lập valid-only vs valid+invalid EP.
  * `R141` (ACM FSE 2025, `10.1145/3728964`): *EmRest* — có ablation bỏ *Exceptional Testing* nhưng trên pipeline PICT + lỗi 4xx/5xx, không đo requirement-based mutation score.
