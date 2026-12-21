---
title: "Điền thông tin hành khách bằng AI · Tổng quan nhóm tính năng"
code: PAX
project: "Vexere · bài take-home Flight"
tags: [flight, checkout, passenger-info, ai-input, form-validation]
owner: "Thang Ho"
audience: "Hội đồng tuyển dụng Vexere (PM lead, Head of Product); đội Flight (PO, dev, QC)"
status: draft
version: "1.3.5"
date_created: 2026-12-19
date_updated: 2026-12-21
sources:
  - path: vexere/assignment/VEXERE FLIGHT-TRAIN TAKE-HOME ASSIGNMENT.md
    note: "Đề bài: tỷ lệ 50%, ba yêu cầu, ba sản phẩm nộp"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/P6-RCA.md
    note: "Pain Anchor § 8, nguyên nhân gốc RC-1 → RC-6, micro-funnel K1 → K3"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/P7-GIAI-PHAP-va-UU-TIEN.md
    note: "Ý tưởng 1a → 3c của C1, RICE § 5 và § 12, lộ trình § 8 và § 12"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/P7-DAU-VAO-VNEID-OCR-GIONG-NOI.md
    note: "§ 4, § 5 và Phụ lục A: mã OC, VO, VN"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/KHAO-SAT-APP.md
    note: "RA-29 → RA-54: hiện trạng bước 1 trên app"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/CAU-HOI-CAN-XAC-NHAN.md
    note: "Quyết định Q-A3, Q-D1 → Q-D8, Q-E2 → Q-E4, M1-x, M2-1 → M2-21"
    version_read: 2026-12-20
  - path: vexere/assignment/plan/KE-HOACH-PHAN-TICH-va-CAU-HOI.md
    note: "Mã REG-08, REG-10, REG-11, VEX-05 dùng ở Configurable Parameters và DL-PAX-03"
    version_read: 2026-12-20
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/PRD-SCN-quet-giay-to-ai.md
    note: "BR-SCN-42 (GBR-PAX-35); AC-SCN-57, AC-SCN-58, AC-SCN-59 (bản đồ phủ)"
    version_read: 2026-12-20
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/PRD-VOI-tro-ly-giong-noi-ai.md
    note: "BR-VOI-15, 16, 17, 22, 29, 49, 50, 52, 63 (GBR-PAX-36); AC-VOI-34, 70, 80, 82, 84, 85, 86, 89, 91, 92 (bản đồ phủ)"
    version_read: 2026-12-20
---

# Điền thông tin hành khách bằng AI · Tổng quan nhóm tính năng

> Số hiệu trong tệp này mang tiền tố `PAX` (ví dụ `GBR-PAX-01`, `VR-PAX-01`, `AC-PAX-01`). Rule trong tệp này áp cho cả hai tính năng con; PRD của tính năng con trỏ mã, không chép lại.

## Overview

> **Pain Anchor:** Người đặt vé cho người khác trên điện thoại, nhất là cho gia đình có trẻ em hoặc em bé `ASSUMPTION · M1-2` bị form đòi họ tên, ngày sinh, giấy tờ của từng người trong các khối "Hành khách N" giống nhau, không ghi khối nào là ai, và chỉ báo tên không hợp lệ khi đã giữ chỗ ở bước 3 `FACT · R-10, RA-32, RA-48, RA-52` (bên từ chối là hãng hay Vexere chưa biết `ASSUMPTION · I-28`, OQ-PAX-03) gây ra việc phải tự dò khối lệch, sửa nhiều lần hoặc tìm lại chuyến và gõ lại cả 4 khách `FACT · Q-H9, Q-H10, QS-tác giả`, trong khi 50% người vào bước không sang được Tiện ích `FACT · ĐỀ` và cơ cấu khách đã bị chốt từ ô tìm kiếm `FACT · R-06`.

Nhóm tính năng gồm một nền và hai cách điền. Nền (tệp này) làm cho form bước 1 biết mỗi khối là ai, kiểm ngày sinh, tên, số giấy tờ ngay tại ô và hiện "Tên in trên vé". Hai cách điền đưa dữ liệu vào nền đó: quét giấy tờ (`01-quet-giay-to-ai/`) và trợ lý giọng nói (`02-tro-ly-giong-noi-ai/`). Mọi giá trị do AI điền là bản nháp, đi qua cùng bộ kiểm và phải được người dùng xác nhận trước khi sang bước Tiện ích. Đo bằng tỷ lệ người vào bước 1 sang được Tiện ích, kèm ba điều kiện về vé xuất, độ chính xác và lỗi giữ chỗ (xem `## Success Metrics & Guardrails`).

**Phạm vi:** vé máy bay nội địa; bước 1 "Nhập thông tin hành khách" trên app iOS, Android, mobile web và desktop (nền); hai cách điền AI trên app trước
**Độ phức tạp:** Complex
**Persona chính:** Người đặt vé cho cả gia đình

**Định nghĩa dùng trong nhóm tài liệu:**
- **Cách điền:** cách người dùng đưa dữ liệu vào một khối hành khách: gõ, quét giấy tờ, nói. Mỗi cách điền có nút riêng trên màn bước 1.
- **Màn soát:** màn hoặc lượt hội thoại mà cách điền AI dùng để người dùng xem và xác nhận giá trị trước khi giá trị được dùng.

## Sub-features

| # | Tính năng con | Tiền tố | Thư mục | Kênh MVP | Trạng thái |
|---|---|---|---|---|---|
| 00 | Nền: form biết từng khối là ai, kiểm ngay tại ô (C1) | PAX | tệp này | App, mobile web, desktop | Đặc tả trong tệp này |
| 01 | Quét giấy tờ bằng AI, xử lý trong nước (U2): A quét mã QR trên thẻ, B tác tử AI đọc từ ảnh | SCN | `01-quet-giay-to-ai/` | App | PRD, WF, prototype, launching document |
| 02 | Trợ lý giọng nói AI có tính cách (U3): tính cách cấu hình được, mặc định "Tận tình" (M2-13); người dùng chọn giọng nam hoặc nữ | VOI | `02-tro-ly-giong-noi-ai/` | App | PRD, WF, prototype, launching document |

Tính năng con 01 và 02 chỉ bật khi nền 00 đã bật (GBR-PAX-32).

## Discovery Summary

### Nguyên nhân gốc

Điểm = Phạm vi × Nghiêm trọng × Tin cậy × Giải được, do người phân tích chấm `ASSUMPTION`. Trục "gây rời bỏ" của mọi nguyên nhân tối đa ở mức Yếu vì chưa có dữ liệu hành vi (P6).

| # | Nguyên nhân | Bằng chứng | Nhãn | Tin cậy | Giải bởi |
|---|---|---|---|---|---|
| RC-1 | Form không cho biết mỗi khối là ai và cần nhập gì (điểm 54) | R-10, RA-32, RA-48, RA-50, R-08 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Nền |
| RC-3 | Công sức nhập lặp lại tăng theo số khách: 19 ô gõ cho 4 khách, 7 ô cho 1 khách (điểm 54) | R-10, RA-35, RA-37, RA-29 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | 01, 02; nền một phần |
| RC-2 | Kiểm tra chia hai lớp, lớp quyết định chạy muộn ở bước giữ chỗ (điểm 48) | RA-42, RA-44, RA-46, RA-52 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Nền (quy tắc chung) |
| RC-6 | Chuyển từ mobile web sang app làm mất chuyến (điểm 36) | H-06, Q-H3, RA-01 → RA-05 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Ngoài nhóm (C4) |
| RC-5 | Tín hiệu tin cậy, lối hỗ trợ lệch với vé bay (điểm 36) | H-09, H-18, H-10b; M-16, M-17, M-20; RA-34 | FACT (cơ chế) · ASSUMPTION (tác động) | Thấp | Ngoài nhóm (C0) |
| RC-4 | Người đặt thiếu thông tin của người đi cùng (điểm 18) | H-15, chưa có bằng chứng | ASSUMPTION | Thấp | Ngoài nhóm (C3) |

### Vị thế so với lựa chọn khác

| Hành động ERRC | Yếu tố | Liên hệ Pain Anchor |
|---|---|---|
| Eliminate | Hộp "Bạn có thay đổi hành khách ?" sau khi bấm Tiếp tục `FACT · RA-48`; mở bài hướng dẫn tên ngoài app `FACT · RA-30, RA-31`; gõ lại họ tên người liên hệ `FACT · RA-37` | "không ghi khối nào là ai", "tự dò khối lệch" |
| Reduce | Số ô phải gõ với người chọn quét hoặc nói; số lỗi chỉ hiện sau Tiếp tục hoặc ở bước 3 `FACT · RA-42, RA-46, RA-52` | "sửa nhiều lần", "gõ lại cả 4 khách" |
| Raise | Thông tin trên mỗi khối: loại khách, khoảng tuổi, giấy cần; độ sớm của kiểm tra | "các khối giống nhau" |
| Create | Dòng "Tên in trên vé"; nút "Quét giấy tờ"; trợ lý "Nói để điền" có đọc lại | "chỉ báo tên không hợp lệ khi đã giữ chỗ" |

### Phương án đã cân nhắc

Chi tiết từng phương án, ưu, nhược và nguồn lực ở mục 4 của proposal (file `01`, `../01-proposal-tu-discovery-den-delivery.html`). RICE tính trên 1.000 người vào bước 1, mức giữa, là giả định minh hoạ `ASSUMPTION`.

| Phương án | Tác động tới chỉ số chính | Tác động tới guardrail | Chọn / Loại |
|---|---|---|---|
| A. Nền C1 đứng riêng (RICE 22,5) | Giải RC-1 và phần chung của RC-2; không giảm ô gõ | Độ chính xác tốt hơn | Chọn, làm nền |
| B. Gói C1 + quét giấy tờ + giọng nói (RICE 3,9) | Thêm phần giảm gõ của RC-3 | Rủi ro AI đọc, nghe sai; giữ bằng GBR-PAX-19 → GBR-PAX-30, GBR-PAX-35, GBR-PAX-36 | Chọn (→ DL-PAX-01) |
| C. Hành khách đã lưu, bản cải tiến (C2, RICE 2,6) | Giảm gõ cho khách quay lại | Dữ liệu cũ có thể sai | Loại khỏi nhóm, rà pháp lý trước |
| D. Chỉ quét mã QR, không AI (U2b, RICE 2,5) | Giảm gõ cho người có thẻ gắn chip | Chuỗi xác định | Gộp vào 01 làm trường hợp A |
| E. VNeID: lấy thông tin của người đi cùng (U1) | Giảm gõ | Ngày 19/12/2026 trái NĐ 69/2024 Điều 19 khoản 3 `FACT · VN-01` | Để sau: ý tưởng cho giai đoạn chính sách cho phép (M2-10) |

## Success Metrics & Guardrails

| Loại | Chỉ số | Định nghĩa (tử số / mẫu số / cửa sổ) | Baseline | Mục tiêu | Nhãn |
|---|---|---|---|---|---|
| Chính | Tỷ lệ qua bước 1 | Số người dùng có `pax_step_completed` / số người dùng có `pax_step_viewed`; gộp mọi kênh; trong 24 giờ kể từ `pax_step_viewed` đầu tiên | 50% | Tăng có ý nghĩa thống kê; mức tăng nhỏ nhất muốn phát hiện là tham số thí nghiệm, không hứa số | Baseline: FACT · ĐỀ. Đơn vị đếm: ASSUMPTION · Q-D1. Cửa sổ 24 giờ: ASSUMPTION |
| Guardrail (end-to-end) | Tỷ lệ vé xuất | Số người dùng có `ticket_issued` / số người dùng có `pax_step_viewed`; cửa sổ 24 giờ | Chưa có | Không giảm quá δ_vx (kiểm định không kém hơn; δ_vx = 1 điểm %, chốt ở LAUNCH-SCN mục 3) | ASSUMPTION · Q-D7 |
| Guardrail (chất lượng dữ liệu) | (a) % người dùng bị từ chối khi giữ chỗ, tách theo tên, giấy tờ, cơ cấu | Số người dùng có ít nhất một `booking_hold_result` với `result = rejected`, theo `reason` / số người dùng có `booking_hold_result`; đếm theo người dùng đã khử trùng lặp | Chưa có | Không tăng quá biên không kém hơn ở LAUNCH-SCN (0,5 điểm %) | ASSUMPTION · Q-E4, Q-D7 |
| Guardrail (chất lượng dữ liệu) | (b) % hành khách có họ lặp trong ô "Tên đệm và tên" | Số hành khách trong đơn đã giữ chỗ có các từ đầu của ô `Tên đệm và tên` trùng toàn bộ ô `Họ` (điều kiện của GBR-PAX-13) khi chạy lại trên dữ liệu đã gửi, ở cả hai nhóm của TN-1 / số hành khách trong đơn đã giữ chỗ | Chưa có | Không tăng | ASSUMPTION · Q-E4 |
| Guardrail (chất lượng dữ liệu) | (c) % số giấy tờ sai định dạng | Số hành khách có số giấy tờ không qua VR-PAX-07, VR-PAX-08 khi chạy lại trên dữ liệu đã gửi / số hành khách đã gửi | Chưa có | Không tăng | ASSUMPTION · Q-E4 |
| Theo dõi | Số lần sửa tên trên 1.000 vé tới ngày bay | Từ hệ thống CSKH, vận hành | Chưa có | Theo dõi | ASSUMPTION |

