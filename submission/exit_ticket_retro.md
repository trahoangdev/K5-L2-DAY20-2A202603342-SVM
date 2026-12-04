# Exit ticket và retro · Day 20

Nhóm: `2A202603342` – LongCongChua (L2) · Ngày: 05/12/2026

## Tự chấm (7 điểm)

### 1. `trahoangdev` (TV1 · Hoàng Trọng Trà)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** `F1` gộp (micro) tăng mạnh trên cả 3 cặp: `tv1↔tv2` từ **0,52 → 0,97** (+0,45), `tv1↔tv4` từ **0,46 → 0,93** (+0,47), `tv2↔tv4` từ **0,39 → 0,98** (+0,59); nổi bật nhất là `road_curb` tăng từ **0,00 → 1,00** (`tv1↔tv4`, `tv2↔tv4`) và `traffic_sign` tăng từ **0,06 → 0,97** (`tv1↔tv2`).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** `R-TRK-02` (`CR-2A-01`, `EC-TV1-006`) tại **`clip_086` `f12`** (và `clip_089` `f4–f15`) — bó vỉa và vạch làn bị xe máy/SUV che từng đoạn khiến v0 lệch hẳn phạm vi vẽ và phát sinh `3` lỗi `QCV-24` ở lần kiểm chéo đầu trên `clip_089` trước khi sửa lại.
3. **Quyết định của nhóm:** **`✓ Release`**. Căn cứ từ `gold_report.md`: mẫu kiểm **60 nhãn** (≥ 60, phủ đủ 7/7 clip bắt buộc), **0** lỗi nặng, **0/60 (0,0% ≤ 5%)** lỗi chính, **0** lỗi nhẹ, **0** ca mơ hồ chờ duyệt, và F1 so `team-gold` đạt `0,95–1,00` (trung bình **15,0/15** điểm).

### 2. `QuocAnh-bit` (TV2 · Dương Quốc Anh)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** Cặp `tv2↔tv4` tăng F1 micro từ **0,39 → 0,98** (+0,59); riêng `traffic_sign` của cặp `tv1↔tv2` tăng từ **0,06 → 0,97**, và độ lệch TB polyline `lane` của `tv1↔tv2` giảm từ **11,2 px → 3,2 px** (tỷ lệ đạt ≤ 5 px tăng từ **8% → 85%**).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** `R-TRK-04` (`CR-2A-02`, `EC-TV1-007`) tại **`clip_086` `f26`** — biển báo ở cảnh đêm ban đầu nhỏ và bị tán cây che (`f19–f25`), kèm biển chỉ dẫn xanh cột sọc đỏ-trắng dễ bị bỏ sót nếu không phóng to xác nhận.
3. **Quyết định của nhóm:** **`✓ Release`**. Mẫu QC đạt **60/60** nhãn hợp lệ phủ đủ 7 clip, **0** lỗi nặng, **0,0% (0/60)** lỗi chính (sau khi sửa 3 lỗi `QCV-24` trên `clip_089`), **0** ca mơ hồ chờ duyệt.

### 3. `superuj-coder` (TV3 · Đỗ Tuấn Long)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** `F1` của `road_curb` trên cặp `tv1↔tv4` và `tv2↔tv4` tăng từ **0,00 → 1,00**, còn Krippendorff α của `traffic_sign.group` chuyển từ không xác định (v0, 21 đơn vị đơn trị) sang **1,000** (v1, CI 95% `[1,000; 1,000]`, 58 đơn vị).
2. **Quy tắc hoặc ca biên khó xử lý nhất:** `R-TRK-02` (`CR-2A-01`, `EC-TV3-004` / `EC-TV3-005`) tại **`clip_174` `f30` và `f38`** — bó vỉa bị người đi bộ tách thành 2 mảnh và bị xe van che kín 3 frame (`f37–f39`), đòi hỏi tiêu chí đo được cho đoạn vẽ và điều kiện nối lại track ID.
3. **Quyết định của nhóm:** **`✓ Release`**. Mẫu kiểm **60** nhãn hợp lệ trên 7/7 clip bắt buộc có **0** lỗi nặng, **0%** lỗi chính (≤ 5%), **0** ca mơ hồ chờ duyệt trên mẫu kiểm, trung bình F1 so `team-gold` đạt **15,0/15** điểm.

### 4. `qchung2124` (TV4 · Hoàng Quốc Chung)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1:** `F1` gộp cặp `tv1↔tv4` tăng từ **0,46 → 0,93** và `tv2↔tv4` tăng từ **0,39 → 0,98**; `F1 road_curb` tăng từ **0,00 → 1,00** (lệch TB **0,0–0,8 px**), đồng thời giữ nguyên `ID switch = 0,00 / 100 track-frame` và `flicker = 0`.
2. **Quy tắc hoặc ca biên khó xử lý nhất:** `R-TRK-01` (`CR-2A-03`, `EC-TV1-008`) tại **`clip_086` `f7, f22, f36, f46`** — vạch làn trắng đứt `R1` có các khoảng trống tự nhiên giữa các nét đứt nên thiếu cờ `occluded=1` ở frame biên sẽ kích hoạt `4` ứng viên `QCV-24`.
3. **Quyết định của nhóm:** **`✓ Release`**. Báo cáo `gold_report.md` ghi nhận **60** nhãn hợp lệ phủ đủ 7/7 clip bắt buộc, **0** lỗi nặng, **0/60 (0,0%)** lỗi chính (≤ 5%), **0** ca mơ hồ chờ duyệt, `tv1/tv2/tv4` so `team-gold` lần lượt đạt F1 `0,95 / 0,98 / 1,00` (trung bình **15,0/15** điểm).

## Retro nhóm (3 điểm)

1. **Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?**
   Nhóm giữ lại bước **kiểm chéo trực quan trên từng frame thật kèm `svmlab.check_tracks`** và quy tắc **`scrub` trước khi xuất báo cáo cuối**. Nhờ kiểm mắt kết hợp `check_tracks`, nhóm bắt được `3` lỗi chính `QCV-24` trên `clip_089` (vẽ xuyên SUV/xe máy) trước khi chốt phiếu (tránh vượt ngưỡng 5% gây `↻ Rework`) và phát hiện sớm `3` XML thiếu `scrub` (`priv=4`).
2. **Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.**
   Bất đồng lớn nhất nằm ở **vòng 1 trên overlap `clip_086` cảnh đêm (`F1 micro 0,39–0,52`)**: `tv4` bỏ qua `road_curb` (`0` tf) trong khi `tv1` gán cả hai bên (`90` tf), còn trên `traffic_sign` chỉ `tv4` nhận ra biển chỉ dẫn xanh *Trường Mẫu Giáo* (`f0–f39`) và `tv2` đặt lệch khung biển cấm (`F1 = 0,06`). Nguyên nhân là v0 chưa chốt ngưỡng kích thước tối thiểu và phạm vi bó vỉa bị che khuất trước khi vào vòng 1.
3. **Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?**
   Trước khi bắt đầu Round 1, **TV3 (Guideline owner)** sẽ tổ chức soát nhanh 3–5 frame khó nhất của overlap clip để chốt rõ ví dụ dương/âm cho biển ở xa và bó vỉa bị che; **TV1 (Trưởng nhóm / Data lead)** đặt mốc đồng bộ `git pull` cố định giữa các vòng và chạy `check_tracks` + `scrub` tự động ngay sau mỗi đợt export để tránh dồn việc sang cuối buổi.
