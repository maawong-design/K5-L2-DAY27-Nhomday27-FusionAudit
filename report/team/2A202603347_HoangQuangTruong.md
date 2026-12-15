# Báo cáo cá nhân — Hoàng Quang Trường (2A202603347)

## 1. Thông tin thành viên

- Họ tên và MSSV — Hoàng Quang Trường · 2A202603347
- Email GitHub — 352847425+truonghoangg25@users.noreply.github.com
- P3 — Trưởng nhật ký, điều phối nhóm và phụ trách sequence 03.

## 2. Đóng góp và nhận định

Trên sequence 01–04, tôi đối chiếu 11 lượt xem với 8 cờ. P1 dùng 1 ảnh làm mốc và 2 ảnh kiểm cờ. P2 dùng 3 ảnh đối chứng trên sequence 02. P4 kiểm 2 cờ trên cùng ảnh cam05 tại frame 7 của sequence 04. Tôi gộp hai nhận xét của P4 thành một lượt ở dòng 8, giữ kết luận cho cả track 5 và 90. Tôi dùng 4 lượt trên sequence 03. Theo nhật ký, cả 8 cờ đều đúng. Hai cờ tốc độ của track 4 và 6 cùng xuất phát từ một lần đổi ID.

**Ngưỡng đề xuất giữ lại.** Trong 40 track đủ 20 frame, 24 track chậm có tốc độ trung vị cao nhất 0,75 m/s và 16 track nhanh có tốc độ thấp nhất 6,77 m/s. Mốc 1 m/s do P1 đề xuất nằm giữa hai nhóm. Với sequence 03, mốc này xếp track 1–6 vào nhóm đỗ và 7–10 vào nhóm chạy. Track 90 của sequence 04 chỉ có 8 frame nên không nằm trong mẫu 40 track.

**Điều chỉnh nhận định.** Nếu chỉ xếp theo độ lệch, track 8 ở frame 10 của sequence 02 đáng nghi nhất với 18,7 px. Theo P2, xe ở cách khoảng 4 m, bị cắt mép dưới nhưng khung vẫn bám thân xe. Vì vậy tôi chuyển trọng tâm từ độ lệch lớn nhất của một xe sang so sánh xe chạy với xe đỗ trong cùng ảnh qua nhiều frame.

**Kiểm tra bốn cờ trên dữ liệu CVAT Job 1.** Tôi đối chiếu 200 cuboid, 60 bộ thông số camera và 20 tệp LiDAR của sequence 03. Tôi kiểm tra trực quan bốn ảnh trên CVAT và ghi kết quả ở dòng 9–12 của nhật ký.

| Cờ | Kết quả đo | Kết luận trên CVAT |
| --- | --- | --- |
| cam05, frame 0–9 | Chênh lệch giữa hai nhóm xe là 9,67 px. Khi so phát hiện 2D tại t với cuboid tại t+2, trung vị sai lệch xe chạy giảm từ 10,02 còn 1,58 px trên 23 mẫu. | Đúng. Tại frame 6, xe chạy 8 lệch nhiều hơn xe đỗ 6 (24,48 so với 3,41 px). Dữ liệu phù hợp với lệch đồng bộ khoảng 0,2 giây. |
| Track 2, frame 6–9 | Yaw đổi từ −180° sang 0° tại frame 6 rồi về −180° tại frame 10. Hộp chứa 363–388 điểm LiDAR trong đoạn bị báo. | Đúng. Trên cam01 frame 6, hướng hộp ngược với đầu xe. |
| Track 4, frame 11→12 | Tốc độ 84,46 m/s. Tâm chiếu trên cam01 dịch từ x = 718 đến 787 px. Tâm 3D cũ chỉ cách tâm mới của track 6 khoảng 0,099 m trên mặt phẳng ngang. | Đúng. Trên cam01, xe mang ID 4 ở frame 11 chuyển sang ID 6 ở frame 12. |
| Track 6, frame 11→12 | Tốc độ 84,44 m/s. Tâm chiếu dịch ngược từ x = 787 về 722 px. Ghép sang track 4 chỉ lệch 0,061 m. | Đúng. Xe còn lại chuyển từ ID 6 sang ID 4 trong cùng hai ảnh. |

**Dấu hiệu phân biệt đáng tin nhất.** So sánh hai nhóm xe trên cùng camera qua mốc chuyển tiếp. Ở 01/cam03, cả hai nhóm cùng tăng khoảng 18 px từ frame 7 sang 8. Ở 03/cam05, trung vị theo frame của xe đỗ chỉ thay đổi từ 2,06 lên 2,29 px giữa hai nửa chuỗi, trong khi xe chạy giảm từ 12,62 xuống 4,68 px. Trường hợp đầu nghi hiệu chuẩn, trường hợp sau nghi đồng bộ.

