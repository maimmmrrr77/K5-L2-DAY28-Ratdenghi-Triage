# Cắt lát — Nhóm Ratdenghi

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `81,2% (1350/1662)`. Lát có mẫu số dưới 30 được ghi rõ là `(ít mẫu)`. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2 trên cả 5 sequence (`n_gt = 6816`, không có hộp nhãn nào thiếu trong `support.csv`). Một hộp nhãn được tính vào tử số khi `lab_match >= 0` theo giao thức chuẩn (`BEV IoU >= 0,3`, class-agnostic).

## Bảng tổng hợp các lát (gộp 5 sequence)

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch (v2 − v1) | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| **Khoảng cách 0–10 m** | `np.hypot(x, y) < 10` (m) | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % | Cao ở cả hai bản; chỉ mất thêm 6 hộp ở v2. |
| Khoảng cách 10–20 m | `10 <= dist < 20` (m) | 89,2% (1044/1171) | 80,8% (946/1171) | −8,4 điểm % | Giảm mạnh nhất theo cự ly (−98 TP), chủ yếu do Class 5 tụt từ 91,5% (108/118) xuống 18,6% (22/118). |
| Khoảng cách 20–30 m | `20 <= dist < 30` (m) | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 điểm % | Giảm −73 TP; trong đó 69 TP thuộc Class 5 (90,7% [88/97] xuống 19,6% [19/97]). |
| Khoảng cách 30–45 m | `30 <= dist <= 45` (m) | 83,3% (1598/1918) | 80,0% (1535/1918) | −3,3 điểm % | Giảm −63 TP; Class 5 chiếm 55 TP (88,4% [167/189] xuống 59,3% [112/189]). |
| Khoảng cách > 45 m | `dist > 45` (m) | 76,5% (1472/1924) | 76,2% (1467/1924) | −0,3 điểm % | Thấp ở cả hai bản do điểm LiDAR thưa ở cự ly xa; gần như không đổi giữa v1 và v2. |
| Class 1 | `labels.cls == 1` (`4,42×1,80×1,55` m) | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm % | Ổn định giữa hai bản (giảm 21 TP). |
| Class 2 | `labels.cls == 2` (`5,99×2,36×2,43` m) | 91,0% (202/222) | 91,0% (202/222) | +0,0 điểm % | Không đổi; không chứng minh được tuyên bố v2 cải thiện xe lớn. |
| Class 3 | `labels.cls == 3` (`12,00×2,90×3,23` m) | 80,6% (125/155) | 80,6% (125/155) | +0,0 điểm % | Không đổi về recall (chú ý trong v2 có 30 episode `size` xuất hiện ở Class 3). |
| Class 4 | `labels.cls == 4` (`2,30×0,80×1,40` m) | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm % | Giảm nhẹ 14 TP. |
| **Class 5** | `labels.cls == 5` (`0,80×0,80×1,70` m) | 84,5% (441/522) | 44,3% (231/522) | **−40,2 điểm %** | **Suy giảm nghiêm trọng nhất**: mất 210 TP (85,7% tổng lượng TP giảm toàn bộ dữ liệu). |
| **< 8 điểm LiDAR trong hộp** | `n_points < 8` (`support.csv`, `src=label`) | **8,2% (73/888)** | **8,0% (71/888)** | −0,2 điểm % | **Recall cực thấp ở cả hai bản**; gần như toàn bộ hộp dưới 8 điểm bị bỏ sót ở cả v1 lẫn v2. |
| — Chi tiết: 0 điểm LiDAR | `n_points == 0` | 7,1% (46/649) | 6,9% (45/649) | −0,2 điểm % | Nhiều hộp nhãn có 0 điểm LiDAR (bị che khuất hoàn toàn hoặc nội suy từ track nhãn). |
| — Chi tiết: 1–7 điểm LiDAR | `1 <= n_points <= 7` | 11,3% (27/239) | 10,9% (26/239) | −0,4 điểm % | Tín hiệu LiDAR quá thưa, cả v1 và v2 đều khó phát hiện. |
| — Chi tiết: 8–20 điểm LiDAR | `8 <= n_points <= 20` | 93,5% (1072/1146) | 91,3% (1046/1146) | −2,3 điểm % | Ngưỡng chuyển pha rõ rệt so với `< 8 điểm` (nhảy từ ~11% lên > 91%). |
| — Chi tiết: 21–50 điểm LiDAR | `21 <= n_points <= 50` | 91,6% (1317/1438) | 85,0% (1222/1438) | −6,6 điểm % | Giảm nhiều ở v2 (−95 TP) do hộp Class 5 ở cự ly trung bình thường rơi vào dải điểm này. |
| — Chi tiết: > 50 điểm LiDAR | `n_points > 50` | 96,3% (3221/3344) | 92,7% (3099/3344) | −3,6 điểm % | Vẫn giảm −122 TP ở v2 dù rất dày điểm LiDAR. |
| Đầu sequence | `0 <= frame <= 19` | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % | Recall cao nhất trong 3 đoạn; chênh lệch v2−v1 rõ (−117 TP). |
| Giữa sequence | `20 <= frame <= 39` | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % | Bị kéo xuống bởi cụm lỗi nặng ở `sequence_03` (`f22–f26`) và `sequence_04` (`f20–f24`). |
| Cuối sequence | `40 <= frame <= 59` | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % | Recall thấp nhất theo vị trí, do tập trung nhiều hộp 0 điểm/bị che ở `sequence_01` (`f44–f54`), `sequence_03` (`f43–f50`) và `sequence_05` (`f42–f46`). |
| **Gần khoảng đứt dữ liệu (±2 frame)** | `abs(f - g) <= 2` hoặc `abs(f - (g - 1)) <= 2` với `g ∈ gaps` | 89,2% (1333/1495) | 85,2% (1274/1495) | −3,9 điểm % | Cao hơn lát xa khoảng đứt nếu xét gộp; tuy nhiên có cụm lỗi cục bộ rất nặng ngay sau `g=21` ở `sequence_03`. |
| — (Tham chiếu ±1 frame, như `evalkit.episodes`) | `abs(f - g) <= 1` hoặc `abs(f - (g - 1)) <= 1` | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 điểm % | Xu hướng tương tự cửa sổ ±2 frame. |
| Xa khoảng đứt dữ liệu (±2 frame) | Các frame còn lại không thuộc vùng ±2 quanh `g` | 81,8% (4350/5321) | 78,3% (4164/5321) | −3,5 điểm % | Thấp hơn vùng gần khoảng đứt vì `sequence_01` (`gaps=[]`) và các đoạn cuối `sequence_03/04/05` có nhiều hộp `< 8 điểm`. |
| **Class 5 + >= 8 điểm LiDAR** *(lát nhóm tự chọn 1)* | `cls == 5` và `n_points >= 8` | 94,5% (433/458) | 49,1% (225/458) | **−45,4 điểm %** | **Bác bỏ giả thuyết lỗi do cảm biến/nhãn thiếu điểm**: ngay cả khi có >= 8 điểm LiDAR, v2 vẫn mất 208/433 hộp Class 5 mà v1 bắt đúng. |
| **Class 1–4 + >= 8 điểm LiDAR** *(lát nhóm tự chọn 2)* | `cls != 5` và `n_points >= 8` | 94,6% (5177/5470) | 94,0% (5142/5470) | −0,6 điểm % | Khi đủ >= 8 điểm và loại trừ Class 5, v2 gần như tương đương v1 (chỉ chênh −0,6 điểm %). |
| Class 5 + 0–10 m *(lát phụ kiểm cỡ mẫu)* | `cls == 5` và `dist < 10` | 92,9% (13/14) `(ít mẫu)` | 92,9% (13/14) `(ít mẫu)` | +0,0 điểm % | Mẫu số `14 < 30` (ít mẫu), không đủ kết luận thống kê cho Class 5 ở cự ly rất gần. |

