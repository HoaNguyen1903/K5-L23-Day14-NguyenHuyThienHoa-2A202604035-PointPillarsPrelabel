# Báo cáo Day 14 — Nguyen Huy Thien Hoa — 2A202604035

- Mã học viên dùng với `--student`: `2A202604035`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Cả hai tham số `score_thr` và `min_points` (cùng với `range_m` nếu cần giới hạn vùng quan sát).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên tập A, box thừa rất nhiều (97 box dự đoán nhưng chỉ khớp 25, phải xóa tới 72 box so với chỉ 3 box sót). Với `score_thr`, model nhiều lúc nhận diện nhầm các bụi cây, cỏ cắt vuông vức hoặc các cụm điểm ngẫu nhiên không phải vật thể thật thành ô tô. Với `min_points`, có nhiều trường hợp cụm chỉ có khoảng 4–5 điểm LiDAR (thực tế không có gì) cũng bị gán thành ô tô. Ngoài ra, `range_m` cũng đáng lưu ý để giới hạn phạm vi các box ở quá xa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 72 | 3 | 6 | 27.6 |
| `best_config.json` | 12 | 5 | 6 | 11.6 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ `0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - `s03f25: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.2 (tốt nhất có thể 2.2)`
  - `s04f13: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.8 (tốt nhất có thể 4.7)`
  - `s05f32: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.6 (tốt nhất có thể 4.6)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có, cấu hình rất ổn định. Trên cả 3 lượt leave-one-out, cấu hình tốt nhất trên 2 frame còn lại luôn là `score_thr=0.5, min_points=0` và cho chi phí trên frame bỏ ra gần như bằng mức tốt nhất có thể (`2.2/2.2`, `4.8/4.7`, `4.6/4.6`). Vì vậy tôi chọn `best_config.json` này để pre-label tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604035/compare/s03f25.jpg)

- `scripts/pp_compare.py` báo giảm **58%** công sửa trên tập A (từ `27.6` xuống `11.6`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán đúng phần lớn. Do số box thừa ở cấu hình gốc rất cao (`72` box xóa so với chỉ `3` box thêm), việc nâng `score_thr` từ `0.1` lên `0.5` đã cắt được `60` box thừa (`72 -> 12`), trong khi chỉ làm tăng thêm `2` box bị sót (`3 -> 5`) và giữ nguyên `6` box cần sửa, giúp tổng chi phí giảm từ `27.6` xuống `11.6`. Điểm lệch nhẹ so với dự đoán là `min_points` không tạo thêm tác dụng khi đã dùng `score_thr = 0.5` (`min_points = 0, 5, 10` đều cho cùng `11.60`), vì các cụm nhiễu ít điểm thực chất đều có điểm tin cậy thấp và đã bị `score_thr = 0.5` lọc trước đó.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604035/frames_B.txt --config d14_2A202604035/best_config.json --gt d14_2A202604035/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 35 | 23 | 24 | 45.5 |

*(Tổng trên 12 frame trong phạm vi 50 m: GT 142, dự đoán 154, khớp 119.)*

- Loại box tốn công sửa nhất ở tập B: Các box `Car` bị lơ lửng (lệch cao độ `z`, không sát mặt đường nên phải chỉnh lại thủ công).

## 5. Giới hạn

- **Tập tune rất nhỏ (chỉ 3 frame):** Kết quả sweep chỉ tối ưu trên 3 frame tập A nên có thể chưa khái quát hết cho các bối cảnh khác nhau ở 12 frame tập B (trên tập B vẫn còn 35 box xóa, 23 box thêm và 24 box sửa).
- **Giới hạn của model KITTI trên dữ liệu VF:** Model học trên KITTI (LiDAR 64 tia, chỉ 90° phía trước, chỉ có 3 lớp `Car`, `Pedestrian`, `Cyclist`) nên không biết `Truck`/`Bus`, hay bỏ sót vật thể nhỏ/ở xa, và không ước lượng chuẩn cao độ mặt đường trên VF (gây ra nhiều box `Car` lơ lửng).
- **Công thức chi phí chỉ là ước lượng:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` (tính trong phạm vi 50 m, BEV IoU ≥ 0,3) chưa phản ánh chính xác thời gian thao tác thật trên CVAT (ví dụ chỉnh box `Car` lơ lửng theo 3 góc nhìn mất công hơn trọng số 0,5).
