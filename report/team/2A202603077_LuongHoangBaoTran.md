# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603077
- **Họ và tên:** Lương Hoàng Bảo Trân
- **Mã nhóm và vai trò:** Mã nhóm `01` (Nhóm Ratdenghi) — P4 · Trưởng báo cáo (T6)

## Việc đã thực hiện

- **T4 · Phân loại nguyên nhân gốc & phản biện chéo (`ket-qua/triage.json`):**
  - Phân loại độc lập 8 episode mục 25–32 theo mẫu cố định của nhóm (`MDL`: 3 mục 25, 26, 32; `SNS`: 4 mục 27, 29, 30, 31; `LBL`: 1 mục 28 kèm giả thuyết phụ `SNS` và phép đo phân biệt qua camera/bản đồ), đối chiếu `v1` vs `v2`, số điểm LiDAR trong `support.csv`/`bev_points.json` và vùng mất tia theo góc phương vị.
  - Phản biện chéo 5 episode mục 33–37 của P5 (Nguyễn Thị Ngọc Mai): xác nhận giữ nguyên `5/5` nhãn (`SNS` cho 33, 34, 37; `PRC` cho 35 với bằng chứng dịch `+1` frame `IoU TB=0,75` sau `gap=21`; `MDL` cho 36) sau khi đối chiếu trực tiếp các con số gốc.
- **T6 · Tính Recall có trọng số & tổng hợp báo cáo nhóm (`report/team/group_report.md`):**
  - Viết script tính recall có trọng số bằng `evalkit` trực tiếp trên `student_pack/` với bộ trọng số ưu tiên đối tượng dễ tổn thương (`w_1=1, w_2=1, w_3=1, w_4=2, w_5=2`, dùng chung cho v1 và v2): `v1` đạt `83,52% (7231/8658)`, `v2` đạt `78,10% (6762/8658)`, giảm `−5,42 điểm %` (mức giảm nới rộng thêm `1,82 điểm %` so với recall thường `83,4% → 79,8%`, `−3,6 điểm %`), và giữ báo cáo `IDSW` riêng (`49 → 94`).
  - Tổng hợp báo cáo một trang cho đội mô hình chỉ dùng số liệu tổng hợp (`MDL=22, SNS=11, LBL=5, PRC=2` trên `40` episode; căn cứ `30` dòng `ket-qua/fixes.csv` và khuyến nghị hậu kiểm ngoài trần `30` thao tác).
- **T6 · Bảng quyết định & Slide trình bày (`ket-qua/decision.md`, `ket-qua/present.pdf`):**
  - Hoàn thiện bảng quyết định `Release / Hold / Rework` kèm số liệu và điều kiện cổng phát hành tại `ket-qua/decision.md` (`Mô hình v2`: Rework; `Bộ nhãn sequence_01–05`: Rework; `Quy trình đồng bộ sequence_03`: Hold/Rework; `Cảm biến LiDAR / vùng mù`: Hold).
  - Tạo bộ 5 slide trình bày `ket-qua/present.pdf` (16:9, chỉ dùng biểu đồ và bảng số liệu tổng hợp) và kiểm tra trực quan từng trang.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:**
  - Chạy `p4_weighted_recall.py` dùng hàm khớp chuẩn của `evalkit` (`BEV IoU >= 0,3`, class-agnostic, pooled) để đối chiếu lại toàn bộ tử số/mẫu số từng class (`Class 1–5`) và tổng hợp (`5683/6816` cho v1, `5438/6816` cho v2, `IDSW 49 → 94`), khớp 100% với `ket-qua/metrics_repro.md` và `ket-qua/slices.md`, đồng thời kiểm tra chéo tổng phân loại `40/40` trong `ket-qua/triage.json` (`22+11+5+2=40`) và `30/30` dòng hợp lệ trong `ket-qua/fixes.csv`.
  - Xuất ảnh preview cả 5 trang của `ket-qua/present.pdf` và rà soát trực quan để sửa toàn bộ lỗi xuống dòng/chồng chữ trước khi chốt bản cuối.
- **Điều đã học:**
  - Không được quy phần tỉ lệ đóng góp của từng nguyên nhân vào mức giảm recall toàn tập (`83,4% → 79,8%`, `−245 TP`) trực tiếp từ tỉ lệ phân loại của mẫu `40` episode (`22/40 MDL`, `11/40 SNS`, `5/40 LBL`, `2/40 PRC`), vì mẫu `40` được rút ưu tiên theo các episode lỗi của riêng `v2` (`1009` episode). Phải kết hợp với bảng cắt lát đối chiếu cùng `6816` hộp nhãn giữa hai phiên bản — qua đó thấy rõ `Class 5` có `>= 8 điểm LiDAR` tự thân tụt `−45,4 điểm %` (`94,5% → 49,1%`, mất `208/245 TP`), chứng minh suy giảm recall là thoái lui đặc hiệu của `v2` trên người đi bộ chứ không phải do lỗi nhãn trải đều.
