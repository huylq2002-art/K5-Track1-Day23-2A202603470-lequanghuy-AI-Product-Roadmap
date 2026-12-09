# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**. Thiết kế cho việc AI trực tiếp có hạng cao nhất: **Hỏi đáp Onboarding Buddy có trích dẫn đúng phân quyền cho nhân viên mới (Việc #3, PR-04/PR-12)**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn sẵn câu trả lời nháp kèm đoạn trích từ tài liệu HR đã duyệt đúng phạm vi vị trí và bài học; không tự gửi cho nhân viên. | Đọc toàn bộ nháp, đối chiếu đoạn trích nguồn, tự chỉnh sửa và bấm gửi từng câu trả lời. | Không cần: điểm xuất phát | Dữ liệu: bộ tài liệu Four C theo vị trí pilot đã được HR duyệt và gắn phiên bản. Hạ tầng: nhật ký từng lượt gọi AI và hộp phản hồi HR. Tuân thủ: hiển thị thông báo đang tương tác với AI (Luật Trí tuệ nhân tạo, Điều 11). Con người: phân công HR duyệt 100% ca. | 100% | Chuyên viên HR phụ trách tri thức |
| Mức 1 · Hỗ trợ có duyệt | Tự trả lời nhóm câu hỏi thường gặp hẹp thuộc tài liệu đã duyệt (quy trình chung, lịch học, liên hệ); tự chuyển HR mọi ca ngoài phạm vi hoặc độ tin cậy thấp. | Duyệt toàn bộ ca chuyển lên (ước tính ~35% tổng lượt) và kiểm tra ngẫu nhiên thêm 15% tổng lượt từ nhóm Buddy tự trả lời (tổng 50% lượt), có quyền thu hồi hoặc sửa phản hồi. | Đạt đủ ngưỡng nền ở thresholds.yaml (qua auto-check ≥ 80%, điểm judge ≥ 4,0/5, citation 100% câu có nguồn) và tỷ lệ trả lời đúng có trích dẫn đúng phiên bản ≥ 95% trên cùng ≥ 500 ca; tỷ lệ HR phải sửa nháp < 15% trên ≥ 500 lượt gợi ý ở Mức 0; 0 ca rò rỉ tài liệu sai quyền và 0 lỗi an toàn trên ≥ 500 ca (chứng minh lỗi thật < 0,6% theo quy tắc ba). Trưởng bộ phận HR và Phụ trách an toàn dữ liệu xác nhận. | Dữ liệu: bộ đề chuẩn ≥ 200 ca mở rộng lên ≥ 500 ca có 2 HR chấm chéo khớp ≥ 90%. Hạ tầng: hàng chờ duyệt HR, log token/trích dẫn và nút lùi ngay về Mức 0. Tuân thủ: hoàn tất ký duyệt chính sách dữ liệu PR-Q1 cho nhóm pilot. Con người: hướng dẫn HR trực hàng chờ và gắn nhãn lỗi trích dẫn. | 50% | Chuyên viên HR trực hội nhập |
| Mức 2 · Tự động một phần | Tự trả lời phần lớn câu hỏi thuộc cả 4 nhóm Four C theo đúng quyền phòng ban, vị trí và bài học đã ghim; tự từ chối và chuyển HR khi thiếu nguồn hoặc câu hỏi nhạy cảm. | Xử lý các ca Buddy chuyển lên (ước tính ~10% tổng lượt) và kiểm mẫu ngẫu nhiên 5% tổng lượt (tổng 15% lượt) kèm các ca sai cài bẫy để chống thiên lệch tự động. | Tỷ lệ trả lời đúng có trích dẫn ≥ 97% và 100% câu có nguồn trích đúng phiên bản trên ≥ 500 ca bộ đề giữ kín độc lập; điểm hữu ích của nhân viên mới ≥ 4,2/5 trên ≥ 100 lượt đánh giá thực tế; 0 ca rò rỉ sai quyền và 0 lỗi an toàn trên ≥ 1.000 ca (chứng minh lỗi thật < 0,3% theo quy tắc ba); tỷ lệ HR phát hiện ca sai cài bẫy ≥ 90% trên ≥ 30 ca cài bẫy. Trưởng bộ phận HR và Quản lý sản phẩm xác nhận. | Dữ liệu: kho tài liệu cập nhật phiên bản tự đồng bộ chỉ mục và bộ đề giữ kín ≥ 500 ca. Hạ tầng: bảng giám sát chất lượng và chi phí theo đợt, cảnh báo khi tỷ lệ từ chối tăng bất thường. Tuân thủ: hoàn tất hồ sơ phân loại rủi ro (Luật Trí tuệ nhân tạo, Điều 9) và lưu vết kiểm toán `/hr/audit`. Con người: lịch trực ca chuyển lên và quy trình giữ kỹ năng rà soát nguồn cho HR. | 15% | Chuyên viên HR trực ca và quản trị tri thức |
| Mức 3 · Tự động có giám sát | Tự xử lý trọn quy trình hỏi đáp trong toàn bộ phạm vi tài liệu được phép, tự tạm ẩn trích dẫn khi HR ẩn nguồn lỗi và chuyển ngoại lệ phức tạp kèm tóm tắt bối cảnh. | Theo dõi bảng chỉ số thời gian thực, xử lý khiếu nại ngoại lệ, kiểm mẫu ngẫu nhiên 5% tổng lượt và giữ quyền ngắt hệ thống về Mức 1 ngay khi vượt ngưỡng rủi ro. | Tỷ lệ trả lời đúng có trích dẫn ≥ 98% trên ≥ 1.000 ca độc lập; tỷ lệ khiếu nại nội dung sai < 0,5% và tỷ lệ chuyển HR đúng quy định ≥ 95% trên ≥ 1.000 lượt thực tế ở Mức 2; 0 ca rò rỉ sai quyền và 0 lỗi an toàn trên ≥ 3.000 ca (chứng minh lỗi thật < 0,1% theo quy tắc ba); thử nghiệm đối chứng trên ≥ 200 lượt (≥ 100 lượt mỗi nhóm) có điểm hữu ích không thấp hơn nhóm đối chứng quá 0,1 điểm trên thang 5. Đại diện lãnh đạo nhân sự và Phụ trách an toàn dữ liệu xác nhận. | Dữ liệu: nguồn đa phòng ban có lịch sử phiên bản và bộ kiểm thử hồi quy tự động sau mỗi lần cập nhật chính sách. Hạ tầng: giám sát sự cố thời gian thực, tự động khóa nguồn bị thu hồi và diễn tập lùi mức định kỳ. Tuân thủ: rà soát định kỳ hồ sơ rủi ro và kiểm toán quyền truy cập. Con người: phân công người trực sự cố có thẩm quyền dừng hệ thống ngay lập tức. | 5% | Nhóm vận hành HR và phụ trách an toàn |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 250 đồng
- Số phút mỗi lần duyệt: 2 phút
- Chi phí một giờ của người duyệt: 90.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 4.500 đồng
- Nguồn các số trên: Chưa có tệp CS9 nên cả 5 số đều là ước lượng, có đối chiếu mốc kỹ thuật thực đo của P-018. Một việc là 1 lượt hỏi đáp hội nhập của nhân viên mới. Chi phí mô hình 150 đồng là mức dự phòng cho ngữ cảnh RAG dài (~1.500 input + 350 output tokens), đối chiếu với 2 mốc thật ở [QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md): `837 input / 1.052 output tokens` trên `gpt-4o` ở lượt sinh bài học ngày 03/12/2026 (dòng 2227) và tổng ước tính `0,015344 USD` cho cả đợt chạy tổng hợp SDD-049 gồm thiết lập, eval 12 ca và chạy lại trên trình duyệt (dòng 1120), đồng thời nằm trong trần `cost_per_run_max_usd: 0.50` ở [thresholds.yaml](../nguon-p018/eval/thresholds.yaml). Chi phí hạ tầng 250 đồng phân bổ VPS và PostgreSQL/pgvector. Người duyệt là chuyên viên HR (ước tính lương ~15–16 triệu đồng/tháng ÷ 176 giờ ≈ 90.000 đồng/giờ, mỗi lần duyệt tốn 2 phút). Vì là công cụ nội bộ không thu phí trực tiếp, giá trị mỗi việc tính theo quy ước thời gian tiết kiệm: giảm 3 phút HR tự tra cứu và phản hồi (`3 ÷ 60 × 90.000 = 4.500 đồng`). Các số ước lượng này sẽ thay bằng số đo log thực tế ở ngày 60.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 3.400 | 24% |
| Mức 1 | 50% | 1.900 | 58% |
| Mức 2 | 15% | 850 | 81% |
| Mức 3 | 5% | 550 | 88% |

- Kết luận từ bảng C: Với mục tiêu biên ≥ 60%, Mức 0 (biên 24%, chi phí 3.400 đồng) và Mức 1 (biên 58%, chi phí 1.900 đồng) đều chưa đạt vì chi phí giờ duyệt của HR còn quá lớn; do đó Mức 0 và Mức 1 chỉ nên chạy ngắn ở quy mô thử nghiệm để thu bằng chứng. Từ Mức 2 trở đi (biên 81%, chi phí 850 đồng) sản phẩm mới vượt ngưỡng 60%, nên Mức 2 là đích mở rộng chính, còn Mức 3 (biên 88%, chi phí 550 đồng) chỉ xem xét sau khi vận hành tốt qua nhiều phòng ban.