Chỉ số riêng của từng cách điền nằm ở PRD con. Thiết kế thí nghiệm, MDE và cỡ mẫu: thí nghiệm TN-1 cho nền và TN-2 cho quét giấy tờ ở `01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md`; TN-3 cho trợ lý giọng nói ở `02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md`: ba nhánh (không trợ lý, trợ lý trung tính, trợ lý tận tình); so có và không có trợ lý trước, so hai bộ tính cách sau.

## Critical Assumptions

| # | Loại | Giả định | Trạng thái | Kiểm chứng bằng |
|---|---|---|---|---|
| CA-PAX-01 ⚑ | Value | Chúng tôi giả định rằng một phần đáng kể người rời bước 1 rời trong lúc điền đơn nhiều khách hoặc sau hộp lệch, lỗi đỏ (kịch bản K2, K3), không phải trước khi chạm ô nào (K1). | Chưa kiểm chứng | Event micro-funnel trong 4 tuần baseline (`LAUNCH-SCN-quet-giay-to-ai.md`, mục 3) |
| CA-PAX-02 | Chất lượng dữ liệu | Chúng tôi giả định rằng kiểm tại ô và cảnh báo mềm làm giảm lỗi giữ chỗ mà không làm tỷ lệ qua bước 1 giảm, và tỷ lệ vé xuất không kém quá δ_vx. | Chưa kiểm chứng | TN-1 (A/B nền), đọc ba chỉ số cùng lúc |
| CA-PAX-03 | Khả thi kỹ thuật | Chúng tôi giả định rằng quy tắc tên và số giấy tờ ở GBR-PAX-11 → GBR-PAX-13, VR-PAX-07, VR-PAX-08 không chặn nhầm hay cảnh báo nhầm phần lớn tên, số hợp lệ. | Chưa kiểm chứng | Chạy quy tắc trên tên, số của vé đã xuất trước khi bật |
| CA-PAX-04 | Growth | Chúng tôi giả định rằng đơn từ 2 khách hoặc đặt hộ chiếm phần đáng kể số người vào bước 1. | Chưa kiểm chứng (A-05) | Phân bố số khách mỗi đơn, theo kênh, tuần đầu |

⚑ = giả định nguy hiểm nhất của nền; nếu sai, cả nhóm tính năng mất lý do. Giả định nguy hiểm nhất của từng cách điền ở PRD con (CA-SCN-01, CA-VOI-01).

## User Personas

### Người đặt vé cho cả gia đình

- **Vai trò:** người đặt và trả tiền cho cả nhà, có thể đi cùng hoặc không.
- **Việc cần làm (JTBD):** chức năng: điền đúng thông tin của 2 đến 4 người trong một lần, không bị trả về tìm lại chuyến · cảm xúc cá nhân: không lo vé sai tên của bố mẹ, con nhỏ.
- **Tần suất:** vài lần mỗi năm, dồn vào hè, Tết, dịp về quê.
- **Bối cảnh:** điện thoại, app hoặc mobile web; giấy tờ của người nhà có thể không ở trong tay.
- **Nguồn:** phân khúc S-B1 `ASSUMPTION · M1-2`; cơ chế gãy quan sát trên luồng 2 người lớn, 1 trẻ em, 1 em bé `FACT · RA-32, RA-48, RA-52`.

### Người đặt hộ

- **Vai trò:** đặt vé cho người khác, không đi chuyến đó (con đặt cho bố mẹ, đặt cho đồng nghiệp).
- **Việc cần làm (JTBD):** chức năng: nhập thông tin của người đi mà mình không nắm sẵn, rồi gửi vé cho họ.
- **Tần suất:** chưa có số liệu.
- **Bối cảnh:** điện thoại; thông tin của người đi nhận qua tin nhắn, ảnh hoặc cuộc gọi `ASSUMPTION`.
- **Nguồn:** phân khúc S-B2 `ASSUMPTION · M1-2`; form hiện không có lựa chọn "người liên hệ là hành khách" `FACT · RA-37`.

### Người tự đặt một vé

- **Vai trò:** đặt cho chính mình, công tác hoặc về quê.
- **Việc cần làm (JTBD):** chức năng: xong bước 1 với 7 ô gõ `FACT · R-10` mà không bị từ chối tên ở bước sau.
- **Tần suất:** chưa có số liệu.
- **Bối cảnh:** điện thoại hoặc desktop; giấy tờ của mình thường ở trong tay `ASSUMPTION`.
- **Nguồn:** phân khúc S-A `ASSUMPTION`.

## User Stories

### Nhóm A — Người đặt cho cả gia đình biết ngay mỗi khối là ai và cần gì

**US-PAX-01**: Là một người đặt vé cho cả gia đình, tôi muốn biết mỗi khối là người lớn, trẻ em hay em bé, để điền đúng người vào đúng khối ngay lần đầu.

**US-PAX-02**: Là một người đặt vé cho cả gia đình, tôi muốn được báo ngay khi ngày sinh không khớp loại khách của khối, để sửa trước khi bấm Tiếp tục.

**US-PAX-03**: Là một người đặt vé cho cả gia đình, tôi muốn biết trẻ em cần số giấy tờ nào, để không phải dừng lại tìm hiểu.

### Nhóm B — Người đặt thấy tên sẽ in trên vé trước khi giữ chỗ

**US-PAX-04**: Là một người đặt hộ, tôi muốn thấy tên sẽ in trên vé của từng người, để phát hiện tên sai trước khi giữ chỗ.

**US-PAX-05**: Là một người đặt vé cho cả gia đình, tôi muốn được nhắc khi tên có dấu hiệu gõ nhầm, để tránh bị hãng từ chối hoặc mất phí sửa tên.

### Nhóm C — Người đặt không gõ lại điều đã nhập

**US-PAX-06**: Là một người tự đặt một vé, tôi muốn dùng thông tin của mình làm người liên hệ, để không gõ lại họ tên.

**US-PAX-07**: Là một người đặt vé cho cả gia đình, tôi muốn thấy khối nào đã xong, khối nào chưa, để không phải cuộn dò lại cả form.

### Nhóm D — Thông tin do AI điền chỉ được dùng sau khi người dùng đã xem

**US-PAX-08**: Là một người đặt vé cho cả gia đình, tôi muốn xem lại mọi thông tin do AI điền trước khi đi tiếp, để vé không sai vì AI đọc hay nghe nhầm.

**US-PAX-09**: Là một người đặt hộ, tôi muốn biết ảnh giấy tờ và giọng nói của tôi không bị lưu lại, để yên tâm dùng cách điền bằng AI.

## Business Rules

### Nhóm A — Mỗi khối hành khách ghi loại khách theo cơ cấu đã chọn khi tìm chuyến

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-01 | Số và thứ tự khối | Hệ thống tạo số khối bằng tổng số khách đã chọn khi tìm chuyến, xếp người lớn trước, rồi trẻ em, rồi em bé. |
| GBR-PAX-02 | Tiêu đề khối | Tiêu đề mỗi khối là `pax.title.block`: số thứ tự, loại khách và khoảng tuổi lấy từ tham số `ageBands` của hãng khai thác chặng đầu. |
| GBR-PAX-03 | Em bé đi cùng | Mỗi khối em bé gắn với một khối người lớn và hiện `pax.infant.with`; mặc định em bé thứ n gắn với người lớn thứ n. |
| GBR-PAX-04 | Đổi người lớn đi cùng | Người dùng đổi người lớn đi cùng của khối em bé trong danh sách các người lớn chưa gắn em bé nào. |
| GBR-PAX-05 | Một thứ tự cho mọi nơi | Hộp xác nhận cuối bước 1, màn soát của mỗi cách điền và dữ liệu gửi giữ chỗ dùng thứ tự khối của GBR-PAX-01. |

### Nhóm B — Ngày sinh được kiểm với loại khách của khối ngay khi người dùng rời ô

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-06 | Ngày tính tuổi | Hệ thống tính tuổi của hành khách tại ngày khởi hành của chặng đầu tiên trong đơn. Em bé trong đơn khứ hồi: chờ OQ-PAX-01 (Vietnam Airlines tính tuổi em bé theo ngày khởi hành từng chặng `FACT · REG-10`). |
| GBR-PAX-07 | Kiểm khi rời ô | Khi ô `Ngày sinh` mất focus và qua VR-PAX-03, VR-PAX-04, hệ thống so tuổi với khoảng tuổi của khối theo VR-PAX-05. |
| GBR-PAX-08 | Chặn khi lệch | Nút `Tiếp tục` không chuyển sang Tiện ích khi còn khối không qua VR-PAX-05; hệ thống cuộn tới khối lệch đầu tiên. |
| GBR-PAX-09 | Gỡ hộp lệch cơ cấu | Hệ thống gỡ hộp "Bạn có thay đổi hành khách ?" khỏi bước 1 khi cờ `flag_pax_c1` bật. |

### Nhóm C — Họ tên được chuẩn hoá về chữ in hoa không dấu và hiện thành dòng "Tên in trên vé"

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-10 | Chuẩn hoá tên | Hệ thống chuyển giá trị ô `Họ` và ô `Tên đệm và tên` sang chữ in hoa, bỏ dấu, đổi Đ và đ thành D, gộp khoảng trắng liền nhau; kết quả là giá trị gửi giữ chỗ. |
| GBR-PAX-11 | Tên in trên vé | Khi ít nhất một ô tên có giá trị, hệ thống hiện `pax.label.ticketName` dưới hai ô tên với giá trị đã chuẩn hoá, cập nhật sau mỗi ký tự; khi cả hai ô trống thì không hiện dòng này. |
| GBR-PAX-12 | Cảnh báo tên quá ngắn | Khi một ô tên sau chuẩn hoá có ít nhất 1 chữ cái và ít hơn `nameMinLetters` chữ cái, hệ thống hiện `pax.warn.nameOneChar` dưới ô đó và vẫn cho bấm `Tiếp tục`. |
| GBR-PAX-13 | Cảnh báo họ lặp | Khi các từ đầu của ô `Tên đệm và tên` trùng toàn bộ ô `Họ`, hệ thống hiện `pax.warn.surnameRepeated` và vẫn cho bấm `Tiếp tục`. |
| GBR-PAX-14 | Cảnh báo ký tự lạ | Khi tên sau chuẩn hoá có ít nhất 1 chữ cái và còn ký tự ngoài A–Z và khoảng trắng, hệ thống hiện `pax.warn.nonLatin` kèm các ký tự đó và vẫn cho bấm `Tiếp tục`. |

### Nhóm D — Ô giấy tờ đổi nhãn theo loại khách và chỉ kiểm định dạng

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-15 | Nhãn ô giấy tờ | Khối người lớn dùng nhãn `pax.label.docAdult`; khối trẻ em và em bé dùng nhãn `pax.label.docChild` kèm gợi ý `pax.hint.docChild`. |
| GBR-PAX-16 | Kiểm định dạng | Hệ thống kiểm số giấy tờ theo VR-PAX-06 → VR-PAX-08 và chỉ theo các VR đó (→ DL-PAX-02). |

### Nhóm E — Người liên hệ và khối đã xong không bắt người dùng làm lại

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-17 | Liên hệ là hành khách 1 | Ô chọn `pax.label.contactIsPax1` mặc định không chọn; khi chọn, ô `Họ và tên` của người liên hệ lấy tên đã chuẩn hoá của khối 1 và đổi theo khối 1 cho tới khi bỏ chọn. |
| GBR-PAX-18 | Gấp khối đã xong | Khi focus rời một khối có đủ trường bắt buộc, không lỗi VR, không cảnh báo và không trường `confirmed = false`, hệ thống gấp khối thành dòng `pax.summary.collapsed`. |
| GBR-PAX-34 | Xác nhận của tên liên hệ chép | Tên chép theo GBR-PAX-17 mang `confirmed = true` khi hai ô tên của khối 1 đều `confirmed = true`, mang `confirmed = false` trong trường hợp còn lại, và tự chuyển `true` khi khối 1 được xác nhận (→ DL-PAX-06). |
| GBR-PAX-37 | Bỏ chọn liên hệ | Khi người dùng bỏ chọn `pax.label.contactIsPax1`, ô `Họ và tên` của liên hệ giữ giá trị và `confirmed` đang có, không còn đổi theo khối 1 (→ DL-PAX-08). |

