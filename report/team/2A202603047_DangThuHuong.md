# Báo cáo cá nhân Day 22 OMS — Đặng Thu Hương (2A202603047)

## Phần việc phụ trách

Người gán B của nhóm Nhom036, ca sáng (class-a).

- OMS gán từ ảnh trống (`prelabel=none`) cho `d22_wa06.jpg`–`d22_wa10.jpg`, gồm ba lớp `person`, `child_seat` và `item`, kèm các thuộc tính `seat`, `age`, `belt` và `can_review`. Làm trong job CVAT 42.
- Pose 17 điểm cho `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg` và `d22_wa20.jpg`. Làm trong job CVAT 46.
- Gán OMS độc lập lần 2 cho `d22_wa11.jpg`, `d22_wa13.jpg` và `d22_wa15.jpg`. Phần này làm trong task riêng và không mở bản gán của người thứ nhất trước khi cả hai đã export.

## Đóng góp và kiểm chéo

- Gán OMS theo seat map `zoe_rear_v1`: chỉ dùng S3, S4, S5 và xác định seat theo chỗ hông ngồi. Ghế trẻ em trống vẫn được gán `child_seat`. Box nào có `age=child` đều bật `can_review`. `belt` chỉ đặt `fastened` khi thấy rõ dây chéo vai–hông.
- Gán skeleton với ID 1–17 theo phía của ảnh (ID chẵn ở bên phải ảnh, ID lẻ ở bên trái ảnh). Điểm bị che được đánh `occluded` và không bị đẩy lên `visible`. `seat` của mỗi skeleton trùng với box `person` cùng ảnh.
- Kiểm chéo: bản gán độc lập lần 2 trên `wa11`, `wa13`, `wa15` dùng để reviewer đối chiếu với bản sửa prelabel của Nguyễn Quốc Việt.
  - `wa11`: khớp lớp, seat và tuổi (IoU 0,99), chỉ khác cờ `occluded`.
  - `wa13`, `wa15`: khác belt của trẻ (tôi chọn `not_fastened`, Việt chọn `unknown`) và cờ `occluded`. Reviewer chốt `unknown` theo quy ước nhóm cho trẻ ngồi ghế có đai riêng.
  - Bản R2 `wa15` được tôi chỉnh lại sau khi nhóm chốt quy ước `occluded`.
- Lỗi của tôi được reviewer bắt trong lúc gán: ở `d22_wa08.jpg` tôi bật `can_review` nhầm cho người lớn S5, trong khi trẻ ở S3 chưa bật. Tôi đã sửa trước khi export bản before.
- Ca đã giải quyết, belt của trẻ ngồi ghế trẻ em:
  - Lúc đầu tôi gán `belt=not_fastened` cho trẻ ngồi ghế trẻ em ở `d22_wa08.jpg` (job 42) và `d22_wa15.jpg` (task gán độc lập lần 2).
  - Sau đó nhóm chốt quy ước: trẻ ngồi ghế trẻ em có đai riêng thì `belt=unknown`, theo nguyên tắc của guideline là thiếu bằng chứng thì chọn `unknown`.
  - Tôi đã sửa belt sang `unknown` trên CVAT. Ở `wa08`, việc sửa xong trước khi export bản before. Ở bản R2 `wa15`, tôi sửa lúc 12:03, sau khi nhóm chốt quy ước; review log có ghi lại chi tiết này.
- Ca đã giải quyết, pose `d22_wa09.jpg`:
  - Reviewer phát hiện `seat` của skeleton không khớp với box `person`. Tôi đã đổi `seat` sang S5 cho trùng với box.
  - Người này chỉ có 5/17 điểm visible và chỉ thấy một tai, nên checker báo `R_SCOPE` (`UNCERTAIN_SCOPE`, mức REVIEW). Theo guideline, ca có mốc đầu nhưng dưới 6 điểm visible do người phụ trách quyết định.
  - Tôi đề xuất giữ skeleton, không thêm điểm giả để vượt ngưỡng.
  - Reviewer xét lại và thấy điểm tai nằm ở vùng tối mép ảnh, không đủ căn cứ. Reviewer quyết định xóa skeleton trong bản after (ngoài scope) và giữ box OMS. Cả hai ý kiến đều được ghi trong review log.

## Bằng chứng

- [qc/review_log.csv](../../qc/review_log.csv): ba dòng cho `d22_wa09.jpg`: sửa seat sang S5 (`fixed`), đề xuất giữ skeleton dù có `R_SCOPE` (`ignored`, commit `cf672eb`), và quyết định xóa của reviewer (`fixed`). Ngoài ra có dòng `d22_wa08.jpg` về `can_review`, và các dòng bất đồng gán độc lập ở `wa11`, `wa13`, `wa15`.
- CVAT: job 42 (task OMS, `wa06`–`wa10`) và job 46 (task Pose, `wa08`, `wa09`, `wa13`, `wa20`).
- Export: `exports/before/oms.xml`, `exports/before/pose.xml` và bản đã chốt trong `exports/after/`. `pose.xml` bản before có 9 skeleton, bản after có 8 (đã xóa skeleton `wa09`).
- Kết quả checker:
  - `reports/before/issues.csv` có `R_SCOPE` trên `d22_wa09.jpg` (annotation `bfbfd55b1e3ce714-p1`). Ở `reports/after/issues.csv` mục này không còn, vì skeleton đã xóa.
  - Box `can_review` của trẻ ở `wa08` có trong cả hai báo cáo dưới dạng `R_PENDING`, đúng chủ đích.
