# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân W4 · hiện 20% ở đợt 3 · ĐỎ

## Chỉ số

Số hoạt động lấy từ [Khối 2 · Keeply](../docs/08-khoi-2-so-thang-dau.md#bài-a--keeply-b2c). Cột ngưỡng theo thứ tự Xanh / Vàng / Đỏ. L1 hiển thị cohort mới nhất đủ W4; không gộp ba đợt khi chưa biết cỡ mẫu.

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân W4 | 20% đợt 3; đợt 2 là 34%, giảm 14 điểm % | ≥39,44 / 33,80–<39,44 / <33,80% | TỰ TÍNH | O3 1–2 tuần, G1 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt 7 ngày | Chưa có D7 tích lũy; D0 = 4.080 ÷ 12.000 = 34% chỉ là cận dưới nếu cùng cohort đã đủ tuổi | ≥62,62 / 52,36–<62,62 / <52,36% | TỰ TÍNH | L1 3 tuần, O3 4 tuần | XÁM |
| VẬN HÀNH | O1 | Chi phí AI/người trả phí | Chưa có tổng chi phí AI tháng đầu | ≤29.000 / >29.000–39.000 / >39.000đ | TỰ TÍNH | G2 1–4 tuần | XÁM |
| VẬN HÀNH | O2 | Chi phí AI nhóm dùng nặng | Chưa có phân bố chi phí tháng đầu | ≤95.000 / >95.000–99.000 / >99.000đ | TỰ TÍNH | O1 1–2 tuần, G2 1–4 tuần | XÁM |
| VẬN HÀNH | O3 | Cài đặt → trả phí D35 | 5,1% là dùng thử → trả tiền; chưa có cohort cài đặt D35 | ≥2,10 / 1,69–<2,10 / <1,69% | NGÀNH + TỰ TÍNH | G2 1–4 tuần | XÁM |
| KẾT QUẢ | G1 | Churn thuê bao tháng | 610 người trả phí cuối tháng; thiếu tình trạng nhóm đầu kỳ | ≤5,63 / >5,63–8,45 / >8,45% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC đơn giản | Mốc Khối 1 = 5,92 tháng; thiếu CAC và chi phí AI tháng đầu cùng kỳ | ≤6 / >6–7 / >7 tháng hoặc lãi góp ≤0 | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 <33,80% TRONG một cohort tăng quảng cáo có đủ W4–W6, VÀ W5/W6 cũng dưới 33,80% THÌ dừng tăng ngân sách nhóm đó và tìm bước rơi KHÔNG THÌ không đổ thêm quảng cáo hoặc ưu đãi.
2. NẾU L2 <52,36% TRONG hai cohort đủ D7, VÀ mỗi cohort ≥100 tài khoản có log THÌ sửa và thử lại bước rơi nhiều nhất KHÔNG THÌ không đếm mở app hoặc biên bản mẫu.
3. ⏹ NẾU O1 dự báo >39.000đ TRONG hai lần chốt tuần cùng kỳ sau 14 ngày log, VÀ đã đối soát chi phí THÌ đóng băng rollout tạo lại tự động và sửa retry KHÔNG THÌ không thay model hàng loạt khi chưa chấm chất lượng.
4. ⏹ NẾU O2 >99.000đ TRONG một tháng đã đóng, VÀ top 10% đã đối soát THÌ dừng mở rộng quyền tạo lại không giới hạn KHÔNG THÌ không tăng giá hàng loạt hoặc cắt quyền đã mua.
5. ⏹ NẾU G1 >8,45% TRONG hai tháng đóng liên tiếp, VÀ đã phân loại nguyên nhân mất quyền THÌ dừng mở chiến dịch mới và xử lý nhánh chính KHÔNG THÌ không giảm giá cả tập khách.

- GUARDRAIL: Khi đẩy L1, O1 của nhóm thử phải ≤29.000đ/người/tháng và không cao hơn đối chứng; O2 phải ≤99.000đ.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1. Cohort sau đợt tăng quảng cáo có W4 = 20%, W5 = 16% và W6 = 13%, cả ba dưới 33,80%. Các luật khác chưa có dữ liệu đủ cửa sổ. Khối 2 không có cơ cấu kênh để kết luận quảng cáo gây ra sự sụt giảm.

## Cổng 90 ngày

Lịch pilot đề xuất lấy 15/12/2026 làm ngày 0. Chỉ qua cổng khi có báo cáo đối soát được các số trên mẫu đủ tuổi.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 14/01/2027 | L2 · Kích hoạt 7 ngày | ≥62,62% | Báo cáo activation hai cohort đủ D7, có tử/mẫu và bước rơi từ ghi âm đến biên bản | FIX · Sửa một bước onboarding có độ rơi lớn nhất và đo lại trên cohort kế tiếp. |
| Ngày 60 · 13/02/2027 | L1 · Giữ chân W4 | ≥39,44% | Bảng cohort đã đủ W4 tách kênh và có tử/mẫu | PIVOT · Thu hẹp từ quảng cáo đại trà sang nhóm cá nhân có cuộc họp định kỳ hằng tuần và đo lại cohort của nhóm đó. |
| Ngày 90 · 15/03/2027 | G2 · Hoàn vốn CAC đơn giản | ≤7 tháng | Bảng Finance ghép CAC của cohort quảng cáo với lãi góp kỳ gần nhất, đối soát chi phí và thanh toán | KILL · Đóng pilot tăng trưởng trả phí nếu vượt 7 tháng hoặc biên góp không dương; vẫn phục vụ thuê bao hiện tại. |

- KILL CRITERIA: Đóng pilot tăng trưởng trả phí ngày 15/03/2027 nếu G2 vượt 7 tháng hoặc mô hình không hoàn vốn vì lãi góp ≤0đ/người/tháng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt 7 ngày | Sự kiện đăng ký và biên bản thật theo tài khoản; loại mẫu/test, ghép hai cohort tuần có đủ 7 ngày tuổi | 29/12/2026, tại lần chốt đủ tuổi đầu tiên; ngày 30 chốt bằng chứng cổng. |
| O1 · Chi phí AI/người trả phí | Log AI có đơn giá và mã gọi, gắn tài khoản billing; dự báo MTD bằng chi phí/ngày × số ngày kỳ, đối soát với kỳ chốt | 29/12/2026 có dự báo sau 14 ngày log; 15/01/2027 có đối soát kỳ pilot đầu. |
| O2 · Chi phí AI nhóm dùng nặng | Cùng tập log O1, cộng theo người rồi lấy trung bình nhóm top 10% | 29/12/2026 có dự báo; 15/01/2027 có xếp hạng kỳ pilot đầu đã đối soát. |
| O3 · Cài đặt → trả phí D35 | First-install, mã attribution, thời điểm first-paid và hoàn tiền | 19/01/2027 cohort ngày 0 đủ D35. |
| G1 · Churn thuê bao tháng | Danh sách hưởng quyền đầu kỳ, snapshot cuối kỳ và log thanh toán quá hạn | 15/01/2027 có kỳ pilot đầu; 15/02/2027 có hai kỳ. |
| G2 · Hoàn vốn CAC đơn giản | Chi quảng cáo, số first-paid cùng cohort attribution đã đủ tuổi D35 và chi phí AI từ O1 | 19/01/2027 có ước tính đầu tiên của cohort ngày 0; chốt cổng ngày 90 bằng dữ liệu đã đối soát. |
