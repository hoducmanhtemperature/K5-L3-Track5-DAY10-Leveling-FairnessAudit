# TEAM · Track 5 · Day 10

- **Tên nhóm:** Leveling (1 thành viên)
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:** Tự rà soát theo tiêu chí `RUBRIC.md` (nhóm 1 thành viên)

## Thành viên

Trên fork công khai, dùng tên GitHub và ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @hoducmanhtemperature | Hồ Đức Mạnh | 2A202603609 | Hoàn thành Chu trình 1–3 (`bien-dai-dien.csv`, `tinh-tay.md`, `thu-tu-choi.md`), Lab 10 Phần A (huấn luyện & kiểm định `v1`/`v2`, giải thích `H00903`, `kiem-dinh.md`, `lab-10.md`), Lab 10 Phần B (đủ 7 JSON nâng cao, 6 đoạn lỗi fairness theatre, `lab-10-phan-b/tra-loi.md`), và trọn bộ gói Checkpoint 2 (`model-card.md`, `checkpoint-2.md`, đồng bộ Ngày 6–9, `charter-v0.md`) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 2 · Đo công bằng | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 3 · Thư từ chối | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Lab 10 | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Checkpoint 2 · người trình bày nếu được gọi | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoducmanhtemperature

- Việc đã làm: Thực hiện trọn bộ kiểm định công bằng DriverFast Phần A và Phần B (từ soát 10 biến đại diện, tính tay 20 ứng viên, viết thư từ chối `H01232`, huấn luyện giảm thiểu `v1→v2` nâng DI khu vực từ 0.47 lên 0.99, giải thích `H00903`, chạy 7 script kiểm định nâng cao giao thoa/Rashomon/khiếu nại/thiếu nhân khẩu/LLM, bắt 6 lỗi fairness theatre) và hoàn thiện gói Checkpoint 2 gồm `model-card.md`, `checkpoint-2.md`, `charter-v0.md` đồng bộ toàn bộ Ngày 2–10.
- Điều học được: Bỏ cột nhạy cảm không tự động mang lại công bằng (dù DI khu vực lên 0.99 ở v2, `nam_kinh_nghiem` bị thiếu lệch theo giới vẫn giữ chênh TPR giới ở 0.12 và ô giao thoa `Nữ × NOI_THANH` tụt xuống 0.72); các thước đo công bằng mâu thuẫn nhau nên phải chọn trước khi nhìn số; tập Rashomon chứng minh tồn tại phương án ít phân biệt hơn ở cùng độ chính xác; và ở kiểm định LLM, tỷ lệ lật khi gọi lại (2/40) ngang bằng khi đổi danh tính cho thấy sự tùy tiện ở cấp từng cá nhân dù tỷ lệ nhóm đạt trên 0.95.
