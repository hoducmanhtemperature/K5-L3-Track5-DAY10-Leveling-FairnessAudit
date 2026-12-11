# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast (`A10`), phiên bản `v2`, ngày `2026-12-12`.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic nhị phân (`ngưỡng = 0.50`, kiểm định chéo 5 phần), chỉ dùng 4 đặc trưng liên quan trực tiếp công việc (`diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem`, `loai_xe`), đã loại bỏ toàn bộ 5 thuộc tính nhạy cảm và biến đại diện (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`).

## 2. Mục đích sử dụng

- Dùng cho: Hỗ trợ xếp thứ tự ưu tiên và gợi ý đánh giá sơ bộ hồ sơ ứng tuyển tài xế tại Việt Nam cho nhân viên tuyển dụng CaseCo (`HO_TRO`), giúp rút ngắn thời gian duyệt mà vẫn giữ nhân viên tuyển dụng ra quyết định cuối cùng.
- Không được dùng cho: Tuyệt đối không dùng để tự động từ chối hồ sơ ứng viên mà không có nhân viên tuyển dụng xem lại; không dùng cho thị trường EU (Đức, Ba Lan) khi chưa có dữ liệu EU và đánh giá sự phù hợp theo EU AI Act; không dùng để xếp hạng thưởng, kỷ luật hay khóa tài khoản tài xế đang làm việc.

## 3. Nhóm người được đánh giá

- Ứng viên tài xế mới nộp hồ sơ qua app CaseCo giai đoạn 2025–2026 (977 hồ sơ hợp lệ), được kiểm định phân tách theo giới tính (`Nam` 855, `Nữ` 122), nhóm tuổi (`dưới 50` 937, `50 trở lên` 40 — nhóm nhỏ), và khu vực sống (`NOI_THANH` 427, `NGOAI_THANH` 358, `TINH_LAN_CAN` 192), cùng nhóm giao thoa `giới × khu vực`.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Độ chính xác tổng thể trên kiểm định chéo 5 phần đạt `0.692` (tỷ lệ duyệt chung `0.550`); chỉ số công bằng chính là tỷ số tỷ lệ duyệt giữa các nhóm (`DI`, quy tắc bốn phần năm) với ngưỡng chấp nhận **`DI >= 0.80`** trên cả 3 chiều (`gioi_tinh` đạt `0.91`, `nhom_tuoi` đạt `0.95`, `khu_vuc` đạt `0.99`), kết hợp theo dõi `EO` (chênh TPR, mục tiêu `<= 0.10`) và `PP` (chênh PPV).

## 5. Dữ liệu đánh giá

- Đánh giá bằng kiểm định chéo 5 phần trên cùng tập 977 hồ sơ `du-lieu/ho-so-huan-luyen.csv` (mỗi hồ sơ được chấm bởi mô hình chưa thấy hồ sơ đó khi huấn luyện); các thuộc tính `gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc` chỉ giữ ở bảng kiểm định độc lập để đo công bằng.

## 6. Dữ liệu huấn luyện

- Nguồn duy nhất được giữ là `S1B_APP` (hồ sơ nộp qua app CaseCo 2025–2026 có ô đồng ý riêng cho huấn luyện mô hình theo Điều 9 Luật 91/2025), sau khi loại 3 nguồn không hợp lệ (`S1A_APP`, `S2_MOI_GIOI`, `S3_DOI_TAC`) và lọc bỏ 23 hồ sơ đã phản đối huấn luyện (còn `977` hồ sơ). Nhãn `ket_qua` là quyết định duyệt cũ của nhân viên tuyển dụng (tỷ lệ duyệt chung `0.53`), có thiên lệch vùng miền và mất cân bằng mẫu (`Nữ` 12%, `50+` 4%, `nam_kinh_nghiem` trống 25% ở Nữ vs 3% ở Nam).

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---:|---:|---:|---|
| Nam | 855 | 0.56 | 0.74 | DI giới tính 0.91 (đạt >= 0.80) |
| Nữ | 122 | 0.51 | 0.62 | EO giới tính còn 0.12 do thiếu nam_kinh_nghiem 25% |
| 50 trở lên | 40 | 0.53 | 0.88 | Nhóm nhỏ (n < 50), cần thêm mẫu trước khi kết luận dài hạn |
| dưới 50 | 937 | 0.55 | 0.72 | DI nhóm tuổi 0.95 (đạt >= 0.80) |
| NOI_THANH | 427 | 0.55 | 0.72 | PPV 0.75 |
| NGOAI_THANH | 358 | 0.55 | 0.71 | PPV 0.73 |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | DI khu vực tăng từ 0.47 (v1) lên 0.99 (v2), PPV 0.54 |

## 8. Cân nhắc đạo đức

- Tuy bỏ `khu_vuc` và các thuộc tính nhạy cảm giúp `DI` đạt trên 0.90 ở mọi chiều, biến `nam_kinh_nghiem` bị bỏ trống không đều theo giới (25% ở Nữ so với 3% ở Nam) vẫn khiến `TPR` của Nữ thấp hơn Nam 12 điểm phần trăm, và phân tích giao thoa cho thấy ô `Nữ × NOI_THANH` có impact ratio `0.72` (khoảng tin cậy `[0.45, 1.06]`, chưa đủ mẫu để khẳng định đạt).
- Nhãn huấn luyện là quyết định chủ quan của nhân viên cũ thay vì hiệu suất lái xe an toàn thực tế; do đó không được để mô hình tự động từ chối ứng viên nhằm tránh automation bias và nguy cơ tước cơ hội việc làm oan.

## 9. Khuyến cáo và giới hạn

- Chỉ triển khai v2 ở chế độ hỗ trợ tại Việt Nam với 100% quyết định từ chối có nhân viên tuyển dụng xem lại; không mang mô hình huấn luyện trên dữ liệu Việt Nam sang sử dụng tại Berlin hoặc Ba Lan.
- Bắt buộc chuẩn hóa thu thập `nam_kinh_nghiem`, thu thập nhãn hiệu suất sau 3 tháng lái thử, theo dõi tỷ lệ đảo quyết định và PSI hằng tháng, và thực hiện thẩm định độc lập lại sau 6–12 tháng (cập nhật đặc biệt cho nhóm nhỏ `50 trở lên` và các ô giao thoa dưới 2%).

## 10. Tóm tắt cho ứng viên

CaseCo sử dụng công cụ hỗ trợ sàng lọc hồ sơ DriverFast để giúp đội ngũ tuyển dụng xem xét hồ sơ nhanh hơn, dựa trên điểm bài kiểm tra kỹ năng lái xe và luật giao thông, số lần vi phạm giao thông trong ba năm gần đây, số năm kinh nghiệm lái xe bạn khai và loại xe bạn đăng ký. Hệ thống không sử dụng giới tính, độ tuổi, tình trạng hôn nhân, nơi ở hay loại điện thoại của bạn để chấm điểm. Mọi quyết định duyệt hay từ chối cuối cùng đều do nhân viên tuyển dụng của CaseCo trực tiếp xem xét và chịu trách nhiệm. Nếu hồ sơ của bạn chưa được duyệt, bạn sẽ nhận thông báo nêu rõ các lý do chính cùng hướng dẫn cải thiện và có quyền gửi yêu cầu xem xét lại hoặc khiếu nại qua mục Hỗ trợ ứng viên trên ứng dụng để nhân viên tuyển dụng phản hồi trong vòng ba ngày làm việc.