### Nhóm F — Mọi giá trị do AI điền là bản nháp cho tới khi người dùng xác nhận

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-19 | Nguồn của trường | Hệ thống ghi `fieldSource` cho từng trường của khối hành khách, và của khối liên hệ khi cách điền AI điền khối này: `typed`, `scan_qr`, `scan_image` hoặc `voice`. GBR-PAX-20, GBR-PAX-21 áp cho cùng các trường đó. |
| GBR-PAX-20 | Trạng thái xác nhận | Trường được cách điền AI điền mang `confirmed = false`; trường chuyển `confirmed = true` khi người dùng xác nhận ở màn soát của cách điền đó hoặc sửa tay trường đó. |
| GBR-PAX-21 | Chặn khi chưa xác nhận | Nút `Tiếp tục` không chuyển sang Tiện ích khi còn trường `confirmed = false`; hệ thống cuộn tới trường đó và hiện `pax.error.unconfirmed` (khối hành khách) hoặc `pax.error.unconfirmedContact` (khối liên hệ). |
| GBR-PAX-22 | Cùng một bộ kiểm | Giá trị do cách điền AI đưa vào đi qua nhóm B, C, D và VR-PAX-01 → VR-PAX-09 như giá trị gõ tay, ngay khi vào khối. |
| GBR-PAX-23 | Chỉ ghi vào trường trống | Cách điền AI chỉ ghi vào trường đang trống của khối. Trường đã có giá trị, do người dùng gõ hay do AI điền, chỉ đổi theo GBR-PAX-35 (→ DL-PAX-06). |
| GBR-PAX-24 | Để trống khi không chắc | Trường mà cách điền AI trả về không có giá trị được giữ trống trong khối, kèm `pax.hint.fillManually`. |
| GBR-PAX-35 | Đổi giá trị có sẵn | Ngoài sửa tay (GBR-PAX-20), trường đã có giá trị chỉ đổi theo ba đường: `pax.action.replace` ở màn soát, bỏ giá trị ở màn soát mở lại (BR-SCN-42), nói lại cho trợ lý (GBR-PAX-36). Giá trị mới mang `confirmed = false` theo GBR-PAX-20 (→ DL-PAX-07). |
| GBR-PAX-36 | Nói lại cho trợ lý | Đường nói lại của GBR-PAX-35 gồm lời bảo trợ lý sửa, nói lại (BR-VOI-22, BR-VOI-29, BR-VOI-49, BR-VOI-50, BR-VOI-52, BR-VOI-63) và câu trả lời khi trợ lý hỏi lại sau lỗi kiểm tra hoặc hỏi đánh vần (BR-VOI-15, BR-VOI-16, BR-VOI-17). |
| GBR-PAX-38 | Nguồn gốc của giá trị thay | Khi giá trị của một trường bị thay qua `pax.action.replace` hoặc nói lại cho trợ lý (GBR-PAX-35, GBR-PAX-36), hệ thống đặt `originalSource` của trường bằng `fieldSource` của giá trị mới (→ DL-PAX-09). |

### Nhóm G — Ảnh và âm thanh chỉ tồn tại trong lúc xử lý và chỉ được xử lý tại Việt Nam

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-25 | Đồng ý trước lần dùng đầu | Trước lần dùng đầu của mỗi cách điền AI trên một thiết bị, hệ thống hiện màn đồng ý của cách điền đó với ô chọn mặc định không chọn; nút bắt đầu chỉ hoạt động khi ô đã chọn. |
| GBR-PAX-26 | Ghi nhận đồng ý | Hệ thống lưu `consentRecord` trên máy chủ Vexere, gồm cách điền (`scan_qr`, `scan_image` hoặc `voice`), phiên bản văn bản đồng ý, thời điểm, mã thiết bị và mã tài khoản khi người dùng đã đăng nhập; máy mất mạng thì gửi lên khi có mạng; đổi phiên bản văn bản thì hỏi lại. |
| GBR-PAX-27 | Nơi xử lý | Mọi bước xử lý ảnh, âm thanh và chữ chép từ âm thanh chạy trên thiết bị hoặc trên máy chủ đặt tại Việt Nam, thuộc danh sách máy chủ pháp chế đã duyệt. |
| GBR-PAX-28 | Xoá ngay | Ảnh, khung hình và âm thanh bị xoá khỏi thiết bị và máy chủ ngay khi bước đọc hoặc nhận dạng trả kết quả, thất bại, hoặc người dùng huỷ. Ảnh gốc trong thư viện của người dùng giữ nguyên. |
| GBR-PAX-29 | Chỉ giữ trường cần | Từ kết quả đọc hoặc nghe, hệ thống chỉ giữ họ, tên đệm và tên, ngày sinh, giới tính, số giấy tờ của hành khách; với khối liên hệ do trợ lý giọng nói hỏi, giữ thêm họ tên, số điện thoại, email của người liên hệ. Mọi trường khác bị bỏ khi tách trường. |
| GBR-PAX-30 | Event không chứa dữ liệu cá nhân | Event phân tích chỉ ghi mã rule, tên trường, nguồn trường và kết quả; không ghi giá trị họ tên, ngày sinh, số giấy tờ. |

### Nhóm H — Mỗi phần của nhóm tính năng bật tắt bằng cờ riêng

| # | Quy tắc | Mô tả |
|---|---|---|
| GBR-PAX-31 | Cờ của nền | Khi `flag_pax_c1` tắt, bước 1 dùng form hiện tại và GBR-PAX-01 → GBR-PAX-24, GBR-PAX-34 → GBR-PAX-38 không áp dụng. |
| GBR-PAX-32 | Cờ của cách điền | Nút của cách điền quét giấy tờ hiện khi `flag_pax_c1` và `flag_pax_scan` cùng bật; trường hợp đọc từ ảnh chỉ có thêm khi `flag_pax_scan_image` cũng bật. Nút trợ lý giọng nói hiện khi `flag_pax_c1` và `flag_pax_voice` cùng bật. |
| GBR-PAX-33 | Tắt cờ giữ dữ liệu | Khi một cờ cách điền bị tắt, dữ liệu đã điền vào khối trong phiên vẫn giữ nguyên giá trị, `fieldSource` và `confirmed`. |

## Acceptance Criteria

> **Bối cảnh chung:** chuyến HAN → SGN, khởi hành 07/01/2027, Vietjet, một chiều. Cơ cấu đã chọn khi tìm chuyến: 2 người lớn, 1 trẻ em, 1 em bé. `ageBands` của hãng: người lớn từ 12 tuổi; trẻ em từ 2 đến dưới 12 tuổi; em bé từ 14 ngày đến dưới 2 tuổi. Hành khách giả: HK1 NGUYỄN VĂN MẪU, 12/03/1988, Nam, 001099000000 · HK2 TRẦN THỊ MẪU, 05/08/1990, Nữ, 001190000000 · HK3 NGUYỄN MINH MẪU, 02/05/2018, Nam, 001218000000 · HK4 NGUYỄN AN MẪU, 10/10/2025, Nữ, 001225000000. Cờ `flag_pax_c1` bật, trừ khi AC ghi khác.

### Nhóm A — Mỗi khối ghi loại khách theo cơ cấu đã chọn

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-01 | Bối cảnh chung | Người dùng vào bước 1 | Bốn khối theo thứ tự: "Hành khách 1 · Người lớn từ 12 tuổi", "Hành khách 2 · Người lớn từ 12 tuổi", "Hành khách 3 · Trẻ em 2–11 tuổi", "Hành khách 4 · Em bé dưới 2 tuổi" (GBR-PAX-01, GBR-PAX-02, US-PAX-01) |
| AC-PAX-02 | Bối cảnh chung | Người dùng nhìn khối 4 | Khối 4 hiện "đi cùng Hành khách 1" (GBR-PAX-03) |
| AC-PAX-03 | Đơn 2 người lớn, 1 em bé; khối 3 đi cùng Hành khách 1 | Người dùng mở danh sách người lớn đi cùng của khối 3 và chọn Hành khách 2 | Khối 3 hiện "đi cùng Hành khách 2" (GBR-PAX-04) |
| AC-PAX-04 | Đơn 2 người lớn, 2 em bé; khối 3 đi cùng Hành khách 1, khối 4 đi cùng Hành khách 2 | Người dùng mở danh sách người lớn đi cùng của khối 4 | Danh sách chỉ có Hành khách 2; Hành khách 1 không chọn được (GBR-PAX-04) |
| AC-PAX-05 | Bốn khối đã điền đúng dữ liệu của Bối cảnh chung | Người dùng bấm `Tiếp tục` | Hộp xác nhận liệt kê HK1, HK2, HK3, HK4 theo đúng thứ tự khối; dữ liệu gửi giữ chỗ có cùng thứ tự (GBR-PAX-05) |

### Nhóm B — Ngày sinh lệch loại khách được báo ngay tại khối và chặn đi tiếp

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-06 | Khối 3 (trẻ em) | Người dùng nhập 02/05/2012 vào `Ngày sinh` rồi rời ô | Dưới ô hiện `pax.error.ageMismatch` với tuổi 14 và loại "Trẻ em 2–11 tuổi" (GBR-PAX-06, GBR-PAX-07, VR-PAX-05, US-PAX-02) |
| AC-PAX-07 | Khối 3 (trẻ em) | Người dùng nhập 02/05/2018 rồi rời ô | Không có lỗi dưới ô (GBR-PAX-07, VR-PAX-05) |
| AC-PAX-08 | Khối 4 (em bé) | Người dùng nhập 08/01/2025 rồi rời ô | Không có lỗi: em bé 1 tuổi 364 ngày tại 07/01/2027 (GBR-PAX-06, VR-PAX-05) |
| AC-PAX-09 | Khối 4 (em bé) | Người dùng nhập 07/01/2025 rồi rời ô | Hiện `pax.error.ageMismatch` với tuổi 2 (GBR-PAX-06, VR-PAX-05) |
| AC-PAX-10 | Khối 4 (em bé) | Người dùng nhập 01/01/2027 rồi rời ô | Hiện `pax.error.ageMismatch`: em bé 6 ngày tuổi, dưới 14 ngày (VR-PAX-05) |
| AC-PAX-11 | Khối 3 đang có lỗi của AC-PAX-06 | Người dùng bấm `Tiếp tục` | Màn ở lại bước 1, cuộn tới khối 3; không hiện hộp "Bạn có thay đổi hành khách ?" (GBR-PAX-08, GBR-PAX-09) |
| AC-PAX-12 | Cờ `flag_pax_c1` tắt; khối 3 nhập 02/05/2012 | Người dùng bấm `Tiếp tục` | Hộp "Bạn có thay đổi hành khách ?" hiện như form hiện tại (GBR-PAX-09, GBR-PAX-31) |
| AC-PAX-13 | Khối 1 | Người dùng nhập 31/02/1990 rồi rời ô | Hiện `pax.error.dobFormat` (VR-PAX-03) |
| AC-PAX-14 | Khối 1; ngày hiện tại 19/12/2026 | Người dùng nhập 20/12/2026 rồi rời ô | Hiện `pax.error.dobFuture` (VR-PAX-04) |

### Nhóm C — Tên được chuẩn hoá, hiện thành "Tên in trên vé" và được cảnh báo khi có dấu hiệu gõ nhầm

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-15 | Khối 1 trống | Người dùng gõ "Nguyễn" vào `Họ` và "Văn Mẫu" vào `Tên đệm và tên` | Dòng "Tên in trên vé: NGUYEN / VAN MAU" hiện dưới hai ô và đổi theo từng ký tự (GBR-PAX-10, GBR-PAX-11, US-PAX-04) |
| AC-PAX-16 | Khối 2 trống | Người dùng gõ "Đặng" vào `Họ` | Dòng "Tên in trên vé" bắt đầu bằng "DANG /" (GBR-PAX-10) |
| AC-PAX-17 | Khối 4; các trường khác hợp lệ; `nameMinLetters` = 2 | Người dùng gõ "A" vào `Tên đệm và tên` rồi rời ô | Hiện `pax.warn.nameOneChar`; bấm `Tiếp tục` vẫn sang hộp xác nhận (GBR-PAX-12, US-PAX-05) |
| AC-PAX-18 | Khối 1; `Họ` là NGUYEN | Người dùng gõ "Nguyen Van Mau" vào `Tên đệm và tên` rồi rời ô | Hiện `pax.warn.surnameRepeated` với họ NGUYEN; `Tiếp tục` vẫn dùng được (GBR-PAX-13) |
| AC-PAX-19 | Khối 1; `Họ` là NGUYEN | Người dùng gõ "Van Nguyen" vào `Tên đệm và tên` rồi rời ô | Không hiện `pax.warn.surnameRepeated` (GBR-PAX-13) |
| AC-PAX-20 | Khối 1 | Người dùng gõ "Van Mau2" vào `Tên đệm và tên` rồi rời ô | Hiện `pax.warn.nonLatin` kèm ký tự "2"; `Tiếp tục` vẫn dùng được (GBR-PAX-14) |
| AC-PAX-21 | Khối 1 | Người dùng để trống `Họ` và bấm `Tiếp tục` | Hiện `pax.error.required` cho ô Họ; màn ở lại bước 1 (VR-PAX-01) |
| AC-PAX-22 | Khối 1 | Người dùng để trống `Tên đệm và tên` và bấm `Tiếp tục` | Hiện `pax.error.required` cho ô Tên đệm và tên (VR-PAX-02) |
| AC-PAX-54 | Khối 1 | Người dùng gõ "123" vào `Họ` và bấm `Tiếp tục` | Hiện `pax.error.nameNoLetter` "Họ phải có ít nhất 1 chữ cái A–Z.", không hiện `pax.warn.nonLatin`; màn ở lại bước 1 (VR-PAX-01, GBR-PAX-14) |
| AC-PAX-58 | Khối 4; các trường khác hợp lệ; `nameMinLetters` = 2 | Người dùng gõ "An" vào `Tên đệm và tên` rồi rời ô | Không hiện `pax.warn.nameOneChar` (GBR-PAX-12) |

