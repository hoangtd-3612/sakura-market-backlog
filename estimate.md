# Ước lượng

## 1. Báo cáo của skill

[`swp-report/report.html`](swp-report/report.html), do skill `estimate-swp` của Takumi tạo. Tổng **373 SWP** cho 63 issue. Skill đưa khoảng dao động 306 đến 447 SWP, vì 58 issue có độ tin cậy vừa hoặc thấp.

Issue cha và epic không được chấm, để không cộng hai lần. Trạng thái issue trong báo cáo là lúc chấm, trước khi giả lập tiến độ.

## 2. Issue đại diện

Skill chọn năm issue để người xem lại. Tôi giữ nguyên cả năm điểm.

| Issue | Skill chấm (Scope × Complexity → SWP) | Bạn chốt | Lý do |
|---|---|---|---|
| #53 Hàm khóa ngày, chụp bảng đối chiếu và mở ngày kế tiếp | 5 × 5 → 15 | 15 | Khóa ngày không đảo ngược được và phải chặn giao dịch chốt cùng lúc. Scope 5 vì gồm chụp số liệu, cấp mã và mở ngày mới |
| #74 Dựng ba môi trường trên AWS và triển khai tự động | 8 × 3 → 16 | 16 | Nhiều thành phần nhưng cách làm quen thuộc. Độ khó đến từ quy trình duyệt và giờ cấm triển khai |
| #37 Màn hình nhập 相対取引 bằng bàn phím | 3 × 2 → 5 | 5 | Chỉ một màn hình. Chống bấm đúp và giữ nội dung khi bị từ chối là hai điểm khó duy nhất |
| #42 Sửa lỗi: thông báo từ chối của 売買参加者 ghi nhầm chữ 許可 | 1 × 0 → 1 | 1 | Sửa một chuỗi thông báo và thêm ba ca kiểm thử |
| #64 Làm rõ: kỳ tính, đối tượng, ngưỡng và phạm vi "trễ thì 0" | 1 × 0 → 1 | 1 | Chỉ soạn câu hỏi. Độ tin cậy thấp vì chưa biết phải hỏi mấy vòng |

## 3. Từ SWP ra giờ

**1 SWP = 3,5 giờ.** Cách ra con số này: sáu issue được tách thành việc nhỏ, ước giờ từng việc, rồi chia cho điểm.

| Issue | SWP | Giờ ước từ việc nhỏ | Giờ/SWP |
|---|---|---|---|
| #74 Dựng ba môi trường trên AWS và triển khai tự động | 16 | 56 | 3,5 |
| #36 Hàm chốt giao dịch: khóa ngày, xét tư cách, khóa lô, trừ số còn lại | 10 | 32 | 3,2 |
| #43 Hàm ghi giao hàng: giao nhiều lần, ngoại lệ và trạng thái | 6 | 20 | 3,3 |
| #37 Màn hình nhập 相対取引 bằng bàn phím | 5 | 16 | 3,2 |
| #55 Xuất CSV đối chiếu cho kế toán | 4 | 12 | 3,0 |
| #61 Công thức 110/100, bậc tỷ lệ và bỏ phần lẻ | 1 | 8 | 8,0 (không dùng: việc quá nhỏ) |

Năm issue đầu cho từ 3,0 đến 3,5 giờ mỗi SWP. Bài này lấy mức cao, vì chưa có số liệu thật của nhóm. Sau hai sprint đầu phải tính lại bằng giờ làm thật.

Số giờ gồm code, test tự động, review và sửa theo review. Không gồm họp, quản lý, kiểm thử tay toàn hệ thống và dự phòng.

Mỗi người nhận tối đa khoảng 18 SWP một sprint: 10 ngày × 8 giờ × 80% ÷ 3,5.

## 4. Tổng theo epic

| Epic | Số issue | Tổng SWP | Tổng giờ | Ghi chú |
|---|---|---|---|---|
| #1 Nền tảng, đăng nhập và nhật ký | 8 | 51 | 178,5 |  |
| #2 Người tham gia và tư cách | 5 | 21 | 73,5 |  |
| #3 Lô hàng và số còn lại | 5 | 26 | 91 |  |
| #4 Làm việc khi mất mạng | 4 | 30 | 105 |  |
| #5 Giao dịch 相対取引 và せり | 7 | 35 | 122,5 | Không đếm issue cha #35 |
| #6 Giao hàng | 3 | 13 | 45,5 |  |
| #7 Sửa giao dịch sau khi chốt | 4 | 30 | 105 | Không đếm issue cha #47 |
| #8 Đối chiếu và chốt ngày | 6 | 33 | 115,5 | Không đếm issue cha #52 |
| #9 Tiền thưởng 完納奨励金 | 7 | 32 | 112 | Không đếm issue cha #59 |
| #10 Phiên bản tỷ lệ thưởng | 2 | 12 | 42 |  |
| #11 Thông báo và báo cáo | 6 | 40 | 140 |  |
| #12 Hạ tầng và kiểm tra trước khi giao | 6 | 50 | 175 |  |
| **Tổng** | 63 | **373** | **1.305,5** | 163,2 人日 |

