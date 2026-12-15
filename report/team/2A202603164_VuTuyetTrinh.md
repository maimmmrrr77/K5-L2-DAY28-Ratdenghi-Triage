# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603164
- **Họ và tên:** Vũ Tuyết Trinh
- **Mã nhóm và vai trò:** Mã nhóm 01 (Nhóm Ratdenghi) — P2 · Trưởng phân loại (T4)

## Việc đã thực hiện

- **Chặng T4 · Lấy mẫu cố định và trích xuất dữ liệu chẩn đoán cho mã nhóm `01`:** Chạy `python -m evalkit --sample 01` để sinh danh sách 40 episode đại diện trên tổng 1009 episode của phiên bản `v2` (ngưỡng IoU `0,3`), đồng thời đối chiếu chéo theo thuật toán hash FNV-1a với `student_pack/triage_data.js` (khớp 100% cả tập hợp lẫn thứ tự 40/40 episode: 16 `id`, 15 `miss`, 6 `size`, 1 `cls`, 1 `fp`, 1 `yaw` phân bổ trên 5 sequence) → [sample40.json](../../ket-qua/sample40.json).
- **Chặng T4 · Phân loại nguyên nhân gốc 8 episode (mục 9–16):** Đánh giá độc lập từng episode dựa trên so sánh `v1` vs `v2`, số điểm LiDAR `n_points`, khoảng cách, độ ổn định hình học nhãn, đồng thời kiểm tra dấu hiệu dịch khung và khoảng đứt `ego.json` (`near_gap`, mật độ lỗi đồng thời); kết quả 7 `MDL` và 1 `PRC` (có nêu cả giả thuyết phụ và phép đo phân biệt ở các ca giáp ranh).
- **Phản biện chéo và hợp nhất kết quả toàn nhóm (40/40 episode):**
  - Phản biện chéo 5 episode mục 17–21 do P3 (Tiến) phân loại; xác nhận đồng thuận 5/5 nhãn nguyên nhân gốc (`MDL`, `SNS`, `LBL`, `MDL`, `SNS`) và đề xuất làm rõ một số chi tiết số liệu đối chiếu.
  - Tổng hợp các chỉnh sửa sau phản biện của cả 5 thành viên (P1–P5), hợp nhất đúng thứ tự của `sample40.json`, kiểm tra hợp lệ toàn bộ cấu trúc và bằng chứng số cho 40/40 episode → [triage.json](../../ket-qua/triage.json).

## Kiểm chứng và điều đã học

- **Kết quả kiểm chứng tổng hợp:** Đã kiểm tra tự động file hợp nhất `ket-qua/triage.json`: đủ `40/40` episode khớp chính xác thứ tự `sample40.json`, 0 trùng lặp, 0 thiếu sót, `40/40` mục đều có nhãn hợp lệ và bằng chứng định lượng cụ thể. Cơ cấu nguyên nhân gốc trên toàn mẫu 40 episode gồm: **`MDL` 22 (55,0%)**, **`SNS` 11 (27,5%)**, **`LBL` 5 (12,5%)**, **`PRC` 2 (5,0%)**.
- **Cách kiểm chứng:** Với mỗi episode, đối chiếu chéo ít nhất ba tín hiệu tổng hợp: (1) hành vi `v1` so với `v2` trên cùng track và khung hình, (2) mật độ điểm hỗ trợ LiDAR và vùng mù cảm biến theo góc quét, (3) sự hiện diện của khoảng đứt thời gian/pose (`ego.json` gap) và hiệu ứng dịch khung `t ± 1`.
- **Điều đã học:** Không thể gán nguyên nhân hàng loạt theo loại lỗi bề mặt (`type`). Trên cùng nhóm `16` episode `id`, nguyên nhân phân tán qua cả bốn nhóm (`MDL` 10, `SNS` 3, `LBL` 2, `PRC` 1): có ca `v1` bám sạch 0 đổi ID nên là `MDL`, nhưng cũng có ca cả `v1` lẫn `v2` đồng loạt gãy ngay tại `ego.json` gap (`PRC`), mất vùng tia LiDAR (`SNS`) hoặc trùng/nhảy nhãn gốc (`LBL`). Tương tự ở `15` episode `miss` (`SNS` 8, `MDL` 5, `LBL` 1, `PRC` 1) và `6` episode `size` (`MDL` 4, `LBL` 2), việc tách rõ lỗi do dữ liệu/cảm biến/tiền xử lý trước khi kết luận lỗi mô hình giúp tránh đổ lỗi sai cho bộ phát hiện hoặc theo dõi.
