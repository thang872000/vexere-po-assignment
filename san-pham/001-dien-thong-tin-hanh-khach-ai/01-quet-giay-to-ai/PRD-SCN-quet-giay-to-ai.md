---
title: "Quét giấy tờ bằng AI, xử lý trong nước"
code: SCN
project: "Vexere · bài take-home Flight"
tags: [flight, checkout, passenger-info, id-scan, qr-code, ai-ocr, data-privacy]
owner: "Thang Ho"
audience: "Hội đồng tuyển dụng Vexere (PM lead, Head of Product); đội Flight (PO, dev app, QC, pháp chế)"
status: draft
version: "1.3.5"
date_created: 2026-12-19
date_updated: 2026-12-21
sources:
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md
    note: "Pain Anchor, GBR-PAX-01 → GBR-PAX-38 (GBR-PAX-38 và OQ-PAX-08 → OQ-PAX-11 từ bản 1.3.4), VR-PAX-01 → VR-PAX-09, Bối cảnh chung của AC, i18n pax.*, cờ, event chung"
    version_read: 2026-12-20
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/WF-PAX-form-nen.md
    note: "SCR-PAX-01, phần tử E4 (hàng nút cách điền trong từng khối), DL-WF-PAX-02"
    version_read: 2026-12-20
  - path: vexere/assignment/plan/P7-DAU-VAO-VNEID-OCR-GIONG-NOI.md
    note: "§ 4 (biến thể, pháp lý, trẻ em, rủi ro), § 9 (việc cần kiểm trước khi viết PRD), Phụ lục A (mã OC, REG)"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/P7-GIAI-PHAP-va-UU-TIEN.md
    note: "§ 12: tham số s_mob, s_scan; cách chấm RICE"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/CAU-HOI-CAN-XAC-NHAN.md
    note: "M1-2, M2-1, M2-5; M2-8 (hai trường hợp A, B), M2-11 (giữ tiếng Việt), M2-12 (lộ trình), M2-17, M2-18, M2-19 (sửa theo audit), M2-20 (`originalSource` nhận nguồn của giá trị thay), M2-21 (tình huống biên chưa quyết thành câu hỏi mở); Q-H9, Q-H10, Q-D1, Q-D7"
    version_read: 2026-12-20
  - path: vexere/assignment/plan/KHAO-SAT-APP.md
    note: "RA-29 → RA-54: hiện trạng bước 1 trên app"
    version_read: 2026-12-19
  - path: "vexere/assignment/VEXERE FLIGHT-TRAIN TAKE-HOME ASSIGNMENT.md"
    note: "Tỷ lệ 50% qua bước Passenger Information (Pain Anchor, baseline)"
    version_read: 2026-12-19
  - path: vexere/assignment/plan/KE-HOACH-PHAN-TICH-va-CAU-HOI.md
    note: "R-06, R-10"
    version_read: 2026-12-19
  - path: vexere/assignment/san-pham/01-proposal-tu-discovery-den-delivery.html
    note: "G-03, G-04 (mục 9): giả định minh hoạ của RICE và Effort"
    version_read: 2026-12-19
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/WF-SCN-quet-giay-to-ai.md
    note: "SCR-SCN-01 → SCR-SCN-07, bảng trạng thái của prototype"
    version_read: 2026-12-20
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md
    note: "E0, E1, TN-1, TN-2, ngưỡng và ma trận quyết định"
    version_read: 2026-12-20
---

# Quét giấy tờ bằng AI, xử lý trong nước

> Số hiệu trong tệp này mang tiền tố `SCN` (ví dụ `BR-SCN-01`, `AC-SCN-01`). Rule chung của nhóm (`GBR-PAX-…`, `VR-PAX-…`) nằm ở `../mod-dien-thong-tin-hanh-khach-ai-overview.md`; tệp này trỏ mã, không chép lại.

## Overview

> **Pain Anchor:** Người đặt vé cho người khác trên điện thoại, nhất là cho gia đình có trẻ em hoặc em bé `ASSUMPTION · M1-2` bị form đòi họ tên, ngày sinh, giấy tờ của từng người trong các khối "Hành khách N" giống nhau, không ghi khối nào là ai, và chỉ báo tên không hợp lệ khi đã giữ chỗ ở bước 3 `FACT · R-10, RA-32, RA-48, RA-52` (bên từ chối là hãng hay Vexere chưa biết `ASSUMPTION · I-28`, OQ-PAX-03) gây ra việc phải tự dò khối lệch, sửa nhiều lần hoặc tìm lại chuyến và gõ lại cả 4 khách `FACT · Q-H9, Q-H10, QS-tác giả`, trong bối cảnh 50% người vào bước không sang được Tiện ích `FACT · ĐỀ` và cơ cấu khách đã bị chốt từ ô tìm kiếm `FACT · R-06`.
>
> Ghi chú: vế hậu quả ("tìm lại chuyến và gõ lại cả 4 khách") dựa trên một lần người làm bài tự đặt thử trên app (Q-H9, Q-H10), không suy rộng thành hành vi chung của persona.

Tính năng con 01 thêm nút "Quét giấy tờ" vào mỗi khối của form nền (SCR-PAX-01). Trường hợp A đọc mã QR trên CCCD gắn chip hoặc thẻ căn cước ngay trên điện thoại và điền một khối. Trường hợp B gửi một ảnh, chụp mới hoặc chọn có sẵn (ảnh thẻ, hộ chiếu, giấy khai sinh, ghi chú viết tay hay đánh máy), cho tác tử AI đọc ảnh đặt tại Việt Nam; tác tử tách từng người, hệ thống gán mỗi người vào khối trống cùng loại khách. Mọi giá trị qua màn soát và bộ kiểm của nền trước khi được dùng. Đo bằng chỉ số chính của nhóm, tỷ lệ đọc thành công theo loại ảnh và lỗi giữ chỗ của hành khách điền bằng quét so với gõ.

**Phạm vi:** vé máy bay nội địa; bước 1 trên app iOS, Android; mobile web dựng cùng đợt nhưng bật sau qua `scanEnabledPlatforms` (→ DL-SCN-05)
**Độ phức tạp:** Complex
**Persona chính:** Người đặt vé cho cả gia đình

**Định nghĩa dùng trong tệp:**
- **Trường hợp A (quét mã QR):** camera của app đọc mã QR trên CCCD gắn chip mẫu 2021 hoặc thẻ căn cước mẫu 2024 (cả hai có mã QR chứa họ tên, ngày sinh, số định danh `FACT · OC-01, OC-02`) và giải mã ngay trên điện thoại; việc giải mã được mã của thẻ mẫu 2024 và giải mã trên máy cấu hình thấp chưa kiểm chứng `ASSUMPTION · CA-SCN-02`.
- **Trường hợp B (đọc từ ảnh):** app gửi một ảnh cho tác tử đọc ảnh; nguồn yêu cầu là M2-8.
- **Tác tử đọc ảnh:** dịch vụ AI chạy trên máy chủ thuộc `approvedProcessingHosts` (GBR-PAX-27); nhận một ảnh, trả loại ảnh và các bản ghi.
- **Bản ghi:** thông tin của một người đọc được từ mã QR hoặc từ ảnh, gồm năm trường của GBR-PAX-29, mỗi trường kèm độ tin cậy (trường hợp B).
- **Khối trống:** khối hành khách chưa có giá trị ở cả năm trường.

## Tóm tắt chức năng

> Mục đọc nhanh. Rule gốc nằm ở mã được trích trong ngoặc; khi lệch, rule gốc thắng.

### Điều kiện thực hiện

- `flag_pax_c1` và `flag_pax_scan` cùng bật, nền tảng thuộc `scanEnabledPlatforms` (GBR-PAX-32, BR-SCN-01).
- Trường hợp B cần thêm `flag_pax_scan_image` bật (BR-SCN-02).
- Thiết bị có `consentRecord` của đúng trường hợp đang dùng (BR-SCN-03, GBR-PAX-25).

### Ràng buộc

| Loại | Ràng buộc | Rule |
|---|---|---|
| Chặn cứng | Nút xác nhận ở màn soát khoá khi còn trường gắn cờ chưa được chạm | BR-SCN-34 |
| Chặn cứng | Bản ghi từ CMND không được gán vào khối | BR-SCN-21 |
| Chặn cứng | `Tiếp tục` không sang Tiện ích khi còn trường `confirmed = false` | GBR-PAX-21 |
| Cảnh báo, vẫn làm được | Trường hợp A, giấy tờ lệch loại khách của khối: báo, cho chọn khối trống cùng loại hoặc vẫn điền; nút xác nhận chờ tới khi người dùng chọn | BR-SCN-26, BR-SCN-40 |
| Cảnh báo, vẫn làm được | Trường hợp B, người dùng chọn cho bản ghi một khối khác loại khách: thẻ báo lệch, nút xác nhận vẫn hoạt động | BR-SCN-41 |
| Cảnh báo, vẫn làm được | Người đọc được không còn khối trống cùng loại khách: không tự gán, xếp vào nhóm "Chưa điền"; người dùng vẫn chọn khối cho người đó, người đang ở khối đó chuyển sang "Chưa điền" | BR-SCN-30, BR-SCN-31 |
| Cảnh báo, vẫn làm được | Họ 2 chữ theo `compoundSurnames`: gắn cờ để kiểm | BR-SCN-24 |

### Kết quả

- Giá trị đã xác nhận vào khối với `fieldSource` `scan_qr` hoặc `scan_image`, `confirmed = true`; quét lại đúng giấy tờ vào khối đang chờ xác nhận thì trường có giá trị trùng giá trị đọc được cũng chuyển `confirmed = true` (BR-SCN-35).
- Chọn "Điền trước, kiểm sau": giá trị vào khối với `confirmed = false`; nút "Kiểm tra thông tin đã quét" mở lại màn soát với giá trị đang có trong khối (BR-SCN-36). Giá trị người dùng bỏ ở màn mở lại bị xoá khỏi ô (BR-SCN-42).
- Ảnh và khung hình bị xoá khỏi thiết bị và máy chủ khi lượt đọc kết thúc (GBR-PAX-28); với ảnh chọn từ thư viện, chỉ bản sao mà app đọc hoặc gửi đi bị xoá, ảnh gốc trong thư viện giữ nguyên; máy chủ không lưu chữ đọc được (BR-SCN-22). Bản ghi chỉ nằm trong bộ nhớ của app, không ghi xuống bộ nhớ lâu dài; sau "Điền trước, kiểm sau", bản ghi được giữ tới khi mọi trường của khối được xác nhận (BR-SCN-44).

## Discovery Summary

### Nguyên nhân gốc

Điểm và nhãn lấy từ overview, mục `### Nguyên nhân gốc`.

| # | Nguyên nhân | Bằng chứng | Nhãn | Tin cậy | Phần tính năng này giải |
|---|---|---|---|---|---|
| RC-3 | Công sức nhập lặp lại tăng theo số khách: 19 ô gõ cho 4 khách, 7 ô cho 1 khách | R-10, RA-35, RA-37, RA-29 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Thay phần gõ họ tên, ngày sinh, giới tính, số giấy tờ bằng quét |
| RC-1 | Form không cho biết mỗi khối là ai | R-10, RA-32, RA-48, RA-50 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Báo khi giấy tờ lệch loại khách của khối; tự gán khối theo loại khách (BR-SCN-26, BR-SCN-28) |
| RC-2 | Kiểm tra quyết định chạy muộn ở bước giữ chỗ | RA-42, RA-44, RA-46, RA-52 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình | Không giải thêm; giá trị quét đi qua cùng bộ kiểm của nền (GBR-PAX-22) |

### Vị thế so với lựa chọn khác

| Hành động ERRC | Yếu tố | Liên hệ Pain Anchor |
|---|---|---|
| Eliminate | Gõ 12 chữ số định danh và họ tên khi người đặt đang cầm thẻ có mã QR `FACT · OC-01, OC-02` | "đòi họ tên, ngày sinh, giấy tờ của từng người" |
| Reduce | Số ô phải gõ cho đơn nhiều khách khi người đặt có một ảnh ghi thông tin cả đoàn `ASSUMPTION · M2-8` | "gõ lại cả 4 khách" |
| Raise | Độ rõ khi giấy tờ không khớp khối: báo loại khách, khối trống cùng loại | "không ghi khối nào là ai", "tự dò khối lệch" |
| Create | Màn soát nhiều người từ một ảnh; dòng "Tên in trên vé" ngay ở màn soát | "chỉ báo tên không hợp lệ khi đã giữ chỗ" |

### Phương án đã cân nhắc

RICE tính trên 1.000 người vào bước 1, thấp / giữa / cao, là giả định minh hoạ của người phân tích `ASSUMPTION · G-03, G-04, P7 § 12`. Reach = 1.000 × s_mob × s_scan (P7 § 12). Effort tính bằng tuần-người.

| Phương án | Tác động tới chỉ số chính | Tác động tới guardrail | RICE | Chọn / Loại |
|---|---|---|---|---|
| A. Chỉ quét mã QR trên thẻ, giải mã trên máy (U2b) | Giảm gõ cho người lớn và trẻ có thẻ gắn chip | Chuỗi QR xác định, có họ tên `FACT · OC-01`; rủi ro chính là tách họ tên, theo đánh giá của người phân tích từ định dạng chuỗi trong tài liệu nhà cung cấp `ASSUMPTION · OC-03` | 2,5 (overview) | Gộp vào phương án B làm trường hợp A |
| B. Trường hợp A cộng trường hợp B (tác tử AI đọc ảnh tại Việt Nam), bản M2-8 | Thêm phần giảm gõ cho hộ chiếu, giấy khai sinh, ghi chú nhiều người | Tác tử có thể đọc sai hoặc bịa khi ảnh kém `FACT · OC-17`; giữ bằng màn soát và GBR-PAX-20 → GBR-PAX-24, GBR-PAX-35 | 0,6 / 1,6 / 2,8 (Reach 60 / 150 / 270, Impact 1, Confidence 20%, Effort 19) | Chọn (→ DL-SCN-01) |
| C. Gửi ảnh cho mô hình AI đặt ở nước ngoài | Như B | Chuyển dữ liệu xuyên biên giới `FACT · OC-19`; ảnh thẻ là dữ liệu nhạy cảm `FACT · OC-18` | Không chấm | Loại |
| D. Đọc MRZ hộ chiếu trên máy | Giảm gõ cho người có hộ chiếu | Chữ số kiểm tra của MRZ phủ số hộ chiếu, ngày sinh, ngày hết hạn, không phủ họ tên `ASSUMPTION · OC-08`; tên dài bị cắt `FACT · OC-10` | Không chấm | Loại theo M2-8; ảnh hộ chiếu đi trường hợp B (→ DL-SCN-01) |
| E. Dán chữ người thân gửi, tách bằng quy tắc trên máy | Giảm gõ khi thông tin đến bằng tin nhắn chữ | Tuỳ cách viết; phải soát | Không chấm | Out of Scope; xem lại sau 4 tuần baseline (P7-DAU-VAO § 4.6 mục 2) |

