# Guideline v0 | Road v2.0

**Nhóm:** 2A202603342 - LongCongChua | **Phụ trách:** Đỗ Tuấn Long (TV3)

**Phạm vi đã chốt:** Nhóm thống nhất 4 lớp dưới đây cho v0 và v1, theo xác nhận của Long ngày 04/12/2026. Bổ sung minh họa từ video thật; giữ nguyên nội dung 5 quy tắc v0.

## 1. Phạm vi và cách vẽ

7 clip bắt buộc: overlap `clip_086`; riêng `clip_004`, `clip_052`, `clip_089`, `clip_126`, `clip_174`, `clip_421`. Mỗi clip 10 s, 5 fps, rộng 1280 px; kiểm đủ 50 frame, chỉ số 0-49. Chỉ gán phần tử đường trong bảng.

| Lớp / kiểu CVAT | Cách gán và thuộc tính bắt buộc | Căn cứ chọn từ metadata |
|---|---|---|
| `lane` / polyline | Bám đường vạch nhìn thấy. `position`: L1/R1/L2/R2/other; `style`: solid/dashed; `color`: white/yellow/other; `kind`: single/double. | `clip_086`: lane, cảnh đêm. |
| `road_curb` / polyline | Bám ranh giới bó vỉa nhìn thấy; không vẽ theo bóng đổ. Không có thuộc tính. | 4 clip: 004, 089, 126, 174. |
| `traffic_light` / rectangle | Bao hộp đèn, không bao cột. `color`: red/yellow/green/off/unknown; `type`: vehicle/pedestrian/beacon. | `clip_052`: traffic_light. |
| `traffic_sign` / rectangle | Bao mặt biển, không bao cột; 1 tấm biển = 1 track. `group`: prohibitory/mandatory/warning/information/supplementary/other. | 2 clip: 174, 421. |

L1/R1 là vạch gần xe nhất bên trái/phải theo hướng xe chạy; L2/R2 là vạch kế tiếp phía ngoài; không thuộc các vị trí này dùng other. Không gán 5 lớp còn lại, xe hoặc người. Không suy diễn hình học ở vùng không nhìn thấy.

## 2. Năm quy tắc video - phiên bản v0

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử còn được nhận diện qua các frame, giữ 1 track ID và 1 lớp; không tách ID vì đổi góc nhìn. Mỗi vật thể chỉ có 1 track tại 1 frame; không gộp 2 vật thể vào 1 ID. Kiểm cả 50 frame. Nguồn: Road v2.0 / QCV-21.

2. **[R-TRK-02] Che khuất.** Khi bị che một phần, giữ ID, bật `occluded=1`, vẽ phần còn thấy; khi hết che, trả về 0. Khi che hoàn toàn, đánh dấu che khuất ở biên đoạn vắng, dùng `outside=1` trong đoạn không thấy; chỉ nối lại ID khi chắc cùng vật thể. Không chắc thì ghi ca khó. Tiêu chí: 0 shape hiện diện ở frame bị che hoàn toàn. Nguồn: Road v2.0 / QCV-24.

3. **[R-TRK-03] Kết thúc track.** Khi vật thể rời ảnh hoặc không còn nhìn thấy, đặt `outside=1` tại frame đầu tiên không thấy; không kéo hình từ frame trước qua đoạn vắng mặt. Nếu còn thấy tới frame 49, giữ tới cuối clip. Tiêu chí: 0 frame vắng vật thể còn shape hiện diện. Nguồn: Road v2.0 / QCV-24.

4. **[R-TRK-04] Bắt đầu track.** Khi một phần tử mới xuất hiện và đủ rõ để gán lớp/hình, tạo track tại frame đầu tiên đó, đặt keyframe; không gán lùi về frame chưa thấy. Vật thể đã có ID áp dụng R-TRK-01/02. Kiểm frame bắt đầu và frame liền trước nếu có. Nguồn: Road v2.0 / QCV-21, QCV-24.

5. **[R-LIGHT-01] Thuộc tính theo thời gian.** Chỉ `traffic_light.color` là mutable: đặt keyframe tại frame đổi màu thật. Không đọc được màu dùng `unknown`; chỉ dùng `off` khi quan sát được đèn tắt. Các thuộc tính khác giữ cố định trong track; nếu không nhất quán, kiểm lại định danh và ghi ca khó. Rà mọi run màu ngắn hơn 3 frame; chỉ sửa khi đối chiếu video xác nhận lỗi, giữ thay đổi thật. Nguồn: taxonomy Road v2.0 / QCV-22.

## 3. Ví dụ dương/âm và 3 frame mẫu

Mọi ví dụ dùng `clip_174`, ID trong XML v0 làm việc có AI hỗ trợ. **Dương:** cách áp dụng theo ảnh/nhãn tham chiếu. **Âm:** thao tác sai để minh họa, không khẳng định thành viên đã mắc lỗi.

| Rule ID | Ví dụ dương | Ví dụ âm - cần tránh |
|---|---|---|
| R-TRK-01 | f30 đến f38: cùng biển bên trái giữ ID #0. | f38: tạo ID khác chỉ vì biển lớn hơn trên ảnh. |
| R-TRK-02 | f38: #4 bị van che nên vắng; f40 chỉ vẽ đoạn thấy. | f38: nối polyline xuyên thân van. |
| R-TRK-03 | #0 còn ở f43; đặt outside tại f44 khi ra khỏi ảnh. | f44: kéo tiếp box của biển đã ra khỏi ảnh. |
| R-TRK-04 | #1 bắt đầu tại f15, khi đã thấy biển bên phải. | f15: để outside dù đã nhận diện được biển. |
| R-LIGHT-01 | #0 giữ group=information ở f30 và f38. | f38: đổi group=warning chỉ do góc nhìn đổi. |

**3 frame mẫu đã có nhãn:** f30: 5 nhãn; f38: 4 nhãn; f44: 1 nhãn. Đây là mẫu trích từ bản gán v0 đã được Long xem lại; không khẳng định thời điểm thử trước vòng 1. Clip này chưa có ví dụ đèn đổi màu thật. `edge_cases.csv` có 5 ca, triage còn chờ nhóm xác nhận.

Chỉ áp dụng thay đổi v1 sau CR được duyệt; giữ Rule ID nhất quán giữa guideline, edge case, CR, changelog và QC. Nguồn: `cvat/labels.json`, `svmlab/taxonomy.py`, `lab/AGENTS.md`, `session.md`, metadata 7 clip và XML v0 `clip_174`.
