# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu (D7) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có dữ liệu lịch sử sản phẩm và chưa đối chiếu benchmark ngành nên cần đo 2 tuần liên tiếp để lập mốc thật. |
| L2 | Tần suất dùng hằng tuần (≥ 2 cuộc họp) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Nhịp họp thực tế của người dùng cá nhân chưa có số baseline nên cần đo 2 chu kỳ trước khi đặt ngưỡng cảnh báo. |
| O1 | Chuyển đổi miễn phí sang trả phí 30 ngày | ≥ 10,5% | 6,6% – 10,4% | < 6,6% | TỰ TÍNH: xem phép tính O1 | Dưới 6,6% thì chi phí AI của người dùng miễn phí (2.500đ/người) ăn quá 50% lãi gộp tháng đầu của người trả tiền mới. |
| O2 | Chi phí AI trung bình mỗi người trả tiền | ≤ 25.000đ | 25.001đ – 29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O2 | Vượt 29.000đ/tháng thì lãi gộp giảm dưới 70.000đ/tháng, không thể hoàn vốn CAC 420.000đ trong 6 tháng. |
| O3 | Chi phí AI nhóm 10% dùng nặng nhất | ≤ 79.000đ | 79.001đ – 90.000đ | > 90.000đ | TỰ TÍNH: xem phép tính O3 | Vượt 90.000đ/tháng gần chạm giá gói 99.000đ khiến lãi gộp nhóm này gần bằng 0 và kéo chi phí AI trung bình vượt trần. |
| G1 | Tỷ lệ rời bỏ gói trả phí hằng tháng | ≤ 4,2%/tháng | 4,3% – 5,6%/tháng | > 5,6%/tháng | TỰ TÍNH: xem phép tính G1 | Churn vượt 5,6%/tháng làm thời gian giữ chân xuống dưới 17,75 tháng, khiến LTV/CAC tụt xuống dưới mục tiêu 3. |
| G2 | Thời gian hoàn vốn CAC (tháng) | ≤ 5,0 tháng | 5,1 – 6,0 tháng | > 6,0 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 bắt buộc hoàn vốn CAC ≤ 6 tháng; mức xanh ≤ 5,0 tháng tạo đệm an toàn khi chi phí AI biến động. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng (Khối 1).
- Muốn chi phí AI nhóm miễn phí (2.500đ/tháng) không ăn quá 50% lãi gộp tháng đầu (tối đa 71.000 × 50% = 35.500đ): số người miễn phí tối đa trên 1 người trả tiền = 35.500 ÷ 2.500 = 14,2 người → tỷ lệ chuyển đổi tối thiểu (ngưỡng Đỏ) = 1 ÷ (1 + 14,2) ≈ 6,6%.
- Muốn chi phí AI nhóm miễn phí không vượt quá 30% lãi gộp tháng đầu (71.000 × 30% = 21.300đ): số người miễn phí tối đa = 21.300 ÷ 2.500 = 8,52 người → tỷ lệ chuyển đổi mục tiêu (ngưỡng Xanh) = 1 ÷ (1 + 8,52) ≈ 10,5%.

### O2

- Mục tiêu hoàn vốn CAC 420.000đ trong ≤ 6 tháng (Khối 1) → lãi gộp tối thiểu mỗi tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Chi phí AI trung bình tối đa cho phép (ngưỡng Đỏ) = 99.000 − 70.000 = 29.000đ/người/tháng.
- Để có biên an toàn hoàn vốn ~5,7 tháng (lãi gộp ≥ 74.000đ/tháng): chi phí AI mục tiêu (ngưỡng Xanh) = 99.000 − 74.000 = 25.000đ/người/tháng.

### O3

- Giá gói tháng = 99.000đ (Khối 1).
- Muốn giữ lãi gộp tối thiểu 20% trên nhóm 10% dùng nặng (99.000 × 20% = 19.800đ): chi phí AI mục tiêu (ngưỡng Xanh) = 99.000 − 19.800 = 79.200đ ≈ 79.000đ/người/tháng.
- Để không chạm sát điểm lỗ biến phí 99.000đ (chỉ còn dưới 10% biên lãi gộp: 99.000 × 90% ≈ 89.100đ): đặt ngưỡng Đỏ > 90.000đ/người/tháng.

### G1

- Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng (Khối 1).
- Muốn LTV/CAC ≥ 3 với CAC = 420.000đ → LTV tối thiểu = 420.000 × 3 = 1.260.000đ.
- Thời gian giữ chân trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng → tỷ lệ rời bỏ tối đa (ngưỡng Đỏ) = 1 ÷ 17,75 ≈ 5,6%/tháng.
- Để đạt đệm an toàn LTV/CAC ≥ 4 (LTV = 420.000 × 4 = 1.680.000đ → giữ chân = 1.680.000 ÷ 71.000 ≈ 23,66 tháng): ngưỡng Xanh = 1 ÷ 23,66 ≈ 4,2%/tháng.

### G2

- Với chi phí AI trung bình 28.000đ/tháng, lãi gộp hiện tại = 99.000 − 28.000 = 71.000đ/tháng.
- Thời gian hoàn vốn CAC hiện tại = 420.000 ÷ 71.000 ≈ 5,92 tháng.
- Bám mục tiêu Khối 1 (≤ 6 tháng): đặt ngưỡng Đỏ > 6,0 tháng và ngưỡng Xanh ≤ 5,0 tháng (cần lãi gộp ≥ 420.000 ÷ 5 = 84.000đ/tháng).
