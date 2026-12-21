---
title: "Tóm tắt 1 trang: bước Thông tin hành khách, vé máy bay Vexere"
ngay: 2026-12-21
nguoi_doc: "PO, hội đồng tuyển PM của Vexere"
ban_in: 00-tom-tat-1-trang.html
nguon:
  - VEXERE FLIGHT-TRAIN TAKE-HOME ASSIGNMENT.md
  - plan/CAU-HOI-CAN-XAC-NHAN.md (Q-D1, Q-D4, Q-D7, Q-E4, M1-2, M2-1, M2-12)
  - plan/P6-RCA.md (§ 0, § 7)
  - plan/P7-GIAI-PHAP-va-UU-TIEN.md (§ 5, § 12.1)
  - san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md (bản 1.3.5)
  - san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md
  - san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md
---

# Tóm tắt: bước "Thông tin hành khách" của vé máy bay

Bài take-home PM Flight, Vexere · Thang Ho · 21/12/2026 · Nhãn: FACT có bằng chứng (mã trong ngoặc), ASSUMPTION là giả định hoặc ước lượng của người làm bài

**Vấn đề.** 50/100 người vào bước không đi tiếp `FACT · ĐỀ`, hiểu là tỷ lệ người dùng sang bước Tiện ích, gộp mọi kênh `ASSUMPTION · Q-D1`. Không có dữ liệu nội bộ, nên nguyên nhân là giả thuyết đã chấm bằng chứng từ khảo sát web, 114 ảnh app và nguồn công khai. Họ tên, ngày sinh, số giấy tờ bắt buộc theo TT 14/2026/TT-BCA `FACT · REG-06`.

**Nguyên nhân ưu tiên.** Ma sát có thật `FACT · R-10, RA-32, RA-48, RA-52`; bằng chứng rằng ma sát làm người dùng rời bước mới ở mức Yếu, vì chưa có dữ liệu hành vi `ASSUMPTION`. Phân khúc: người đặt cho người khác, nhất là gia đình có trẻ nhỏ `ASSUMPTION · M1-2`. Cột Điểm: `ASSUMPTION`.

| # | Nguyên nhân | Bằng chứng | Điểm |
|---|---|---|---|
| RC-1 | Khối "Hành khách N" không ghi loại khách; lệch tuổi chỉ báo khi bấm Tiếp tục | RA-32, RA-48 | 54 |
| RC-3 | 19 ô gõ cho 4 khách; tên liên hệ gõ lại | R-10, RA-35, RA-37 | 54 |
| RC-2 | Bước 1 nhận tên 1 chữ cái, họ lặp; tên bị từ chối khi giữ chỗ ở bước 3 | RA-42, RA-46, RA-52 | 48 |
| RC-6 | Banner "Mở app" làm mất chuyến đã chọn | R-14, RA-05; Q-H3 | 36 |

**Giải pháp đã chọn.** Nền C1: khối ghi loại khách, kiểm ngay tại ô, dòng "Tên in trên vé". Trên app thêm hai cách điền: quét giấy tờ (mã QR giải mã trên máy, hoặc AI đọc ảnh tại Việt Nam) và trợ lý giọng nói AI. Khác khuyến nghị: RICE của C1 đứng riêng 22,5, của gói 3,9 vì công sức gấp khoảng 5,2 lần và Confidence thấp hơn (35% so với 50%) `ASSUMPTION`; ba giám khảo AI (AI đóng vai người chấm) xếp trợ lý giọng nói vào nhóm loại (phụ lục mục 7.2). Vẫn chọn (M2-1) vì C1 ra trước, có A/B riêng; C1 gần như không bớt ô gõ (RC-3); phần AI có cờ và ngưỡng dừng riêng (DL-PAX-01).

**Giữ chất lượng dữ liệu.** AI chỉ điền nháp vào ô trống, qua cùng bộ kiểm với gõ tay. Ô do AI điền phải được xác nhận ở màn soát hoặc sửa tay thì mới sang được Tiện ích. Lệch tuổi bị chặn; tên 1 chữ cái, họ lặp được cảnh báo. Ảnh, âm thanh xoá ngay sau khi đọc.

**Đo.** Chỉ số chính: tỷ lệ qua bước 1. Thắng khi tăng có ý nghĩa thống kê, chỉ số độ chính xác không xấu đi, vé xuất không giảm quá 1 điểm % và lỗi giữ chỗ không tăng quá 0,5 điểm % `ASSUMPTION` (Q-D7). Không hứa số (Q-D4).

**Lộ trình** (đã duyệt ở M2-12; 69,5 tuần-người `ASSUMPTION · G-04`):
- Now, trước Tết: 13 việc sửa form (gồm event đo), dựng C1 sau cờ tắt.
- Quý MVP: baseline 4 tuần, A/B nền C1 (TN-1), quét giấy tờ lên nấc 1 khi pháp chế đồng ý, trợ lý chạy nội bộ.
- Sau MVP: A/B nút quét (TN-2), trợ lý ba nhánh (TN-3).

**Rủi ro lớn nhất.** Nếu phần lớn người rời trước khi chạm ô nào, cả nhóm tính năng mất lý do (CA-PAX-01); baseline kiểm việc này trước. Người đặt có thể không cầm giấy tờ của người đi cùng hoặc không chịu đọc số thành tiếng (CA-SCN-01, CA-VOI-01).

**Câu hỏi mở chặn luồng chính.** Mốc tuổi trẻ em, em bé (OQ-PAX-01); hãng có bắt buộc số giấy tờ với trẻ em không (OQ-PAX-02).

**Bộ nộp.** Đọc sau trang này: `01` proposal (toàn bộ bài làm từ discovery tới delivery), rồi ba artifact của đề dưới đây; `02` phụ lục bằng chứng đọc tuỳ chọn.
- PRD: `10` tổng quan nhóm tính năng và nền C1; `20` quét giấy tờ; `30` trợ lý giọng nói.
- Mockup solution: `11`, `21`, `31` (luồng, đặc tả màn, ảnh các màn chính); prototype bấm được là hai file HTML trong `mockup/` của quét giấy tờ và trợ lý giọng nói, mở không cần mạng.
- Launching document: `01` mục 7–8; `22`: TN-1 của nền C1, TN-2 của quét; `32`: TN-3, TN-VM của giọng nói.

Chi tiết nguồn và cách chấm điểm nguyên nhân ở file `02`, phụ lục bằng chứng discovery.
