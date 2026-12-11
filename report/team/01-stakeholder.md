# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 trang. Mỗi người liệt kê ≥ 6 stakeholder, sau đó nhóm thống nhất. Trục **ảnh hưởng** = có quyền duyệt/dừng, nắm nguồn lực hoặc có thể làm dự án chậm. Trục **quan tâm** = công việc/trách nhiệm của họ bị tác động hoặc họ chủ động hỏi về dự án.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Mentor / Giảng viên (duyệt kết quả, ít dùng sản phẩm hằng ngày); Admin / IT – bảo mật (có quyền chặn nếu ghi chú nhạy cảm; *giả định: chưa được hỏi nên chưa quan tâm, cần xác minh*) | **Quản lý chặt:** Product Owner / Founder (quyết định dùng chính thức); Team Lead team pilot (người dùng trực tiếp, xác nhận biên bản) |
| **Ảnh hưởng thấp** | **Theo dõi:** Bạn cùng lớp không dùng sản phẩm | **Thông tin đầy đủ:** Sinh viên / nhân viên dùng thử; Người tham gia cuộc họp (nguồn ghi chú, tên họ xuất hiện trong action item); QA / tester nội bộ |

Bao phủ: người quyết định (PO, Mentor), người dùng (Team Lead, sinh viên/nhân viên), nguồn dữ liệu và người bị ảnh hưởng (người tham gia cuộc họp), kỹ thuật/bảo mật (Admin/IT, QA).

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Product Owner / Founder** ⭐ Champion #1 | Quản lý chặt · Ủng hộ | Được: sản phẩm đi tiếp, có dữ liệu dùng thật. Mất: thời gian review | AI tóm tắt sai action item → mất uy tín khi demo | Demo 3 buổi ghi chú thật + bảng tỷ lệ action item đúng; xin quyết định mở pilot | Trong tuần này |
| **Team Lead team pilot** ⭐ Champion #2 | Quản lý chặt · Ủng hộ | Được: giảm thời gian viết biên bản. Mất: phải kiểm tra lại output | Tốn thời gian sửa nếu AI sai; ai chịu trách nhiệm khi gửi biên bản sai | Cùng viết checklist “khi nào tin AI, khi nào phải sửa”; chốt họ là người xác nhận cuối | Trước ngày bắt đầu pilot |
| **Mentor / Giảng viên** ⚠ Thận trọng #1 | Giữ hài lòng · Thận trọng | Được: bài lab có kết quả đo rõ. Mất: ít thời gian theo dõi | Nhóm làm cho có, không đo được giá trị thật | Gửi báo cáo 1 trang kèm số liệu ở mốc giữa và cuối pilot | Tuần 2 và cuối tuần 3 |
| **Admin / IT – bảo mật** ⚠ Thận trọng #2 | Giữ hài lòng · Thận trọng (giả định) | Được: ít. Mất: rủi ro lộ ghi chú nhạy cảm | Quyền riêng tư, nơi lưu trữ ghi chú | Hỏi chính sách lưu trữ; chỉ dùng ghi chú đã ẩn danh trong pilot | Trước khi nhận dữ liệu pilot |
| Sinh viên / nhân viên dùng thử | Thông tin đầy đủ · Ủng hộ | Được: tiết kiệm thời gian ghi chú. Mất: phải học cách dùng | Output dài hoặc thiếu ngữ cảnh | Thu feedback 1 câu sau mỗi lần dùng | Hằng tuần |
| Người tham gia cuộc họp | Thông tin đầy đủ · Trung lập | Được: rõ ai làm gì. Mất: bị gán việc sai | Bị gán nhầm action item | Cho xem và sửa bản tóm tắt trước khi gửi chính thức | Mỗi buổi pilot |
| QA / tester nội bộ | Thông tin đầy đủ · Trung lập | Được: có dữ liệu lỗi. Mất: công test thêm | Không có test case chuẩn cho “tóm tắt đúng” | Cùng định nghĩa 5–7 test case quan trọng | Tuần này |
| Bạn cùng lớp không dùng | Theo dõi · Trung lập | Không đáng kể | — | Thông báo chung kết quả pilot | Sau pilot |

**Top 2 Champion:** PO/Founder, Team Lead pilot (ủng hộ và có ảnh hưởng). **Top 2 thận trọng:** Mentor, Admin/IT (có ảnh hưởng, chưa chắc chắn); *chưa xác định Blocker* vì chưa ai phản đối công khai.
