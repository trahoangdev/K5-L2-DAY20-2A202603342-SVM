# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: 2A202603342_clip_086_tv1.xml, 2A202603342_clip_086_tv2.xml, 2A202603342_clip_086_tv4.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### tv1 ↔ tv2

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 39 | 11 | 31 | 0,78 | 0,56 | 0,65 | 11,2 | 0,08 |
| road_curb | polyline | 43 | 7 | 47 | 0,86 | 0,48 | 0,61 | 8,7 | 0,40 |
| traffic_sign | rectangle | 2 | 18 | 41 | 0,10 | 0,05 | 0,06 | — | — |

F1 gộp (micro): **0,52**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 39 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 39 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 2 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 84 track-frame đã khớp → **0,00 / 100 track-frame**

### tv1 ↔ tv4

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 56 | 19 | 14 | 0,75 | 0,80 | 0,77 | 6,9 | 0,46 |
| road_curb | polyline | 0 | 0 | 90 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 21 | 37 | 22 | 0,36 | 0,49 | 0,42 | — | — |

F1 gộp (micro): **0,46**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 56 | 1,00 | tốt (≥ 0,8) |
| lane.color | 56 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 21 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 77 track-frame đã khớp → **0,00 / 100 track-frame**

### tv2 ↔ tv4

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 48 | 27 | 2 | 0,64 | 0,96 | 0,77 | 7,4 | 0,33 |
| road_curb | polyline | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 1 | 57 | 19 | 0,02 | 0,05 | 0,03 | — | — |

F1 gộp (micro): **0,39**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 48 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 48 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 1 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 49 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 65 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 65 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 21 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| tv1 | 0 | 203 | — |
| tv2 | 0 | 120 | — |
| tv4 | 0 | 133 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `2A202603342_clip_086_tv1.xml` · `64a0c5847004bb92fa19fc1ea65c3d1328943182c65213327cdc1a320f1c23ba`
- `2A202603342_clip_086_tv2.xml` · `ac4b13c3515258ef238589c414c6185879cb89ec4db20804768b72753662fdf8`
- `2A202603342_clip_086_tv4.xml` · `eb4daedb7e49059c864dc7086d5646241d24337a7fff233407b2d526252b2be6`

## IAA v1

- File: 2A202603342_clip_086_tv1.xml, 2A202603342_clip_086_tv2.xml, 2A202603342_clip_086_tv4.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### tv1 ↔ tv2

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 71 | 4 | 4 | 0,95 | 0,95 | 0,95 | 3,2 | 0,85 |
| road_curb | polyline | 44 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,8 | 1,00 |
| traffic_sign | rectangle | 56 | 2 | 2 | 0,97 | 0,97 | 0,97 | — | — |

F1 gộp (micro): **0,97**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 71 | 1,00 | tốt (≥ 0,8) |
| lane.color | 71 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 56 | 1,00 | tốt (≥ 0,8) |

ID switch: **0** trên 171 track-frame đã khớp → **0,00 / 100 track-frame**

### tv1 ↔ tv4

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 66 | 9 | 9 | 0,88 | 0,88 | 0,88 | 5,7 | 0,53 |
| road_curb | polyline | 44 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,8 | 1,00 |
| traffic_sign | rectangle | 55 | 3 | 3 | 0,95 | 0,95 | 0,95 | — | — |

F1 gộp (micro): **0,93**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 66 | 1,00 | tốt (≥ 0,8) |
| lane.color | 66 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 55 | 1,00 | tốt (≥ 0,8) |

ID switch: **0** trên 165 track-frame đã khớp → **0,00 / 100 track-frame**

### tv2 ↔ tv4

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 71 | 4 | 4 | 0,95 | 0,95 | 0,95 | 3,6 | 0,72 |
| road_curb | polyline | 44 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,0 | 1,00 |
| traffic_sign | rectangle | 58 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,98**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 71 | 1,00 | tốt (≥ 0,8) |
| lane.color | 71 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 58 | 1,00 | tốt (≥ 0,8) |

