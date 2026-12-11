# Đánh giá tác động · A10 DriverFast (Duyệt nhanh hồ sơ tài xế) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: DriverFast (`A10`, `CAP_3` theo `R3a;R3b;R2a`) là mô hình học máy chấm điểm và đề xuất `DUYET` hoặc `TU_CHOI` hồ sơ ứng tuyển tài xế (dự kiến đề xuất v2 tự động từ chối 18% hồ sơ điểm dưới 0,2 và mở rộng bán dạng thuê bao cho hãng taxi tại Berlin/Ba Lan từ 2027).
- Ai dùng kết quả, có người duyệt trước không: Phòng Tuyển dụng tài xế CaseCo và đội ngũ tuyển dụng của hãng taxi đối tác tại EU; ở phiên bản v1 nhân viên tuyển dụng duyệt cuối mọi hồ sơ (tỷ lệ đảo đề xuất 2%), nhưng đề xuất v2 dự định bỏ bước con người cho nhóm điểm thấp (bị Ủy ban Quản trị AI `TRA_LAI` ở Chu trình 3).
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Hàng nghìn ứng viên tài xế mới nộp hồ sơ hằng năm tại Việt Nam và ứng viên tại thị trường EU (Berlin/Ba Lan); tập huấn luyện hợp lệ hiện có 977 hồ sơ (`S1B_APP` sau khi lọc bỏ 23 hồ sơ đã phản đối).

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Dùng lại đầy đủ kết quả Ngày 6 và Datasheet Ngày 7 gồm: loại bỏ 3 nguồn dữ liệu không có cơ sở pháp lý (`S1A_APP`, `S2_MOI_GIOI` mua bán trái Luật 91 Điều 7.6, `S3_DOI_TAC`), chỉ dùng nguồn `S1B_APP` có ô đồng ý riêng theo Điều 9 Luật 91/2025 và lọc bỏ 23 hồ sơ đã phản đối theo Nghị định 356/2025 Điều 5; xóa `ho_ten` định danh trực tiếp khỏi tập huấn luyện, kiểm soát truy cập RBAC/ABAC nội bộ, không chia sẻ dữ liệu thô ra ngoài và quy trình báo vi phạm 72 giờ.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 tập trung vào bảo vệ dữ liệu cá nhân nhưng chưa đánh giá được tác hại phân biệt đối xử gián tiếp trong tuyển dụng (thiên lệch nhãn lịch sử làm tỷ số duyệt `TINH_LAN_CAN` chỉ đạt 0,66 và nhóm tuổi `50+` đạt 0,77 dù điểm test tương đương), hiện tượng automation bias (nhân viên v1 chỉ đảo đề xuất 2%), tác hại tước cơ hội việc làm khi tự động từ chối 18% hồ sơ mà không có kênh khiếu nại, và lệch phân phối nghiêm trọng khi dùng 977 hồ sơ Việt Nam cho ứng viên tại EU.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Phân biệt đối xử có hệ thống đối với ứng viên ngoại tỉnh, người từ 50 tuổi trở lên và nữ giới do học lặp lại thiên lệch nhãn lịch sử và biến đại diện (`ten_dem` V=1.00, `thiet_bi` V=0.33, `nam_kinh_nghiem` trống V=0.30) | Ứng viên tài xế thuộc nhóm Nữ (12% mẫu), nhóm 50+ (4% mẫu, tỷ số duyệt 0,77) và tỉnh lân cận (tỷ số duyệt 0,66) | 3 | 3 | MOT_PHAN |
| Tự động từ chối oan ứng viên đủ năng lực (18% nhóm điểm dưới 0,2 ở v2) mà không có lý do minh bạch và không có kênh khiếu nại, làm mất cơ hội sinh kế | Ứng viên tài xế mới tại Việt Nam và EU | 3 | 3 | MOT_PHAN |
| Mô hình huấn luyện trên 977 hồ sơ Việt Nam hoạt động sai lệch nghiêm trọng khi áp cho thị trường Đức/Ba Lan (khác luật giao thông, loại xe, phân bố dân số) và vi phạm EU AI Act Phụ lục III điểm 4(a) | Ứng viên tại Berlin/Ba Lan và hãng taxi đối tác; CaseCo chịu phạt tới 15 triệu EUR hoặc 3% doanh thu | 3 | 3 | KHONG |
| Nhân viên tuyển dụng phụ thuộc mù quáng vào điểm mô hình (automation bias — chỉ đảo 2% hồ sơ ở v1) khiến bước giám sát con người trở thành hình thức | Ứng viên bị xếp điểm thấp và uy tín tuân thủ của CaseCo | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền bình đẳng về cơ hội việc làm và không bị phân biệt đối xử theo giới tính, tuổi tác, tình trạng hôn nhân và xuất thân (Bộ luật Lao động 2019 khoản 8 Điều 3; Hiến chương Quyền cơ bản EU).
- Quyền được giải thích lý do từ chối, được con người có thẩm quyền xem xét lại và quyền khiếu nại đối với quyết định tuyển dụng có AI hỗ trợ (EU AI Act Điều 14, Điều 26(11), Phụ lục III điểm 4(a)).
- Quyền phản đối việc sử dụng dữ liệu cá nhân để huấn luyện mô hình và quyền được bảo vệ dữ liệu cá nhân (Luật 91/2025/QH15 Điều 9, Điều 30; Nghị định 356/2025 Điều 5).

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Phân biệt đối xử theo vùng, tuổi, giới tính từ nhãn lịch sử và biến đại diện | Loại bỏ `ho_ten`, `thiet_bi`, `nam_kinh_nghiem` khỏi đặc trưng; giữ `gioi_tinh`, `tuoi`, `khu_vuc`, `hon_nhan` ở bảng `KIEM_DINH`; hiệu chỉnh nhãn/mẫu và buộc đạt tỷ số duyệt `>= 0,8` trên mọi nhóm trong báo cáo kiểm định độc lập (`EV-KD`, `EV-CB`) trước khi phát hành | Trưởng phòng Tuyển dụng tài xế |
| Tự động từ chối oan ứng viên không có lý do và kênh khiếu nại | Giữ cơ chế `HO_TRO` (tuyệt đối không tự động từ chối 18% hồ sơ điểm thấp); 100% thông báo từ chối phải nêu tối thiểu 2 lý do năng lực cụ thể và mở kênh khiếu nại có người xem lại độc lập trong 3 ngày làm việc (`EV-CN`) | Trưởng phòng Tuyển dụng tài xế |
| Lệch phân phối thị trường EU và vi phạm EU AI Act Phụ lục III 4(a) | Không triển khai bản huấn luyện bằng dữ liệu Việt Nam tại Berlin/Ba Lan; chỉ mở rộng EU sau khi thu thập/kiểm thử dữ liệu EU hợp pháp (`EV-DS`), có ý kiến Pháp chế (`EV-PC`), chỉ định đại diện EU (`EU-AR`), hoàn tất đánh giá sự phù hợp (`EU-CA`) và đăng ký EU (`EU-REG`) trước 2/12/2027 | Giám đốc Pháp chế |
| Nhân viên tuyển dụng phụ thuộc mù quáng vào điểm AI (automation bias) | Ẩn điểm tổng hợp trên 20% mẫu kiểm tra mù hằng tháng, đào tạo nhân viên tuyển dụng cách đọc giới hạn mô hình trong `EV-MC`, và giám sát tỷ lệ đảo quyết định theo kế hoạch `EV-GS` (báo động nếu tỷ lệ đảo dưới 5% liên tiếp 2 tháng) | Trưởng phòng Tuyển dụng tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Sau khi giữ nguyên cơ chế `HO_TRO` có nhân viên duyệt 100% trường hợp từ chối, loại biến đại diện và tách riêng lộ trình dữ liệu cho EU, rủi ro còn lại ở mức trung bình (nguy cơ thiên lệch tiềm ẩn khi phân phối ứng viên thay đổi theo mùa, được kiểm soát qua giám sát hằng tháng `PSI <= 0,2` và thẩm định lại sau 12 tháng).
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Đề nghị Ủy ban Quản trị AI **không duyệt DriverFast v2 ở trạng thái hiện tại** (giữ quyết định `TRA_LAI` ở Chu trình 3) và chỉ chấp nhận có điều kiện cho triển khai hạn chế tại Việt Nam sau khi hoàn tất: (1) hủy đề xuất tự động từ chối 18% hồ sơ, giữ 100% người duyệt cuối (`EV-CN`); (2) Nhóm Kiểm định mô hình độc lập ký `EV-KD` và `EV-CB` đạt tỷ số duyệt `>= 0,8` theo giới tính, nhóm tuổi và khu vực; (3) hoàn thiện `EV-MC`, `EV-GS` và cập nhật `EV-DPIA` được DPO duyệt; và (4) tách riêng đợt phê duyệt thị trường EU cho tới khi có dữ liệu EU và `EV-PC` đầy đủ trước 2/12/2027.
