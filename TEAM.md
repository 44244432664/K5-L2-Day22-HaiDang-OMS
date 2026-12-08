# Nhóm Day 22 OMS

## Thông tin nhóm

- Tên nhóm: HaiDang
- Level và ca: K5-L2, ca sáng (class-a, tiền tố ảnh `d22_wa`)
- Mã gói đề: class-a-student
- URL fork: https://github.com/44244432664/K5-L2-Day22-HaiDang-OMS

## Thành viên

| STT | Họ tên | MSSV | Vai trò và phần việc |
|---:|---|---|---|
| 1 | Đặng Minh Quân | 2A202603171 | Annotator A. Gán OMS ảnh trống `wa01`–`wa05`; gán pose `wa01`, `wa03`, `wa04`, `wa05` |
| 2 | Cao Quang Linh | 2A202603050 | Annotator B. Gán OMS ảnh trống `wa06`–`wa10`; gán pose `wa08`, `wa09`, `wa13`, `wa20` |
| 3 | Nguyễn Hải Đăng | 2A202603190 | Trưởng nhóm / Reviewer (E). Chọn seat map, lập phiếu QC, chạy checker và quyết định Release/Hold/Rework; kiểm danh sách, báo cáo và tag trước khi nộp |
| 4 | Đặng Quốc Thái | 2A202603166 | Annotator C. Sửa OMS từ prelabel nhiễu `wa11`, `wa12`, `wa14`–`wa19`; sửa box `wa13`, `wa20` |
| 5 | Nguyễn Tuấn Hưng | 2A202603199 | Annotator D. Gán độc lập lần hai: OMS `wa08`, `wa11`, `wa13`, `wa15`, `wa17`; pose `wa08`, `wa13`, `wa20`; bàn giao bản cho reviewer E đối chiếu |

## Phân công ảnh

- **OMS lần đầu (ảnh trống, prelabel=none):** A → `wa01`–`wa05`; B → `wa06`–`wa10`.
- **OMS sửa từ noisy prelabel:** C → `wa11`, `wa12`, `wa14`–`wa19`; `wa13`, `wa20` sửa box rồi gán pose.
- **Pose (8 ảnh `pose_required=true`):** A → `wa01`, `wa03`, `wa04`, `wa05`; B → `wa08`, `wa09`, `wa13`, `wa20`.
- **Gán độc lập lần hai:** D → OMS `wa08`, `wa11`, `wa13`, `wa15`, `wa17`; pose `wa08`, `wa13`, `wa20`. Reviewer E đối chiếu hai bản và chốt vào `exports/after/`.

Giữ các cột của bảng để lệnh tự kiểm đối chiếu MSSV. Mỗi thành viên nộp một [báo cáo cá nhân](report/team/MSSV_HoTen.md). Trưởng nhóm kiểm danh sách thành viên, báo cáo và tag trước khi nộp.