### Nhóm D — Ô giấy tờ đổi nhãn theo loại khách và chỉ kiểm định dạng

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-23 | Bối cảnh chung | Người dùng nhìn ô giấy tờ của khối 1 và khối 3 | Khối 1 có nhãn `pax.label.docAdult`; khối 3 có nhãn `pax.label.docChild` và gợi ý `pax.hint.docChild` (GBR-PAX-15, US-PAX-03) |
| AC-PAX-24 | Khối 1 | Người dùng để trống ô giấy tờ và bấm `Tiếp tục` | Hiện `pax.error.required` cho ô giấy tờ (VR-PAX-06) |
| AC-PAX-25 | Khối 1 | Người dùng nhập 00109900000 (11 chữ số) rồi rời ô | Hiện `pax.error.docDigits` (GBR-PAX-16, VR-PAX-07) |
| AC-PAX-26 | Khối 1 | Người dùng nhập 001099000000 rồi rời ô | Không có lỗi; hệ thống không so số với năm sinh hay giới tính (GBR-PAX-16, VR-PAX-07) |
| AC-PAX-27 | Khối 2 | Người dùng nhập "B 0000000" rồi rời ô | Hiện `pax.error.docChars` (VR-PAX-08) |
| AC-PAX-28 | Khối 2 | Người dùng nhập "B0000000" rồi rời ô | Không có lỗi (VR-PAX-08) |
| AC-PAX-29 | Khối 1 chưa chọn giới tính | Người dùng bấm `Tiếp tục` | Hiện `pax.error.genderRequired` (VR-PAX-09) |

### Nhóm E — Người liên hệ lấy từ hành khách 1 khi được chọn, mang trạng thái xác nhận của khối 1, và khối đã xong tự gấp

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-30 | Người dùng vào bước 1 | Người dùng nhìn khối liên hệ | Ô `pax.label.contactIsPax1` ở trạng thái không chọn (GBR-PAX-17) |
| AC-PAX-31 | Khối 1 có NGUYEN / VAN MAU | Người dùng chọn `pax.label.contactIsPax1`, rồi sửa `Tên đệm và tên` của khối 1 thành "Van Mau B" | Ô `Họ và tên` của liên hệ là "NGUYEN VAN MAU", rồi đổi thành "NGUYEN VAN MAU B" (GBR-PAX-17, US-PAX-06) |
| AC-PAX-32 | Như AC-PAX-31, ô đang chọn | Người dùng bỏ chọn | Ô `Họ và tên` của liên hệ giữ "NGUYEN VAN MAU B" và sửa tay được; sửa khối 1 không còn đổi ô này (GBR-PAX-17) |
| AC-PAX-33 | Khối 1 đủ trường, không lỗi, không cảnh báo | Người dùng chạm vào ô Họ của khối 2 | Khối 1 gấp thành dòng `pax.summary.collapsed` (GBR-PAX-18, US-PAX-07) |
| AC-PAX-34 | Khối 3 có lỗi của AC-PAX-06 | Người dùng chạm vào ô Họ của khối 4 | Khối 3 không gấp (GBR-PAX-18) |
| AC-PAX-55 | Khối 1 có NGUYEN / VAN MAU do một cách điền AI điền, hai ô tên `confirmed = true` | Người dùng chọn `pax.label.contactIsPax1` | Ô `Họ và tên` của liên hệ là "NGUYEN VAN MAU", `confirmed = true` (GBR-PAX-34) |
| AC-PAX-56 | Khối 1 có NGUYEN / VAN MAU do một cách điền AI điền, hai ô tên `confirmed = false` | Người dùng chọn `pax.label.contactIsPax1` | Ô `Họ và tên` của liên hệ là "NGUYEN VAN MAU", `confirmed = false` (GBR-PAX-34); ô có nhãn `pax.badge.unconfirmed` (UI/UX Notes) |
| AC-PAX-57 | Như AC-PAX-56, ô đang chọn | Người dùng xác nhận khối 1 ở màn soát của cách điền | Hai ô tên của khối 1 và ô `Họ và tên` của liên hệ chuyển `confirmed = true` (GBR-PAX-34, GBR-PAX-20) |
| AC-PAX-60 | Như AC-PAX-56, ô đang chọn | Người dùng bỏ chọn `pax.label.contactIsPax1`, xác nhận khối 1 ở màn soát của cách điền, rồi bấm `Tiếp tục` | Hai ô tên của khối 1 `confirmed = true`; ô `Họ và tên` của liên hệ giữ "NGUYEN VAN MAU", `confirmed = false`; màn ở lại bước 1, cuộn tới khối liên hệ, hiện `pax.error.unconfirmedContact` (GBR-PAX-37, GBR-PAX-21) |
| AC-PAX-61 | Như AC-PAX-60, trước khi bấm `Tiếp tục` | Người dùng sửa tay ô `Họ và tên` của liên hệ thành "NGUYEN VAN MAU B" | Ô `Họ và tên` của liên hệ `confirmed = true`; `Tiếp tục` không còn bị giữ vì khối liên hệ (GBR-PAX-20, GBR-PAX-21) |

### Nhóm F — Giá trị do AI điền được kiểm như giá trị gõ tay và phải được xác nhận

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-35 | Khối 1 trống; cờ quét bật | Một cách điền AI điền khối 1 | Mỗi trường được điền có `fieldSource` đúng cách điền, `confirmed = false` (GBR-PAX-19, GBR-PAX-20, US-PAX-08); ô có nhãn `pax.badge.unconfirmed` (UI/UX Notes) |
| AC-PAX-36 | Như AC-PAX-35 | Người dùng xác nhận ở màn soát của cách điền | Các trường chuyển `confirmed = true` (GBR-PAX-20); nhãn `pax.badge.unconfirmed` mất (UI/UX Notes) |
| AC-PAX-37 | Khối 1 có trường `confirmed = false` | Người dùng sửa tay ô `Ngày sinh` của khối 1 | Ô `Ngày sinh` chuyển `confirmed = true`, `fieldSource = typed`; các trường còn lại giữ `confirmed = false` (GBR-PAX-19, GBR-PAX-20) |
| AC-PAX-38 | Khối 1 có trường `confirmed = false`; mọi trường khác hợp lệ | Người dùng bấm `Tiếp tục` | Màn ở lại bước 1, cuộn tới trường đó, hiện `pax.error.unconfirmed` (GBR-PAX-21, US-PAX-08) |
| AC-PAX-39 | Khối 3 (trẻ em) trống | Cách điền AI đưa ngày sinh 02/05/2012 vào khối 3 | Hiện `pax.error.ageMismatch` ngay khi giá trị vào khối, như AC-PAX-06 (GBR-PAX-22) |
| AC-PAX-40 | Khối 1 có `Họ` NGUYEN do người dùng gõ | Cách điền AI trả `Họ` TRAN cho khối 1 | Ô `Họ` giữ NGUYEN; màn soát hiện giá trị TRAN kèm `pax.action.replace` (GBR-PAX-23, GBR-PAX-35) |
| AC-PAX-41 | Như AC-PAX-40 | Người dùng chọn `pax.action.replace` rồi xác nhận | Ô `Họ` thành TRAN, `fieldSource` của cách điền, `confirmed = true` (GBR-PAX-35, GBR-PAX-20) |
| AC-PAX-42 | Khối 1 trống | Cách điền AI trả kết quả không có ngày sinh | Ô `Ngày sinh` trống, kèm `pax.hint.fillManually` (GBR-PAX-24) |
| AC-PAX-59 | Khối 1 có `Họ` TRAN do một cách điền AI điền, `confirmed = false` | Cách điền AI trả `Họ` NGUYEN cho khối 1 | Ô `Họ` giữ TRAN, `confirmed = false`; màn soát hiện giá trị NGUYEN kèm `pax.action.replace` (GBR-PAX-23, GBR-PAX-35) |
| AC-PAX-62 | Khối 1 có `Họ` NGUYEN do người dùng gõ (`originalSource = typed`); quét mã QR trả `Họ` TRAN cho khối 1 | Người dùng chọn `pax.action.replace` rồi xác nhận | Ô `Họ` thành TRAN, `fieldSource = scan_qr`, `originalSource = scan_qr`, `confirmed = true`; `pax_field_confirmed` của ô mang `originalSource = scan_qr` (GBR-PAX-35, GBR-PAX-20, GBR-PAX-38) |
| AC-PAX-63 | Khối 1 có đủ năm trường do quét ảnh, `Họ` là TRAN (`originalSource = scan_image`), `confirmed = true`; phiên nói của trợ lý giọng nói đang mở | Người dùng chạm khối 1 ở dải tiến độ của trợ lý (BR-VOI-49, PRD-VOI) rồi chỉ nói họ "Nguyễn" | Ô `Họ` thành NGUYEN, `fieldSource = voice`, `originalSource = voice`, `confirmed = false`; bốn trường còn lại giữ giá trị và `originalSource = scan_image` (GBR-PAX-35, GBR-PAX-36, GBR-PAX-38) |

### Nhóm G — Ảnh và âm thanh không ở lại sau khi xử lý

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-43 | Thiết bị chưa có `consentRecord` cho cách điền này | Người dùng bấm nút của cách điền | Màn đồng ý hiện, ô chọn không chọn, nút bắt đầu không hoạt động (GBR-PAX-25, US-PAX-09) |
| AC-PAX-44 | Như AC-PAX-43 | Người dùng chọn ô đồng ý và bấm nút bắt đầu | Hệ thống lưu `consentRecord` và mở cách điền (GBR-PAX-25, GBR-PAX-26) |
| AC-PAX-45 | Thiết bị có `consentRecord` phiên bản 1; văn bản đồng ý đổi sang phiên bản 2 | Người dùng bấm nút của cách điền | Màn đồng ý hiện lại (GBR-PAX-26) |
| AC-PAX-46 | QC ghi log mạng trong một lượt quét và một lượt nói | QC đối chiếu địa chỉ máy chủ của mọi yêu cầu có ảnh, âm thanh hoặc chữ chép | Mọi địa chỉ thuộc danh sách máy chủ đặt tại Việt Nam đã duyệt (GBR-PAX-27) |
| AC-PAX-64 | Một lượt điền bằng AI đã có đồng ý; thiết bị đó sau đó xoá dữ liệu app hoặc mất mạng lúc đồng ý | QC đối chiếu `consentRecord` trên máy chủ Vexere với lượt điền | Bản ghi `consentRecord` của lượt đó có trên máy chủ (gửi lại khi có mạng) với cách điền, phiên bản văn bản, thời điểm, mã thiết bị (GBR-PAX-26) |
| AC-PAX-47 | Một lượt quét thành công, một lượt quét bị huỷ, một lượt nói thất bại | QC kiểm thư mục tạm của app và kho lưu trên máy chủ sau mỗi lượt | Không còn tệp ảnh, khung hình hay âm thanh của lượt đó (GBR-PAX-28, US-PAX-09) |
| AC-PAX-48 | Kết quả đọc có nơi cư trú, ngày cấp, số CMND cũ | Hệ thống tách trường | Dữ liệu của hành khách chỉ có họ, tên đệm và tên, ngày sinh, giới tính, số giấy tờ (GBR-PAX-29) |
| AC-PAX-49 | Một lượt điền bằng AI có cảnh báo GBR-PAX-12 | QC đọc các event của lượt đó | Event có mã rule, tên trường, nguồn trường; không có giá trị họ tên, ngày sinh, số giấy tờ (GBR-PAX-30) |

