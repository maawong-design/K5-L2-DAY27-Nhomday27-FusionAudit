# Báo cáo cá nhân — Nguyễn Nhân Thành Long (2A202603310)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Nhân Thành Long
- MSSV: 2A202603310
- Email: longnguyen5324@gmail.com
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp), phụ trách sequence 02 trên CVAT local.

## 2. Phần việc phụ trách và đóng góp cụ thể

**Chuẩn bị máy và dữ liệu.** Tạo môi trường Python riêng cho Day 27 và cài `requirements.txt`. Nâng CVAT local từ 2.83 lên 2.85.0, sao lưu ba volume `db`, `data`, `keys` trước khi chuyển. Đóng gói `seq01..04.zip` ra ngoài repo (`../d27-cvat/`) và tạo task `D27-NHOMDAY27-seq02` kèm cuboid nạp sẵn. `check_setup.py` báo sẵn sàng.

**Chạy lệnh và giữ tên tệp.** Chạy `labkit --health` cho sequence 01–04. Bốn bảng `track_health_0N.csv` của tôi khớp từng dòng với bản P1 đưa lên. Sau khi P1 đẩy `thresholds.yaml`, tôi chạy lại `fusion_checks_l2.py` với đúng ngưỡng đó. Kết quả trùng hoàn toàn với `flags_01..04.csv` của nhóm, tổng 8 cờ: 2 ở seq01, 0 ở seq02, 4 ở seq03, 2 ở seq04.

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Giữ `moving_px: 6.0`. Ở seq02, độ lệch trung vị theo camera là 1,6–3,1 px. Xe chạy và xe đỗ chênh nhau không quá 1,5 px. Hạ `moving_px` xuống 4 vẫn ra 0 cờ, vì chênh lệch lớn nhất (khoảng 5 px) chỉ có ở frame 1, chưa đủ `calib_min_frames: 3`. Sequence này 0 cờ vì dữ liệu sạch, không phải vì ngưỡng lỏng. Trong khi đó, seq03 cam05 có chênh lệch trung vị 9,7 px suốt frame 0–9, nên mốc 6 px vẫn tách được đuôi phân bố.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):** Seq02 không có cờ nên tôi xem 3 lượt đối chứng (dòng 2–4 của `audit_log.csv`). Lượt rõ nhất: `sequence_02`, frame 1, track 7, cam03. Đây là xe chạy lệch 8,1 px ở đầu chuỗi, được chọn để dò lệch đồng bộ. Trên ảnh, hộp của track 7 nhìn lệch rõ. Nhưng xe nằm sát mép phải (hộp x 1608–1920) và chồng lên track 9. Trong cùng ảnh, track 8 (xe chạy) và track 4, 6 (xe đỗ) ở vùng giữa đều khớp. Vậy nghi ngờ lệch đồng bộ là **sai**: độ lệch nhìn thấy đến từ mép ảnh, nơi CVAT không tính méo ống kính, và từ hai xe chồng nhau.
- **Một lần đổi ý khi thấy số liệu mới:** Lúc đầu tôi coi track 8 ở seq02 (frame 10, cam03, lệch 18,7 px, lớn nhất sequence) là dấu hiệu lỗi nhãn. Khi tính hộp chiếu, tôi thấy xe chỉ cách 4,1 m và hộp kéo tới y = 1416, trong khi ảnh cao 1020 px. Xe bị cắt ở mép dưới, nên tâm detection 2D (chỉ phần trong ảnh) lệch khỏi tâm hộp chiếu, dù khung vẫn bám thân xe. Cùng ảnh đó, các xe khác chỉ lệch 0,6–1,5 px. Tôi bỏ lượt dự định xem track 8 ở cam01 frame 8, vì xe cách 5,8 m và cũng chạm mép dưới, cùng nguyên nhân. Từ đó tôi chuyển sang so xe chạy với xe đỗ trong cùng ảnh, thay vì nhìn một xe có độ lệch lớn nhất.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So trung vị độ lệch của xe đỗ và xe chạy trên cùng camera, trước và sau mốc thay đổi. Seq01 cam03 từ frame 8: xe đỗ 18,7 px, xe chạy 20,5 px (trước đó 1,4 và 2,9). Cả hai cùng nhảy khoảng 18 px nên là **calibration**. Seq03 cam05 ở frame 0–9: xe đỗ 1,9 px, xe chạy 12,5 px. Chỉ xe chạy lệch nên là **đồng bộ thời gian**. Tôi bổ sung thêm IoU giữa hộp chiếu và hộp detection: seq02 có trung vị 0,93–0,95 ở cả ba camera, còn seq01 cam03 chỉ 0,71.

