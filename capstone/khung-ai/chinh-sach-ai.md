# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi “…” bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Thiết lập khung quản trị bắt buộc cho toàn bộ vòng đời hệ thống AI tại CaseCo nhằm tuân thủ Luật Trí tuệ nhân tạo 134/2025/QH15, Nghị định 142/2026/NĐ-CP, Quyết định 33/2026/QĐ-TTg, Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và EU AI Act (Quy định (EU) 2024/1689 sửa đổi bởi Digital Omnibus 2026/1744) khi mở rộng sang EU.
- Áp dụng cho mọi hệ thống AI tự xây dựng, mua/tích hợp từ nhà cung cấp bên thứ ba và mọi công cụ AI tạo sinh công cộng mà nhân viên sử dụng trong công việc (bao gồm xử lý và chặn shadow AI).
- Hệ thống AI được hiểu theo định nghĩa của EU AI Act Điều 3 và Luật 134/2025: hệ thống máy móc vận hành với mức độ tự chủ nhất định, suy luận từ dữ liệu đầu vào để tạo ra dự đoán, khuyến nghị, nội dung hoặc quyết định ảnh hưởng môi trường thực hoặc số (không bao gồm quy tắc cứng viết tay).

## 2. Nguyên tắc

- **Công bằng và quyền con người (`QUYEN_CON_NGUOI`):** Tỷ số tỷ lệ duyệt giữa các nhóm được bảo vệ (giới tính, nhóm tuổi, khu vực) phải đạt tối thiểu `0,8` trước mỗi phiên bản; mọi biến đại diện có Cramér's V từ `0,2` trở lên bị loại khỏi đặc trưng đầu vào.
- **Minh bạch và giải thích được (`MINH_BACH`):** `100%` điểm tiếp xúc AI với khách hàng hoặc tài xế (như Chatbot, nội dung quảng cáo AI) phải gắn nhãn rõ ràng; `100%` thông báo từ chối có hỗ trợ AI phải nêu tối thiểu `2` lý do cụ thể và hướng dẫn khiếu nại.
- **An toàn và bền vững (`AN_TOAN`):** Độ giảm hiệu năng (F1-score) khi chạy thực tế không vượt quá `5` điểm phần trăm và chỉ số trôi dạt PSI không vượt quá `0,2`; mọi mô hình cấp 3 phải có kế hoạch giám sát và ngưỡng dừng rõ ràng.
- **Trách nhiệm giải trình và giám sát con người (`TRACH_NHIEM`):** Mọi hệ thống AI đều có đúng một chủ sở hữu là chức danh nghiệp vụ ở Tuyến 1; `100%` khiếu nại về quyết định AI tác động cao phải có người có thẩm quyền xem lại độc lập trong `48 giờ` (hoặc `3 ngày làm việc` với tuyển dụng).
- **Bảo vệ dữ liệu cá nhân:** Chỉ huấn luyện trên dữ liệu có cơ sở pháp lý hợp lệ cho mục đích huấn luyện (Điều 9 Luật 91/2025) và lọc bỏ `100%` hồ sơ đã phản đối trong hạn 15 ngày (Nghị định 356/2025 Điều 5).

## 3. Vai trò

- **Tuyến 1 (Sở hữu và vận hành rủi ro):** Giám đốc nghiệp vụ dùng kết quả là chủ hệ thống (`CHU_HT`, chịu trách nhiệm rủi ro, lập phiếu tiếp nhận, tự đánh giá, DPIA và đánh giá tác động); Nhóm Khoa học dữ liệu thuộc `CTO` xây dựng, huấn luyện và viết tài liệu kỹ thuật.
- **Tuyến 2 (Thách thức, kiểm định và tuân thủ):** Phòng Rủi ro AI (báo cáo `CRO`) soạn chính sách, giữ sổ đăng ký, phân cấp tiếp nhận và duyệt cấp 2; Nhóm Kiểm định mô hình (báo cáo `CRO`, độc lập hoàn toàn với `CTO`) thực hiện kiểm định độc lập (`EV-KD`) và không trực tiếp phê duyệt; Cán bộ bảo vệ dữ liệu cá nhân (`DPO`, báo cáo `GC`) duyệt DPIA và đồng phê duyệt hệ thống có dữ liệu cá nhân; Pháp chế thẩm định nghĩa vụ luật (`EV-PC`).
- **Tuyến 3 (Đảm bảo độc lập):** Kiểm toán nội bộ báo cáo trực tiếp cho Ủy ban Kiểm toán thuộc HĐQT (`UB_KT`), đánh giá độc lập cả Tuyến 1 và Tuyến 2 định kỳ hằng năm.
- **Cơ quan phê duyệt và quản trị:** Ủy ban Quản trị AI (do `CRO` làm Chủ tịch) phê duyệt hệ thống `CAP_3` và có quyền dừng khẩn cấp; Ủy ban Kiểm toán thuộc HĐQT giám sát tối cao.

