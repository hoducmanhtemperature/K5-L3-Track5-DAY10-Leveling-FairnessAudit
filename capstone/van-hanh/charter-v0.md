# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Leveling

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–9 từ fork Ngày 9. Ngày 10 điền mục "Công bằng và minh bạch của mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Bảng RACI trích từ Ngày 2 (`ngay-02/lab-hoi-dong.md` và `capstone/van-hanh/raci.md` của fork Ngày 2). Mỗi dòng có đúng một chức danh nghiệp vụ ký (`A`), Data Engineering là custodian (không bao giờ là `A`).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | I | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | R | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |
| Tắt hệ thống giám sát truy cập trong 6 tháng để giảm chi phí | I | A | C | C | | I | C | R |
| Xóa log ứng dụng quá 24 tháng theo lịch lưu trữ đã duyệt | | I | A | | | C | C | R |

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (Trưởng văn phòng governance điều phối, các trưởng khối là owner của từng bộ dữ liệu trong mảng mình).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%) đo ngày 2026-12-02 trong repo Ngày 3 (`capstone/catalog/README.md`, `capstone/thuat-ngu.md`).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Duy trì độ phủ catalog 100% trước 2027-03-02, kèm 0% bộ dữ liệu xuất hiện trong lineage tự động mà thiếu dòng trong catalog và 100% thuật ngữ dùng chung đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn).
- Quy tắc mô tả do AI viết: Mọi mô tả do AI soạn phải mở đầu bằng `[AI, chưa duyệt]`; dòng còn thẻ này chưa tính là đã có mô tả cho đến khi steward kiểm tra và gỡ thẻ.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward đề xuất (`Nháp`) kèm sự kiện, khoảng thời gian, nguồn và phần không tính; thuật ngữ 1 khối do trưởng khối duyệt, thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký duyệt (`Đã duyệt`) kèm phiên bản và ngày hiệu lực.
- Nhịp rà lại catalog và glossary: Hằng tháng cho bảng mới và cột CDE, hằng quý toàn diện trước kỳ họp Ban chỉ đạo.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Tránh gán đại IT làm owner, bỏ bảng khỏi catalog hoặc xóa thẻ AI mà không duyệt bằng cách chạy kiểm tra tự động `labkit`, ghi tên steward duyệt và kiểm mẫu ngẫu nhiên 20% mỗi quý.

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Chủ tịch hội đồng dữ liệu
- CDE trọng yếu và số quy tắc của mỗi CDE: 13 quy tắc trong `capstone/chat-luong/quy-tac-cde.md` (fork Ngày 4), phủ đủ 6 chiều cho `chuyen_di` và `thanh_toan`.
- Mức sự cố 1/2/3 và SLA khoanh vùng: Mức 1 SLA **4 giờ**; Mức 2 SLA **24 giờ**; Mức 3 SLA **72 giờ**.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline (`chan`) ở 4 quy tắc mức 1 (`DQ-R02`, `DQ-R08`, `DQ-R09`, `DQ-R11`), cách ly từng dòng ở 6 quy tắc mức 2, cảnh báo ở 3 quy tắc mức 3.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: 19 cạnh cột trong `capstone/chat-luong/lineage-cot.md` (fork Ngày 4); thay đổi nguy hiểm nhất là `thanh_toan.so_tien` đổi đơn vị sang `nghin_VND` hoặc `chuyen_di.trang_thai` thêm giá trị mới.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: **14 ngày** cho 6 cột trọng yếu của `chuyen_di` và `thanh_toan`.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Lỗi `thanh_toan.don_vi = 'nghin_VND'` — phòng ngừa tốn ~1 triệu đồng, sửa tốn ~10 triệu đồng, để lọt lên dashboard làm cắt nhầm ngân sách Marketing tốn ~100 (hàng trăm triệu đồng).
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill `caseco-dq-rule`, `caseco-dq-incident`): Mọi quy tắc, ngưỡng và kết luận sự cố AI nháp bắt buộc được owner nghiệp vụ duyệt.
- Nhịp rà quy tắc và ngưỡng: Rà soát hằng tuần cùng Steward và rà soát toàn diện hằng quý tại Hội đồng dữ liệu.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): `CONG_KHAI`, `NOI_BO`, `MAT` (mã hóa lưu/truyền, `TOKEN`/`CHE` khi phân tích, cấm dán AI công cộng), `HAN_CHE` (mã hóa mạnh, ABAC + duyệt owner, cấm xuất ngoài và cấm dán AI công cộng).
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): Không phải DLCN xếp `CONG_KHAI`/`NOI_BO`; DLCN cơ bản (Điều 3 NĐ 356/2025) xếp `MAT`; DLCN nhạy cảm (khoản 1 Điều 4 NĐ 356/2025) bắt buộc xếp `HAN_CHE`.
- Ai duyệt phân loại một trường mới, và trong bao lâu: **Owner nghiệp vụ** ký duyệt (DPO là `C` với DLCN) trong **5 ngày làm việc**.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Kết hợp **RBAC + ABAC**, mặc định từ chối (`KHONG`); ví dụ `tong_dai_vien` chỉ đọc `DAY_DU` lớp `MAT` khi thỏa `co_ticket;trong_ca`.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: **Owner nghiệp vụ** duyệt sau ý kiến DPO; rà soát quyền **mỗi quý** (thu hồi trong 24 giờ khi nghỉ việc/đổi vai).
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: Mã hóa lưu/truyền cho `MAT`/`HAN_CHE`; `CHE`/`TOKEN` HMAC-SHA256 khi phân tích; che tự động chat hỗ trợ.
- Khóa token và khóa mã hóa do ai giữ, ở đâu: **Trưởng Data Engineering** (custodian) quản lý trong kho bí mật hệ thống tách biệt khỏi người nhận dữ liệu.
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Tuân thủ sàn luật (`chung_tu_thanh_toan` 120 tháng, `chuyen_di` 36 tháng, `du_lieu_gsht` 12 tháng, `hinh_anh_lai_xe` 3 tháng, `log_dang_nhap` 24 tháng); **Owner nghiệp vụ** ký lệnh xóa, DE thực thi lưu biên bản; **Giám đốc Pháp chế** đặt/gỡ lệnh giữ pháp lý.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: Xác nhận thời hạn 6–24 tháng cho tập không có sàn luật riêng và khung xóa sinh trắc học khi tài xế nghỉ việc theo Luật 91/2025/QH15.

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): Đặt xe/tính cước theo `THOA_THUAN` (Điều 19.1.d); hóa đơn/cơ quan điều tra theo `LUAT_KHAC` và `CO_QUAN_NHA_NUOC` (Điều 19.1.c, đ); tiếp thị và huấn luyện mô hình bắt buộc theo `DONG_Y` riêng (Điều 9); cấm mua bán DLCN (Điều 7.6).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Đủ 5 điều kiện (tự nguyện, tách từng mục đích, biết rõ, ô chưa tick sẵn, rút dễ như lúc cho) kèm nhật ký `khach_id`, thời điểm và phiên bản.
- Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: Tiếp nhận qua app, `dpo@caseco.vn`, tổng đài; phản hồi **2 ngày làm việc**, thực hiện 10–15 ngày (xem/sửa), 15–20 ngày (rút đồng ý/phản đối), 20–30 ngày (xóa); giữ lại `he_thong_ke_toan` theo Luật Kế toán 88/2015 Điều 41.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: `facecheck_api_sg` (lập hồ sơ Mẫu 09 gửi A05 trong 60 ngày), `sao_luu_dam_may_sg` (chuyển về VN), `danh_sach_quang_cao` (lập Mẫu 09), `sdk_phan_tich_ngoai` (cắt bỏ).
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: DPIA FaceCheck & SafeScore tại [dpia.md](../khung-ai/dpia.md) (`CHAP_NHAN_CO_DIEU_KIEN`, rủi ro còn lại mức 3, người ký: Giám đốc Vận hành tài xế).
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): Khái quát hóa đạt `k >= 3` cho tập nhỏ (`k >= 5`, `l >= 2`, bỏ <= 5% dòng cho tập 300+ dòng).
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: **DPO** tư vấn giám sát; **Giám đốc Pháp chế** chủ trì thông báo Mẫu 08 tới Cục A05 và chủ thể trong **72 giờ** (NĐ 356/2025 Điều 28–29), lưu hồ sơ 5 năm.