## 3. Bằng chứng

- `ket-qua/audit_log.csv` dòng 2–4: ba lượt reviewer P2 trên seq02 (frame 10/track 8/cam03, frame 11/track 1/cam05, frame 1/track 7/cam03). P3 ghi theo mô tả của tôi. Seq02 dùng 3/10 lượt, không lỗi nào được xác nhận → đề xuất **Release** cả ba camera của seq02.
- `ket-qua/track_health_01..04.csv` và `ket-qua/flags_01..04.csv`: tôi chạy lại và đối chiếu khớp với bản trong repo.
- Bảng trung vị xe đỗ / xe chạy cho seq01 cam03 và seq03 cam05 gửi P3 để đưa vào `ket-qua/check_report.md`.
- Cột `checked` và `correct` trong `flags_01`, `flags_03`, `flags_04`: tôi điền theo kết luận của P1, P3 và P4 trong `audit_log.csv`. Kết quả 8/8 cờ đúng.
- `ket-qua/flags_holdout.csv`: chạy `sequence_05` một lần sau tag `lock-d27` với ngưỡng đã khóa, ra 3 cờ. Tôi xem 4 lượt trên CVAT (cam01 frame 11, 12 và cam05 frame 14, 15):
  - Track 3 và 8, `implied_speed` ở frame 14→15: **đúng**, hai xe đổi ID cho nhau. Lần xem đầu tôi không nhận ra, vì hộp vẫn ôm đúng xe. Đối chiếu vị trí theo `track_id` (giữ ID nhảy 9,46 m và 9,09 m, ghép chéo còn 0,04 m và 0,65 m) rồi xem lại thì mới thấy số track đổi chỗ.
  - cam01, `calib_step` ở frame 12–19: **chưa xác nhận**. Số đo cho thấy xe đỗ tăng từ 2,3 lên 13,4 px và xe chạy từ 2,1 lên 12,4 px, nhưng khi xem ảnh tôi thấy frame 12 khớp hơn frame 11. Vì hai nguồn trái nhau nên tôi để trống cờ và đề xuất **Hold** đến khi có người thứ hai xem lại.
- Dùng AI: AI hỗ trợ viết script đo số liệu (độ lệch theo camera, IoU, vị trí hộp chiếu), đọc mã checker và soạn báo cáo. Mọi con số được đối chiếu bằng cách chạy lại script của repo. Mọi kết luận về ảnh trong báo cáo là do tôi tự xem trên CVAT.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR. Xe đỗ không di chuyển nên dù ảnh và point cloud lệch thời điểm vẫn khớp. Xe chạy đã đi thêm một đoạn trong khoảng lệch đó, nên hộp trượt khỏi thân xe, càng nhanh càng lệch. Không phải calibration, vì calibration làm xe đỗ và xe chạy lệch như nhau. Mã nguyên nhân: **SNS** nếu lệch ở đồng hồ hoặc thời điểm chụp của cảm biến, **PRC** nếu khâu xử lý ghép ảnh với nhầm frame LiDAR. Như seq03 cam05: xe đỗ 1,9 px, xe chạy 12,5 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là dữ liệu giữ lại để kiểm xem bộ ngưỡng chọn từ 01–04 có dùng được trên dữ liệu mới hay không. Nếu chạy 05 rồi mới chỉnh ngưỡng cho vừa kết quả, ngưỡng sẽ bị "học" theo chính bài kiểm tra và đánh giá không còn khách quan. Tag `lock-d27` ghi lại đúng commit ngưỡng trước khi chạy, và 05 chỉ được chạy một lần với ngưỡng đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) **Đổi ID**: hai xe gần nhau bị tráo track ID giữa hai frame, nên tâm "một xe" nhảy vài mét trong 0,1 s. (2) **Hộp đặt sai vị trí** ở một frame: cuboid bị kéo lệch khỏi xe thật. Trước khi mở ảnh, tính bằng số: nếu ghép chéo ID thì khoảng nhảy còn rất nhỏ (như seq03 track 4 và 6: 8,45 m khi giữ ID, khoảng 0,1 m khi ghép chéo), nên nghi đổi ID. Sau đó chỉ mở một ảnh ở frame sau, trên camera thấy cả hai xe. Nếu hai hộp đều bám xe nhưng số ID nằm trên xe kia thì là đổi ID. Nếu một hộp lệch khỏi thân xe và cụm điểm thì là hộp sai vị trí. Cả hai đều là lỗi nhãn, **LBL**.
