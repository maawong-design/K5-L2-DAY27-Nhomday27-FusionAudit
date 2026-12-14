# Kiểm tra cờ Camera–LiDAR · Sequence 01–04

**8 cờ, 0 cờ đã xác nhận, 3 lượt đối chứng.** Cả ba lượt trong [nhật ký](audit_log.csv) thuộc sequence 02, nơi bộ kiểm tra không phát cờ. Chưa thể ước lượng precision hoặc kết luận sequence nào đủ điều kiện Release.

## Kết quả theo luật

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Vị trí và số đo |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 0 | — | — | — | cam03, frame 8–19, 1,10° so với ngưỡng 0,5° |
| size_drift | 01 | 1 | 0 | — | — | — | Track 3, frame 10–19, chiều dài thay đổi 25% so với ba frame đầu |
| moving_only | 03 | 1 | 0 | — | — | — | cam05, frame 0–9, chênh lệch 9,7 px so với ngưỡng 6 px |
| yaw_flip | 03 | 1 | 0 | — | — | — | Track 2, frame 6–9, bước nhảy yaw lớn nhất 180° so với ngưỡng 120° |
| implied_speed | 03 | 2 | 0 | — | — | — | Track 4 và 6, frame 11→12, mỗi track 84 m/s so với ngưỡng 50 m/s |
| size_plausible | 04 | 1 | 0 | — | — | — | Track 5, frame 0–19, dài 9,50 m so với giới hạn 6 m |
| no_support | 04 | 1 | 0 | — | — | — | Track 90, frame 4–11, dưới 10 điểm LiDAR trong 8 frame |
| **Tổng** | **01–04** | **8** | **0** | **—** | **—** | **—** | **2 + 0 + 4 + 2 cờ** |

Dấu «—» chỉ số chưa xác định khi chưa xem cờ nào. Với mỗi luật, ghi số cờ đúng trên số cờ đã xem sau khi P2 đối chiếu hai cột `checked` và `correct` với nhật ký. Sáu hàm kiểm sinh bảy tên cờ vì `size_drift` còn phát hiện `yaw_flip`. Mỗi loại có dưới ba cờ nên cần kiểm đủ cả tám.

## Sequence 02 · Ba lượt đối chứng của P2

| Dòng nhật ký | Ảnh và track | Độ lệch | Quan sát của P2 |
| --- | --- | ---: | --- |
| 2 | cam03, frame 10, track 8 chạy | 18,7 px | Xe cách khoảng 4 m, bị cắt ở mép dưới. Khung chiếu vẫn bám thân xe. |
| 3 | cam05, frame 11, track 1 đỗ | 7,6 px | Khung chiếu bám xe đỗ. Chưa thấy dấu hiệu lệch hiệu chuẩn ở ảnh này. |
| 4 | cam03, frame 1, track 7 chạy | 8,1 px | Xe sát mép phải và chồng track 9. Xe chạy 8 và xe đỗ 4, 6 cùng ảnh đều khớp. |

**Đề xuất giữ ngưỡng hiện tại.** Số đo 18,7 px thuộc một xe ở một ảnh. Luật đồng bộ xét chênh lệch giữa hai nhóm trên cùng camera trong ít nhất ba frame liên tiếp. Ba lượt đối chứng chưa cho thấy lý do hạ ngưỡng và cũng chưa đủ để loại trừ lỗi ở những ảnh khác. P3 chưa thay đổi ngưỡng.

## Phân biệt hiệu chuẩn và đồng bộ

**Sequence 01, cam03** có bước nhảy ở cả hai nhóm xe. Từ frame 7 sang 8, độ lệch trung vị xe đỗ tăng từ 1,46 lên 19,09 px và xe chạy từ 3,49 lên 22,17 px. Cả hai cùng tăng khoảng 18 px, phù hợp với lỗi hiệu chuẩn (SNS). Cần kiểm hướng lệch trên ảnh vì khoảng cách do checker trả về không có dấu.

**Sequence 03, cam05** có chênh lệch chủ yếu ở xe chạy. Trong frame 0–9, cả 10 frame đều vượt ngưỡng chênh lệch 6 px. Tại frame 5, track 6 đỗ lệch 2,39 px, track 7 chạy lệch 10,64 px trên cùng ảnh. Từ frame 9 sang 10, chênh lệch hai nhóm giảm từ 7,67 xuống 4,09 px. Nghi lệch đồng bộ. Muốn phân biệt SNS và PRC cần đối chiếu thời điểm thu với cách ghép frame.

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Chạy − đỗ (px) |
| --- | --- | --- | ---: | ---: | ---: |
| 01 | cam03 | 0–7 | 1,62 | 3,09 | 0,96 |
| 01 | cam03 | 8–19 | 18,78 | 20,41 | 2,06 |
| 03 | cam05 | 0–9 | 2,06 | 12,62 | 9,67 |
| 03 | cam05 | 10–19 | 2,29 | 4,68 | 2,42 |