Chia Effort 19 tuần-người (Dev 12 · QC 3,5 · Khác 3,5) `ASSUMPTION · G-04`: app quét QR trên máy (camera, giải mã, tách tên, 2 nền tảng) 3; chụp hoặc chọn ảnh 1; tác tử đọc ảnh đặt tại Việt Nam (bộ quy tắc, nhiều hành khách, độ tin cậy) 3; màn soát nhiều hành khách, gán khối 2; mobile web 1,5; backend 1,5.

## Success Metrics & Guardrails

| Loại | Chỉ số | Định nghĩa (tử số / mẫu số / cửa sổ) | Baseline | Mục tiêu | Nhãn |
|---|---|---|---|---|---|
| Chính | Tỷ lệ qua bước 1 (chỉ số chính của nhóm) | Theo overview: người dùng có `pax_step_completed` / người dùng có `pax_step_viewed`, cửa sổ 24 giờ; trong TN-2 tính theo ITT trên người dùng app | 50% là số của cả bước, mọi nền tảng. Baseline của TN-2 là nhóm A của TN-2 (người dùng app có C1, không có nút quét); ước lượng cỡ mẫu trước TN-2 dùng tỷ lệ của nhóm B trong TN-1, tính riêng trên người dùng app | Ngưỡng quyết định ở `LAUNCH-SCN-quet-giay-to-ai.md` mục 4; không hứa số | 50%: FACT · ĐỀ. Baseline TN-2: chưa có. Đơn vị đếm: ASSUMPTION · Q-D1. Cửa sổ 24 giờ: ASSUMPTION |
| Guardrail (end-to-end) | Tỷ lệ vé xuất | Theo overview | Chưa có | Không giảm quá δ_vx (LAUNCH-SCN) | ASSUMPTION · Q-D7 |
| Guardrail (chất lượng dữ liệu) | Lỗi giữ chỗ của hành khách điền bằng quét so với gõ | Số hành khách có `booking_hold_result` `result = rejected`, `reason` là `name` hoặc `document`, chia theo `originalSource` của trường tên và số giấy tờ (ghép với `pax_field_confirmed` qua `bookingAttemptId` và `paxIndex`; `originalSource` theo GBR-PAX-38 của overview; trường bỏ ở màn soát mở lại rồi gõ lại theo OQ-PAX-08) / số hành khách đã gửi giữ chỗ cùng nguồn. Chỉ lấy `pax_field_confirmed` cuối của mỗi (đơn, `paxIndex`, `field`). Hành khách có trường tên và số giấy tờ khác nguồn: xếp theo OQ-SCN-08. Khi lỗi giữ chỗ không trả `paxIndex` (OQ-PAX-03), so theo đơn: đơn có ít nhất một khối quét so với đơn chỉ gõ | Chưa có | Chỉ để phát hiện vấn đề dữ liệu; ngưỡng dừng ở LAUNCH-SCN mục 4. Phép kiểm không kém hơn của TN-2 so lỗi giữ chỗ của nhóm B với nhóm A theo ITT, dùng chỉ số (a) của overview (LAUNCH-SCN mục 3) | ASSUMPTION |
| Guardrail (chất lượng dữ liệu) | % trường bị sửa hoặc bỏ sau quét | (Số khoá (đơn, `paxIndex`, `field`) của mẫu số nằm trong `clearedFields`, hoặc có `pax_field_edited` với `originalSource` là `scan_qr` hoặc `scan_image`, kể cả trường đã xác nhận rồi mới sửa) / số khoá (đơn, `paxIndex`, `field`) nằm trong `filledFields` hoặc `clearedFields` của `scan_review_action` có `action` là `confirm`, `confirm_all` hoặc `later`. Mỗi khoá đếm một lần. Giá trị thay qua `pax.action.replace` có vào tử số hay không tuỳ OQ-PAX-09; trường quét được nói lại cho trợ lý tuỳ OQ-PAX-07 (overview) | Chưa có | Theo dõi theo `method`, `docType`; ngưỡng dừng ở LAUNCH-SCN | ASSUMPTION |
| Đầu vào | Tỷ lệ bấm quét | Người dùng có `pax_input_method_started` `method = scan` / người dùng có `pax_step_viewed` trên nền tảng thuộc `scanEnabledPlatforms` | Chưa có | Đo, không đặt mục tiêu trước nấc 1 | ASSUMPTION |
| Đầu vào | Tỷ lệ đọc thành công theo loại ảnh | Số `scan_result` `result = success` / số `scan_result`, chia theo `method`, `docType` | Chưa có | Ngưỡng chặn ở LAUNCH-SCN mục 4 | ASSUMPTION |
| Guardrail (độ đúng, nấc 0) | Tỷ lệ trường sai mà không gắn cờ | Số trường tác tử trả giá trị khác giá trị ghi trên ảnh mà không gắn `scan.review.lowConfidence` / số trường tác tử trả giá trị, trên bộ ảnh thử giả theo loại ảnh ở nấc 0, chia theo `docType` và trường | Chưa có | PO đặt ngưỡng cùng lúc chốt `scanAiConfirmBelow` (OQ-SCN-04); đo ở nấc 0 (LAUNCH-SCN mục 5) | ASSUMPTION |
| Theo dõi | Thời gian mỗi khối | Từ `pax_input_method_started` tới `scan_review_action` `confirm` hoặc `confirm_all`, chia số khối điền (khối được xác nhận lần nữa ở màn soát mở lại: OQ-SCN-12); so với thời gian khối gõ tay (từ `pax_field_focus` đầu tiên tới khối gấp) | Chưa có | Theo dõi | ASSUMPTION |

Hai guardrail chất lượng dữ liệu so trường quét với trường gõ theo `originalSource`. Phép so này chịu thiên lệch tự chọn: người chọn quét có thể khác người gõ (đơn đông hơn, có thẻ trong tay). Hai chỉ số đó dùng để phát hiện vấn đề dữ liệu; kết luận nhân quả về chỉ số chính và lỗi giữ chỗ dựa phân tích ITT theo nhóm của TN-2.

Thiết kế thí nghiệm: TN-1 (nền) và TN-2 (quét, tách nhánh A và B) ở `LAUNCH-SCN-quet-giay-to-ai.md`.

## Critical Assumptions

| # | Loại | Giả định | Trạng thái | Kiểm chứng bằng |
|---|---|---|---|---|
| CA-SCN-01 ⚑ | Demand | Chúng tôi giả định rằng lúc điền bước 1, người đặt có trong tay thẻ của người đi cùng hoặc một ảnh có thông tin của họ, và chọn quét thay vì gõ. | Chưa kiểm chứng | Kiểm thử khả dụng 5–6 người và fake door trước khi dựng hết; tỷ lệ bấm quét ở nấc 1 (LAUNCH-SCN mục 3) |
| CA-SCN-02 | Khả thi kỹ thuật | Chúng tôi giả định rằng mã QR của CCCD gắn chip mẫu 2021 và thẻ căn cước mẫu 2024 giải mã được trên máy Android cấu hình thấp, với thẻ trầy và thiếu sáng. | Chưa kiểm chứng; định dạng chuỗi chưa kiểm chứng `OC-03` | Thử thẻ thật ở Now (LAUNCH-SCN mục 6) |
| CA-SCN-03 | Chất lượng dữ liệu | Chúng tôi giả định rằng quy tắc BR-SCN-23 tách đúng họ của phần lớn tên đã xuất vé. | Chưa kiểm chứng | Chạy quy tắc trên tên đã xuất vé trước nấc 1 |
| CA-SCN-04 | Pháp lý | Chúng tôi giả định rằng pháp chế chấp nhận trường hợp A (giải mã trên máy) và trường hợp B với ảnh chọn từ thư viện có ô xác nhận đồng ý của người có thông tin. | Chưa hỏi | Ý kiến pháp chế trước nấc 1; B có cờ riêng `flag_pax_scan_image` |
| CA-SCN-05 | Khả thi kỹ thuật | Chúng tôi giả định rằng ảnh giấy tờ và ghi chú thông tin hành khách thường có định dạng cố định, dễ nhận biết, nên tác tử đặt tại Việt Nam đọc đúng đủ để màn soát chỉ phải sửa ít trường (M2-8; `OC-16` chưa kiểm chứng; `FACT · OC-17`). | Chưa kiểm chứng | Tỷ lệ đọc thành công theo loại ảnh trên bộ ảnh thử giả ở nấc 0 (LAUNCH-SCN mục 5) và tỷ lệ trường sai mà không gắn cờ trên cùng bộ ảnh |
| CA-SCN-06 | Onboarding ease | Chúng tôi giả định rằng người dùng hiểu màn soát nhiều người: đổi khối, bỏ người, chạm trường gắn cờ. | Chưa kiểm chứng | Kiểm thử khả dụng 5–6 người với prototype |

⚑ = giả định nguy hiểm nhất của tính năng con: nếu người đặt không có giấy tờ hay ảnh trong tay lúc điền, cả hai trường hợp không có người dùng. Giả định nguy hiểm nhất của nền là CA-PAX-01.

## User Personas

Ba persona ở overview, mục `## User Personas`. Bối cảnh riêng khi quét:

- **Người đặt vé cho cả gia đình:** thẻ của người lớn đi cùng có thể ở trong tay khi cả nhà ngồi cạnh nhau; giấy khai sinh của con thường chỉ có ảnh chụp trong máy `ASSUMPTION`.
- **Người đặt hộ:** thông tin của người đi đến bằng ảnh chụp thẻ hoặc ảnh ghi chú qua tin nhắn `ASSUMPTION · M2-8`.
- **Người tự đặt một vé:** thẻ của mình thường ở trong ví `ASSUMPTION`.

## User Stories

### Nhóm A — Người đặt điền khối hành khách từ giấy tờ đang cầm thay vì gõ

**US-SCN-01**: Là một người tự đặt một vé, tôi muốn điền khối của mình bằng cách quét thẻ căn cước, để không phải gõ 12 chữ số và họ tên.

**US-SCN-02**: Là một người đặt vé cho cả gia đình, tôi muốn điền khối của con từ ảnh giấy khai sinh, để lấy đúng số định danh của trẻ.

### Nhóm B — Người đặt hộ điền cả đoàn từ một ảnh người thân gửi

**US-SCN-03**: Là một người đặt hộ, tôi muốn điền thông tin từ ảnh ghi chú người thân gửi, để không phải gõ lại từng người.

**US-SCN-04**: Là một người đặt hộ, tôi muốn biết người nào trong ảnh chưa được điền, để tự xử lý phần còn lại.

### Nhóm C — Người đặt thấy chỗ máy đọc chưa chắc và giữ quyền quyết định cuối

**US-SCN-05**: Là một người đặt vé cho cả gia đình, tôi muốn thấy thông tin nào máy đọc chưa chắc, để kiểm lại đúng chỗ đó.

**US-SCN-06**: Là một người đặt vé cho cả gia đình, tôi muốn được báo khi giấy tờ không khớp loại khách của khối, để không điền nhầm khối.

**US-SCN-07**: Là một người tự đặt một vé, tôi muốn chuyển sang gõ tay bất cứ lúc nào, để không bị kẹt khi quét không được.

### Nhóm D — Người đặt biết ảnh đi đâu trước khi dùng

**US-SCN-08**: Là một người đặt hộ, tôi muốn biết ảnh có bị lưu hay gửi ra nước ngoài không trước khi chọn ảnh, để quyết định có dùng hay không.

## Business Rules

### Nhóm A — Nút quét hiện theo cờ và nền tảng, và mỗi trường hợp hỏi đồng ý riêng trước lần dùng đầu

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-SCN-01 | Nút quét | Hệ thống hiện nút `scan.action.start` trong hàng nút cách điền của mỗi khối hành khách (SCR-PAX-01, E4) khi GBR-PAX-32 thoả và nền tảng thuộc `scanEnabledPlatforms`. |
| BR-SCN-02 | Chọn cách quét | Khi `flag_pax_scan_image` bật, bấm `scan.action.start` mở SCR-SCN-06 với ba lựa chọn `scan.method.qr`, `scan.method.photo`, `scan.method.library`; khi cờ này tắt, bấm nút mở thẳng camera quét mã QR (SCR-SCN-03). |
| BR-SCN-03 | Đồng ý theo trường hợp | Màn đồng ý của GBR-PAX-25 có bản A cho quét mã QR và bản B cho đọc từ ảnh; mỗi bản có phiên bản văn bản riêng (`consentTextVersion.scanQr`, `consentTextVersion.scanImage`) và `consentRecord` riêng theo GBR-PAX-26. |
| BR-SCN-04 | Ô đồng ý của bản B | Ô đồng ý của bản B dùng câu `scan.consent.checkboxImage`, gồm xác nhận người dùng đã được những người có thông tin trong ảnh đồng ý. |
| BR-SCN-05 | Quyền camera bị từ chối | Khi hệ điều hành trả quyền camera bị từ chối, SCR-SCN-03 hiện `scan.error.cameraDenied` cùng `scan.action.openSettings`, `scan.action.manual`, và `scan.method.library` khi `flag_pax_scan_image` bật. |

