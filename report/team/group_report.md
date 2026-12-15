# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhomday27 (K5, L2)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Nhóm kiểm 5 sequence × 3 camera. Bộ kiểm tra báo **11 cờ**: 8 cờ ở sequence 01–04 đều được xác nhận đúng trên CVAT, 3 cờ ở sequence 05 có 2 cờ đúng và 1 cờ chưa xác nhận.

**Ngưỡng.** Nhóm giữ các giá trị mặc định sau khi đối chiếu với phân bố của sequence 01–04, và khóa tại tag `lock-d27` (commit `2b3437c`). Lý do đầy đủ nằm trong [thresholds.yaml](../../ket-qua/thresholds.yaml).

| Ngưỡng | Giá trị | Căn cứ chính |
| --- | ---: | --- |
| `calib_deg` | 0,5° | Tiêu chí lô, không đổi (khoảng 9 px ở tâm ảnh) |
| `calib_min_frames` | 3 | Bỏ qua nhiễu chỉ kéo dài 1–2 frame |
| `moving_px` | 6 px | 10/240 mẫu vượt ngưỡng, cả 10 ở seq03 cam05; nơi khác cao nhất 4,48 px |
| `size_cv` | 0,05 | 39/40 track dưới ngưỡng; track 3 của seq01 là 0,11 |
| `yaw_jump_deg` | 120° | 39/40 track có bước nhảy 0°; track 2 của seq03 là 180° |
| `v_max_car_ms` | 50 m/s | 2/767 bước vượt ngưỡng, cao nhất 84,46 m/s |
| `no_support_frames` | 3 | Track 90 của seq04 thiếu điểm LiDAR trong 8 frame liên tiếp |

**Sequence sạch.** Sequence 02 không có cờ. Hạ `moving_px` xuống 4 vẫn ra 0 cờ, và 3 lượt xem đối chứng không thấy lỗi, nên nhóm không chỉnh ngưỡng.

**Kết quả trên sequence 01–04** (chi tiết trong [check_report.md](../../ket-qua/check_report.md)):

| Sequence | Cờ đúng/đã xem | Lỗi xác nhận | Mã |
| --- | ---: | --- | --- |
| 01 | 2/2 | cam03 lệch calibration 1,10° ở frame 8–19 | `SNS` |
| | | Track 3 dài thêm 25% (4,35→5,44 m) ở frame 10–19 | `LBL` |
| 02 | Không có cờ | Không | |
| 03 | 4/4 | cam05 lệch đồng bộ, vượt ngưỡng ở frame 0–9 | `SNS` hoặc `PRC` |
| | | Track 2 lật yaw 180° ở frame 6–9 | `LBL` |
| | | Track 4 và 6 đổi ID cho nhau ở frame 11→12 (2 cờ) | `LBL` |
| 04 | 2/2 | Track 5 có hộp dài 9,50 m, điểm LiDAR chỉ trải khoảng 4,8 m | `LBL` |
| | | Track 90 là hộp ma, 0 điểm LiDAR ở frame 4–11 | `LBL`, có thể `MDL` |

Precision 8/8 chỉ cho biết các cờ đã báo là đúng. Con số này không cho biết bộ kiểm tra bỏ sót bao nhiêu lỗi.

**Calibration hay đồng bộ.** Nhóm so trung vị độ lệch của xe đỗ và xe chạy trên cùng camera, trước và sau mốc lỗi:

| Vị trí | Đoạn | Xe đỗ | Xe chạy | Kết luận |
| --- | --- | ---: | ---: | --- |
| seq01 cam03 | Frame 0–7 → 8–19 | 1,4 → 18,7 px | 2,9 → 20,5 px | Hai nhóm cùng tăng: calibration |
| seq03 cam05 | Frame 0–9 | 1,9 px | 12,5 px | Chỉ xe chạy lệch: đồng bộ |

Ở seq03 cam05, ghép ảnh với cuboid muộn hơn 2 frame (0,2 s) làm giảm sai lệch ở 23/23 mẫu. Phép thử tương tự không cải thiện mẫu nào trên cam01 và cam03.

**Quỹ lượt mở ảnh:** `15 / 30` lượt, gồm 3 lượt seq01, 3 lượt seq02, 4 lượt seq03, 1 lượt seq04 và 4 lượt seq05. Chi tiết trong [audit_log.csv](../../ket-qua/audit_log.csv).

## 3. Kết quả sequence kiểm tra (sequence 05)

Nhóm chạy bộ kiểm tra một lần sau tag `lock-d27`, với ngưỡng đã khóa. Kết quả có 3 cờ trong [flags_holdout.csv](../../ket-qua/flags_holdout.csv):

