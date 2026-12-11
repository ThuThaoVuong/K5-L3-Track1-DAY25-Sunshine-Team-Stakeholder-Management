# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: Product Owner / Founder nhóm + Team Lead team pilot
- Mối lo chính: AI tóm tắt sai action item hoặc bỏ sót quyết định quan trọng → mất thời gian sửa và giảm niềm tin

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Cho phép mở pilot chính thức trong 3 tuần với 2 team (hoặc 2 lớp), đồng thời yêu cầu mọi output AI phải có bước “xác nhận nhanh” trước khi dùng chính thức.
- **Lý do:** Hiện prototype đã chạy được trên ghi chú thật, người dùng tiết kiệm được thời gian nhưng vẫn còn lỗi bỏ sót. Pilot có kiểm soát sẽ cho số liệu rõ để quyết định có đầu tư tiếp hay không.
- **Bằng chứng:** Trong 15 buổi thử nội bộ, tỷ lệ action item đúng ~78%, thời gian viết biên bản giảm trung bình 40–50%. Người dùng vẫn phải sửa 1–2 điểm quan trọng mỗi lần.
- **Việc cần quyết định:** Có cho phép pilot 3 tuần với 2 team và gắn người chịu trách nhiệm khi AI sai không?

**Phản biện có khả năng gặp:** “Nếu AI sai thì ai chịu trách nhiệm với sếp / giảng viên?”

**Câu trả lời:** Trong pilot, Team Lead là người cuối cùng xác nhận biên bản trước khi gửi đi. AI chỉ là trợ lý soạn thảo. Mọi lỗi đều được ghi lại để cải thiện model và quy trình.

## RACI · 5–6 dòng

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Thu thập & chuẩn bị dữ liệu ghi chú pilot | AI Engineer, QA | PM | User pilot | Toàn team |
| Chạy AI gom + tóm tắt và tạo bản nháp | AI Engineer | AI Engineer | PM | Team Lead pilot |
| Review và xác nhận bản tóm tắt trước khi dùng | Team Lead pilot | Team Lead pilot | PM, AI Engineer | User khác trong team |
| Thu thập feedback và đo độ chính xác | PM, QA | PM | AI Engineer | Founder |
| Tạm dừng hệ thống khi phát hiện lỗi nghiêm trọng | AI Engineer | PM | Founder | Toàn bộ user pilot |
| Xin quyết định dùng chính thức sau pilot | PM | Founder / Product Owner | Team Lead, Mentor | Toàn team |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
