# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt tuần đầu (D7) · hiện chưa có số D7 (D1 = 34% = 4.080 ÷ 12.000) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu (D7) | Chưa có số D7 (Khối 2 chỉ có D1 = 4.080 ÷ 12.000 = 34%) | chưa có mốc | TỰ ĐO | O1 · trễ 1–2 tuần | XÁM |
| BÁO SỚM | L2 | Tần suất dùng hằng tuần (≥ 2 cuộc họp) | Chưa có số ≥ 2 cuộc họp/tuần (Khối 2 chỉ có retention ≥ 1 cuộc họp: W1–W6 đợt 3 tụt 49% → 13%) | chưa có mốc | TỰ ĐO | G1 · trễ 3–4 tuần | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí sang trả phí 30 ngày | 5,1% (Khối 2: dùng thử → trả tiền 5,1%; 610 paid ÷ 12.000 đăng ký ≈ 5,08%) | ≥ 10,5% / 6,6% – 10,4% / < 6,6% | TỰ TÍNH | G2 · trễ 2–4 tuần | ĐỎ |
| VẬN HÀNH | O2 | Chi phí AI trung bình mỗi người trả tiền | Chưa có log chi phí AI thực tế tháng đầu cho 610 người trả tiền | ≤ 25.000đ / 25.001đ – 29.000đ / > 29.000đ | TỰ TÍNH | G2 · trễ 2–3 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI nhóm 10% dùng nặng nhất | Chưa có log chi phí AI theo từng user để tách top 10% tháng đầu | ≤ 79.000đ / 79.001đ – 90.000đ / > 90.000đ | TỰ TÍNH | O2 · trễ 1–2 tuần | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ gói trả phí hằng tháng | Chưa có churn riêng nhóm trả phí 610 người ở tháng đầu | ≤ 4,2% / 4,3% – 5,6% / > 5,6% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (tháng) | Chưa tính được vì thiếu chi phí AI thực tế tháng đầu (O2) | ≤ 5,0 / 5,1 – 6,0 / > 6,0 tháng | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 giảm quá 15 điểm % so với mốc cơ sở sau ngày 28/12/2026 (hoặc dưới 40% ở tuần đo đầu) TRONG 2 tuần liên tiếp VÀ mỗi tuần có ≥ 50 tài khoản mới THÌ Tạm dừng quảng cáo trả phí kéo người mới và gọi phỏng vấn 10 user chưa kích hoạt để sửa onboarding KHÔNG THÌ Không đổ thêm tiền chạy quảng cáo để bù số người dùng kích hoạt. ⏹
2. NẾU L2 giảm quá 10 điểm % so với tuần liền trước TRONG 2 tuần liên tiếp VÀ mẫu ≥ 40 người dùng đã kích hoạt trong 30 ngày THÌ Gửi khảo sát 1 câu trong app cho 20 user rơi rụng và sửa lỗi nhận diện giọng nói hoặc tóm tắt biên bản KHÔNG THÌ Không tung giảm giá hay tặng thêm lượt họp miễn phí để ép tần suất.
3. NẾU O1 < 6,6% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort có ≥ 50 tài khoản miễn phí đăng ký mới THÌ Đóng băng chi tiêu quảng cáo mở rộng tệp miễn phí và chuyển màn hình nâng cấp gói 99.000đ vào ngay sau biên bản thứ 2 KHÔNG THÌ Không giảm giá gói 99.000đ xuống thấp hơn mức 70.000đ lãi gộp vì sẽ phá vỡ hoàn vốn CAC 6 tháng. ⏹
4. NẾU O2 > 29.000đ/người/tháng TRONG 2 tuần liên tiếp THÌ Cắt chuyển tác vụ tóm tắt thông thường từ mô hình lớn sang mô hình nhỏ hơn (hoặc nén context gửi LLM) ngay sáng thứ Hai KHÔNG THÌ Không tăng giá gói 99.000đ đột ngột cho khách đang trả phí hoặc chờ cuối tháng mới xử lý. ⏹
5. NẾU O3 > 90.000đ/người/tháng TRONG 2 tuần liên tiếp THÌ Tách gói giới hạn số giờ ghi âm (fair-use cap) cho nhóm 10% dùng nặng hoặc mở gói Pro giá cao hơn KHÔNG THÌ Không gánh lỗ biến phí bằng cách cắt chất lượng AI của 90% người dùng trả tiền còn lại.

