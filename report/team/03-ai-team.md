# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Thử nghiệm (prototype + pilot nội bộ)
- **Kiến trúc:** Tập trung — **lý do:** Nhóm ít người, cần thống nhất cách đánh giá chất lượng tóm tắt và kiểm soát rủi ro AI sai action item trước khi mở rộng
- **Loại team theo Team Topologies:** Stream-aligned — **mục tiêu team sở hữu:** Toàn bộ luồng từ ghi chú thô → bản tóm tắt có thể dùng được (bao gồm review và thu feedback)

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["PM / Business · có"] --> Review["Quy trình review tóm tắt"]
    AI["AI Engineer · có"] --> Summarize["Agent gom & tóm tắt"]
    Summarize --> Review
    User["User pilot · có"] --> Feedback["Feedback & sửa"]
    Feedback --> AI
    Integration["Kỹ sư Integration · thiếu"] --> Review
    Domain["Domain Expert · thiếu"] --> Summarize
    Infra["Hạ tầng & Monitoring · cần sau 6 tháng"] --> Summarize
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / Business | Có | Cần có | Định hướng sản phẩm, stakeholder, đo giá trị dùng thật, điều phối pilot |
| AI Engineer | Có | Cần có | Xây dựng & cải thiện pipeline tóm tắt, đo độ chính xác, xử lý lỗi model |
| Kỹ sư Integration | Thiếu | Cần có | Nối AI vào công cụ người dùng đang dùng (Notion, Google Doc, Slack…), theo dõi lỗi thực tế |
| Domain Expert (meeting / action item) | Thiếu | Cần có | Định nghĩa “tóm tắt đúng”, xử lý case ngoại lệ, review chất lượng nghiệp vụ |
| Hạ tầng & Monitoring | Thiếu | Cần có | Theo dõi chi phí, latency, lỗi hệ thống khi số user tăng |


## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| --- | --- | --- | --- |
| 1 | Kỹ sư Integration | Tự tuyển hoặc phân công thêm trong nhóm | Cần nối AI vào công cụ thật và thu lỗi từ user pilot ngay trong giai đoạn thử nghiệm |
| 2 | Domain Expert (meeting / action item) | Hợp tác bán thời gian / mentor | Giúp chuẩn hóa tiêu chí “tóm tắt đúng” và xử lý các trường hợp nghiệp vụ phức tạp |
| 3 | Hạ tầng & Monitoring | Thuê ngoài hoặc nhờ hỗ trợ kỹ thuật | Khi mở rộng user sẽ cần theo dõi ổn định, chi phí và hiệu năng hệ thống |