## Quản trị AI

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: Danh mục lõi tại [danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv) gồm **7 hệ thống AI**, ưu tiên quản trị trước `A10` DriverFast, `A08` SafeScore, `A05` Phát hiện gian lận và `A11` FaceCheck do tác động trực tiếp đến việc làm, thu nhập và sinh trắc học.
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: 8 kiểm soát (K1–K8) tái sử dụng ở 5 giai đoạn (`DINH_HINH`, `DU_LIEU`, `XAY_DUNG`, `TRIEN_KHAI`, `THU_HOI`).
- Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): Kiểm định công bằng/độ bền/biến đại diện trước phát hành (`KIEM_DINH`), giám sát trôi dạt PSI/khiếu nại/đảo quyết định (`GIAM_SAT`), và quyền con người can thiệp (`TRIEN_KHAI`).
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: Mọi tập dữ liệu huấn luyện bắt buộc có datasheet đủ 7 mục trước bước `XAY_DUNG`, do **Chủ hệ thống nghiệp vụ** ký duyệt sau ý kiến DPO.
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: `gioi_tinh`, `tuoi`, `hon_nhan` và `khu_vuc` giữ riêng tại phân vùng `KIEM_DINH`; loại biến đại diện có Cramér's V >= 0,2.
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Y1 `DI >= 0,8` (`MOI_PHIEN_BAN`), Y2 `100%` thông báo từ chối có >= 2 lý do (`HANG_THANG`), Y3 F1 giảm `<= 5 điểm %` và `PSI <= 0,2` (`HANG_THANG`), Y4 `100%` khiếu nại có người xem lại trong `3 ngày làm việc` (`HANG_TUAN`).