**Sau khóa.** Tôi ghi 4 lượt của P2 vào dòng 13–16 của [nhật ký](../../ket-qua/audit_log.csv), nâng tổng số ảnh đã mở lên 15/30. Tôi đối chiếu [ba cờ sequence 05](../../ket-qua/flags_holdout.csv) với nhận xét của P2. Hai cờ tốc độ đúng do track 3 và 8 đổi ID tại frame 14→15. Precision là 2/2 trên các cờ đã có kết luận.

Cờ hiệu chuẩn cam01 vẫn chưa có kết luận. P2 thấy frame 12 khớp hơn frame 11 dù độ lệch của track 4 tăng từ 3 lên 14,6 px và track 8 tăng từ 6 lên 16,5 px. Tôi giữ cờ này ngoài mẫu số, phù hợp với [quyết định Hold của nhóm](../../ket-qua/decision.md) cho cam01 frame 12–19. Người thứ hai có thể xem lại hai ảnh đã mở mà không tốn thêm lượt.

## 3. Bằng chứng và điều phối

- [Nhật ký](../../ket-qua/audit_log.csv), dòng 2–4 — P2 xem ảnh, P3 ghi lại. Dòng 5–7 do P1 bổ sung. Tôi tính lại các độ lệch ở frame 7 và 8, đối chiếu chiều dài track 3 và lưu ý hộp chiếu bị cắt ở mép cam03.
- [Bảng kiểm](../../ket-qua/check_report.md) — tổng hợp riêng kết quả 01–04 và kết quả kiểm tra trên sequence 05, nêu lý do giữ ngưỡng và phân biệt cờ với lượt đối chứng.
- [Cờ 03](../../ket-qua/flags_03.csv), dòng 2–5 và [sức khỏe 03](../../ket-qua/track_health_03.csv) — đối chiếu tốc độ, yaw và khoảng frame trước khi xem ảnh.
- Mốc 40 phút kiểm ngưỡng cùng P1. Mốc 80 phút đối chiếu nhật ký với P2 và kiểm checkpoint trước khi khóa. Tôi đối chiếu tag `lock-d27` tại `2b3437c` với commit kết quả `a34db46` của P2. Ngưỡng giữ nguyên và kết quả sequence 05 được ghi sau khóa.
- AI hỗ trợ tổng hợp CSV, đọc mã và soạn báo cáo. Đã chạy lại checker trên 01–04 và đối chiếu đủ 8 tệp kết quả. Các số đo P2 tính lại lần lượt là 18,72 px, 7,56 px và 8,10 px. Chỉ tính các cờ có kết luận từ người xem trong nhật ký. Không đưa ảnh vào AI.

## 4. Exit ticket

1. **Xe đỗ khớp nhưng xe chạy lệch 10 px. Nghi lỗi gì, mã nào?**

   Nghi lệch đồng bộ Camera–LiDAR. Trong khoảng chênh thời gian lấy mẫu, xe chạy đổi vị trí còn xe đỗ gần như đứng yên. Chọn SNS nếu lệch từ đồng hồ hoặc thời điểm thu cảm biến, PRC nếu khâu xử lý ghép sai frame. Một ảnh chưa đủ để phân biệt hai nguyên nhân.

2. **Vì sao khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để kiểm tra khả năng áp dụng quy tắc đã chọn trên 01–04. Nếu xem kết quả rồi chỉnh ngưỡng, đánh giá sẽ thiên lệch. Tag khóa giữ lại đúng phiên bản để đối chiếu với lần chạy duy nhất.

3. **Xe con bị báo 80 m/s. Hai nguyên nhân và cách phân biệt trong một lượt xem?**

   Hai giả thuyết là đổi ID giữa hai xe hoặc đặt sai tâm cuboid. Trước khi mở ảnh, lấy vị trí và ID từ dữ liệu 3D của frame trước. Chọn một camera thấy cả hai xe ở frame sau và chỉ mở ảnh đó. Nếu hai hộp đều bám xe nhưng ID đi theo xe còn lại, nghi đổi ID. Nếu một hộp lệch khỏi thân xe và cụm điểm, nghi sai tâm. Cả hai thuộc LBL nếu xác nhận là lỗi nhãn. Nếu xe bị che, giữ trạng thái chưa xác minh.