### Nhóm H — Cờ quyết định phần nào hiện

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-PAX-50 | `flag_pax_c1` tắt | Người dùng vào bước 1 | Form hiện tại: khối "Hành khách N" không ghi loại khách, không có dòng "Tên in trên vé" (GBR-PAX-31) |
| AC-PAX-51 | `flag_pax_c1` tắt, `flag_pax_scan` bật | Người dùng vào bước 1 | Không có nút quét giấy tờ (GBR-PAX-32) |
| AC-PAX-52 | `flag_pax_c1` và `flag_pax_voice` bật | Người dùng vào bước 1 trên app | Nút trợ lý giọng nói hiện (GBR-PAX-32) |
| AC-PAX-53 | Khối 1 đã điền bằng quét, `confirmed = true`; người dùng rời bước 1 sang Tiện ích | `flag_pax_scan` bị tắt; người dùng quay lại bước 1 | Khối 1 giữ giá trị, `fieldSource = scan_qr`, `confirmed = true`; nút quét không còn (GBR-PAX-33) |

### Bản đồ phủ (BR → AC · US → AC)

| Mã | AC |
|---|---|
| GBR-PAX-01 | AC-PAX-01 |
| GBR-PAX-02 | AC-PAX-01 |
| GBR-PAX-03 | AC-PAX-02, AC-VOI-27 (PRD-VOI) |
| GBR-PAX-04 | AC-PAX-03, AC-PAX-04 |
| GBR-PAX-05 | AC-PAX-05, AC-VOI-39 (PRD-VOI) |
| GBR-PAX-06 | AC-PAX-06, AC-PAX-08, AC-PAX-09 |
| GBR-PAX-07 | AC-PAX-06, AC-PAX-07 |
| GBR-PAX-08 | AC-PAX-11 |
| GBR-PAX-09 | AC-PAX-11, AC-PAX-12 |
| GBR-PAX-10 | AC-PAX-15, AC-PAX-16 |
| GBR-PAX-11 | AC-PAX-15 |
| GBR-PAX-12 | AC-PAX-17, AC-PAX-49, AC-PAX-58, AC-VOI-28 (PRD-VOI) |
| GBR-PAX-13 | AC-PAX-18, AC-PAX-19 |
| GBR-PAX-14 | AC-PAX-20, AC-PAX-54 |
| GBR-PAX-15 | AC-PAX-23 |
| GBR-PAX-16 | AC-PAX-25, AC-PAX-26 |
| GBR-PAX-17 | AC-PAX-30, AC-PAX-31, AC-PAX-32, AC-VOI-34 (PRD-VOI) |
| GBR-PAX-18 | AC-PAX-33, AC-PAX-34 |
| GBR-PAX-19 | AC-PAX-35, AC-PAX-37, AC-VOI-13 (PRD-VOI) |
| GBR-PAX-20 | AC-PAX-35, AC-PAX-36, AC-PAX-37, AC-PAX-41, AC-PAX-57, AC-PAX-61, AC-PAX-62, AC-VOI-13, AC-VOI-29, AC-VOI-33 (PRD-VOI) |
| GBR-PAX-21 | AC-PAX-38, AC-PAX-60, AC-PAX-61, AC-SCN-47 (PRD-SCN), AC-VOI-42 (PRD-VOI) |
| GBR-PAX-22 | AC-PAX-39, AC-SCN-34 (PRD-SCN), AC-VOI-21, AC-VOI-22 (PRD-VOI) |
| GBR-PAX-23 | AC-PAX-40, AC-PAX-59, AC-SCN-46, AC-SCN-57 (PRD-SCN), AC-VOI-80 (PRD-VOI) |
| GBR-PAX-24 | AC-PAX-42, AC-SCN-27 (PRD-SCN) |
| GBR-PAX-25 | AC-PAX-43, AC-PAX-44, AC-SCN-05 (PRD-SCN), AC-VOI-03 (PRD-VOI) |
| GBR-PAX-26 | AC-PAX-44, AC-PAX-45, AC-PAX-64, AC-SCN-06 (PRD-SCN) |
| GBR-PAX-27 | AC-PAX-46, AC-SCN-16 (PRD-SCN) |
| GBR-PAX-28 | AC-PAX-47, AC-SCN-18, AC-SCN-51 (PRD-SCN) |
| GBR-PAX-29 | AC-PAX-48 |
| GBR-PAX-30 | AC-PAX-49 |
| GBR-PAX-31 | AC-PAX-12, AC-PAX-50 |
| GBR-PAX-32 | AC-PAX-51, AC-PAX-52 |
| GBR-PAX-33 | AC-PAX-53 |
| GBR-PAX-34 | AC-PAX-55, AC-PAX-56, AC-PAX-57, AC-VOI-34, AC-VOI-86 (PRD-VOI) |
| GBR-PAX-35 | AC-PAX-40, AC-PAX-41, AC-PAX-59, AC-PAX-62, AC-PAX-63, AC-SCN-46, AC-SCN-58, AC-SCN-59 (PRD-SCN), AC-VOI-70, AC-VOI-80, AC-VOI-82, AC-VOI-84, AC-VOI-85, AC-VOI-89, AC-VOI-91, AC-VOI-92 (PRD-VOI) |
| GBR-PAX-36 | AC-PAX-63, AC-VOI-70, AC-VOI-82, AC-VOI-84, AC-VOI-85, AC-VOI-89, AC-VOI-91, AC-VOI-92 (PRD-VOI) |
| GBR-PAX-37 | AC-PAX-60 |
| GBR-PAX-38 | AC-PAX-62, AC-PAX-63, AC-VOI-70 (PRD-VOI) |
| VR-PAX-01 | AC-PAX-21, AC-PAX-54 |
| VR-PAX-02 | AC-PAX-22 |
| VR-PAX-03 | AC-PAX-13 |
| VR-PAX-04 | AC-PAX-14 |
| VR-PAX-05 | AC-PAX-06 → AC-PAX-10 |
| VR-PAX-06 | AC-PAX-24 |
| VR-PAX-07 | AC-PAX-25, AC-PAX-26 |
| VR-PAX-08 | AC-PAX-27, AC-PAX-28 |
| VR-PAX-09 | AC-PAX-29 |
| US-PAX-01 | AC-PAX-01 |
| US-PAX-02 | AC-PAX-06 |
| US-PAX-03 | AC-PAX-23 |
| US-PAX-04 | AC-PAX-15 |
| US-PAX-05 | AC-PAX-17 |
| US-PAX-06 | AC-PAX-31 |
| US-PAX-07 | AC-PAX-33 |
| US-PAX-08 | AC-PAX-35, AC-PAX-38 |
| US-PAX-09 | AC-PAX-43, AC-PAX-47 |

## Data Model & Validation

### Data Model

| Trường | Kiểu | Bắt buộc | Mô tả | Mục đích thu thập |
|---|---|---|---|---|
| `paxIndex` | Number | Có | Thứ tự khối theo GBR-PAX-01 | Ghép khối với hộp xác nhận, giữ chỗ |
| `paxType` | Enum `ADT`, `CHD`, `INF` | Có | Loại khách lấy từ cơ cấu khi tìm chuyến | Giá vé theo loại khách |
| `accompanyingAdult` | Ref → `paxIndex` | Có với `INF` | Người lớn đi cùng em bé | Hãng yêu cầu em bé đi cùng người lớn |
| `lastName` | Text | Có | Họ, đã chuẩn hoá theo GBR-PAX-10 | Tên trên vé `FACT · REG-06` |
| `firstAndMiddleName` | Text | Có | Tên đệm và tên, đã chuẩn hoá | Tên trên vé `FACT · REG-06` |
| `dateOfBirth` | Date | Có | Ngày sinh | Quy định mua vé `FACT · REG-06`; kiểm loại khách |
| `gender` | Enum `M`, `F` | Có | Giới tính | Danh xưng hãng dùng `FACT · RA-51` |
| `documentNumber` | Text | Có | Số định danh hoặc số hộ chiếu | Quy định mua vé `FACT · REG-06` |
| `fieldSource` | Enum `typed`, `scan_qr`, `scan_image`, `voice` (mỗi trường một giá trị) | Có | Nguồn của trường, GBR-PAX-19 | Đo chất lượng theo cách điền |
| `confirmed` | Boolean (mỗi trường một giá trị) | Có | Người dùng đã xác nhận, GBR-PAX-20 | Chặn giá trị AI chưa xem |
| `originalSource` | Enum `typed`, `scan_qr`, `scan_image`, `voice` (mỗi trường một giá trị) | Có khi trường có giá trị | Nguồn lúc trường được điền lần đầu; đổi theo GBR-PAX-38; các lần sửa khác không đổi trường này. Trường bị bỏ ở màn soát mở lại (BR-SCN-42) rồi được gõ lại: OQ-PAX-08. Nói lại đúng giá trị đang có: OQ-PAX-10 | Đo % trường bị sửa theo cách điền; ghép lỗi giữ chỗ với nguồn |
| `edited` | Boolean (mỗi trường một giá trị) | Có khi trường có giá trị | Giá trị đã đổi sau lần điền đầu, bằng tay hoặc bằng lời. Lần thay qua `pax.action.replace`: OQ-PAX-09. Câu trả lời khi trợ lý hỏi lại sau lỗi kiểm tra hoặc hỏi đánh vần: OQ-PAX-11. Lần nói lại đổi `originalSource`: OQ-PAX-07 | Như `originalSource` |
| `consentRecord` | Bản ghi: cách điền (`scan_qr`, `scan_image`, `voice`), phiên bản văn bản, thời điểm, mã thiết bị, mã tài khoản (nếu có) | Có khi dùng cách điền AI | GBR-PAX-26 | Chứng minh có đồng ý |

### Validation Rules

| # | Trường | Quy tắc | Thông báo lỗi (hiển thị người dùng) |
|---|---|---|---|
| VR-PAX-01 | `lastName` | Bắt buộc; sau chuẩn hoá có ít nhất 1 chữ cái | Trống: `pax.error.required` với tên ô "Họ". Có giá trị mà không có chữ cái: `pax.error.nameNoLetter` với tên ô "Họ" |
| VR-PAX-02 | `firstAndMiddleName` | Bắt buộc; sau chuẩn hoá có ít nhất 1 chữ cái | Trống: `pax.error.required` với tên ô "Tên đệm và tên". Có giá trị mà không có chữ cái: `pax.error.nameNoLetter` với tên ô "Tên đệm và tên" |
| VR-PAX-03 | `dateOfBirth` | Dạng DD/MM/YYYY và là ngày có trên lịch | `pax.error.dobFormat` |
| VR-PAX-04 | `dateOfBirth` | Không sau ngày hiện tại | `pax.error.dobFuture` |
| VR-PAX-05 | `dateOfBirth` | Tuổi tính theo GBR-PAX-06 nằm trong khoảng `ageBands` của `paxType` | `pax.error.ageMismatch` |
| VR-PAX-06 | `documentNumber` | Bắt buộc ở mọi khối | `pax.error.required` với tên ô của GBR-PAX-15 |
| VR-PAX-07 | `documentNumber` | Giá trị chỉ gồm chữ số thì có đúng 12 chữ số | `pax.error.docDigits` |
| VR-PAX-08 | `documentNumber` | Giá trị có chữ cái thì chỉ gồm chữ cái A–Z và chữ số, không khoảng trắng | `pax.error.docChars` |
| VR-PAX-09 | `gender` | Bắt buộc chọn một giá trị | `pax.error.genderRequired` |

Các trường của khối liên hệ (số điện thoại, email) giữ quy tắc kiểm hiện tại; xem `## Out of Scope`. Khi cách điền AI điền khối liên hệ, các trường đó cũng mang `fieldSource` và `confirmed` (GBR-PAX-19).

### Permission Matrix

| Thao tác | Khách chưa đăng nhập | Khách đã đăng nhập | CSKH |
|---|---|---|---|
| Điền và sửa bước 1 | Có | Có | Không áp dụng |
| Dùng cách điền AI | Có, sau GBR-PAX-25 | Có, sau GBR-PAX-25 | Không áp dụng |
| Xem `consentRecord` | Không | Không | Có, khi xử lý khiếu nại |

## Wireframes

- Màn nền (form bước 1 khi `flag_pax_c1` bật): mã `SCR-PAX-01`, đặc tả ở `WF-PAX-form-nen.md`.
- Màn của từng cách điền: `01-quet-giay-to-ai/WF-SCN-quet-giay-to-ai.md`, `02-tro-ly-giong-noi-ai/WF-VOI-tro-ly-giong-noi-ai.md`.
- Prototype: `01-quet-giay-to-ai/mockup/`, `02-tro-ly-giong-noi-ai/mockup/`. Cả hai prototype dựng màn nền theo cùng `### i18n` dưới đây.

## UI/UX Notes

