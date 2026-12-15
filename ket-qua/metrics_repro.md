# Tái lập số liệu — Nhóm Ratdenghi

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

Các lệnh kiểm tra độ nhạy giao thức đã chạy:

```
python -m evalkit --metrics all --v1 --iou 0.25
python -m evalkit --metrics all --iou 0.25
python -m evalkit --metrics all --v1 --iou 0.4
python -m evalkit --metrics all --iou 0.4
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% (83,38%) | 0,0 điểm % | 5683 / 6816 | Khớp tuyệt đối với `student_pack/model_report.json` (`0.8338`). |
| Recall | v2 | 79,8% | 79,8% (79,78%) | 0,0 điểm % | 5438 / 6816 | Khớp tuyệt đối với `student_pack/model_report.json` (`0.7978`). Giảm 3,6 điểm % (-245 TP) so với v1. |
| Precision | v1 | 96,8% | 96,8% (96,83%) | 0,0 điểm % | 5683 / 5869 | Khớp tuyệt đối với `student_pack/model_report.json` (`0.9683`). |
| Precision | v2 | 95,9% | 95,9% (95,86%) | 0,0 điểm % | 5438 / 5673 | Khớp tuyệt đối với `student_pack/model_report.json` (`0.9586`). Giảm 1,0 điểm % (làm tròn từ -0,97 điểm %) so với v1. |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện (gộp 5 seq) | Khớp tuyệt đối. Đếm trên từng track nhãn: số lần `pred_id` của lần khớp hiện tại khác `pred_id` của lần khớp gần nhất trước đó (kể cả qua frame bị miss). |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện (gộp 5 seq) | Khớp tuyệt đối. Tăng +45 (+91,8%) so với v1. |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện (gộp 5 seq) | Khớp tuyệt đối. Đếm trên từng track nhãn có ít nhất 1 lần khớp: `(số đoạn frame liên tiếp được khớp) - 1`, rồi cộng qua tất cả track nhãn. |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện (gộp 5 seq) | Khớp tuyệt đối. Tăng +18 (+8,7%) so với v1. |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

Mọi số đo của nhóm đều khớp 100% (`chênh lệch = 0`) với phần `versions.v1.per_sequence` trong `student_pack/model_report.json`.

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

Mọi số đo của nhóm đều khớp 100% (`chênh lệch = 0`) với phần `versions.v2.per_sequence` trong `student_pack/model_report.json`.

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |

## Giao thức đã kiểm

- **Ngưỡng IoU**: `BEV IoU >= 0,3` (tính diện tích giao/hợp của đa giác xoay 2D trên mặt phẳng BEV từ `x, y, l, w, yaw`, bỏ qua `z` và `h`).
- **Cách khớp**: Khớp tham lam (greedy) 1–1 theo từng frame, ưu tiên cặp có IoU lớn nhất trước (hòa thì theo thứ tự chỉ số nhãn rồi dự đoán).
- **Có xét class không**: Không (`class-agnostic = true`), khớp chỉ dựa trên BEV IoU, không yêu cầu `labels.cls == preds.cls`.
- **Cách gộp sequence**: Cộng tử số và mẫu số (micro/pooled) qua cả 5 sequence (`sequence_01` đến `sequence_05`) rồi mới chia, thay vì lấy trung bình cộng (macro) 5 sequence.
- **Khớp công bố & phép thử độ nhạy giao thức**: Số đo mặc định của nhóm khớp hoàn toàn (chênh lệch = 0) với `model_report.json`. Các phép thử độ nhạy được thực hiện để kiểm tra tính bền vững của kết luận:

| Phép thử giao thức | v1 Recall (TP/GT) | v2 Recall (TP/GT) | Chênh lệch Recall (v2−v1) | v1 Prec | v2 Prec | v1 IDSW / Frag | v2 IDSW / Frag | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mặc định (`--iou 0.3`, class-agnostic, pooled) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% (5683/5869) | 95,9% (5438/5673) | 49 / 207 | 94 / 225 | Giao thức chuẩn; tái lập 100% số công bố. |
| `--iou 0.25` | 83,5% (5689/6816) | 79,9% (5444/6816) | −3,6 điểm % | 96,9% (5689/5869) | 96,0% (5444/5673) | 49 / 207 | 94 / 225 | Giảm ngưỡng xuống 0,25 chỉ tăng thêm 6 TP cho mỗi bản; kết luận không đổi. |
| `--iou 0.4` | 83,1% (5664/6816) | 79,5% (5422/6816) | −3,6 điểm % | 96,5% (5664/5869) | 95,6% (5422/5673) | 49 / 214 | 94 / 229 | Kết luận v2 kém hơn ~3,6 điểm % vẫn giữ nguyên. |
| `--iou 0.5` | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 điểm % | 95,4% (5598/5869) | 94,5% (5359/5673) | 48 / 221 | 92 / 233 | Siết ngưỡng IoU không làm đảo chiều kết luận giữa v1 và v2. |
| `--consecutive-idsw` (chỉ đếm đổi ID ở frame liền kề `f-1 -> f`) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% | 95,9% | 27 / 207 | 51 / 225 | Hơn một nửa IDSW ở cả 2 bản (`22/49` ở v1 và `43/94` ở v2) xảy ra sau khi bị mất dấu >= 1 frame (non-consecutive), nhưng ngay cả IDSW liền kề thì v2 vẫn gần gấp đôi v1 (`51` vs `27`). |
| Khớp xét class (`L.cls == P.cls`, `IoU >= 0.3`) | 83,1% (5665/6816) | 78,9% (5380/6816) | −4,2 điểm % | 96,5% (5665/5869) | 94,8% (5380/5673) | 29 / 207 | 78 / 223 | Khi buộc đúng class, v1 mất 18 TP còn v2 mất tới 58 TP, làm chênh lệch nới rộng từ −3,6 lên −4,2 điểm % (v2 nhầm class nhiều hơn). |
| Trung bình cộng 5 sequence (Macro-average) | 83,34% | 79,69% | −3,65 điểm % | 96,52% | 95,51% | — | — | Rất sát với pooled (83,38% và 79,78%), do độ lớn 5 sequence tương đối cân bằng (1079–1662 hộp). |

## Thống kê theo từng class (gộp 5 sequence)

Tính theo giao thức chuẩn (`IoU >= 0.3`, class-agnostic, gộp 5 sequence) để phục vụ tính Recall có trọng số theo class (cho P4) và định vị phân khúc suy giảm:

| Class | Đặc trưng kích thước trung vị (`l × w × h`, m) | `n_gt` | `tp_v1` | `recall_v1` | `tp_v2` | `recall_v2` | `delta_pp` (v2 − v1) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Class 1 | `4,42 × 1,80 × 1,55` | 4597 | 3808 | 82,8% (3808/4597) | 3787 | 82,4% (3787/4597) | −0,5 điểm % |
| Class 2 | `5,99 × 2,36 × 2,43` | 222 | 202 | 91,0% (202/222) | 202 | 91,0% (202/222) | +0,0 điểm % |
| Class 3 | `12,00 × 2,90 × 3,23` | 155 | 125 | 80,6% (125/155) | 125 | 80,6% (125/155) | +0,0 điểm % |
| Class 4 | `2,30 × 0,80 × 1,40` | 1320 | 1107 | 83,9% (1107/1320) | 1093 | 82,8% (1093/1320) | −1,1 điểm % |
| Class 5 | `0,80 × 0,80 × 1,70` | 522 | 441 | 84,5% (441/522) | 231 | 44,3% (231/522) | −40,2 điểm % |
| **Tổng cộng** | — | **6816** | **5683** | **83,4% (5683/6816)** | **5438** | **79,8% (5438/6816)** | **−3,6 điểm %** |

**Phát hiện quan trọng từ phân rã theo class:** Tuyên bố của đội mô hình (*"v2 giảm nhẹ recall nhưng ổn định hơn ở xe lớn"*) không được số liệu ủng hộ: Class 2 và Class 3 không cải thiện (+0,0 điểm % ở cả hai class), trong khi **Class 5 tụt từ 84,5% xuống 44,3% (−40,2 điểm %, mất 210/245 TP toàn tập dữ liệu)**.