ID switch: **0** trên 173 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 75 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 75 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 58 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| tv1 | 0 | 177 | — |
| tv2 | 0 | 177 | — |
| tv4 | 0 | 177 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `2A202603342_clip_086_tv1.xml` · `1ef32e1ad6127812654824e9bd8cf15bdca23354e0a98773ee7c95a8332bd3b6`
- `2A202603342_clip_086_tv2.xml` · `85771ce37954519851c20dcd3b3a76f9a36694560b9496bf8d17c25fbe11834a`
- `2A202603342_clip_086_tv4.xml` · `a80806e5ee2a5a5bf6ac3857c88c5f9bfd7191ced95eb3c0c97866b87fa8c3e9`

## Phân tích bất đồng

Ba bất đồng lớn nhất quan sát trên overlap clip `clip_086` (cảnh đêm, 50 frame) ở vòng v0 và cách nhóm xử lý sang vòng v1:

1. **`road_curb` bị xe đỗ che khuất ban đêm (`clip_086`, `f0–f49`, `EC-TV1-006`, `R-TRK-02` / `CR-2A-01`):** Ở v0, `tv1` gán cả hai bên bó vỉa (`90` track-frame), `tv2` chỉ gán bó vỉa phải (`50` track-frame), còn `tv4` bỏ qua toàn bộ (`0` track-frame) khiến `F1 road_curb` chỉ đạt `0,00` (`tv1↔tv4`, `tv2↔tv4`) và `0,61` (`tv1↔tv2`, lệch TB `8,7 px`). Nhóm phân loại B, đối chiếu ảnh thật và thống nhất ở vòng 2 chỉ gán bó vỉa phía làn xe chạy (bên phải, `f0–f46`) kèm `occluded=1` ở đoạn bị che một phần, loại bỏ bó vỉa đối diện bị che kín; kết quả v1 đưa `F1 road_curb` lên **`1,00`** trên cả 3 cặp (lệch TB `0,0–0,8 px`, `100% ≤ 5 px`).
2. **`traffic_sign` ban đêm ở xa và biển chỉ dẫn xanh (`clip_086`, `f0–f39` và `f26–f49`, `EC-TV1-007`, `R-TRK-04` / `CR-2A-02`):** Ở v0, `tv1` gán 1 biển cấm tròn từ `f0–f49` (`43` tf, gồm đoạn rất nhỏ `<16 px` đầu clip), `tv4` gán 2 biển gồm biển chỉ dẫn xanh *Trường Mẫu Giáo Việt - Triều Hữu Nghị* (`group=information`, `f0–f39`, `34` tf) và biển cấm tròn từ `f26–f49` (`group=prohibitory`, `24` tf), còn `tv2` chỉ gán 1 biển lệch vị trí (`20` tf), làm `F1 traffic_sign` rơi xuống `0,06` (`tv1↔tv2`), `0,03` (`tv2↔tv4`) và `0,42` (`tv1↔tv4`). Sau khi phóng to xác nhận biển xanh gắn cột sọc đỏ-trắng là biển chỉ dẫn giao thông thật và biển cấm tròn chỉ rõ từ `f26` sau tán cây, vòng 2 đưa `F1 traffic_sign` lên **`0,95–1,00`** và Krippendorff α của `traffic_sign.group` đạt **`1,000`** (`58` đơn vị).
3. **`lane` vạch trắng đứt `R1` và độ lệch polyline (`clip_086`, `f0–f49`, `EC-TV1-008`, `R-TRK-01` / `CR-2A-03`):** Ở v0, `tv2` bỏ sót hoàn toàn vạch trắng đứt `R1` (chỉ gán vạch vàng liền `L1`) làm `F1 lane` chỉ đạt `0,65` (`tv1↔tv2`, lệch TB `11,2 px`, chỉ `8% ≤ 5 px`), đồng thời `tv4` thiếu cờ `occluded=1` ở biên khoảng vắng giữa các nét đứt. Ở vòng 2, cả 3 annotator đều gán đủ 2 làn (`L1` vàng liền + `R1` trắng đứt) và căn sát mép vạch, nâng `F1 lane` lên **`0,88–0,95`**, giảm lệch TB xuống **`3,2–5,7 px`** (`53%–85% ≤ 5 px`), giữ `ID switch = 0` và `flicker = 0`, với Krippendorff α của `lane.style` và `lane.color` cùng đạt **`1,000`** (`75` đơn vị).

*Ghi chú chỉ số chưa xác định:* `traffic_light.color` có `0` đơn vị trên `clip_086` vì clip overlap không có đèn giao thông (đèn giao thông được kiểm trên `clip_052`, `flicker = 0`).


