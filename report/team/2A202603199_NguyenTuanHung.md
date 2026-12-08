# Báo cáo cá nhân Day 22 OMS — Nguyễn Tuấn Hưng (2A202603199)

## Phần việc phụ trách

Theo phân công tại [TEAM.md](../../TEAM.md), tôi phụ trách lượt gán độc lập lần hai: OMS trên `wa08`, `wa11`, `wa13`, `wa15`, `wa17`; Pose trên `wa08`, `wa13`, `wa20`. Tôi bàn giao bản độc lập để reviewer đối chiếu với lượt gán đầu.

## Đóng góp và kiểm chéo

Nhật ký QC hiện ghi tôi kiểm chéo các mục sau; các kết quả xử lý được ghi nhận là:

- `wa10`: bổ sung hai nhãn `item` tại ghế S3 và S5; trạng thái `fixed`.
- `wa12`: shape 6310 được đổi từ `person` sang `item`; trạng thái `fixed`.
- `wa14`: xử lý hai box person trùng nhau, giữ shape 6314; trạng thái `fixed`.
- `wa16`: shape 6319 được đổi từ `person` sang `item`; trạng thái `fixed`.

Các mục trên được ghi trong [review_log.csv](../../qc/review_log.csv) và đã được Nguyễn Hải Đăng xác nhận theo kết quả sau sửa ngày 08/12/2026. Reviewer cũng xác nhận phần gán độc lập OMS 5 ảnh và Pose 3 ảnh của Nguyễn Tuấn Hưng đã hoàn thành; bản cuối trong Git đã tổng hợp phần gán nhãn và sửa của các thành viên, bao gồm đóng góp này.

Quyết định bàn giao của reviewer là **Release**, căn cứ [phiếu QC](../../qc/qc_form.csv) có 8/8 câu trả lời `yes` và review log có 26 mục đã sửa hoặc xác nhận, không còn `open`. Đây là kết quả QC chung của nhóm; tỷ lệ lỗi box và accuracy thuộc tính theo gold do Coach đánh giá.

## Bằng chứng

- Phạm vi công việc: [TEAM.md](../../TEAM.md).
- Các mục đối chiếu và lý do: [review_log.csv](../../qc/review_log.csv).
- Bản XML chung trước và sau review: [exports/before/](../../exports/before/) và [exports/after/](../../exports/after/).
- Kết quả checker được ghi nhận trước đó: 20 ảnh, 41 box, 8 pose, 0 lỗi và 8 mục REVIEW ở cả hai lượt. Sau xác nhận reviewer ngày 08/12/2026, bản OMS `after` đã đổi belt của hai person ở `wa11` từ `unknown` sang `not_fastened`; hai bản Pose vẫn giống nhau. Kiểm tra cuối ngày 08/12/2026 sau cập nhật belt wa11: cả before/after có 20 ảnh, 41 box, 8 skeleton, 0 ERROR và 8 REVIEW; `strip-metadata` không sửa XML nào, `verify-submission` đạt. Log giữ local tại `reports/before/`, `reports/after/`, `reports/compare/`; xem [báo cáo reviewer](2A202603190_NguyenHaiDang.md) để biết số liệu và trạng thái bàn giao hiện tại.
