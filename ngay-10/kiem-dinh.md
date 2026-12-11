# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: Khu vực sống (`khu_vuc`) là chênh lệch nghiêm trọng nhất với `DI = 0.47`, `DP = 0.32` và `EO = 0.21` (nhóm `TINH_LAN_CAN`, `n = 192`, tỷ lệ duyệt chỉ `0.29` so với `0.60` ở `NOI_THANH` và `NGOAI_THANH` dù PP gần bằng nhau `0.01`); ngoài ra `nhom_tuoi` có `DI = 0.78` dưới ngưỡng 0.80 (`50 trở lên`, `n = 40` nhóm nhỏ) và `gioi_tinh` có chênh TPR `EO = 0.13` (Nam `0.75` vs Nữ `0.62`).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: DriverFast là công cụ sàng lọc đầu vào quyết định cơ hội tiếp cận việc làm (mang tính chọn lọc/hỗ trợ, nơi ứng viên chịu thiệt khi bị từ chối oan), trong khi nhãn `ket_qua` trong tập huấn luyện là quyết định lịch sử của nhân viên tuyển dụng vốn đã mang thiên lệch theo khu vực và giới tính (Ngày 7). Các chỉ số phụ thuộc nhãn như EO hay PP sẽ hợp thức hóa thiên lệch cũ của nhãn (như ở v1, PP của khu vực chỉ chênh 0.01 dù tỷ lệ duyệt tỉnh lân cận chưa bằng một nửa nội thành). Do đó, tỷ số tỷ lệ duyệt giữa các nhóm (`DI`, quy tắc bốn phần năm >= 0.80) là thước đo chính phù hợp nhất để chặn tác động bất lợi (disparate impact), kết hợp theo dõi thêm `EO` (TPR) để kiểm soát tỷ lệ bỏ sót ứng viên đủ năng lực.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: Theo `gioi_tinh`: DI tăng từ 0.85 lên 0.91; theo `nhom_tuoi`: DI tăng từ 0.78 lên 0.95; theo `khu_vuc`: DI tăng mạnh từ 0.47 lên 0.99. Cả ba chiều đều vượt ngưỡng chấp nhận 0.80.
- Độ chính xác v2: 0.692
- Đánh đổi: Độ chính xác so với nhãn cũ giảm 1,6 điểm phần trăm (từ 0.708 xuống 0.692) vì v2 ngừng bắt chước thiên lệch vùng miền của nhân viên tuyển dụng cũ. Tuy nhiên hai chỉ số phụ xấu đi theo định lý đánh đổi: (1) chênh PPV (`PP`) tăng từ 0.01 lên 0.21 ở `khu_vuc` và từ 0.10 lên 0.14 ở `gioi_tinh` do tỷ lệ nhãn duyệt lịch sử vốn chênh giữa các nhóm; (2) chênh TPR (`EO`) ở `nhom_tuoi` tăng từ 0.03 lên 0.16 (nhóm 50 trở lên chỉ n = 40 người, TPR 0.88 so với 0.72 ở dưới 50), và `EO` ở `gioi_tinh` vẫn còn 0.12 (Nam 0.74 vs Nữ 0.62) do biến `nam_kinh_nghiem` bị thiếu 25% ở Nữ so với 3% ở Nam.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00903
- Hai lý do chính, viết cho ứng viên: (1) Điểm bài kiểm tra kỹ năng và luật giao thông hiện tại của bạn đạt 60 điểm, thấp hơn mức điểm mục tiêu cần thiết để đạt chuẩn an toàn tuyển dụng; (2) Hồ sơ chưa khai báo số năm kinh nghiệm lái xe nên hệ thống không ghi nhận được điểm cộng từ kinh nghiệm thực tế dù bạn có lịch sử không vi phạm giao thông.
- Điều gì sẽ đổi kết quả: Bạn có thể ôn tập và đăng ký làm lại bài kiểm tra kỹ năng lái xe để nâng thêm ít nhất 15 điểm, đồng thời cập nhật đầy đủ số năm kinh nghiệm lái xe thực tế vào hồ sơ để được hệ thống đánh giá lại hoặc gửi yêu cầu tới bộ phận Tuyển dụng để nhân viên xem xét trực tiếp.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: Không duyệt chế độ tự động từ chối (giữ `HO_TRO` 100% có nhân viên tuyển dụng quyết định cuối và mở kênh khiếu nại phản hồi trong 3 ngày làm việc); bắt buộc hoàn tất 4 điều kiện trước và sau phát hành: (1) chuẩn hóa biểu mẫu tuyển dụng để giảm tỷ lệ bỏ trống `nam_kinh_nghiem` ở nhóm Nữ (25% vs 3%) nhằm kéo chênh TPR giới tính xuống dưới 0.10; (2) thu thập nhãn khách quan sau 3 tháng lái thử (tai nạn, vi phạm, hoàn thành chuyến) thay cho nhãn duyệt cũ để huấn luyện lại ở chu kỳ sau; (3) thu thập thêm dữ liệu nhóm 50 trở lên (`n = 40`) và nhóm giao thoa nhỏ (`Nữ × TINH_LAN_CAN`, `n = 19`) rồi kiểm định lại sau 6 tháng; (4) chỉ mở sang thị trường EU sau khi có dữ liệu và đánh giá sự phù hợp riêng cho EU trước 2/12/2027.
