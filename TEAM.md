# Thành viên và phân công · Day 28

- Tên nhóm: Ratdenghi
- Mã nhóm dùng cho evalkit và giao diện: 01

| Mã vai | Họ và tên | MSSV | Vai trò | Phần việc và đầu ra |
| --- | --- | --- | --- | --- |
| P1 | Lê Trung Sang | 2A202603125 | Trưởng đánh giá | Chạy `evalkit` cho v1 và v2, theo từng sequence và gộp 5 sequence. Ghi tử số/mẫu số của recall và precision, số đếm IDSW và Frag, đối chiếu số công bố và thử độ nhạy theo IoU. Ghi kết quả vào `ket-qua/metrics_repro.md`. Phân tích ít nhất 4 lát theo khoảng cách, class, số điểm LiDAR và thời gian/khoảng đứt dữ liệu, ghi `a/b` cho cả hai bản và đánh dấu lát ít mẫu. Ghi kết quả vào `ket-qua/slices.md`. Bàn giao số đếm theo class cho P4 để tính recall có trọng số. |
| P2 | Vũ Tuyết Trinh | 2A202603164 | Trưởng phân loại | Lấy mẫu 40 episode theo mã nhóm và chia phần theo bảng bên dưới. Nhập kết quả của cả nhóm, xử lý mục trùng và kiểm đủ 40 mã nguyên nhân, 40 bằng chứng có số. Xuất `ket-qua/triage.json` và `ket-qua/sample40.json`, kiểm mẫu trùng với giao diện rồi gửi qua kênh nội bộ. Bàn giao ca LBL có căn cứ cho P3 và số đếm MDL/LBL/SNS/PRC cho P4. |
| P3 | Nguyễn Anh Tiến | 2A202603120 | Trưởng sửa nhãn | Chọn ca LBL có bằng chứng LiDAR rõ, ghi căn cứ từng thao tác và kiểm bảng từ trên xuống, kể cả ID sau khi tách/gộp track. Xuất `ket-qua/fixes.csv` tối đa 30 thao tác và bàn giao trưởng nhóm để nộp một lần. Gửi P4 lý do sửa và các lỗi nhãn cần khuyến nghị xử lý. |
| P4 | Lương Hoàng Bảo Trân | 2A202603077 | Trưởng báo cáo | Tổng hợp báo cáo một trang ở `report/team/group_report.md`. Ghi chênh lệch recall theo điểm phần trăm, phân bố nguyên nhân trong mẫu v2 và giới hạn suy luận, căn cứ sửa nhãn và khuyến nghị theo ưu tiên. Tính recall có trọng số theo class với cùng bộ trọng số dương cho v1/v2, giải thích cách chọn, ghi tử số/mẫu số có trọng số, so với recall thường và báo IDSW riêng. Chốt `ket-qua/decision.md` (Release / Hold / Rework, kèm số liệu và điều kiện) và `ket-qua/present.pdf` (5 slide). Dẫn phần trình bày. |
| P5 | Nguyễn Thị Ngọc Mai | 2A202603188 | Điều phối | Chốt `TEAM.md` và mã nhóm, xác nhận `python check_setup.py` báo sẵn sàng. Theo dõi các bàn giao, quyền đọc của coach và quy định bảo mật. Kiểm danh sách tệp stage và phối hợp với trưởng nhóm để tạo, đẩy tag `fixes-d28` sau khi chốt bản sửa nhãn, rồi đẩy tag `nop-d28` cùng nhánh nộp khi hồ sơ đầy đủ. Điều phối thứ tự trình bày và chất vấn. |

## Thứ tự phối hợp

1. P5 chốt mã nhóm và kiểm tra môi trường để P1 chạy đánh giá và P2 lấy mẫu song song.
2. Cả nhóm phân loại và phản biện theo bảng bên dưới. Khi có ca nghi lỗi nhãn với bằng chứng rõ, P2 chuyển cho P3 rà soát. P4 có thể dựng khung báo cáo và slide trong lúc các phần chuyên môn đang làm.
3. P1, P2 và P3 chuyển kết quả đã kiểm cho P4 để chốt báo cáo, quyết định và slide. P5 kiểm hồ sơ cùng trưởng nhóm trước khi nộp.

## Chia mẫu 40 episode

P2 chốt thứ tự 40 episode theo `sample40.json`. Vị trí trong bảng dưới đây tính từ 1 trong danh sách đã chốt.

| Thành viên | Phân loại 8 episode | Phản biện chéo 5 episode |
| --- | --- | --- |
| P1 | 1–8 | 9–13 của P2 |
| P2 | 9–16 | 17–21 của P3 |
| P3 | 17–24 | 25–29 của P4 |
| P4 | 25–32 | 33–37 của P5 |
| P5 | 33–40 | 1–5 của P1 |

Mỗi người ghi mã nguyên nhân và ít nhất một con số trong bằng chứng cho từng episode. Khi có hai giả thuyết phù hợp, ghi mã tạm, giả thuyết còn lại và phép đo để phân biệt. Trao đổi điểm bất đồng với người phụ trách episode trước khi P2 hợp nhất.

## Việc chung

- Khi khởi động, điền tên nhóm, họ tên và MSSV. Chọn mã nhóm dài 2–24 ký tự, dùng chữ in hoa không dấu, số, `-` hoặc `_`. Giữ nguyên mã đến lúc nộp.
- Trước khi chốt hồ sơ, mỗi người dùng [mẫu báo cáo cá nhân](templates/individual_report.md) để ghi đóng góp, cách kiểm và điều đã học vào `report/team/<MSSV>_<HoTen>.md`. Báo cáo và slide chỉ dùng số liệu tổng hợp. Giữ gói dữ liệu, ảnh chụp và bản xuất tạm ngoài Git.
- Cả nhóm trình bày và trả lời chất vấn theo phần việc đã làm.
- Mỗi người hoàn thành và gửi [exit ticket 3 câu](templates/exit_ticket.md) qua kênh coach chỉ định. Mỗi người nộp URL repo nhóm trên LMS theo mốc coach xác nhận.

Xem [quy định dữ liệu](RULES.md) và [hướng dẫn nộp bài](SUBMISSION.md).