- Lỗi và cảnh báo hiện ngay dưới ô gây ra nó, kèm biểu tượng và chữ; lỗi viền đỏ, cảnh báo viền cam. Trạng thái có chữ và biểu tượng, không dựa riêng vào màu.
- Ô `Ngày sinh` mở bàn phím số và tự chèn dấu "/" sau ngày và tháng.
- Ô giấy tờ mở bàn phím chữ có hàng số, vì số hộ chiếu có chữ cái.
- Thanh trên bàn phím có `pax.kb.prev`, `pax.kb.next`, `pax.kb.done` để chuyển ô mà không đóng bàn phím.
- Khi GBR-PAX-08 hoặc GBR-PAX-21 giữ người dùng ở bước 1, màn cuộn sao cho tiêu đề khối nằm dưới thanh đầu trang, và đọc lời lỗi cho trình đọc màn hình.
- Dòng gấp `pax.summary.collapsed` chạm vào thì mở lại khối.
- Nhãn `pax.badge.unconfirmed` đặt cạnh nhãn ô, không thay cho nhãn ô; ô `Họ và tên` của liên hệ cũng hiện nhãn này khi ô có `confirmed = false` theo GBR-PAX-34 hoặc GBR-PAX-37.
- Nhóm nút Nam / Nữ có nhãn `pax.label.gender` cho trình đọc màn hình.

### i18n

Chữ của các phần giữ nguyên trên bước 1 (thanh đầu trang, thanh bước, thẻ chuyến, khối liên hệ, thanh tổng tiền, hộp xác nhận) lấy theo app hiện tại `FACT · RA-27, RA-37, RA-38, RA-50` và không có khoá trong bảng dưới; prototype ghi các chữ này riêng.

| Key | VI | EN |
|---|---|---|
| `pax.title.block` | Hành khách {n} · {type} {ageRange} | Passenger {n} · {type} {ageRange} |
| `pax.type.adult` | Người lớn | Adult |
| `pax.type.child` | Trẻ em | Child |
| `pax.type.infant` | Em bé | Infant |
| `pax.ageRange.adult` | từ 12 tuổi | 12 years and over |
| `pax.ageRange.child` | 2–11 tuổi | 2–11 years |
| `pax.ageRange.infant` | dưới 2 tuổi | under 2 years |
| `pax.infant.with` | đi cùng Hành khách {n} | travelling with Passenger {n} |
| `pax.label.lastName` | Họ | Last name |
| `pax.label.firstName` | Tên đệm và tên | Middle and first name |
| `pax.label.dob` | Ngày sinh (DD/MM/YYYY) | Date of birth (DD/MM/YYYY) |
| `pax.label.male` | Nam | Male |
| `pax.label.female` | Nữ | Female |
| `pax.label.gender` | Giới tính | Gender |
| `pax.label.docAdult` | Số định danh (CCCD) hoặc số hộ chiếu | Personal ID number or passport number |
| `pax.label.docChild` | Số định danh của trẻ | Child's personal ID number |
| `pax.hint.docChild` | Thường in trên giấy khai sinh cấp từ năm 2016, hoặc trên thẻ căn cước của trẻ. | Usually printed on birth certificates issued since 2016, or on the child's ID card. |
| `pax.hint.ageRule` | Tuổi tính vào ngày bay {date}. | Age is counted on the departure date {date}. |
| `pax.label.ticketName` | Tên in trên vé: {lastName} / {firstName} | Name on ticket: {lastName} / {firstName} |
| `pax.label.contactIsPax1` | Người liên hệ là Hành khách 1 | Contact person is Passenger 1 |
| `pax.summary.collapsed` | {lastName} {firstName} · {dob} · {docLast4} | {lastName} {firstName} · {dob} · {docLast4} |
| `pax.error.required` | Vui lòng nhập {field}. | Please enter {field}. |
| `pax.error.nameNoLetter` | {field} phải có ít nhất 1 chữ cái A–Z. | {field} must contain at least 1 letter A–Z. |
| `pax.error.dobFormat` | Nhập ngày sinh có thật theo dạng DD/MM/YYYY. | Enter a real date of birth as DD/MM/YYYY. |
| `pax.error.dobFuture` | Ngày sinh không được sau hôm nay. | Date of birth cannot be later than today. |
| `pax.error.ageMismatch` | Ngày sinh này ứng với {age} tuổi vào ngày bay. Khối này dành cho {type} {ageRange}. Kiểm tra lại ngày sinh, hoặc tìm vé mới nếu cơ cấu khách đã đổi. | This date of birth means {age} years old on the departure date. This block is for {type} {ageRange}. Check the date, or search again if the passenger mix has changed. |
| `pax.action.searchAgain` | Tìm vé mới | Search again |
| `pax.warn.nameOneChar` | Tên chỉ có 1 chữ cái. Hãng có thể từ chối tên này; kiểm tra lại theo giấy tờ. | This name has only 1 letter. The airline may reject it; check it against the ID. |
| `pax.warn.surnameRepeated` | Họ {lastName} đang lặp lại ở đầu ô Tên đệm và tên. Ô này chỉ ghi tên đệm và tên. | The last name {lastName} is repeated at the start of Middle and first name. This field takes only the middle and first name. |
| `pax.warn.nonLatin` | Tên chỉ gồm chữ cái A–Z. Kiểm tra lại các ký tự: {chars}. | Names use letters A–Z only. Check these characters: {chars}. |
| `pax.error.docDigits` | Số định danh gồm 12 chữ số. Kiểm tra lại xem có gõ nhầm số nào không. | The personal ID number has 12 digits. Check for a typo. |
| `pax.error.docChars` | Số hộ chiếu chỉ gồm chữ cái A–Z và chữ số, không có khoảng trắng. | Passport numbers use letters A–Z and digits only, with no spaces. |
| `pax.error.genderRequired` | Chọn Nam hoặc Nữ. | Choose Male or Female. |
| `pax.error.unconfirmed` | Còn thông tin do AI điền chưa được xác nhận ở Hành khách {n}. | Passenger {n} still has AI-filled details to confirm. |
| `pax.error.unconfirmedContact` | Còn thông tin do AI điền chưa được xác nhận ở phần người liên hệ. | The contact details still have AI-filled details to confirm. |
| `pax.badge.unconfirmed` | Chưa xác nhận | Not confirmed |
| `pax.badge.source.scan` | Điền từ giấy tờ | Filled from ID |
| `pax.badge.source.voice` | Điền bằng giọng nói | Filled by voice |
| `pax.hint.fillManually` | Chưa đọc được, vui lòng nhập tay. | Could not read this; please type it in. |
| `pax.action.replace` | Thay thông tin đã nhập | Replace what I entered |
| `pax.action.confirm` | Xác nhận | Confirm |
| `pax.action.continue` | Tiếp tục | Continue |
| `pax.kb.prev` | Trước | Previous |
| `pax.kb.next` | Sau | Next |
| `pax.kb.done` | Xong | Done |

## Configurable Parameters

| Tham số | Mặc định | Vì sao cần cấu hình |
|---|---|---|
| `ageBands` theo hãng | Người lớn từ 12 tuổi; trẻ em 2 đến dưới 12; em bé từ 14 ngày đến dưới 2 tuổi | App dùng mốc 12 tuổi `FACT · RA-48`; ô tìm kiếm trên web ghi trẻ em dưới 11 tuổi và em bé từ 14 ngày `FACT · VEX-05`; Vietjet nhận em bé từ 14 ngày `FACT · REG-11`; Vietnam Airlines nhận em bé từ 7 ngày `FACT · REG-10`. Mốc 11 hay 12 tuổi theo từng hãng cần đội tích hợp hãng xác nhận `ASSUMPTION` |
| `nameMinLetters` | 2 | Vietnam Airlines hướng dẫn khách có họ hoặc tên chỉ một ký tự gọi tổng đài hoặc tới phòng vé `FACT · REG-08`; việc kênh online không nhận tên này là suy luận `ASSUMPTION`. Ngưỡng cho GBR-PAX-12, chỉ cảnh báo; đổi giá trị thì đổi chữ của `pax.warn.nameOneChar` |
| `compoundSurnames` | Danh sách họ kép do đội nội dung duy trì | Dùng cho tách họ ở cách điền quét và nói |
| `flag_pax_c1`, `flag_pax_scan`, `flag_pax_scan_image`, `flag_pax_voice` | Tắt | Ra mắt theo nấc, tắt để quay lại (GBR-PAX-31 → GBR-PAX-33) |
| `approvedProcessingHosts` | Danh sách máy chủ đặt tại Việt Nam pháp chế đã duyệt | GBR-PAX-27 |
| `consentTextVersion.scanQr`, `consentTextVersion.scanImage`, `consentTextVersion.voice` | 1 | GBR-PAX-26; mỗi trường hợp có văn bản đồng ý riêng (BR-SCN-03) |

## Analytics Events

| Event | Lúc bắn | Thuộc tính | Dùng cho chỉ số |
|---|---|---|---|
| `pax_step_viewed` | Bước 1 hiện lần đầu trong phiên | `bookingAttemptId`, `platform`, `paxCount`, `composition`, `variant` | Mẫu số chỉ số chính |
| `pax_field_focus` | Ô nhận focus lần đầu | `bookingAttemptId`, `paxIndex`, `field` | Micro-funnel K1, K2 |
| `pax_rule_shown` | Lỗi VR hoặc cảnh báo GBR hiện | `bookingAttemptId`, `paxIndex`, `field`, `ruleId`, `fieldSource` | Ma sát theo rule |
| `pax_continue_clicked` | Bấm `Tiếp tục` | `bookingAttemptId`, `result` (`passed`, `blocked`), `blockingRuleIds` | Micro-funnel K3 |
| `pax_input_method_started` | Bấm nút của một cách điền | `bookingAttemptId`, `method` (`scan`, `voice`), `paxIndex` | Tỷ lệ dùng cách điền |
| `pax_field_confirmed` | Trường chuyển `confirmed = true`. Trường gõ tay mang `confirmed = true` từ lúc có giá trị (GBR-PAX-20), nên cũng bắn event này một lần, khi có giá trị lần đầu, với `originalSource = typed` | `bookingAttemptId`, `paxIndex`, `field`, `fieldSource`, `originalSource` (giá trị lúc bắn, theo GBR-PAX-38 và Data Model), `edited` (Data Model) | Nguồn của từng trường khi gửi; ghép với `booking_hold_result` qua `bookingAttemptId` và `paxIndex` |
| `pax_field_edited` | Người dùng đổi giá trị của trường có `originalSource` khác `typed`, bằng tay hoặc bằng lời, kể cả trường đã `confirmed = true`; sửa tay tính một lần khi ô mất focus với giá trị khác lúc nhận focus. Không bắn khi giá trị bị bỏ ở màn soát theo BR-SCN-42. Lần thay qua `pax.action.replace` có bắn không: OQ-PAX-09. Câu trả lời khi trợ lý hỏi lại sau lỗi kiểm tra hoặc hỏi đánh vần (BR-VOI-15 → BR-VOI-17) có bắn không: OQ-PAX-11. Với lần đổi theo đường nói lại (GBR-PAX-36), `originalSource` của event lấy giá trị trước hay sau lần đổi: OQ-PAX-07 | `bookingAttemptId`, `paxIndex`, `field`, `originalSource`, `previousSource` (`fieldSource` ngay trước lần đổi) | % trường bị sửa sau khi AI điền, tính theo `originalSource` |
| `pax_step_completed` | Sang Tiện ích | `bookingAttemptId`, `durationSec`, `paxCount`, `methodsUsed`, `voiceSessionId` (có khi bước 1 có phiên nói) | Tử số chỉ số chính; ghép bộ tính cách của phiên nói (PRD-VOI) |
| `booking_hold_result` | Kết quả giữ chỗ ở bước 3 | `bookingAttemptId`, `result`, `reason` (`name`, `document`, `composition`, `other`), `paxIndex` nếu có | Chỉ số (a) |
| `ticket_issued` | Vé xuất | `bookingAttemptId`, `paxCount` | Guardrail vé xuất |

Event tuân GBR-PAX-30. `bookingAttemptId` là mã lượt đặt, sinh khi `pax_step_viewed` bắn và giữ nguyên tới `booking_hold_result`, `ticket_issued` của lượt đó; mã không chứa dữ liệu cá nhân. Mã này tách các lượt đặt của cùng một người dùng, vì `paxIndex` lặp lại ở mọi đơn.

## Non-functional Requirements

- **Tốc độ:** kiểm tại ô (nhóm B, C, D) chạy trên thiết bị, không gọi máy chủ.
- **Truy cập:** chữ nội dung từ 16px; tương phản đạt WCAG 2.1 AA; mọi ô có nhãn đọc được bằng VoiceOver và TalkBack tiếng Việt; lỗi được đọc khi hiện.
- **Dữ liệu cá nhân:** theo nhóm G; dữ liệu hành khách trong phiên chỉ lưu trên thiết bị tới khi giữ chỗ xong hoặc phiên hết hạn. Giá trị có `originalSource` là `scan_qr`, `scan_image` hoặc `voice` không được ghi vào danh sách Hành khách đã lưu hiện có của app cho tới khi pháp chế rà xong I-22.
- **Thiết bị hỗ trợ:** theo danh sách thiết bị app và trình duyệt Vexere đang hỗ trợ; cách điền AI có yêu cầu riêng ở PRD con.

## Dependencies

