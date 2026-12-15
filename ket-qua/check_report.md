# Kiểm tra cờ Camera–LiDAR · Sequence 01–05

**Trên sequence 01–04, người xem xác nhận đúng 8/8 cờ trên 11 lượt mở ảnh.** Sequence 01 có 2 cờ, sequence 03 có 4 và sequence 04 có 2. Sequence 02 chỉ có lượt đối chứng. Precision dựa trên [nhật ký](audit_log.csv), không đo được số lỗi bỏ sót. P2 đã cập nhật cờ 01, 03 và 04. Kết luận cho [bốn cờ 03](flags_03.csv) nằm ở dòng 9–12 của nhật ký.

## Kết quả theo luật trên sequence 01–04

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Vị trí và số đo |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03, frame 8–19, 1,10° so với ngưỡng 0,5° |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | Track 3, frame 10–19, chiều dài thay đổi 25% so với ba frame đầu |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05, frame 0–9, chênh lệch 9,7 px so với ngưỡng 6 px |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | Track 2, frame 6–9, bước nhảy yaw lớn nhất 180° so với ngưỡng 120° |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 và 6, frame 11→12, mỗi track 84 m/s so với ngưỡng 50 m/s |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 5, frame 0–19, dài 9,50 m so với giới hạn 6 m |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 90, frame 4–11, dưới 10 điểm LiDAR trong 8 frame |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | **2 + 0 + 4 + 2 cờ** |

Mỗi loại có dưới ba cờ nên nhóm kiểm tra toàn bộ. Sáu hàm kiểm sinh bảy tên cờ vì `size_drift` còn phát hiện `yaw_flip`. Hai cờ tốc độ thuộc hai track riêng nhưng cùng phản ánh một lần đổi ID. Ảnh làm mốc và ảnh đối chứng chỉ tính vào quỹ xem.

## Sequence 01 · Đối chiếu ba lượt của P1

- **Hiệu chuẩn, dòng 5–6.** Frame 7 là mốc. Sang frame 8 trên cam03, độ lệch của track 6 đỗ tăng từ 1,73 lên 19,21 px, track 7 chạy từ 3,03 lên 23,64 px. P1 xác nhận một cờ `calib_step` cho cả đoạn 8–19.
- **Kích thước, dòng 7.** P1 xác nhận `size_drift` ở track 3. Chiều dài cuboid tăng từ 4,35 m lên 5,44 m tại frame 10 và giữ đến frame 19. Trên cam03 ở frame 10, hộp chiếu trải từ x ≈ 1862 đến 2260 px trong ảnh rộng 1920 px. Chỉ thấy một phần xe ở mép phải, nên căn cứ định lượng cho mức tăng 25% là kích thước 3D.

## Sequence 02 · Ba lượt đối chứng của P2

| Dòng nhật ký | Ảnh và track | Độ lệch | Quan sát của P2 |
| --- | --- | ---: | --- |
| 2 | cam03, frame 10, track 8 chạy | 18,7 px | Xe cách khoảng 4 m, bị cắt ở mép dưới. Khung chiếu vẫn bám thân xe. |
| 3 | cam05, frame 11, track 1 đỗ | 7,6 px | Khung chiếu bám xe đỗ. Chưa thấy dấu hiệu lệch hiệu chuẩn ở ảnh này. |
| 4 | cam03, frame 1, track 7 chạy | 8,1 px | Xe sát mép phải và chồng track 9. Xe chạy 8 và xe đỗ 4, 6 cùng ảnh đều khớp. |

**Đề xuất giữ ngưỡng hiện tại.** Số đo 18,7 px thuộc một xe ở một ảnh. Luật đồng bộ xét chênh lệch giữa hai nhóm trên cùng camera trong ít nhất ba frame liên tiếp. Ba lượt đối chứng chưa cho thấy lý do hạ ngưỡng và cũng chưa đủ để loại trừ lỗi ở những ảnh khác. P3 chưa thay đổi ngưỡng.

## Phân biệt hiệu chuẩn và đồng bộ

**P2 đo trên toàn đoạn, P3 tính lại và khớp cả 8 giá trị.** Hai cột xe đỗ và xe chạy là trung vị của tất cả độ lệch trong từng nhóm, gộp các track và frame trong đoạn. Độ lệch là khoảng cách từ tâm hộp chiếu tới tâm phát hiện 2D gần nhất. Theo `thresholds.yaml`, track có tốc độ trung vị trên 1 m/s thuộc nhóm xe chạy.

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Nhận định từ số đo |
| --- | --- | --- | ---: | ---: | --- |
| 01 | cam03 | 0–7 | 1,4 | 2,9 | Mốc trước khi xuất hiện cờ |
| 01 | cam03 | **8–19** | **18,7** | **20,5** | Hai nhóm cùng tăng mạnh, nghi lệch hiệu chuẩn |
| 03 | cam05 | **0–9** | **1,9** | **12,5** | Xe đỗ lệch ít, xe chạy lệch nhiều, nghi lệch đồng bộ thời gian |
| 03 | cam05 | 10–19 | 2,1 | 5,0 | Xe chạy vẫn lệch hơn, nhưng chênh lệch đã giảm |

