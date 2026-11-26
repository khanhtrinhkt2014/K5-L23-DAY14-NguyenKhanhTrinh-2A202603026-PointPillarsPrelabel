# Báo cáo Day 14 — Nguyễn Khánh Trình — 2A202603026

- Mã học viên dùng với `--student`: `2A202603026`
- `seed_tag` trong `frames_A.txt`: `393590736f` (A = s01f12, s04f27, s05f20)

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (nâng từ 0.1 lên khoảng 0.3–0.4), `min_points` là tham số phụ.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): ảnh BEV tập A có **box thừa nhiều hơn hẳn box sót**. Đo cấu hình gốc với `ref_A.json`: model ra 87 box, tham chiếu chỉ có 40; xóa 50, thêm 3, sửa 2 → chi phí 19.0. Riêng phần xóa đã chiếm 50 × 0.3 = 15.0 / 19.0 (≈79%), thêm chỉ 3.0, sửa 1.0. Box thừa dồn vào s01f12 (xóa 22) và s05f20 (xóa 26); s04f27 gần như sạch (xóa 2). Tôi đoán phần lớn box thừa là box score thấp, nên nâng ngưỡng score sẽ cắt được phần lớn chi phí xóa.
- Rủi ro tôi đoán trước: thêm box sót tốn 1.0, gấp ~3 lần xóa (0.3). Ngưỡng quá cao (ví dụ 0.4 + `min_points=5` ở demo bài giảng làm Cyclist ở s05f40 giảm từ 12 xuống 6) có thể xóa luôn box đúng, làm tăng `thêm`. Vì vậy tôi đoán mức tối ưu nằm ở khoảng 0.3, không phải ngưỡng cao nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 50 | 3 | 2 | 19.0 |
| `best_config.json` (`score_thr=0.4`) | 19 | 4 | 2 | 10.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → **0.4**. `min_points` giữ 0: ở `score_thr=0.4` ba giá trị 0/5/10 cho cùng kết quả (10.7), nên không có lý do thêm bộ lọc.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.9 (tốt nhất có thể 4.5)
  s04f27: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.3 (tốt nhất có thể 0.3)
  s05f20: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.9 (tốt nhất có thể 3.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - **Không ổn định hoàn toàn.** Theo `sweep.csv`, `score_thr=0.4` tốt nhất ở s01f12 (4.5 so với 5.9 của 0.5) và s04f27 (0.3 so với 1.3), nhưng s05f20 lại thích 0.5 (3.9 so với 5.9). Vì vậy leave-one-out nhảy giữa 0.4 và 0.5 tùy frame bị bỏ ra.
  - Tổng chi phí leave-one-out là 5.9 + 1.3 + 5.9 = **13.1**, cao hơn 10.7 khi tune và chấm trên cùng 3 frame. Con số 10.7 là lạc quan; ước lượng ngoài mẫu trung thực hơn là 13.1, tức giảm khoảng 31% so với gốc 19.0, không phải 44%.
  - Tôi vẫn chọn 0.4 vì: (1) tổng thấp nhất trên cả 3 frame; (2) 0.4 và 0.5 chỉ cách nhau 0.4 điểm, nằm trong mức nhiễu của 3 frame, nên tôi xét thêm loại lỗi: 0.5 sót 9 box, 0.4 chỉ sót 4. Box sót là lỗi khó hơn với người sửa, vì phải tự phát hiện vật thể model không vẽ; box thừa thì nhìn thấy ngay để xóa; (3) cả hai ngưỡng đều tốt hơn hẳn gốc ở mọi frame, nên hướng "nâng ngưỡng" là chắc chắn, chỉ mức chính xác là chưa chắc.

## 3. Trước/sau (bước 8)

![so sánh s05f20](../../d14_2A202603026/compare/s05f20.jpg)

- `scripts/pp_compare.py` báo **giảm 44%** công sửa trên tập A (19.0 → 10.7; s01f12 8.6 → 4.5, s04f27 0.6 → 0.3, s05f20 9.8 → 5.9). Đây là số đo trên chính 3 frame dùng để tune; theo leave-one-out ở mục 2, mức giảm ngoài mẫu chỉ khoảng 31%.
- Ảnh s05f20 (frame còn tốn công nhất): số box đỏ cần xóa giảm từ 26 xuống 13, các box xanh lá đúng vẫn giữ nguyên. Box đỏ còn lại phần lớn nằm ở mép đường và hàng cây xa (khoảng 30–50 m). Hai box xanh dương bị sót vẫn còn nguyên ở cả hai bên: nâng ngưỡng score chỉ bớt được box thừa, không bao giờ thêm được box sót.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **đúng một phần.**
  - Đúng tham số: `score_thr` là tham số quyết định. `min_points` gần như vô tác dụng: ở ngưỡng 0.1–0.3 chỉ bớt 1–2 box thừa (chi phí giảm 0.3–0.6), từ 0.4 trở lên không thay đổi gì. Tức là box còn sống sau ngưỡng 0.4 đều có từ 10 điểm trở lên.
  - Sai mức tối ưu: tôi đoán khoảng 0.3, thực tế là 0.4. Ở 0.3 vẫn còn xóa 37 (chỉ bớt 13 so với gốc 50); lên 0.4 xóa giảm còn 19 trong khi thêm giữ ở 4. Nghĩa là rất nhiều box thừa có score trong khoảng 0.3–0.4, cao hơn tôi nghĩ.
  - Đúng phần rủi ro: lên 0.5 thì xóa chỉ còn 7 nhưng thêm tăng từ 4 lên 9. Năm box sót thêm tốn 5 × 1.0 = 5.0, lớn hơn phần xóa tiết kiệm được 12 × 0.3 = 3.6, nên tổng tăng lại 10.7 → 11.1.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603026/frames_B.txt --config d14_2A202603026/best_config.json --gt d14_2A202603026/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 91 | 16 | 15 | 50.8 |

Tổng 12 frame: GT 143, dự đoán 218, khớp 127. Trung bình 4.2 điểm/frame, cao hơn tập A sau tune (10.7 / 3 = 3.6 điểm/frame) và gần với ước lượng leave-one-out (13.1 / 3 = 4.4 điểm/frame). Cấu hình tune trên 3 frame A chuyển sang B có kém đi, đúng như leave-one-out đã báo trước.

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s02f11 | 7 | 0 | 2 | 3.1 |
| s02f36 | 12 | 3 | 0 | 6.6 |
| s02f51 | 10 | 0 | 1 | 3.5 |
| s03f09 | 6 | 2 | 0 | 3.8 |
| s03f25 | 8 | 0 | 0 | 2.4 |
| s03f48 | 13 | 1 | 1 | 5.4 |
| s04f10 | 3 | 1 | 3 | 3.4 |
| s04f38 | 1 | 2 | 0 | 2.3 |
| s04f53 | 2 | 1 | 0 | 1.6 |
| s05f03 | 12 | 1 | 4 | 6.6 |
| s05f26 | 11 | 1 | 3 | 5.8 |
| s05f44 | 6 | 4 | 1 | 6.3 |

- Loại box tốn công sửa nhất ở tập B: **box thừa** vẫn chiếm phần lớn chi phí: 91 × 0.3 = 27.3 / 50.8 (≈54%); thêm box sót 16.0 (≈31%); sửa 7.5 (≈15%).
  - Theo lớp (tôi ghép thô theo khoảng cách tâm < 1.5 m trong 50 m, không phải phép ghép IoU của script, nên chỉ là ước lượng): box **Car** thừa nhiều nhất về số lượng (khoảng 60 box). **Cyclist** có tỉ lệ sai cao nhất: model ra 34 Cyclist trong 50 m nhưng tham chiếu chỉ có 13, khoảng 26 box Cyclist phải xóa.
  - Phần thêm: khoảng 6 trong 16 box sót là **Truck (5) và Bus (1)**, hai lớp model KITTI không có. Đây là lỗi chỉnh `score_thr` không bao giờ sửa được.
  - Chi phí cao nhất rơi vào frame đông xe ở scene 02 và 05 (s02f36, s05f03 cùng 6.6; s05f44 6.3, trong đó s05f44 có 4 box sót).

## 5. Giới hạn

- **Chỉ 3 frame để tune:** leave-one-out đã cho thấy cấu hình tốt nhất đổi theo frame và chi phí ngoài mẫu (13.1) cao hơn trong mẫu (10.7). Con số 44% không nên coi là mức giảm chắc chắn.
- **Model huấn luyện trên KITTI:** chỉ có Car / Cyclist / Pedestrian, không có Truck/Bus, nên xe tải và xe buýt phải xử lý bằng luật kích thước hoặc sửa tay; chỉnh ngưỡng không khắc phục được việc này.
- **Chi phí là công thức** (0.3 × xóa + 1.0 × thêm + 0.5 × sửa), chưa phải thời gian sửa thật; không thể quy ra "tiết kiệm X giờ công".
- **Nhãn tham chiếu do chính tôi sửa:** `ref_A.json` mang thiên lệch của một người gán nhãn; tune theo nó có thể khớp với thói quen của tôi hơn là với guideline.
- **Một ngưỡng chung cho mọi lớp:** chưa thử `thr_car` / `thr_cyc` / `thr_ped` riêng; chỉ chấm box trong 50 m.
