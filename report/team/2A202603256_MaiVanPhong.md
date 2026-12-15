# Báo cáo cá nhân — Mai Văn Phong (2A202603256)

## 1. Thông tin thành viên

- Họ tên: Mai Văn Phong
- MSSV: 2A202603256
- Email: Chưa cung cấp
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline

## 2. Phần việc phụ trách và đóng góp cụ thể

- Tổng hợp bảng sức khỏe track của sequence 01–04 và chuẩn bị đề xuất ngưỡng trong `ket-qua/thresholds.yaml`.
- Căn cứ đề xuất: 24/40 track đủ 20 frame có tốc độ dưới 1 m/s (cao nhất 0,75 m/s), còn 16 track có tốc độ từ 6,77 m/s trở lên; 39/40 track có `size_cv` dưới 0,05; một track có yaw jump 180°.
- Số liệu kiểm tra bổ sung: 10/240 mẫu moving-minus-static vượt 6 px, đều thuộc sequence 03/cam05; 2/767 bước liên tiếp vượt 50 m/s; sequence 04/track 90 thiếu ít nhất 10 điểm LiDAR trong 8 frame liên tiếp.
- Một cờ đã xem trên CVAT: Chưa xem. API local xác nhận CVAT 2.84.0; các cờ T3 đã được sinh nhưng chưa đánh dấu đã xem/đúng-sai vì API task yêu cầu đăng nhập và chưa có phiên CVAT được xác thực.
- Một lần đổi ý khi thấy số liệu mới: Chưa có; ngưỡng mới là đề xuất ban đầu dựa trên health tables và cần được nhóm rà soát.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So độ lệch của xe đỗ với xe chạy trên cùng camera. Calibration làm cả hai lệch tương tự; lệch đồng bộ thường để xe đỗ khớp hơn và làm xe chạy lệch theo tốc độ.

## 3. Bằng chứng

- `ket-qua/track_health_01.csv` đến `ket-qua/track_health_04.csv`: đầu ra bảng sức khỏe do labkit sinh.
- `ket-qua/thresholds.yaml`: ngưỡng đã được khóa tại tag `lock-d27` trước lần chạy holdout.
- `ket-qua/flags_01.csv` đến `ket-qua/flags_04.csv`: nhóm đã xác nhận 8/8 cờ; tôi không trực tiếp xem các ảnh đó.
- `ket-qua/audit_log.csv` và `ket-qua/check_report.md`: nhật ký chung có 15 lượt tổng cộng; 11 lượt sequence 01–04 cho precision 8/8 trên các cờ đã xem.
- `TEAM.md`: thông tin P1; tôi chưa trực tiếp xác nhận ba nhân chứng trên giao diện CVAT. T1 vẫn cần mở task sequence 01 và đối chiếu frame 0.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nghi lệch đồng bộ thời gian vì sai lệch phụ thuộc chuyển động, không ảnh hưởng xe đỗ. Mã nguyên nhân có thể là `SNS` (cảm biến/đồng bộ) hoặc `PRC` (xử lý thời gian).

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để đánh giá hold-out bằng ngưỡng đã chọn trên sequence 01–04, tránh điều chỉnh ngưỡng sau khi biết kết quả sequence 05 và giữ phép kiểm tra độc lập.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể là ID swap khiến track nhảy sang xe khác, hoặc cuboid/nhãn bị đặt sai vị trí giữa hai frame. Mở camera của track tại cặp frame bị gắn cờ, đối chiếu hướng đi của xe với frame trước/sau và điểm LiDAR trong cuboid; nếu đối tượng đổi xe thì nghi ID swap, nếu box lệch khỏi cùng chiếc xe thì nghi lỗi vị trí nhãn.