## Tuân thủ pháp luật về AI

- Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): Việt Nam áp dụng Luật 134/2025/QH15, NĐ 142/2026 và QĐ 33/2026; EU (Ba Lan, Đức) áp dụng EU AI Act (Quy định (EU) 2024/1689 sửa bởi Digital Omnibus 2026/1744) theo Điều 2.
- Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: Theo [xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv), có **3 hệ thống rủi ro cao theo EU AI Act** (`A05`, `A08`, `A10`) và 0 trong 7 hệ thống lõi theo QĐ 33/2026 VN (khác biệt lớn nhất ở nhóm việc làm và quản lý tài xế).
- Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: **Chủ hệ thống nghiệp vụ** phối hợp **Phòng Rủi ro AI** tự phân loại; **Giám đốc Rủi ro** ký duyệt hồ sơ và thông báo Cổng một cửa Bộ KH&CN cho mức trung bình/cao.
- Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): Minh bạch Chatbot `A06` (`2026`), hoàn tất quản trị dữ liệu/kiểm định công bằng/giám sát con người/đại diện EU cho `A05, A08, A10` trước **`2/12/2027`**, và hồ sơ phân loại tại VN trước hạn chuyển tiếp QĐ 33/2026.
- Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: Kết hợp **NIST AI RMF 1.0** để vận hành kỹ thuật-rủi ro hằng ngày và **ISO/IEC 42001:2023 / 42005:2025** để kiểm toán và đánh giá tác động độc lập.

## Bộ máy quản trị AI

- Ủy ban Quản trị AI: ai chủ trì, thành viên, nhịp họp, và cách nối với Hội đồng quản trị dữ liệu (Ngày 2): **Giám đốc Rủi ro (`CRO`)** chủ trì, họp **mỗi tháng một phiên**, thành viên gồm `COO`, `CPO`, `CTO`, `GC`, `DPO`, Trưởng phòng Rủi ro AI và Nhóm Kiểm định (báo cáo độc lập), nối với Hội đồng quản trị dữ liệu qua DPO và Phòng Rủi ro AI dùng chung catalog, phân loại và DPIA.
- Ba tuyến cho AI: ai ở tuyến 1, 2, 3, và người kiểm định báo cáo cho ai: **Tuyến 1** là Nhóm Khoa học dữ liệu (`CTO`) và các Giám đốc nghiệp vụ sở hữu hệ thống (`COO`/`CPO`); **Tuyến 2** là Phòng Rủi ro AI (`CRO`), Nhóm Kiểm định mô hình (**báo cáo `CRO`**, không báo cáo `CTO`) và DPO (`GC`); **Tuyến 3** là Kiểm toán nội bộ báo cáo trực tiếp **Ủy ban Kiểm toán thuộc HĐQT (`UB_KT`)**.
- Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất: [chinh-sach-ai.md](../khung-ai/chinh-sach-ai.md) gồm 9 mục do `CRO` sở hữu; 3 sử dụng bị cấm cốt lõi là cấm suy luận cảm xúc tài xế/nhân viên, cấm dùng thuộc tính nhạy cảm/biến đại diện làm đặc trưng tuyển dụng/thưởng/khóa tài khoản, và cấm tự động khóa tài khoản hoặc tự động từ chối hồ sơ không có người xem lại.
- Sổ đăng ký AI: số hệ thống theo từng cấp nội bộ, ai giữ sổ, nhịp cập nhật: [so-dang-ky-ai.csv](../khung-ai/so-dang-ky-ai.csv) quản lý **7 hệ thống AI** (**4 `CAP_3`**, **3 `CAP_2`**) đều do Tuyến 1 sở hữu; **Phòng Rủi ro AI** giữ sổ và đối chiếu production hằng quý.
- Quy trình tiếp nhận: cấp nào ai phê duyệt, cần bằng chứng gì: `CAM` (`R0`) bị `RR_AI` từ chối ngay; `CAP_1` (`R1`) do `CHU_HT` duyệt (`EV-HS`, `EV-TDG`); `CAP_2` (`R2a–c`) do `RR_AI` duyệt (thêm `DPO` nếu có DLCN); `CAP_3` (`R3a–c`) do `UB_AI` duyệt (thêm `DPO` nếu có DLCN) sau báo cáo độc lập `EV-KD` cùng đủ 8 bằng chứng cốt lõi.
- Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, và phần nào dùng lại từ DPIA Ngày 6: Đã hoàn thiện đánh giá tác động cho `A10 DriverFast` tại [danh-gia-tac-dong.md](../khung-ai/danh-gia-tac-dong.md), dùng lại luồng dữ liệu, cơ sở pháp lý `S1B_APP`, lọc phản đối và quy trình báo vi phạm 72 giờ từ DPIA Ngày 6.

