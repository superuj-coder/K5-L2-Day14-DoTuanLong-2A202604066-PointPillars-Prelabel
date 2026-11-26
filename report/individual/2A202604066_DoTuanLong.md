# Báo cáo Day 14 — Đỗ Tuấn Long — 2A202604066

- Mã học viên dùng với `--student`: `2A202604066`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao: box thừa nhiều, sót ko đáng kể nên score_thr sẽ là tham số giảm công sửa nhiều nhất, khiến máy cần chắc chắn hơn trong việc đặt box

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 48 | 1 | 3 | 16.9 |
| `best_config.json` (`score_thr=0.5`, `min_points=10`) | 8 | 10 | 1 | 12.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`; `min_points` tăng từ `0` lên `10`. Các giá trị `min_points=0`, `5`, `10` cho cùng kết quả trên tập A trong sweep, nên `min_points` không làm thay đổi chi phí ở ba frame này.
- Kết quả leave-one-out (tính từ các chi phí từng frame trong `sweep.csv`; các giá trị `min_points` hòa nhau):
  - Bỏ `s02f46`: chọn `score_thr=0.5`, `min_points=0` (tương đương `5` hoặc `10`), chi phí trên frame bỏ ra `6.9`; tốt nhất có thể trên frame này là `6.9`.
  - Bỏ `s04f42`: chọn `score_thr=0.5`, `min_points=0` (tương đương `5` hoặc `10`), chi phí trên frame bỏ ra `2.3`; tốt nhất có thể trên frame này là `2.3`.
  - Bỏ `s05f31`: chọn `score_thr=0.5`, `min_points=0` (tương đương `5` hoặc `10`), chi phí trên frame bỏ ra `3.7`; tốt nhất có thể trên frame này là `3.7`.
- Cấu hình có ổn định trên từng frame không? Trong phép leave-one-out này, lựa chọn `score_thr=0.5` lặp lại ở cả ba lượt và đạt chi phí thấp nhất có thể trên từng frame giữ lại nên tôi chọn cấu hình này

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604066/compare/s02f46.jpg)

- So sánh cấu hình gốc với cấu hình đã tune: chi phí giảm từ 16.9 xuống 12.9 (24%). 
- Dự đoán ở mục 1 đúng, dựa trên cấu hình gốc cần xóa 48 box, thêm 1 box, sửa 3 box; cấu hình đã tune cần xóa 8 box, thêm 10 box, sửa 1 box.

## 4. Tập B

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 43 | 21 | 2 | 34.9 |

- Phần tốn công theo công thức nhiều nhất là thêm 21 box bị bỏ sót (21 điểm chi phí); 43 box thừa cần xóa đóng góp 12.9 điểm, còn 2 box cần sửa đóng góp 1 điểm. Tổng chi phí là 34.9.

## 5. Giới hạn

- Cấu hình được tune trên 3 frame A nên có thể chưa đại diện cho các tình huống trong 12 frame B hoặc toàn bộ dữ liệu.
- Model được huấn luyện trên KITTI với 3 lớp chính; Truck và Bus được suy ra bằng quy tắc kích thước, nên việc phân lớp hai loại này có thể chưa chính xác.
- Chi phí sửa là điểm tính theo công thức xóa/thêm/sửa hộp và chỉ xét vật trong phạm vi 50 m; con số này không phải thời gian làm nhãn thực tế.
