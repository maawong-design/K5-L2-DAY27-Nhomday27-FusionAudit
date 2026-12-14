# Báo cáo cá nhân — Hoàng Quang Trường (2A202603347)

## 1. Thông tin thành viên

- Họ tên và MSSV — Hoàng Quang Trường · 2A202603347
- Email GitHub — 352847425+truonghoangg25@users.noreply.github.com
- P3 — Trưởng nhật ký, điều phối nhóm và phụ trách sequence 03.

## 2. Đóng góp và nhận định

Tôi đối chiếu sáu lượt trong nhật ký với tám cờ của nhóm. P1 dùng một ảnh làm mốc và hai ảnh kiểm cờ, ghi nhận đúng 2/2 cờ. P2 xem ba ảnh đối chứng trên sequence 02, nơi checker không báo cờ. Vì thế mẫu số precision hiện là 2 dù quỹ đã dùng 6 lượt. Tôi đối chiếu hai cờ P2 đã đánh dấu trong [flags_01.csv](../../ket-qua/flags_01.csv) với các dòng 5–7 của nhật ký. Cả hai đều khớp kết luận của P1. Sáu cờ ở sequence 03 và 04 vẫn chờ kiểm tra trực quan.

**Ngưỡng đề xuất giữ lại.** Trong 40 track đủ 20 frame, 24 track chậm có tốc độ trung vị cao nhất 0,75 m/s và 16 track nhanh có tốc độ thấp nhất 6,77 m/s. Mốc 1 m/s do P1 đề xuất nằm giữa hai nhóm. Với sequence 03, mốc này xếp track 1–6 vào nhóm đỗ và 7–10 vào nhóm chạy. Track 90 của sequence 04 chỉ có 8 frame nên không nằm trong mẫu 40 track.

**Điều chỉnh nhận định.** Nếu chỉ xếp theo độ lệch, track 8 ở frame 10 của sequence 02 đáng nghi nhất với 18,7 px. Theo P2, xe ở cách khoảng 4 m, bị cắt mép dưới nhưng khung vẫn bám thân xe. Vì vậy tôi chuyển trọng tâm từ độ lệch lớn nhất của một xe sang so sánh xe chạy với xe đỗ trong cùng ảnh qua nhiều frame.

**Kiểm tra bốn cờ trên dữ liệu CVAT Job 1.** Tôi đối chiếu 200 cuboid, 60 bộ thông số camera và 20 tệp LiDAR của sequence 03. Bảng dưới ghi kết quả kiểm tra bằng số liệu. Chưa có lượt xem ảnh P3 trong nhật ký.

| Cờ | Kết quả đo | Nhận định cần đối chiếu trên ảnh |
| --- | --- | --- |
| cam05, frame 0–9 | Chênh lệch giữa hai nhóm xe là 9,67 px. Khi so phát hiện 2D tại t với cuboid tại t+2, trung vị sai lệch xe chạy giảm từ 10,02 còn 1,58 px trên 23 mẫu. | Cả 23 mẫu đều cải thiện trên cam05. Không mẫu nào cải thiện trên cam01 và cam03. Nghi lệch đồng bộ khoảng 0,2 giây. |
| Track 2, frame 6–9 | Yaw đổi từ −180° sang 0° tại frame 6 rồi về −180° tại frame 10. Hộp chứa 363–388 điểm LiDAR trong đoạn bị báo. | Nghi lật hướng nhãn. Cần so đầu xe với hướng cuboid vì đường bao có thể giữ nguyên. |
| Track 4, frame 11→12 | Tốc độ 84,46 m/s. Tâm chiếu trên cam01 dịch từ x = 718 đến 787 px. Tâm 3D cũ chỉ cách tâm mới của track 6 khoảng 0,099 m trên mặt phẳng ngang. | Kiểm tra xe phía trái có chuyển từ ID 4 sang 6 hay không. |
| Track 6, frame 11→12 | Tốc độ 84,44 m/s. Tâm chiếu dịch ngược từ x = 787 về 722 px. Ghép sang track 4 chỉ lệch 0,061 m. | Hai hộp đổi cả vị trí lẫn chiều dài cho nhau. Nghi cùng một lỗi đổi ID, cần kết luận riêng cho từng cờ. |

