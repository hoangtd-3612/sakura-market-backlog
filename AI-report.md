# Báo cáo sử dụng AI

## 1. Công cụ và prompt theo từng việc

Công cụ chính là Claude Code, cùng skill `estimate-swp` của Takumi.

| Việc | Công cụ | Cách dùng |
|---|---|---|
| Chia spec thành issue | Claude Code | AI đọc spec LAB-4, đề xuất epic, issue, phụ thuộc và mục "Xong khi" |
| Tạo issue và sub-issue | Script gọi GitHub CLI | Nội dung nằm trong một file dữ liệu. Chạy lại thì cập nhật, không tạo trùng |
| Chấm SWP | Skill `estimate-swp` | Năm phiên AI tách biệt. Mỗi phiên chỉ thấy thang điểm và phần issue của mình, không thấy điểm mong muốn |
| Xem lại điểm | Skill và người | Skill chọn năm issue đại diện, tôi chốt điểm |
| Quy đổi giờ | Claude Code | AI tách sáu issue thành việc nhỏ để tìm số giờ mỗi SWP |
| Ghi SWP vào Project | Agent gọi API của GitHub Project | Điểm lấy từ kết quả của skill, ghi vào trường `SWP`. Cùng lúc ghi giờ, người làm, Iteration và Status |
| Báo cáo tiến độ | Claude Code | Tạo từ cùng dữ liệu đã ghi lên Project, nên số trong báo cáo khớp với Project |

Các prompt chính:

1. "Chia spec này thành epic và issue. Mỗi issue một người làm xong trong một sprint, có mục Xong khi kiểm tra được. Quy tắc nào sai thì mất tiền hoặc sai luật thì tách thành issue riêng."
2. "Chỉ chấm các issue trong file này theo thang điểm. Chấm Scope và Complexity độc lập. Complexity từ 3 trở lên phải có bằng chứng trong nội dung issue."
3. "Ghi SWP, giờ, người làm, Iteration và Status vào Project từ file dữ liệu. Ghi xong thì đọc lại từ GitHub và so từng issue."

## 2. Cách kiểm tra

| Kiểm tra | Cách làm | Kết quả |
|---|---|---|
| Issue trên GitHub đúng với bản thiết kế | Đọc lại 79 issue, so tiêu đề, nội dung, quan hệ cha con | Không lệch |
| Điểm đúng thang | Script tính lại Scope × Complexity của 63 issue | Không lệch |
| Phụ thuộc | Script tìm issue nằm ở sprint trước việc nó cần | Không có |
| Tải của từng người | Cộng SWP theo người và sprint | Bản đầu có người quá 18 SWP. Đã chuyển sáu issue sang người hoặc sprint khác |
| Số trong tài liệu | Đọc lại điểm, giờ, người làm, Iteration và Status của từng issue trên Project | 63 issue khớp, tổng 373 SWP |

Lỗi đã gặp khi dùng AI:

- Hai lần chạy script tạo issue bị chồng nhau, GitHub báo quan hệ cha con đã có. Đã đọc lại toàn bộ issue để chắc không bị trùng.
- Bản chia đầu dồn quá nhiều việc cho lập trình viên backend ở Sprint 4 và 5. AI xếp theo phụ thuộc mà không cộng tải.

## 3. Điểm đáng chú ý

**Tốt**

- Mục "Xong khi" giúp phiên chấm nêu được căn cứ cho từng điểm. Dù vậy 58 trên 63 issue vẫn có độ tin cậy vừa hoặc thấp, nên tổng điểm phải đọc kèm khoảng dao động.
- Dùng một file dữ liệu cho issue, Project và báo cáo giúp số liệu không lệch nhau.

**Chưa tốt**

- Skill không biết giờ làm thật của nhóm. Hệ số 3,5 giờ mỗi SWP do AI đề xuất từ sáu issue, chưa được kiểm chứng bằng số thật.
- AI dễ viết mục "Xong khi" chung chung. Phần liên quan đến tiền và quyền phải có số hoặc tình huống cụ thể thì mới dùng được.
