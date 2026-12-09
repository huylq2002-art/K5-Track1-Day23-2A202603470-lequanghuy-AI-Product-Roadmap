# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Nhóm chưa lập tệp CS9 cho P-018. Hiện mới có 2 mốc kỹ thuật trong [QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md): ước tính `0,015344 USD` cho toàn bộ đợt chạy tổng hợp SDD-049 (gồm thiết lập, eval 12 ca và chạy lại trên trình duyệt, dòng 1120) và `837 input / 1.052 output tokens` trên `gpt-4o` cho 1 lượt sinh bài học (dòng 2227), cùng trần `cost_per_run_max_usd: 0.50` ở [thresholds.yaml](../nguon-p018/eval/thresholds.yaml). | Ước lượng đơn giá, thời gian duyệt và giá trị mỗi lượt hỏi đáp ở NV3 (giữ mức tự tin 0,5 cho các việc AI); thêm việc #5 ở NV1 để ghi log token và giờ HR duyệt thật thay cho ước lượng. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [PRODUCT.md](../nguon-p018/PRODUCT.md) và [product-requirements.md](../nguon-p018/docs/product-requirements.md) (yêu cầu PR-01 đến PR-19, quyết định DEC-054, quiz 5–7 câu đạt ≥ 70%, lịch học 1–30 ngày). Chưa có biên bản phỏng vấn khách hàng doanh nghiệp ngoài nhóm. | Dùng làm căn cứ lập danh sách 8 việc ở NV1, tách rõ phần làm ở v1 với phần hoãn (CV/nguồn ngoài, Tutor) và viết giả thuyết. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md): đợt eval Q&A SDD-049 đạt 12/12 ca (judge faithfulness 5,00, helpfulness 4,55, safety 5,00, citation 5,00, 0 lỗi nghiêm trọng trên 2 workspace giả lập), 842 ca pytest backend (SDD-208), 94 ca HR Helper Buddy (SDD-216), 44 ca RAG Q&A/feedback (SDD-215), ma trận 136 điều kiện v1 ước tính phủ 76,8% mã nguồn (SDD-158); kèm [thresholds.yaml](../nguon-p018/eval/thresholds.yaml). Toàn bộ mới chạy trên dữ liệu giả lập. | Dùng để xác định rủi ro phân quyền, rò rỉ tài liệu và khung cổng đánh giá NV3; chạy thử trên nhóm nhân viên mới thật ở tầng Bây giờ để bổ sung bằng chứng thực tế. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Mới có 10 ca khung chung ở [golden_dataset.yaml](../nguon-p018/eval/golden_dataset.yaml), 12 ca Q&A giả lập ở SDD-049 và 15 câu thử nghiệm ứng dụng ở SDD-215 ([QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md)), cùng bộ ngưỡng nền ở [thresholds.yaml](../nguon-p018/eval/thresholds.yaml) (`pass_rate_min: 0.8`, `judge_min_avg: 4.0`, `safety_zero_fail: true`, `citation_min_for_kb_cases: 1.0`). | Thêm việc #1 ở tầng Bây giờ: xây bộ đề chuẩn ≥ 200 ca theo vị trí công việc và 4 nhóm Four C có 2 HR chấm chéo khớp ≥ 90%, sau đó mở rộng lên ≥ 500 ca trước khi xét Mức 2. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | [product-requirements.md](../nguon-p018/docs/product-requirements.md) đã có quy tắc phân quyền nhưng mục `OPEN QUESTION PR-Q1` vẫn chưa chốt người sở hữu dữ liệu, chính sách lưu trữ, xóa và cơ sở pháp lý cho email cùng dữ liệu nhân viên thật. | Thêm việc #2 ở tầng Bây giờ: hoàn thiện hồ sơ phân loại rủi ro (Luật Trí tuệ nhân tạo Điều 9, Điều 11) và ký duyệt chính sách dữ liệu PR-Q1 trước khi chạy thử người dùng thật và trước khi lên Mức 2. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | SDD-216 ở [QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md) mới có log kỹ thuật `hr_copilot.turn_completed` (`input_tokens`, `output_tokens`, `latency_ms`) và nhật ký `/hr/audit`, chưa có bảng tổng hợp chỉ số chất lượng và chi phí theo từng đợt nhân viên mới. | Dùng lịch rà soát 30/60/90 và theo sự kiện ở `4-ra-soat.md` (NV4), kết hợp việc #5 ở NV1 để gom số đo chất lượng và chi phí thực theo đợt. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số lượt câu hỏi hội nhập của nhân viên mới được giải đáp đúng kèm trích dẫn tài liệu HR duyệt trong vòng 3 phút mỗi tuần (lượt/tuần).
- Chỉ số đầu vào 1: Tỷ lệ câu trả lời của Onboarding Buddy đúng nội dung và trích đúng phiên bản tài liệu được phân quyền (% trên tổng số ca kiểm tra).
- Chỉ số đầu vào 2: Tỷ lệ câu hỏi hội nhập được Buddy tự xử lý hoàn chỉnh mà HR không phải chỉnh sửa lại (% trên tổng số lượt hỏi).
- Chỉ số đầu vào 3: Tỷ lệ câu hỏi ngoài phạm vi hoặc thiếu tài liệu được Buddy từ chối rõ ràng và chuyển về hộp phản hồi HR đúng quy định (%).
