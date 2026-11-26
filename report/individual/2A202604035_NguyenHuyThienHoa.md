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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604035/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604035/frames_B.txt --config d14_2A202604035/best_config.json --gt d14_2A202604035/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
