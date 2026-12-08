# Báo cáo nhóm Day 22 OMS — Nhom036

## Seat map và bộ dữ liệu

- **Ca và gói:** L2, ca sáng, gói `class-a-student`. 20 ảnh bài làm `d22_wa01.jpg`–`d22_wa20.jpg`, kích thước 960×640. Cài bằng `install-pack`, kiểm SHA-256 đủ 20 ảnh. Manifest nộp kèm ở [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl).
- **Phạm vi:**
  - OMS: cả 20 ảnh.
  - Pose: 8 ảnh có `pose_required=true` (wa01, wa03, wa04, wa05, wa08, wa09, wa13, wa20).
  - Prelabel `work_noisy.xml`: 10 ảnh wa11–wa20, có lỗi cố ý. Không nộp lại nguyên bản.
- **Seat map `zoe_rear_v1`** (`config/seat_maps/zoe_rear.json`):
  - Camera nhìn băng ghế sau Renault Zoe. Trái ảnh là S3, giữa là S4, phải ảnh là S5.
  - S1/S2 `not_present`, không gán.
  - Seat xác định theo chỗ hông đặt trên bệ ghế, không theo đầu hay tay.
  - Trong bộ ảnh của ca không có ai ngồi S4.
- **Giấy phép:**
  - Ảnh là render tổng hợp từ SVIRO (Dias da Cruz và cộng sự, WACV 2020, DFKI), giấy phép **CC BY-NC-SA 4.0**: ghi công DFKI/SVIRO, không dùng thương mại, phát lại phải giữ cùng giấy phép.
  - Nhóm giữ JPEG, file zip, prelabel và bản gán độc lập lần 2 trên máy lab. Fork chỉ chứa XML nhãn, CSV và báo cáo.
- **Calibration:** cả nhóm xem 4 ảnh `d22_c01`–`d22_c04` trước khi gán, rồi chốt các quy ước sau.
  - c04 rất tối: phải tăng sáng mới thấy trẻ ở S5. Từ đó nhóm luôn chỉnh Brightness trước khi kết luận ghế trống.
  - `age=child` chỉ khi người nhỏ ngồi hoặc nằm trong ghế trẻ hay ghế sơ sinh. Luôn bật `can_review`.
  - `child_seat` luôn gán, kể cả ghế trống (c03).
  - Belt:
    - `fastened` chỉ khi thấy dây vắt chéo vai–hông.
    - `not_fastened` khi vùng ngực và hông nhìn rõ mà dây vẫn treo trên trụ.
    - `unknown` khi ảnh tối, bị che, hoặc là trẻ ngồi ghế có đai riêng.
  - `occluded` chỉ bật khi một phần người hoặc vật **bị vật khác che**. Bị mép ảnh cắt thì không bật. Quy ước này chốt giữa buổi, sau khi thấy hai lượt gán độc lập bất đồng ở cờ này.

## Before/after và ca khó

**Quy trình:**
- Hai task CVAT chính: OMS (task 44, 4 job × 5 ảnh) và Pose (task 45, 2 job × 4 ảnh).
- Hai task riêng cho lượt gán độc lập lần 2: OMS-R2 (task 46) và Pose-R2 (task 47). Mỗi job chứa 1 ảnh và được gán cho đúng một người. Người gán chỉ thấy job của mình, nên không mở được bản của người kia.
- Sau lượt gán đầu, nhóm export `exports/before/`. Reviewer đối chiếu hai lượt, sửa trên task 44 và 45, rồi export `exports/after/`.

**Kết quả checker:**

| Bản | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|:-:|:-:|:-:|:-:|:-:|
| Prelabel `work_noisy.xml` | 10 | 19 | 0 | 3 | 1 |
| `exports/before` | 20 | 41 | 9 | 0 | 9 (8 `R_PENDING` + 1 `R_SCOPE` wa09) |
| `exports/after` | 20 | 41 | 8 | 0 | 8 (`R_PENDING`) |

