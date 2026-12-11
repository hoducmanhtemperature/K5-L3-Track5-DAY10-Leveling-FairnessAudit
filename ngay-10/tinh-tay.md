# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.625 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có, vì cả hai nhóm Nam và Nữ đều có tỷ lệ được duyệt bằng nhau là 0.50 (5 trên 10 người mỗi nhóm), nên chênh lệch bằng 0 và tỷ số bốn phần năm đạt 1.00.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không, vì trong số những ứng viên thật sự đủ điều kiện sau 3 tháng lái thử, 100% ứng viên Nam đủ điều kiện được duyệt (5/5, TPR = 1.00) trong khi chỉ 62,5% ứng viên Nữ đủ điều kiện được duyệt (5/8, TPR = 0.625), khiến 3 ứng viên Nữ đủ năng lực bị từ chối oan.
