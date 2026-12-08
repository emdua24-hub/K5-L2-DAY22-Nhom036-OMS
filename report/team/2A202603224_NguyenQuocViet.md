# Báo cáo cá nhân Day 22 OMS — Nguyễn Quốc Việt (2A202603224)

## Phần việc phụ trách

Sửa prelabel OMS wa11–wa20 (bắt đầu từ lỗi checker: wa11 ghế S1, wa12/wa19 thiếu belt, wa14 trùng ghế S3). Gán độc lập lần 2: OMS wa08, pose wa08, wa20.

## Đóng góp và kiểm chéo

- **Sửa prelabel OMS (`d22_wa11.jpg`–`d22_wa20.jpg`):**
  - Rà soát và chỉnh sửa nhãn khởi tạo từ `data/prelabels/work_noisy.xml` trên CVAT theo seat map `config/seat_maps/zoe_rear.json`.
  - Giải quyết các lỗi `ERROR` từ checker: sửa lỗi ghế `S1` (không tồn tại trên camera sau) ở `d22_wa11.jpg`, xử lý thiếu thuộc tính `belt` ở `d22_wa12.jpg` và `d22_wa19.jpg`.
  - Kiểm tra ca `REVIEW` (`R_DUP_SEAT`) trùng ghế `S3` ở `d22_wa14.jpg` và rà soát toàn bộ các ảnh còn lại trong dải `wa11`–`wa20` (bổ sung box thiếu, chỉnh sửa/loại bỏ box sai).
- **Gán độc lập lần 2 (kiểm chéo):**
  - Thực hiện gán độc lập OMS cho `d22_wa08.jpg` và Pose cho `d22_wa08.jpg`, `d22_wa20.jpg` để đối chiếu với phần gán của thành viên B (Đặng Thu Hương).

## Bằng chứng

- **Ảnh phụ trách:** `d22_wa11.jpg`–`d22_wa20.jpg` (OMS), `d22_wa08.jpg` (OMS & Pose), `d22_wa20.jpg` (Pose).
- **Báo cáo checker prelabel:** `reports/noisy/issues.csv` (các mã annotation: `865da63d190cf090-b1`, `aa8c7f45444d6f79-b2`, `d040befb22eec86a-b2`, `16596c5ce08d9d01-b1|16596c5ce08d9d01-b2`).
- **Tệp kết quả nhóm:** `exports/before/oms.xml`, `exports/after/oms.xml`, `exports/after/pose.xml` (sau khi trưởng nhóm export và đối chiếu).
