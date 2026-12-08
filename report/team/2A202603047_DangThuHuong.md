# Báo cáo cá nhân Day 22 OMS — Đặng Thu Hương (2A202603047)

## Phần việc phụ trách

Người gán B của nhóm Nhom036, ca sáng (class-a).

- OMS gán từ ảnh trống (`prelabel=none`) cho `d22_wa06.jpg`–`d22_wa10.jpg`, gồm ba lớp `person`, `child_seat` và `item`, kèm các thuộc tính `seat`, `age`, `belt` và `can_review`. Làm trong job CVAT 42.
- Pose 17 điểm cho `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg` và `d22_wa20.jpg`. Làm trong job CVAT 46.
- Gán OMS độc lập lần 2 cho `d22_wa11.jpg`, `d22_wa13.jpg` và `d22_wa15.jpg`. Phần này làm trong task riêng và không mở bản gán của người thứ nhất trước khi cả hai đã export.

## Đóng góp và kiểm chéo

- Gán OMS theo seat map `zoe_rear_v1`: chỉ dùng S3, S4, S5 và xác định seat theo chỗ hông ngồi. Ghế trẻ em trống vẫn được gán `child_seat`. Box nào có `age=child` đều bật `can_review`. `belt` chỉ đặt `fastened` khi thấy rõ dây chéo vai–hông.
- Gán skeleton với ID 1–17 theo phía của ảnh (ID chẵn ở bên phải ảnh, ID lẻ ở bên trái ảnh). Điểm bị che được đánh `occluded` và không bị đẩy lên `visible`. `seat` của mỗi skeleton trùng với box `person` cùng ảnh.
- Kiểm chéo: bản gán độc lập lần 2 trên `wa11`, `wa13`, `wa15` dùng để reviewer đối chiếu với bản sửa prelabel của Nguyễn Quốc Việt. _[Bổ sung: các điểm bất đồng giữa hai bản, nếu có.]_
- Ca đã giải quyết, pose `d22_wa09.jpg`: reviewer phát hiện skeleton có `seat` không khớp với box `person`. Tôi đã đổi `seat` của skeleton sang S5 cho trùng với box. Người này chỉ có 5/17 điểm visible và chỉ thấy một tai, nên checker báo `R_SCOPE` (`UNCERTAIN_SCOPE`, mức REVIEW). Theo guideline, ca có mốc đầu nhưng dưới 6 điểm visible do người phụ trách quyết định. Nhóm quyết định giữ skeleton, không thêm điểm giả để vượt ngưỡng, giữ nguyên box OMS và ghi lý do vào review log.
- Ca đã giải quyết, belt của trẻ ngồi ghế trẻ em: lúc đầu tôi gán `belt=not_fastened` cho trẻ ngồi ghế trẻ em trên `d22_wa08.jpg` (OMS ảnh trống, job 42) và `d22_wa15.jpg` (task gán độc lập lần 2). Sau đó nhóm chốt quy ước: với trẻ ngồi ghế trẻ em thì `belt=unknown`, theo nguyên tắc của guideline là thiếu bằng chứng thì chọn `unknown`. Tôi đã sửa belt sang `unknown` trong CVAT. Trưởng nhóm sẽ đối chiếu thay đổi này giữa bản before và after khi review.

## Bằng chứng

- [qc/review_log.csv](../../qc/review_log.csv): hai dòng cho `d22_wa09.jpg`, một dòng sửa seat sang S5 (`fixed`) và một dòng giữ skeleton dù có `R_SCOPE` (`ignored`). Commit `cf672eb`.
- CVAT: job 42 (task OMS, `wa06`–`wa10`) và job 46 (task Pose, `wa08`, `wa09`, `wa13`, `wa20`).
- Export: `exports/before/oms.xml`, `exports/before/pose.xml` và bản đã chốt trong `exports/after/`. _[Bổ sung khi trưởng nhóm push export.]_
- Kết quả checker: `reports/before/issues.csv` và `reports/after/issues.csv`, mục `R_SCOPE` trên `d22_wa09.jpg`. _[Bổ sung mã issue và các mục liên quan khác sau khi chạy `python -m oms_lab check`.]_
