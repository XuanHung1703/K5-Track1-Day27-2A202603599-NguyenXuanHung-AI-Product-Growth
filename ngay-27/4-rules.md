# Trạm 4 · Luật xử lý

## Luật 1 · L1 ⏹

- NẾU: L1 <33,80% ở cohort đến từ một đợt tăng quảng cáo.
- TRONG: Một cohort đã có đủ ba điểm W4, W5 và W6.
- VÀ: W5 và W6 của chính cohort đó đều dưới 33,80%, xác nhận lần sụt sau W4 chưa hồi phục.
- THÌ: Dừng tăng ngân sách và tắt nhóm quảng cáo mở rộng của cohort đó ở kỳ phân bổ tiếp theo. Giữ nguyên nhóm đối chứng, nhờ Growth đối chiếu kênh và bước tạo biên bản đầu tiên, giao PM phỏng vấn 5 tài khoản rời bỏ trong tuần.
- KHÔNG THÌ: Không bù tỷ lệ giữ chân thấp bằng thêm ngân sách quảng cáo hoặc ưu đãi trả phí.

## Luật 2 · L2

- NẾU: L2 <52,36%.
- TRONG: Hai cohort tuần đã đủ tuổi D7 liên tiếp.
- VÀ: Mỗi cohort có ít nhất 100 tài khoản hợp lệ, có log cho bước ghi âm và tạo biên bản.
- THÌ: Tách phễu theo thiết bị, sửa bước rơi nhiều nhất từ tạo tài khoản đến biên bản thật, và chạy thử bản sửa trên một nhóm ngẫu nhiên trong tuần sau.
- KHÔNG THÌ: Không tính việc mở app, biên bản mẫu hoặc bản ghi lỗi vào lượt kích hoạt để làm đẹp KPI.

## Luật 3 · O1 ⏹

- NẾU: Dự báo O1 >39.000đ/người/tháng.
- TRONG: Hai lần chốt dự báo tuần liên tiếp thuộc cùng kỳ, sau khi đã có ít nhất 14 ngày log.
- VÀ: FinOps đối soát đơn giá và loại bỏ dòng trùng theo mã lần gọi trước khi quyết.
- THÌ: Đóng băng rollout tạo lại biên bản tự động nhiều lần. Ghi số tiền theo tính năng, sửa retry trùng, rồi thử trên một nhóm nhỏ dưới giới hạn chi phí.
- KHÔNG THÌ: Không chuyển toàn bộ khách sang model rẻ hơn khi chưa chấm biên bản của nhóm thử bằng cùng tiêu chí chất lượng.

## Luật 4 · O2 ⏹

- NẾU: O2 >99.000đ/người/tháng.
- TRONG: 1 tháng đã đóng chi phí.
- VÀ: FinOps kiểm nhóm top 10% hợp lệ và truy được từng nhóm chi phí về nhật ký xử lý.
- THÌ: Tạm dừng mở rộng quyền tạo lại không giới hạn cho nhóm dùng nặng. Giữ quyền đã mua, sửa tác vụ chạy lặp, và thử giới hạn lượt tạo lại trên nhóm thử đã đồng ý.
- KHÔNG THÌ: Không tăng giá đồng loạt hoặc cắt chức năng đã cam kết để giải quyết chi phí của một nhóm nhỏ.

## Luật 5 · G1 ⏹

- NẾU: G1 >8,45%/tháng.
- TRONG: 2 tháng đã đóng liên tiếp.
- VÀ: Billing đã phân loại hết thuê bao mất quyền theo hủy chủ động và lỗi thu tiền.
- THÌ: Dừng mở thêm chiến dịch trả phí. Sửa lỗi thu tiền nếu đó là nhánh chính, nếu không thì gọi năm khách đã hủy để chọn một vấn đề trải nghiệm cần sửa tuần tới.
- KHÔNG THÌ: Không giảm giá cả tập khách để kéo lại chỉ số khi chưa xác định lý do churn.

## Guardrail

- Khi tăng L1 bằng tính năng onboarding hoặc xử lý biên bản, O1 dự báo của nhóm thử phải ≤29.000đ/người/tháng và không cao hơn nhóm đối chứng cùng kỳ. Nếu vượt một trong hai điều kiện thì ngừng mở rộng thử nghiệm và kiểm chi phí theo tính năng. Vẫn giữ điều kiện O2 ≤99.000đ để mức bình quân không che lãi góp âm ở nhóm dùng nặng.
- Nếu nhiều luật đủ điều kiện cùng lúc, ưu tiên O2 rồi O1 để chặn chi phí, sau đó G1, L1, L2. Màu đỏ khởi động kiểm tra điều kiện của luật; chỉ thi hành khi đủ cửa sổ và bằng chứng.
