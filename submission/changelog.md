# Changelog guideline v0 → v1

Chưa áp dụng thay đổi

## Nhật ký đề xuất (CR) đang chờ Coach duyệt

Ba đề xuất dựa trên số liệu IAA v0 (`clip_086`: F1 micro `0,39–0,52`, F1 `road_curb` `0,00–0,61`, F1 `traffic_sign` `0,03–0,42`, `4` ứng viên `QCV-24` trên vạch đứt nét) và `edge_cases.csv` (`8` ca khó trên `clip_174` và `clip_086`) đã được lập đầy đủ trong `submission/cr_form.csv` ở trạng thái `chờ duyệt`:

- `CR-2A-01` (`R-TRK-02`): Quy định rõ vẽ đoạn nhìn thấy phía làn xe chạy và biên `occluded=1` khi bó vỉa/vạch bị xe che từng mảng.
- `CR-2A-02` (`R-TRK-04`): Quy định ngưỡng nhận diện tối thiểu (≥ 16 px / phân biệt được nhóm biển, gồm biển chỉ dẫn xanh gắn cột đường) cho `traffic_sign`.
- `CR-2A-03` (`R-TRK-01`): Quy định ngưỡng giữ nguyên track ID qua khoảng vắng ≤ 10 frame kèm cờ `occluded=1` ở hai frame biên.

Theo hướng dẫn `SUBMISSION.md#khi-cr-còn-chờ-duyệt`, do chưa có CR nào được Coach phản hồi duyệt tại thời điểm chốt hồ sơ, `submission/guideline_v1.pdf` giữ nguyên nội dung 5 quy tắc của `guideline_v0.pdf` và không tự ý thay đổi quy tắc ngoài form duyệt.