| Cờ | Frame | Số đo | Kết luận sau khi xem CVAT |
| --- | --- | --- | --- |
| cam01, `calib_step` | 12–19 | 0,75°, ngưỡng 0,5° | **Chưa xác nhận** |
| Track 3, `implied_speed` | 14→15 | 95 m/s, ngưỡng 50 m/s | **Đúng**, đổi ID với track 8 |
| Track 8, `implied_speed` | 14→15 | 91 m/s, ngưỡng 50 m/s | **Đúng**, đổi ID với track 3 |

- **Track 3 và 8.** Nếu giữ ID, hai xe nhảy 9,46 m và 9,09 m trong 0,1 s. Nếu ghép chéo, khoảng cách chỉ còn 0,04 m và 0,65 m. Hai cờ cùng đến từ một lần đổi ID.
- **cam01.** Số đo giống một lỗi calibration: xe đỗ tăng từ 2,3 lên 13,4 px, xe chạy từ 2,1 lên 12,4 px, trong khi cam03 và cam05 không đổi. `calib_log.json` cũng đổi thông số cam01 đúng ở frame 12. Tuy nhiên, người xem ảnh lại thấy frame 12 khớp hơn frame 11. Vì hai nguồn trái nhau nên nhóm để trống `checked`/`correct` và chọn Hold.

## 4. Quyết định bàn giao và điều kiện

Bảng dưới đây ghi theo đơn vị nhỏ nhất. Quyết định cho sequence 01, 02 và 04 lấy từ [decision.md](../../ket-qua/decision.md). Quyết định cho sequence 03 và 05 là **đề xuất**, dựa trên các cờ ở mục 2 và 3.

| Sequence | Đơn vị | Quyết định | Điều kiện mở lại |
| --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (`SNS`) | Hiệu chuẩn lại cam03; độ lệch trung vị dưới 0,5° và hết cờ `calib_step` |
| 01 | Track 3, frame 10–19 | Rework (`LBL`) | Đưa chiều dài về 4,35 m; hết cờ `size_drift` |
| 01 | Phần còn lại | Release | Không |
| 02 | Cả 3 camera, frame 0–19 | Release | Không |
| 03 (đề xuất) | cam05, frame 0–9 | Rework (`SNS` hoặc `PRC`) | Đối chiếu thời điểm chụp và cách ghép frame, sửa độ trễ khoảng 0,2 s; hết cờ `moving_only` |
| 03 (đề xuất) | cam05, frame 10–19 | Hold | Xe chạy vẫn lệch 5,0 px so với 2,1 px ở xe đỗ; kiểm lại độ trễ của đoạn này |
| 03 (đề xuất) | Track 2, frame 6–9 | Rework (`LBL`) | Xoay lại hướng hộp 180°; hết cờ `yaw_flip` |
| 03 (đề xuất) | Track 4 và 6, từ frame 12 | Rework (`LBL`) | Đổi lại ID; hết cờ `implied_speed` |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Sửa chiều dài hộp theo thân xe; hết cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL`, có thể `MDL`) | Xóa track; hết cờ `no_support` |
| 04 | Các track còn lại | Release | Không |
| 05 (đề xuất) | Track 3 và 8, từ frame 15 | Rework (`LBL`) | Đổi lại ID; hết cờ `implied_speed` |
| 05 (đề xuất) | cam01, frame 12–19 | Hold (nghi `SNS`) | Người thứ hai xem lại cam01 frame 11 và 12; nếu xác nhận lệch thì hiệu chuẩn lại cam01 |

**Giới hạn.** Ở seq02, cam01 chỉ được kiểm bằng số liệu, chưa có lượt mở ảnh. Ở seq03 cam05, nhóm chưa xác định được độ trễ đến từ cảm biến (`SNS`) hay từ khâu ghép frame (`PRC`).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

| Thành viên | Đóng góp chính |
| --- | --- |
| P1 — Mai Văn Phong | Đề xuất ngưỡng và lý do; xác nhận 2 cờ của seq01 |
| P2 — Nguyễn Nhân Thành Long | Chạy và đối chiếu bộ kiểm tra; kiểm đối chứng seq02; chạy seq05 sau tag và xem 4 lượt |
| P3 — Hoàng Quang Trường | Giữ nhật ký và quỹ lượt xem; viết `check_report.md`; xác nhận 4 cờ của seq03 |
| P4 — Bạch Sỹ Núi | Xác nhận 2 cờ của seq04; viết `qc6.csv` và `decision.md` |

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm làm nhánh A và không làm phần cộng điểm Xưởng tính năng CVAT.
