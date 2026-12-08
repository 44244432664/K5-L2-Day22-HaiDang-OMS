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
- `wa17`: giữ box hiện có vì chưa xác định được lỗi hình học cụ thể. Nguyễn Hải Đăng đã xác nhận kết quả sau sửa và giữ `occluded=0` cho trẻ S3; mục được ghi `confirmed`.
- `wa18`: chỉnh box thành `[163,378,350,601]` để bao phần chân nhìn thấy của trẻ nằm ngược chiều; trạng thái `fixed`.
- `wa19`: shape `6324` đổi từ `person` thành `item` ở `S3`, bỏ thuộc tính person không phù hợp; trạng thái `fixed`.
- `wa13` và `wa20`: chỉnh box theo phạm vi được giao trong TEAM.md.

Khi kiểm chéo, tôi rà các mục `wa02`, `wa04`, `wa07` và `wa09`. Log ghi nhận box person `wa02` đã chỉnh sát biên dưới; `child_seat` ở `wa04` và `wa07` đã bổ sung; box person `wa09` đã mở rộng theo phần cơ thể nhìn thấy. Các mục này hiện được ghi `fixed` trong log.

Ngày 08/12/2026, Nguyễn Hải Đăng đã xác nhận kết quả sau sửa trong review log. Xác nhận này là quyết định của reviewer; tình trạng xác nhận riêng của từng người kiểm chéo vẫn theo ghi chú trong log. Với `wa11`, reviewer chốt hai person S3/S5 có `belt=not_fastened` trong bản cuối; tại `wa20`, person child S5 đã có `belt=not_fastened` và giữ nguyên. Quyết định bàn giao của reviewer là **Release**, dựa trên 8/8 câu QC trả lời `yes` và 26 mục review đã sửa hoặc xác nhận, không còn `open`.

## Bằng chứng

- Phân công: [TEAM.md](../../TEAM.md).
- Thay đổi và xác nhận reviewer: [qc/review_log.csv](../../qc/review_log.csv).
- Đối chiếu QC: [qc/qc_form.csv](../../qc/qc_form.csv).
- XML đã export: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml); bản cuối: [exports/after/oms.xml](../../exports/after/oms.xml), [exports/after/pose.xml](../../exports/after/pose.xml).
- Quyết định và giới hạn số liệu: [báo cáo reviewer](2A202603190_NguyenHaiDang.md).

Theo phiếu QC, bản `before` có 20 ảnh OMS, 8 ảnh Pose, 41 box và 8 skeleton. Reviewer đã xác nhận bản cuối tổng hợp phần gán nhãn và sửa của các thành viên. Kết quả checker được ghi nhận trước đó là 0 ERROR và 8 REVIEW; Kiểm tra cuối ngày 08/12/2026 sau cập nhật belt wa11: cả before/after có 20 ảnh, 41 box, 8 skeleton, 0 ERROR và 8 REVIEW; `strip-metadata` không sửa XML nào, `verify-submission` đạt. Log giữ local tại `reports/before/`, `reports/after/`, `reports/compare/`; Tỷ lệ lỗi box và accuracy thuộc tính theo gold do Coach đánh giá.
