# Tài liệu nguồn P-018 Onboarding Buddy

Thư mục này lưu bản sao nguyên vẹn 5 tệp tài liệu từ dự án nhóm **P-018 Onboarding Buddy** (nhánh `main`, commit `71e39751ae4198b2221c90e4e8b628ab9aa92574`) để giảng viên và TA mở đối chiếu trực tiếp trên repo Public do repo dự án gốc đang ở chế độ Private.

| Tệp | Nội dung dùng đối chiếu trong bài lab |
|---|---|
| [PRODUCT.md](PRODUCT.md) | Phạm vi sản phẩm v1, vai trò Superadmin/HR/Employee, nguyên tắc nguồn duyệt và phân quyền |
| [docs/product-requirements.md](docs/product-requirements.md) | Yêu cầu PR-01 đến PR-19, quyết định DEC-054, mục mở PR-Q1, quy tắc quiz 5–7 câu (≥ 70%) và lịch học 1–30 ngày |
| [eval/golden_dataset.yaml](eval/golden_dataset.yaml) | Bộ đề khung hiện có gồm 10 ca mẫu (chưa phủ tình huống HR theo vị trí) |
| [eval/thresholds.yaml](eval/thresholds.yaml) | Bộ ngưỡng đánh giá nền (`pass_rate_min: 0.8`, `judge_min_avg: 4.0`, `safety_zero_fail: true`, `citation_min_for_kb_cases: 1.0`, `cost_per_run_max_usd: 0.50`) |
| [implementation/QA-REPORT.md](implementation/QA-REPORT.md) | Nhật ký kiểm thử trên môi trường phát triển và dữ liệu giả lập (gồm kết quả eval SDD-049, ước tính chi phí 0,015344 USD, số đo token `gpt-4o`, số ca pytest SDD-208/215/216) |

Các số liệu chi phí và thời gian duyệt chưa có tệp CS9 đều ghi rõ là ước lượng trong bài làm, tách riêng với số liệu trích từ 5 tệp trên.
