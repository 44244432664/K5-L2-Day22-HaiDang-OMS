# Báo cáo cá nhân Day 22 OMS — Đặng Minh Quân (2A202603171)

## Phần việc phụ trách

Annotator A. Gán OMS các ảnh trống `wa01`–`wa05`; gán pose cho `wa01`, `wa03`, `wa04`. Ảnh `wa05` đầu không đủ căn cứ nên chưa gán skeleton, chờ reviewer quyết scope.

## Đóng góp và kiểm chéo

OMS (bản `before`):

- `wa01` (`4dd4babc76e23466-b1`): person S3, adult, belt `not_fastened`.
- `wa02` (`3b9f1166138f40e0-b1`): person S5, adult, belt `not_fastened`; box đã chỉnh xuống sát biên ảnh y=639 (review_log `wa02`, `fixed`).
- `wa03` (`9a8d59567e9aa209-b1`, `-b2`): hai person ở S3 và S5, trạng thái occluded.
- `wa04` (`7fceb871ac636a18-b1`): child S3, `can_review=true`; `-b2` child_seat S3 đã bổ sung (review_log `wa04`, `fixed`).
- `wa05` (`ccd364e53932983f-b1`): child_seat S3; `-b2` child S3, `can_review=true`, trong ảnh tối.

Pose:

- `wa01` (`4dd4…-p1`), `wa03` (`9a8d…-p1`, `-p2`), `wa04` (`7fce…-p1`), mỗi skeleton đủ 17 ID.
- `wa05` không gán skeleton: đầu không nhìn thấy, chưa đủ 6 mốc visible; để reviewer quyết định scope.

Kiểm chéo theo phân công: rà phần OMS `wa06`–`wa20` và kiểm các pose `wa08`, `wa13`, `wa20`.

Ca khó đã xử lý: `wa03` hai người cúi đầu, tai/khớp bị tóc và ghế che; `wa05` ảnh quá tối. Hai ca này còn mở (`open`) trong review_log, chưa chốt visibility và scope cuối cùng.

## Bằng chứng

- Bản XML: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml)
- Dữ liệu đã chuẩn hóa: `work/before/boxes.jsonl`, `work/before/poses.jsonl`
- Nhật ký vấn đề: [qc/review_log.csv](../../qc/review_log.csv) (`wa01`, `wa02`, `wa03`, `wa04`, `wa05`)
- Báo cáo checker: `reports/before/issues.csv` (8 `R_PENDING`, 0 ERROR)
