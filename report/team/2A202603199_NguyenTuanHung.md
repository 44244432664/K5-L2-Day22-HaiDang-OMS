# Báo cáo cá nhân Day 22 OMS — Nguyễn Tuấn Hưng (2A202603199)

## Phần việc phụ trách

Theo phân công tại [TEAM.md](../../TEAM.md), tôi phụ trách lượt gán độc lập lần hai: OMS trên `wa08`, `wa11`, `wa13`, `wa15`, `wa17`; Pose trên `wa08`, `wa13`, `wa20`. Tôi bàn giao bản độc lập để reviewer đối chiếu với lượt gán đầu.

## Đóng góp và kiểm chéo

Nhật ký QC hiện ghi tôi kiểm chéo các mục sau; các kết quả xử lý được ghi nhận là:

- `wa10`: bổ sung hai nhãn `item` tại ghế S3 và S5; trạng thái `fixed`.
- `wa12`: shape 6310 được đổi từ `person` sang `item`; trạng thái `fixed`.
- `wa14`: xử lý hai box person trùng nhau, giữ shape 6314; trạng thái `fixed`.
- `wa16`: shape 6319 được đổi từ `person` sang `item`; trạng thái `fixed`.

Các mục trên được ghi trong [review_log.csv](../../qc/review_log.csv). Nhật ký vẫn ghi chờ xác nhận của reviewer; vì vậy các trạng thái này chưa được xem là quyết định review cuối cùng.

## Bằng chứng

- Phạm vi công việc: [TEAM.md](../../TEAM.md).
- Các mục đối chiếu và lý do: [review_log.csv](../../qc/review_log.csv).
- Bản XML chung trước và sau review: [exports/before/](../../exports/before/) và [exports/after/](../../exports/after/).
- Tại thời điểm viết, checker ghi nhận 20 ảnh, 41 box, 8 pose, 0 lỗi và 8 mục REVIEW ở cả hai lượt. Hai bản `before` và `after` hiện giống nhau; cần reviewer xác nhận và export lại bản cuối nếu có sửa đổi.
