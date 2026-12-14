# Báo cáo cá nhân — Hoàng Quang Trường (2A202603347)

## 1. Thông tin thành viên

- Họ tên và MSSV — Hoàng Quang Trường · 2A202603347
- Email GitHub — 352847425+truonghoangg25@users.noreply.github.com
- P3 — Trưởng nhật ký, điều phối nhóm và phụ trách sequence 03.

## 2. Đóng góp và nhận định

Tôi tổng hợp ba lượt đối chứng do P2 gửi và đối chiếu với tám cờ của nhóm. Sequence 02 không có cờ, vì vậy ba lượt này tiêu ngân sách xem ảnh nhưng không làm tăng số cờ đã kiểm. Tôi tách hai số đếm trong bảng kết quả để nhóm tránh ghi nhầm precision là 3/3.

**Ngưỡng đề xuất giữ lại.** Trong 40 track đủ 20 frame, 24 track chậm có tốc độ trung vị cao nhất 0,75 m/s và 16 track nhanh có tốc độ thấp nhất 6,77 m/s. Mốc 1 m/s do P1 đề xuất nằm giữa hai nhóm. Với sequence 03, mốc này xếp track 1–6 vào nhóm đỗ và 7–10 vào nhóm chạy. Track 90 của sequence 04 chỉ có 8 frame nên không nằm trong mẫu 40 track.

**Điều chỉnh nhận định.** Nếu chỉ xếp theo độ lệch, track 8 ở frame 10 của sequence 02 đáng nghi nhất với 18,7 px. Theo P2, xe ở cách khoảng 4 m, bị cắt mép dưới nhưng khung vẫn bám thân xe. Vì vậy tôi chuyển trọng tâm từ độ lệch lớn nhất của một xe sang so sánh xe chạy với xe đỗ trong cùng ảnh qua nhiều frame.

**Cờ cần xác minh trên CVAT.** Chưa có lượt P3 được xác nhận. Bốn cờ dưới đây là kết quả của checker. Cột cuối nêu cách kiểm, chưa phải kết luận quan sát.

| Vị trí | Bằng chứng định lượng | Cách phân biệt nguyên nhân |
| --- | --- | --- |
| cam05, frame 0–9 | Chênh lệch xe chạy trừ xe đỗ 9,7 px, vượt ngưỡng 3,7 px | Frame 5, xe đỗ 6 lệch 2,39 px và xe chạy 7 lệch 10,64 px. Kiểm tra hai xe trên cùng ảnh, so với frame 10 để nhận diện lệch đồng bộ. |
| Track 2, frame 6–9 | Yaw nhảy 180°, tốc độ trung vị 0,48 m/s | Yaw đổi từ −180° sang 0° tại frame 6 và trở lại −180° tại frame 10. So hướng đầu xe với cuboid vì đường bao có thể giữ nguyên. |
| Track 4 và 6, frame 11→12 | Cả hai cùng đạt 84 m/s trong một bước, trong khi trung vị chỉ 0,55 và 0,45 m/s | Giữ ID thì mỗi tâm nhảy khoảng 8,45 m trong 0,1 s. Ghép chéo 4→6 còn 0,099 m và 6→4 còn 0,061 m. Ở frame 12 hai hộp vẫn có 375 và 365 điểm LiDAR. Ưu tiên kiểm tra đổi ID trên cam01. |

**Dấu hiệu phân biệt đáng tin nhất.** So sánh hai nhóm xe trên cùng camera qua mốc chuyển tiếp. Ở 01/cam03, cả hai nhóm cùng tăng khoảng 18 px từ frame 7 sang 8. Ở 03/cam05, trung vị theo frame của xe đỗ chỉ thay đổi từ 2,06 lên 2,29 px giữa hai nửa chuỗi, trong khi xe chạy giảm từ 12,62 xuống 4,68 px. Trường hợp đầu nghi hiệu chuẩn, trường hợp sau nghi đồng bộ.

## 3. Bằng chứng và điều phối

- [Nhật ký](../../ket-qua/audit_log.csv), dòng 2–4 — P2 xem ảnh, P3 ghi lại. Ba tổ hợp ảnh khác nhau, mỗi track một lượt.
- [Bảng kiểm](../../ket-qua/check_report.md) — tổng hợp bốn sequence, nêu lý do giữ ngưỡng và phân biệt cờ với lượt đối chứng.
- [Cờ 03](../../ket-qua/flags_03.csv), dòng 2–5 và [sức khỏe 03](../../ket-qua/track_health_03.csv) — đối chiếu tốc độ, yaw và khoảng frame trước khi xem ảnh.
- Mốc 40 phút kiểm ngưỡng cùng P1. Mốc 80 phút đối chiếu nhật ký với P2 và kiểm checkpoint trước khi khóa. Mốc 95 phút kiểm kết quả hold-out sau khóa. Mốc 135 phút chuyển tình trạng chưa xác minh cho P4 để giữ Hold và nêu điều kiện kiểm lại.
- AI hỗ trợ tổng hợp CSV, đọc mã và soạn báo cáo. Đã chạy lại checker trên 01–04 và đối chiếu đủ 8 tệp kết quả. Các số đo P2 tính lại lần lượt là 18,72 px, 7,56 px và 8,10 px. Cần người xem xác minh các cờ trên CVAT trước khi tính precision. Không đưa ảnh vào AI.

## 4. Exit ticket

1. **Xe đỗ khớp nhưng xe chạy lệch 10 px. Nghi lỗi gì, mã nào?**

   Nghi lệch đồng bộ Camera–LiDAR. Trong khoảng chênh thời gian lấy mẫu, xe chạy đổi vị trí còn xe đỗ gần như đứng yên. Chọn SNS nếu lệch từ đồng hồ hoặc thời điểm thu cảm biến, PRC nếu khâu xử lý ghép sai frame. Một ảnh chưa đủ để phân biệt hai nguyên nhân.

2. **Vì sao khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để kiểm tra khả năng áp dụng quy tắc đã chọn trên 01–04. Nếu xem kết quả rồi chỉnh ngưỡng, đánh giá sẽ thiên lệch. Tag khóa giữ lại đúng phiên bản để đối chiếu với lần chạy duy nhất.

3. **Xe con bị báo 80 m/s. Hai nguyên nhân và cách phân biệt trong một lượt xem?**

   Hai giả thuyết là đổi ID giữa hai xe hoặc đặt sai tâm cuboid. Trước khi mở ảnh, lấy vị trí và ID từ dữ liệu 3D của frame trước. Chọn một camera thấy cả hai xe ở frame sau và chỉ mở ảnh đó. Nếu hai hộp đều bám xe nhưng ID đi theo xe còn lại, nghi đổi ID. Nếu một hộp lệch khỏi thân xe và cụm điểm, nghi sai tâm. Cả hai thuộc LBL nếu xác nhận là lỗi nhãn. Nếu xe bị che, giữ trạng thái chưa xác minh.