### Nhóm B — Trường hợp A giải mã mã QR trên thiết bị và điền đúng một khối

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-SCN-06 | Giải mã trên thiết bị | App giải mã mã QR từ khung hình camera ngay trên thiết bị; khung hình không được gửi ra khỏi thiết bị. |
| BR-SCN-07 | Mã không phải của thẻ | Khi chuỗi giải mã không khớp định dạng nào trong `scanQrFormats`, SCR-SCN-03 hiện `scan.error.unrecognized` và tiếp tục quét. |
| BR-SCN-08 | Không thấy mã | Sau `scanTimeoutSec` giây không giải mã được mã nào, SCR-SCN-03 hiện `scan.camera.noCode` kèm `scan.action.manual`, và `scan.method.photo` khi `flag_pax_scan_image` bật. |
| BR-SCN-09 | Một khối | Kết quả của trường hợp A điền vào đúng một khối: khối đã bấm `scan.action.start`, hoặc khối người dùng chọn theo BR-SCN-26. |

### Nhóm C — Trường hợp B gửi một ảnh cho tác tử tại Việt Nam, và tác tử chỉ trả giá trị có trong ảnh

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-SCN-10 | Nguồn ảnh | Trường hợp B nhận đúng một ảnh mỗi lượt: ảnh chụp ở SCR-SCN-07 hoặc ảnh chọn bằng bộ chọn ảnh của hệ điều hành. |
| BR-SCN-11 | Gửi ảnh | App gửi ảnh tới tác tử trên máy chủ thuộc `approvedProcessingHosts` ngay sau khi người dùng chụp hoặc chọn ảnh; khi thiết bị mất mạng, app không gửi và hiện `scan.error.offline` kèm `scan.action.retry`, `scan.action.manual`. |
| BR-SCN-12 | Hết giờ | Khi tác tử chưa trả kết quả sau `scanAiTimeoutSec` giây, app huỷ yêu cầu và hiện `scan.error.aiTimeout` kèm `scan.action.retry`, `scan.action.manual`; `scan.action.retry` mở lại nguồn ảnh của lượt. |
| BR-SCN-13 | Loại ảnh | Tác tử trả loại ảnh là một trong `cccd_chip`, `can_cuoc`, `passport`, `birth_cert`, `note`, `cmnd`, `other`. |
| BR-SCN-14 | Ảnh mờ | Khi tác tử trả `quality = blurry`, app hiện `scan.error.blurry` kèm `scan.action.rescan` và `scan.action.manual`. |
| BR-SCN-15 | Không có hành khách | Khi tác tử trả loại `other` hoặc không có bản ghi nào, app hiện `scan.error.noPassenger` kèm `scan.action.rescan` và `scan.action.manual`. |
| BR-SCN-16 | Tách bản ghi | Tác tử trả một bản ghi cho mỗi người có thông tin trong ảnh, theo thứ tự xuất hiện từ trên xuống dưới. Mỗi bản ghi gồm năm trường của GBR-PAX-29 và độ tin cậy từ 0 tới 1 của từng trường. |
| BR-SCN-17 | Chỉ trả giá trị có trong ảnh | Tác tử trả trống cho trường không có trong ảnh hoặc có độ tin cậy dưới `scanAiBlankBelow`; tác tử không tính ngày sinh từ số tuổi và không suy giới tính từ tên. |
| BR-SCN-18 | Ngày sinh | Tác tử chuyển ngày sinh có đủ ngày, tháng và năm bốn chữ số về dạng DD/MM/YYYY; ngày sinh ghi năm hai chữ số được trả trống. |
| BR-SCN-19 | Số giấy tờ | Tác tử bỏ khoảng trắng, dấu chấm và dấu gạch nối khỏi số giấy tờ trước khi trả. |
| BR-SCN-20 | Tin cậy thấp | Trường có độ tin cậy từ `scanAiBlankBelow` tới dưới `scanAiConfirmBelow` được gắn `scan.review.lowConfidence` ở SCR-SCN-04. |
| BR-SCN-21 | CMND | Bản ghi đọc từ ảnh loại `cmnd` không được gán vào khối nào; SCR-SCN-04 hiện bản ghi đó kèm `scan.error.cmndExpired`. |
| BR-SCN-22 | Không lưu chữ đọc được | Máy chủ của tác tử không ghi chữ đọc được (họ tên, ngày sinh, số giấy tờ) vào kho lưu hay log sau khi trả kết quả cho app. |
| BR-SCN-38 | Không ghi ảnh vào thư viện | App giữ ảnh chụp ở SCR-SCN-07 trong bộ nhớ riêng của app và không ghi ảnh đó vào thư viện ảnh của hệ điều hành. |

### Nhóm D — Họ tên được tách theo một quy tắc, và mỗi người vào khối đúng loại khách

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-SCN-23 | Tách họ tên | Khi giấy tờ ghi họ tên thành một chuỗi, hệ thống lấy từ đầu làm `lastName` và phần còn lại làm `firstAndMiddleName`. Khi hai từ đầu, sau chuẩn hoá GBR-PAX-10, có trong `compoundSurnames`, hệ thống lấy hai từ đầu làm `lastName`. |
| BR-SCN-24 | Cờ họ hai chữ | Khi BR-SCN-23 lấy hai từ làm `lastName`, SCR-SCN-04 gắn `scan.review.checkSurname` cho ô Họ. |
| BR-SCN-25 | Giấy có ô họ riêng | Khi giấy tờ in họ và tên ở hai ô riêng, hệ thống giữ cách tách của giấy tờ và không áp BR-SCN-23. |
| BR-SCN-26 | Trường hợp A lệch loại khách | Khi tuổi tính theo GBR-PAX-06 không thuộc khoảng tuổi của khối đang quét, SCR-SCN-04 hiện `scan.review.wrongBlock`, một lựa chọn `scan.review.moveTo` cho mỗi khối trống cùng loại khách, và lựa chọn `scan.review.keepBlock`. |
| BR-SCN-27 | Trường hợp A không có khối khớp | Khi BR-SCN-26 áp dụng và đơn không còn khối trống cùng loại khách, SCR-SCN-04 hiện `scan.review.noMatchingBlock` và lựa chọn `scan.review.keepBlock`. |
| BR-SCN-28 | Trường hợp B gán khối | Hệ thống gán lần lượt từng bản ghi có ngày sinh vào một khối trống cùng loại khách: khối đã bấm `scan.action.start` được xét trước, rồi tới khối có số nhỏ nhất. |
| BR-SCN-29 | Bản ghi thiếu ngày sinh | Bản ghi không có ngày sinh không được gán tự động; SCR-SCN-04 xếp bản ghi đó vào nhóm `scan.review.notFilledTitle` kèm `scan.review.reason.noDob`. |
| BR-SCN-30 | Người thừa | Bản ghi có ngày sinh nhưng không còn khối trống cùng loại khách được xếp vào nhóm `scan.review.notFilledTitle` kèm `scan.review.noMatchingBlock`, và SCR-SCN-04 hiện `scan.review.extraPeople`. |
| BR-SCN-31 | Đổi khối | Người dùng chọn khối cho một bản ghi trong danh sách mọi khối của đơn (`scan.review.chooseBlock`); khi khối được chọn đang gán cho bản ghi khác, bản ghi kia chuyển sang nhóm `scan.review.notFilledTitle`. |
| BR-SCN-32 | Bỏ người | Người dùng bỏ một bản ghi bằng `scan.review.remove`; bản ghi bị bỏ không được điền và không hiện lại trong lượt đó. |
| BR-SCN-40 | Khoá khi lệch loại khách | Khi SCR-SCN-04 hiện `scan.review.wrongBlock` ở trường hợp A, nút `pax.action.confirm` và `scan.action.later` chỉ hoạt động sau khi người dùng chọn `scan.review.moveTo` hoặc `scan.review.keepBlock`. |
| BR-SCN-41 | Khối khác loại ở trường hợp B | Khi người dùng chọn cho một bản ghi một khối khác loại khách với tuổi tính theo GBR-PAX-06, thẻ của bản ghi hiện `scan.review.wrongBlock` cho khối đó. |

### Nhóm E — Giá trị chỉ vào khối sau khi người dùng đã xem trên màn soát

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-SCN-33 | Chạm một trường | Ở SCR-SCN-04, người dùng chạm một trường để chọn `scan.review.fieldOk` hoặc `scan.review.fieldClear`; `scan.review.fieldClear` bỏ giá trị đó khỏi bản ghi. |
| BR-SCN-34 | Điều kiện xác nhận | Nút `pax.action.confirm` của một bản ghi và nút `scan.review.confirmAll` chỉ hoạt động khi mọi trường gắn `scan.review.lowConfidence` hoặc `scan.review.checkSurname` của các bản ghi được xác nhận đã được chọn `scan.review.fieldOk` hoặc `scan.review.fieldClear`. |
| BR-SCN-35 | Xác nhận | Khi người dùng xác nhận, hệ thống ghi giá trị vào khối được gán theo GBR-PAX-23, GBR-PAX-35, với `fieldSource` `scan_qr` (A) hoặc `scan_image` (B), `confirmed = true`. Quét lại đúng giấy tờ vào khối đang chờ xác nhận (BR-SCN-36) thì trường trùng kết quả đọc cũng chuyển `confirmed = true`. |
| BR-SCN-36 | Điền trước, kiểm sau | Khi người dùng chọn `scan.action.later`, hệ thống ghi giá trị như BR-SCN-35 với `confirmed = false`. Tới khi mọi trường của khối được xác nhận, `scan.action.reviewAgain` mở SCR-SCN-04 với một thẻ mang giá trị đang có trong khối. |
| BR-SCN-37 | Đóng không điền | `scan.action.cancel`, `scan.action.rescan` và `scan.action.manual` đóng màn đang mở mà không ghi giá trị nào vào khối. |
| BR-SCN-39 | Đích của Quét lại | `scan.action.rescan` mở SCR-SCN-03 cho khối đã bấm `scan.action.start` khi lượt trước là trường hợp A, và mở SCR-SCN-06 khi lượt trước là trường hợp B. |
| BR-SCN-42 | Bỏ giá trị ở màn mở lại | Ở SCR-SCN-04 mở bằng `scan.action.reviewAgain`, khi người dùng bấm `pax.action.confirm`, trường đã chọn `scan.review.fieldClear` bị xoá khỏi khối kèm `pax.hint.fillManually` theo GBR-PAX-24; các trường `confirmed = false` còn lại chuyển `confirmed = true`. |
| BR-SCN-43 | Cờ ở màn mở lại | Ở SCR-SCN-04 mở bằng `scan.action.reviewAgain`, chỉ trường còn `confirmed = false` giữ cờ `scan.review.lowConfidence` hoặc `scan.review.checkSurname` của bản ghi. Màn này không mang lựa chọn `scan.review.fieldOk`, `scan.review.fieldClear` của lượt soát trước. |
| BR-SCN-44 | Nơi giữ bản ghi | App giữ `scanSession` và bản ghi trong bộ nhớ của app, không ghi xuống bộ nhớ lâu dài của thiết bị. App xoá chúng khi lượt quét đóng; sau `scan.action.later`, khi mọi trường của khối được xác nhận. |

Trường hợp A và B dùng chung GBR-PAX-19 → GBR-PAX-30, GBR-PAX-35. Ảnh chụp ở SCR-SCN-07 thuộc GBR-PAX-28 và BR-SCN-38; ảnh chọn từ thư viện: bản sao mà app đọc hoặc gửi đi thuộc GBR-PAX-28, ảnh gốc trong thư viện của người dùng giữ nguyên.

## Acceptance Criteria

> **Bối cảnh chung:** Bối cảnh chung của overview (chuyến HAN → SGN khởi hành 07/01/2027, Vietjet, một chiều; 2 người lớn, 1 trẻ em, 1 em bé; HK1 NGUYỄN VĂN MẪU 12/03/1988 Nam 001099000000 · HK2 TRẦN THỊ MẪU 05/08/1990 Nữ 001190000000 · HK3 NGUYỄN MINH MẪU 02/05/2018 Nam 001218000000 · HK4 NGUYỄN AN MẪU 10/10/2025 Nữ 001225000000), cộng: app Android; `flag_pax_c1`, `flag_pax_scan`, `flag_pax_scan_image` bật; thiết bị đã có `consentRecord` của bản A và bản B; quyền camera đã cấp; bốn khối trống; `compoundSurnames` có TON THAT; `scanTimeoutSec` = 20; `scanAiTimeoutSec` = 10; `scanAiBlankBelow` = 0,5 và `scanAiConfirmBelow` = 0,85 (giá trị minh hoạ). Giấy tờ và ảnh giả:
> - G1: CCCD gắn chip mẫu 2021 của HK1 (mã QR). G2: thẻ căn cước mẫu 2024 của HK2 (mã QR).
> - G3: ảnh giấy khai sinh của HK3; tác tử trả ngày sinh 02/05/2018 với độ tin cậy 0,7, các trường khác từ 0,9.
> - G4: ảnh trang thông tin hộ chiếu của HK2: ô Họ "TRẦN", ô Tên "THỊ MẪU", số B0000000.
> - G5: ảnh CMND, số 000000000. G6: thẻ căn cước mẫu 2024 của TÔN THẤT MINH MẪU, 01/01/1980, Nam, 001080000000 (mã QR).
> - G7: CCCD gắn chip của NGUYỄN HOÀNG MẪU, 02/05/2012, Nam, 001212000000 (mã QR; 14 tuổi vào ngày bay).
> - G8: ảnh ghi chú viết tay 4 dòng theo thứ tự HK1, HK2, HK3, HK4; dòng HK1 ghi ngày sinh "12/3/1988" và số "001 099 000 000".
> - G9: G8 thêm dòng thứ 5 "Lê Văn Mẫu 20/11/1975 nam 001075000000". G10: ảnh mờ.
> - G11: ảnh mặt trước CCCD của HK1, vùng giới tính bị loá; tác tử trả giới tính với độ tin cậy 0,3.
> - G12: mã QR của một trang web. G13: ảnh ghi chú "Nguyễn Minh Mẫu, 8 tuổi". G14: ảnh ghi chú "Nguyễn Văn Mẫu 12/03/88 nam".

