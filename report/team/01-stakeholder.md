# Bài 1 · Sơ đồ stakeholder và chiến lược

> **Dự án:** PolicyMate AI — Trợ lý AI (RAG Chatbot) tra cứu quy trình & chính sách nội bộ (giai đoạn chuẩn bị xin duyệt pilot 6 tuần cho 1–2 phòng ban).
> *Ghi chú:* Các số liệu kỳ vọng trong giai đoạn pilot (như mức giảm câu hỏi lặp) là giả định sẽ được đo thực tế khi triển khai.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:**<br>• Giám đốc Vận hành — COO *(Ủng hộ · Champion 1)*<br>• Trưởng bộ phận ATTT & Pháp chế *(Phản đối · Blocker)*<br>• Trưởng bộ phận IT / Hạ tầng *(Thận trọng)* | **Quản lý chặt:**<br>• Trưởng phòng HR – Hành chính *(Ủng hộ · Champion 2)*<br>• Chuyên viên HR – Hành chính *(Thận trọng 1)* |
| **Ảnh hưởng thấp** | **Theo dõi:**<br>• Quản lý & nhân viên phòng ban chưa pilot *(Trung lập)* | **Thông tin đầy đủ:**<br>• Nhân viên các phòng ban tham gia pilot *(Ủng hộ)* |

**Cơ sở xếp trục:** *Ảnh hưởng cao* gồm các vai trò có quyền phê duyệt/dừng pilot (COO, ATTT/Pháp chế), nắm kho dữ liệu chính sách và phân công nhân sự kiểm thử (Trưởng phòng HR), trực tiếp vận hành/cập nhật nội dung quyết định chất lượng pilot (Chuyên viên HR), hoặc giữ cửa hạ tầng tích hợp (IT). *Quan tâm cao* gồm các vai trò có khối lượng việc hằng ngày thay đổi trực tiếp khi dùng chatbot (Phòng HR và nhân viên tham gia pilot).

## Đánh giá và chiến lược

**Nhóm ưu tiên:**
- **Top 2 Champion:** Giám đốc Vận hành — COO *(Champion 1)*, Trưởng phòng HR – Hành chính *(Champion 2)*.
- **Top 2 Thận trọng / Blocker:** Trưởng bộ phận ATTT & Pháp chế *(Blocker)*, Chuyên viên HR – Hành chính *(Thận trọng 1)*.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Giám đốc Vận hành (COO)** *(Người quyết định)* | Giữ hài lòng · Ủng hộ (**Champion 1**) | **Được:** Tăng hiệu suất vận hành, giảm thời gian chờ giải đáp nội bộ.<br>**Mất:** Rủi ro uy tín nội bộ nếu AI trả lời sai chính sách. | Thiếu tiêu chí đo lường rõ và không kiểm soát được rủi ro khi mở rộng. | Trình đề xuất phạm vi pilot 6 tuần, bộ chỉ số thành công (độ chính xác có trích dẫn, thời gian giảm cho HR) và điều kiện tạm dừng hệ thống. | Tuần 1 (trước buổi xin duyệt pilot) |
| **Trưởng phòng HR – Hành chính** *(Quyết định nghiệp vụ & nguồn dữ liệu)* | Quản lý chặt · Ủng hộ (**Champion 2**) | **Được:** Giảm câu hỏi lặp về nghỉ phép/chế độ *(giả định cần đo trong pilot)*.<br>**Mất:** Phải bố trí nhân sự rà soát tài liệu và kiểm thử. | Phát sinh thêm việc kiểm thử cho team HR trong khi chưa chắc AI trả lời chuẩn. | Chốt danh mục 30–50 văn bản chính sách ưu tiên, chỉ định 1 chuyên viên HR đầu mối và giới hạn tải kiểm thử tối đa 2 giờ/tuần. | Tuần 1 (trước khi nạp dữ liệu) |
| **Trưởng bộ phận ATTT & Pháp chế** *(Giữ cửa bảo mật & tuân thủ)* | Giữ hài lòng · Phản đối (**Blocker**) | **Được:** Chuẩn hóa phân quyền và ghi log truy cập tài liệu nội bộ.<br>**Mất:** Chịu trách nhiệm nếu lộ tài liệu mật hoặc tư vấn sai Luật Lao động. | Rò rỉ dữ liệu nhạy cảm ra mô hình ngoài hoặc nhân viên truy cập vượt quyền. | Gửi sơ đồ luồng dữ liệu, cam kết chỉ nạp văn bản công khai nội bộ (loại trừ lương/dữ liệu cá nhân), áp dụng phân quyền RBAC và không huấn luyện mô hình ngoài. | Tuần 1 (trước khi kết nối kho tài liệu) |
| **Chuyên viên HR – Hành chính** *(Người dùng & cập nhật dữ liệu)* | Quản lý chặt · Thận trọng (**Thận trọng 1**) | **Được:** Giảm áp lực trả lời lặp các câu hỏi cơ bản.<br>**Mất:** Phải xử lý khiếu nại nếu AI trích văn bản hết hiệu lực; lo giảm vai trò. | AI trả lời sai trường hợp ngoại lệ hoặc dùng bản quy định cũ khiến HR chịu trách nhiệm. | Mời đồng thiết kế bộ 50 câu test thực tế, bắt buộc hiển thị link văn bản gốc + ngày hiệu lực và gắn nút "Chuyển cho HR" khi AI không chắc chắn. | Tuần 1–2 (trước khi mở pilot) |
| **Trưởng bộ phận IT / Hạ tầng** *(Giữ cửa kỹ thuật)* | Giữ hài lòng · Thận trọng | **Được:** Giảm yêu cầu hỗ trợ tìm tài liệu trên Intranet.<br>**Mất:** Thêm đầu mối tích hợp SSO và giám sát vận hành. | Hệ thống pilot ảnh hưởng hạ tầng chung hoặc thiếu tài liệu bàn giao vận hành. | Gửi kiến trúc tách biệt môi trường pilot, yêu cầu kỹ thuật tối thiểu và cam kết team dự án tự trực vận hành suốt 6 tuần pilot. | Cuối Tuần 1 (trước khi dựng môi trường) |
| **Nhân viên phòng ban tham gia pilot** *(Người dùng trực tiếp)* | Thông tin đầy đủ · Ủng hộ | **Được:** Tra cứu quy trình, biểu mẫu nhanh 24/7.<br>**Mất:** Tốn công làm lại thủ tục nếu tin vào câu trả lời sai. | Câu trả lời chung chung, thiếu biểu mẫu mới nhất hoặc phải tự kiểm tra lại. | Phát hướng dẫn dùng nhanh 1 trang, gắn nút đánh giá Đúng/Sai dưới mỗi câu trả lời và khảo sát góp ý định kỳ. | Đầu Tuần 2 và định kỳ mỗi 2 tuần |
| **Quản lý & nhân viên phòng ban chưa pilot** *(Bị ảnh hưởng gián tiếp)* | Theo dõi · Trung lập | **Được:** Có công cụ tra cứu nhanh khi triển khai toàn công ty.<br>**Mất:** Phải điều chỉnh thói quen tìm tài liệu khi áp dụng chung. | Chưa rõ thời điểm mở rộng và có hỗ trợ quy trình riêng của phòng hay không. | Gửi bản tin tóm tắt kết quả pilot và lộ trình mở rộng (nếu đạt tiêu chí). | Cuối Tuần 6 (tổng kết pilot) |
