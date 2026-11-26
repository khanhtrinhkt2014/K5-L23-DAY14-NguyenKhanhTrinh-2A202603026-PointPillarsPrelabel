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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
