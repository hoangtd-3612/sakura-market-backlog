# Báo cáo tiến độ

## 1. Kỳ báo cáo

- Iteration: **Sprint 3**, 2027-03-15 đến 2027-03-28, có 9 ngày làm việc (22/3 nghỉ lễ).
- Giả lập tại: hết ngày 2027-03-24, tức ngày làm việc thứ 7.
- Mục tiêu của sprint: chốt được một giao dịch 相対取引 và ghi được giao hàng cho giao dịch đó.

Người làm và tiến độ là giả lập. Sprint 1 và Sprint 2 đã xong toàn bộ (87 SWP).

## 2. Trạng thái

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Done | 5 | 31 | Phần chốt giao dịch đã chạy: #24, #28, #36, #37, #75 |
| In Review | 2 | 6 | Còn chờ review: #39, #42 |
| In Progress | 3 | 16 | Đang làm: #38, #40, #43 |
| Blocked | 2 | 2 | Chờ khách trả lời: #57, #64 |
| Todo | 1 | 4 | Chờ hàm ghi giao hàng xong: #44 |
| **Tổng** | 13 | 59 | Xong 53% điểm khi đã qua 78% thời gian |

## 3. Burndown

![Burndown Sprint 3](assets/burndown-sprint-3.svg)

| Hết ngày | Còn lại thực tế | Còn lại lý tưởng | Issue xong trong ngày |
|---|---|---|---|
| Đầu sprint | 59 | 59,0 |  |
| 15/3 | 59 | 52,4 | — |
| 16/3 | 53 | 45,9 | #75 |
| 17/3 | 47 | 39,3 | #28 |
| 18/3 | 47 | 32,8 | — |
| 19/3 | 37 | 26,2 | #36 |
| 23/3 | 33 | 19,7 | #24 |
| 24/3 | 28 | 13,1 | #37 |

Còn 28 SWP, đường lý tưởng là 13,1. Sprint đang chậm khoảng 15 SWP, vì hai lý do:

- Hàm chốt giao dịch #36 xong ngày 19/3. Ba issue sau nó chỉ bắt đầu được từ 23/3.
- Hàm ghi giao hàng #43 chưa xong, nên màn hình #44 chưa bắt đầu.

Hai issue đang review (6 SWP) dự kiến xong ngày 25/3. Khi đó còn 22 SWP cho ngày cuối, nên sprint này không hoàn thành đủ. Phần dự kiến chuyển sang Sprint 4 là #44 (4 SWP) và các câu hỏi khách chưa trả lời.

## 4. Rủi ro trễ

| Rủi ro | Issue | Ảnh hưởng mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Hàm ghi giao hàng chưa xong, kéo theo màn hình | #43, #44 | Mục tiêu Sprint 3. Màn hình sang Sprint 4, FE-A khi đó có 22 SWP, quá mức 18 | Chốt trước dữ liệu vào ra của hàm để FE-A làm màn hình với dữ liệu giả. Chuyển #41 (4 SWP) từ FE-A sang Sprint 5 | BE-B chốt ngày 25/3. PL đổi kế hoạch ngày 26/3 |
| Khách chưa trả lời cách tính tiền thưởng | #64, chặn #59 | Sprint 5, bắt đầu 2027-04-12 | Gửi khách ví dụ bằng số của hai cách hiểu, xin chọn một. Quá hạn thì làm theo giả định A-07, A-08 và ghi rõ phần phải sửa nếu khác | PL gửi ngày 25/3, hạn trả lời 2/4, quyết định ngày 5/4 |
| Bên kế toán chưa gửi file mẫu | #57, chặn #55 và #58 | Sprint 5 | Xin một file đã ẩn thông tin. Tách phần định dạng cột ra cấu hình để đổi sau không phải sửa mã | PL xin ngày 25/3. BE-B chuẩn bị cấu hình ngày 9/4 |
| Kiểm thử đồng thời có thể lộ lỗi khóa | #38 | #36 phải mở lại, ảnh hưởng #48 ở Sprint 4 | Chạy trước ca 20 người cùng chốt một lô, không đợi viết xong mọi ca | QA-A, ngày 25/3 |
| Sprint 6 nặng nhất | 14 issue | Hết phát triển 2027-05-16. 94 SWP trong 10 ngày làm việc, vì có tuần nghỉ lễ | Xem lại sau Sprint 4. Nếu cần thì đưa #72 và #73 ra sau lần giao đầu | PL, ngày 9/4 |