**Dấu hiệu phân biệt đáng tin nhất.** So sánh hai nhóm xe trên cùng camera qua mốc chuyển tiếp. Ở 01/cam03, cả hai nhóm cùng tăng khoảng 18 px từ frame 7 sang 8. Ở 03/cam05, trung vị theo frame của xe đỗ chỉ thay đổi từ 2,06 lên 2,29 px giữa hai nửa chuỗi, trong khi xe chạy giảm từ 12,62 xuống 4,68 px. Trường hợp đầu nghi hiệu chuẩn, trường hợp sau nghi đồng bộ.

## 3. Bằng chứng và điều phối

- [Nhật ký](../../ket-qua/audit_log.csv), dòng 2–4 — P2 xem ảnh, P3 ghi lại. Dòng 5–7 do P1 bổ sung. Tôi tính lại các độ lệch ở frame 7 và 8, đối chiếu chiều dài track 3 và lưu ý hộp chiếu bị cắt ở mép cam03.
- [Bảng kiểm](../../ket-qua/check_report.md) — tổng hợp bốn sequence, nêu lý do giữ ngưỡng và phân biệt cờ với lượt đối chứng.
- [Cờ 03](../../ket-qua/flags_03.csv), dòng 2–5 và [sức khỏe 03](../../ket-qua/track_health_03.csv) — đối chiếu tốc độ, yaw và khoảng frame trước khi xem ảnh.
- Mốc 40 phút kiểm ngưỡng cùng P1. Mốc 80 phút đối chiếu nhật ký với P2 và kiểm checkpoint trước khi khóa. Mốc 95 phút kiểm kết quả hold-out sau khóa. Mốc 135 phút chuyển tình trạng chưa xác minh cho P4 để giữ Hold và nêu điều kiện kiểm lại.
- AI hỗ trợ tổng hợp CSV, đọc mã và soạn báo cáo. Đã chạy lại checker trên 01–04 và đối chiếu đủ 8 tệp kết quả. Các số đo P2 tính lại lần lượt là 18,72 px, 7,56 px và 8,10 px. Chỉ tính các cờ có kết luận từ người xem trong nhật ký. Không đưa ảnh vào AI.

## 4. Exit ticket

1. **Xe đỗ khớp nhưng xe chạy lệch 10 px. Nghi lỗi gì, mã nào?**

   Nghi lệch đồng bộ Camera–LiDAR. Trong khoảng chênh thời gian lấy mẫu, xe chạy đổi vị trí còn xe đỗ gần như đứng yên. Chọn SNS nếu lệch từ đồng hồ hoặc thời điểm thu cảm biến, PRC nếu khâu xử lý ghép sai frame. Một ảnh chưa đủ để phân biệt hai nguyên nhân.

2. **Vì sao khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để kiểm tra khả năng áp dụng quy tắc đã chọn trên 01–04. Nếu xem kết quả rồi chỉnh ngưỡng, đánh giá sẽ thiên lệch. Tag khóa giữ lại đúng phiên bản để đối chiếu với lần chạy duy nhất.

3. **Xe con bị báo 80 m/s. Hai nguyên nhân và cách phân biệt trong một lượt xem?**

   Hai giả thuyết là đổi ID giữa hai xe hoặc đặt sai tâm cuboid. Trước khi mở ảnh, lấy vị trí và ID từ dữ liệu 3D của frame trước. Chọn một camera thấy cả hai xe ở frame sau và chỉ mở ảnh đó. Nếu hai hộp đều bám xe nhưng ID đi theo xe còn lại, nghi đổi ID. Nếu một hộp lệch khỏi thân xe và cụm điểm, nghi sai tâm. Cả hai thuộc LBL nếu xác nhận là lỗi nhãn. Nếu xe bị che, giữ trạng thái chưa xác minh.
