# Quyết định bàn giao · Day 27

Quyết định theo đơn vị nhỏ nhất có đủ bằng chứng. Holdout sequence 05 được chạy sau tag `lock-d27`; hai cờ ID swap đã được xác nhận qua bốn lượt xem được ghi trong `audit_log.csv`. Cờ calibration cam01 vẫn chưa được xác nhận nên giữ Hold.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Bằng chứng | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (`SNS`) | Lệch 1,10° so với ngưỡng 0,5°; từ frame 7 sang 8, xe đỗ tăng 1,73→19,21 px và xe chạy 3,03→23,64 px; calib log đổi tại frame 8; xác nhận CVAT, nhật ký dòng 5–6 | Hiệu chuẩn lại cam03; độ lệch dưới 0,5° và không còn `calib_step` |
| 01 | Track 3, frame 10–19 | Rework (`LBL`) | Chiều dài tăng 4,35→5,44 m (+25%); xác nhận CVAT, nhật ký dòng 7 | Đưa chiều dài về 4,35 m; chạy lại checker và xác nhận không còn `size_drift` |
| 01 | Phần còn lại | Release | Độ lệch cao nhất 3,73 px (0,21°), dưới ngưỡng lô; không có lỗi khác đã xác nhận | Không |
| 02 | cam01/cam03/cam05, frame 0–19 | Release | Không có cờ; 3 lượt đối chứng không xác nhận lỗi; lệch trung vị 1,70–2,68 px, chênh lệch chạy−đỗ tối đa 0,68 px | Không |
| 03 | cam05, frame 0–9 | Rework (`SNS`) | Xe đỗ lệch 1,9 px, xe chạy 12,5 px; cờ `moving_only` là 9,67 px; xác nhận trên CVAT, nhật ký dòng 9. Dịch ghép +2 frame giảm sai lệch ở 23/23 mẫu | Kiểm tra thời điểm thu và ghép frame; sửa độ trễ khoảng 0,2 s; chạy lại và xác nhận hết `moving_only` |
| 03 | cam05, frame 10–19 | Hold (`SNS`/`PRC`) | Xe chạy còn lệch trung vị 5,0 px so với xe đỗ 2,1 px; chưa xác định độ trễ đã hết hay thuộc khâu ghép frame | Đối chiếu timestamp và frame ghép; chỉ Release sau khi xe chạy/đỗ cùng nằm trong ngưỡng; nếu còn lệch, Rework theo nguyên nhân xác nhận |
| 03 | Track 2, cam01, frame 6–9 | Rework (`LBL`) | Yaw đổi 180°; P3 xác nhận hướng hộp ngược đầu xe, nhật ký dòng 10 | Sửa hướng cuboid; xác nhận không còn `yaw_flip` |
| 03 | Track 4 và 6, cam01, từ frame 12 | Rework (`LBL`) | Hai cờ tốc độ 84,46 và 84,44 m/s; ghép chéo còn 0,099 m và 0,061 m; P3 xác nhận đổi ID, nhật ký dòng 11–12 | Khôi phục ID; chạy lại và xác nhận không còn `implied_speed` |
| 03 | Các track/camera còn lại | Release | Không có lỗi khác đã xác nhận; các cờ 03 được bao phủ ở trên | Không |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m trong khi điểm LiDAR trải khoảng 4,8 m; xác nhận P4 trên CVAT | Sửa kích thước theo thân xe; hết `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL`, có thể `MDL`) | Không có xe trong box và 0 điểm LiDAR trong 8 frame; xác nhận P4 trên CVAT | Xóa track ma; hết `no_support`; kiểm tra nguồn tiền gán nhãn nếu cần phân biệt LBL/MDL |
| 04 | Các track/camera còn lại | Release | Độ lệch cao nhất 4,4 px (0,25°), dưới ngưỡng 0,5° | Không |
| 05 | Track 3 và 8, cam05, frame 14→15 | Rework (`LBL`) | Hai cờ `implied_speed` 95 và 91 m/s; P2 xác nhận đổi ID; ghép chéo còn 0,04 m và 0,65 m; nhật ký holdout dòng 14–15 | Khôi phục ID; chạy lại checker và xác nhận hết hai cờ |
| 05 | cam01, frame 12–19 | Hold (`chưa_kiểm`) | Cờ `calib_step` 0,75° và calib log đổi tại frame 12, nhưng người xem thấy frame 12 khớp hơn frame 11; nhật ký holdout dòng 12–13 | Người thứ hai xem lại frame 11–12, so xe đỗ/chạy và calib log; nếu xác nhận lệch thì hiệu chuẩn lại, nếu không thì ghi lý do loại cờ |
| 05 | cam03 và phần còn lại | Release | Không có cờ holdout ở các đơn vị này | Không |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma có thể là `MDL`), `MDL` (mô hình tiền gán nhãn), `SNS` (cảm biến/calibration/đồng bộ), `PRC` (quy trình hoặc ghép dữ liệu). Phân biệt SNS/PRC ở sequence 03 cam05 vẫn cần kiểm tra timestamp và pipeline ghép frame.