### Nhóm A — Nút quét hiện theo cờ và nền tảng, đồng ý hỏi riêng cho từng trường hợp

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCN-01 | Bối cảnh chung | Người dùng vào bước 1 | Hàng nút cách điền của cả bốn khối có nút "Quét giấy tờ" (BR-SCN-01, US-SCN-01) |
| AC-SCN-02 | Bối cảnh chung, trình duyệt desktop; `scanEnabledPlatforms` = iOS, Android | Người dùng vào bước 1 | Không khối nào có nút "Quét giấy tờ" (BR-SCN-01) |
| AC-SCN-03 | Bối cảnh chung | Người dùng bấm "Quét giấy tờ" ở khối 1 | SCR-SCN-06 hiện ba lựa chọn "Quét mã QR trên thẻ", "Chụp ảnh giấy tờ hoặc ghi chú", "Chọn ảnh có sẵn" (BR-SCN-02) |
| AC-SCN-04 | `flag_pax_scan_image` tắt | Người dùng bấm "Quét giấy tờ" ở khối 1 | Camera quét mã QR (SCR-SCN-03) mở ngay; SCR-SCN-06 không hiện (BR-SCN-02) |
| AC-SCN-05 | Thiết bị có `consentRecord` bản A, chưa có bản B | Người dùng chọn "Chọn ảnh có sẵn" | Màn đồng ý bản B hiện; ô `scan.consent.checkboxImage` không chọn; nút "Bắt đầu quét" không hoạt động (BR-SCN-03, BR-SCN-04, GBR-PAX-25, US-SCN-08) |
| AC-SCN-06 | Như AC-SCN-05 | Người dùng chọn ô đồng ý rồi bấm "Bắt đầu quét" | Hệ thống lưu `consentRecord` với `consentTextVersion.scanImage` = 1 và mở bộ chọn ảnh của hệ điều hành (BR-SCN-03, GBR-PAX-26) |
| AC-SCN-07 | Như AC-SCN-05 | Người dùng chọn "Quét mã QR trên thẻ" | Camera quét mã QR mở ngay, không qua màn đồng ý (BR-SCN-03) |
| AC-SCN-08 | Quyền camera bị từ chối | Người dùng chọn "Quét mã QR trên thẻ" | SCR-SCN-03 hiện `scan.error.cameraDenied` với ba nút "Mở Cài đặt", "Nhập tay", "Chọn ảnh có sẵn" (BR-SCN-05, US-SCN-07) |
| AC-SCN-09 | Quyền camera bị từ chối; `flag_pax_scan_image` tắt | Người dùng bấm "Quét giấy tờ" ở khối 1 | SCR-SCN-03 hiện `scan.error.cameraDenied` với hai nút "Mở Cài đặt", "Nhập tay" (BR-SCN-05) |

### Nhóm B — Trường hợp A giải mã trên thiết bị và điền một khối

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCN-10 | Camera quét mã QR mở cho khối 1; QC ghi log mạng | Người dùng đưa G1 vào khung | SCR-SCN-04 dạng một khối hiện Họ NGUYỄN, Tên đệm và tên VĂN MẪU, 12/03/1988, Nam, 001099000000 và dòng "Tên in trên vé: NGUYEN / VAN MAU"; log mạng không có yêu cầu nào trong lượt (BR-SCN-06, BR-SCN-23, US-SCN-01) |
| AC-SCN-11 | Camera quét mã QR đang mở | Người dùng đưa G12 vào khung | Hiện `scan.error.unrecognized`; camera vẫn quét (BR-SCN-07) |
| AC-SCN-12 | Camera quét mã QR mở cho khối 1 | 20 giây trôi qua, không có mã nào trong khung | Hiện `scan.camera.noCode` với hai nút "Nhập tay", "Chụp ảnh giấy tờ hoặc ghi chú" (BR-SCN-08) |
| AC-SCN-13 | Như AC-SCN-12; `flag_pax_scan_image` tắt | 20 giây trôi qua, không có mã | Hiện `scan.camera.noCode` với một nút "Nhập tay" (BR-SCN-08) |
| AC-SCN-14 | Người dùng bấm "Quét giấy tờ" ở khối 2 | Người dùng quét G2 rồi bấm "Xác nhận" | Khối 2 có dữ liệu của HK2; khối 1, 3, 4 vẫn trống (BR-SCN-09) |

### Nhóm C — Trường hợp B gửi một ảnh và chỉ nhận giá trị có trong ảnh

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCN-15 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn "Chụp ảnh giấy tờ hoặc ghi chú", chụp G8 | App gửi một ảnh; SCR-SCN-07 hiện "AI đang đọc ảnh…" (BR-SCN-10, BR-SCN-11) |
| AC-SCN-16 | QC ghi log mạng | Người dùng chọn G8 bằng "Chọn ảnh có sẵn" | Mọi yêu cầu có ảnh đi tới máy chủ thuộc `approvedProcessingHosts` (BR-SCN-11, GBR-PAX-27) |
| AC-SCN-17 | Thiết bị mất mạng | Người dùng chọn G8 bằng "Chọn ảnh có sẵn" | Không có yêu cầu gửi ảnh; hiện `scan.error.offline` với "Thử lại", "Nhập tay" (BR-SCN-11) |
| AC-SCN-18 | Người dùng đã chọn G8 bằng "Chọn ảnh có sẵn"; tác tử chưa trả kết quả | 10 giây trôi qua kể từ lúc gửi ảnh | App huỷ yêu cầu, hiện `scan.error.aiTimeout` với "Thử lại", "Nhập tay"; thư mục tạm của app không còn tệp ảnh; bấm "Thử lại" mở lại bộ chọn ảnh (BR-SCN-12, GBR-PAX-28) |
| AC-SCN-19 | Bối cảnh chung | Người dùng chọn G10 | Hiện `scan.error.blurry` với "Quét lại", "Nhập tay" (BR-SCN-14) |
| AC-SCN-20 | Bối cảnh chung | Người dùng chọn một ảnh phong cảnh | Hiện `scan.error.noPassenger` với "Quét lại", "Nhập tay" (BR-SCN-15) |
| AC-SCN-21 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn G8 | SCR-SCN-04 dạng nhiều người hiện "Đọc được 4 người", bốn bản ghi theo thứ tự dòng của ghi chú; event `scan_result` có `docType = note`, `paxCount = 4` (BR-SCN-13, BR-SCN-16, US-SCN-03) |
| AC-SCN-22 | Bối cảnh chung | Người dùng chọn G13 | Bản ghi có ngày sinh trống và giới tính trống, nằm ở nhóm "Chưa điền" kèm `scan.review.reason.noDob` (BR-SCN-17, BR-SCN-29) |
| AC-SCN-23 | Như AC-SCN-21 | Người dùng xem bản ghi của HK1 | Ngày sinh hiện 12/03/1988 (BR-SCN-18) |
| AC-SCN-24 | Bối cảnh chung | Người dùng chọn G14 | Ngày sinh của bản ghi trống (BR-SCN-18) |
| AC-SCN-25 | Như AC-SCN-21 | Người dùng xem bản ghi của HK1 | Số giấy tờ hiện 001099000000 (BR-SCN-19) |
| AC-SCN-26 | Bối cảnh chung, bấm ở khối 3 | Người dùng chọn G3 | Ngày sinh 02/05/2018 gắn `scan.review.lowConfidence`; nút "Xác nhận" không hoạt động; màn hiện `scan.review.mustCheck` với k = 1 ("Còn 1 thông tin cần kiểm") (BR-SCN-20, BR-SCN-34, US-SCN-02, US-SCN-05) |
| AC-SCN-27 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn G11 rồi bấm "Xác nhận" | Khối 1 có bốn trường từ ảnh; ô giới tính trống kèm `pax.hint.fillManually` (BR-SCN-17, GBR-PAX-24) |
| AC-SCN-28 | Bối cảnh chung | Người dùng chọn G5 | Bản ghi nằm ở nhóm "Chưa điền" kèm `scan.error.cmndExpired`; bản ghi không có nút "Chọn khối" (BR-SCN-21) |
| AC-SCN-29 | Một lượt đọc G8 vừa xong | QC kiểm kho lưu và log của máy chủ tác tử | Không có họ tên, ngày sinh, số giấy tờ của lượt đó (BR-SCN-22) |
| AC-SCN-51 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn "Chụp ảnh giấy tờ hoặc ghi chú", chụp G8, rồi bấm "Xác nhận 4 người" | Thư viện ảnh của máy không có ảnh mới (BR-SCN-38, GBR-PAX-28) |

### Nhóm D — Họ tên tách theo một quy tắc, mỗi người vào khối đúng loại khách

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCN-30 | Bối cảnh chung, bấm ở khối 1 | Người dùng quét G6 | Họ TÔN THẤT, Tên đệm và tên MINH MẪU; ô Họ gắn `scan.review.checkSurname` (BR-SCN-23, BR-SCN-24) |
| AC-SCN-31 | Bối cảnh chung, bấm ở khối 2 | Người dùng chọn G4 | Họ TRẦN, Tên đệm và tên THỊ MẪU, số B0000000; ô Họ không gắn `scan.review.checkSurname` (BR-SCN-25) |
| AC-SCN-32 | Bối cảnh chung, bấm ở khối 3 (trẻ em) | Người dùng quét G7 | Hiện `scan.review.wrongBlock` với 14 tuổi, Người lớn; ba lựa chọn "Điền vào Hành khách 1 · Người lớn", "Điền vào Hành khách 2 · Người lớn", "Vẫn điền vào Hành khách 3"; nút "Xác nhận" và "Điền trước, kiểm sau" chưa hoạt động (BR-SCN-26, BR-SCN-40, US-SCN-06) |
| AC-SCN-33 | Như AC-SCN-32 | Người dùng chọn "Điền vào Hành khách 2 · Người lớn" rồi "Xác nhận" | Nút "Xác nhận" hoạt động sau khi chọn; khối 2 có dữ liệu của G7; khối 3 vẫn trống (BR-SCN-26, BR-SCN-40, BR-SCN-35) |
| AC-SCN-34 | Như AC-SCN-32 | Người dùng chọn "Vẫn điền vào Hành khách 3" rồi "Xác nhận" | Nút "Xác nhận" hoạt động sau khi chọn; khối 3 có dữ liệu của G7 và hiện `pax.error.ageMismatch` (BR-SCN-26, BR-SCN-40, GBR-PAX-22) |
| AC-SCN-35 | Khối 1, 2 đã có dữ liệu; bấm ở khối 3 | Người dùng quét G7 | Hiện `scan.review.noMatchingBlock` với Người lớn và một lựa chọn "Vẫn điền vào Hành khách 3" (BR-SCN-27) |
| AC-SCN-36 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn G8 | HK1 gán Hành khách 1, HK2 gán Hành khách 2, HK3 gán Hành khách 3, HK4 gán Hành khách 4 (BR-SCN-28, US-SCN-03) |
| AC-SCN-37 | Bối cảnh chung, bấm ở khối 2 | Người dùng chọn G4 | Bản ghi HK2 gán Hành khách 2, không gán Hành khách 1 (BR-SCN-28) |
| AC-SCN-38 | Bối cảnh chung, bấm ở khối 1 | Người dùng chọn G9 | Màn hiện `scan.review.extraPeople` "Ảnh có 5 người, đơn còn 4 khối trống. Người chưa có khối sẽ không được điền."; bản ghi Lê Văn Mẫu nằm ở nhóm "Chưa điền" kèm "Đơn không còn khối trống cho Người lớn." (BR-SCN-30, US-SCN-04) |
| AC-SCN-39 | Như AC-SCN-38 | Người dùng bấm "Xác nhận 4 người" | Bốn khối có dữ liệu HK1 → HK4; không khối nào có dữ liệu của Lê Văn Mẫu (BR-SCN-30, BR-SCN-35) |
| AC-SCN-40 | Như AC-SCN-38 | Người dùng chọn Hành khách 1 cho bản ghi Lê Văn Mẫu | Lê Văn Mẫu gán Hành khách 1; thẻ không hiện `scan.review.wrongBlock`; bản ghi HK1 chuyển sang nhóm "Chưa điền" (BR-SCN-31, BR-SCN-41) |
| AC-SCN-41 | Như AC-SCN-38 | Người dùng bấm "Bỏ người này" ở bản ghi Lê Văn Mẫu | Bản ghi biến khỏi màn; nút cuối màn là "Xác nhận 4 người" (BR-SCN-32) |
| AC-SCN-54 | Như AC-SCN-21 | Người dùng chọn "Điền vào Hành khách 3 · Trẻ em" cho bản ghi HK1 | Thẻ HK1 hiện "Người này 38 tuổi vào ngày bay, là Người lớn. Hành khách 3 dành cho Trẻ em 2–11 tuổi."; bản ghi HK3 chuyển sang nhóm "Chưa điền" (BR-SCN-41, BR-SCN-31) |

