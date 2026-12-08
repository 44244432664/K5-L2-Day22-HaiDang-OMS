# Báo cáo cá nhân Day 22 OMS — Đặng Quốc Thái (2A202603166)

## Phần việc phụ trách

Theo [bảng phân công](../../TEAM.md), tôi là Annotator C: sửa nhãn OMS từ prelabel nhiễu ở `wa11`, `wa12`, `wa14`–`wa19`; chỉnh box ở `wa13` và `wa20`. Tôi cũng tham gia kiểm chéo các nhãn trong phạm vi được phân công.

## Đóng góp và kiểm chéo

Các thay đổi OMS được ghi trong [review log](../../qc/review_log.csv):

- `wa11`: shape `6309` đổi seat từ `S1` thành `S3`; trạng thái `fixed`.
- `wa12`: shape `6310` đổi từ `person` thành `item` ở `S5`, bỏ thuộc tính person không phù hợp; trạng thái `fixed`.
- `wa14`: xóa shape `6315` bị trùng, giữ shape `6314`; trạng thái `fixed`.
- `wa15`: shape `6317` đổi age thành `child`, bật `can_review`, đặt belt `not_fastened`; bổ sung `child_seat` ở `S5`; các mục được ghi `fixed`.
- `wa16`: shape `6319` đổi từ `person` thành `item` ở `S3`; trạng thái `fixed`.
- `wa17`: giữ box hiện có vì chưa xác định được lỗi hình học cụ thể. Mục vẫn `open` để reviewer chốt cờ `occluded`.
- `wa18`: chỉnh box thành `[163,378,350,601]` để bao phần chân nhìn thấy của trẻ nằm ngược chiều; trạng thái `fixed`.
- `wa19`: shape `6324` đổi từ `person` thành `item` ở `S3`, bỏ thuộc tính person không phù hợp; trạng thái `fixed`.
- `wa13` và `wa20`: chỉnh box theo phạm vi được giao trong TEAM.md.

Khi kiểm chéo, tôi rà các mục `wa02`, `wa04`, `wa07` và `wa09`. Log ghi nhận box person `wa02` đã chỉnh sát biên dưới; `child_seat` ở `wa04` và `wa07` đã bổ sung; box person `wa09` đã mở rộng theo phần cơ thể nhìn thấy. Các mục này hiện được ghi `fixed` trong log.

## Bằng chứng

- Phân công: [TEAM.md](../../TEAM.md).
- Thay đổi và các mục cần reviewer xác nhận: [qc/review_log.csv](../../qc/review_log.csv).
- Đối chiếu QC và số lượng đầu ra sơ bộ: [qc/qc_form.csv](../../qc/qc_form.csv).
- XML đã export: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml).

Theo phiếu QC, bản `before` có 20 ảnh OMS, 8 ảnh Pose, 41 box và 8 skeleton. Bản `after` và các mục đang mở, đặc biệt `wa17`, vẫn cần reviewer xác nhận trước khi xem là kết quả cuối. Review log cũng ghi các phân công kiểm chéo đang chờ thành viên/reviewer xác nhận.