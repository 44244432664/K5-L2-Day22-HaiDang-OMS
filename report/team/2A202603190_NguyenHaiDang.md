# Báo cáo cá nhân Day 22 OMS — Nguyễn Hải Đăng (2A202603190)

## Phần việc phụ trách

Trưởng nhóm / Reviewer (E) của nhóm HaiDang, lớp K5-L2, ca sáng (theo [TEAM.md](../../TEAM.md)), dùng gói `class-a-student`. Phạm vi phụ trách là hồ sơ OMS của 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg` và Pose của 8 ảnh `wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`.

Công việc được giao gồm thống nhất seat map, lập phiếu QC 4, đối chiếu lượt gán đầu với bản độc lập, chạy checker, chốt bản sau review và quyết định Release/Hold/Rework. Trước khi nộp, phụ trách kiểm danh sách thành viên, báo cáo và tag `day22-submission`.

Quy ước áp dụng theo [docs/GUIDELINE.md](../../docs/GUIDELINE.md) và [config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json): S3 bên trái ảnh, S4 ở giữa, S5 bên phải ảnh; S1/S2 không quan sát được. Xác định seat theo vị trí hông trên bệ ghế. Dữ liệu là ảnh tổng hợp SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0; giữ ảnh bài làm và prelabel trên máy theo [docs/DATA_USAGE.md](../../docs/DATA_USAGE.md).

## Đóng góp và kiểm chéo

Bản báo cáo này tổng hợp hồ sơ hiện có với sự hỗ trợ đọc tài liệu và kiểm tra cấu trúc tệp. Ngày 08/12/2026, Nguyễn Hải Đăng đã xác nhận các kết quả sau sửa trong review log và chốt các mục QC 1, 5, 7. Xác nhận của reviewer không thay cho xác nhận riêng của từng thành viên về phần việc và lượt kiểm chéo độc lập.

Đối chiếu hồ sơ hiện tại:

- Mỗi bản OMS có 20 ảnh và 41 box: 20 `person`, 15 `child_seat`, 6 `item`. Cả 8 box `age=child` đều có `can_review=true`.
- Mỗi bản Pose có đúng 8 ảnh trong manifest và tổng cộng 8 skeleton. `wa03` và `wa08` có 2 skeleton mỗi ảnh; reviewer chấp nhận `wa05` và `wa09` không có skeleton theo căn cứ và quy tắc ghi trong log. Số ảnh đúng không tự xác nhận đủ pose cho mọi người.
- Bốn XML khớp tên và kích thước ảnh trong `qc/pack_manifest.jsonl`, không còn khối `<meta>`. Bản OMS `after` có thay đổi so với `before`: hai person ở `wa11` được đổi `belt=unknown` thành `not_fastened` theo quyết định reviewer. Hai bản Pose vẫn giống nhau; các sửa đổi lịch sử đã mô tả trong log không có snapshot trước sửa riêng để đo mức cải thiện.
- Review log sau cập nhật có 26 mục: 16 `fixed`, 10 `confirmed`, không còn `open`. Phiếu QC có 8 câu trả lời `yes`; mục 1 (đủ person), 5 (belt) và 7 (box/occluded) đã được Nguyễn Hải Đăng xác nhận. Các mục khác giữ bằng chứng và tình trạng xác nhận riêng của người kiểm chéo đã ghi, không tự coi là các thành viên đã ký duyệt.

Một ca đã được ghi nhận xử lý là `d22_wa11.jpg`: review log ghi shape 6309 được sửa seat từ S1 sang S3. Trong XML hiện tại, person `865da63d190cf090-b1` mang `seat=S3`, phù hợp mã ghế hàng sau. Reviewer đã xác nhận kết quả sau sửa. Với belt, không thấy rõ dây vòng qua người thì gán `not_fastened`; đã cập nhật cả hai person S3/S5 trong bản `after`. Quy tắc này áp dụng cả trẻ em: trẻ S5 ở `wa20` đã có `belt=not_fastened`, giữ nguyên.

Ca trẻ em cần chú ý là `d22_wa15.jpg`: log ghi shape 6317 được đổi từ adult sang child và bật cờ review. XML hiện tại có person S5 `74ee075b719f8332-b3`, `age=child`, `can_review=true`, cùng box `child_seat` S5. Không dùng kết quả kiểm cấu trúc để thay cho bằng chứng tuổi và dây an toàn trên ảnh.

Các ca khó đã chốt trong review log:

- `wa03`: với ảnh cabin cận người, reviewer cho phép lệch **5% hoặc 10 px**. Khi người cúi, đánh tay theo bên cơ thể thực tế (tay trái thực tế là tay trái). Bộ phận truncated/ngoài ảnh hoặc không xác định được thì không đặt điểm phỏng đoán; khi export dùng `outside=1` và giữ đủ 17 ID. Quy ước tay của reviewer cho ca này khác quy ước theo phía ảnh trong guide/schema; chưa tự hoán đổi ID hoặc tọa độ trong XML khi chưa có ánh xạ được xác nhận. Cách tính mốc 5% và quan hệ với 10 px cần làm rõ trước khi dùng làm ngưỡng đo tự động.
- `wa05`: thử tăng độ sáng/gamma; phần vẫn quá khó xác định thì không gán. Reviewer xác nhận giữ person child và child_seat S3 đã có, chấp nhận không thêm skeleton thiếu căn cứ.
- `wa09`: xác nhận kết quả sau sửa, giữ person S5 và child_seat S3; chấp nhận không có skeleton theo căn cứ scope đã ghi.
- `wa17`: xác nhận box và cờ `occluded` theo kết quả sau sửa; giữ `occluded=0` cho trẻ S3 trong XML hiện tại.
- Các ca còn lại: Nguyễn Hải Đăng xác nhận theo kết quả sau sửa đã ghi trong log; các nhận xét chờ duyệt cũ được giữ làm lịch sử và có phần chốt reviewer bổ sung.

Nguyễn Hải Đăng xác nhận Nguyễn Tuấn Hưng đã hoàn thành lượt gán độc lập trên 5/5 ảnh OMS `wa08`, `wa11`, `wa13`, `wa15`, `wa17` và 3/3 ảnh Pose `wa08`, `wa13`, `wa20` theo phân công. Bản cuối lưu trong Git là kết quả tổng hợp phần gán nhãn và sửa của các thành viên, bao gồm đóng góp của Nguyễn Tuấn Hưng. Vì vậy, không còn ghi phần việc này là chờ xác nhận hoặc yêu cầu Hưng bổ sung export riêng để xác nhận đóng góp. Nguồn xác nhận là reviewer; tệp tổng hợp không cho phép tái dựng riêng mọi bất đồng giữa hai lượt.

**Quyết định bàn giao: Release — Nguyễn Hải Đăng xác nhận ngày 08/12/2026.**

| Chỉ số hỗ trợ quyết định | Kết quả | Ý nghĩa và giới hạn |
|---|---|---|
| Câu QC trả lời `yes` | 8/8 = 100%; `no` = 0; `N/A` = 0 | Hoàn thành checklist, không phải accuracy nhãn 100%. Trạng thái ký kiểm chéo riêng xem từng dòng CSV. |
| Mục trong review log | 26 mục trên 20 ảnh: 16 `fixed`, 10 `confirmed`, 0 `open` | Reviewer đã chấp nhận kết quả sau sửa; 26 mục không phải 26 box sai và không dùng làm mẫu số tính tỷ lệ lỗi. |
| Phạm vi export OMS/Pose | OMS 20/20 ảnh; Pose 8/8 ảnh theo manifest | Đúng phạm vi ảnh; 8 skeleton, wa05/wa09 không gán skeleton theo quyết định scope đã xác nhận. |
| Box trẻ bật `can_review` | 8/8 = 100% | Đủ cờ review trong các box trẻ hiện có; không phải recall trẻ so với gold. |
| Lượt độc lập của Nguyễn Tuấn Hưng | OMS 5/5; Pose 3/3 | Được Nguyễn Hải Đăng xác nhận, đã tổng hợp vào bản cuối trong Git. |
| Báo cáo cá nhân hiện có | 5/5 = 100%, gồm báo cáo này | Số tệp tại checkout hiện tại. |
| Nội dung báo cáo nhóm | 4/4 mục được điền | Đã tổng hợp năm báo cáo cá nhân, QC, ca khó và lệnh chạy lại trong [báo cáo nhóm](group_report.md). |
| Tỷ lệ lỗi box `n_bad/n` và accuracy thuộc tính theo gold | Chưa có số liệu | Do Coach đối chiếu gold; không suy từ 8/8 câu QC hoặc 0 mục log mở. |

Nguyễn Hải Đăng chốt **Release** dựa trên 8/8 câu QC trả lời `yes`, 26 mục review đã được sửa hoặc xác nhận, không còn mục `open`, và bản nhãn cuối đã tổng hợp đóng góp của các thành viên. Đây là quyết định của reviewer; tỷ lệ lỗi box và accuracy thuộc tính theo gold do Coach đánh giá theo [RUBRIC.md](../../RUBRIC.md).

## Bằng chứng

| Nội dung | Tệp và vị trí đối chiếu |
|---|---|
| Vai trò E, MSSV và phạm vi từng thành viên | [TEAM.md](../../TEAM.md), mục Thành viên và Phân công ảnh |
| Quy tắc seat, tuổi, belt, scope và visibility | [docs/GUIDELINE.md](../../docs/GUIDELINE.md) |
| Phạm vi và kích thước ảnh gói ca sáng | [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl) |
| 8 câu QC và xác nhận reviewer ở mục 1, 5, 7 | [qc/qc_form.csv](../../qc/qc_form.csv); tình trạng kiểm chéo riêng xem từng dòng |
| Ca seat/belt `wa11`, tuổi trẻ `wa15`, quy tắc và xác nhận `wa03/wa05/wa09/wa17/wa20` | [qc/review_log.csv](../../qc/review_log.csv), các dòng theo tên ảnh |
| Box và thuộc tính trước/sau | [exports/before/oms.xml](../../exports/before/oms.xml), [exports/after/oms.xml](../../exports/after/oms.xml) |
| Skeleton và ảnh chưa có skeleton | [exports/before/pose.xml](../../exports/before/pose.xml), [exports/after/pose.xml](../../exports/after/pose.xml) |
| Báo cáo thành viên đã có | [Đặng Minh Quân](2A202603171_DangMinhQuan.md), [Cao Quang Linh](2A202603050_CaoQuangLinh.md), [Đặng Quốc Thái](2A202603166_DangQuocThai.md), [Nguyễn Tuấn Hưng](2A202603199_NguyenTuanHung.md) |

Mã dạng `…-b1`, `…-p1` là mã annotation theo thứ tự chuẩn hóa của checker; shape ID 6309/6317 là mã được ghi trong review log, không dùng làm khóa nối giữa task OMS và Pose.

Các báo cáo thành viên ghi kết quả checker trước đó là 0 ERROR và 8 REVIEW. Checkout hiện tại chưa có thư mục `reports/` để đối chiếu log đó; lần kiểm chuẩn bị báo cáo ngày 08/12/2026 chưa chạy lại được checker vì Python thiếu `defusedxml`. Các số lượng và đối chiếu XML ở trên được kiểm trực tiếp từ tệp; xác nhận nội dung review do Nguyễn Hải Đăng cung cấp, chưa có kết quả checker mới sau cập nhật belt.

Các lệnh cần chạy lại từ gốc repo sau khi cài dependency theo [README.md](../../README.md), dùng manifest bài làm đã có:

```text
python -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab verify-submission
```

Nếu xuất lại XML, chạy `python -m oms_lab strip-metadata` trước bước kiểm bài nộp theo [SUBMISSION.md](../../SUBMISSION.md). Chỉ hoàn tất bàn giao sau khi có xác nhận review, đủ báo cáo và kết quả tự kiểm.