### Nhóm E — Giá trị chỉ vào khối sau khi người dùng đã xem

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCN-42 | Như AC-SCN-26 | Người dùng chạm ngày sinh, chọn "Đúng" | Nút "Xác nhận" hoạt động (BR-SCN-33, BR-SCN-34) |
| AC-SCN-43 | Như AC-SCN-26 | Người dùng chạm ngày sinh, chọn "Bỏ giá trị này, tôi tự nhập", rồi bấm "Xác nhận" | Khối 3: ngày sinh trống kèm `pax.hint.fillManually`; bốn trường còn lại có `fieldSource = scan_image`, `confirmed = true` (BR-SCN-33, BR-SCN-35) |
| AC-SCN-44 | Như AC-SCN-10 | Người dùng bấm "Xác nhận" | Năm trường của khối 1 có `fieldSource = scan_qr`, `confirmed = true` (BR-SCN-35, US-SCN-01); khối 1 hiện nhãn "Điền từ giấy tờ" (UI/UX Notes) |
| AC-SCN-45 | Như AC-SCN-21 | Người dùng bấm "Xác nhận 4 người" | Bốn khối có dữ liệu của HK1 → HK4, `fieldSource = scan_image`, `confirmed = true` (BR-SCN-35) |
| AC-SCN-46 | Khối 2 có Tên đệm và tên "THI MAUU" do người dùng gõ | Người dùng quét G2 | SCR-SCN-04 hiện THỊ MẪU, "Đang có: THI MAUU" và lựa chọn "Thay thông tin đã nhập"; chọn rồi bấm "Xác nhận" thì ô thành THỊ MẪU (BR-SCN-35, GBR-PAX-23, GBR-PAX-35) |
| AC-SCN-47 | Như AC-SCN-10 | Người dùng bấm "Điền trước, kiểm sau", rồi bấm `Tiếp tục` ở form | Khối 1 có giá trị G1 với nhãn "Chưa xác nhận" và nút "Kiểm tra thông tin đã quét"; màn ở lại bước 1 với `pax.error.unconfirmed` (BR-SCN-36, GBR-PAX-21) |
| AC-SCN-48 | Như AC-SCN-47 | Người dùng bấm "Kiểm tra thông tin đã quét", rồi "Xác nhận" | SCR-SCN-04 mở lại với giá trị G1; sau xác nhận, năm trường có `confirmed = true` (BR-SCN-36, BR-SCN-42) |
| AC-SCN-49 | Camera quét mã QR mở cho khối 1 | Người dùng bấm "Nhập tay" | Camera đóng; khối 1 trống (BR-SCN-37, US-SCN-07); focus ở ô Họ của khối 1 (UI/UX Notes) |
| AC-SCN-50 | Như AC-SCN-10 | Người dùng bấm "Quét lại" | Khối 1 trống; camera quét mã QR mở lại với dòng "Đang quét cho Hành khách 1 · Người lớn" (BR-SCN-37, BR-SCN-39) |
| AC-SCN-52 | Như AC-SCN-21 | Người dùng bấm "Quét lại" | Bốn khối trống; bảng "Chọn cách quét" mở với ba lựa chọn (BR-SCN-37, BR-SCN-39) |
| AC-SCN-53 | Camera quét mã QR mở cho khối 1 | Người dùng bấm "Huỷ" | Camera đóng; form bước 1 hiện lại; khối 1 trống (BR-SCN-37) |
| AC-SCN-55 | Như AC-SCN-21 | Người dùng bấm "Huỷ" ở màn soát | Màn soát đóng; bốn khối trống (BR-SCN-37) |
| AC-SCN-56 | Pha chụp của SCR-SCN-07 mở cho khối 1 | Người dùng bấm "Nhập tay" | Camera đóng; không có yêu cầu gửi ảnh; khối 1 trống (BR-SCN-37, US-SCN-07); focus ở ô Họ của khối 1 (UI/UX Notes) |
| AC-SCN-57 | Như AC-SCN-47: khối 1 có giá trị G1, `confirmed = false` | Người dùng bấm "Quét giấy tờ" ở khối 1, quét lại G1, bấm "Xác nhận" | Năm trường của khối 1 giữ giá trị G1, `fieldSource = scan_qr`, `confirmed = true`; nút "Kiểm tra thông tin đã quét" mất (BR-SCN-35, BR-SCN-36, GBR-PAX-23) |
| AC-SCN-58 | Như AC-SCN-46 | Người dùng chọn "Thay thông tin đã nhập" rồi bấm "Điền trước, kiểm sau" | Ô Tên đệm và tên thành THỊ MẪU, `fieldSource = scan_qr`, `confirmed = false` (GBR-PAX-35, BR-SCN-36) |
| AC-SCN-59 | Như AC-SCN-26; người dùng đã bấm "Điền trước, kiểm sau" | Người dùng bấm "Kiểm tra thông tin đã quét" ở khối 3, chạm ngày sinh, chọn "Bỏ giá trị này, tôi tự nhập", bấm "Xác nhận" | Màn soát mở lại với ngày sinh gắn `scan.review.lowConfidence`; sau xác nhận, ô ngày sinh khối 3 trống kèm `pax.hint.fillManually`, bốn trường còn lại `confirmed = true`, nút "Kiểm tra thông tin đã quét" mất (BR-SCN-42, BR-SCN-43, BR-SCN-36, GBR-PAX-35) |
| AC-SCN-60 | Bối cảnh chung, bấm ở khối 1; người dùng quét G6, bấm "Điền trước, kiểm sau", rồi sửa tay ô Họ khối 1 thành TON THAT | Người dùng bấm "Kiểm tra thông tin đã quét" | Thẻ của khối 1 hiện Họ TON THAT; ô Họ không gắn `scan.review.checkSurname`; nút "Xác nhận" hoạt động (BR-SCN-36, BR-SCN-43, BR-SCN-34) |
| AC-SCN-61 | Ba thời điểm: sau AC-SCN-45, sau AC-SCN-47, sau AC-SCN-48 | QC kiểm bộ nhớ lâu dài của app (tệp, cơ sở dữ liệu trên máy) | Không có `scanSession` hay bản ghi của lượt quét (BR-SCN-44) |
| AC-SCN-62 | Như AC-SCN-26; người dùng chạm ngày sinh, chọn "Bỏ giá trị này, tôi tự nhập", bấm "Điền trước, kiểm sau", rồi gõ 02/05/2018 vào ô ngày sinh khối 3 | Người dùng bấm "Kiểm tra thông tin đã quét" ở khối 3, rồi "Xác nhận" | Thẻ hiện ngày sinh 02/05/2018, không gắn cờ; sau xác nhận, ô ngày sinh khối 3 giữ 02/05/2018 với `fieldSource = typed`, bốn trường còn lại `confirmed = true`, nút "Kiểm tra thông tin đã quét" mất (BR-SCN-42, BR-SCN-43, BR-SCN-36) |
| AC-SCN-63 | Như AC-SCN-26; người dùng chạm ngày sinh, chọn "Đúng", rồi bấm "Điền trước, kiểm sau" | Người dùng bấm "Kiểm tra thông tin đã quét" ở khối 3 | Ngày sinh gắn `scan.review.lowConfidence`, chưa có lựa chọn nào; màn hiện `scan.review.mustCheck` với k = 1; nút "Xác nhận" không hoạt động (BR-SCN-43, BR-SCN-34) |

### Bản đồ phủ (BR → AC · US → AC)

| Mã | AC |
|---|---|
| BR-SCN-01 | AC-SCN-01, AC-SCN-02 |
| BR-SCN-02 | AC-SCN-03, AC-SCN-04 |
| BR-SCN-03 | AC-SCN-05, AC-SCN-06, AC-SCN-07 |
| BR-SCN-04 | AC-SCN-05 |
| BR-SCN-05 | AC-SCN-08, AC-SCN-09 |
| BR-SCN-06 | AC-SCN-10 |
| BR-SCN-07 | AC-SCN-11 |
| BR-SCN-08 | AC-SCN-12, AC-SCN-13 |
| BR-SCN-09 | AC-SCN-14 |
| BR-SCN-10 | AC-SCN-15 |
| BR-SCN-11 | AC-SCN-15, AC-SCN-16, AC-SCN-17 |
| BR-SCN-12 | AC-SCN-18 |
| BR-SCN-13 | AC-SCN-21 |
| BR-SCN-14 | AC-SCN-19 |
| BR-SCN-15 | AC-SCN-20 |
| BR-SCN-16 | AC-SCN-21 |
| BR-SCN-17 | AC-SCN-22, AC-SCN-27 |
| BR-SCN-18 | AC-SCN-23, AC-SCN-24 |
| BR-SCN-19 | AC-SCN-25 |
| BR-SCN-20 | AC-SCN-26 |
| BR-SCN-21 | AC-SCN-28 |
| BR-SCN-22 | AC-SCN-29 |
| BR-SCN-23 | AC-SCN-10, AC-SCN-30 |
| BR-SCN-24 | AC-SCN-30 |
| BR-SCN-25 | AC-SCN-31 |
| BR-SCN-26 | AC-SCN-32, AC-SCN-33, AC-SCN-34 |
| BR-SCN-27 | AC-SCN-35 |
| BR-SCN-28 | AC-SCN-36, AC-SCN-37 |
| BR-SCN-29 | AC-SCN-22 |
| BR-SCN-30 | AC-SCN-38, AC-SCN-39 |
| BR-SCN-31 | AC-SCN-40, AC-SCN-54 |
| BR-SCN-32 | AC-SCN-41 |
| BR-SCN-33 | AC-SCN-42, AC-SCN-43 |
| BR-SCN-34 | AC-SCN-26, AC-SCN-42, AC-SCN-60, AC-SCN-63 |
| BR-SCN-35 | AC-SCN-33, AC-SCN-39, AC-SCN-43, AC-SCN-44, AC-SCN-45, AC-SCN-46, AC-SCN-57 |
| BR-SCN-36 | AC-SCN-47, AC-SCN-48, AC-SCN-57, AC-SCN-58, AC-SCN-59, AC-SCN-60, AC-SCN-62 |
| BR-SCN-37 | AC-SCN-49, AC-SCN-50, AC-SCN-52, AC-SCN-53, AC-SCN-55, AC-SCN-56 |
| BR-SCN-38 | AC-SCN-51 |
| BR-SCN-39 | AC-SCN-50, AC-SCN-52 |
| BR-SCN-40 | AC-SCN-32, AC-SCN-33, AC-SCN-34 |
| BR-SCN-41 | AC-SCN-40, AC-SCN-54 |
| BR-SCN-42 | AC-SCN-48, AC-SCN-59, AC-SCN-62 |
| BR-SCN-43 | AC-SCN-59, AC-SCN-60, AC-SCN-62, AC-SCN-63 |
| BR-SCN-44 | AC-SCN-61 |
| US-SCN-01 | AC-SCN-01, AC-SCN-10, AC-SCN-44 |
| US-SCN-02 | AC-SCN-26 |
| US-SCN-03 | AC-SCN-21, AC-SCN-36 |
| US-SCN-04 | AC-SCN-38 |
| US-SCN-05 | AC-SCN-26 |
| US-SCN-06 | AC-SCN-32 |
| US-SCN-07 | AC-SCN-08, AC-SCN-49, AC-SCN-56 |
| US-SCN-08 | AC-SCN-05 |

## Data Model & Validation

### Data Model

Bản ghi và `scanSession` chỉ nằm trong bộ nhớ của app: trong lượt quét, và sau "Điền trước, kiểm sau" thì tới khi mọi trường của khối được xác nhận (BR-SCN-44); máy chủ không lưu (BR-SCN-22). Trường của khối hành khách ở overview, gồm `fieldSource`, `confirmed`, `originalSource`, `edited`.

| Trường | Kiểu | Bắt buộc | Mô tả | Mục đích thu thập |
|---|---|---|---|---|
| `scanSession.method` | Enum `qr`, `image` | Có | Trường hợp A hoặc B | Chọn `fieldSource`, tách báo cáo theo cách vào |
| `scanSession.imageSource` | Enum `photo`, `library` | Có với `image` | Ảnh chụp mới hay chọn có sẵn | Báo cáo TN-2 nhánh B |
| `scanSession.originPaxIndex` | Number | Có | Khối đã bấm `scan.action.start` | BR-SCN-09, BR-SCN-28 |
| `scanSession.docType` | Enum `cccd_chip`, `can_cuoc`, `passport`, `birth_cert`, `note`, `cmnd`, `other` | Có | Loại giấy tờ hoặc ảnh | BR-SCN-13, BR-SCN-21; tỷ lệ đọc theo loại |
| `scanRecord.order` | Number | Có | Thứ tự người trong ảnh; bằng 1 với mã QR | BR-SCN-16, BR-SCN-28 |
| `scanRecord.fields` | Năm trường của GBR-PAX-29, mỗi trường có `value`, `confidence` (0 tới 1; bằng 1 với mã QR), `flag` (`none`, `lowConfidence`, `checkSurname`), `reviewed` (Boolean) | Có | Giá trị đọc được | Điền khối sau xác nhận |
| `scanRecord.assignedPaxIndex` | Ref → `paxIndex` hoặc rỗng | Không | Khối được gán | BR-SCN-26 → BR-SCN-31 |
| `scanRecord.status` | Enum `assigned`, `notFilled`, `removed`, `cmnd` | Có | Trạng thái của bản ghi trên màn soát | BR-SCN-21, BR-SCN-29 → BR-SCN-32 |
| `consentRecord` (overview) | Thêm giá trị cách điền `scan_qr`, `scan_image` | Có | Một bản ghi cho mỗi trường hợp | BR-SCN-03 |

### Validation Rules

Tính năng này không có VR riêng. Giá trị quét vào khối đi qua VR-PAX-01 → VR-PAX-09 theo GBR-PAX-22 (AC-SCN-34). Ô tên không có chữ cái nào bị VR-PAX-01, VR-PAX-02 chặn, kể cả khi giá trị đến từ quét (GBR-PAX-14, AC-PAX-54).

## Wireframes

- Luồng và đặc tả màn hình: `WF-SCN-quet-giay-to-ai.md` (SCR-SCN-01 → SCR-SCN-07).
- Prototype: `mockup/quet-giay-to-ai.html`; ảnh chụp trong `mockup/png/`.

## UI/UX Notes