## Công bằng và minh bạch của mô hình

- Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: Chọn **Tỷ số tỷ lệ duyệt giữa các nhóm (`DI` — quy tắc bốn phần năm)** với ngưỡng bắt buộc **`DI >= 0,80`** làm chỉ số chính, kết hợp theo dõi **Cơ hội ngang nhau (`EO`, chênh TPR mục tiêu `<= 0,10`)** và tác động giao thoa (`giới × khu vực`). Lý do: các hệ thống tuyển dụng, thưởng, khóa tài khoản tác động trực tiếp đến cơ hội việc làm và thu nhập, trong khi nhãn huấn luyện lịch sử đã mang thiên lệch chủ quan của nhân viên cũ; chỉ số phụ thuộc nhãn như `PP` có thể che giấu bất lợi nặng (như DriverFast v1 có `PP` khu vực chỉ `0,01` nhưng `DI` tụt còn `0,47`). Mọi chỉ số xấu đi sau giảm thiểu (đánh đổi `PP`/`EO`) bắt buộc phải công bố trung thực.
- Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: Đo công bằng trên 3 chiều bắt buộc là **`gioi_tinh`**, **`nhom_tuoi`** (`dưới 50` và `50 trở lên`) và **`khu_vuc`** (`NOI_THANH`, `NGOAI_THANH`, `TINH_LAN_CAN`), cộng thêm `hon_nhan` và các ô giao thoa `giới × khu vực` (không suy đoán thuộc tính thiếu bằng mô hình mà báo cáo cận `DI`). Các cột này bị loại khỏi đầu vào mô hình và lưu tách biệt tại **bảng kiểm định (`KIEM_DINH`)** trong kho dữ liệu lớp `HAN_CHE`; chỉ **Nhóm Kiểm định mô hình** và **DPO** được đọc ở mức hồ sơ để đo công bằng, còn Chủ hệ thống và Ủy ban chỉ xem bảng tổng hợp kèm cỡ mẫu `n`.
- Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: **Nhóm Kiểm định mô hình** (Tuyến 2, báo cáo `CRO`, độc lập với nhóm xây) chạy kiểm định công bằng theo mẫu [kiem-dinh.md](../../ngay-10/kiem-dinh.md) trước mỗi phiên bản mới, khi đổi tập dữ liệu hoặc mục đích, và định kỳ **mỗi 6–12 tháng** đối với hệ thống `CAP_3` (`24 tháng` với `CAP_2`). Báo cáo kiểm định độc lập (`EV-KD` và `EV-CB`) được gửi trực tiếp tới **Ủy ban Quản trị AI**, **Phòng Rủi ro AI**, **DPO** và **Chủ hệ thống nghiệp vụ** để làm căn cứ phê duyệt hoặc dừng hệ thống.
- Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: **Chủ hệ thống nghiệp vụ** (như Trưởng phòng Tuyển dụng tài xế) phối hợp **Pháp chế** ban hành mẫu thư từ chối viết bằng lời thường (tuyệt đối không ghi số thập phân SHAP, thuật ngữ kỹ thuật hay thuộc tính nhạy cảm/biến đại diện; nêu rõ 2 lý do năng lực chính và cách cải thiện ứng viên làm được). Ứng viên hoặc tài xế gửi yêu cầu xem xét lại qua mục **Hỗ trợ trên ứng dụng** hoặc tổng đài; **nhân sự tuyển dụng/vận hành độc lập** trực tiếp xem lại hồ sơ và trả lời trong vòng **3 ngày làm việc** (với DriverFast) hoặc **48 giờ** (với SafeScore/khóa tài khoản).
- Model card: ai sở hữu, cập nhật khi nào: **Chủ hệ thống nghiệp vụ** (Trưởng phòng Tuyển dụng tài xế đối với `A10 DriverFast`) sở hữu [model-card.md](../khung-ai/model-card.md) (Nhóm Khoa học dữ liệu soạn phần kỹ thuật, Nhóm Kiểm định đối chiếu số liệu mục 7). Model card đủ 10 mục (gồm bản tóm tắt lời thường cho ứng viên ở mục 10) được cập nhật bắt buộc **trước mỗi phiên bản phát hành**, sau mỗi kỳ thẩm định lại định kỳ hoặc khi chỉ số công bằng/hiệu năng thay đổi vượt ngưỡng giám sát.