| Phụ thuộc | Loại | Trạng thái | Chặn? |
|---|---|---|---|
| Vệ sinh form trước Tết (V-01 → V-13), gồm event bước 1 | Kỹ thuật | Đã duyệt ở M2-2, chưa làm | Có, với đo baseline |
| `ageBands` của từng hãng | Đối tác, nội dung | Mốc trẻ em 11 hay 12 tuổi, em bé 7 hay 14 ngày và chặng dùng để tính tuổi em bé trong đơn khứ hồi còn mở (OQ-PAX-01) | Có, với GBR-PAX-02, GBR-PAX-06, VR-PAX-05 |
| Đội tích hợp hãng xác nhận dữ liệu gửi giữ chỗ không đổi định dạng | Kỹ thuật, đối tác | Chưa hỏi | Có, trước nấc 1 |
| Căn cứ xử lý dữ liệu của hành khách không phải người đặt | Pháp lý | Chưa hỏi (OQ-PAX-04) | Không, với nền; có, với cách điền AI |
| Hệ thống cờ tính năng và A/B | Kỹ thuật | Chưa biết Vexere dùng hệ thống nào | Có, với thí nghiệm |

## Out of Scope

- Đổi cơ cấu khách ngay tại bước 1 (Nice-to-have, cần biết giá có giữ được không, A-19).
- Giữ dữ liệu đã nhập khi rời trang rồi quay lại (Nice-to-have).
- Lưới an toàn quanh bước giữ chỗ (C1b): việc riêng trong quý MVP, không thuộc PRD này.
- Hành khách đã lưu bản cải tiến (C2), gửi link cho người đi cùng (C3), deep link từ banner "Mở app" (C4).
- VNeID (U1 lấy thông tin của người đi cùng, U1b cho chính người đặt): ý tưởng cho giai đoạn sau, làm khi chính sách nhà nước cho phép (M2-10).
- Kiểm số định danh theo năm sinh, giới tính, nơi đăng ký khai sinh (→ DL-PAX-02).
- Thay đổi quy tắc của ô số điện thoại và email liên hệ.
- Chặng quốc tế, vé tàu, vé phà.
- Cách điền AI trên desktop.

## Open Questions

| # | Câu hỏi | Ảnh hưởng | Người quyết định | Chặn luồng chính? |
|---|---|---|---|---|
| OQ-PAX-01 | Mốc tuổi dùng chung: trẻ em dưới 12 (app) hay dưới 11 (ô tìm kiếm trên web, VEX-05); em bé tối thiểu 14 hay 7 ngày; sinh nhật rơi giữa hai chặng khứ hồi thì tính theo chặng nào; đơn có trẻ em hoặc em bé có bắt buộc ít nhất một người từ 18 tuổi không (Vietjet đòi với trẻ dưới 12 tuổi `FACT · REG-11`); nếu có, bước 1 cảnh báo hay chặn | Nhãn khối, GBR-PAX-06, VR-PAX-05 | PO Flight, đội tích hợp hãng | Có |
| OQ-PAX-02 | Hãng và Vexere có bắt buộc số giấy tờ với trẻ em, em bé trong thực tế không (A-22); giấy khai sinh của trẻ không in số định danh (`FACT · OC-22`) thì làm gì | VR-PAX-06 với khối trẻ em | PO Flight, pháp chế | Có |
| OQ-PAX-03 | Bước giữ chỗ từ chối tên theo quy tắc của hãng hay của Vexere; lỗi trả về có nói khách nào không (I-28); mỗi hãng nhận tên dài tối đa bao nhiêu ký tự | Ngưỡng của GBR-PAX-12 → GBR-PAX-14 | Đội tích hợp hãng | Không |
| OQ-PAX-04 | Căn cứ xử lý dữ liệu của hành khách không phải người đặt cho ba trường bắt buộc; bản ghi đồng ý theo thiết bị có đủ để chứng minh đồng ý khi khách chưa đăng nhập hoặc khi máy dùng chung không (GBR-PAX-26); giá trị do cách điền AI điền có được ghi vào danh sách Hành khách đã lưu hiện có của app không (I-22) | Nội dung thông báo ở bước 1; GBR-PAX-26; NFR Dữ liệu cá nhân | Pháp chế | Không |
| OQ-PAX-05 | Định dạng số hộ chiếu cần kiểm thêm độ dài không | VR-PAX-08 | PO Flight | Không |
| OQ-PAX-06 | Con số 50% đếm theo người dùng hay phiên, có bỏ trùng, bỏ bot không | Định nghĩa chỉ số chính | Đội dữ liệu Vexere | Không |
| OQ-PAX-07 | Chưa quyết, cần PO chọn. Khi người dùng nói lại một trường cho trợ lý (GBR-PAX-36), `originalSource` của trường nhận nguồn `voice` (DL-PAX-09). (a) Event `pax_field_edited` của lần đổi đó mang `originalSource` trước lần đổi, hay sau lần đổi. (b) `edited` của trường giữ `true`, hay tính lại từ giá trị mới | `pax_field_edited`, `edited`; tử số của chỉ số % trường bị sửa ở PRD-SCN và PRD-VOI khi trường quét được nói lại | PO Flight, đội dữ liệu Vexere | Không |
| OQ-PAX-08 | Chưa quyết, cần PO chọn. Người dùng mở lại màn soát bằng "Kiểm tra thông tin đã quét", bỏ số giấy tờ AI đọc được (BR-SCN-42) rồi tự gõ số mới vào ô. Khi so lỗi giữ chỗ theo nguồn, số đó tính là gõ tay hay quét: (a) `originalSource = typed`; (b) giữ nguồn quét (`scan_qr` hoặc `scan_image`). Event `pax_field_confirmed` có bắn cho giá trị gõ đó không: (a) có; (b) không | `originalSource`, `pax_field_confirmed`; guardrail lỗi giữ chỗ theo nguồn ở PRD-SCN | PO Flight, đội dữ liệu Vexere | Không |
| OQ-PAX-09 | Chưa quyết, cần PO chọn. Khối đã điền từ ảnh một tờ ghi chú; người dùng quét thêm thẻ căn cước và chọn "Thay thông tin đã nhập" cho tên. Tên đó có tính là bị sửa sau khi AI điền không: (a) có, `edited = true` và bắn `pax_field_edited`; (b) không. Áp cho mọi lần thay qua `pax.action.replace` | `edited`, `pax_field_edited`; tử số của "% trường bị sửa hoặc bỏ sau quét" ở PRD-SCN và ngưỡng dừng ở LAUNCH-SCN mục 4 | PO Flight, đội dữ liệu Vexere | Không |
| OQ-PAX-10 | Chưa quyết, cần PO chọn. Hành khách 1 có số giấy tờ do quét căn cước; người dùng chạm khối để trợ lý hỏi lại rồi đọc đúng số cũ. Ô đó có tính là bị thay theo GBR-PAX-38 không: (a) có, `fieldSource` và `originalSource` thành `voice`; (b) không, giữ nguồn quét. Áp cho mọi lần nói lại một ô ra đúng giá trị đang có | GBR-PAX-38, `fieldSource`, `originalSource`; guardrail lỗi giữ chỗ theo nguồn ở PRD-SCN, PRD-VOI | PO Flight, đội dữ liệu Vexere | Không |
| OQ-PAX-11 | Chưa quyết, cần PO chọn. Trợ lý báo số định danh thiếu một chữ số, người dùng đọc lại cho đủ 12 số. Lần đọc lại này có tính là bị sửa sau khi nói không: (a) có, `edited = true` và bắn `pax_field_edited`; (b) không. Áp cho mọi câu trả lời khi trợ lý hỏi lại sau lỗi kiểm tra hoặc hỏi đánh vần (BR-VOI-15 → BR-VOI-17) | `edited`, `pax_field_edited`; tử số của "% trường bị sửa sau khi nói" ở PRD-VOI | PO Flight, đội dữ liệu Vexere | Không |
| OQ-PAX-12 | Khách đơn danh (không có họ hoặc không có tên) điền thế nào: dẫn tới CSKH như bài hướng dẫn điền tên của Vexere (`FACT · VEX-06`), hay theo quy tắc của từng hãng (`FACT · REG-08`) | VR-PAX-01, VR-PAX-02, `pax.error.required` | PO Flight, đội tích hợp hãng | Không |
| OQ-PAX-13 | Chưa quyết, cần PO chọn. `flag_pax_c1` bị tắt khi người dùng đang ở bước 1 và còn trường `confirmed = false`: (a) xoá các trường đó khỏi khối trước khi hiện form hiện tại; (b) cờ chỉ có hiệu lực từ lần mở bước 1 kế tiếp | GBR-PAX-21, GBR-PAX-31, GBR-PAX-33 | PO Flight | Không |

## Decision Log