- Nút `scan.action.start` có biểu tượng camera và chữ; vùng chạm cao từ 48px; đặt trong hàng nút cách điền theo DL-WF-PAX-02.
- SCR-SCN-06 là bảng trượt từ dưới lên; hai lựa chọn của trường hợp B có dòng mô tả `scan.method.imageHint`.
- SCR-SCN-03 có khung vuông giữa màn, dòng `scan.camera.scanningFor` phía trên khung, `scan.camera.hint` phía dưới; điện thoại rung nhẹ khi đọc được mã.
- Trình đọc màn hình đọc nút quét bằng `scan.a11y.startFor`; khi giải mã được mã QR, app đọc `scan.a11y.codeRead`. Ở SCR-SCN-04, dòng giới tính có nhãn `pax.label.gender`.
- SCR-SCN-04 hiện dòng `pax.label.ticketName` dưới họ tên của mỗi bản ghi, tính theo GBR-PAX-10.
- Trường gắn cờ ở SCR-SCN-04 có viền cam, biểu tượng chấm than và chữ `scan.review.lowConfidence` hoặc `scan.review.checkSurname`; trạng thái có cả hình và chữ.
- Nút xác nhận bị khoá theo BR-SCN-34 có dòng `scan.review.mustCheck` ngay trên nút.
- Dạng nhiều người: hộp `scan.review.extraPeople` nằm đầu màn, dưới `scan.review.found`. Hộp hiện khi có bản ghi theo BR-SCN-30, hoặc khi nhóm `scan.review.notFilledTitle` có thẻ bị đẩy theo BR-SCN-31 và số bản ghi trên màn, trừ bản ghi đã bỏ, lớn hơn số khối trống lúc mở màn. Mỗi bản ghi là một thẻ; nhóm `scan.review.notFilledTitle` nằm cuối danh sách; nút `scan.review.confirmAll` cố định ở đáy màn.
- Hộp `scan.review.wrongBlock` của trường hợp B (BR-SCN-41) nằm trong thẻ của bản ghi, ngay dưới dòng khối được gán.
- Thẻ bị đẩy sang nhóm `scan.review.notFilledTitle` theo BR-SCN-31 không có dòng lý do; thẻ có nút `scan.review.chooseBlock`.
- SCR-SCN-04 mở lại bằng `scan.action.reviewAgain` (BR-SCN-36, BR-SCN-42, BR-SCN-43) chỉ có một thẻ, của khối đó, với giá trị đang có trong khối; không có `scan.review.found`, `scan.review.extraPeople`, `scan.review.chooseBlock`, `scan.review.currentValue`, `scan.review.remove`, `scan.action.later`, `scan.action.rescan`. Nút chính là `pax.action.confirm`; `scan.action.cancel` đóng màn, khối giữ giá trị chưa xác nhận.
- Sau xác nhận, form cuộn tới khối đầu tiên vừa điền; trình đọc màn hình đọc số khối đã điền. Khối có giá trị quét đã xác nhận hiện nhãn `pax.badge.source.scan` cạnh tiêu đề khối.
- Nút `scan.action.cancel` và `scan.action.manual` của BR-SCN-37: `scan.action.cancel` có ở SCR-SCN-02, SCR-SCN-03, SCR-SCN-04, SCR-SCN-06 và SCR-SCN-07. `scan.action.manual` có ở đáy SCR-SCN-03, ở pha chụp của SCR-SCN-07, trong các hộp lỗi của SCR-SCN-03 và SCR-SCN-07, và là nút chính của SCR-SCN-04 khi không còn bản ghi nào được gán.
- Sau `scan.action.manual`, focus đặt vào ô trống đầu tiên của khối đã bấm `scan.action.start`.

### i18n

| Key | VI | EN |
|---|---|---|
| `scan.action.start` | Quét giấy tờ | Scan ID |
| `scan.a11y.startFor` | Quét giấy tờ cho Hành khách {n} · {type} | Scan ID for Passenger {n} · {type} |
| `scan.a11y.codeRead` | Đã đọc được thẻ | Card read |
| `scan.method.title` | Chọn cách quét | Choose how to scan |
| `scan.method.qr` | Quét mã QR trên thẻ | Scan the QR code on an ID card |
| `scan.method.qrHint` | CCCD gắn chip hoặc thẻ căn cước. Đọc ngay trên điện thoại, không gửi ảnh. | Chip-based citizen ID or ID card. Read on this phone; no photo is sent. |
| `scan.method.photo` | Chụp ảnh giấy tờ hoặc ghi chú | Take a photo of an ID or a note |
| `scan.method.library` | Chọn ảnh có sẵn | Choose an existing photo |
| `scan.method.imageHint` | Ảnh thẻ, hộ chiếu, giấy khai sinh, hoặc ghi chú có thông tin một hay nhiều người. AI đọc trên máy chủ tại Việt Nam. | ID card, passport, birth certificate, or a note with details of one or more people. AI reads it on a server in Vietnam. |
| `scan.consent.title` | Trước khi quét giấy tờ | Before you scan an ID |
| `scan.consent.qrWhat` | Ứng dụng đọc mã QR trên thẻ ngay trên điện thoại này. Hình từ camera không được gửi đi và không được lưu. | The app reads the card's QR code on this phone. Camera images are not sent or stored. |
| `scan.consent.imageWhat` | Ảnh thẻ căn cước, CCCD, CMND là dữ liệu cá nhân nhạy cảm. Ảnh được gửi tới máy chủ đặt tại Việt Nam để AI đọc, rồi bị xoá ngay khi đọc xong. Ảnh không được lưu và không được gửi ra nước ngoài. | ID card photos are sensitive personal data. The photo is sent to a server in Vietnam for AI to read, then deleted as soon as reading ends. It is not stored or sent abroad. |
| `scan.consent.imageOthers` | Ảnh có thể có thông tin của người khác. Chỉ dùng ảnh khi những người đó đã đồng ý. | The photo may hold other people's details. Use it only if they have agreed. |
| `scan.consent.keep` | Chỉ giữ họ, tên đệm và tên, ngày sinh, giới tính, số giấy tờ để đặt vé. Thông tin khác bị bỏ ngay. | Only last name, middle and first name, date of birth, gender and ID number are kept for the booking. Other details are dropped at once. |
| `scan.consent.review` | Bạn xem và xác nhận từng thông tin trước khi dùng. | You check and confirm every detail before it is used. |
| `scan.consent.checkboxQr` | Tôi đồng ý cho ứng dụng đọc mã QR trên thẻ như trên. | I agree to let the app read the card's QR code as described. |
| `scan.consent.checkboxImage` | Tôi đồng ý cho AI đọc ảnh như trên và xác nhận đã được những người có thông tin trong ảnh đồng ý. | I agree to let AI read the photo as described and confirm the people in it have agreed. |
| `scan.action.begin` | Bắt đầu quét | Start scanning |
| `scan.camera.scanningFor` | Đang quét cho Hành khách {n} · {type} | Scanning for Passenger {n} · {type} |
| `scan.camera.hint` | Đưa mã QR trên thẻ vào khung | Place the card's QR code inside the frame |
| `scan.camera.noCode` | Chưa thấy mã QR. CCCD gắn chip có mã ở mặt trước, thẻ căn cước có mã ở mặt sau. | No QR code found yet. Chip-based citizen IDs have it on the front; ID cards have it on the back. |
| `scan.camera.photoHint` | Chụp cả tờ giấy hoặc cả thẻ, đủ sáng, không loá | Capture the whole sheet or card, well lit, without glare |
| `scan.action.capture` | Chụp | Take photo |
| `scan.reading` | AI đang đọc ảnh… | AI is reading the photo… |
| `scan.review.title` | Kiểm tra thông tin đọc được | Check the details read |
| `scan.review.source.qr` | Đọc từ mã QR trên thẻ | Read from the card's QR code |
| `scan.review.source.image` | AI đọc từ ảnh | Read by AI from the photo |
| `scan.review.found` | Đọc được {k} người | {k} people found |
| `scan.review.lowConfidence` | Chưa chắc, chạm để kiểm | Not sure, tap to check |
| `scan.review.checkSurname` | Họ 2 chữ, chạm để kiểm | Two-word last name, tap to check |
| `scan.review.fieldOk` | Đúng | Correct |
| `scan.review.fieldClear` | Bỏ giá trị này, tôi tự nhập | Drop this value, I'll type it |
| `scan.review.mustCheck` | Còn {k} thông tin cần kiểm | {k} details still to check |
| `scan.review.currentValue` | Đang có: {value} | Currently: {value} |
| `scan.review.wrongBlock` | Người này {age} tuổi vào ngày bay, là {type}. Hành khách {n} dành cho {blockType}. | This person is {age} on the departure date, a {type}. Passenger {n} is for a {blockType}. |
| `scan.review.moveTo` | Điền vào Hành khách {n} · {type} | Fill Passenger {n} · {type} |
| `scan.review.keepBlock` | Vẫn điền vào Hành khách {n} | Fill Passenger {n} anyway |
| `scan.review.noMatchingBlock` | Đơn không còn khối trống cho {type}. | No empty {type} block left in this booking. |
| `scan.review.assignedTo` | Điền vào: Hành khách {n} · {type} | Fills: Passenger {n} · {type} |
| `scan.review.chooseBlock` | Chọn khối | Choose a block |
| `scan.review.remove` | Bỏ người này | Remove this person |
| `scan.review.extraPeople` | Ảnh có {k} người, đơn còn {m} khối trống. Người chưa có khối sẽ không được điền. | The photo has {k} people and the booking has {m} empty blocks. People without a block will not be filled. |
| `scan.review.notFilledTitle` | Chưa điền | Not filled |
| `scan.review.reason.noDob` | Chưa đọc được ngày sinh. Chọn khối để điền. | Date of birth not read. Choose a block to fill. |
| `scan.review.confirmAll` | Xác nhận {k} người | Confirm {k} people |
| `scan.action.later` | Điền trước, kiểm sau | Fill now, check later |
| `scan.action.reviewAgain` | Kiểm tra thông tin đã quét | Check scanned details |
| `scan.action.cancel` | Huỷ | Cancel |
| `scan.action.manual` | Nhập tay | Type it in |
| `scan.action.rescan` | Quét lại | Scan again |
| `scan.action.openSettings` | Mở Cài đặt | Open Settings |
| `scan.action.retry` | Thử lại | Try again |
| `scan.error.cameraDenied` | Ứng dụng chưa được dùng camera. Mở Cài đặt để cho phép, hoặc nhập tay. | The app can't use the camera. Open Settings to allow it, or type the details in. |
| `scan.error.unrecognized` | Mã này không phải mã trên CCCD hoặc thẻ căn cước. | This code is not from a citizen ID or ID card. |
| `scan.error.cmndExpired` | Đây là CMND, đã hết hiệu lực từ 01/01/2025. Dùng CCCD, thẻ căn cước hoặc hộ chiếu, hoặc nhập tay. | This is an old ID card (CMND), invalid since 01/01/2025. Use a citizen ID, ID card or passport, or type it in. |
| `scan.error.offline` | Không có mạng nên chưa gửi được ảnh. Quét mã QR trên thẻ vẫn dùng được khi không có mạng. | No connection, so the photo was not sent. Scanning a card's QR code still works offline. |
| `scan.error.aiTimeout` | AI đọc ảnh quá {sec} giây nên đã dừng, ảnh đã bị xoá. Thử lại hoặc nhập tay. | Reading took over {sec} seconds and was stopped; the photo was deleted. Try again or type it in. |
| `scan.error.blurry` | Ảnh mờ hoặc bị loá nên AI không đọc được. Chụp lại rõ hơn hoặc chọn ảnh khác. | The photo is blurry or has glare, so AI could not read it. Take a clearer one or choose another. |
| `scan.error.noPassenger` | Không thấy thông tin hành khách trong ảnh này. | No passenger details found in this photo. |

Chữ của form nền, nhãn nguồn `pax.badge.source.scan`, `pax.badge.unconfirmed`, `pax.hint.fillManually`, `pax.action.replace`, `pax.action.confirm`, `pax.label.gender` lấy từ overview. `{sec}` trong `scan.error.aiTimeout` là giá trị `scanAiTimeoutSec`.

## Notifications

Tính năng không gửi thông báo đẩy, email hay tin nhắn; mọi phản hồi hiện trên màn.

## Configurable Parameters

| Tham số | Mặc định | Vì sao cần cấu hình |
|---|---|---|
| `flag_pax_scan_image` | Tắt | Pháp chế bật trường hợp B riêng với trường hợp A (BR-SCN-02, → DL-SCN-02) |
| `scanEnabledPlatforms` | iOS, Android | Bật mobile web sau TN-2 mà không phát hành bản app mới (BR-SCN-01) |
| `scanQrFormats` | CCCD gắn chip mẫu 2021, thẻ căn cước mẫu 2024 | Định dạng chuỗi chốt sau khi thử thẻ thật (OQ-SCN-01) |
| `scanTimeoutSec` | 20 | Thời điểm gợi ý cách khác khi không thấy mã `ASSUMPTION`; chỉnh theo event `scan_code_detected` |
| `scanAiTimeoutSec` | 10 | Thời gian chờ tác tử `ASSUMPTION`; chỉnh theo thời gian trả lời đo ở nấc 0 |
| `scanAiBlankBelow` | Chốt sau nấc 0 | Ngưỡng để trống (BR-SCN-17) |
| `scanAiConfirmBelow` | Chốt sau nấc 0 | Ngưỡng gắn cờ chưa chắc (BR-SCN-20) |
| `consentTextVersion.scanQr`, `consentTextVersion.scanImage` | 1 | Đổi văn bản thì hỏi lại (BR-SCN-03, GBR-PAX-26) |
| `compoundSurnames` (overview) | Danh sách do đội nội dung duy trì | BR-SCN-23 |

## Analytics Events