## 5. So với LAB-1

Đơn vị 人日, 1 人日 = 8 giờ. Chỉ so phần phát triển, hạ tầng và kiểm thử phi chức năng. Quản lý, thiết kế, chuyển dữ liệu, đào tạo và nghiệm thu của LAB-1 không có trong backlog này.

| Phần | LAB-1 | LAB-5 | Chênh | Vì sao |
|---|---|---|---|---|
| Nền tảng, mất mạng, bản in, trang chủ (F-01, F-13, F-14 và phần khung chung) | 95,3 | 38,9 | -56,4 | LAB-1 nhân 2 cho phần mất mạng, tính riêng từng phiếu in (6 phiếu) và gồm cả việc lưu dữ liệu 7 năm, vốn nằm ở dòng cuối của LAB-5. Riêng bản in, 4 SWP cho sáu phiếu ở LAB-5 có thể là thấp |
| Người tham gia (F-02) | 26,1 | 9,2 | -16,9 | LAB-1 tính bốn loại có mục nhập khác nhau, nhân 1,5 cho việc chuyển trạng thái. LAB-4 gộp bốn loại vào một cấu trúc |
| Lô hàng (F-03) | 26,7 | 11,4 | -15,3 | LAB-1 nhân 2 cho phần chống bán trùng và tính ở đây. LAB-5 tính phần đó ở dòng Giao dịch |
| Giao dịch (F-04, F-05) | 27,9 | 15,3 | -12,6 | Chênh ít hơn, vì LAB-5 gồm cả phần chống bán trùng và kiểm thử đồng thời |
| Giao hàng (F-06) | 20,3 | 5,7 | -14,6 | LAB-1 tách năm việc, có đính kèm ảnh. LAB-5 dùng lại phần tải file của epic Nền tảng |
| Sửa sau khi chốt (F-07) | 26,4 | 13,1 | -13,3 | LAB-1 nhân 2 cho phần sinh chênh lệch, vì lúc đó chưa chọn cách làm. LAB-4 đã chốt ở ADR-003 |
| Đối chiếu, chốt ngày (F-08) | 30,9 | 14,4 | -16,5 | LAB-1 nhân 1,5 cho đối chiếu và khóa ngày. LAB-4 đã chốt cách chụp số liệu ở ADR-008 |
| Tiền thưởng (F-09) | 34,9 | 14,0 | -20,9 | LAB-1 nhân 2 cho công thức và phần chênh lệch. LAB-4 đã viết rõ từng bước. Nếu câu trả lời của #64 khác giả định thì tăng lại |
| Tỷ lệ thưởng (F-10) | 13,9 | 5,3 | -8,6 | LAB-1 nhân 1,5 cho việc quay lại bản cũ |
| Thông báo, báo cáo (F-11, F-12) | 34,6 | 14,0 | -20,6 | LAB-1 tính công theo từng báo cáo. LAB-5 gộp 12 báo cáo vào hai issue, vì dùng chung số liệu đã chụp khi chốt ngày |
| Hạ tầng, kiểm thử tải, bảo mật, khôi phục (WBS 3.1 đến 3.3, 5.3 đến 5.5) | 50,1 | 21,9 | -28,2 | LAB-1 tính cả công của nhiều vai trò cùng tham gia một đợt kiểm thử. LAB-5 chấm theo khối lượng, không theo số người |
| **Tổng** | **387,1** | **163,2** | **-223,9** |  |

Lý do chung: số phát triển của LAB-1 đã nhân hệ số kinh nghiệm 1,1 và dự phòng 1,2, rồi cộng 30% kiểm thử. Ba phần đó gộp lại khoảng 1,7 lần. LAB-5 không có dự phòng và kiểm thử tay. Nếu bỏ 1,7 lần đó cho mọi dòng thì LAB-1 còn khoảng 226 人日, LAB-5 vẫn thấp hơn khoảng 28%.

Phần còn lại có thể do hai nguyên nhân: spec LAB-4 đã rõ hơn nên bớt hệ số khó, hoặc 3,5 giờ mỗi SWP là lạc quan. Chưa có số thật để phân biệt. Vì vậy **không dùng số LAB-5 để giảm báo giá**; số này dùng để xếp việc vào sprint.