**Hiệu chuẩn · 01/cam03.** Từ frame 7 sang 8, độ lệch trung vị xe đỗ tăng từ 1,46 lên 19,09 px và xe chạy từ 3,49 lên 22,17 px. Cả hai cùng tăng khoảng 18 px, phù hợp với lỗi hiệu chuẩn (SNS). Cần kiểm tra hướng lệch trên ảnh vì khoảng cách do checker trả về không có dấu.

**Đồng bộ · 03/cam05.** Chênh lệch giữa hai nhóm vượt 6 px ở 10/10 frame đầu và 0/10 frame sau. Từ frame 9 sang 10, chênh lệch giảm từ 7,67 xuống 4,09 px. Dấu hiệu này phù hợp với lệch đồng bộ. Cần đối chiếu thời điểm thu và cách ghép frame để phân biệt SNS với PRC.

### Đối chiếu với cách tính của checker

Luật `moving_only` lấy trung vị xe chạy trừ trung vị xe đỗ **trong từng frame**, rồi lấy trung vị của các hiệu trên đoạn bị cờ. Vì vậy, cờ 03/cam05 ghi **9,67 px** (làm tròn thành 9,7 px), còn phép trừ hai trung vị gộp của P2 cho 12,5 − 1,9 = 10,6 px. Hai bảng dưới đây dùng trung vị theo thời gian cho từng cột, kể cả cột chênh lệch.

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Chạy − đỗ (px) |
| --- | --- | --- | ---: | ---: | ---: |
| 01 | cam03 | 0–7 | 1,62 | 3,09 | 0,96 |
| 01 | cam03 | 8–19 | 18,78 | 20,41 | 2,06 |
| 03 | cam05 | 0–9 | 2,06 | 12,62 | 9,67 |
| 03 | cam05 | 10–19 | 2,29 | 4,68 | 2,42 |

**Đối chiếu trên CVAT.** Ở 01/cam03 frame 10, script đo track 6 đỗ lệch 18,35 px và track 7 chạy lệch 20,53 px. P1 đã mở ảnh này để kiểm track 3. Ở 03/cam05, P3 chọn frame 6 để so track 8 chạy với track 6 đỗ. Frame 3 do P2 đề xuất chỉ được tính bằng script.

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

## Sequence 03 · Bốn lượt kiểm tra của P3

| Dòng nhật ký | Ảnh | Kết quả trực quan và số đo đối chiếu |
| --- | --- | --- |
| 9 | cam05, frame 6 | P3 xác nhận lệch đồng bộ. Xe chạy 8 lệch 24,48 px so với 3,41 px ở xe đỗ 6. |
| 10 | cam01, frame 6 | P3 xác nhận hướng hộp track 2 bị đảo so với đầu xe. Yaw nhảy 180°. |
| 11 | cam01, frame 11 | Mốc trước khi đổi ID. Track 4 ở bên trái track 6. |
| 12 | cam01, frame 12 | P3 xác nhận hai xe đổi ID cho nhau. Cả hai cờ tốc độ đều đúng. |

### Thử dịch thời gian trên dữ liệu Job 1

P3 đối chiếu 200 cuboid, 60 bộ thông số camera và 20 tệp LiDAR của CVAT với gói practice. Tại mỗi frame t từ 2 đến 9, chọn phát hiện 2D gần tâm chiếu nhất của từng xe chạy. Giữ nguyên phát hiện đó và thử chiếu cùng track ở các frame từ t−2 đến t+3. Chỉ giữ mẫu có hộp nằm trọn trong khung ở cả sáu thời điểm.

| Camera | Số mẫu | Trung vị tại t (px) | Trung vị tại t+2 (px) | Mẫu giảm sai lệch |
| --- | ---: | ---: | ---: | ---: |
| cam01 | 27 | 1,58 | 10,16 | 0/27 |
| cam03 | 27 | 2,10 | 11,94 | 0/27 |
| cam05 | 23 | 10,02 | 1,58 | 23/23 |

Trên cam05, sai lệch nhỏ nhất trong sáu phương án khi ghép phát hiện tại t với cuboid muộn hơn 2 frame, tương đương 0,2 giây. Kết quả củng cố giả thuyết lệch thời gian riêng trên cam05. Phép thử chỉ xét xe chạy, khác với luật so hai nhóm xe. Chưa xác định được nguyên nhân ở khâu thu hay ghép dữ liệu. Không tính phép thử này vào lượt xem hoặc precision. Khi chỉ xét track 7 và 9 ở frame 10–17, dịch +2 frame vẫn giảm sai lệch ở 14/16 mẫu cam05. Mốc 9 là cuối đoạn vượt ngưỡng, chưa đủ để kết luận đồng bộ đã trở lại bình thường.