| Event | Lúc bắn | Thuộc tính | Dùng cho chỉ số |
|---|---|---|---|
| `pax_input_method_started` (overview) | Bấm `scan.action.start` | `method = scan`, `paxIndex`, `bookingAttemptId` | Tỷ lệ bấm quét |
| `scan_method_chosen` | Chọn một lựa chọn ở SCR-SCN-06, hoặc mở thẳng camera khi `flag_pax_scan_image` tắt | `method` (`qr`, `photo`, `library`), `paxIndex` | Tách báo cáo theo cách vào |
| `scan_consent_result` | Đóng màn đồng ý | `method` (`qr`, `image`), `result` (`accepted`, `closed`), `consentTextVersion` | Rơi ở màn đồng ý |
| `scan_permission_result` | Hệ điều hành trả quyền camera | `result` (`granted`, `denied`) | Rơi vì quyền camera |
| `scan_code_detected` | Giải mã được một mã QR | `result` (`card`, `unrecognized`), `durationSec` | Tỷ lệ đọc thành công nhánh A; chỉnh `scanTimeoutSec` |
| `scan_image_submitted` | App gửi ảnh cho tác tử | `imageSource` (`photo`, `library`) | Lượt nhánh B |
| `scan_result` | Có kết quả cuối của lượt đọc | `method`, `result` (`success`, `blurry`, `no_passenger`, `timeout`, `offline`, `cmnd`, `cancelled`), `docType`, `paxCount`, `lowConfidenceCount`, `emptyFieldCount`, `durationSec` | Tỷ lệ đọc thành công theo loại ảnh |
| `scan_review_action` | Mỗi thao tác ở SCR-SCN-04, kể cả màn mở lại | `bookingAttemptId`, `action` (`confirm`, `confirm_all`, `later`, `rescan`, `manual`, `field_ok`, `field_clear`, `move_block`, `keep_block`, `remove`), `field` nếu có, `paxIndex` của khối đang gán cho bản ghi nếu có, `filledCount`, `notFilledCount`. Với `confirm`, `confirm_all`, `later`: `records`, mỗi phần tử ứng với một bản ghi được xác nhận hoặc ghi vào khối, gồm `paxIndex`, `filledFields` (trường lượt đó ghi vào khối), `clearedFields` (trường người dùng chọn `scan.review.fieldClear`) | % trường bị sửa hoặc bỏ sau quét; thời gian mỗi khối |
| `pax_field_confirmed` (overview) | Theo overview | `field`, `paxIndex`, `bookingAttemptId`, `fieldSource`, `originalSource` (`scan_qr` hoặc `scan_image` với trường quét), `edited` | Lỗi giữ chỗ theo nguồn (ghép với `booking_hold_result` qua `bookingAttemptId` và `paxIndex`) |
| `pax_field_edited` (overview) | Theo overview | `paxIndex`, `bookingAttemptId`, `field`, `originalSource`, `previousSource` | % trường bị sửa hoặc bỏ sau quét |

Mọi event tuân GBR-PAX-30. `bookingAttemptId` là mã lượt đặt theo overview, không chứa dữ liệu cá nhân; khoá (đơn, `paxIndex`, `field`) ở Success Metrics & Guardrails lấy mã đơn từ thuộc tính này.

## Non-functional Requirements

- **Tốc độ:** giải mã mã QR chạy trên thiết bị, không gọi mạng (BR-SCN-06). App nén ảnh trước khi gửi; mức nén chốt ở nấc 0 theo tỷ lệ đọc thành công. Thời gian từ gửi ảnh tới kết quả đo bằng `scan_result.durationSec`, dừng ở `scanAiTimeoutSec`.
- **Truy cập:** chữ từ 16px; nút chính cao từ 48px; trường gắn cờ có chữ và biểu tượng ngoài màu cam; SCR-SCN-03 đọc `scan.camera.hint` cho trình đọc màn hình; mỗi màn của luồng quét có nút `scan.action.cancel` hoặc `scan.action.manual` theo UI/UX Notes.
- **Dữ liệu cá nhân:** GBR-PAX-25 → GBR-PAX-30, BR-SCN-22 và NFR dữ liệu cá nhân của overview (giá trị quét không được ghi vào danh sách Hành khách đã lưu hiện có của app tới khi pháp chế rà xong I-22). Thoả thuận với nhà cung cấp tác tử ghi rõ: xử lý tại Việt Nam, không lưu ảnh, không lưu chữ đọc được, không dùng ảnh để huấn luyện mô hình; ảnh được mã hoá khi truyền từ app tới tác tử (NĐ 356/2025 Điều 7 khoản 2). Ảnh thẻ là dữ liệu nhạy cảm `FACT · OC-18`.
- **Thiết bị hỗ trợ:** app iOS, Android theo danh sách Vexere đang hỗ trợ, có camera sau; danh sách máy thử gồm ít nhất một máy Android cấu hình thấp.

## Dependencies

| Phụ thuộc | Loại | Trạng thái | Chặn? |
|---|---|---|---|
| Nền C1: `flag_pax_c1`, SCR-PAX-01, GBR-PAX-01 → GBR-PAX-38 | Nội bộ | Đặc tả ở overview, chưa dựng | Có |
| Nhà cung cấp tác tử đọc ảnh đặt tại Việt Nam, có thoả thuận xử lý dữ liệu (OQ-SCN-03) | Đối tác, pháp lý | Chưa chọn | Có, với trường hợp B |
| Ý kiến pháp chế về A, B và ảnh từ thư viện (OQ-SCN-02) | Pháp lý | Chưa hỏi | Có, với nấc 1 |
| Thử thẻ thật hai mẫu và định dạng chuỗi QR (OQ-SCN-01) | Kỹ thuật | Chưa làm | Có, với trường hợp A |
| Quy tắc tách họ và danh sách `compoundSurnames`, chạy trên tên đã xuất vé | Nội dung, dữ liệu | Chưa làm | Có, với nấc 1 |
| Bộ ảnh thử giả theo loại ảnh để chốt `scanAiBlankBelow`, `scanAiConfirmBelow` và đo tỷ lệ trường sai mà không gắn cờ | QC, dữ liệu | Chưa có | Có, với nấc 1 của trường hợp B |
| Kịch bản CSKH cho câu hỏi về ảnh và đồng ý | Vận hành | Chưa có | Có, với nấc 1 |
| Event của nền và bảng theo dõi A/B | Kỹ thuật | Theo overview | Có, với TN-2 |

## Out of Scope

- Đọc MRZ hộ chiếu trên máy; chip NFC trên thẻ (→ DL-SCN-01).
- Xác thực thẻ thật hay giả, xác thực danh tính qua dịch vụ của Bộ Công an.
- Nhiều ảnh trong một lượt; video; tệp PDF.
- Dán chữ người thân gửi rồi tách bằng quy tắc (P7-DAU-VAO § 4.6 mục 2): xem lại sau 4 tuần baseline.
- Quét trên desktop; chuyển từ desktop sang điện thoại bằng mã QR.
- Lưu bản ghi đã quét thành hành khách đã lưu (C2).
- Chặng quốc tế, khách mang hộ chiếu nước ngoài.
- Dùng họ tên cha mẹ trong mã QR của thẻ dưới 14 tuổi `FACT · OC-01`: bị bỏ theo GBR-PAX-29.

## Open Questions

| # | Câu hỏi | Ảnh hưởng | Người quyết định | Chặn luồng chính? |
|---|---|---|---|---|
| OQ-SCN-01 | Chuỗi QR của CCCD mẫu 2021 và thẻ căn cước mẫu 2024 có cùng định dạng ngăn bằng dấu gạch đứng, ngày DDMMYYYY không (`OC-03` chưa kiểm chứng) | `scanQrFormats`, BR-SCN-07 | Đội app, sau khi thử thẻ thật | Có, với A |
| OQ-SCN-02 | Giải mã QR từ khung hình có là xử lý hình ảnh thẻ (NĐ 356/2025 Điều 4 khoản 1 điểm i) không; ô đồng ý của bản A, B đủ chưa; ảnh có thông tin người khác chọn từ thư viện, kèm xác nhận của người đặt, có đủ căn cứ không (OC-21); Vexere đã có hồ sơ đánh giá tác động chưa; ô xác nhận người trong ảnh đã đồng ý của bản B chỉ hiện ở lần dùng đầu trên mỗi thiết bị (GBR-PAX-25), có cần hỏi lại ở mỗi lượt chụp hoặc chọn ảnh không; với ảnh giấy khai sinh và thẻ của trẻ em, ai đồng ý thay trẻ, và người đặt không phải cha mẹ hay người giám hộ thì xác nhận thế nào (Luật 91/2025, bảo vệ dữ liệu cá nhân của trẻ em); màn đồng ý chưa nêu bên kiểm soát dữ liệu, quyền của chủ thể dữ liệu và cách rút lại đồng ý: cần thêm gì để đủ nội dung Luật 91/2025 Điều 9 khoản 2 điểm b, c và Điều 10 đòi. Đề xuất cho vế cuối (chưa chốt, chưa thêm vào màn): khoá `scan.consent.rights`, VI "Vexere là bên kiểm soát dữ liệu này. Quyền của bạn và cách rút lại đồng ý: xem Chính sách bảo vệ dữ liệu cá nhân." (tên chính sách là liên kết), EN "Vexere is the controller of this data. Your rights and how to withdraw consent: see the Personal Data Protection Policy." | BR-SCN-03, BR-SCN-04, nhóm `scan.consent.*`, `flag_pax_scan_image` | Pháp chế | Có, với nấc 1 |
| OQ-SCN-03 | Nhà cung cấp tác tử đặt tại Việt Nam nào; cam kết không lưu, không huấn luyện; giá mỗi lượt; nhà cung cấp tác tử và hạ tầng đám mây là pháp nhân Việt Nam hay nước ngoài (NĐ 356/2025 Điều 17 khoản 1 điểm a, b) | Trường hợp B, chi phí mỗi đơn | PO Flight, pháp chế, đội hạ tầng | Có, với B |
| OQ-SCN-04 | Giá trị của `scanAiBlankBelow`, `scanAiConfirmBelow`, và ngưỡng của tỷ lệ trường sai mà không gắn cờ (guardrail độ đúng ở nấc 0) | Số trường để trống và số trường gắn cờ; điều kiện sang nấc 1 của B | PO Flight, QC, sau nấc 0 | Có, với nấc 1 của B |
| OQ-SCN-05 | Khi vé sai vì giá trị quét đã được người dùng xác nhận, ai chịu phí sửa tên (`FACT · REG-13`; vé Eco của Vietjet không đổi tên được `FACT · REG-30`) | Chính sách CSKH | PO Flight, CSKH | Không |
| OQ-SCN-06 | Giấy khai sinh cấp trước 2016 không in số định danh `FACT · OC-22`: bản ghi có số giấy tờ trống thì khối trẻ em xử lý thế nào | Trỏ OQ-PAX-02 | PO Flight, pháp chế | Không |
| OQ-SCN-07 | Ai duy trì `compoundSurnames`, lấy từ nguồn nào | BR-SCN-23 | Đội nội dung | Không |
| OQ-SCN-08 | Hành khách có trường tên và số giấy tờ khác `originalSource` (ví dụ tên quét, số giấy tờ gõ tay), hoặc hai ô tên khác nguồn, được xếp vào nhóm nào khi so lỗi giữ chỗ theo nguồn: tính lỗi `name` theo nguồn của ô tên và lỗi `document` theo nguồn của số giấy tờ, hay tách thành nhóm riêng | Guardrail lỗi giữ chỗ quét so với gõ; điều kiện chặn đầu tiên ở LAUNCH-SCN mục 4 | PO Flight, data analyst | Có, với nấc 1 |
| OQ-SCN-09 | Màn soát mở lại (BR-SCN-36) giữ dòng nguồn `scan.review.source.qr` hoặc `scan.review.source.image` của lượt quét, kể cả khi thẻ hiện trường người dùng đã sửa tay: giữ dòng này, đổi chữ, hay ẩn | UI/UX Notes của màn mở lại; prototype | PO Flight, thiết kế | Không |
| OQ-SCN-10 | Chưa quyết, cần PO chọn. Khối 1 do trợ lý giọng nói, hoặc do lượt quét một giấy tờ khác, điền và chưa xác nhận; người dùng quét thẻ của một người khác vào khối 1, không chọn thay gì, rồi bấm "Xác nhận". Ô giới tính có giá trị trùng ("Nam"). (1) Ô đó có chuyển `confirmed = true` không: (a) có; (b) không, giữ `confirmed = false`. (2) Nếu có, ô giữ `fieldSource`, `originalSource` đang có hay nhận nguồn quét, và `pax_field_confirmed` mang nguồn nào. (3) Hệ thống nhận ra "quét lại đúng giấy tờ" của BR-SCN-35 theo tiêu chí nào: cùng số giấy tờ; mọi trường đọc được trùng giá trị đang có; hay tiêu chí khác | BR-SCN-35, `fieldSource`, `originalSource`, `pax_field_confirmed`; ghi chú `NOTE.dupOther` của prototype | PO Flight, đội dữ liệu Vexere | Không |
| OQ-SCN-11 | Chưa quyết, cần PO chọn. Người dùng chọn một ảnh ghi chú có bốn người, bấm "Điền trước, kiểm sau", rồi xác nhận khối 1 ở màn soát mở lại; ba khối kia vẫn chờ. App xoá `scanSession` và bản ghi theo BR-SCN-44 lúc nào: (a) xoá phần của khối 1 ngay, giữ phần của ba khối kia; (b) giữ cả lượt tới khi khối cuối cùng của lượt được xác nhận; (c) cách khác | BR-SCN-44, AC-SCN-61; màn soát mở lại ở các khối còn chờ | PO Flight, đội kỹ thuật | Không |
| OQ-SCN-12 | Chưa quyết, cần PO chọn. Người dùng bấm "Điền trước, kiểm sau", vài phút sau mở lại màn soát và bấm "Xác nhận": màn mở lại cũng bắn `scan_review_action` `confirm` (với `filledFields` rỗng). Chỉ số "Thời gian mỗi khối" đo tới: (a) `confirm` hoặc `later` đầu tiên của khối; (b) `confirm` cuối cùng, gồm cả lần ở màn mở lại; (c) cách khác | Chỉ số "Thời gian mỗi khối" (Success Metrics & Guardrails), `scan_review_action` | PO Flight, đội dữ liệu Vexere | Không |
| OQ-SCN-13 | Ngày hết hạn trên ảnh hộ chiếu bị bỏ theo GBR-PAX-29, nên số của một hộ chiếu đã hết hạn vẫn vào khối mà không có cảnh báo; form gõ tay cũng không có ô ngày hết hạn. Tác tử có đọc ngày hết hạn của hộ chiếu để so với ngày bay rồi bỏ ngay không; nếu có, hộ chiếu đã hết hạn có xử lý như bản ghi CMND ở BR-SCN-21 không | GBR-PAX-29, `scan.consent.keep`, BR-SCN-21 | PO Flight, pháp chế | Không |
| OQ-SCN-14 | Chưa quyết, cần PO chọn. Khi điều kiện chặn theo `docType` ở LAUNCH-SCN mục 4 tắt đọc một loại ảnh, app báo gì cho người dùng. Nếu app hiện `scan.error.blurry` cho loại đó (BR-SCN-14), người dùng được bảo chụp lại rõ hơn nên sẽ chụp lại nhiều lần một loại giấy mà app đã quyết định không đọc, còn `scan_result` ghi `blurry`, làm sai tỷ lệ đọc thành công theo loại ảnh. Đề xuất (chưa chốt): thêm tham số `scanDisabledDocTypes`, ban đầu rỗng; khi loại ảnh nằm trong danh sách này, app hiện khoá riêng `scan.error.docTypeOff` kèm `scan.action.manual` (VI "Ứng dụng chưa đọc được loại giấy tờ này. Dùng giấy tờ khác hoặc nhập tay."; EN "The app can't read this type of document yet. Use another document or type it in."), và `scan_result` ghi `result = doc_type_off` | BR-SCN-14, `scan.error.blurry`, `scan_result`, Configurable Parameters; điều kiện chặn theo `docType` ở LAUNCH-SCN mục 4 | PO Flight, đội app | Không |
| OQ-SCN-15 | Chưa quyết, cần PO chọn. BR-SCN-23 lấy hai từ đầu làm họ khi hai từ đó có trong `compoundSurnames`, trong khi họ thật của người đó có thể chỉ có một từ. Khi đó từ thứ hai đã bị lấy khỏi ô Tên đệm và tên, còn BR-SCN-24 chỉ gắn cờ ô Họ; nếu người dùng bỏ giá trị ô Họ (BR-SCN-33) rồi gõ lại họ một từ ở form, từ thứ hai mất hẳn và ô Tên đệm và tên không có cờ nào. Đề xuất (chưa chốt): cờ `scan.review.checkSurname` gắn cho cả ô Họ và ô Tên đệm và tên; bỏ giá trị ô Họ thì bỏ luôn giá trị ô Tên đệm và tên của bản ghi đó; thêm một AC cho tên có hai từ đầu nằm trong `compoundSurnames` mà họ thật chỉ có một từ | BR-SCN-23, BR-SCN-24, BR-SCN-33, DL-SCN-04 | PO Flight | Không |