Trong mỗi frame, tính trung vị độ lệch của từng nhóm rồi lấy hiệu. Ba cột số là trung vị theo thời gian của ba đại lượng này, nên cột cuối có thể khác hiệu của hai cột trước. Độ lệch đo từ tâm hộp chiếu tới tâm phát hiện 2D gần nhất. Xe chạy có tốc độ trung vị trên 1 m/s.

### Đối chiếu 12 cặp camera và sequence

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Chạy − đỗ (px) |
| --- | --- | --- | ---: | ---: | ---: |
| 01 | cam01 | 0–19 | 2,40 | 2,06 | -0,42 |
| 01 | cam03 | 0–19 | 17,40 | 19,33 | 1,44 |
| 01 | cam05 | 0–19 | 2,43 | 2,13 | -0,62 |
| 02 | cam01 | 0–19 | 1,70 | 2,29 | 0,68 |
| 02 | cam03 | 0–19 | 1,92 | 2,68 | 0,60 |
| 02 | cam05 | 0–19 | 2,38 | 2,50 | 0,23 |
| 03 | cam01 | 0–19 | 2,16 | 1,58 | -0,63 |
| 03 | cam03 | 0–19 | 1,91 | 2,30 | 0,03 |
| 03 | cam05 | 0–19 | 2,18 | 8,03 | 6,05 |
| 04 | cam01 | 0–19 | 2,54 | 2,58 | -0,32 |
| 04 | cam03 | 0–19 | 1,79 | 2,97 | 1,09 |
| 04 | cam05 | 0–19 | 3,10 | 2,46 | -0,95 |

### Kiểm tra nhãn và số điểm LiDAR

- **Sequence 03, track 2** giữ yaw −180° ở frame 5, chuyển sang 0° trong frame 6–9 rồi về −180° tại frame 10. Tốc độ trung vị 0,48 m/s. Bốn frame này có 363–388 điểm LiDAR trong hộp sau khi loại mặt đường. Cần đối chiếu đầu xe trên cam01 vì đổi yaw 180° có thể giữ nguyên đường bao.
- **Sequence 03, track 4 và 6** cùng nhảy khoảng 8,45 m trong 0,1 s ở frame 11→12. Khi ghép chéo, khoảng cách 4→6 chỉ 0,099 m và 6→4 chỉ 0,061 m. Tại frame 12, hai hộp vẫn có 375 và 365 điểm LiDAR. Hai cờ tốc độ có thể cùng bắt nguồn từ một lần đổi ID (LBL). Giữ hai dòng cờ riêng để tính precision.
- **Sequence 04, track 90** có 0 điểm trong hộp sau khi lọc mặt đường ở cả 8 frame từ 4 đến 11. Cần kiểm tra ảnh để phân biệt hộp ma với vùng cảm biến bị che.

P3 đã chạy lại bộ kiểm trên gói practice cho 01–04. Bốn bảng sức khỏe và bốn tệp cờ khớp bản nhóm trước khi đánh dấu xác nhận. Cả ba số đo P2 đều khớp sau khi làm tròn một chữ số thập phân. Các phép tính trên dùng JSON, PCD và số đo của checker, không phát sinh lượt xem ảnh.

## Quỹ xem và điều kiện khóa

Đã ghi 3/30 lượt, còn 27 theo nhật ký. Sequence 01, 02, 03, 04 lần lượt dùng 0, 3, 0, 0 lượt. Mỗi track 8, 1, 7 của sequence 02 dùng một lượt. Giới hạn là 10 lượt/sequence và 3 lượt/track. Chỉ tính một lần cho cùng sequence, frame và camera.

Trước khi khóa, P3 đối chiếu từng lượt với reviewer, track, lý do và phát hiện. P2 cập nhật kết quả từng cờ để P3 tính lại precision. Chỉ gắn `lock-d27` sau khi đủ bằng chứng và qua checkpoint `flags`. Giữ phần quỹ còn lại cho sequence 05.

Nguồn gồm [ngưỡng](thresholds.yaml), [cờ 01](flags_01.csv), [02](flags_02.csv), [03](flags_03.csv), [04](flags_04.csv), [sức khỏe 03](track_health_03.csv) và [mã bộ kiểm tra](../scripts/fusion_checks_l2.py).
