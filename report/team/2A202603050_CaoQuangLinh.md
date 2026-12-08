# Báo cáo cá nhân Day 22 OMS — Cao Quang Linh

- Họ tên: Cao Quang Linh
- MSSV: 2A202603050
- Nhóm: HaiDang — K5-L2, ca sáng `class-a`
- Vai trò: Annotator B, theo [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

Phạm vi của tôi gồm gán OMS cho năm ảnh trống `d22_wa06.jpg`–`d22_wa10.jpg` và gán pose 17 điểm trên `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.

Ở `wa13` và `wa20`, tôi phụ trách **Pose**; phần sửa box OMS thuộc Annotator C (Đặng Quốc Thái). Ngoài phần gán nhãn, tôi được giao kiểm chéo năm mục của các thành viên khác và các mục QC `2, 3, 4, 7` theo [phiếu QC](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv).

## Đóng góp và kiểm chéo

Tôi tổ chức việc tạo nhãn khởi tạo, nhập kết quả lên CVAT, rà lỗi và chỉnh sửa trong phạm vi Annotator B với công cụ hỗ trợ. Khi rà nhãn, tôi chú trọng các ghế trẻ em bị bỏ sót, đồ vật bị nhận nhầm, biên box người và trạng thái visibility của keypoint. Nguyễn Hải Đăng đã xác nhận các kết quả sau sửa ngày 08/12/2026; tình trạng xác nhận riêng của từng người kiểm chéo được giữ trong hồ sơ QC.

Kết quả OMS thuộc phạm vi phụ trách:

| Ảnh | Kết quả hiện tại |
|---|---|
| wa06 | Bổ sung `child_seat` S3 cho ghế trẻ em trống. |
| wa07 | Bổ sung `child_seat` S3 cho ghế trẻ em trống. |
| wa08 | Có người lớn S5, trẻ S3 và ghế trẻ S3. Trẻ có `age=child`, bật `can_review`; reviewer đã xác nhận kết quả pose sau sửa ở vùng tay che mặt. |
| wa09 | Chỉnh box người S5 để bao phần cơ thể nhìn thấy bị nhãn khởi tạo cắt; bổ sung ghế trẻ S3 trong vùng tối. Reviewer đã chấp nhận không gán skeleton theo căn cứ scope ghi trong log. |
| wa10 | Bổ sung hai `item`: hộp ở S3 và ba lô ở S5; không lấy các lớp COCO nhận nhầm bộ phận xe làm nhãn OMS. |

Kết quả Pose thuộc phạm vi phụ trách:

| Ảnh | Kết quả hiện tại |
|---|---|
| wa08 | Hai skeleton cho trẻ S3 và người lớn S5. Đã chỉnh một số mốc và visibility; reviewer đã xác nhận kết quả sau sửa. |
| wa09 | Không gán skeleton vì chưa đủ căn cứ xác nhận scope; reviewer đã chấp nhận, vẫn giữ box OMS và giữ ảnh trong XML Pose. |
| wa13 | Một skeleton trẻ S3; đã chỉnh mốc đầu/cổ tay và trạng thái điểm bị che. |
| wa20 | Một skeleton trẻ S5; đã chỉnh cổ tay/cổ chân và trạng thái hông bị bàn tay che. |

Một ca tiêu biểu là `wa09`: box khởi tạo ban đầu chỉ bao vùng thân phía trên, bỏ phần tay và chân nhìn thấy ở phía dưới. Sau rà ảnh với sự hỗ trợ, shape 6335 được chỉnh thành `[506, 280, 959, 639]`. Việc có box người không tự động chứng minh đủ điều kiện gán pose: cần ít nhất 6/17 điểm visible và một mốc đầu visible hoặc occluded. Reviewer đã xác nhận kết quả sau sửa và chấp nhận không gán skeleton khi chưa đủ căn cứ.

### Phần kiểm chéo tôi được giao

| Ảnh trong review log | Nội dung kiểm chéo |
|---|---|
| wa01 | Visibility các mốc đầu trong Pose. |
| wa04 | Biên box người và các mốc Pose cần tinh chỉnh. |
| wa11 | Seat của shape 6309 sau khi sửa lỗi `E_SEAT_LAYOUT`. |
| wa15 | Ghế trẻ em S5 được bổ sung. |
| wa19 | Đổi nhãn vật thể bị nhận nhầm `person` thành `item`. |

Theo [phiếu QC](../../qc/qc_form.csv), tôi còn được phân công kiểm mục **2** (đủ ghế trẻ em, phạm vi `wa11–wa20`), mục **3** (seat map, phạm vi `wa01–wa05` và `wa11–wa20`), mục **4** (age và `can_review`, cùng phạm vi mục 3), mục **7** (biên box và occluded, phạm vi `wa01–wa05`, gồm Pose `wa01/wa04`). Tôi thực hiện kiểm chéo theo phạm vi này, không tự duyệt phần nhãn mình phụ trách.

**Trạng thái review:** Nguyễn Hải Đăng đã xác nhận kết quả sau sửa. Các mục `wa11` (seat), `wa15` (child_seat), `wa19` (item) có trạng thái `fixed`; các mục Pose `wa01` và box/Pose `wa04` có trạng thái `confirmed`, không còn `open`. Đây là xác nhận của reviewer; không tự thay thế xác nhận riêng của từng thành viên về lượt kiểm chéo.

Lượt gán độc lập lần hai do Nguyễn Tuấn Hưng (D) phụ trách, đã được Nguyễn Hải Đăng xác nhận hoàn thành OMS 5/5 ảnh và Pose 3/3 ảnh. Bản cuối đã tổng hợp phần gán nhãn và sửa của các thành viên. Reviewer Nguyễn Hải Đăng chốt **Release**, căn cứ 8/8 câu QC trả lời `yes`, 26 mục review đã sửa hoặc xác nhận, không còn `open`. Báo cáo cá nhân của tôi ghi nhận phạm vi Annotator B và phần kiểm chéo được giao.

## Bằng chứng

- [Task OMS chính](http://localhost:8080/tasks/53): ảnh wa06–wa10 nằm trong [job 53](http://localhost:8080/tasks/53/jobs/53).
- [Task Pose chính](http://localhost:8080/tasks/54): wa08, wa09, wa13, wa20 nằm trong [job 57](http://localhost:8080/tasks/54/jobs/57).
- [XML OMS hiện tại](../../exports/after/oms.xml) và [XML Pose hiện tại](../../exports/after/pose.xml): bản cuối được reviewer xác nhận; hai person ở wa11 đã được đổi belt thành `not_fastened`, trẻ S5 ở wa20 giữ `not_fastened` theo quy tắc áp dụng cả trẻ em.
- [Review log](../../qc/review_log.csv): các dòng wa06, wa07, wa08, wa09, wa10, wa13 và wa20 ghi nhận lỗi, xử lý và xác nhận sau sửa.
- [Báo cáo reviewer](2A202603190_NguyenHaiDang.md): quy tắc ca khó, số liệu QC, quyết định Release và lệnh kiểm tra.
- [Phiếu QC](../../qc/qc_form.csv): 8/8 câu trả lời `yes`, kèm bằng chứng và phân công kiểm chéo mục 2, 3, 4, 7; tình trạng xác nhận riêng của thành viên xem từng dòng.

Kết quả checker được ghi nhận trước đó cho toàn bộ bộ ảnh là 41 box, 8 skeleton, 0 ERROR và 8 REVIEW. Đây là số liệu chung của nhóm, không phải toàn bộ đóng góp cá nhân tôi. Tám REVIEW là cờ `can_review` của trẻ; 0 ERROR chỉ xác nhận các kiểm tra cấu trúc đã chạy, không chứng minh độ chính xác thị giác hoặc tỷ lệ lỗi so với gold. Kiểm tra cuối ngày 08/12/2026 sau cập nhật belt wa11: cả before/after có 20 ảnh, 41 box, 8 skeleton, 0 ERROR và 8 REVIEW; `strip-metadata` không sửa XML nào, `verify-submission` đạt. Log giữ local tại `reports/before/`, `reports/after/`, `reports/compare/`; accuracy thuộc tính và tỷ lệ lỗi box theo gold do Coach đánh giá.

