# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm **HaiDang**, lớp **K5-L2, ca sáng**, sử dụng gói `class-a-student`. Phạm vi bài làm gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`; Pose trên 8 ảnh `wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`, theo [manifest gói](../../qc/pack_manifest.jsonl). Demo và calibration không thuộc các XML bài làm.

Áp dụng seat map [zoe_rear.json](../../config/seat_maps/zoe_rear.json) cho camera nhìn hàng ghế sau Renault Zoe: S3 bên trái ảnh, S4 ở giữa, S5 bên phải ảnh đều `observable`; S1/S2 là `not_present`, không gán trên camera này. Xác định seat theo vị trí hông đặt trên bệ ghế, không suy từ vị trí đầu hoặc tâm box.

Ảnh là cảnh tổng hợp SVIRO / DFKI, tập train Renault Zoe, giấy phép **CC BY-NC-SA 4.0**, theo [quy định dữ liệu](../../docs/DATA_USAGE.md) và [ghi công SVIRO](../../data/licenses/SVIRO.md). Giữ JPEG bài làm, gói ZIP và prelabel trên máy; các bản export dùng cho báo cáo không chứa ảnh. Nhóm dùng ba lớp `person`, `child_seat`, `item` và Pose 17 theo [guideline](../../docs/GUIDELINE.md).

## Before/after và ca khó

Báo cáo tổng hợp từ năm báo cáo cá nhân và [review log](../../qc/review_log.csv). Các bản dùng để đối chiếu là [OMS before](../../exports/before/oms.xml), [Pose before](../../exports/before/pose.xml), [OMS after](../../exports/after/oms.xml) và [Pose after](../../exports/after/pose.xml).

| Chỉ số | Before | After |
|---|---:|---:|
| Ảnh OMS | 20 | 20 |
| Box OMS | 41 | 41 |
| Phân bố box | 20 person, 15 child_seat, 6 item | 20 person, 15 child_seat, 6 item |
| Ảnh Pose | 8 | 8 |
| Skeleton | 8 | 8 |
| Box trẻ bật `can_review` | 8/8 | 8/8 |

Bốn XML khớp tên và kích thước ảnh trong manifest, không còn khối `<meta>`. Khác biệt trực tiếp giữa hai bản OMS hiện lưu là hai person S3/S5 ở `wa11` đổi `belt=unknown` thành `not_fastened`; hai bản Pose giống nhau. Các sửa lỗi khác dưới đây đã được ghi trong lịch sử review và có trong cả hai snapshot hiện tại; không dùng chúng để tính mức cải thiện từ `before` sang `after`.

| Ảnh / mã được ghi trong hồ sơ | Vấn đề và kết quả reviewer xác nhận |
|---|---|
| `wa02`; `wa09`, shape 6335 | Chỉnh box theo phần cơ thể nhìn thấy. wa02 kéo sát biên dưới y=639; wa09 mở box person S5 thành `[506,280,959,639]`. |
| `wa04`, `wa05`, `wa06`, `wa07`, `wa08`, `wa09`, `wa15` | Bổ sung child_seat bị thiếu, gồm cả ghế trẻ trống. wa04 có person child S3 và child_seat S3; không coi việc hai lớp cùng seat là box trùng. |
| `wa10`; `wa12` shape 6310; `wa16` shape 6319; `wa19` shape 6324 | Thêm hai item ở wa10; đổi hộp/túi/ba lô bị gán person thành item tại wa12/wa16/wa19 và bỏ thuộc tính riêng của person. |
| `wa11`, shape 6309; person `865da63d190cf090-b1` | Sửa seat S1 thành S3. Trong bản cuối, cả hai person S3/S5 có belt `not_fastened` theo xác nhận không thấy rõ dây vòng qua người. |
| `wa14`, shape 6314/6315 | Xóa box person trùng 6315, giữ 6314. |
| `wa15`, shape 6317; person `74ee075b719f8332-b3` | Đổi adult thành child, bật `can_review`, belt `not_fastened`; giữ child_seat S5 đã bổ sung. |
| `wa17`, person `1de5b86e08166adf-b2` | Giữ box hiện có; reviewer xác nhận cờ `occluded=0` cho trẻ S3. |
| `wa18` | Chỉnh box trẻ nằm ngược chiều thành `[163,378,350,601]`, gồm phần chân và đầu nhìn thấy. |

