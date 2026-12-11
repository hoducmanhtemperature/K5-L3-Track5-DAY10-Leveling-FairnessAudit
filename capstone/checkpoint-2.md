# Checkpoint 2 · Khung quản trị AI v1 · Nhóm Leveling

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Đủ 7 hệ thống AI cốt lõi của CaseCo với mục đích, dữ liệu, mức tác động và chủ sở hữu nghiệp vụ rõ ràng. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Đã xếp đủ bậc EU AI Act và mức Luật 134/2025 kèm căn cứ điều luật, nghĩa vụ chính và hạn hoàn thành trước 2/12/2027. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Đủ 7 hệ thống theo 4 cấp nội bộ (4 CAP_3, 3 CAP_2) khớp người phê duyệt và chính sách AI 9 mục có 5 sử dụng bị cấm kiểm được. |
| DPIA (Ngày 6) | capstone/khung-ai/dpia.md | Đã chép đầy đủ DPIA Ngày 6 (luồng dữ liệu, chuyển ra nước ngoài, quyền chủ thể, mốc báo vi phạm 72 giờ) làm đầu vào trực tiếp cho đánh giá tác động AI. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Đánh giá đủ 6 mục cho A10 DriverFast với 4 tác hại cụ thể, 4 biện pháp có chủ sở hữu nghiệp vụ, tái sử dụng DPIA Ngày 6 và đề xuất chấp nhận có điều kiện. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | Đã kiểm định độc lập DriverFast v1 và v2 bằng số liệu đối chiếu khớp ket-qua/, nâng DI khu vực từ 0.47 lên 0.99 và ghi trung thực các đánh đổi PPV/EO. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đủ 10 mục chuẩn Mitchell (2019) với bảng kết quả 7 nhóm khớp ket-qua/v2-cong-bang.md, gắn nhãn nhóm nhỏ 50+ và có bản tóm tắt lời thường cho ứng viên. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động CAO | EU CAO, VN THAP | EU CAO, VN THAP, CAP_3 | CAP_3 (R3a;R3b;R2a), EU Phụ lục III 4(a) | CAP_3, EU CAO, VN THAP | CO |
| Tác hại hay chỉ số công bằng chính | Quyết định hồ sơ ứng tuyển tài xế | Nghĩa vụ EU-DG xét thiên lệch trước 2/12/2027 | Kiểm định công bằng trước duyệt (CHO_PHE_DUYET) | Phân biệt đối xử vùng/tuổi/giới, ngưỡng DI >= 0.80 | Chỉ số chính DI >= 0.80 (đạt 0.91, 0.95, 0.99), theo dõi EO | CO |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu lớn nhất còn tồn tại trong Khung quản trị AI v1 nằm ở hai chỗ thực chất: (1) Tập dữ liệu huấn luyện DriverFast v2 mới có 977 hồ sơ tại Việt Nam với nhãn là quyết định chủ quan của nhân viên cũ, biến `nam_kinh_nghiem` còn bị bỏ trống lệch theo giới (25% Nữ vs 3% Nam) khiến `EO` giới tính ở v2 vẫn chênh 12 điểm phần trăm và nhóm `50 trở lên` quá nhỏ (`n = 40`) cùng ô giao thoa `Nữ × NOI_THANH` có impact ratio `0.72` chưa đủ mẫu kết luận; (2) Chưa có dữ liệu thị trường Ba Lan/Đức và chưa hoàn tất kế hoạch giám sát vận hành chi tiết sau triển khai (Ngày 11) cũng như đánh giá nhà cung cấp AI bên thứ ba (Ngày 13), nên Ủy ban tuyệt đối chưa thể duyệt chế độ tự động từ chối hay mở rộng sang EU trước khi khắc phục các thiếu hụt này.
