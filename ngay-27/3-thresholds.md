# Trạm 3 · Ngưỡng

Nguồn nội bộ của case là [Khối 1 của đề A](../docs/02-bon-de.md#bài-a--keeply-b2c). Các hệ số dùng để nối hành vi với kinh tế đơn vị dưới đây là giả định thiết kế để thử trong pilot. Độ trễ trong các thẻ đèn là giả thuyết. Mẫu số bằng 0, thiếu dữ liệu hoặc cohort chưa đủ tuổi thì để XÁM. So màu bằng tỷ lệ chưa làm tròn với ngưỡng hiển thị dưới đây.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân W4 | ≥39,44% | 33,80% đến dưới 39,44% | <33,80% | TỰ TÍNH · phép tính L1 | Gắn tỷ lệ có biên bản W4 với mức chuyển đổi tối thiểu để trả CAC trong 6 tháng, chừa 1 tháng để sửa trước khi dừng tăng chi. |
| L2 | Kích hoạt 7 ngày | ≥62,62% | 52,36% đến dưới 62,62% | <52,36% | TỰ TÍNH · phép tính L2 | Kích hoạt đủ sớm giúp giữ lại số tài khoản cần thiết đến W4 theo hai nhóm hành vi giả định. |
| O1 | Chi phí AI tháng/người trả phí | ≤29.000đ | Trên 29.000đ đến 39.000đ | >39.000đ | TỰ TÍNH · phép tính O1 | Giới hạn chi phí để từ giá 99.000đ còn đủ lãi góp cho hoàn vốn 6 tháng; quá 7 tháng thì chặn tăng tải. |
| O2 | Chi phí AI nhóm trả phí dùng nặng | ≤95.000đ | Trên 95.000đ đến 99.000đ | >99.000đ | TỰ TÍNH · phép tính O2 | Nhóm top 10% có thể vượt trần bình quân trước khi cả tháng đóng; trên giá gói thì nhóm này có lãi góp âm. |
| O3 | Cài đặt → trả phí D35 | ≥2,10% | 1,69% đến dưới 2,10% | <1,69% | NGÀNH · RevenueCat State of Subscription Apps 2026, freemium D35, kiểm tra 14/12/2026 · TỰ TÍNH · phép tính O3 | Trung vị freemium là mốc so sánh bên ngoài, còn biên đỏ lấy từ CAC chịu được của Keeply. |
| G1 | Churn thuê bao tháng | ≤5,63% | Trên 5,63% đến 8,45% | >8,45% | TỰ TÍNH · phép tính G1 | Nếu churn kéo LTV/CAC từ mục tiêu 3 xuống dưới 2, dừng mở rộng quảng cáo để tránh mua thêm thuê bao có vòng đời ngắn. |
| G2 | Hoàn vốn CAC đơn giản | ≤6 tháng | Trên 6 đến 7 tháng | >7 tháng hoặc lãi góp ≤0 | TỰ TÍNH · phép tính G2 | Giữ mục tiêu ≤6 tháng của đề, với một kỳ thanh toán để sửa trước khi coi đây là lệch kinh tế nghiêm trọng. |

Mốc 2,10% ở O3 dùng nhóm app freemium của báo cáo và cùng định nghĩa cài đặt → trả phí trong 35 ngày. Đây là tham chiếu nhiều thị trường và nhiều danh mục, không phải benchmark riêng của app biên bản họp Việt Nam. [Nguồn RevenueCat, mục Conversion](https://www.revenuecat.com/state-of-subscription-apps).

## Phép tính TỰ TÍNH

### L1

- Lãi góp AI tháng cơ sở = 99.000 − 28.000 = 71.000đ/người.
- Mô hình pilot giả định 100 lượt cài mới tạo 100 tài khoản mới tương ứng một-một, 2% trả tiền; chi phí cài suy từ điểm cơ sở = 420.000 × 2% = 8.400đ/lượt. Giả định 5% tài khoản có biên bản W4 trả tiền trước D35, và 0% ở nhóm còn lại. Đây là xấp xỉ thận trọng cho phân khúc acquisition trong pilot, cần kiểm riêng tỷ lệ cài → đăng ký và mức trả tiền của cả hai nhóm.
- Xanh W4 = 8.400 ÷ (6 × 71.000 × 5%) ≈ 39,44%; dưới mức đó mô hình xấp xỉ vượt 6 tháng hoàn vốn.
- Đỏ khi thấp hơn 8.400 ÷ (7 × 71.000 × 5%) ≈ 33,80%; cửa sổ sửa 1 chu kỳ thanh toán là quyết định vận hành của pilot.

### L2

- Giả định chuyển tiếp đến W4 là 60% trong nhóm đã kích hoạt so với 5% trong nhóm chưa kích hoạt; W4 dự phóng = 5% + (60% − 5%) × tỷ lệ kích hoạt. Viết dưới dạng tỷ lệ thập phân, 0,60 − 0,05 = 0,55.
- Xanh kích hoạt = (39,44% − 5%) ÷ (60% − 5%) ≈ 62,62%.
- Đỏ khi thấp hơn (33,80% − 5%) ÷ (60% − 5%) ≈ 52,36%. Sau hai cohort đủ W4, kiểm các xác suất chuyển tiếp này bằng bảng chéo kích hoạt × quay lại W4.

### O1

- Trần để hoàn vốn 6 tháng = 99.000 − 420.000 ÷ 6 = 29.000đ/người/tháng.
- Trần trước khi vượt 7 tháng = 99.000 − 420.000 ÷ 7 = 39.000đ/người/tháng.

### O2

- Suy chi phí 90% còn lại từ cơ cấu Khối 1 = (28.000 − 10% × 85.000) ÷ 90% ≈ 21.666,67đ/người/tháng.
- Nếu 90% còn lại giữ mức này, mức tối đa của nhóm top 10% để cả tập vẫn ở 29.000đ = (29.000 − 90% × 21.666,666…) ÷ 10% = 95.000đ/người/tháng.
- Hòa vốn AI của nhóm top 10% = 99.000 − 99.000 = 0đ/người/tháng. Vượt 99.000đ thì nhóm đã âm trước cả phí nền tảng.

### O3

- Trần CAC trong khoảng đệm pilot = 7 × (99.000 − 28.000) = 497.000đ/người trả phí.
- Sàn conversion khi chi phí cài giữ 8.400đ như L1 = 8.400 ÷ 497.000 ≈ 1,69%. Mốc đỏ đo dưới sàn này; mốc xanh dùng RevenueCat.

### G1

- LTV lãi góp xấp xỉ = (99.000 − 28.000) ÷ churn tháng; mô hình giả định churn và lãi góp ổn định, bỏ qua phí khác và chiết khấu.
- Để LTV/CAC ≥3, churn tối đa = 71.000 ÷ (3 × 420.000) ≈ 5,63%/tháng.
- Sàn chịu đựng của pilot là LTV/CAC = 2; churn tương ứng = 71.000 ÷ (2 × 420.000) ≈ 8,45%/tháng. Đây là mức ngừng mở rộng, không phải mục tiêu.

### G2

- Hoàn vốn cơ sở = 420.000 ÷ (99.000 − 28.000) ≈ 5,92 tháng; mục tiêu Khối 1 là tối đa 6 tháng.
- Một kỳ thanh toán để sửa lệch = 6 + 1 = 7 tháng. Nếu lãi góp bằng hoặc nhỏ hơn 0 thì không có thời gian hoàn vốn hữu hạn.

Các phép tính là guardrail theo case trước phí nền tảng, chi phí cố định, chi phí người miễn phí và tác động churn lên dòng tiền. Trước khi tăng ngân sách thật, Finance cần xác nhận mô hình lãi góp đầy đủ.
