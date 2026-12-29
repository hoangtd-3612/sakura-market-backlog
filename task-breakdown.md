# Chia việc

## 1. Nguyên tắc

**Độ lớn.** Một issue do một người làm xong trong một sprint. 61 trên 63 issue từ 12 SWP trở xuống. Hai issue lớn hơn được giữ nguyên có lý do:

- #53 (15 SWP): khóa ngày, chụp bảng đối chiếu và mở ngày mới phải nằm trong một transaction. Tách ra thì không phần nào tự kiểm thử được.
- #74 (16 SWP): ba môi trường dùng chung một bộ mã hạ tầng.

**Cách tách.** Tách khi khác người làm, hoặc khi một phần có rủi ro cần kiểm tra riêng. Hàm trong database và màn hình là hai issue, vì hàm phải xong và có test trước. Màn hình nhỏ đi kèm API của nó trong một issue.

**Khi nào coi là xong.** Mỗi issue có mục "Xong khi" riêng. Ngoài ra, mọi issue đều cần:

- Test tự động chạy qua ở pull request
- Một người khác đã review
- Chạy được trên môi trường kiểm thử
- Spec được sửa cùng lúc nếu cách làm khác spec

**Epic, issue, sub-issue.**

| Cấp | Dùng khi | Có SWP |
|---|---|---|
| Epic | Một nhóm chức năng mà khách gọi tên được | Không, cộng từ issue |
| Issue | Một kết quả kiểm tra được | Có |
| Sub-issue | Một issue có nhiều phần khác người làm hoặc khác rủi ro | Có, còn issue cha thì không |

## 2. Từ spec ra issue

| Spec | Epic | Issue / sub-issue | Phần chưa thành issue và vì sao |
|---|---|---|---|
| Nền tảng (đăng nhập, danh mục, nhật ký) | #1 Nền tảng, đăng nhập và nhật ký | #13, #14, #15, #16, #17, #18, #19, #20 | Không |
| Người tham gia, `eligibility-rules` | #2 Người tham gia và tư cách | #21, #22, #23, #24, #25 | Nhập danh sách người tham gia cũ: thuộc chuyển dữ liệu, LAB-4 chưa thiết kế |
| Lô hàng, ADR-006 | #3 Lô hàng và số còn lại | #26, #27, #28, #29, #30 | Nhãn QR cho lô: đề xuất ở LAB-3, khách chưa đặt |
| Mất mạng, `OFFLINE_SYNC_TECH` | #4 Làm việc khi mất mạng | #31, #32, #33, #34 | Chốt giao dịch khi mất mạng: LAB-4 loại khỏi phạm vi, vì không kiểm tra được số còn lại |
| Giao dịch, `TRADE_CONFIRM_TECH` | #5 Giao dịch 相対取引 và せり | #35 (gồm #36, #37, #38), #39, #40, #41, #42 | Đấu giá trực tuyến, nhận diện 手やり: ngoài phạm vi RFP |
| Giao hàng, `DELIVERY_RECORD_TECH` | #6 Giao hàng | #43, #44, #45 | Không |
| Sửa sau khi chốt, `CORRECTION_DECIDE_TECH` | #7 Sửa giao dịch sau khi chốt | #47 (gồm #48, #49), #46, #50 | Không |
| Chốt ngày, `DAY_CLOSE_TECH`, `accounting-csv` | #8 Đối chiếu và chốt ngày | #52 (gồm #53, #54), #51, #55, #56, #57 | Kết nối API với kế toán: LAB-4 chọn CSV |
| Tiền thưởng, `INCENTIVE_FINALIZE_TECH` | #9 Tiền thưởng 完納奨励金 | #59 (gồm #60, #61, #62), #58, #63, #64, #65 | Nhắc hạn thanh toán: đề xuất ở LAB-3, khách chưa đặt |
| Tỷ lệ thưởng, `RATE_VERSION_SPEC`, `RATE_APPROVE_SPEC` | #10 Phiên bản tỷ lệ thưởng | #66, #67 | Không |
| Thông báo, báo cáo, `notification-events` | #11 Thông báo và báo cáo | #68, #69, #70, #71, #72, #73 | SMS, FAX, công cụ tự tạo báo cáo: LAB-4 loại khỏi phạm vi |
| `ARCHITECTURE`, yêu cầu phi chức năng | #12 Hạ tầng và kiểm tra trước khi giao | #74, #75, #76, #77, #78, #79 | Chuyển dữ liệu cũ, đào tạo, nghiệm thu: LAB-4 chưa thiết kế, đã có trong kế hoạch LAB-1 |

## 3. Ràng buộc đặc biệt được tách riêng

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| 完納奨励金: chỉ thưởng người trả đủ, đúng hạn | #60 | Sai điều kiện thì trả nhầm người. Kiểm thử bằng danh sách giao dịch, không cần biết công thức |
| 完納奨励金: 110/100, bậc tỷ lệ, bỏ phần lẻ dưới 1 yên | #61 | Công thức thuần, kiểm thử từng số một. Sai 1 yên cũng thấy ngay |
| 完納奨励金: kỳ đã chốt không tính lại, chênh lệch ghi vào kỳ sau | #62 | Phụ thuộc việc sửa giao dịch, làm sau hai phần trên |
| 完納奨励金: đối chiếu với cách tính tay | #65 | Người kiểm tra không phải người viết công thức |
| 完納奨励金: điểm khách chưa trả lời | #64 | Không để lập trình viên tự chọn cách hiểu |
| 許可 của 仲卸 khác 承認 của 売買参加者 | #22 | Mọi giao dịch đi qua hàm này. Trộn hai khái niệm thì thông báo từ chối sai căn cứ, như lỗi #42 |
| Không bán quá số còn lại khi nhiều người cùng chốt | #38 | Lỗi chỉ hiện khi chạy đồng thời, test thường không bắt được |
| Ngày đã chốt không sửa được | #48, #50 | Một issue làm đường đi đúng, một issue thử mọi đường đi sai |
| Người soạn tỷ lệ không được tự duyệt | #67 | Quy tắc phân quyền, cần test riêng bằng hai tài khoản |
| Mất mạng vẫn ghi được và không trùng | #31, #32, #34 | Phải thử trên máy tính bảng thật |

## 4. Chỗ hở của spec tìm thấy khi chia việc

| Spec | Chỗ hở | Xử lý |
|---|---|---|
| `INCENTIVE_FINALIZE_TECH` | Kỳ tính, đối tượng, ngưỡng bậc và phạm vi "trễ thì 0" mới là giả định A-07, A-08 | Issue làm rõ #64 |
| `accounting-csv` | Thứ tự cột, mã hóa ký tự và file mẫu chưa được bên kế toán xác nhận | Issue làm rõ #57 |
| `screen-list`, 17 màn hình theo mẫu chung | Không có spec riêng nên thiếu tiêu chí nghiệm thu | Giả định: theo mẫu chung. Tiêu chí ghi ở mục "Xong khi" của từng issue |
| `notification-events` | Có danh sách sự kiện nhưng chưa có detail design cho phần gửi lại | Giả định: worker gửi và thử lại, ghi ở #68 |
| `ARCHITECTURE`, chuyển dữ liệu cũ | Chưa thiết kế, vì cần xem dữ liệu thật | Để mở. Không tính vào ước lượng này |
| PREMISE LAB-4, A-15 | Người tham gia bên ngoài có bắt buộc MFA hay không | Để mở. Làm theo giả định, đổi được trong #25 |