- 3 ERROR của prelabel là: wa11 gán seat S1, wa12 và wa19 thiếu `belt`. Mục REVIEW duy nhất là `R_DUP_SEAT` ở wa14. Cả 4 lỗi đã sửa trong lượt gán đầu.
- Bản after có 20 person, 15 child_seat (7 ghế trống) và 6 item.
- 8 `R_PENDING` là 8 trẻ đã bật `can_review`, đúng chủ đích: wa04, wa05, wa08, wa13, wa15, wa17, wa18, wa20.
- Không có `R_CHILD_REVIEW_FLAG`.

**Bất đồng giữa hai lượt gán độc lập** (5 ảnh OMS, 14 cặp box; 3 ảnh pose, 4 cặp skeleton):

| Ảnh | Lượt 1 / Lượt 2 | Bất đồng | Reviewer xử lý |
|---|---|---|---|
| wa08 OMS | Hương / Việt | `child_seat` lượt 2 chọn S5, box nằm bên trái ảnh. Cờ occluded của người lớn S5 khác nhau | Chốt S3. Người gán lượt 2 tự sửa trước khi export. Occluded tắt theo quy ước |
| wa11 OMS | Việt / Hương | Cờ occluded của hai người lớn | Tắt, vì chỉ bị mép ảnh cắt |
| wa13 OMS | Việt / Hương | Belt em bé `unknown` và `not_fastened`. Occluded của `child_seat` | Belt `unknown` theo quy ước. Ghế bị em bé che nên bật occluded |
| wa15 OMS | Việt / Hương | Belt trẻ khác nhau. Occluded của người lớn S3 và ghế trẻ S5 | Belt `unknown`. Người lớn tắt, ghế trẻ bật |
| wa17 OMS | Việt / Tùng | Occluded của hai `child_seat` | Ghế có trẻ (S3) bật, ghế trống (S5) tắt |
| wa08 pose | Hương / Việt | Người lớn S5: hông và gối ID 12–15 lệch 13–38 px. Trẻ S3: trạng thái ID 3, 7, 12, 16 khác nhau | Hông nằm dưới vạt áo, gối là quần tối sát mép ảnh → chuyển sang `occluded`, đặt ở trung điểm hai lượt. Các điểm của trẻ chốt theo ảnh: ID 3 và 7 bị tay che, ID 12 bị bàn tay che, ID 16 thấy rõ |
| wa13 pose | Hương / Tùng | Cổ chân ID 16, 17 lệch 26–29 px | Giữ lượt 1: điểm nằm đúng chỗ nối ống quần và bàn chân |
| wa20 pose | Hương / Việt | Gối ID 14 lệch 23 px | Chốt trung điểm hai lượt |

**Nhận xét về độ nhất quán:**
- Lớp và tuổi khớp 14/14 cặp box. Seat khớp 13/14; cặp lệch duy nhất là wa08 child_seat, người gán tự sửa.
- IoU giữa hai lượt từ 0,91 đến 0,99.
- Belt ở bản R2 ban đầu chỉ khớp 6/8 người. Cả hai ca lệch (wa13, wa15) đều là trẻ ngồi ghế có đai riêng, nên nhóm áp quy ước `unknown`. Sau khi chốt quy ước, người gán R2 tự đổi belt wa15 sang `unknown` (12:03); wa13 giữ nguyên bản R2.
- Cờ occluded là nguồn bất đồng lớn nhất. Sau khi chốt quy ước, reviewer sửa 14 box giữa bản before và after.

**Ca khó:**
- **wa05 OMS** (Tùng): ảnh rất tối, phải tăng sáng mới thấy ghế trẻ và bé ở S3. Đã gán `child_seat` và `person` child, bật `can_review`, `occluded`.
- **wa11 OMS** (Việt): người nghiêng ở S5 bị gán `child`. Reviewer sửa thành `adult`, vì người này ngồi thẳng trên băng ghế, không có ghế trẻ.
- **wa03 pose, người S3:** cúi gập, không thấy mặt. Có 7 điểm visible và tai ID 4 visible, tức vừa đủ scope, nên giữ skeleton.
- **wa05 pose, ngoài scope:** chỉ thấy chân trẻ, cả 5 mốc đầu đều outside. Đã xóa skeleton, giữ box OMS.
- **wa09 pose, ngoài scope:**
  - Hương (người phụ trách) đề xuất giữ skeleton ở mức `UNCERTAIN_SCOPE`: 5 điểm visible và một tai.
  - Reviewer xét lại và không đồng ý. Đầu người nằm ngoài khung phải, điểm ID 5 rơi vào vùng tối ở mép ảnh, không đủ căn cứ là tai.
  - Kết luận: xóa skeleton trong bản after, giữ box OMS person S5. Cả hai ý kiến đều ghi trong review log.