### Kiểm tra nhãn và số điểm LiDAR

- **Sequence 03, track 2** giữ yaw −180° ở frame 5, chuyển sang 0° trong frame 6–9 rồi về −180° tại frame 10. Tốc độ trung vị 0,48 m/s. Bốn frame này có 363–388 điểm LiDAR trong hộp sau khi loại mặt đường. P3 xác nhận hướng bị đảo trên cam01 tại frame 6. Đường bao 2D không đổi khi quay hộp 180°.
- **Sequence 03, track 4 và 6** cùng nhảy khoảng 8,45 m trong 0,1 s ở frame 11→12. Khi ghép chéo, khoảng cách 4→6 chỉ 0,099 m và 6→4 chỉ 0,061 m. Trên cam01, tâm chiếu của track 4 chuyển từ x = 718 sang 787 px và track 6 từ 787 về 722 px. Chiều dài hai hộp 4,42 m và 4,48 m cũng đổi cho nhau. Tại frame 12, hai hộp vẫn có 375 và 365 điểm LiDAR. Hai cờ tốc độ cùng bắt nguồn từ một lần đổi ID (LBL). Giữ hai dòng cờ riêng để tính precision.

## Sequence 04 · Hai cờ trên cùng ảnh

P4 kiểm cam05 tại frame 7. [Hai nhận xét ban đầu](https://github.com/maawong-design/K5-L2-DAY27-Nhomday27-FusionAudit/blob/9164142/ket-qua/audit_log.csv#L8-L9) được gộp ở dòng 8 của nhật ký với track chính là 5. Ảnh này dùng một lượt và cung cấp hai kết luận riêng.

- **Track 5, size_plausible.** P4 thấy hộp dài hơn thân xe. P3 lọc điểm sát mặt đường và đo theo trục dọc của hộp ở frame 7. 377 điểm trải dài 4,77 m trong hộp dài 9,50 m. Kết quả ủng hộ kết luận sai kích thước nhãn (LBL).
- **Track 90, no_support.** P4 không thấy xe trong hộp. P3 tính lại và thấy 0 điểm sau khi lọc mặt đường ở cả 8 frame từ 4 đến 11. P4 xác nhận hộp ma, cần kiểm nguồn tạo nhãn để phân biệt LBL với MDL.

P3 đã chạy lại bộ kiểm trên gói practice cho 01–04. Bốn bảng sức khỏe và bốn tệp cờ khớp bản nhóm trước khi đánh dấu xác nhận. Cả ba số đo P2 đều khớp sau khi làm tròn một chữ số thập phân. Các phép tính trên dùng JSON, PCD và số đo của checker, không phát sinh lượt xem ảnh.

## Sequence 05 · Kết quả sau khóa

Tag `lock-d27` trỏ tới commit `2b3437c`. Ngưỡng không đổi sau khóa. P2 ghi nhận 4 lượt tại dòng 13–16 của [nhật ký](audit_log.csv). Trong [3 cờ hold-out](flags_holdout.csv), 2 cờ có kết luận và đều đúng. Precision trên các cờ đã kết luận là **2/2**. Cờ hiệu chuẩn vẫn để trống cả `checked` và `correct` vì quan sát và số đo chưa thống nhất.

| Luật | Ảnh đối chiếu | Kết quả |
| --- | --- | --- |
| implied_speed | cam05, frame 14→15 | Đúng 2/2. Track 3 và 8 đổi ID. Giữ ID cho bước nhảy 9,46 m và 9,09 m trong 0,1 s. Ghép chéo còn 0,04 m và 0,65 m. |
| calib_step | cam01, frame 11→12 | Chưa kết luận. Thay đổi 0,75° vượt ngưỡng 0,5°. Độ lệch track 4 tăng từ 3 lên 14,6 px và track 8 từ 6 lên 16,5 px, nhưng P2 thấy frame 12 khớp hơn. Giữ Hold cho cam01 frame 12–19, chờ người thứ hai đối chiếu lại hai ảnh. |

## Quỹ xem sau khóa

Đã dùng **15/30 lượt**, còn 15. Sequence 01–05 lần lượt dùng 3, 3, 4, 1 và 4 lượt. Track 6 của sequence 01 và track 8 của sequence 05 dùng 2 lượt mỗi track. Không track nào vượt 3 lượt và không sequence nào vượt 10 lượt. Xem lại cùng ảnh không tính thêm lượt.

Nguồn gồm [ngưỡng](thresholds.yaml), [cờ 01](flags_01.csv), [02](flags_02.csv), [03](flags_03.csv), [04](flags_04.csv), [sức khỏe 03](track_health_03.csv) và [mã bộ kiểm tra](../scripts/fusion_checks_l2.py).