## Decision Log

| # | Liên quan | Quyết định | Lý do (kèm phương án bị loại) | Ngày |
|---|---|---|---|---|
| DL-SCN-01 | Phương án B, D; Out of Scope | Quét giấy tờ gồm trường hợp A (mã QR, giải mã trên máy) và trường hợp B (tác tử AI đọc ảnh tại Việt Nam); bỏ bước đọc MRZ trên máy, ảnh hộ chiếu đi trường hợp B | Yêu cầu của người làm bài ngày 19/12/2026 (M2-8), thay cách "QR hoặc MRZ trước, AI sau" của M2-5. Loại phương án chỉ QR (U2b) vì không phủ giấy khai sinh và ghi chú; MRZ không thay được màn soát tên vì chữ số kiểm tra không phủ họ tên (`ASSUMPTION · OC-08`) và tên dài bị cắt (`FACT · OC-10`) | 2026-12-19 |
| DL-SCN-02 | BR-SCN-02, BR-SCN-04, `flag_pax_scan_image` | Cho chọn ảnh có sẵn trong thư viện, kèm ô xác nhận đồng ý của người có thông tin, xoá ảnh ngay và cờ riêng để pháp chế bật | Yêu cầu M2-8. Lệch đề xuất "MVP không cho tải ảnh từ thư viện" ở P7-DAU-VAO § 4.5; rủi ro ghi ở OQ-SCN-02 (`FACT · OC-18, OC-21`) | 2026-12-19 |
| DL-SCN-03 | BR-SCN-21 | Bản ghi từ CMND không được điền | CMND hết hiệu lực từ 01/01/2025 `FACT · REG-05` | 2026-12-19 |
| DL-SCN-04 | BR-SCN-33 | Màn soát chỉ cho chọn "Đúng" hoặc bỏ giá trị; sửa chữ làm ở form | Form là nơi chạy VR-PAX-01 → VR-PAX-09 trên giá trị gõ (GBR-PAX-22); loại phương án gõ trong màn soát vì phải chạy bộ kiểm ở hai nơi | 2026-12-19 |
| DL-SCN-05 | BR-SCN-01, `scanEnabledPlatforms` | Bật trên app trước; mobile web dựng cùng đợt, bật sau TN-2; không có trên desktop | Kênh MVP của cách điền AI là app (overview, Sub-features); camera trên web cần HTTPS và xin quyền `FACT · OC-14` | 2026-12-19 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-19 | Bản đầu: trường hợp A và B, BR-SCN-01 → BR-SCN-37, AC-SCN-01 → AC-SCN-50, i18n `scan.*`, cờ `flag_pax_scan_image` | Chọn tính năng ở M2-1, M2-5; phạm vi hai trường hợp theo M2-8 |
| 1.1 | 2026-12-19 | BR-SCN-26, AC-SCN-32: nút xác nhận khoá tới khi người dùng chọn khối trong hộp sai khối | Rà với prototype: thiếu quy định này thì bấm "Xác nhận" ngay sẽ điền vào khối sai loại mà người dùng chưa chọn |
| 1.2 | 2026-12-20 | Thêm BR-SCN-38 (không ghi ảnh vào thư viện), BR-SCN-39 (đích của Quét lại), BR-SCN-40 (tách từ BR-SCN-26), BR-SCN-41 (khối khác loại ở trường hợp B); AC-SCN-51 → AC-SCN-56; NFR và UI/UX Notes ghi lối thoát theo từng màn; vế hiển thị của BR-SCN-30, BR-SCN-35, BR-SCN-37 chuyển sang UI/UX Notes; BR-SCN-16, BR-SCN-23 tách hai câu; khoá i18n `scan.a11y.startFor`, `scan.a11y.codeRead`, `scan.review.label.gender`; chỉ số chất lượng dữ liệu dùng `originalSource`, `paxIndex` của `pax_field_confirmed`, có đường dự phòng so theo đơn và ghi thiên lệch tự chọn; baseline của TN-2; nhãn RICE; ghi chú vế hậu quả của Pain Anchor; thêm nguồn | Audit độc lập ngày 20/12/2026 (AF-01 → AF-10, trừ AF-05 thuộc overview) và quyết định M2-17 |
| 1.3 | 2026-12-20 | BR-SCN-40, BR-SCN-41 và AC-SCN-54 dời xuống cuối nhóm; thêm AC-SCN-57 (quét lại vào khối chờ xác nhận), AC-SCN-58 (thay giá trị rồi "Điền trước, kiểm sau"); AC-SCN-33, AC-SCN-34 trích BR-SCN-40; AC-SCN-40 thêm vế cùng loại khách của BR-SCN-41; AC-SCN-38, AC-SCN-44, AC-SCN-49, AC-SCN-56 tách phần thuộc UI/UX Notes; BR-SCN-35, AC-SCN-46 trỏ GBR-PAX-35. Tóm tắt chức năng: tách dòng cảnh báo theo trường hợp A, B; BR-SCN-30 chuyển sang "Cảnh báo, vẫn làm được"; dòng kết quả về ảnh, chữ đọc được và bản ghi khớp BR-SCN-36. Chỉ số "% trường bị sửa hoặc bỏ sau quét" đếm `pax_field_edited`; baseline TN-2; thêm OQ-SCN-08. UI/UX Notes: thẻ bị đẩy theo BR-SCN-31, màn soát mở lại bằng `scan.action.reviewAgain`, viết theo khoá nút thay "lối thoát". Bỏ khoá `scan.review.label.gender`, dùng `pax.label.gender`. Data Model ghi thời gian giữ bản ghi. Thêm nguồn audit nhanh, cập nhật `version_read` | Audit nhanh bản 1.2 (N-01 → N-03, N-05 → N-08, N-10, N-11, N-13, N-14, AF-09 và nhận xét thêm); quyết định M2-18 |
| 1.3.1 | 2026-12-20 | BR-SCN-35: trường đã có giá trị trùng giá trị đọc được cũng chuyển `confirmed = true`; AC-SCN-57 đổi kết quả theo đó. BR-SCN-36 viết lại: màn mở lại mang giá trị đang có trong khối. Thêm BR-SCN-42 (bỏ giá trị ở màn mở lại xoá giá trị khỏi ô), BR-SCN-43 (cờ ở màn mở lại), BR-SCN-44 (nơi giữ bản ghi); AC-SCN-59 → AC-SCN-61; AC-SCN-48 trích BR-SCN-42. AC-SCN-40 bỏ mệnh đề lý do. Chỉ số "% trường bị sửa hoặc bỏ sau quét" đếm theo khoá (đơn, `paxIndex`, `field`) với mẫu số từ `filledFields`, `clearedFields` mới của `scan_review_action`; giá trị thay qua `pax.action.replace` không tính là bị sửa; chỉ số lỗi giữ chỗ lấy `pax_field_confirmed` cuối của mỗi khoá. Event của overview ghi "Theo overview". UI/UX Notes: điều kiện hiện `scan.review.extraPeople` sau khi đổi khối. Thêm OQ-SCN-09. Tóm tắt chức năng theo BR mới. Thêm nguồn audit nhanh bản 1.3 | Audit nhanh bản 1.3 (N-15 → N-17, N-19, N-20 và nhận xét thêm); quyết định M2-19 |
| 1.3.3 | 2026-12-20 | Chỉ số lỗi giữ chỗ theo nguồn ghi `originalSource` của trường đã thay mang nguồn của giá trị mới; chỉ số "% trường bị sửa hoặc bỏ sau quét" trỏ OQ-PAX-07 cho trường quét được nói lại; nguồn đọc tới M2-20. Số phiên bản nhảy từ 1.3.1 lên 1.3.3 để khớp bộ tài liệu | Quyết định M2-20; đi cùng tệp tổng quan 1.3.3 |
| 1.3.4 | 2026-12-20 | BR-SCN-35 câu 2 thu về đúng phạm vi M2-19 (1): quét lại đúng giấy tờ vào khối đang chờ xác nhận sau `scan.action.later`; phần rộng hơn và nguồn của trường trùng thành OQ-SCN-10; Tóm tắt chức năng theo đó. BR-SCN-43 ghi rõ màn mở lại không mang lựa chọn của lượt soát trước. AC-SCN-60 đổi sang G6 (ô Họ đã sửa tay mất cờ `scan.review.checkSurname`). Thêm AC-SCN-62 (giá trị gõ trong lúc chờ được giữ khi xác nhận ở màn mở lại), AC-SCN-63 (lựa chọn "Đúng" của lượt trước không được nhớ); bản đồ phủ BR-SCN-34, BR-SCN-36, BR-SCN-42, BR-SCN-43; AC-SCN-59 trích thêm GBR-PAX-35 cho khớp bản đồ phủ của overview. Chỉ số lỗi giữ chỗ theo nguồn trỏ GBR-PAX-38, OQ-PAX-08; chỉ số "% trường bị sửa hoặc bỏ sau quét" bỏ câu "thay qua `pax.action.replace` không tính", trỏ OQ-PAX-09. Nguồn tới GBR-PAX-38, M2-21, audit nhanh bản 1.3.3. Prototype: màn mở lại không mang lựa chọn của lượt soát đầu (N-22); ghi chú `NOTE.dupOther` cho phương án OQ-SCN-10, trạng thái `rescanPending`. Thêm OQ-SCN-11 (xoá `scanSession` khi một lượt có nhiều khối chờ), OQ-SCN-12 (thời gian mỗi khối khi khối được xác nhận ở màn mở lại); chỉ số "Thời gian mỗi khối" trỏ OQ-SCN-12 | Audit nhanh bản 1.3.3 (mã); quyết định M2-21 |
| 1.3.5 | 2026-12-21 | Sửa lần 1 trước khi nộp: đồng bộ số phiên bản với bộ tài liệu 1.3.5; `sources` trỏ proposal theo tên file mới (`01-proposal-tu-discovery-den-delivery.html`); không đổi nội dung. Sửa lần 2 trước khi nộp: Pain Anchor ghi bước 3 chỉ báo tên không hợp lệ và chưa biết bên từ chối là hãng hay Vexere; tách nhãn FACT, ASSUMPTION ở định nghĩa trường hợp A và phương án A; phương án D và DL-SCN-01 sửa lý do về chữ số kiểm tra của MRZ; nhãn chỉ số chính tách đơn vị đếm và cửa sổ 24 giờ; guardrail vé xuất dùng δ_vx; guardrail lỗi giữ chỗ quét so với gõ chỉ để phát hiện vấn đề dữ liệu, phép kiểm không kém hơn theo ITT nhóm B so với nhóm A; thêm guardrail độ đúng ở nấc 0, vế kiểm tương ứng của CA-SCN-05 và của bộ ảnh thử; event ghép qua `bookingAttemptId`; câu đồng ý bản B nói ảnh thẻ là dữ liệu nhạy cảm; ảnh gốc trong thư viện giữ nguyên; NFR thêm mã hoá ảnh khi truyền và trỏ quy định không ghi giá trị quét vào danh sách Hành khách đã lưu; bỏ các mã của sổ làm việc không tra được trong bộ nộp; OQ-SCN-02, OQ-SCN-03, OQ-SCN-04 thêm vế; thêm OQ-SCN-13 → OQ-SCN-15 | Rà soát trước khi nộp (P9); đổi tên proposal (P8-3) |
