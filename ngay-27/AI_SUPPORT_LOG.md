# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2C & bảng bộ chỉ số Trạm 1 | Bạn quyết & cung cấp bảng deck, AI hỗ trợ soạn thảo | Tự đối chiếu 3 câu hỏi (ai trả tiền, ai dùng, có chạm người dùng cuối) với đề Keeply trong `docs/02-bon-de.md` và chép đúng 3 chỉ số từ slide deck Day 27 |
| Chọn 7 chỉ số & phân tầng Trạm 2 | AI đề xuất khung, bạn duyệt | Kiểm tra tỷ lệ tầng (2 báo sớm có `predicts`, 3 vận hành gồm chỉ số chi phí AI `O2`/`O3`, 2 kết quả) và cột `not_counted` cho từng chỉ số; từ chối thêm chỉ số thứ 8 không có cột `predicts` |
| Tính 5 ngưỡng TỰ TÍNH từ Khối 1 ở Trạm 3 | AI tính nháp, bạn tự bấm máy tính kiểm lại | Tự kiểm lại từng phép tính: lãi gộp `99.000 - 28.000 = 71.000đ`, LTV tối thiểu `420.000 × 3 = 1.260.000đ`, giữ chân tối thiểu `1.260.000 ÷ 71.000 ≈ 17,75 tháng` (churn trần `5,6%/tháng`); giữ `L1`, `L2` ở `TỰ ĐO` thay vì đoán số |
| Soạn 5 luật xử lý & Guardrail Trạm 4 | AI gợi ý bản nháp, bạn chỉnh sửa | Kiểm tra từng luật đủ 5 vế, có 3 luật ngừng `⏹`, vế `KHÔNG THÌ` chặn phản xạ đổ thêm tiền chạy quảng cáo/giảm giá gói 99.000đ, bỏ các từ mơ hồ như "xem xét" |
| Tô màu Dashboard theo Khối 2 & đặt cổng 90 ngày Trạm 5 | AI đối chiếu Khối 2, bạn kiểm soát | Chỉ mở `docs/08-khoi-2-so-thang-dau.md` sau khi đã commit ngưỡng `7025ce1`; giữ nguyên ngưỡng đã commit (không sửa ngưỡng để làm xanh `O1` đang Đỏ `5,1%`), và đưa 6 chỉ số thiếu dữ liệu tháng đầu về `XÁM` |