- GUARDRAIL: Khi đẩy tỷ lệ chuyển đổi Free → Paid (O1) lên bằng cách siết gói miễn phí hoặc đẩy paywall sớm hơn, tỷ lệ kích hoạt tuần đầu (L1) không được giảm quá 5 điểm % so với tuần trước và chi phí AI trung bình (O2) không được vượt 29.000đ/người/tháng; vượt thì thay đổi đó không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 3 ⏹, vì trong Khối 2 tỷ lệ chuyển đổi dùng thử sang trả tiền (O1) chỉ đạt 5,1% (< ngưỡng Đỏ 6,6%) trên quy mô 12.000 đăng ký mới (cuối tháng có 9.000 người dùng miễn phí so với 610 người trả tiền).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt tuần đầu (D7) | Đo xong mốc cơ sở và đạt ≥ 40% | File xuất cohort 7 ngày từ bảng sự kiện app và ghi chú phỏng vấn 10 người dùng mới | FIX: sửa luồng onboarding ghi biên bản đầu tiên và rút ngắn bước cấp quyền micro trước khi mở lại quảng cáo |
| Ngày 60 | O1 · Chuyển đổi miễn phí sang trả phí 30 ngày | ≥ 6,6% | Báo cáo đối soát giao dịch 99.000đ trên cổng thanh toán và bảng cohort đăng ký mới | PIVOT: thu hẹp gói miễn phí từ 3 xuống 1–2 cuộc họp hoặc giới hạn phút ghi âm để giảm gánh nặng chi phí AI free user |
| Ngày 90 | G1 · Tỷ lệ rời bỏ gói trả phí hằng tháng | ≤ 5,6%/tháng | Báo cáo gia hạn thuê bao tháng thứ 2–3 từ cổng thanh toán và log hủy gói | KILL: dừng mô hình B2C hiện tại và chuyển hướng sang bán gói B2B cho đội nhóm/doanh nghiệp |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (sau 90 ngày) tỷ lệ chuyển đổi Free → Paid (O1) vẫn dưới 6,6% hoặc tỷ lệ rời bỏ gói trả phí (G1) vượt 5,6%/tháng trên mẫu ≥ 300 khách trả tiền thì dừng mô hình B2C hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt tuần đầu (D7) | Truy vấn bảng sự kiện app lọc người dùng hoàn thành ≥ 1 biên bản thật trong đúng 7 ngày (thay vì D1) | 28/12/2026 |
| L2 · Tần suất dùng hằng tuần (≥ 2 cuộc họp) | Gắn bộ đếm số biên bản thật/tuần theo từng user_id đã kích hoạt thay vì chỉ đếm ≥ 1 biên bản | 28/12/2026 |
| O2 · Chi phí AI trung bình mỗi người trả tiền | Xuất hóa đơn nhà cung cấp STT/LLM tháng đầu và gắn nhãn phân tách nhóm paid user vs free user | 21/12/2026 |
| O3 · Chi phí AI nhóm 10% dùng nặng nhất | Log số phút ghi âm và token tiêu thụ theo từng user_id trong tháng để xếp hạng top 10% | 21/12/2026 |
| G1 · Tỷ lệ rời bỏ gói trả phí hằng tháng | Dữ liệu gia hạn chu kỳ 30 ngày đầu từ cổng thanh toán cho 610 người trả tiền cuối tháng | 14/01/2027 |
| G2 · Thời gian hoàn vốn CAC (tháng) | Cần có đủ số chi phí AI thực tế (O2) và chi phí quảng cáo theo tháng để chia lãi gộp thực | 14/01/2027 |