## 4. Phân cấp rủi ro

- Áp dụng 4 mức nội bộ từ cao xuống thấp theo `du-lieu/quy-tac-phan-cap.md`, gắn chặt với bậc EU AI Act và mức Luật 134/2025:
  - **`CAM` (`R0`):** Thuộc danh mục sử dụng bị cấm; từ chối ngay tại cửa tiếp nhận.
  - **`CAP_3` (Cao):** Khớp ít nhất một trong `R3a` (rủi ro cao theo EU AI Act hoặc Danh mục QĐ 33/2026), `R3b` (ra hoặc hỗ trợ quyết định về việc làm, thu nhập, khóa tài khoản, quyền dùng dịch vụ của cá nhân), hoặc `R3c` (xử lý dữ liệu sinh trắc học).
  - **`CAP_2` (Trung bình):** Không thuộc `CAP_3` và khớp `R2a` (xử lý DLCN), `R2b` (tương tác người dùng/nội dung AI tạo) hoặc `R2c` (dùng mô hình/dịch vụ AI bên thứ ba).
  - **`CAP_1` (Thấp):** `R1` — không khớp bất kỳ quy tắc nào ở trên.

## 5. Phê duyệt và bằng chứng

- **`CAP_3`:** Ủy ban Quản trị AI (`UB_AI`) phê duyệt (thêm `DPO` nếu có DLCN) chỉ sau khi Nhóm Kiểm định mô hình độc lập ký `EV-KD`; bắt buộc đủ 8 bằng chứng nền (`EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC`), cộng thêm `EV-DPIA` (nếu có DLCN) và `EV-NCC` (nếu dùng bên thứ ba).
- **`CAP_2`:** Trưởng phòng Rủi ro AI (`RR_AI`) phê duyệt (thêm `DPO` nếu khớp `R2a`); bắt buộc `EV-HS`, `EV-TDG`, cộng thêm `EV-DPIA` (`R2a`), `EV-MB` (`R2b`) và `EV-NCC` (`R2c`).
- **`CAP_1`:** Chủ hệ thống (`CHU_HT`) tự phê duyệt trên cơ sở `EV-HS` và `EV-TDG`.
- **Tách nhiệm vụ bắt buộc:** Chủ hệ thống tuyệt đối không tự phê duyệt hệ thống `CAP_2` hoặc `CAP_3`; Nhóm Kiểm định (`KD`) chỉ ký báo cáo kiểm định và đề nghị không phát hành, không phê duyệt.

## 6. Sử dụng bị cấm

