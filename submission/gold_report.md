# So với team-gold và quyết định

Team-gold: `2A202603342_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| 2A202603342_clip_086_tv1 | 0,95 | 15,0 | 0 | 0,00 |
| 2A202603342_clip_086_tv2 | 0,98 | 15,0 | 0 | 0,00 |
| 2A202603342_clip_086_tv4 | 1,00 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| 2A202603342_clip_086_tv1 | lane | 68 | 7 | 7 | 0,91 |
| 2A202603342_clip_086_tv1 | road_curb | 44 | 0 | 0 | 1,00 |
| 2A202603342_clip_086_tv1 | traffic_sign | 57 | 1 | 1 | 0,98 |
| 2A202603342_clip_086_tv2 | lane | 71 | 4 | 4 | 0,95 |
| 2A202603342_clip_086_tv2 | road_curb | 44 | 0 | 0 | 1,00 |
| 2A202603342_clip_086_tv2 | traffic_sign | 58 | 0 | 0 | 1,00 |
| 2A202603342_clip_086_tv4 | lane | 75 | 0 | 0 | 1,00 |
| 2A202603342_clip_086_tv4 | road_curb | 44 | 0 | 0 | 1,00 |
| 2A202603342_clip_086_tv4 | traffic_sign | 58 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| 2A202603342_clip_086_tv1 | lane.style | 68 | 1,00 |
| 2A202603342_clip_086_tv1 | lane.color | 68 | 1,00 |
| 2A202603342_clip_086_tv1 | traffic_sign.group | 57 | 1,00 |
| 2A202603342_clip_086_tv2 | lane.style | 71 | 1,00 |
| 2A202603342_clip_086_tv2 | lane.color | 71 | 1,00 |
| 2A202603342_clip_086_tv2 | traffic_sign.group | 58 | 1,00 |
| 2A202603342_clip_086_tv4 | lane.style | 75 | 1,00 |
| 2A202603342_clip_086_tv4 | lane.color | 75 | 1,00 |
| 2A202603342_clip_086_tv4 | traffic_sign.group | 58 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 60 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 15 | 177 | Đã lấy mẫu |
| clip_004 | 8 | 100 | Đã lấy mẫu |
| clip_052 | 7 | 180 | Đã lấy mẫu |
| clip_089 | 8 | 69 | Đã lấy mẫu |
| clip_126 | 7 | 62 | Đã lấy mẫu |
| clip_174 | 8 | 174 | Đã lấy mẫu |
| clip_421 | 7 | 301 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `2A202603342_clip_004_tv1.xml` · `c2252a5b1befe737ed31071b3554b873ab4c5e07e863cabe762166e656f6e5ac`
- `2A202603342_clip_052_tv1.xml` · `374611bedede04efc7dc4cc2ad961f3b2b2df65ea57931e4cd48625398ab419f`
- `2A202603342_clip_086_team-gold.xml` · `ae0b02d3e2bd164b89dbd38f963bf672b2210988c7585247a140eacf1735a026`
- `2A202603342_clip_086_tv1.xml` · `1ef32e1ad6127812654824e9bd8cf15bdca23354e0a98773ee7c95a8332bd3b6`
- `2A202603342_clip_086_tv2.xml` · `85771ce37954519851c20dcd3b3a76f9a36694560b9496bf8d17c25fbe11834a`
- `2A202603342_clip_086_tv4.xml` · `a80806e5ee2a5a5bf6ac3857c88c5f9bfd7191ced95eb3c0c97866b87fa8c3e9`
- `2A202603342_clip_089_tv2.xml` · `8f793e7e399bf0598d526f62194236d8f487ce3ec488ebbd233b29970a264827`
- `2A202603342_clip_126_tv2.xml` · `090816516ffe5b2cdb05b1d70df730da4c509a2e5f236f49b450f6b6c6718dde`
- `2A202603342_clip_174_tv3.xml` · `0c6583a04735bf43801d9988ac574ef9c06aefa78f8384840b5a55b2f6ba4f77`
- `2A202603342_clip_421_tv4.xml` · `e3946c0d4ae9da6869ee5921cf71277725ef4b1cfa74a7a6c304512f8914170a`
- `qc2_sheet.csv` · `9fccb923941d3e633e018f6138fc4d1cfc1fd4b62fc4102a5290ac024ba8d2b9`
