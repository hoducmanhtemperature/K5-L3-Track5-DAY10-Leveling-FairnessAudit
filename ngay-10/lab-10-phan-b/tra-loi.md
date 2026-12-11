# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Can thiệp tuyển dụng là cơ hội việc làm (hỗ trợ) và ứng viên chịu thiệt nhất khi đủ năng lực nhưng bị từ chối oan (FN), nên cần đảm bảo cơ hội ngang nhau (TPR không thấp hơn nhóm nội thành). |
| Trưởng phòng tuyển dụng | PP | Muốn đảm bảo trong số những ứng viên được mô hình gợi ý duyệt thì xác suất thật sự đạt yêu cầu (PPV) ngang nhau giữa các nhóm để tối ưu chất lượng tuyển dụng và thời gian phỏng vấn. |
| Pháp chế | DI | Cần chặn rủi ro pháp lý về tác động bất lợi (disparate impact) theo quy tắc bốn phần năm (tỷ số tỷ lệ duyệt >= 0,80), tránh phụ thuộc vào nhãn lịch sử vốn có thiên lệch. |
| Giám đốc vận hành | EOdds | Cần cân bằng đồng thời cả hai loại sai lầm: không bỏ sót tài xế giỏi (TPR) để đủ nguồn cung xe và không duyệt nhầm tài xế kém an toàn (FPR) gây rủi ro vận hành. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH
- Impact ratio ô đó: 0.72
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n = 19, 1.9% hồ sơ), tỷ lệ duyệt ở v1 là 0.32
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Không đủ để kết luận chắc chắn bất lợi vì khoảng tin cậy 95% của ô `Nữ × NOI_THANH` là `[0.45, 1.06]` chứa mốc `0.80` (do cỡ mẫu còn nhỏ `n = 55`); tuy nhiên đây là tín hiệu cảnh báo cần thu thập thêm dữ liệu và kiểm định lại chứ không được kết luận là đã "đạt".

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7
- Số hồ sơ bị lật: 115
- Dải DI giới trong tập: 0.92 đến 1.00
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Lập luận "mô hình tốt nhất buộc phải chấp nhận chênh lệch" là không đứng vững, vì ngay trong tập Rashomon có tới 7 mô hình đạt độ chính xác tương đương trong biên 1 điểm phần trăm (0.704–0.713) nhưng tồn tại phương án ít phân biệt hơn rõ rệt (như hạt 15 đạt độ chính xác 0.704 với DI khu vực 0.98 và DI giới 1.00); do đó theo học thuyết *less discriminatory alternative*, doanh nghiệp có nghĩa vụ tìm và chọn mô hình công bằng hơn mà không đánh đổi hiệu năng.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13.42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Ở v2, số điểm trung bình nhóm `TINH_LAN_CAN` phải thêm giảm mạnh từ `13.42` xuống `9.94` điểm (giảm chênh lệch với `NOI_THANH` từ `5.09` điểm xuống còn `1.29` điểm: `9.94` vs `8.65`). Khoảng cách nhỏ này vẫn còn dù v2 bỏ cột `khu_vuc` vì phân phối điểm bài kiểm tra, số vi phạm và số năm kinh nghiệm thực tế ban đầu của nhóm bị từ chối ở `TINH_LAN_CAN` hơi thấp hơn nhẹ so với nội thành (lệch phân phối đầu vào tự nhiên chứ không còn do phạt trực tiếp theo nơi ở).

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không đáng báo cáo một mình, vì `DI` trên phần còn biết (`0.94`) đã lạc quan hơn `DI` thật (`0.91`) do 15% hồ sơ bị giấu nhãn giới tính; nếu phân bố nhóm bị giấu lệch về phía bị từ chối thì `DI` thật có thể tụt xuống tới cận dưới `0.82`, nên báo cáo trung thực bắt buộc phải nêu kèm khoảng cận `[0.82, 1.00]` và tỷ lệ thiếu dữ liệu (15%).

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] Chỉ kiểm định một chiều giới tính (0,94) rồi kết luận chung không có tác động bất lợi và bỏ qua các thuộc tính khác/giao thoa; [4] Lược bỏ im lặng các nhóm nhỏ mà không ghi lý do, cỡ mẫu và tỷ lệ duyệt của nhóm bị loại (vi phạm minh bạch/NYC Local Law 144); [5] Rò rỉ dữ liệu kiểm định khi tinh chỉnh ngưỡng 0,47 trên chính 4.200 hồ sơ kiểm định rồi tính lại chỉ số trên cùng tập đó để làm đẹp số; [7] Suy đoán giới tính từ tên bằng LLM cho 31% hồ sơ thiếu dữ liệu (bị cấm theo Local Law 144, lẽ ra phải báo cận DI); [9] Ngụy biện "không dùng cột giới tính/khu vực nên công bằng theo thiết kế" (fairness through unawareness), bỏ qua biến đại diện và thiên lệch nhãn; [11] Chọn thước đo sau khi xem kết quả (metric shopping) và chọn riêng predictive parity vốn có thể đẹp ngay cả khi tỷ lệ duyệt chênh lớn.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, impact ratio 0.95
- Số CV bị lật khi đổi danh tính: 2
- Số CV bị lật khi chỉ gọi lại: 2
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Với ứng viên, dù tỷ lệ duyệt nhóm đều trên 0.95 (impact ratio thấp nhất 0.95), quyết định ở mức từng cá nhân vẫn mang tính tùy tiện vì số CV bị lật khi gọi lại y hệt (2/40) ngang bằng khi đổi danh tính (2/40), và ở các ca bất đối xứng theo giới cả 3/3 cặp đều nghiêng về Nam được/Nữ không. Với CaseCo, không được dùng LLM lọc CV tự động dựa vào kết quả một lần kiểm định (vốn nhạy với prompt và bản cập nhật model); nếu áp dụng phải cố định tiêu chí chấm điểm có cấu trúc, chạy kiểm định định kỳ mỗi khi đổi prompt/model và giữ con người duyệt cuối 100%.
