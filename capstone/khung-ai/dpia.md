# DPIA · FaceCheck và SafeScore · Nhóm Leveling

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: Hai tính năng trên ứng dụng tài xế CaseCo (dự kiến triển khai từ Quý 4/2026) gồm FaceCheck (chụp và đối chiếu khuôn mặt để ngăn tình trạng cho mượn tài khoản tài xế) và SafeScore (thu thập GPS, tốc độ, gia tốc để chấm điểm lái xe an toàn, xếp mức ưu tiên nhận chuyến và xét thưởng, kỷ luật tài xế).
- Bên kiểm soát dữ liệu: Công ty CaseCo (Việt Nam) · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore), nhà cung cấp dịch vụ sao lưu đám mây (vùng Singapore) và nhà cung cấp SDK phân tích bên thứ ba (cần tắt/ngừng trước khi triển khai).
- Số tài xế bị ảnh hưởng (ước lượng): Toàn bộ đội ngũ tài xế đang hoạt động trên nền tảng CaseCo (ước tính khoảng 1.500 đến 3.000 tài xế tại TP.HCM).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat`. Cụ thể theo Nghị định 356/2025/NĐ-CP và Luật 91/2025/QH15: `anh_khuon_mat` và `vector_khuon_mat` là dữ liệu sinh trắc học nhận diện cá nhân không thể thay đổi khi bị lộ; `anh_cccd` là ảnh giấy tờ tùy thân chứa thông tin định danh gốc; `toa_do_gps` là dữ liệu vị trí cá nhân xác định qua dịch vụ định vị cho thấy lịch trình di chuyển chi tiết; `danh_sach_ung_dung` phản ánh hành vi và thói quen sử dụng trên không gian mạng.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần quét mặt đầu mỗi ca. Quý 3/2026 chỉ phát hiện 41 vụ cho mượn tài khoản trên hàng nghìn tài xế, nên quét sinh trắc học hằng ngày với mọi tài xế là không cân xứng. Giải pháp phù hợp là chỉ yêu cầu xác thực theo rủi ro (khi đổi thiết bị, đăng nhập bất thường, có khiếu nại hành khách) hoặc kiểm tra ngẫu nhiên theo tuần.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Không cần gửi `anh_cccd` lặp lại mỗi ca. Chỉ cần tạo mẫu vector chuẩn một lần duy nhất khi tài xế gia nhập (hoặc xác thực tại hạ tầng trong nước), không truyền ảnh căn cước liên tục sang máy chủ nước ngoài.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần và xâm phạm đời tư tài xế ngoài giờ làm việc. Chỉ được thu thập GPS, tốc độ khi tài xế đang ở trạng thái nhận chuyến và chở khách; tắt hoàn toàn việc ghi nhận khi tài xế nghỉ hoặc chưa nhận cuốc, đồng thời giảm tần suất cảm biến gia tốc xuống mức đủ phát hiện phanh gấp.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Hai trường `danh_ba_dien_thoai` và `danh_sach_ung_dung` do SDK phân tích bên thứ ba thu thập mặc định không phục vụ bất kỳ mục đích hợp pháp nào của FaceCheck hay SafeScore. Bắt buộc tắt cấu hình thu thập hai trường này (hoặc gỡ bỏ SDK) và xóa dữ liệu đã thu trước khi phát hành tính năng.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: Từ chối dứt khoát và đàm phán loại bỏ khỏi hợp đồng xử lý dữ liệu. Dùng ảnh tài xế cho mục đích huấn luyện riêng của nhà cung cấp là xử lý sai mục đích ban đầu (Luật 91/2025 Điều 3) và không có cơ sở pháp lý; nếu FaceCheck không đồng ý xóa điều khoản và không cam kết xóa ảnh gốc trong 24 giờ, CaseCo phải đổi nhà cung cấp.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `kho_tai_xe` sang `facecheck_api_sg` (Singapore) mang `tai_xe_id`, `anh_khuon_mat`, `anh_cccd`; (2) `kho_tai_xe` sang `sao_luu_dam_may_sg` (Singapore) mang toàn bộ bản sao lưu kho tài xế gồm cả ảnh mặt, vector, CCCD và GPS; (3) `app_tai_xe` sang `sdk_phan_tich_ngoai` (chưa xác định vị trí máy chủ, tạm xếp chuyển ra nước ngoài) mang `danh_ba_dien_thoai` và `danh_sach_ung_dung`.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Với mọi chặng chuyển ra nước ngoài còn giữ lại (như FaceCheck API nếu tiếp tục dùng), CaseCo phải lập Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo theo Mẫu số 09, kèm Mẫu 01a/01b theo Nghị định 356/2025 Điều 18) và gửi về Cục An ninh mạng và phòng, chống tội phạm sử dụng công nghệ cao (A05, Bộ Công an) trong thời hạn 60 ngày kể từ ngày đầu tiên thực hiện chuyển dữ liệu (Luật 91/2025 Điều 20). Đồng thời chuyển kho sao lưu về vùng Việt Nam và cắt chặng SDK để giảm thiểu phạm vi chuyển ra nước ngoài.

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Thông báo rõ bằng tiếng Việt dễ hiểu ngay trên ứng dụng trước khi áp dụng: loại dữ liệu thu thập (sinh trắc học, GPS khi chở khách), mục đích cụ thể, cơ sở pháp lý theo hợp đồng hợp tác, bên xử lý (FaceCheck tại Singapore), thời hạn lưu giữ, tác động của điểm SafeScore tới xếp chuyến và thưởng kỷ luật, cùng kênh thực hiện quyền khiếu nại và phản đối.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Tài xế gửi khiếu nại trực tiếp trên mục Hỗ trợ của ứng dụng tài xế hoặc tổng đài tài xế 24/7. Với cảnh báo không khớp khuôn mặt, bộ phận Vận hành tài xế xác minh thủ công trong vòng 2 giờ (không khóa cứng tự động ngay lập tức); với điểm SafeScore, Trưởng nhóm Quản lý tài xế chịu trách nhiệm tổ chức rà soát dữ liệu chuyến và phản hồi trong 48 giờ.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Ảnh khuôn mặt đầu ca xóa tự động trong vòng 24 giờ sau khi đối chiếu (kể cả phía FaceCheck); vector khuôn mặt lưu trong thời gian tài xế hoạt động và xóa trong 30 ngày sau khi chấm dứt hợp tác; tọa độ GPS chi tiết lưu tối đa 90 ngày rồi tổng hợp ẩn danh hoặc xóa vĩnh viễn.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Tài xế gửi yêu cầu phản đối, hạn chế xử lý hoặc rút đồng ý (với các phần dựa trên đồng ý) ngay trong Cài đặt quyền riêng tư của app hoặc qua email `dpo@caseco.vn`. Theo Nghị định 356/2025 Điều 5, CaseCo phải phản hồi xác nhận trong 2 ngày làm việc và hoàn tất thực hiện trong 15 ngày (tối đa 20 ngày khi cần phối hợp bên xử lý như FaceCheck); CaseCo có nghĩa vụ thông báo ngay cho FaceCheck thực hiện đồng bộ và lưu bằng chứng xác nhận xóa/ngừng xử lý từ FaceCheck.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): Do đây là dữ liệu sinh trắc học và vị trí (dữ liệu nhạy cảm), khi xảy ra vi phạm gây ảnh hưởng, CaseCo phải thông báo cho tài xế bị ảnh hưởng và gửi thông báo cho cơ quan chuyên trách bảo vệ dữ liệu cá nhân (Cục A05, Bộ Công an) theo Mẫu số 08 chậm nhất trong 72 giờ kể từ khi phát hiện vi phạm (Nghị định 356/2025 Điều 28 và Điều 29 khoản 1 điểm a). CaseCo lưu trữ toàn bộ hồ sơ, nhật ký xử lý vi phạm tối thiểu 5 năm (Điều 29 khoản 1 điểm c). Hợp đồng xử lý dữ liệu bắt buộc FaceCheck phải thông báo ngay lập tức (chậm nhất trong 24 giờ kể từ khi phát hiện) cho CaseCo để CaseCo kịp tuân thủ mốc 72 giờ theo luật định.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): Chỉ được phát hành FaceCheck và SafeScore sau khi hoàn tất 6 điều kiện bắt buộc: (1) Tắt hoàn toàn SDK thu `danh_ba_dien_thoai` và `danh_sach_ung_dung`; (2) Giới hạn thu GPS, tốc độ chỉ khi tài xế đang trong chuyến; (3) Sửa hợp đồng với FaceCheck để bỏ điều khoản dùng ảnh cải thiện mô hình, giới hạn lưu ảnh tối đa 24 giờ và không gửi lặp `anh_cccd`; (4) Chuyển sao lưu `kho_tai_xe` về hạ tầng tại Việt Nam và chuẩn bị hồ sơ Mẫu 09 gửi A05 trong 60 ngày cho luồng chuyển sang FaceCheck Singapore; (5) Thiết lập lịch xóa tự động cho ảnh, vector và GPS; (6) Bỏ khóa cứng tự động ngay lập tức, công bố minh bạch tiêu chí SafeScore và thiết lập kênh khiếu nại có con người xem lại trong 48 giờ.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Rủi ro R1 (lộ dữ liệu sinh trắc học tại nhà cung cấp hoặc kho tài xế) có điểm còn lại cao nhất là 3 (khả năng 1 x mức hại 3). Mức rủi ro này chấp nhận được với điều kiện kiểm soát chặt (mã hóa, xóa ảnh sau 24 giờ, quy trình ứng phó sự cố 72 giờ) vì khả năng xảy ra đã được hạ xuống thấp nhất có thể, đồng thời giải quyết nhu cầu an toàn hành khách thực tế (41 vụ mượn tài khoản).
- Người ký (owner nghiệp vụ): Trưởng nhóm Quản lý tài xế · Nhân sự bảo vệ dữ liệu: Chuyên viên Bảo vệ dữ liệu · Ngày: 2026-12-08
