# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề chuẩn đạt ≥ 200 ca có 2 HR chấm khớp ≥ 90%; 100% bảng kiểm dữ liệu PR-Q1 đã ký duyệt; ≥ 95% tài liệu vị trí pilot đã gắn phạm vi và phiên bản hiệu lực | Thiếu bất kỳ ngưỡng nào thì giữ nguyên Mức 0 và lùi mốc mở rộng phạm vi câu hỏi; đạt đủ thì bắt đầu gom log chạy thử và mở rộng bộ đề lên 500 ca | Trưởng bộ phận HR và Phụ trách an toàn dữ liệu |
| Ngày 60 | Qua auto-check ≥ 80% và đúng có trích dẫn ≥ 95% trên ≥ 500 ca (judge ≥ 4,0/5, citation 100%); HR sửa nháp < 15% trên ≥ 500 lượt Mức 0; 0 ca rò rỉ sai quyền trên ≥ 500 ca; ≥ 98% lượt có đủ log chi phí (báo sớm nếu chi phí Mức 1 > 2.200 đồng/lượt) | Qua đủ cổng thì bật Mức 1 cho nhóm câu hỏi thường gặp hẹp (50% lượt có HR duyệt); trượt cổng hoặc chi phí thực đo vượt trần thì báo sớm lãnh đạo, giữ Mức 0 và chỉnh kho nguồn; bất kỳ lúc nào có ≥ 1 ca rò rỉ quyền thì lùi ngay về Mức 0 | Trưởng bộ phận HR, Phụ trách an toàn dữ liệu và Quản lý sản phẩm |
| Ngày 90 | Đúng có trích dẫn ≥ 95% trên ≥ 500 ca; tỷ lệ tự xử lý không cần sửa ≥ 40%; 0 ca rò rỉ quyền trong suốt đợt thử; đạt ≥ 60 lượt hỏi đáp đúng/tuần; chi phí thực đo Mức 1 ≤ 2.200 đồng/lượt và dự báo Mức 2 giữ biên ≥ 60% | Đạt đủ thì chốt đầu tư tầng Tiếp theo (xây bộ đề giữ kín ≥ 500 ca để chấm cổng Mức 2, sinh bài Four C, xét mua OCR — chưa bật Mức 2 khi chưa qua cổng Mức 2); chỉnh nguồn hoặc prompt nếu chỉ lệch 1 chỉ số phụ; dừng mở rộng và giữ Mức 0 nếu chạm điều kiện dừng | Quản lý sản phẩm, Trưởng bộ phận HR và Phụ trách an toàn dữ liệu |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề ≥ 500 ca và tập giữ kín: đúng có trích dẫn ≥ 95% (Mức 1) hoặc ≥ 97% (Mức 2), 0 ca rò rỉ quyền và 0 lỗi an toàn; chi phí mỗi lượt tăng ≤ 15% và biên Mức 2 giữ ≥ 60% | Giữ mô hình cũ nếu mô hình mới trượt cổng; nếu đạt cổng và tăng độ đúng hoặc giảm chi phí thì chuyển đổi theo 5 bước (chạy lại bộ đề, tính lại bảng C, rà lại rủi ro bị nuốt, cập nhật lộ trình, báo người dùng và theo dõi khiếu nại 2 tuần) | Kỹ sư AI và Quản lý sản phẩm |
| Giá mô hình thay đổi | Giá API đổi làm biên thực đo ở Mức 2 tụt dưới 60% hoặc chi phí Mức 1 vượt 2.200 đồng/lượt | Tính lại toàn bộ bảng C; nếu biên tụt dưới 60% thì đổi sang mô hình gọn hơn đạt cùng cổng, rút gọn ngữ cảnh truy xuất hoặc thu hẹp phạm vi câu hỏi thay vì ép tăng mức tự động | Quản lý sản phẩm và Kỹ sư AI |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ trọng câu hỏi hội nhập phụ thuộc trực tiếp vào tài liệu, phân quyền và phiên bản nội bộ riêng < 50% tổng nhu cầu, hoặc chi phí mua sẵn rẻ hơn tự vận hành ≥ 30% cùng mức an toàn | Bỏ các việc bị nuốt hoặc chuyển phần hỏi đáp chung sang Mua; giữ lại phần tự xây ở lớp phân quyền tài liệu, phiên bản bài học Four C và luồng duyệt HR | Quản lý sản phẩm và Đại diện lãnh đạo nhân sự |
| Quy định mới hoặc hạn tuân thủ | 100% yêu cầu kiểm soát theo Luật Trí tuệ nhân tạo (Điều 9, Điều 11) và quy định bảo vệ dữ liệu cá nhân hoàn thành tối thiểu 14 ngày trước ngày có hiệu lực | Đưa hạng mục tuân thủ lên thành mốc cứng ở tầng Bây giờ; chưa ký đủ hồ sơ trước hạn thì tạm khóa tự trả lời (lùi về Mức 0) cho tới khi bổ sung xong bằng chứng | Phụ trách an toàn dữ liệu và Trưởng bộ phận HR |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Onboarding Buddy trích dẫn nhầm chính sách của phòng ban khác hoặc phiên bản cũ đã hết hiệu lực khiến nhân viên mới làm sai quy trình và lãnh đạo yêu cầu đóng dự án. | Điều kiện dừng | Dòng 8, tầng Bây giờ (`3-lo-trinh-ba-tang.md`): quy tắc ngắt khẩn cấp bất kỳ lúc nào có ≥ 1 ca rò rỉ tài liệu sai quyền thì khóa Mức 1 và lùi lập tức về Mức 0; kèm cổng 0 ca sai quyền trên ≥ 500–1.000 ca ở dòng 5. |
| 2 | Nhóm vội chạy thử khi bộ đề mới có 10 ca mẫu và chưa chốt người sở hữu dữ liệu PR-Q1 nên không đo được tỷ lệ sai và bị bộ phận an toàn dữ liệu yêu cầu dừng giữa chừng. | Việc tầng Bây giờ | Dòng 1 và dòng 6, tầng Bây giờ (`3-lo-trinh-ba-tang.md`): xếp việc xây bộ đề ≥ 200 ca có 2 HR chấm khớp ≥ 90% (#1) và ký duyệt hồ sơ PR-Q1 (#2) làm xong trước ngày 30 rồi mới xét Mức 1. |
| 3 | Nhà cung cấp tăng giá API hoặc các nền tảng quản trị nhân sự lớn tích hợp sẵn trợ lý hỏi đáp miễn phí khiến chi phí tự vận hành P-018 không còn lợi thế. | Rủi ro theo dõi | Dòng 5 (Giá mô hình thay đổi) và dòng 6 (Đối thủ hoặc nền tảng lớn ra tính năng tương tự) ở bảng A (`4-ra-soat.md`): tính lại bảng C để giữ biên ≥ 60% và chuyển sang Mua phần chung nếu bị nuốt. |