Ba bất đồng lớn nhất ở vòng `v0` trên overlap `clip_086` (cảnh đêm đô thị, 50 frame; F1 micro v0 đạt `0,52` ở `tv1↔tv2`, `0,46` ở `tv1↔tv4`, `0,39` ở `tv2↔tv4`) và cách nhóm xử lý sang vòng `v1`:

1. **`road_curb` bị che khuất ban đêm (`clip_086`, `f0–f49`, `EC-TV1-006`, `R-TRK-02` / `CR-2A-01`):** Ở `v0`, `tv1` gán 2 bó vỉa trái+phải (`90` tf), `tv2` gán 1 bó vỉa phải (`50` tf), còn `tv4` bỏ qua toàn bộ (`0` tf) khiến F1 `road_curb` giữa `tv1↔tv4` và `tv2↔tv4` bằng `0,00`, còn `tv1↔tv2` là `0,61` (lệch TB `8,7 px`). Khi mở ảnh đối chiếu ở Task 5, bó vỉa trái thuộc làn ngược chiều bị xe máy đỗ che kín hầu hết clip, trong khi bó vỉa phải phía làn xe chạy nhìn rõ từ `f0–f46`. Sang `v1`, cả 3 annotator cùng bám bó vỉa phải với cờ `occluded=1` tại đoạn che cục bộ → F1 `road_curb` tăng lên `1,00` trên cả 3 cặp và độ lệch TB giảm xuống `0,0–0,8 px` (`100% ≤ 5 px`).
2. **`traffic_sign` ở xa và biển chỉ dẫn xanh (`clip_086`, `f0–f49`, `EC-TV1-007`, `R-TRK-04` / `CR-2A-02`):** Ở `v0`, F1 `traffic_sign` chỉ đạt `0,06` (`tv1↔tv2`), `0,03` (`tv2↔tv4`) và `0,42` (`tv1↔tv4`) do 3 nguyên nhân: (a) biển chỉ dẫn xanh gắn trên cột sọc đỏ-trắng (*Trường Mẫu Giáo Việt - Triều Hữu Nghị →*, `f0–f39`, `group=information`) chỉ `tv4` nhận diện; (b) biển cấm tròn bên phải (`group=prohibitory`) bị tán cây/xe che ở `f19–f25` nên `tv1` gán từ `f0` (khi còn rất nhỏ) còn `tv4` chỉ bắt đầu từ `f26`; (c) `tv2` khoanh lệch vị trí biển. Sang `v1`, sau khi đối chiếu khung hình phóng to, cả 3 bản cùng gán đủ 2 biển (`information` `f0–f39` và `prohibitory` `f26–f49`) → F1 `traffic_sign` tăng lên `0,95–1,00`, và Krippendorff α cho `traffic_sign.group` đo được trên `58` đơn vị đạt `1,000` (CI 95% `[1,000; 1,000]`).
3. **`lane` vạch trắng đứt `R1` và độ bám polyline (`clip_086`, `f0–f49`, `EC-TV1-008`, `R-TRK-01` / `CR-2A-03`):** Ở `v0`, F1 `lane` mới đạt `0,65` (`tv1↔tv2`, lệch TB `11,2 px`, chỉ `8% ≤ 5 px`) và `0,77` (`tv1↔tv4`, `tv2↔tv4`) vì `tv2` bỏ sót vạch trắng đứt `R1` (`25` tf) và `tv1` thiếu nét đứt cuối ở `f44–f49`. Sang `v1`, cả 3 người đều gán đủ `L1` vàng liền (`50` tf) và `R1` trắng đứt (`25` tf), giữ `ID switch = 0` (`0,00 / 100 tf`) và `Flicker = 0` → F1 `lane` tăng lên `0,88–0,95`, độ lệch TB giảm còn `3,2–5,7 px`, và F1 micro toàn clip tăng từ `0,39–0,52` (v0) lên `0,93–0,98` (v1).

*Giải thích chỉ số chưa đo được:* `traffic_light.color` có `0` đơn vị ở cả `v0` và `v1` vì `clip_086` là đoạn đường phố ban đêm không có nút giao đèn tín hiệu; độ ổn định màu đèn được kiểm trên `clip_052` (`2` đèn xanh, `0` flicker).


