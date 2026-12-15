# Báo cáo gửi đội mô hình — Nhóm Ratdenghi (`Mã nhóm: 01`)

*Tài liệu chỉ dùng số liệu tổng hợp trên 5 sequence (`n_gt = 6816`, `BEV IoU >= 0,3`, class-agnostic, pooled).*

## Kết luận ngắn (2 câu)

Chúng tôi tái lập khớp 100% số công bố (`Recall: 83,4% → 79,8%`, `IDSW: 49 → 94`), nhưng **bác bỏ nhận định của đội mô hình** rằng suy giảm trải đều do lỗi nhãn và v2 ổn định hơn ở xe lớn (`Class 2/3` giữ nguyên `+0,0 điểm %`). Phân tích cắt lát và phân loại `40` episode lỗi chứng minh suy giảm recall chủ yếu là **thoái lui đặc hiệu của mô hình v2 trên `Class 5`** (`−40,2 điểm %`, mất `210/245 TP`), trong khi lỗi nhãn/cảm biến/quy trình giải thích phần nền thấp chung ở cả hai bản.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp `v1 = 83,4% [83,38%] (5683/6816)`, `v2 = 79,8% [79,78%] (5438/6816)`. Chênh lệch `= −3,6 điểm % [−3,59 điểm %]` (`−245 TP`; Precision `96,8% → 95,9%`; Frag `207 → 225`). Thử độ nhạy `--iou 0.25/0.4/0.5` và macro-average đều giữ nguyên chênh lệch `−3,5` đến `−3,6 điểm %`; khi buộc đúng class (`L.cls == P.cls`), chênh lệch nới rộng lên `−4,2 điểm %` (`83,1% → 78,9%`).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số | Tỉ lệ trong mẫu |
| --- | --- | --- | --- |
| **MDL** (Mô hình) | **22** | 40 | 55,0% |
| **SNS** (Cảm biến) | **11** | 40 | 27,5% |
| **LBL** (Nhãn) | **5** | 40 | 12,5% |
| **PRC** (Quy trình) | **2** | 40 | 5,0% |

**Giới hạn quy phần chênh lệch:** **Chưa đủ chứng cứ để quy trực tiếp tỉ lệ phần trăm mức giảm recall v1→v2 cho từng nguyên nhân từ riêng mẫu 40 episode**, vì mẫu này được rút ưu tiên theo các loại lỗi của **v2** (`1009` episode) chứ không lấy mẫu ngẫu nhiên trên tập ghép cặp từng hộp v1–v2. Tuy nhiên, đối chiếu cùng `6816` hộp nhãn giữa hai bản qua cắt lát cho thấy: ở `Class 5` có `>= 8 điểm LiDAR`, recall tụt `−45,4 điểm %` (`94,5% [433/458] → 49,1% [225/458]`, riêng lát này mất `208/245 TP`, tức `84,9%` tổng lượng TP suy giảm), còn `Class 1–4` có `>= 8 điểm` gần như không đổi (`94,6% [5177/5470] → 94,0% [5142/5470]`, `−0,6 điểm %`). Ở chiều ngược lại, các hộp `< 8 điểm LiDAR` thất bại tương đương ở cả hai bản (`v1: 8,2% [73/888]`, `v2: 8,0% [71/888]`).

## Căn cứ sửa nhãn (`ket-qua/fixes.csv`)

