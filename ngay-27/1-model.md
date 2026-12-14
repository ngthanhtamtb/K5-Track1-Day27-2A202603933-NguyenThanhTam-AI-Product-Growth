# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự bấm thanh toán gói 99.000đ/tháng (hoặc dùng gói miễn phí 3 cuộc họp/tháng) trực tiếp qua cổng thanh toán trên app, không qua doanh nghiệp hay đối tác trung gian.
- Ai dùng: Chính người dùng cá nhân đó tự cài và mở app Keeply để ghi âm, viết biên bản cuộc họp hằng ngày/hằng tuần. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối trực tiếp app đến người dùng cá nhân, sở hữu trực tiếp tài khoản, dữ liệu sử dụng và trải nghiệm sản phẩm.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ khách hàng cá nhân tự trả 99.000đ/tháng, người dùng thật chính là người trả tiền đó, và chúng tôi chạm trực tiếp họ qua app Keeply mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa | Chưa đo được, làm được trong 2 tuần | Cần truy vấn bảng sự kiện app theo cohort đăng ký đủ 30–60 ngày để vẽ đường giữ chân (retention curve) |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện app (event hoàn thành 1 biên bản cuộc họp đầu tiên trong 24 giờ sau đăng ký) |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: chi phí AI nhóm 10% dùng nặng 85.000đ ÷ giá gói 99.000đ ≈ 0,86; cần gắn user_id vào hóa đơn STT/LLM để theo dõi hằng tuần |
