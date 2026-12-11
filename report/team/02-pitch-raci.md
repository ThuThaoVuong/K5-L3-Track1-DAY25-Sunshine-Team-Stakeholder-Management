# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Product Owner / Founder** (người có quyền quyết định mở pilot và dùng chính thức; *tên: chưa xác định, nhóm cần chốt trước pilot*). Team Lead team pilot (*tên: chưa xác định, cần chốt cùng 2 team pilot*) là người được tham vấn và xác nhận biên bản.
- Mối lo chính: AI tóm tắt sai action item hoặc bỏ sót quyết định quan trọng → Founder mất uy tín khi demo/báo cáo, Team Lead mất thời gian sửa và giảm niềm tin vào sản phẩm.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Cho phép mở pilot có kiểm soát trong 3 tuần với 2 team (hoặc 2 lớp), với điều kiện mọi bản tóm tắt AI phải được Team Lead xác nhận trước khi dùng chính thức.
- **Lý do:** (1) Prototype đã chạy trên ghi chú thật và giúp tiết kiệm thời gian; (2) lỗi còn lại (bỏ sót action item) chỉ phát hiện đầy đủ khi có người dùng thật; (3) pilot có người xác nhận giúp giữ rủi ro thấp trong khi thu số liệu để quyết định đầu tư tiếp.
- **Bằng chứng:** Prototype đã chạy được trên ghi chú thật nhưng **nhóm chưa có bảng đo chính thức**, nên chưa nêu tỷ lệ chính xác. Kế hoạch đo (đo trên pilot, ghi vào bảng trong repo): (1) tỷ lệ action item đúng trên ít nhất 15–20 buổi ghi chú, chấm theo 5–7 tiêu chí đúng/sai do QA và Team Lead chốt; (2) thời gian viết biên bản có và không có AI trên cùng loại buổi; (3) số lần Team Lead phải sửa lớn. Ngưỡng đạt do Product Owner và Team Lead chốt trước pilot.
- **Việc cần quyết định:** Product Owner / Founder quyết định có mở pilot 3 tuần với 2 team không, và xác nhận Team Lead là người xác nhận cuối khi AI sai. Cần quyết định trước khi bắt đầu pilot (trong tuần này); Mentor được thông báo.

**Phản biện có khả năng gặp:** “Nếu AI sai thì ai chịu trách nhiệm với sếp / giảng viên?”

**Câu trả lời:** Trong pilot, Team Lead là người xác nhận cuối trước khi gửi đi; AI chỉ soạn nháp và không bao giờ tự gửi. Mỗi lỗi được ghi vào log (ai phát hiện, lỗi gì, ai xử lý) và nếu gặp lỗi nghiêm trọng (gán sai người, bỏ sót quyết định lớn), Thảo tạm dừng hệ thống ngay trong ngày để Dương sửa.

## RACI · 6 dòng

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chuẩn bị dữ liệu ghi chú pilot (đã ẩn danh) | Dương, Thảo | Thảo | Admin/IT, Team Lead pilot | Product Owner |
| Chạy AI gom + tóm tắt và tạo bản nháp | Dương | Dương | Thảo | Team Lead pilot |
| Review và xác nhận bản tóm tắt trước khi dùng chính thức* | Team Lead pilot | Team Lead pilot | Thảo, Dương | Người tham gia cuộc họp |
| Đo độ chính xác và thu feedback hằng tuần | Dương, Thảo | Thảo | QA / tester | Product Owner, Mentor |
| Tạm dừng hệ thống khi phát hiện lỗi nghiêm trọng | Dương | Thảo | Product Owner | Team Lead pilot, người dùng pilot |
| Xin quyết định dùng chính thức sau pilot* | Thảo, Dương | Product Owner / Founder | Team Lead pilot, Mentor | Admin/IT, người dùng pilot |

\* Dòng này là A của stakeholder ở quyết định thuộc quyền của họ; Team Lead pilot và Product Owner phải xác nhận trước khi pilot bắt đầu. AI không là A ở dòng nào. A là một người cụ thể (Thảo, Dương, Team Lead, Product Owner); tên Team Lead và Product Owner chưa xác định, nhóm điền khi họ xác nhận.

Pitch cá nhân 3 câu cho stakeholder khác: [phiếu nháp](../working/02-pitch-ca-nhan.md).
