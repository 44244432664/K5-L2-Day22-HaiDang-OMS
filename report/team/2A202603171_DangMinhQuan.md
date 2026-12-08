# Báo cáo cá nhân Day 22 OMS — Đặng Minh Quân (2A202603171)

## Phần việc phụ trách

Annotator A. Gán OMS các ảnh trống `wa01`–`wa05`; phụ trách pose cho `wa01`, `wa03`, `wa04`, `wa05`. Đã gán skeleton cho `wa01`, `wa03`, `wa04`; với `wa05`, reviewer Nguyễn Hải Đăng xác nhận không thêm skeleton khi chưa đủ căn cứ sau khi tăng sáng.

## Đóng góp và kiểm chéo

OMS (bản `before`):

- `wa01` (`4dd4babc76e23466-b1`): person S3, adult, belt `not_fastened`.
- `wa02` (`3b9f1166138f40e0-b1`): person S5, adult, belt `not_fastened`; box đã chỉnh xuống sát biên ảnh y=639 (review_log `wa02`, `fixed`).
- `wa03` (`9a8d59567e9aa209-b1`, `-b2`): hai person ở S3 và S5, trạng thái occluded.
- `wa04` (`7fceb871ac636a18-b1`): child S3, `can_review=true`; `-b2` child_seat S3 đã bổ sung (review_log `wa04`, `fixed`).
- `wa05` (`ccd364e53932983f-b1`): child_seat S3; `-b2` child S3, `can_review=true`, trong ảnh tối.

Pose:

- `wa01` (`4dd4…-p1`), `wa03` (`9a8d…-p1`, `-p2`), `wa04` (`7fce…-p1`), mỗi skeleton đủ 17 ID.
- `wa05` không gán skeleton: sau tăng sáng, phần vẫn quá khó xác định thì không gán. Reviewer đã chấp nhận kết quả này; giữ box person child và child_seat S3 đã xác định.

Kiểm chéo theo phân công: rà phần OMS `wa06`–`wa20` và kiểm các pose `wa08`, `wa13`, `wa20`.

Ca khó đã xử lý: `wa03` hai người cúi đầu, tai/khớp bị tóc và ghế che; `wa05` ảnh quá tối. Nguyễn Hải Đăng đã xác nhận kết quả sau sửa ngày 08/12/2026; hai ca có trạng thái `confirmed` trong review log. Với `wa03`, reviewer chấp nhận dung sai 5% hoặc 10 px cho ảnh cabin cận người, đánh tay theo bên cơ thể thực tế khi cúi; điểm truncated/ngoài ảnh hoặc không xác định được dùng `outside` và giữ đủ 17 ID khi export. Quy ước tay này được ghi riêng trong log vì khác quy ước theo phía ảnh của guide/schema; không tự đổi ID hoặc tọa độ XML.

Quyết định bàn giao của reviewer là **Release**, căn cứ 8/8 câu QC trả lời `yes`, 26 mục review đã sửa hoặc xác nhận và không còn mục `open`. Bản cuối đã tổng hợp phần gán nhãn và sửa của các thành viên.

## Bằng chứng

- Bản XML: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml); bản cuối: [exports/after/oms.xml](../../exports/after/oms.xml), [exports/after/pose.xml](../../exports/after/pose.xml).
- Nhật ký vấn đề: [qc/review_log.csv](../../qc/review_log.csv) (`wa01`, `wa02`, `wa03`, `wa04`, `wa05`)
- Kiểm tra cuối ngày 08/12/2026: checker cả before/after đạt 0 ERROR, 8 `R_PENDING`, 20 ảnh, 41 box, 8 skeleton; `verify-submission` đạt. Dữ liệu chuẩn hóa và log ở `work/before/`, `work/after/`, `reports/before/`, `reports/after/` được giữ local. Xem [báo cáo reviewer](2A202603190_NguyenHaiDang.md) và [phiếu QC](../../qc/qc_form.csv). REVIEW do bật `can_review` không tự là lỗi nhãn; tỷ lệ lỗi theo gold do Coach đánh giá.
