# Báo cáo pre-label

- Model: YOLOE-26s-seg (Ultralytics 8.4.226)
- Pre-label: 2A202603342_clip_421_model.xml (2 track)
- Đã sửa: 2A202603342_clip_421_review.xml (5 track)
- Đã review: 2/2 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 0 (0%) | 2 (100%) | 5 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

> Tỉ lệ edit bằng 0: bạn đã mở xem từng track chưa? Giữ nguyên lỗi của model làm đồng thuận cao giả.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | traffic_sign | f0–f49 | 50 |
| #1 | traffic_sign | f0–f49 | 50 |
| #2 | traffic_sign | f0–f49 | 50 |
| #3 | traffic_sign | f0–f49 | 50 |
| #4 | traffic_sign | f0–f49 | 50 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| delete | 0 | — | traffic_sign | Bắt nhầm biển quảng cáo nền xanh lá ("NSG Ads") trên thành cầu vượt, không phải biển báo giao thông. |
| delete | 1 | — | traffic_sign | Khung chỉ trúng biển chỉ dẫn ở f5 rồi nhảy sang biển quảng cáo "NSG Ads" từ f15–f49 (lỗi đối tượng + false positive). |

## Phân tích 3 ví dụ model bỏ sót (missed)

1. **`#3 traffic_sign` (`clip_421`, `f0–f49`, 50 frame):** Biển cấm đi ngược chiều (tròn đỏ) ở mép phải ảnh (vùng `x≈1226–1255, y≈419–445`). Kích thước nhỏ (~28×26 px) và nằm sát biên khung hình nên `YOLOE-26s-seg` bỏ sót toàn bộ clip.
2. **`#4 traffic_sign` (`clip_421`, `f0–f49`, 50 frame):** Biển tròn xanh dương ngay dưới biển cấm ở mép phải (`x≈1228–1262, y≈451–479`). Nằm sát mép phải, độ tương phản thấp trong nền xe đông nên model không phát hiện.
3. **`#0 traffic_sign` (`clip_421`, `f0–f49`, 50 frame):** Biển báo nhỏ gắn trên lan can cầu vượt bên trái (`x≈192–202, y≈282–301`, kích thước ~10×19 px). Đối tượng quá nhỏ so với độ phân giải phát hiện của model ở ngưỡng `conf=0.30`.

*Ghi chú về `edit = 0%`:* Không phải do bỏ qua review mà do cả 2/2 track pre-label (`#0`, `#1`) đều bắt nhầm biển quảng cáo thương mại (100% `delete`) nên annotator đã xóa sạch và gán mới 5 biển báo giao thông thật (`missed = 5`).
