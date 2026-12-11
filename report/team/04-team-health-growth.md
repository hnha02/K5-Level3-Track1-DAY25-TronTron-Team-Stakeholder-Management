# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Điểm từng người ở [phiếu nháp](../working/04-diem-ca-nhan.md), theo thứ tự Diệp, Ngọc, Nhài, Hà Anh.

## Hiện trạng

| Khía cạnh | Điểm từng người | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- | --- |
| Chất lượng AI | 3, 4, 3, 5 | 3,75 | 3–5 | PoC trả lời được câu hỏi demo kèm trích dẫn, nhưng chưa có bộ câu hỏi kiểm thử hay số đo độ đúng. Bộ 50 câu mới là kế hoạch ở CP1/CP2. |
| Tiến độ | 4, 4, 3, 4 | 3,75 | 3–4 | PoC đã xong, CP1 và CP2 đã nộp. Kết nối kho tài liệu còn chờ IT và ATTT/Pháp chế duyệt; CP3 chưa xong khi chấm. |
| Tinh thần team | 3, 4, 5, 3 | 3,75 | 3–5 | Phối hợp ổn, nhưng hai người chấm 3 vì việc dồn vào vài người và trở ngại thường chỉ nêu khi đã sát hạn. |
| Tốc độ ra sản phẩm | 3, 5, 4, 4 | 4,00 | 3–5 | Sửa prompt hoặc nạp thêm văn bản vào PoC nhanh, nhưng chưa có môi trường pilot nên chưa đo được thời gian từ lúc sửa đến lúc người dùng dùng được. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Ba khía cạnh cùng lệch 2 điểm (3–5). Nhóm bàn **chất lượng AI** trước vì đây cũng là mối lo chính của COO và chuyên viên HR. Người chấm 5 dựa vào kết quả demo PoC; người chấm 3 cho rằng chưa có số đo thì chưa thể nói AI tốt. Kết luận: nhóm đang đánh giá theo cảm nhận, nên cần một bộ kiểm thử chung trước khi trình COO. Với **tinh thần team**, độ lệch cho thấy không phải ai cũng thấy được khối lượng việc và trở ngại của người khác, nên nhóm cần một nhịp rà việc cố định.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Đo chất lượng AI bằng số thay vì cảm nhận | Tuần 1–2: cùng chuyên viên HR chốt 50 câu hỏi kiểm thử có đáp án và nguồn. Tuần 3: chạy PoC trên bộ câu, ghi tỷ lệ trả lời đúng, trích đúng nguồn và ngày hiệu lực. Tuần 4: đề xuất ngưỡng đạt cho pilot. | Phùng Thị Nhài (chạy đo), Phạm Thị Hồng Ngọc (làm bộ câu với HR) | Bộ 50 câu được HR xác nhận; có bảng kết quả đo lần đầu và ngưỡng đạt đưa vào hồ sơ trình COO |
| Nêu trở ngại sớm và chia lại việc | Mỗi thứ Hai họp 15 phút: mỗi người nêu việc đang làm, trở ngại và việc cần người khác hỗ trợ. Ghi vào một bảng theo dõi chung. | Trần Thị Hà Anh | Đủ 4 buổi có ghi chép; mọi trở ngại có người xử lý và hạn; lần chấm lại cuối tháng không còn ai chấm tinh thần team dưới 4 |
| Gỡ điểm nghẽn phê duyệt để giữ tiến độ | Tuần 1: gửi IT và ATTT/Pháp chế sơ đồ luồng dữ liệu, danh sách văn bản dự kiến nạp và cách phân quyền. Theo dõi đến khi có ý kiến bằng văn bản. | Hoàng Minh Diệp | Có văn bản duyệt hoặc danh sách yêu cầu chỉnh sửa từ IT và ATTT/Pháp chế trước ngày 30 |

- **Một năng lực cần nâng cho một vai trò:** Trưởng nhóm / PM (Trần Thị Hà Anh), trục **Governance**. Hiện ở **L1 (AI Literate)**: hiểu rủi ro dữ liệu và câu trả lời sai ở mức khái niệm, nhưng chưa từng viết quy trình xử lý sự cố. Mục tiêu tiến tới **L2 (AI Practitioner)**: trong 30 ngày viết quy trình tạm dừng hệ thống (ai báo, ai dừng, ai được báo sau, khi nào mở lại) và bảng phân loại văn bản được phép nạp, rồi rà cùng ATTT/Pháp chế. Lý do: Hà Anh là A ở dòng tạm dừng hệ thống trong RACI, còn ATTT/Pháp chế đang là Blocker.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Đầu mối nội dung từ phòng HR** (hợp tác, không tuyển mới), khoảng 2 giờ/tuần trong thời gian chuẩn bị và chạy pilot. Người này xác nhận đáp án đúng, báo văn bản hết hiệu lực và nhận câu hỏi được chuyển cho HR. Team không có ai đủ thẩm quyền quyết định câu trả lời chính sách nào là đúng, nên nếu thiếu vị trí này thì việc đo chất lượng AI ở mục 1 không làm được.
