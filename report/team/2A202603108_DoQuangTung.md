# Báo cáo cá nhân Day 22 OMS — Đỗ Quang Tùng (2A202603108)

## Phần việc phụ trách

OMS ảnh trống wa01–wa05. Pose wa01, wa03, wa04, wa05. Gán độc lập lần 2: OMS wa17, pose wa13.

## Đóng góp và kiểm chéo

- Tham gia calibration chung trên 4 ảnh `d22_c01.jpg`–`d22_c04.jpg`, thống nhất seat map `zoe_rear_v1` (`S3/S4/S5`), quy ước `belt=unknown` và `can_review=true` cho trẻ ngồi ghế trẻ em.
- Gán mới toàn bộ box và thuộc tính OMS cho 5 ảnh trống `d22_wa01.jpg`–`d22_wa05.jpg` (CVAT Task 44) và gán Pose 17 điểm theo quy ước ID chẵn (phải ảnh) / lẻ (trái ảnh) trên `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg` (CVAT Task 45).
- Thực hiện gán độc lập lần 2 để Reviewer (Phạm Huỳnh) đối chiếu chéo: OMS trên `d22_wa17.jpg` (Task 46, độc lập với Nguyễn Quốc Việt) và Pose 17 trên `d22_wa13.jpg` (Task 47, độc lập với Đặng Thu Hương).
- **Ca khó đã giải quyết (`d22_wa05.jpg`):** Ảnh gốc rất tối; sau khi tăng Brightness/Gamma trên CVAT mới phát hiện ghế sơ sinh và em bé ở ghế `S3` (chất lượng ảnh vùng tối bị nhiễu). Đã gán đủ 2 box OMS (`child_seat` và `person` tại `S3`, `age=child`, `belt=unknown`, `can_review=true`) để không bỏ sót trẻ. Ở Task Pose, ban đầu 5 mốc đầu (ID 1–5) đều đặt `outside`; sau khi đối chiếu review với trưởng nhóm theo guideline (yêu cầu ≥ 6 điểm `visible` và có ít nhất 1 mốc đầu `visible`/`occluded`), xác nhận em bé nằm hướng về góc dưới bên trái chỉ thấy phần chân/thân dưới, không xác định được đầu nên thuộc diện ngoài scope → đã xóa skeleton trên `d22_wa05.jpg` (giữ nguyên box OMS) và gửi lý do vào review log.

## Bằng chứng

- Ảnh phụ trách chính: `d22_wa01.jpg`, `d22_wa02.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg` (CVAT Task 44 — OMS; Task 45 — Pose).
- Ảnh gán độc lập lần 2: `d22_wa17.jpg` (CVAT Task 46 — OMS), `d22_wa13.jpg` (CVAT Task 47 — Pose).
- Ca xử lý sau review: `d22_wa05.jpg` (Task 45 — xóa skeleton ngoài scope do thiếu mốc đầu ID 1–5 và ảnh tối/nhiễu; giữ nguyên box `child_seat` + `person` `S3` ở Task 44).
- Tệp đối chiếu trong repo: `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`, `qc/review_log.csv` và `report/team/group_report.md`.