| # | Liên quan | Quyết định | Lý do (kèm phương án bị loại) | Ngày |
|---|---|---|---|---|
| DL-PAX-01 | Sub-features, Phương án B | Làm C1 làm nền, quét giấy tờ và trợ lý giọng nói làm hai cách điền | Người làm bài chọn ở Mốc duyệt 2 (M2-1). Khuyến nghị theo RICE là chỉ làm C1 (22,5 so với 3,9 của gói). Gói được giữ vì C1 vẫn ra trước và A/B riêng, còn hai cách điền đi sau, có cờ và điều kiện dừng | 2026-12-19 |
| DL-PAX-02 | GBR-PAX-16 | Chỉ kiểm định dạng số giấy tờ, không kiểm cấu trúc số định danh | NĐ 137/2015 hết hiệu lực 01/07/2024; NĐ 58/2026 bỏ thủ tục đổi số vì sai năm sinh, giới tính, nên số lệch các thông tin đó vẫn hợp lệ `FACT · OC-24` | 2026-12-19 |
| DL-PAX-03 | GBR-PAX-08, GBR-PAX-12 → GBR-PAX-14 | Chặn cứng khi ngày sinh lệch loại khách; chỉ cảnh báo mềm với tên | Lệch loại khách đổi giá vé và không giữ chỗ được với cơ cấu cũ `FACT · RA-48`. Vietnam Airlines đưa khách có tên một ký tự sang tổng đài hoặc phòng vé `FACT · REG-08`; quy tắc tên của các hãng khác và của bước 3 chưa biết (OQ-PAX-03); chặn cứng có thể chặn nhầm tên hợp lệ | 2026-12-19 |
| DL-PAX-04 | Cấu trúc tài liệu | Tổ chức thành tệp tổng quan và hai thư mục tính năng con | Người làm bài yêu cầu ngày 19/12/2026 (M2-7b). Lệch `_quy-chuan/san-pham/02-prd-format.md` mục 1 (khung PRD chung của người làm bài đã bỏ cách tổ chức này); nội dung dùng chung chỉ viết một lần ở tệp này | 2026-12-19 |
| DL-PAX-05 | Ngôn ngữ | Viết tiếng Việt, heading và mã tiếng Anh | Theo Q-A3 (18/12/2026: toàn bộ bài viết tiếng Việt) và M2-11 (19/12/2026); khung PRD chung của người làm bài (`_quy-chuan/san-pham/02-prd-format.md` mục 2) cũng viết nội dung tiếng Việt, giữ heading và mã tiếng Anh | 2026-12-19 |
| DL-PAX-06 | GBR-PAX-17, GBR-PAX-23, GBR-PAX-34, GBR-PAX-35 | Cách điền AI chỉ ghi vào trường trống; trường đã có giá trị chỉ đổi khi người dùng chọn `pax.action.replace` hoặc bảo trợ lý giọng nói sửa, nói lại trường đó. Tên liên hệ chép từ khối 1 mang trạng thái xác nhận của hai ô tên khối 1, tách thành GBR-PAX-34 | M2-17 (20/12/2026, điểm 2): hỏi lại một khối đã xác nhận bằng trợ lý giọng nói thì ghi đè, là ngoại lệ của GBR-PAX-23. M2-18 (20/12/2026, điểm 1): bỏ bản thu hẹp của bản 1.2 (chỉ bảo vệ trường gõ tay hoặc đã xác nhận), vì bản đó lệch BR-VOI-22, BR-VOI-29, BR-VOI-52 và lệch WF, prototype (audit N1, N-01). M2-18 (điểm 2): loại câu "tên chép mang `confirmed = true`" của GBR-PAX-17 bản 1.2, do phiên trước tự ghi kèm mã M2-17 mà người làm bài chưa duyệt (audit N4, N-04). Nguồn: dòng M2-17, M2-18 của `plan/CAU-HOI-CAN-XAC-NHAN.md` | 2026-12-20 |
| DL-PAX-07 | GBR-PAX-35, GBR-PAX-36, BR-SCN-35, BR-SCN-36, BR-SCN-42 | (1) Quét lại đúng giấy tờ vào khối đang chờ xác nhận rồi bấm Xác nhận thì trường có giá trị trùng cũng chuyển `confirmed = true`. (2) Màn soát mở lại bằng `scan.action.reviewAgain` hiện giá trị đang có trong khối; bỏ giá trị ở màn đó xoá giá trị khỏi ô, là một đường của GBR-PAX-35. (3) Câu trả lời khi trợ lý hỏi lại sau lỗi kiểm tra hoặc hỏi đánh vần ghi đè giá trị cũ theo GBR-PAX-35 | M2-19 (20/12/2026, điểm 1 → 3), sau audit nhanh bản 1.3 (SCN N-15, N-16; VOI N1-r). Phương án bị loại: giữ `confirmed = false` cho trường trùng (AC-SCN-57 bản 1.3); audit N-15 ghi màn soát không báo cho người dùng rằng trường đó chưa được xác nhận. Nguồn: dòng M2-19 của `plan/CAU-HOI-CAN-XAC-NHAN.md` | 2026-12-20 |
| DL-PAX-08 | GBR-PAX-37, GBR-PAX-21, `pax.error.unconfirmedContact` | Bỏ chọn `pax.label.contactIsPax1` thì tên liên hệ giữ giá trị và `confirmed` đang có; ô còn `confirmed = false` chuyển `true` khi người dùng sửa tay (GBR-PAX-20); `Tiếp tục` báo bằng khoá riêng cho khối liên hệ | Người làm bài chọn ngày 20/12/2026 (M2-20, điểm 1): bỏ chọn thì tên liên hệ giữ giá trị và trạng thái xác nhận đang có; còn chưa xác nhận thì `Tiếp tục` bị giữ với `pax.error.unconfirmedContact`, người dùng sửa tay là qua. Phương án bị loại: chuyển `confirmed = true` khi bỏ chọn (audit SCN bản 1.3, N-18). Nguồn: dòng M2-20 của `plan/CAU-HOI-CAN-XAC-NHAN.md` | 2026-12-20 |
| DL-PAX-09 | `originalSource`, `pax_field_confirmed`, GBR-PAX-35, GBR-PAX-36, GBR-PAX-38, OQ-PAX-07 | Giá trị bị thay qua `pax.action.replace` hoặc nói lại cho trợ lý thì `originalSource` của trường nhận nguồn của giá trị mới | Người làm bài chọn ngày 20/12/2026 (M2-20, điểm 2). Bản 1.3.2 giữ nguồn của lần điền đầu, nên khi so lỗi giữ chỗ theo nguồn, trường đã bị thay bị tính theo nguồn cũ. Phương án bị loại: giữ nguồn của lần điền đầu. Điểm còn mở về event `pax_field_edited` và `edited` ghi ở OQ-PAX-07. Nguồn: dòng M2-20 của `plan/CAU-HOI-CAN-XAC-NHAN.md` | 2026-12-20 |
| DL-PAX-10 | GBR-PAX-38, `originalSource`, `edited`, `pax_field_edited`, OQ-PAX-08 → OQ-PAX-11 | Tình huống biên người chấm nêu ở audit nhanh bản 1.3.3 mà chưa có quyết định được ghi thành câu hỏi mở cho PO và gỡ khỏi quy tắc, định nghĩa dữ liệu: trường bỏ ở màn soát mở lại rồi gõ lại (OQ-PAX-08); thay qua `pax.action.replace` có tính là bị sửa không (OQ-PAX-09); nói lại đúng giá trị cũ (OQ-PAX-10); câu trả lời sau lỗi kiểm tra hoặc hỏi đánh vần có tính là bị sửa không (OQ-PAX-11). Quy tắc `originalSource` nhận nguồn của giá trị mới (M2-20, điểm 2) có mã riêng GBR-PAX-38 | Người làm bài chọn ngày 20/12/2026 (M2-21, điểm 1), sau audit nhanh bản 1.3.3 (SCN N-23 → N-25; câu hỏi của người chấm ở hai báo cáo). Phương án bị loại: giữ các câu tác tử tự đặt trong định nghĩa `edited`, `pax_field_edited` như bản 1.3.3. Nguồn: dòng M2-21 của `plan/CAU-HOI-CAN-XAC-NHAN.md` | 2026-12-20 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-19 | Bản đầu: Pain Anchor, nền C1 (GBR-PAX-01 → GBR-PAX-33, VR-PAX-01 → VR-PAX-09), quy tắc chung cho cách điền AI, chỉ số, i18n | Chọn tính năng ở M2-1, M2-5, M2-6 |
| 1.1 | 2026-12-19 | Quét giấy tờ gồm hai trường hợp (A quét mã QR, B tác tử AI đọc từ ảnh); `fieldSource` đổi thành `typed`, `scan_qr`, `scan_image`, `voice`; trợ lý giọng nói có tính cách; VNeID chuyển sang ý tưởng cho giai đoạn sau; RICE của gói 4,3 → 3,9 | Yêu cầu của người làm bài ngày 19/12/2026 (M2-8, M2-9, M2-10); thêm cờ `flag_pax_scan_image` vào GBR-PAX-32, `consentRecord` và `consentTextVersion` tách theo trường hợp, ghi chú chữ của phần giữ nguyên, GBR-PAX-11 không hiện dòng tên khi hai ô trống, theo rà soát PRD-SCN; `fieldSource` và `confirmed` áp cả cho khối liên hệ khi AI điền, theo rà soát PRD-VOI |
| 1.2 | 2026-12-20 | GBR-PAX-12 dùng tham số `nameMinLetters`; GBR-PAX-14 chỉ áp khi tên có ít nhất 1 chữ cái, thêm AC-PAX-54; GBR-PAX-23 thu về trường do người dùng gõ hoặc đã xác nhận, thêm ngoại lệ hỏi lại khối bằng trợ lý giọng nói (BR-VOI-50, BR-VOI-51); GBR-PAX-17 ghi trạng thái xác nhận của tên chép từ khối 1; `pax_field_confirmed` thêm `paxIndex`, `originalSource`; `pax_step_completed` thêm `voiceSessionId`; nhãn FACT của `ageBands`, `nameMinLetters`, DL-PAX-03 viết lại cho khớp nguồn; guardrail (b) trỏ GBR-PAX-13; bản đồ phủ thêm AC-PAX-49, US-PAX-08 ở AC-PAX-38; DL-PAX-05 đính chính Q-A3 | Audit độc lập PRD-SCN (AF-04, AF-05, AF-09) và PRD-VOI (AF-03, AF-12); quyết định M2-17 |
| 1.3 | 2026-12-20 | GBR-PAX-23 trở lại "chỉ ghi vào trường trống"; tách GBR-PAX-35 (thay giá trị có sẵn qua `pax.action.replace` hoặc lời bảo trợ lý sửa, nói lại; giá trị mới `confirmed = false` theo GBR-PAX-20). Tách GBR-PAX-34 (xác nhận của tên liên hệ chép) khỏi GBR-PAX-17. GBR-PAX-31 thêm GBR-PAX-34, GBR-PAX-35. Thêm AC-PAX-55 → AC-PAX-59; AC-PAX-17 ghi `nameMinLetters`; AC-PAX-40, AC-PAX-41, AC-PAX-54 sửa trích dẫn. Khoá `pax.error.nameNoLetter` (VR-PAX-01, VR-PAX-02), `pax.label.gender`. Data Model thêm `originalSource`, `edited`. Event `pax_field_edited`; `pax_field_confirmed` ghi rõ trường gõ tay. OQ-PAX-01 sửa nguồn mốc 11 tuổi. DL-PAX-06. Bản đồ phủ: dòng VR tách theo từng mã, thêm AC-PAX-54; GBR-PAX-34, GBR-PAX-35 | Audit nhanh bản 1.2 (SCN: AF-05, AF-09, N-01, N-04, N-07, N-09, N-12, N-13 và nhận xét thêm; VOI: N1, N4, m3); quyết định M2-18 |
| 1.3.1 | 2026-12-20 | GBR-PAX-35 viết lại theo ba đường đổi giá trị có sẵn (thêm bỏ giá trị ở màn soát mở lại, BR-SCN-42), dưới 40 chữ; thêm GBR-PAX-36 (đường nói lại của trợ lý, gồm BR-VOI-15 → BR-VOI-17), GBR-PAX-37 (bỏ chọn liên hệ). GBR-PAX-21 có khoá `pax.error.unconfirmedContact` cho khối liên hệ. GBR-PAX-31 phủ GBR-PAX-34 → GBR-PAX-37. Thêm AC-PAX-60, AC-PAX-61; AC-PAX-35, AC-PAX-36, AC-PAX-56 trích UI/UX Notes cho nhãn. Bản đồ phủ: AC-SCN-59, GBR-PAX-36, GBR-PAX-37. `edited` và `pax_field_edited` ghi rõ giá trị đổi ở màn soát không tính là bị sửa. DL-PAX-07, DL-PAX-08. Thêm PRD-SCN, PRD-VOI vào `sources` | Audit nhanh bản 1.3 (SCN: N-16, N-18, N-19, N-21 và nhận xét thêm; VOI: N1-r, mi3); quyết định M2-19 |
| 1.3.2 | 2026-12-20 | Đánh số lại liền: BR-VOI-45 → BR-VOI-66 thành BR-VOI-44 → BR-VOI-65; bản đồ phủ GBR-PAX-35, GBR-PAX-36 thêm AC-VOI-89, AC-VOI-91, AC-VOI-92. Các hàng lịch sử ở trên giữ số cũ | Quy chuẩn QS-TRC-01 (đánh số liền trước lần nộp đầu); quyết định M2-19 (4) |
| 1.3.3 | 2026-12-20 | DL-PAX-08 bỏ nhãn ASSUMPTION, ghi nguồn M2-20 (1); GBR-PAX-37, AC-PAX-60, AC-PAX-61 giữ nguyên vì đã khớp. `originalSource` nhận nguồn của giá trị mới khi giá trị bị thay qua `pax.action.replace` hoặc nói lại cho trợ lý; `pax_field_confirmed` ghi rõ giá trị lúc bắn; `edited`, `pax_field_edited` trỏ OQ-PAX-07. Thêm AC-PAX-62, AC-PAX-63, DL-PAX-09, OQ-PAX-07; bản đồ phủ GBR-PAX-20, GBR-PAX-35, GBR-PAX-36 | Quyết định M2-20 |
| 1.3.4 | 2026-12-20 | Tách GBR-PAX-38 (`originalSource` nhận `fieldSource` của giá trị thay qua `pax.action.replace` hoặc nói lại cho trợ lý); AC-PAX-62, AC-PAX-63 trích GBR-PAX-38, AC-PAX-63 ghi họ TRAN ở Bối cảnh và chỉ nói lại họ; GBR-PAX-31 phủ tới GBR-PAX-38; bản đồ phủ thêm GBR-PAX-38. `originalSource`, `edited`, `pax_field_confirmed`, `pax_field_edited` bỏ câu "giá trị thay qua `pax.action.replace` không tính là bị sửa" và trỏ OQ. Thêm OQ-PAX-08 → OQ-PAX-11, DL-PAX-10; DL-PAX-09 thêm GBR-PAX-38. Bản đồ phủ thêm các AC của PRD-SCN, PRD-VOI và AC-PAX-57 đã trích GBR-PAX-03, 05, 12, 17, 19 → 28, 35 mà bản đồ còn thiếu. GBR-PAX-35 mở đầu bằng "Ngoài sửa tay (GBR-PAX-20)" cho khớp GBR-PAX-20 và AC-PAX-37 | Audit nhanh bản 1.3.3 (mã); quyết định M2-21 |
| 1.3.5 | 2026-12-21 | Decision Log: DL-PAX-04, DL-PAX-05 viết lại câu chữ, gọi chuẩn viết PRD là khung PRD chung của người làm bài (`_quy-chuan/san-pham/02-prd-format.md`); DL-PAX-04 trỏ M2-7b. Không đổi quyết định. Phương án đã cân nhắc trỏ proposal theo tên file mới (file `01`, `01-proposal-tu-discovery-den-delivery.html`). Sửa lần 2 trước khi nộp: chỉ số (a), (b), biên vé xuất và nhãn chỉ số chính viết lại cho khớp nguồn; `consentRecord` lưu trên máy chủ Vexere; event thêm `bookingAttemptId`; giá trị do AI điền không ghi vào danh sách Hành khách đã lưu; sửa chữ Pain Anchor, GBR-PAX-06, GBR-PAX-28, GBR-PAX-29, `pax.hint.docChild`; OQ-PAX-01 → OQ-PAX-04 thêm vế, thêm OQ-PAX-12, OQ-PAX-13 | Rà soát trước khi nộp (P9): lần 1, Decision Log gọi chuẩn viết PRD bằng tên nội bộ; lần 2, sửa theo rà soát độc lập. Đổi tên proposal (P8-3). Sau duyệt 22/12/2026: chữ nối ở vế cuối Pain Anchor đổi thành "trong khi"; thêm AC-PAX-64 kiểm `consentRecord` trên máy chủ |