Toàn bộ `30/30` dòng (`0` lỗi kiểm định, `0` dùng `predictions*.csv`) được lập thuần từ `labels.csv`, `support.csv (src=label)`, `ego.json`, `bev_points.json`, phủ cả `5` sequence và `6` phép sửa (`delete_label: 9`, `set_class: 7`, `set_yaw: 6`, `set_size: 3`, `merge: 3`, `split: 2`):
- **Phóng đại kích thước (`set_size`, dòng 1–2, 18):** Sửa `3` track có hộp phồng vượt cụm LiDAR thực (dòng `1`: cụm dài `3,61 m` nhưng hộp phồng `5,29–6,00 m`; dòng `2`: cụm `4,20–4,50×1,50 m` nhưng hộp `5,68–6,36×2,25–2,38 m`; dòng `18`: `f46` nhảy rộng `4,64 m` với `max_area_jump=22,00 m²` so với cụm `2,52–2,72 m`).
- **Hộp trùng lặp & nhảy track (`delete_label`, `merge`, `split`, dòng 3–6, 10–11, 14, 17, 21–23, 25–27):** Xóa `8` đoạn hộp đè trùng `IoU 0,72–0,99` lên track thật và `1` nhãn ma xuyên tia (dòng `27`: `0/0/0/0/0` điểm ở `19,8 m`, `behind_n=3`); gộp `3` cặp đứt quãng `gap=2` frame có sai lệch vị trí bù ego `0,02–0,63 m` và yaw `0,3°–3,6°`; tách `2` track nhảy ngang `~14 m` (dòng `22`) và giật lùi `8,4 m` đổi sang xe khác (dòng `26`).
- **Sai class & lật yaw 180° (`set_class`, `set_yaw`, dòng 7–9, 12–13, 15–16, 19–20, 24, 28–30):** Sửa `7` track lệch class (đối chiếu `lwh` và kích thước cụm điểm LiDAR, gồm cả lỗi nhãn số ít `1–2` frame như dòng `7, 9, 19`) và `6` frame lật yaw `165,7°–179,9°` giữa hai frame liền kề (lệch `177,6°–179,7°` so với hướng chạy).
- **Khuyến nghị ngoài trần 30 dòng / thiếu lệnh `insert_label`:** Ghi nhận `1` frame trống tạm sau xóa trùng (`sequence_01 f47`), giữ nguyên `6` track `0` điểm sau tường chắn (`56–102` điểm chắn phía trước, chưa đủ chứng cứ LiDAR để xóa nếu chưa xem camera), và đề xuất vòng làm sạch tiếp theo cho các lỗi trùng lặp/sai class/lật yaw đơn lẻ còn dư. *Chất lượng nhãn khôi phục sẽ cập nhật khi coach trả kết quả chấm `fixes.csv`.*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (Suy giảm Class 5 & IDSW ở v2) | Class 5 tụt `84,5% → 44,3%` (`−40,2 điểm %`, `−210 TP`; ở `>= 8 điểm`: `94,5% → 49,1%`); chiếm `22/40` episode mẫu (`10/16` episode `id`, `5` `miss`, `4` `size`, `1` `cls`, `1` `yaw`, `1` `fp`). `IDSW` tăng `49 → 94` (`+91,8%`). | **Rework v2:** kiểm tra ngưỡng tin cậy/NMS cho người đi bộ (`Class 5`), bộ liên kết tracker (`IDSW` liên tiếp `27 → 51`) và hồi quy kích thước xe lớn (`Class 3`). | **Cao (P0)** |
| 2 | **SNS** (Vùng mất tia LiDAR & thưa điểm) | `< 8 điểm` có recall chỉ `8,2%` (v1) / `8,0%` (v2) trên `888` hộp (`649` hộp `0` điểm); chiếm `11/40` episode mẫu. Phát hiện vùng mù `0` điểm kéo dài `15` frame ở `sequence_01` (`f40–54`), `sequence_04` (`f10–24`, `+15°..+105°`), `sequence_05` (`f38–52`, `+60°..+165°`) và `sequence_03` (`f38–50`, `−180°..−60°`). | Kiểm tra phần cứng/calibration LiDAR tại các vùng góc khuất và tách riêng benchmark đánh giá cho hộp `< 8 điểm` (hoặc đồng bộ tiêu chí gán nhãn vùng mù với đội dữ liệu). | **Cao (P1)** |
| 3 | **LBL** (Lỗi bộ nhãn) | `5/40` episode mẫu + hàng chục track lỗi quét toàn tập: hộp trùng lặp (`IoU > 0,9`), nhảy kích thước (`lab_size_jump` tới `22,0 m²`), lật yaw `180°`, sai `cls=2` cho `cls=1/3`, nhãn ma `0` điểm. | Áp dụng `fixes.csv` (`30` dòng), chạy vòng QA tự động (kiểm trùng IoU, nhảy kích thước/yaw, tương thích `lwh–cls`, cụm `0` điểm) cho toàn bộ 5 sequence trước khi retrain/eval v2. | **Trung bình–Cao (P1)** |
| 4 | **PRC** (Khoảng đứt `ego.json` / lệch frame) | `2/40` episode mẫu tại `sequence_03` ngay sau `gap=21` (`dt=2000 ms`, `T[21]=null`): burst lỗi vọt từ `7` lên `67/52/35` episode/frame ở `f22–24` (TB seq `6,0`), cả v1 lẫn v2 cùng trượt tại `t` nhưng khớp `f+1` (`IoU TB=0,75`). | Sửa pipeline đồng bộ timestamp/ego sau khoảng đứt dữ liệu (`dt > 1000 ms`) ở `sequence_03` (`f21`) và bổ sung kiểm tra dịch khung `±1` vào CI đánh giá. | **Trung bình (P2)** |

## Recall có trọng số theo class

Chọn bộ trọng số ưu tiên an toàn đối tượng dễ tổn thương (xe hai bánh `Class 4` và người đi bộ `Class 5`): `w_1 = 1, w_2 = 1, w_3 = 1, w_4 = 2, w_5 = 2` (dùng chung cho v1 và v2). Tổng trọng số mọi hộp nhãn: `Σ(w_c × GT_c) = 4597 + 222 + 155 + 2×1320 + 2×522 = 8658`.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | **83,52%** (`83,5%`) |
| v2 | 6762 | 8658 | **78,10%** (`78,1%`) |

Khi đặt trọng số `×2` cho `Class 4–5`, mức suy giảm `v1 → v2` nới rộng từ `−3,6 điểm %` (recall thường: `83,4% → 79,8%`) lên **`−5,42 điểm %`** (`−5,4 điểm %`), phản ánh rủi ro an toàn cao hơn trên nhóm người đi bộ. **IDSW (báo cáo riêng):** tăng từ `49` (v1) lên `94` (v2) (`+45` sự kiện, `+91,8%`; riêng IDSW liền kề tăng `27 → 51`).

## Quyết định: **Rework** — điều kiện: chặn phát hành v2 cho tới khi khắc phục suy giảm `Class 5`, giảm `IDSW`, làm sạch nhãn và tách vùng mất tia cảm biến / sửa lỗi đồng bộ sau gap.

Chi tiết trong `ket-qua/decision.md`.
