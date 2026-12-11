# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác tổng thể chỉ giảm 1,6 điểm phần trăm từ `0.708` (v1) xuống `0.692` (v2), trong khi DI của `khu_vuc` tăng vọt từ `0.47` lên `0.99`, `nhom_tuoi` từ `0.78` lên `0.95` và `gioi_tinh` từ `0.85` lên `0.91`. Độ chính xác ở đây không phải thước đo trung lập vì nó đang đo mức độ mô hình **bắt chước nhãn `ket_qua` cũ của nhân viên tuyển dụng** (vốn duyệt `TINH_LAN_CAN` chỉ `0.38` so với `0.57` ở nội/ngoại thành dù điểm test ngang nhau), nên độ chính xác cao hơn ở v1 chỉ phản ánh việc v1 học lặp lại thiên lệch vùng miền giỏi hơn.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Sau giảm thiểu, hai chỉ số vẫn còn chênh đáng chú ý là `EO` (chênh TPR) theo giới tính ở mức `0.12` (Nam `0.74` vs Nữ `0.62`), `EO` theo nhóm tuổi ở mức `0.16` (50+ `0.88` vs dưới 50 `0.72`), và `PP` (chênh PPV) ở khu vực tăng lên `0.21` (`TINH_LAN_CAN` `0.54` vs `NOI_THANH` `0.75`). Nhóm đề nghị sửa từ gốc dữ liệu và quy trình thay vì dùng ngưỡng nhóm gây rủi ro pháp lý: bắt buộc chuẩn hóa ô nhập `nam_kinh_nghiem` để xóa chênh lệch thiếu dữ liệu (25% Nữ vs 3% Nam), chuyển sang gán nhãn bằng kết quả vận hành thực tế sau 3 tháng lái thử, và giữ nhân viên tuyển dụng duyệt 100% trường hợp bị đề xuất từ chối kèm kênh khiếu nại 3 ngày làm việc.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Với `n = 40` ứng viên nhóm `50 trở lên` (4% tập 977 hồ sơ), nhóm chỉ có thể ghi nhận dấu hiệu ban đầu rằng v2 đã kéo tỷ lệ duyệt nhóm này lên `0.53` (so với `0.42` ở v1, `DI = 0.95`) và `TPR` đạt `0.88` nhưng sai số mẫu rất lớn (chỉ 1–2 hồ sơ đổi kết quả đã làm tỷ lệ nhảy 2,5–5 điểm phần trăm). Nhóm **không thể kết luận chắc chắn** rằng mô hình đã hoàn toàn công bằng hay ổn định dài hạn cho nhóm tuổi 50+, mà bắt buộc phải gắn nhãn "nhóm nhỏ" trong model card và đặt điều kiện thu thập thêm mẫu trước khi thẩm định lại.

## Nguồn đã kiểm lại

- `ket-qua/v1-mo-hinh.json`, `ket-qua/v1-cong-bang.md`, `ket-qua/v2-mo-hinh.json`, `ket-qua/v2-cong-bang.md`, `ket-qua/v2-du-doan.csv`.
- `du-lieu/dac-trung-de-xuat.csv`, `du-lieu/hai-muoi-ung-vien.csv`, `du-lieu/giai-thich-h01232.md`, `du-lieu/ho-so-huan-luyen.csv`.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