---

## Phân tích theo thời gian, vị trí trong sequence & khoảng đứt dữ liệu

Mỗi sequence đều có đúng `60` frame (`0` đến `59`), tần suất chuẩn ~1000 ms/frame. Danh sách khoảng đứt (`ego["T"][k] is None`) gồm:
- `sequence_01`: không có khoảng đứt (`gaps = []`).
- `sequence_02`: `gaps = [28, 49, 52]` (`dt = 1500–1501 ms`).
- `sequence_03`: `gaps = [5, 21]` (`f05` có `dt = 13500 ms`; `f21` có `dt = 2000 ms`).
- `sequence_04`: `gaps = [4, 7]` (`dt = 1499 ms` và `2001 ms`).
- `sequence_05`: `gaps = [3, 20, 26, 29, 36]` (`f03: 2999 ms`, `f20: 13499 ms`, các gap khác `1499–1500 ms`).

So sánh hiệu năng theo đoạn thời gian và mật độ lỗi (`FN + FP + IDSW` trên từng frame):

| Sequence | Đầu (`f0–19`) v1 → v2 | Giữa (`f20–39`) v1 → v2 | Cuối (`f40–59`) v1 → v2 | Cụm lỗi đồng thời nhiều track (burst) |
| --- | --- | --- | --- | --- |
| `sequence_01` (`gaps=[]`) | 91,8% (458/499) → 87,2% (435/499) | 92,4% (427/462) → 85,7% (396/462) | 77,9% (546/701) → 74,0% (519/701) | Đoạn `f44–f54` tăng đồng thời FN ở cả 2 bản (đỉnh `f48`: `14 FN` ở v1, `16 FN` ở v2; có 7–9 hộp `< 8 điểm` mỗi frame). Ngoài ra `f02` ở v2 nhảy từ `2 FN` lên `10 FN`. |
| `sequence_02` (`gaps=[28,49,52]`) | 90,8% (505/556) → 84,9% (472/556) | 92,6% (299/323) → 88,2% (285/323) | 91,5% (183/200) → 87,0% (174/200) | Không có burst quanh gap: lỗi trung bình gần gap (`±2` frame, 15 frame) là `0,73` (v1) / `1,13` (v2) lỗi/frame, thấp hơn ngoài gap (`1,80` / `3,38`). Suy giảm v2 tập trung ở đoạn đầu `f07–f13` (đỉnh `f10`: v1 `4 FN` → v2 `10 FN`). |
| `sequence_03` (`gaps=[5,21]`) | 93,5% (458/490) → 88,0% (431/490) | 59,3% (181/305) → 54,4% (166/305) | 63,9% (230/360) → 63,3% (228/360) | **Burst cực mạnh ngay sau `gap=21`**: ở `f22–f25`, v1 và v2 cùng hỏng nặng (`f22`: 33 FN + 38 FP ở v1 và 33 FN + 34 FP ở v2 trên 35 GT; `f23`: 23 FN + 30 FP ở v1 và 23 FN + 29 FP ở v2). Tỉ lệ lỗi trung bình gần gap (`±2`) tăng vọt lên `12,33` (v1) và `14,08` (v2) lỗi/frame (so với `5,98` và `6,81` ngoài gap). Đoạn `f43–f50` có `10–15 FN/frame` giống hệt ở cả 2 bản do `10–16` hộp/frame có `0 điểm LiDAR`. |
| `sequence_04` (`gaps=[4,7]`) | 74,1% (401/541) → 70,1% (379/541) | 74,7% (426/570) → 72,3% (412/570) | 91,0% (283/311) → 90,0% (280/311) | Quanh `gaps=[4,7]` không có burst (`2,67` lỗi/frame ở v1 so với `6,14` ngoài gap). Burst lớn nằm ở `f18–f24` (ngoài gap): đỉnh `f23` (`27 FN` v1, `31 FN` v2 trên 55 GT) và `f24` (`27 FN` v1, `28 FN` v2 trên 52 GT), trong đó `26–28` hộp có `0 điểm LiDAR`. |
| `sequence_05` (`gaps=[3,20,26,29,36]`) | 90,0% (605/672) → 88,2% (593/672) | 92,4% (475/514) → 90,1% (463/514) | 66,0% (206/312) → 65,7% (205/312) | Gần các gap lỗi thấp (`2,37` lỗi/frame ở v1, `3,19` ở v2 so với `5,21` và `5,82` ngoài gap). Burst tập trung ở cuối `f42–f46` (đỉnh `f45`: `22 FN` giống nhau ở cả v1 và v2 trên 37 GT, kèm `19` hộp `0 điểm LiDAR` / `21` hộp `< 8 điểm`). |

