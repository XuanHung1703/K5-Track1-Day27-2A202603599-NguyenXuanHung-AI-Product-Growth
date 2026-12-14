# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự mua gói tháng 99.000đ cho tài khoản của mình. Tài khoản miễn phí có 3 cuộc họp mỗi tháng.
- Ai dùng: Cùng người dùng cá nhân đó mở Keeply để ghi âm và nhận biên bản cuộc họp.
- Chạm người dùng cuối: Keeply tiếp xúc trực tiếp qua ứng dụng và luồng nâng cấp trong ứng dụng, không có bên trung gian phân phối ghế.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì cá nhân tự trả tiền, cũng là người dùng biên bản, và Keeply phục vụ họ trực tiếp qua ứng dụng.

## Bộ chỉ số của mô hình: đo được hay chưa

Bảng kiểm theo phễu B2C của Keeply. “Đo được hôm nay” chỉ nói về số tham chiếu đã có ở Khối 1 hoặc báo cáo nội bộ giả định của tình huống. [Đề A và Khối 1](../docs/02-bon-de.md#bài-a--keeply-b2c).

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (L2) | Chưa đo được, làm được trong 2 tuần | Ghép sự kiện tạo tài khoản và biên bản thật sẵn sàng, đợi cohort đủ 7 ngày. |
| Giữ chân theo tuần (L1 là W4) | Chưa đo được, làm được trong 2 tuần | Dùng cohort đăng ký lịch sử đã đủ 28 ngày và ghép log biên bản theo tài khoản. Cohort mới phải đợi đủ 28 ngày. |
| Tần suất dùng, WAU và DAU/WAU | Chưa đo được, làm được trong 2 tuần | Đếm tài khoản riêng có biên bản thật theo ngày/tuần từ cùng một tập sự kiện. Họp là nhu cầu theo tuần nên ưu tiên WAU. |
| Tỷ lệ cài đặt → trả phí D35 (O3) | Chưa đo được, làm được trong 2 tuần | Ghép first-install với lần trả tiền đầu tiên trên cohort lịch sử đã đủ 35 ngày. Cohort mới phải đợi đủ 35 ngày. |
| Chi phí AI theo nhóm trả phí và nhóm dùng nặng (O1, O2) | Đo được hôm nay | Khối 1 có 28.000đ/người trả phí/tháng trung bình, 85.000đ/người thuộc 10% dùng nặng và 2.500đ/người dùng miễn phí. Theo dõi thực tế qua log và bảng đơn giá. |
| CAC theo kênh quảng cáo | Đo được hôm nay | Khối 1 có 420.000đ/người trả phí. Muốn tách chiến dịch cần ghép chi phí quảng cáo và first-paid theo attribution. |
| Churn thuê bao tháng (G1) | Chưa đo được, làm được trong 2 tuần | Đối soát thuê bao có hiệu lực đầu kỳ với trạng thái gia hạn cuối kỳ. Cần kỳ lịch sử đã đóng. |
| Doanh thu thuê bao định kỳ, ARPPU và lãi gộp | Chưa đo được, làm được trong 2 tuần | Lấy sổ thanh toán, hoàn tiền, số người trả phí và chi phí AI theo cohort; Khối 1 mới cho đơn giá và chi phí AI đơn vị. |
| Hoàn vốn CAC đơn giản (G2) | Đo được hôm nay | Mốc tham chiếu Khối 1 là 420.000 ÷ (99.000 − 28.000) = 5,92 tháng, trước phí khác và churn. |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Ước tính có điều kiện bằng lãi góp tháng, churn tháng đã đóng và CAC; cần nhiều kỳ để kiểm chứng LTV. |
| LTV thực giữ đủ vòng đời | Chưa biết cách đo | Khối 1 không có lịch sử đủ dài để biết khi nào hầu hết thuê bao kết thúc; cần cohort hoàn tiền, gia hạn và chi phí theo tuổi thuê bao trước khi thiết kế phép đo. |

L1 là đèn bật trước vì biên bản đầu tiên chỉ xác nhận onboarding. Một biên bản thật ở tuần thứ tư cho thấy người dùng đã quay lại theo nhịp họp và có cơ sở để dự đoán lần trả tiền hoặc gia hạn tiếp theo.
