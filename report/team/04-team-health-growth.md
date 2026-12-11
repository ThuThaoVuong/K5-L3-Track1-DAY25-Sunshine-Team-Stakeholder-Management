# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Điểm từng người: [phiếu nháp](../working/04-diem-ca-nhan.md).

## Hiện trạng (2 thành viên: Thảo, Dương)

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| Chất lượng AI | 3.5 (3, 4) | 3 – 4 | Tóm tắt được action item cơ bản nhưng còn bỏ sót hoặc sai ngữ cảnh trên buổi ghi chú phức tạp (chưa có bảng đo chính thức nên chưa nêu tỷ lệ; đo trong 30 ngày tới) |
| Tiến độ | 3.0 (3, 3) | 3 – 3 | Hoàn thành prototype đúng hạn, nhưng đo lường có hệ thống và thu feedback còn chậm |
| Tinh thần team | 3.5 (3, 4) | 3 – 4 | Hai người trao đổi thẳng; còn dè dặt khi nêu lỗi AI sớm vì sợ làm chậm tiến độ |
| Tốc độ ra sản phẩm | 2.5 (2, 3) | 2 – 3 | Từ lúc sửa prompt/model đến lúc user pilot dùng được còn nhiều bước thủ công |

**Chỗ lệch và điều nhóm rút ra:** Chênh lệch giữa hai người nhỏ (tối đa 1 điểm ở Chất lượng AI, Tinh thần và Tốc độ). Khía cạnh thấp nhất chung và đáng bàn nhất là **Tốc độ ra sản phẩm (2.5)**: Thảo chấm 2 vì phải làm thủ công nhiều bước từ sửa đến user dùng được, Dương chấm 3 vì pipeline đã chạy được nhưng khâu triển khai vẫn còn thủ công. Điều rút ra: nghẽn nằm ở khâu triển khai và đo, không chỉ ở chất lượng model, nên ưu tiên rút ngắn vòng phản hồi và đo có hệ thống.

## Kế hoạch 30 ngày (Tuần 1–4 kể từ ngày bắt đầu pilot)

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Rút ngắn vòng sửa → user dùng được (Tốc độ 2.5) | Tuần 1–2: viết checklist triển khai nhanh, tự động hóa bước đẩy bản sửa cho user pilot | Dương | Thời gian từ khi sửa xong đến khi user thử được ≤ 1 ngày làm việc, đo trên ít nhất 3 lần sửa |
| Đo chất lượng tóm tắt có hệ thống (Chất lượng 3.5, Tiến độ 3.0) | Tuần 1: chốt 5–7 tiêu chí đúng/sai cùng QA; tuần 2–4: đo trên ít nhất 15–20 buổi ghi chú | Dương (đo), Thảo (duyệt tiêu chí) | Bảng số liệu hằng tuần về tỷ lệ action item đúng, có file gốc trong repo |
| Nêu lỗi AI sớm và có người xử lý (Tinh thần 3.5) | Họp 15 phút mỗi tuần xem log lỗi, mỗi lỗi có người và mốc xử lý | Thảo | Log lỗi đủ cột người phát hiện / người xử lý / hạn; 100% lỗi nghiêm trọng được xử lý trong 2 ngày |

- **Năng lực cần nâng cho một vai trò:** Vai trò PM (Thảo), trục **Business**, từ **L1 (AI Literate)** hướng tới **L2 (AI Practitioner)**. Hoạt động phát triển: thiết kế và theo dõi chỉ số dùng thật (tỷ lệ bản tóm tắt được chấp nhận không cần sửa lớn), phân tích feedback user để ra quyết định. Đây là mục tiêu hướng tới, không cam kết đạt cấp trong 30 ngày.
- **Một vị trí cần tuyển hoặc hỗ trợ:** Kỹ sư Integration / triển khai (tự tuyển hoặc mượn bạn cùng lớp). Vì nhóm chỉ có 2 người đang kiêm nhiều việc, cần thêm người nối AI vào công cụ thật và theo dõi lỗi từ user pilot để tăng Tốc độ ra sản phẩm, điểm thấp nhất của nhóm.
