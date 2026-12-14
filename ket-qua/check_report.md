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

- **01, cam03** — Đối chiếu xe đỗ và xe chạy hai phía mốc frame 8. Nếu cả hai nhóm cùng dịch theo một hướng và duy trì đến frame 19, ưu tiên kiểm tra hiệu chuẩn (SNS).
- **03, cam05** — Trong từng frame 0–9, checker lấy trung vị độ lệch xe chạy trừ trung vị xe đỗ. Trung vị của 10 hiệu bằng **9,7 px**. Nếu xe đỗ khớp và xe chạy lệch theo tốc độ, ưu tiên kiểm tra đồng bộ (SNS hoặc PRC). Đối chiếu thêm frame 10 ngay sau đoạn bị báo.
- **Giới hạn số liệu** — Cần bảng độ lệch theo camera, frame và track để tính riêng trung vị hai nhóm. Cột `median_residual_px` của bảng sức khỏe gộp các camera và frame theo track. Không thể suy ra hai trung vị trên cam05 từ hiệu 9,7 px hoặc lấy số đo ở hai ảnh khác nhau của P2 để thay thế.

## Quỹ xem và điều kiện khóa

Đã ghi 3/30 lượt, còn 27 theo nhật ký. Sequence 01, 02, 03, 04 lần lượt dùng 0, 3, 0, 0 lượt. Mỗi track 8, 1, 7 của sequence 02 dùng một lượt. Giới hạn là 10 lượt/sequence và 3 lượt/track. Chỉ tính một lần cho cùng sequence, frame và camera.

Trước khi khóa, P3 đối chiếu từng lượt với reviewer, track, lý do và phát hiện. P2 cập nhật kết quả từng cờ để P3 tính lại precision. Chỉ gắn `lock-d27` sau khi đủ bằng chứng và qua checkpoint `flags`. Giữ phần quỹ còn lại cho sequence 05.

Nguồn gồm [ngưỡng](thresholds.yaml), [cờ 01](flags_01.csv), [02](flags_02.csv), [03](flags_03.csv), [04](flags_04.csv), [sức khỏe 03](track_health_03.csv) và [mã bộ kiểm tra](../scripts/fusion_checks_l2.py).
