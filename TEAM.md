# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhomday27
- Lớp / Level: K5, L2
- Nhánh thực hiện: A 
- Repo nhóm: https://github.com/maawong-design/K5-L2-DAY27-Nhomday27-FusionAudit

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Mai Văn Phong | 2A202603256 | Chưa cung cấp | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Nhân Thành Long | 2A202603310 | longnguyen5324@gmail.com | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Hoàng Quang Trường | 2A202603347 | 352847425+truonghoangg25@users.noreply.github.com | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối nếu nhóm 4) |
|   4 | Bạch Sỹ Núi | 2A202603267 | bachsynui123@gmail.com | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: Chưa xác nhận trên CVAT.
- Xe chạy track: Chưa xác nhận trên CVAT.
- Nhân chứng đang bất đồng (nếu có): Chưa xác nhận trên giao diện CVAT; cần mở task sequence 01 và đối chiếu frame 0. Khi hoàn thiện hồ sơ, `http://localhost:8080` không kết nối được nên chưa thể ghi nhận lượt T1.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
