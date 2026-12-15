# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (`SNS`) | Lệch 1,10°, vượt ngưỡng 0,5°; từ đoạn 0–7 sang 8–19, trung vị xe đỗ tăng 1,4→18,7 px và xe chạy 2,9→20,5 px, hai nhóm cùng tăng nên là calibration; ngoại tham số cam03 trong `calib_log.json` đổi đúng tại frame 8; P1 xác nhận trên CVAT (audit_log dòng 5–6) | Hiệu chuẩn lại cam03 cho frame 8–19; trung vị độ lệch theo frame dưới 0,5° và không còn cờ `calib_step` |
| 01 | Track 3, frame 10–19 | Rework (`LBL`) | Chiều dài box tăng 4,35→5,44 m (+25%) tại frame 10 và giữ đến frame 19; P1 xác nhận (audit_log dòng 7) | Đưa chiều dài về 4,35 m, chạy lại checker không còn cờ `size_drift` |
| 01 | cam01, cam05 và cam03 frame 0–7, trừ track 3 | Release | Độ lệch trung vị theo frame cao nhất 3,73 px (0,21°), dưới ngưỡng 0,5°; chỉ kiểm bằng số liệu, riêng cam03 đã xem frame 7 | Không |
| 02 | cam01/cam03/cam05, frame 0–19 | Release | 0 cờ; 3 lượt xem (cam03 hai lượt, cam05 một lượt) không thấy lỗi, cam01 chỉ kiểm bằng số liệu; trung vị xe đỗ/xe chạy 1,70–2,68 px, chênh chạy − đỗ ≤ 0,68 px; độ lệch trung vị theo frame cao nhất 4,13 px (0,24°), dưới ngưỡng 0,5°; hạ `moving_px` xuống 4 vẫn 0 cờ | Không |
| 03 | cam05, frame 0–9 | Rework (`SNS`, có thể `PRC`) | Xe đỗ lệch 2,06 px nhưng xe chạy 12,62 px, chênh 9,67 px so với ngưỡng 6 px ở 10/10 frame; ngoại tham số cam05 không đổi trong `calib_log.json`; ghép ảnh với cuboid muộn hơn 2 frame (0,2 s) giảm sai lệch ở 23/23 mẫu; P3 xác nhận trên CVAT frame 6 (xe chạy 8 lệch 24,48 px, xe đỗ 6 lệch 3,41 px) | Kiểm thời điểm chụp và cách ghép frame cam05, sửa độ trễ khoảng 0,2 s; hết cờ `moving_only` |
| 03 | cam05, frame 10–19 | Hold | Chênh xe chạy − xe đỗ 2,42 px, dưới ngưỡng ở 0/10 frame, nhưng xe chạy vẫn lệch 4,68 px so với 2,29 px ở xe đỗ | Kiểm lại độ trễ đoạn này sau khi sửa frame 0–9; Release nếu chênh vẫn dưới 6 px |
| 03 | Track 2, frame 6–9 | Rework (`LBL`) | Yaw đổi từ −180° sang 0° ở frame 6 và về −180° ở frame 10, tốc độ chỉ 0,48 m/s; P3 xác nhận đảo hướng trên cam01 frame 6 | Xoay lại hướng box 180°; hết cờ `yaw_flip` |
| 03 | Track 4 và 6, frame 12–19 | Rework (`LBL`) | Giữ ID thì mỗi track nhảy khoảng 8,45 m trong 0,1 s (84 m/s); ghép chéo chỉ còn 0,06–0,10 m; P3 xác nhận đổi ID trên cam01 frame 11–12 | Đổi lại ID cho nhau từ frame 12; hết cờ `implied_speed` |
| 03 | cam01, cam03, trừ track 2, 4, 6 | Release | Chênh xe chạy − xe đỗ −0,63 và 0,03 px; không có cờ `calib_step` hay `moving_only` | Không |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR trong box chỉ trải khoảng 4,8 m; P4 xem CVAT: box dài hơn xe | Sửa chiều dài box theo thân xe, chạy lại checker không còn cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL`, có thể `MDL`) | 0 điểm LiDAR trong box ở cả 8 frame; P4 xem CVAT: trong box không có xe | Xóa track 90, chạy lại checker không còn cờ `no_support` |
| 04 | Các track còn lại, cam01/cam03/cam05 | Release | Độ lệch trung vị theo frame cao nhất 4,4 px (0,25°), dưới ngưỡng 0,5°; trung vị xe đỗ/xe chạy: cam01 2,54/2,58 px, cam03 1,79/2,97 px, cam05 3,10/2,46 px (bảng trong `check_report.md`) | Không |
| 05 | Track 3 và 8, frame 15–19 | Rework (`LBL`) | Đổi ID ở frame 14→15: giữ ID nhảy 9,46 m và 9,09 m trong 0,1 s (95 và 91 m/s), ghép chéo còn 0,04 m và 0,65 m; P2 xác nhận trên CVAT | Đổi lại ID từ frame 15; hết cờ `implied_speed` |
| 05 | cam01, frame 12–19 | Hold (nghi `SNS`) | Lệch 0,75° so với ngưỡng 0,5°; xe đỗ 2,3→13,4 px, xe chạy 2,1→12,4 px, hai nhóm cùng tăng; ngoại tham số cam01 đổi đúng ở frame 12; nhưng P2 xem ảnh thấy frame 12 khớp hơn frame 11, hai nguồn chưa thống nhất | Người thứ hai xem lại cam01 frame 11 và 12; nếu xác nhận lệch thì hiệu chuẩn lại cam01 đến khi dưới 0,5° |
| 05 | cam03, cam05 và cam01 frame 0–11, trừ track 3, 8 | Release | Không có cờ `calib_step` hay `moving_only` trong `flags_holdout.csv`; P2 ghi cam03 và cam05 không đổi thông số | Không |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
