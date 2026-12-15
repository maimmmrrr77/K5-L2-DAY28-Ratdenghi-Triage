# Báo cáo cá nhân · Day 28

- **MSSV**: [Điền MSSV trước khi commit và đổi tên file thành `<MSSV>_NguyenThiNgocMai.md`]
- **Họ và tên**: Nguyễn Thị Ngọc Mai
- **Mã nhóm và vai trò**: Mã nhóm `01` (Nhóm **Ratdenghi**) — **P5 · Điều phối** (T1–T7)

## Việc đã thực hiện

- **Chặng T1 (Khởi tạo & Điều phối phân công)**: Giải nén gói dữ liệu `student_pack/` ngoài Git, kiểm tra môi trường bằng `python check_setup.py` (kết quả: `Sẵn sàng.`), chốt tên nhóm `Ratdenghi` và mã nhóm `01`, hoàn thiện bảng phân công và mốc tiến độ trong `TEAM.md`.
- **Chặng T4 (Phân loại & Phản biện chéo)**:
  - Phân loại độc lập 8 episode mục 33–40 (mã nhóm `01`) trong `ket-qua/triage.json` dựa trên dữ liệu LiDAR 3D/BEV, đối chiếu `v1` vs `v2`, `ego.json` gap và hình học nhãn (kết quả 8 mục: `4 SNS`, `3 MDL`, `1 PRC`).
  - Phản biện chéo 5 episode mục 1–5 của P1 (Lê Trung Sang), đối chiếu trực tiếp với `sample40_details.json` và `student_pack/` (`labels.csv`, `support.csv`, `bev_points.json`), xác nhận cả 5 phân loại (`4 MDL`, `1 LBL`) và góp ý chỉnh chi tiết nhất quán số liệu cho mục 3 (`active_eps=[9, 11]`) cũng như bổ sung ngữ cảnh vùng mù LiDAR `[0°, 120°]` ở `sequence_04` cho mục 5.
- **Chặng T5–T7 (Kiểm soát nộp bài, bảo mật & tag)**:
  - Đối chiếu đủ danh sách tệp nộp T1–T6 theo `SUBMISSION.md` (`TEAM.md`, `ket-qua/metrics_repro.md`, `ket-qua/slices.md`, `ket-qua/sample40.json`, `ket-qua/triage.json`, `ket-qua/fixes.csv`, `ket-qua/decision.md`, `ket-qua/present.pdf`, `report/team/group_report.md` và báo cáo cá nhân trong `report/team/`).
  - Kiểm tra tuân thủ `RULES.md`: không để lộ dữ liệu thô, giữ `student_pack/` và các bản xuất tạm ngoài Git.
  - Chuẩn bị checklist và lệnh gắn tag `fixes-d28` (mốc phút 110 cho `ket-qua/fixes.csv`) và `nop-d28` (mốc phút 135 cho hồ sơ cuối).

## Kiểm chứng và điều đã học

- **Kết quả và cách kiểm**:
  - Kiểm tra đồng bộ bộ dữ liệu nhóm `01`: `ket-qua/sample40.json` (`n_episodes_total=1009`, `sample=40` mục), `ket-qua/triage.json` đủ `40/40` mục (`MDL=22`, `SNS=11`, `LBL=5`, `PRC=2`), `ket-qua/fixes.csv` đúng `30/30` thao tác hợp lệ (`op, seq, track, a1, a2, a3, a4`).
  - Kiểm sạch `git status --short` trước khi điều phối thành viên commit/push: chỉ các tệp hồ sơ hợp lệ xuất hiện, `student_pack/` không bị theo dõi trong Git.
- **Điều đã học**: Không thể gán nguyên nhân gốc hàng loạt theo nhãn `type` hay cờ đơn lẻ như `near_gap` hoặc `co_eps`. Khi kiểm trực tiếp tọa độ góc phương vị trên `bev_points.json` và `support.csv`, các vụ `miss` có `n_points=0` và `co_eps` cao ở `sequence_04` (`f=10–24`, góc `[0°, 120°]`), `sequence_03` (`f=38–50`, góc `[-180°, -60°]`) và `sequence_05` (`f=38–52`, góc `[60°, 180°]`) thực chất là vùng mù LiDAR (`SNS`, toàn vùng chỉ còn `0–12` điểm/frame thay vì `542–1022` điểm), khác hẳn với `PRC` dịch chuyển 1 khung sau gap (`03-miss-L1267-22`, IoU dịch `+1` frame đạt `0.862/0.844/0.550`) hay `MDL` bỏ sót cặp người đi bộ gần nhau (`03-miss-L1126-5`, `01-miss-L1242-22`).
