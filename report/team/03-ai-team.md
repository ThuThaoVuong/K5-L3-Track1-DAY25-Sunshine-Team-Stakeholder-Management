# Bài 3 · Thiết kế AI team

> Nộp 1 trang gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Thử nghiệm (prototype + pilot nội bộ), chuẩn bị pilot 3 tuần với 2 team.
- **Kiến trúc:** **Tập trung** (một team AI nhỏ sở hữu cả luồng).
  - *Nhu cầu phối hợp:* chỉ 2 người, phải thống nhất “thế nào là tóm tắt đúng” và ai chịu trách nhiệm khi AI sai action item trước khi mở rộng.
  - *Lợi ích:* quyết định nhanh, một bộ tiêu chí chất lượng duy nhất, log lỗi nằm một chỗ.
  - *Hạn chế cần quản lý:* quá tải vì một người kiêm nhiều việc (AI + tích hợp) và thiếu góc nhìn nghiệp vụ; nhóm xử lý bằng thứ tự bổ sung bên dưới. Khi có nhiều team dùng, xem xét chuyển sang kết hợp (nền tảng chung + người phụ trách ở từng team).
- **Loại team theo Team Topologies:** **Stream-aligned** — vì team sở hữu trọn một dòng giá trị (ghi chú thô → bản tóm tắt dùng được) và nhận phản hồi trực tiếp từ user pilot, không phải là nền tảng chung hay team hỗ trợ.
- **Mục tiêu team sở hữu:** *Đầu ra:* bản tóm tắt action item/quyết định/người phụ trách mà Team Lead xác nhận được với ít chỉnh sửa. *Phạm vi:* từ nhận ghi chú, chạy AI, review, thu feedback đến log lỗi và tạm dừng khi có sự cố.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    Notes["Ghi chú meeting / lớp học"] --> Agent["Agent gom & tóm tắt (AI Engineer: Dương)"]
    Agent --> Draft["Bản nháp tóm tắt"]
    Draft --> Review["Team Lead pilot xác nhận cuối"]
    Review --> Use["Dùng chính thức"]
    Use --> Feedback["Feedback & log lỗi (PM: Thảo)"]
    Feedback --> Agent
    PM["PM / Business: Thảo · CÓ"] --> Feedback
    Integ["Kỹ sư Integration · THIẾU chuyên trách (Dương kiêm một phần)"] -.-> Agent
    Domain["Domain Expert · THIẾU"] -.-> Review
    Infra["Hạ tầng & Monitoring · CẦN SAU 6 THÁNG"] -.-> Agent
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm chính |
| --- | --- | --- | --- |
| PM / Business (Thảo) | Có | Cần có | Định hướng sản phẩm, làm việc với stakeholder, đo giá trị dùng thật, điều phối pilot |
| AI Engineer (Dương) | Có | Cần có | Xây pipeline tóm tắt, đo độ chính xác, xử lý lỗi model |
| Kỹ sư Integration | **Thiếu** chuyên trách (Dương đang kiêm một phần) | Cần có | Nối AI vào công cụ người dùng đang dùng (Notion, Google Doc, Slack…), theo dõi lỗi thực tế |
| Domain Expert (meeting / action item) | **Thiếu** | Cần có | Định nghĩa “tóm tắt đúng”, xử lý case ngoại lệ, review chất lượng nghiệp vụ |
| Hạ tầng & Monitoring | Chưa cần ở pilot nhỏ | **Còn thiếu**, cần có | Theo dõi chi phí, độ trễ, lỗi hệ thống khi số user tăng |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách có | Vì sao cần ở thứ tự này |
| --- | --- | --- | --- |
| 1 | Kỹ sư Integration | **Tự tuyển** (thêm 1 thành viên hoặc bạn cùng lớp có kỹ năng tích hợp) | Nút thắt hiện tại là vòng “sửa xong → user dùng được” còn nhiều bước thủ công và Dương đang kiêm hai việc; cần ngay để pilot chạy và thu lỗi thật |
| 2 | Domain Expert (meeting / action item) | **Hợp tác** bán thời gian (Team Lead pilot hoặc mentor) | Cần sau khi có người tích hợp và bắt đầu có dữ liệu pilot, để chuẩn hóa tiêu chí “đúng” và xử lý case khó; không cần toàn thời gian |
| 3 | Hạ tầng & Monitoring | **Thuê ngoài** (dịch vụ cloud có sẵn hoặc hỗ trợ kỹ thuật theo giờ) | Chỉ cần khi số user tăng, chi phí và độ ổn định trở thành rủi ro; ở pilot 2 team chưa tuyển chuyên trách |