Shape ID như 6309/6317 là mã ghi trong log; mã `…-b1`, `…-p1` là annotation UID theo thứ tự chuẩn hóa, không dùng làm khóa nối giữa hai task.

Các ca Pose và scope được chốt như sau:

- **wa03:** người cúi, mốc tai và khớp bị tóc/ghế che. Reviewer Nguyễn Hải Đăng chấp nhận kết quả sau sửa và dung sai “5% hoặc 10 px” cho ảnh cabin cận người. Tay được xác định theo bên cơ thể thực tế khi cúi; đây là quy ước reviewer ghi riêng cho ca này, khác quy ước theo phía ảnh của guide/schema. Chưa tự hoán đổi ID hoặc tọa độ XML, chưa quy đổi 5% thành một ngưỡng đo tự động. Điểm truncated/ngoài ảnh hoặc không xác định được dùng `outside`, giữ đủ 17 ID khi export.
- **wa05:** ảnh tối; thử tăng sáng/gamma, phần vẫn quá khó xác định thì không gán. Reviewer xác nhận giữ person child và child_seat S3 đã xác định, chấp nhận không thêm skeleton thiếu căn cứ. Bằng chứng OMS là `ccd364e53932983f-b1` (ghế trẻ) và `-b2` (person child).
- **wa09:** người S5 cúi sát biên ảnh, chưa đủ căn cứ xác nhận ít nhất 6 điểm visible và một mốc đầu visible hoặc occluded. Reviewer chấp nhận không gán skeleton, vẫn giữ person S5 và ảnh trong XML Pose.
- **wa01, wa04, wa08, wa13, wa20:** đã chỉnh các mốc đầu, chi hoặc visibility theo log; reviewer xác nhận kết quả sau sửa. wa03 và wa08 có hai skeleton mỗi ảnh; wa01/wa04/wa13/wa20 có một skeleton mỗi ảnh. wa05/wa09 không có skeleton theo quyết định scope trên.

Nguyễn Tuấn Hưng gán độc lập OMS trên `wa08`, `wa11`, `wa13`, `wa15`, `wa17` và Pose trên `wa08`, `wa13`, `wa20`. Nguyễn Hải Đăng xác nhận phần việc này hoàn thành và đã tổng hợp với phần gán nhãn, sửa của các thành viên vào bản cuối. Các ca cần chốt gồm seat, tuổi trẻ, child_seat, box/occluded và visibility/scope như trên. Hồ sơ tổng hợp không tách được từng bất đồng thành so sánh định lượng giữa hai lượt; không suy ra tỷ lệ đồng thuận hoặc IoU giữa hai annotator.

## QC và quyết định bàn giao

**Quyết định bàn giao: Release — Nguyễn Hải Đăng xác nhận ngày 08/12/2026.** Căn cứ là [phiếu QC](../../qc/qc_form.csv), [review log](../../qc/review_log.csv), kết quả sau sửa và xác nhận lượt độc lập đã được tổng hợp vào bản cuối.

| Nội dung QC | Kết quả |
|---|---|
| Đủ person, kể cả trẻ | `yes`; 20 person hiện có, ca tối wa05 đã được reviewer chấp nhận theo quy tắc trên. |
| Đủ child_seat, kể cả ghế trống | `yes`; 15 child_seat. |
| Seat và box trùng ghế | `yes`; sửa wa11 S1→S3, xóa person trùng ở wa14. |
| Age và cờ review trẻ | `yes`; sửa wa15, cả 8 box trẻ bật `can_review=true`. |
| Belt | `yes`; wa11 và wa20 dùng `not_fastened` theo xác nhận reviewer, áp dụng cả trẻ em. |
| Item | `yes`; 6 item, đã sửa lớp sai và thêm vật thể thiếu. |
| Biên box và occluded | `yes`; reviewer xác nhận theo kết quả sau sửa, gồm wa05/wa17 và các quy tắc Pose ghi trong log. |
| Lưu/export đủ thuộc tính | `yes`; OMS 20 ảnh, Pose 8 ảnh, 41 box và 8 skeleton; không có metadata CVAT. |

