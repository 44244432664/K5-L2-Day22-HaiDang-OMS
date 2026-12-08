# Báo cáo cá nhân Day 22 OMS — Cao Quang Linh

- Họ tên: Cao Quang Linh
- MSSV: 2A202603050
- Nhóm: HaiDang — K5-L2, ca sáng `class-a`
- Vai trò: Annotator B, theo [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

Phạm vi của tôi gồm gán OMS cho năm ảnh trống `d22_wa06.jpg`–`d22_wa10.jpg` và gán pose 17 điểm trên `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.

Ở `wa13` và `wa20`, tôi phụ trách **Pose**; phần sửa box OMS thuộc Annotator C (Đặng Quốc Thái). Ngoài phần gán nhãn, tôi được giao kiểm chéo năm mục của các thành viên khác và các mục QC `2, 3, 4, 7` theo [bảng trách nhiệm](../../qc/responsibilities.csv).

## Đóng góp và kiểm chéo

Tôi tổ chức việc tạo nhãn khởi tạo, nhập kết quả lên CVAT, rà lỗi và chỉnh sửa trong phạm vi Annotator B với công cụ hỗ trợ. Khi rà nhãn, tôi chú trọng các ghế trẻ em bị bỏ sót, đồ vật bị nhận nhầm, biên box người và trạng thái visibility của keypoint. Các kết quả hiện tại vẫn cần người được phân công kiểm chéo xác nhận.

Kết quả OMS thuộc phạm vi phụ trách:

| Ảnh | Kết quả hiện tại |
|---|---|
| wa06 | Bổ sung `child_seat` S3 cho ghế trẻ em trống. |
| wa07 | Bổ sung `child_seat` S3 cho ghế trẻ em trống. |
| wa08 | Có người lớn S5, trẻ S3 và ghế trẻ S3. Trẻ có `age=child`, bật `can_review`; cần kiểm chéo pose ở vùng tay che mặt. |
| wa09 | Chỉnh box người S5 để bao phần cơ thể nhìn thấy bị model cắt; bổ sung ghế trẻ S3 trong vùng tối. Scope pose vẫn cần reviewer xác nhận. |
| wa10 | Bổ sung hai `item`: hộp ở S3 và ba lô ở S5; không lấy các lớp COCO nhận nhầm bộ phận xe làm nhãn OMS. |

Kết quả Pose thuộc phạm vi phụ trách:

| Ảnh | Kết quả hiện tại |
|---|---|
| wa08 | Hai skeleton cho trẻ S3 và người lớn S5. Đã chỉnh một số mốc và visibility; các điểm còn cần kiểm chéo độ chính xác. |
| wa09 | Chưa gán skeleton vì chưa đủ căn cứ chốt điều kiện scope; vẫn giữ box OMS và giữ ảnh trong XML Pose. |
| wa13 | Một skeleton trẻ S3; đã chỉnh mốc đầu/cổ tay và trạng thái điểm bị che. |
| wa20 | Một skeleton trẻ S5; đã chỉnh cổ tay/cổ chân và trạng thái hông bị bàn tay che. |

Một ca tiêu biểu là `wa09`: box model ban đầu chỉ bao vùng thân phía trên, bỏ phần tay và chân nhìn thấy ở phía dưới. Sau rà ảnh với hỗ trợ AI, shape 6335 được chỉnh thành `[506, 280, 959, 639]`. Việc có box người không tự động chứng minh đủ điều kiện gán pose: cần ít nhất 6/17 điểm visible và một mốc đầu visible hoặc occluded. Trường hợp này được giữ trong review log để reviewer quyết định, thay vì tạo tọa độ không đủ căn cứ.

### Phần kiểm chéo tôi được giao

| Dòng trong review log | Ảnh | Nội dung kiểm chéo |
|---|---|---|
| 2 | wa01 | Visibility các mốc đầu trong Pose. |
| 6 | wa04 | Biên box người và các mốc Pose cần tinh chỉnh. |
| 15 | wa11 | Seat của shape 6309 sau khi sửa lỗi `E_SEAT_LAYOUT`. |
| 20 | wa15 | Ghế trẻ em S5 được bổ sung. |
| 24 | wa19 | Đổi nhãn vật thể bị nhận nhầm `person` thành `item`. |

Theo [phiếu QC](../../qc/qc_form.csv), tôi còn được phân công kiểm mục **2** (đủ ghế trẻ em, phạm vi `wa11–wa20`), mục **3** (seat map, phạm vi `wa01–wa05` và `wa11–wa20`), mục **4** (age và `can_review`, cùng phạm vi mục 3), mục **7** (biên box và occluded, phạm vi `wa01–wa05`, gồm Pose `wa01/wa04`). Tôi thực hiện kiểm chéo theo phạm vi này, không tự duyệt phần nhãn mình phụ trách.

**Trạng thái kiểm chéo:** hồ sơ hiện ghi các mục được giao cho tôi là **chưa xác nhận**. Các dòng 15, 20, 24 có trạng thái xử lý `fixed`, còn dòng 2, 6 là `open`; trạng thái xử lý không đồng nghĩa tôi đã hoàn tất kiểm chéo. Tôi cần rà ảnh và cập nhật bằng chứng, xác nhận trước khi báo cáo các mục này là hoàn thành.

Lượt gán độc lập lần hai do Nguyễn Tuấn Hưng (D) phụ trách. Việc đối chiếu hai lượt, chạy checker và quyết định Release/Hold/Rework do Nguyễn Hải Đăng (E) phụ trách. Báo cáo cá nhân của tôi chỉ ghi nhận phạm vi Annotator B và phần kiểm chéo được giao.

## Bằng chứng

- [Task OMS chính](http://localhost:8080/tasks/53): ảnh wa06–wa10 nằm trong [job 53](http://localhost:8080/tasks/53/jobs/53).
- [Task Pose chính](http://localhost:8080/tasks/54): wa08, wa09, wa13, wa20 nằm trong [job 57](http://localhost:8080/tasks/54/jobs/57).
- [XML OMS hiện tại](../../exports/after/oms.xml) và [XML Pose hiện tại](../../exports/after/pose.xml): bản after nháp, chưa được reviewer nhóm chốt.
- [Review log](../../qc/review_log.csv): các dòng wa06, wa07, wa08, wa09, wa10, wa13 và wa20 ghi nhận lỗi, xử lý và những phần còn mở.
- [Báo cáo sửa nhãn](../../qc/label_fixes.md): chi tiết thay đổi, nguồn snapshot và lệnh kiểm tra.
- [Phiếu QC sơ bộ](../../qc/qc_form.csv): ghi rõ kết quả kiểm sơ bộ và phân công kiểm chéo giữa các thành viên (tôi được phân công kiểm chéo mục 2, 3, 4, 7 và các dòng `wa01`, `wa04`, `wa11`, `wa15 child_seat`, `wa19` trên [review log](../../qc/review_log.csv), đang chờ thực hiện/xác nhận); chưa thay thế xác nhận cuối của nhóm.

Kết quả checker toàn bộ bộ ảnh sau sửa là 41 box, 8 skeleton, 0 ERROR và 8 REVIEW. Đây là số liệu chung của nhóm, không phải toàn bộ đóng góp cá nhân tôi. Tám REVIEW là cờ `can_review` của trẻ; 0 ERROR chỉ xác nhận các kiểm tra cấu trúc đã chạy, không chứng minh độ chính xác thị giác hoặc tỷ lệ lỗi so với gold.