---

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Lát suy giảm mạnh nhất là `Class 5`**, tụt **−40,2 điểm %** từ `84,5% (441/522)` ở v1 xuống còn `44,3% (231/522)` ở v2 (mất **210 TP** trên tổng số **245 TP** giảm toàn bộ 5 sequence, tức chiếm **85,7%** toàn bộ mức suy giảm recall).
- Khi kiểm tra chéo với mật độ điểm LiDAR và cự ly:
  - Ở `Class 5` có **`>= 8 điểm LiDAR`**, recall tụt **−45,4 điểm %** từ `94,5% (433/458)` xuống `49,1% (225/458)`.
  - Trên toàn bộ các class còn lại (`Class 1–4`) có **`>= 8 điểm LiDAR`**, v2 gần như giữ nguyên phong độ so với v1: `94,6% (5177/5470)` → `94,0% (5142/5470)` (chỉ −0,6 điểm %).
  - Suy giảm ở lát khoảng cách `10–20 m` (−8,4 điểm %) và `20–30 m` (−5,7 điểm %) thực chất là hệ quả trực tiếp của `Class 5` tập trung tại hai dải cự ly này (`91,5% [108/118] → 18,6% [22/118]` ở `10–20 m` và `90,7% [88/97] → 19,6% [19/97]` ở `20–30 m`).