Phiếu QC có **8/8 câu `yes`**, không có `no` hoặc `N/A`. Review log có **26 mục trên 20 ảnh: 16 `fixed`, 10 `confirmed`, 0 `open`**. Các nhận xét trước khi duyệt được giữ làm lịch sử và có phần xác nhận reviewer bổ sung; tình trạng xác nhận riêng của từng người kiểm chéo vẫn theo ghi chú từng dòng CSV.

Kiểm tra cuối ngày 08/12/2026 sau cập nhật belt wa11: normalize, checker và compare đã chạy thành công. Cả before/after có **20 ảnh, 41 box, 8 skeleton, 0 ERROR, 8 REVIEW**. Tám REVIEW là `R_PENDING` do `can_review` của trẻ, không tự là lỗi nhãn. `strip-metadata` không sửa XML nào; **verify-submission đạt**. Log tại `reports/before/`, `reports/after/`, `reports/compare/` được giữ local.

Release là quyết định của reviewer dựa trên hồ sơ QC. 8/8 câu `yes` không phải accuracy 100%; 0 mục `open` không phải tỷ lệ lỗi box 0%. Nhóm chưa có gold để tính `n_bad/n`, accuracy thuộc tính hoặc điểm Pose; các số liệu này do Coach đánh giá theo [rubric](../../RUBRIC.md). Dữ liệu là cảnh tổng hợp, không báo recall trẻ thật hoặc accuracy belt theo gold chưa được xác nhận.

## Phân công và lệnh chạy lại

Phân công theo [TEAM.md](../../TEAM.md); chi tiết đóng góp và kiểm chéo trong năm báo cáo cá nhân:

| Thành viên | Phạm vi và báo cáo |
|---|---|
| Đặng Minh Quân — A, 2A202603171 | OMS wa01–wa05; Pose wa01/wa03/wa04/wa05; kiểm chéo OMS wa06–wa20 và Pose wa08/wa13/wa20. [Báo cáo cá nhân](2A202603171_DangMinhQuan.md). |
| Cao Quang Linh — B, 2A202603050 | OMS wa06–wa10; Pose wa08/wa09/wa13/wa20; kiểm chéo wa01/wa04/wa11/wa15/wa19 và các mục QC theo phạm vi. [Báo cáo cá nhân](2A202603050_CaoQuangLinh.md). |
| Đặng Quốc Thái — C, 2A202603166 | Sửa OMS wa11/wa12/wa14–wa19 và box wa13/wa20; kiểm chéo wa02/wa04/wa07/wa09. [Báo cáo cá nhân](2A202603166_DangQuocThai.md). |
| Nguyễn Tuấn Hưng — D, 2A202603199 | Lượt độc lập OMS 5 ảnh, Pose 3 ảnh; kiểm chéo các mục item/lớp và box trùng theo log. [Báo cáo cá nhân](2A202603199_NguyenTuanHung.md). |
| Nguyễn Hải Đăng — E, 2A202603190 | Trưởng nhóm/reviewer: seat map, QC, tổng hợp bản cuối, xác nhận ca khó và Release; phụ trách kiểm hồ sơ, checker và tag trước nộp. [Báo cáo cá nhân](2A202603190_NguyenHaiDang.md). |

Các báo cáo ghi nhận sự hỗ trợ đọc tài liệu, tạo nhãn khởi tạo, rà lỗi và kiểm tra cấu trúc; nhóm và reviewer chịu trách nhiệm xác nhận kết quả cuối.

Lệnh tái hiện từ gốc repo, sau khi tạo/kích hoạt môi trường và cài dependency theo [README.md](../../README.md). Dùng manifest gói bài làm đã có để không phụ thuộc `work/images.jsonl`:

```text
python -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Các lệnh trên đã được chạy trong lần kiểm cuối ngày 08/12/2026. Nếu export lại từ CVAT, chạy lại `strip-metadata` và kiểm bài nộp. Tag `day22-submission` gắn vào commit cuối theo [SUBMISSION.md](../../SUBMISSION.md); nộp LMS là bước riêng của từng thành viên.