- **Cấm 1 (Suy luận cảm xúc nơi làm việc):** Không được dùng camera trong xe hoặc bản ghi âm giọng nói tổng đài để suy luận cảm xúc, mức bực bội hay thái độ của tài xế và nhân viên nhằm chấm điểm, điều phối cuốc hay kỷ luật (ngoại lệ duy nhất: phát hiện buồn ngủ vì an toàn đã được Ủy ban duyệt riêng). Kiểm tại phiếu tiếp nhận (`EV-HS`), báo cáo kiểm định (`EV-KD`) và kiểm toán nhật ký hằng quý.
- **Cấm 2 (Thuộc tính nhạy cảm và biến thay thế):** Không được dùng dân tộc, tôn giáo, quốc tịch, giới tính, tuổi hay biến thay thế cho chúng (như họ tên đệm, quê quán, loại điện thoại) làm đặc trưng đầu vào trong DriverFast, SafeScore hay bất kỳ mô hình nào ra quyết định về tuyển dụng, thưởng hoặc khóa tài khoản tài xế. Kiểm qua datasheet (`EV-DS`), báo cáo kiểm định (`EV-KD`) và kiểm định công bằng (`EV-CB`).
- **Cấm 3 (Quyết định tự động cắt sinh kế không có con người xem lại):** Không được dùng điểm của mô hình phát hiện gian lận, SafeScore hay DriverFast để tự động khóa tài khoản tài xế, giữ tiền cuốc quá 24 giờ hoặc tự động từ chối hồ sơ ứng viên mà không có nhân sự có thẩm quyền xem xét lại. Kiểm qua thiết kế giám sát con người (`EV-CN`) và nhật ký khiếu nại hằng tháng.
- **Cấm 4 (Chấm điểm ngoài nền tảng và thu thập sinh trắc không chọn lọc):** Không được chấm điểm cá nhân từ mạng xã hội/danh bạ ngoài CaseCo (CM3) hay thu thập ảnh khuôn mặt không chọn lọc từ internet/camera để tạo cơ sở dữ liệu nhận dạng (CM4). Kiểm qua `EV-HS` và `EV-DPIA`.
- **Cấm 5 (Thao túng gây hại an toàn):** Không được dùng thuật toán cá nhân hóa thưởng hoặc gợi ý kích thích tài xế nhận cuốc vượt quá giới hạn giờ lái an toàn luật định (CM5). Kiểm qua `EV-AIIA` và kiểm định độc lập `EV-KD`.

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới, thay đổi phiên bản trọng yếu hoặc thay đổi mục đích sử dụng của hệ thống cũ đều phải nộp phiếu tiếp nhận (`EV-HS`) trước khi xây dựng, mua sắm hoặc triển khai lên production; mọi đề xuất bị cấm cũng được ghi nhận để ngăn tái đề xuất.
- **Phòng Rủi ro AI** giữ và duy trì Sổ đăng ký AI (`capstone/khung-ai/so-dang-ky-ai.csv`) với các trường bắt buộc: mã, tên, mục đích, chủ sở hữu nghiệp vụ, bậc EU, mức VN, cấp nội bộ, quy tắc, người phê duyệt, trạng thái, ngày kiểm định gần nhất và hạn thẩm định lại.
- Đối chiếu Sổ đăng ký với nhật ký triển khai production hằng quý để chặn hệ thống chạy ngoài sổ, lệch phiên bản hoặc đổi mục đích chưa thẩm định lại.

## 8. Giám sát, thẩm định lại, ngoại lệ

- **Nhịp thẩm định lại bắt buộc:** Tối đa `12 tháng` đối với hệ thống `CAP_3`, `24 tháng` đối với `CAP_2`, và khi đổi mục đích đối với `CAP_1`; mọi thay đổi phạm vi thị trường (như mở sang EU) hoặc thay đổi cơ chế quyết định tự động đều kích hoạt thẩm định lại ngay lập tức.
- **Giám sát và thẩm quyền chấp nhận rủi ro:** Chủ hệ thống báo cáo chỉ số hiệu năng, trôi dạt và khiếu nại theo kế hoạch `EV-GS`; chỉ **Ủy ban Quản trị AI** mới có quyền chấp nhận rủi ro mức CAO hoặc cấp ngoại lệ tạm thời có thời hạn (tối đa 90 ngày, ghi rõ biên bản và kế hoạch khắc phục); chủ hệ thống tuyệt đối không tự chấp nhận rủi ro mức CAO hay trung bình trên hệ thống của mình.
- **Quyền dừng khẩn cấp:** Chủ tịch Ủy ban Quản trị AI (`CRO`) và Chủ hệ thống có quyền dừng ngay hệ thống đang chạy khi chỉ số vượt ngưỡng dừng hoặc xảy ra sự cố nghiêm trọng.

## 9. Chủ sở hữu chính sách

- **Chủ sở hữu chính sách:** Giám đốc Rủi ro (`CRO`, Chủ tịch Ủy ban Quản trị AI); Phòng Rủi ro AI là đơn vị soạn thảo và theo dõi thi hành.
- **Cơ quan phê duyệt:** Hội đồng quản trị (thông qua tham mưu của Ủy ban Quản trị AI và Ủy ban Kiểm toán thuộc HĐQT).
- **Hiệu lực và rà soát:** Chính sách được rà soát định kỳ **mỗi năm một lần** (kỳ rà soát tiếp theo: `2027-12`) hoặc sớm hơn khi có cập nhật Danh mục QĐ 33/2026/QĐ-TTg hay hướng dẫn mới của EU AI Act.
