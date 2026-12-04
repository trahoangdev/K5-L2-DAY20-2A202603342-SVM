# Báo cáo đồng thuận (IAA)

- File: 2A202603342_clip_086_tv1.xml, 2A202603342_clip_086_tv2.xml, 2A202603342_clip_086_tv4.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## tv1 ↔ tv2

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

## tv1 ↔ tv4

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

## tv2 ↔ tv4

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

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 65 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 65 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 21 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| tv1 | 0 | 203 | — |
| tv2 | 0 | 120 | — |
| tv4 | 0 | 133 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
