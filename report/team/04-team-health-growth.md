# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| Chất lượng AI | 3.3 | 3 – 4 | Prototype tóm tắt được action item cơ bản, nhưng vẫn còn bỏ sót hoặc diễn đạt chưa đúng ngữ cảnh trên một số buổi ghi chú phức tạp |
| Tiến độ | 3.0 | 2 – 4 | Hoàn thành được prototype đúng hạn, nhưng phần đo lường có hệ thống và thu feedback còn chậm |
| Tinh thần team | 3.0 | 2 – 4 | Các thành viên làm việc tốt với nhau, nhưng đôi khi ngại nêu lỗi AI sớm vì sợ làm chậm tiến độ |
| Tốc độ ra sản phẩm | 2.8 | 2 – 3 | Từ lúc sửa prompt/model đến lúc user pilot dùng được vẫn còn nhiều bước thủ công |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Tinh thần team và tốc độ ra sản phẩm lệch rõ nhất (chênh 2 điểm). Nhóm nhận ra cần tạo không gian an toàn để nêu lỗi sớm và rút ngắn vòng phản hồi từ user.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Nêu lỗi AI và trở ngại sớm | Mỗi tuần dành 15 phút review lỗi + chốt người xử lý | Trưởng nhóm (PM) | Có log lỗi rõ ràng, mỗi lỗi đều có người và mốc xử lý |
| Đo chất lượng tóm tắt có hệ thống | Định nghĩa 5–7 tiêu chí đúng/sai và đo trên ít nhất 15–20 buổi ghi chú | AI Engineer | Có bảng số liệu hàng tuần về tỷ lệ action item đúng |
| Rút ngắn vòng sửa → user dùng được | Làm checklist triển khai nhanh + phân công rõ người integration | Cả hai thành viên (luân phiên) | Thời gian từ khi sửa xong đến user thử được ≤ 1 ngày làm việc |

- **Một năng lực cần nâng cho một vai trò:** Vai trò PM trên trục **Business**, hiện tại khoảng L1 (AI Literate) → hướng tới L2 (AI Practitioner). Việc học: thiết kế và theo dõi chỉ số dùng thật (tỷ lệ bản tóm tắt được chấp nhận không cần sửa lớn), tập phân tích feedback user để ra quyết định sản phẩm.
- **Một vị trí cần tuyển hoặc hỗ trợ:** Kỹ sư Integration / triển khai. Vì nhóm chỉ có 2 người đang kiêm nhiều việc, cần thêm người hỗ trợ nối AI vào công cụ thật và theo dõi lỗi từ user pilot để tăng tốc độ ra sản phẩm.
