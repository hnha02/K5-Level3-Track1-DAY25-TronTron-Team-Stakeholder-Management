# Bài 3 · Thiết kế AI team

> **Dự án:** PolicyMate AI — RAG chatbot tra cứu chính sách HR/Hành chính kèm trích dẫn nguồn.

- **Giai đoạn dự án:** Thử nghiệm. PoC nội bộ đã xong; đang xin duyệt pilot 6 tuần cho 1–2 phòng ban với 30–50 văn bản HR đã duyệt. Mục tiêu 6 tháng: nếu pilot đạt ngưỡng, mở rộng cho toàn công ty.
- **Kiến trúc:** **Tập trung**, tức một team AI chung gồm 4 thành viên phục vụ pilot. **Lý do:**
  - *Nhu cầu phối hợp:* trong pilot, việc nạp tài liệu, đo độ đúng, xử lý câu chuyển cho HR và tạm dừng khi có sự cố phải theo cùng một bộ tiêu chí và một đầu mối (A ở dòng tạm dừng trong RACI). Chia người ra các phòng ban lúc này sẽ làm tiêu chí lệch nhau.
  - *Lợi ích:* team nhỏ, ra quyết định nhanh, dùng chung một bộ 50 câu kiểm thử và một quy trình làm việc với IT và ATTT/Pháp chế. Đây cũng là điều Blocker (ATTT/Pháp chế) cần để duyệt kết nối dữ liệu.
  - *Hạn chế cần quản lý:* team ở xa nghiệp vụ thật của từng phòng ban và dễ thành điểm nghẽn khi mở rộng. Cách xử lý: hợp tác với một đầu mối nội dung HR ngay từ bây giờ (vị trí 1); khi mở rộng toàn công ty sau 6 tháng thì cân nhắc chuyển sang **kết hợp**, tức nền tảng RAG giữ tập trung và mỗi khối nghiệp vụ có một đầu mối nội dung.
- **Loại team theo Team Topologies:** **Stream-aligned.** Team sở hữu trọn một dòng giá trị cho người dùng cuối (nhân viên hỏi → nhận câu trả lời đúng, có nguồn) chứ không cung cấp nền tảng cho team khác, nên đây không phải platform hay enabling. Phần hạ tầng (SSO, mạng) do IT công ty giữ, nên team không cần tự làm platform.
  - **Mục tiêu team sở hữu:** *Đầu ra:* mỗi câu trả lời đều đúng văn bản còn hiệu lực, kèm link nguồn và ngày hiệu lực; câu thiếu căn cứ thì chuyển cho HR. Ngưỡng đạt sẽ chốt sau lần đo đầu tiên trên bộ 50 câu (CP4). *Phạm vi trách nhiệm:* từ lúc nạp tài liệu đã duyệt, qua truy xuất và trả lời, đến đo chất lượng, theo dõi phản hồi và tạm dừng hệ thống khi có sự cố. Duyệt nội dung chính sách thuộc HR, duyệt bảo mật thuộc ATTT/Pháp chế.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Team["Team PolicyMate AI · stream-aligned"]
        PM["PM / Trưởng nhóm · có<br/>Hà Anh"]
        BA["Stakeholder & phê duyệt · có<br/>Diệp"]
        AIE["Kỹ sư AI / RAG · có<br/>Nhài"]
        DATA["Dữ liệu & kiểm thử · có<br/>Ngọc"]
        OPS["Tích hợp & vận hành · THIẾU"]
        AIE2["Kỹ sư AI thứ 2 · cần trong 6 tháng"]
    end
    HRC["Đầu mối nội dung HR · THIẾU<br/>(hợp tác)"]
    SEC["ATTT/Pháp chế · ngoài team (C)"]
    IT["IT / Hạ tầng · ngoài team (C)"]
    USER["Nhân viên pilot"]

    PM --> AIE
    PM --> BA
    PM --> DATA
    BA -->|"xin duyệt"| SEC
    BA -->|"xin duyệt"| IT
    DATA <-->|"bộ 50 câu, văn bản hiệu lực"| HRC
    DATA --> AIE
    OPS -->|"SSO, RBAC, log"| IT
    OPS --> AIE
    AIE --> USER
    USER -->|"câu không chắc"| HRC
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / Trưởng nhóm (Trần Thị Hà Anh) | Có | Cần có | Chia việc, giữ tiến độ, là A ở dòng tạm dừng hệ thống, trình COO quyết định dùng chính thức |
| Phụ trách stakeholder & phê duyệt (Hoàng Minh Diệp) | Có | Cần có | Làm hồ sơ xin duyệt pilot, theo dõi ý kiến IT và ATTT/Pháp chế |
| Kỹ sư AI / RAG (Phùng Thị Nhài) | Có | Cần có | Prompt, truy xuất, trích dẫn nguồn; chạy đo chất lượng; thực hiện tạm dừng khi có sự cố |
| Dữ liệu & kiểm thử (Phạm Thị Hồng Ngọc) | Có | Cần có | Chuẩn bị danh mục văn bản, làm bộ câu kiểm thử cùng HR |
| Đầu mối nội dung HR | **Thiếu** | Cần có, mỗi khối nghiệp vụ một người khi mở rộng | Xác nhận đáp án đúng, báo văn bản hết hiệu lực, nhận câu được chuyển cho HR |
| Kỹ sư tích hợp & vận hành | **Thiếu** | Cần có | Tích hợp SSO, phân quyền RBAC, ghi log truy cập, giám sát và trực sự cố |
| Kỹ sư AI thứ 2 (RAG & đánh giá) | Chưa cần | **Còn thiếu** | Đánh giá chất lượng định kỳ khi số văn bản và phòng ban tăng; tránh phụ thuộc vào một người |
| Đầu mối ATTT/Pháp chế | Ngoài team (C) | Ngoài team (C) | Duyệt luồng dữ liệu và loại văn bản được nạp; không tuyển vào team |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Đầu mối nội dung HR · hiện tại, trước khi mở pilot | **Hợp tác** với phòng HR, khoảng 2 giờ/tuần (Trưởng phòng HR chỉ định) | Team không ai có thẩm quyền xác nhận câu trả lời chính sách nào đúng. Thiếu người này thì không chốt được bộ 50 câu, không đo được chất lượng và không xử lý được câu chuyển cho HR, tức là không mở được pilot. Đây cũng là mối lo chính của COO và chuyên viên HR, nên cần trước hai vị trí còn lại. |
| 2 | Kỹ sư tích hợp & vận hành · trong 6 tuần pilot | **Thuê ngoài** theo hợp đồng ngắn hạn, có bàn giao tài liệu vận hành cho team | Kết nối kho tài liệu chỉ làm được khi có SSO, RBAC và log, là điều kiện của IT và ATTT/Pháp chế. Team đã cam kết tự trực trong pilot nhưng chưa ai có kinh nghiệm này. Xếp thứ 2 vì chỉ cần khi đã có tài liệu và bộ test (vị trí 1) và pilot được duyệt; thuê ngoài vì nhu cầu chưa chắc kéo dài nếu pilot không đạt. |
| 3 | Kỹ sư AI thứ 2 (RAG & đánh giá) · trong 6 tháng, khi mở rộng | **Tự tuyển** | Khi mở rộng toàn công ty, số văn bản và câu hỏi tăng nhiều lần; một kỹ sư AI vừa sửa hệ thống vừa đo chất lượng sẽ thành điểm nghẽn và rủi ro nếu vắng người. Xếp thứ 3 vì chỉ cần khi COO đã duyệt dùng chính thức; tự tuyển vì đây là năng lực lõi team phải giữ lâu dài. |
