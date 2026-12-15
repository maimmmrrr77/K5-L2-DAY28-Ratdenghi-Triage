# Báo cáo cá nhân · Day 28

- **MSSV:** `2A202603120`
- **Họ và tên:** Nguyễn Anh Tiến
- **Mã nhóm và vai trò:** Mã nhóm `01` (Nhóm Ratdenghi) — P3 · Trưởng sửa nhãn (T5)

## Việc đã thực hiện

- **Chặng T4 · Phân loại 8 episode (mục 17–24) và phản biện chéo (mục 25–29):**
  - Phân tích số liệu `n_points`, `dist`, `IoU`, độ lệch hướng chuyển động, `ego.json` và đối chiếu `v1` với `v2` cho 8 episode mục 17–24 trong mẫu 40 episode cố định theo mã nhóm `01` (kết quả hợp nhất vào `ket-qua/triage.json`, gồm `3` `MDL`, `3` `SNS`, `2` `LBL`).
  - Thực hiện phản biện chéo 5 episode mục 25–29 của P4 (Lương Hoàng Bảo Trân): đồng ý `5/5` nhãn nguyên nhân gốc (`2` `MDL`, `2` `SNS`, `1` `LBL` kèm giả thuyết phân biệt) và đối chiếu lại số điểm LiDAR, góc phương vị vùng mất tia cũng như vật cản phía trước.
- **Chặng T5 · Kiểm toán LiDAR độc lập và lập tệp sửa nhãn (`ket-qua/fixes.csv`):**
  - Viết script kiểm toán trên toàn bộ 5 sequence chỉ sử dụng dữ liệu nhãn và LiDAR (`labels.csv`, `support.csv` với `src=label`, `ego.json`, `bev_points.json`), tuyệt đối không dùng `predictions.csv` hay `predictions_v1.csv` để chọn đích hay tham số sửa.
  - Chọn lọc đúng trần `30` thao tác có căn cứ LiDAR/động học chắc chắn nhất vào `ket-qua/fixes.csv` (phủ cả 5 sequence và cả 6 phép sửa: `9` `delete_label`, `7` `set_class`, `6` `set_yaw`, `3` `set_size`, `3` `merge`, `2` `split`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm định toàn bộ `ket-qua/fixes.csv` bằng trình kiểm quy tắc viết theo đúng hàm `checkFixRows()` trong `error_triage.html` (dòng 620–719), mô phỏng tuần tự biến đổi tập track theo từng dòng: đạt `30/30` dòng hợp lệ (`0` lỗi), kiểm tra đúng thứ tự phụ thuộc (`set_yaw` trước `merge` và tạo ID sau tách `30022`, `30026`).
- **Điều đã học:** Việc kiểm toán độc lập trên điểm LiDAR giúp phân biệt rạch ròi ba tình huống dễ nhầm lẫn: (1) lỗi nhãn thực sự (hộp trùng lặp, hộp nhảy ngang giữa hai làn, hộp phồng kích thước vượt cụm điểm, hay nhãn ma `0` điểm có tia LiDAR xuyên ra phía sau); (2) vùng mất tia cảm biến theo góc phương vị (`0` điểm đồng loạt dù ở cự ly gần, ảnh hưởng cả `v1` và `v2`); và (3) trường hợp `0` điểm nằm sau tường chắn (không có tia xuyên qua phía sau) cần giữ nguyên vì chưa đủ bằng chứng loại trừ xe bị che khuất hoàn toàn, tránh sửa nhãn chạy theo dự đoán của `v2`.
