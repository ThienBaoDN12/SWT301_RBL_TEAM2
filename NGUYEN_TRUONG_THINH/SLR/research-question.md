# Câu hỏi nghiên cứu từ gap — Nguyễn Trường Thịnh (SE194340)

**Ngày:** 2026-12-14

Dựa trên cột "Hạn chế paper nêu" (mục 1 của `gap.md`) và `evidence-table.md`. Đây là phần cá nhân; nhóm trưởng sẽ gộp với bảng của các bạn khác trong `team-synthesis/rq-validation.md`.

## 1. Gộp hạn chế (9 paper ở mục 1 của `gap.md`)

Paper cùng nhóm tác giả đếm là 1: R001, R177, R178, R179 cùng nhóm SCORE Lab (Universidad de Sevilla, có Sergio Segura).

| Hạn chế (viết gọn) | Paper nêu | Paper đã giải quyết | Còn lại | Mạnh/yếu | Loại |
|---|---|---|---|---|---|
| Chỉ đánh giá trên ít API/dịch vụ (3 đến 30), kết quả có thể không đại diện | R001, R177, R179 (cùng nhóm, tính 1), R007, RESTestBench | không có | 3 | **Mạnh** (cả 3 đều Tin cậy Cao; RESTestBench tôi chấm 4/4) | GAP-D |
| Ít lần chạy, thiếu kiểm định thống kê | R177, RESTestBench | không có | 2 | Yếu | GAP-D |
| Kết quả dao động do LLM ngẫu nhiên | R007, R018 | không có | 2 | Yếu | GAP-T |
| Đặc tả API thiếu ràng buộc ngữ nghĩa hoặc lệch với code | R018, RESTestBench | không có | 2 | Yếu | GAP-D |
| Chỉ thử 2 công cụ sinh test | R001 | không có | 1 | Yếu | GAP-T |

**Gap của RQ ban đầu** (ghi trước khi đếm, không sửa lại): "Chưa ai so test sinh bằng EP có lớp không hợp lệ với EP chỉ có lớp hợp lệ trên requirements-based mutation score." Loại: GAP-C.
→ Rơi vào: **không dòng nào trong bảng hạn chế khớp** (không paper nào tự nêu thiếu đối chứng này), nên đây là giả định của nhóm. Tuy vậy, cột Đối chứng của `evidence-table.md` cho thấy 0/9 paper có đối chứng EP chỉ lớp hợp lệ, nên giả định có căn cứ.

## 2. Phát biểu gap (gap mạnh duy nhất)

**Gap A (GAP-D):** Trong 9 paper đã xem xét, 5 paper (R001, R007, R177, R179, RESTestBench; tính theo nhóm tác giả là 3) cùng nêu hạn chế chỉ đánh giá trên ít API hoặc dịch vụ (từ 3 đến 30) nên kết luận có thể không đại diện; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm).

Căn cứ (trích nguyên văn ở mục 1 của `gap.md`): R001 tr. 34, R007 tr. 9, R177 tr. 14, R179 tr. 11, RESTestBench §6.

## 3. Câu hỏi nghiên cứu đề xuất

**RQ lấp gap A:** Trên toàn bộ requirement của cả 3 dịch vụ trong RESTestBench (thay vì tập con 20 requirement), test sinh bằng EP có lớp hợp lệ và không hợp lệ đạt requirements-based mutation score khác EP chỉ có lớp hợp lệ bao nhiêu?

| PICO | RQ đề xuất | So với RQ ban đầu |
|---|---|---|
| P | Toàn bộ requirement của 3 dịch vụ RESTestBench + đặc tả OpenAPI | **Khác:** mở rộng từ 20 requirement ra cả 3 dịch vụ (vì gap A là GAP-D) |
| I | EP có lớp hợp lệ + không hợp lệ, một đại diện mỗi lớp, sinh bằng script | = |
| C | EP chỉ lớp hợp lệ, cùng script và đặc tả | = |
| O | Requirements-based mutation score (đo bằng số, công cụ có sẵn của RESTestBench) | = |

- **Nhãn tính mới:** extension so với RQ ban đầu (khác 1 yếu tố P). So với paper gần nhất (R007, RESTestBench: giống 2/4) thì vẫn là new.
- **Vì sao gap còn trống:** khó và tốn công. R177 nêu rõ bị giới hạn bởi quota của API thương mại (ví dụ YouTube-S chỉ nhận 100 request mỗi ngày). Các bài còn lại không nêu lý do; suy đoán của tôi là viết requirement và mutation bằng tay cho mỗi dịch vụ tốn nhiều công. Chưa thấy dấu hiệu đã có người thử nhưng không hiệu quả (trong phạm vi tài liệu đã tìm).
- **Lưu ý khả thi (để nhóm chấm ở Bước 3):** RESTestBench chỉ có 3 dịch vụ, nên RQ này chỉ lấp được một phần gap A (rộng hơn 20 requirement, nhưng vẫn là 3 dịch vụ). Muốn lấp hẳn thì phải tự viết requirement và mutation cho dịch vụ mới (dạng đắt của GAP-D, chưa ước tính được số giờ).

**Lợi ích nếu lấp gap:** Nhóm muốn biết thêm lớp không hợp lệ vào EP giúp tăng requirements-based mutation score bao nhiêu khi đo trên cả 3 dịch vụ, để giúp người kiểm thử REST API quyết định có nên tốn thêm công thiết kế lớp không hợp lệ không, vì hiện các nghiên cứu chỉ đo trên ít dịch vụ. Nếu mức tăng giống nhau ở cả 3 dịch vụ thì có căn cứ để luôn thiết kế lớp không hợp lệ; nếu chỉ tăng ở một số dịch vụ, hoặc chưa thấy khác biệt, thì người kiểm thử biết cần xét loại dịch vụ trước khi đầu tư thêm.