## QC và quyết định bàn giao

- Phiếu QC: [qc/qc_form.csv](../../qc/qc_form.csv). Cả 8 câu trả lời `yes`, kèm tên ảnh và số liệu checker.
- Review log: [qc/review_log.csv](../../qc/review_log.csv), 32 dòng:
  - 4 lỗi prelabel;
  - 5 lỗi reviewer bắt được trong lúc gán;
  - 3 dòng cho wa09, gồm đề xuất của Hương và quyết định của reviewer;
  - 8 dòng `R_PENDING`;
  - 10 bất đồng giữa hai lượt gán độc lập;
  - 2 dòng áp quy ước occluded.

**Đề xuất: Release.**

Căn cứ:
1. Bản after qua schema, 0 ERROR. Các mục REVIEW còn lại chỉ là `can_review` của trẻ, đã đối chiếu ảnh.
2. Mọi person, kể cả 8 trẻ, và mọi `child_seat`, kể cả 7 ghế trống, đều có box. Ảnh tối đã tăng sáng khi kiểm.
3. Hai lượt gán độc lập khớp hoàn toàn về lớp và tuổi, IoU ≥ 0,91. Mọi bất đồng đều có lý do trong review log.
4. Không có trẻ bị bỏ sót hoặc gán thành người lớn. Đây là điều kiện Rework trong rubric.

Rủi ro nhóm tự ghi nhận:
- Tỷ lệ lỗi box so với gold do Coach tính. Nhóm chỉ ước lượng được qua độ khớp giữa hai lượt gán.
- Ngưỡng IoU 0,85 khá chặt với box sát mép ảnh.
- Belt của trẻ phụ thuộc quy ước `unknown` của nhóm, vì gold chưa có nhãn belt.

Nếu Coach tính ra tỷ lệ lỗi trên 5%, nhóm chấp nhận Hold và sửa theo danh sách lỗi.

## Phân công và lệnh chạy lại

Phân công chi tiết ở [TEAM.md](../../TEAM.md). Báo cáo cá nhân:
- [Phạm Huỳnh](2A202603135_PhamHuynh.md): trưởng nhóm, reviewer.
- [Đỗ Quang Tùng](2A202603108_DoQuangTung.md): OMS wa01–05, pose 4 ảnh, gán lần 2 wa17 (OMS) và wa13 (pose).
- [Đặng Thu Hương](2A202603047_DangThuHuong.md): OMS wa06–10, pose 4 ảnh, gán lần 2 OMS wa11, wa13, wa15.
- [Nguyễn Quốc Việt](2A202603224_NguyenQuocViet.md): sửa prelabel wa11–20, gán lần 2 OMS và pose wa08, pose wa20.

Lệnh chạy lại, từ gốc repo với `.venv` đã kích hoạt:

```text
python -m pip install -r requirements.txt
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab install-pack --pack "../day22-pack"        # thư mục giải nén class-a-student.zip

python -m oms_lab normalize --input data/prelabels/work_noisy.xml --manifest work/images.jsonl --out work/noisy
python -m oms_lab check --input work/noisy --out reports/noisy --config config/lab.yaml

python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Export XML: trên CVAT, chọn **Actions → Export task dataset → CVAT for images 1.1** ở cấp task, tắt Save images. Task 44 lưu thành `oms.xml`, task 45 thành `pose.xml`. Nhóm làm bước này một lần trước review (`exports/before/`) và một lần sau review (`exports/after/`).
