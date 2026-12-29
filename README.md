# 桜水産市場 業務支援システム: chia việc và kế hoạch

Mã học viên: B123612 · Đề: Product A · Bài nộp LAB-5

## Tổng quan

- Nguồn: spec LAB-4 phiên bản 0.1.0, nộp ngày 2026-12-29.
- `PREMISE.md`: không thay đổi so với LAB-4.
- 12 epic, 67 issue. Trong đó 63 issue được chấm điểm và 4 issue cha chỉ để gom sub-issue. Tổng 373 SWP.
- Tiến độ đang giả lập: **Sprint 3** (2027-03-15 đến 2027-03-28), chụp lúc hết ngày 2027-03-24.

Khách hàng, người làm và tiến độ đều là giả định cho bài tập.

## Link

- Repo: https://github.com/hoangtd-3612/sakura-market-backlog
- GitHub Project: https://github.com/users/hoangtd-3612/projects/1
- Báo cáo SWP: [`swp-report/report.html`](swp-report/report.html) ([xem trực tiếp trên trình duyệt](https://htmlpreview.github.io/?https://github.com/hoangtd-3612/sakura-market-backlog/blob/main/swp-report/report.html))

Đã mở thử repo, Project và báo cáo bằng cửa sổ ẩn danh, không đăng nhập, ngày 2026-12-29: xem được cả ba.

## Cấu trúc repo

| File | Nội dung |
|---|---|
| [`PREMISE.md`](PREMISE.md) | Thay đổi so với LAB-4 |
| [`task-breakdown.md`](task-breakdown.md) | Cách chia việc, bảng spec và issue, ràng buộc riêng, chỗ hở |
| [`estimate.md`](estimate.md) | Điểm SWP, quy đổi giờ, so với LAB-1 |
| [`progress-report.md`](progress-report.md) | Tiến độ Sprint 3, burndown, rủi ro |
| [`AI-report.md`](AI-report.md) | Đã dùng AI thế nào |
| `swp-report/` | Báo cáo HTML của skill chấm điểm |
| `assets/` | Hình burndown |

## Spec và epic

| Spec | Epic | Ghi chú |
|---|---|---|
| Nền tảng (đăng nhập, danh mục, nhật ký) | #1 — Nền tảng, đăng nhập và nhật ký | Mọi epic khác phụ thuộc epic này |
| Người tham gia, `eligibility-rules` | #2 — Người tham gia và tư cách | Tách riêng hàm xét tư cách (#22) |
| Lô hàng, ADR-006 | #3 — Lô hàng và số còn lại | Số còn lại lưu sẵn, có sổ để đối soát |
| Mất mạng, `OFFLINE_SYNC_TECH` | #4 — Làm việc khi mất mạng | Chỉ nhận lô và giao hàng dùng được khi mất mạng |
| Giao dịch, `TRADE_CONFIRM_TECH` | #5 — Giao dịch 相対取引 và せり | 相対取引 là luồng chính; せり chỉ có một issue nhập kết quả |
| Giao hàng, `DELIVERY_RECORD_TECH` | #6 — Giao hàng | Giao nhiều lần cho một giao dịch |
| Sửa sau khi chốt, `CORRECTION_DECIDE_TECH` | #7 — Sửa giao dịch sau khi chốt | Không sửa bản ghi gốc |
| Chốt ngày, `DAY_CLOSE_TECH`, `accounting-csv` | #8 — Đối chiếu và chốt ngày | Có issue khó nhất phần nghiệp vụ (#53) |
| Tiền thưởng, `INCENTIVE_FINALIZE_TECH` | #9 — Tiền thưởng 完納奨励金 | Công thức, điều kiện và chênh lệch kỳ sau là ba sub-issue |
| Tỷ lệ thưởng, `RATE_VERSION_SPEC`, `RATE_APPROVE_SPEC` | #10 — Phiên bản tỷ lệ thưởng | Người soạn khác người duyệt |
| Thông báo, báo cáo, `notification-events` | #11 — Thông báo và báo cáo | 12 báo cáo cố định |
| `ARCHITECTURE`, yêu cầu phi chức năng | #12 — Hạ tầng và kiểm tra trước khi giao | Môi trường, giám sát, kiểm thử tải và bảo mật |