- **Kết luận làm thay đổi bức tranh chung:** Suy giảm từ v1 sang v2 **không** trải đều do nhãn dữ liệu như báo cáo đội mô hình nhận định, mà chủ yếu là **thoái lui đặc hiệu ở mô hình v2 đối với Class 5** (cùng với sự gia tăng `IDSW` từ `49` lên `94`, tập trung ở Class 1/2/4/5, và `30` episode `size` mới xuất hiện ở Class 3).

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **Lát có recall thấp nhất ở cả hai bản là hộp nhãn có `< 8 điểm LiDAR`**: v1 chỉ đạt `8,2% (73/888)` và v2 đạt `8,0% (71/888)` (chênh −0,2 điểm %). Trong đó:
  - **`0 điểm LiDAR`**: `7,1% (46/649)` ở v1 và `6,9% (45/649)` ở v2.
  - **`1–7 điểm LiDAR`**: `11,3% (27/239)` ở v1 và `10,9% (26/239)` ở v2.
  - Khi số điểm đạt ngưỡng `>= 8 điểm`, recall ở v1 nhảy vọt lên `94,6% (5610/5928)` (và `94,0% [5142/5470]` cho Class 1–4 ở v2). Điều này cho thấy khoảng 888 hộp nhãn `< 8 điểm` chủ yếu là **vấn đề cảm biến (che khuất/quá xa/mất tia LiDAR) hoặc nhãn nội suy giữ nguyên track qua frame không có điểm**, nên mô hình v1 và v2 đều thất bại tương đương nhau (~92% bị bỏ sót).
- Ngoài ra, có hai hiện tượng nền ảnh hưởng cả v1 và v2 cần phân biệt trong triage (T4):
  1. **Cự ly xa `> 45 m`**: `76,5% (1472/1924)` ở v1 và `76,2% (1467/1924)` ở v2 (điểm LiDAR thưa dần theo khoảng cách).
  2. **Cụm lỗi đồng thời nhiều track**: nổi bật nhất là `sequence_03` ngay sau `gap=21` (`f22–f26`, nơi `FN` và `FP` cùng tăng vọt tới `33 FN + 38 FP` ở `f22`, nghi vấn lỗi quy trình/đồng bộ sau khoảng đứt hoặc mất vùng quét LiDAR) và các đoạn cuối `sequence_03` (`f43–f50`), `sequence_04` (`f18–f24`), `sequence_05` (`f42–f46`) nơi có `10–28` hộp nhãn `0 điểm LiDAR` đồng loạt trong mỗi frame.
