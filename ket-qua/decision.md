# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (`SNS`) | Lệch 1,10°, vượt ngưỡng 0,5°; từ đoạn 0–7 sang 8–19, trung vị xe đỗ tăng 1,4→18,7 px và xe chạy 2,9→20,5 px, hai nhóm cùng tăng nên là calibration; ngoại tham số cam03 trong `calib_log.json` đổi đúng tại frame 8; P1 xác nhận trên CVAT (audit_log dòng 5–6) | Hiệu chuẩn lại cam03 cho frame 8–19; trung vị độ lệch theo frame dưới 0,5° và không còn cờ `calib_step` |
| 01 | Track 3, frame 10–19 | Rework (`LBL`) | Chiều dài box tăng 4,35→5,44 m (+25%) tại frame 10 và giữ đến frame 19; P1 xác nhận (audit_log dòng 7) | Đưa chiều dài về 4,35 m, chạy lại checker không còn cờ `size_drift` |
| 01 | cam01, cam05 và cam03 frame 0–7, trừ track 3 | Release | Độ lệch trung vị theo frame cao nhất 3,73 px (0,21°), dưới ngưỡng 0,5°; chỉ kiểm bằng số liệu, riêng cam03 đã xem frame 7 | Không |
| 02 | cam01/cam03/cam05, frame 0–19 | Release | 0 cờ; 3 lượt xem (cam03 hai lượt, cam05 một lượt) không thấy lỗi, cam01 chỉ kiểm bằng số liệu; trung vị xe đỗ/xe chạy 1,70–2,68 px, chênh chạy − đỗ ≤ 0,68 px; độ lệch trung vị theo frame cao nhất 4,13 px (0,24°), dưới ngưỡng 0,5°; hạ `moving_px` xuống 4 vẫn 0 cờ | Không |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR trong box chỉ trải khoảng 4,8 m; P4 xem CVAT: box dài hơn xe | Sửa chiều dài box theo thân xe, chạy lại checker không còn cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL`, có thể `MDL`) | 0 điểm LiDAR trong box ở cả 8 frame; P4 xem CVAT: trong box không có xe | Xóa track 90, chạy lại checker không còn cờ `no_support` |
| 04 | Các track còn lại, cam01/cam03/cam05 | Release | Độ lệch trung vị theo frame cao nhất 4,4 px (0,25°), dưới ngưỡng 0,5°; trung vị xe đỗ/xe chạy: cam01 2,54/2,58 px, cam03 1,79/2,97 px, cam05 3,10/2,46 px (bảng trong `check_report.md`) | Không |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
