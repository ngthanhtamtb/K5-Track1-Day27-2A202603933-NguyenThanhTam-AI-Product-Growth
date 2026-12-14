# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 giảm quá 15 điểm % so với mốc cơ sở sau ngày 28/12/2026 (hoặc tụt dưới 40% ở tuần đo đầu)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 50 tài khoản mới đăng ký
- THÌ: Tạm dừng toàn bộ chiến dịch quảng cáo trả phí kéo người dùng mới, và gọi phỏng vấn 10 người dùng mới chưa hoàn thành biên bản đầu tiên để sửa luồng onboarding
- KHÔNG THÌ: Không đổ thêm tiền chạy quảng cáo để bù số người dùng kích hoạt

## Luật 2 · L2
- NẾU: L2 giảm quá 10 điểm % so với tuần liền trước
- TRONG: 2 tuần liên tiếp
- VÀ: mẫu ≥ 40 người dùng đã kích hoạt trong kỳ 30 ngày
- THÌ: Gửi khảo sát 1 câu trong app cho 20 người dùng kích hoạt nhưng không quay lại tuần thứ hai, và sửa lỗi nhận diện giọng nói hoặc tóm tắt biên bản gây rơi rụng
- KHÔNG THÌ: Không tung thêm chiến dịch giảm giá hay tặng thêm lượt họp miễn phí để ép tần suất

## Luật 3 · O1 ⏹
- NẾU: O1 < 6,6% (mức Đỏ)
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort có ≥ 50 tài khoản miễn phí đăng ký mới
- THÌ: Đóng băng chi tiêu quảng cáo mở rộng tệp người dùng miễn phí, và chuyển điểm chạm nâng cấp gói 99.000đ vào ngay sau biên bản hoàn chỉnh thứ 2 thay vì đợi hết 3 lượt miễn phí
- KHÔNG THÌ: Không giảm giá gói 99.000đ xuống thấp hơn mức 70.000đ lãi gộp vì sẽ phá vỡ mục tiêu hoàn vốn CAC 6 tháng

## Luật 4 · O2 ⏹
- NẾU: O2 > 29.000đ/người/tháng (mức Đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Cắt chuyển các tác vụ tóm tắt thông thường từ mô hình lớn sang mô hình nhỏ hơn (hoặc nén độ dài context gửi LLM) ngay sáng thứ Hai
- KHÔNG THÌ: Không tăng giá gói 99.000đ đột ngột cho người dùng đang trả phí hoặc giữ nguyên cấu hình mô hình hiện tại chờ cuối tháng xem lãi gộp

## Luật 5 · O3
- NẾU: O3 > 90.000đ/người/tháng (mức Đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Tách gói giới hạn số giờ ghi âm (fair-use cap) cho nhóm 10% dùng nặng hoặc mở gói Pro giá cao hơn thay vì gói 99.000đ không giới hạn
- KHÔNG THÌ: Không gánh lỗ biến phí từ nhóm 10% dùng nặng bằng cách cắt chất lượng AI của 90% người dùng trả tiền còn lại

## Guardrail

- Khi đẩy tỷ lệ chuyển đổi Free → Paid (O1) lên bằng cách siết gói miễn phí hoặc đẩy màn hình thanh toán sớm hơn, tỷ lệ kích hoạt tuần đầu (L1) không được giảm quá 5 điểm % so với tuần trước và chi phí AI trung bình (O2) không được vượt 29.000đ/người/tháng; vượt thì thay đổi đó không tính là thắng.
