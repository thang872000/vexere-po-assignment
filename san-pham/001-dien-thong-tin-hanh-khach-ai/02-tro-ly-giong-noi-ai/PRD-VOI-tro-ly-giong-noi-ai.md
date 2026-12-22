---
title: "Trợ lý giọng nói AI điền thông tin hành khách"
code: VOI
project: "Vexere · bài take-home Flight"
tags: [flight, passenger-info, voice-assistant, ai-input, speech-recognition, assistant-persona]
owner: "Thang Ho"
audience: "Hội đồng tuyển dụng Vexere (PM lead, Head of Product); đội Flight (PO, dev, QC)"
status: draft
version: "1.4"
date_created: 2026-12-19
date_updated: 2026-12-23
parent: "../mod-dien-thong-tin-hanh-khach-ai-overview.md"
sources:
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md
    note: "GBR-PAX-01 → GBR-PAX-38 (bản 1.3: GBR-PAX-23 chỉ ghi ô trống, GBR-PAX-34 tên liên hệ chép từ khối 1; bản 1.3.1: GBR-PAX-35 ba đường đổi giá trị có sẵn, GBR-PAX-36 đường nói lại cho trợ lý gồm BR-VOI-15 → BR-VOI-17, GBR-PAX-37 bỏ chọn liên hệ; khoá pax.error.unconfirmedContact), VR-PAX-01 → VR-PAX-09, i18n pax.*, event chung (bản 1.2 thêm originalSource, paxIndex, voiceSessionId; bản 1.3 thêm pax_field_edited; bản 1.3.3: originalSource nhận nguồn của giá trị thay, OQ-PAX-07; bản 1.3.4: GBR-PAX-38 tách quy tắc đó, OQ-PAX-08 → OQ-PAX-11), Bối cảnh chung của AC"
    version_read: 2026-12-20
  - path: vexere/assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/WF-PAX-form-nen.md
    note: "SCR-PAX-01, E4 hàng nút cách điền, DL-WF-PAX-02"
    version_read: 2026-12-19
  - path: vexere/assignment/san-pham/01-proposal-tu-discovery-den-delivery.html
    note: "G-01 → G-08 (mục 9): giả định của bài, gồm RICE, Effort, lộ trình"
    version_read: 2026-12-19
---

# Trợ lý giọng nói AI điền thông tin hành khách

> Số hiệu trong tệp này mang tiền tố `VOI` (ví dụ `BR-VOI-01`, `AC-VOI-01`). Rule dùng chung của nhóm mang tiền tố `PAX` và nằm ở `../mod-dien-thong-tin-hanh-khach-ai-overview.md`; tệp này trỏ mã, không chép lại.

## Overview

> **Pain Anchor:** Người đặt vé cho người khác trên điện thoại, nhất là cho gia đình có trẻ em hoặc em bé `ASSUMPTION` bị form đòi họ tên, ngày sinh, giấy tờ của từng người trong các khối "Hành khách N" giống nhau, không ghi khối nào là ai, và chỉ báo tên không hợp lệ khi đã giữ chỗ ở bước 3 `FACT · R-10, RA-32, RA-48, RA-52` (bên từ chối là hãng hay Vexere chưa biết `ASSUMPTION · I-28`, OQ-PAX-03) gây ra việc phải tự dò khối lệch, sửa nhiều lần hoặc tìm lại chuyến và gõ lại cả 4 khách `FACT · QS-tác giả`, trong khi 50% người vào bước không sang được Tiện ích `FACT · ĐỀ` và cơ cấu khách đã bị chốt từ ô tìm kiếm `FACT · R-06`.

> Vế hậu quả (tự dò khối lệch, tìm lại chuyến và gõ lại cả đoàn) lấy từ một lần tôi tự đặt thử (QS-tác giả), chưa suy rộng cho mọi người dùng.

Tính năng nhắm phần gõ của RC-3: bước 1 có 19 ô gõ cho 4 khách `FACT · R-10, RA-35`, và khi bàn phím mở chỉ còn thấy khoảng 30–33% form `FACT · RA-45`. Nút "Nói để điền" trên app mở trợ lý AI: trợ lý hỏi từng hành khách, đọc lại từng người để xác nhận, đọc tóm tắt cả đoàn rồi sang Tiện ích. Giá trị qua bộ kiểm của nền (GBR-PAX-22) và chỉ được dùng sau khi người dùng xác nhận (GBR-PAX-20).

Tính cách là bộ cấu hình PO đổi được không cần phát hành app: mặc định (a) Tận tình ở mức vừa, thêm (b) Vui tính và (c) Trung tính. Mọi bộ nói rõ mình là trợ lý AI của Vexere (nhóm rule I). Chỉ số chính là tỷ lệ qua bước 1 trong TN-3; tỷ lệ dùng lại trợ lý là chỉ số phụ để chọn bộ tính cách.

**Phạm vi:** vé máy bay nội địa; bước 1 trên app iOS và Android; chỉ bật khi nền của nhóm đã bật (GBR-PAX-32)
**Độ phức tạp:** Complex
**Persona chính:** Người đặt vé cho cả gia đình

**Định nghĩa dùng trong tệp này:**
- **Phiên nói:** khoảng từ lúc trợ lý nói câu mở đầu tới lúc app sang Tiện ích, người dùng chuyển sang gõ, app rời bước 1, hoặc phiên tạm dừng quá `voicePausedTimeoutMin`.
- **Lượt đọc lại:** lượt trợ lý đọc và hiện lại các trường của một hành khách (SCR-VOI-04) để người dùng xác nhận.
- **Chữ chép:** chữ do máy chủ nhận dạng chuyển từ lời nói. SCR-VOI-03 hiện chữ chép của lượt gần nhất thành phụ đề: câu người dùng vừa nói và câu trợ lý đang nói.
- **Mascot:** nhân vật hoạt hình của Vexere (thân xanh bo góc, mặt là màn hình trắng, tai nghe có micro), đại diện cho trợ lý ở đầu form và trên SCR-VOI-02 → SCR-VOI-05; không phải hình người.
- **Bộ tính cách:** một mục trong tham số `voicePersona`, gồm tên gọi, giọng đọc nam và nữ, giọng mặc định, cách xưng hô, bộ câu ghi đè các khoá `voice.*` được phép, và `teaseLevel` (số câu trêu tối đa mỗi phiên, từ 0). Bộ (c) trung tính có `teaseLevel` = 0 và dùng nguyên các khoá `voice.*`.
- **Câu trêu:** câu nhắc nhẹ, có chút đùa, thay câu báo lỗi khi người dùng đọc thiếu hoặc sai một giá trị (BR-VOI-42).
- **Lỗi nhập:** giá trị nhận dạng có độ tin cậy từ `voiceFieldConfidence` trở lên mà không qua VR-PAX. **Lỗi nhận dạng:** người dùng sửa giá trị trợ lý đã ghi, hoặc độ tin cậy dưới ngưỡng.

## Tóm tắt chức năng

> Mục đọc nhanh. Rule gốc nằm ở mã được trích trong ngoặc; khi lệch, rule gốc thắng.

### Điều kiện thực hiện

- App iOS hoặc Android; cờ `flag_pax_c1` và `flag_pax_voice` cùng bật (BR-VOI-01, GBR-PAX-32).
- Thiết bị đã có `consentRecord` cho giọng nói, tạo bằng ô chọn ở SCR-VOI-02 (BR-VOI-02, BR-VOI-03, GBR-PAX-25).
- Quyền micro đã cấp (BR-VOI-04).

### Ràng buộc

| Loại | Ràng buộc | Rule |
|---|---|---|
| Chặn cứng | Đồng ý bằng lời không tạo `consentRecord` | BR-VOI-02 |
| Chặn cứng | Giá trị không qua VR-PAX bị hỏi lại, không được xác nhận | BR-VOI-15, BR-VOI-16 |
| Chặn cứng | Email chỉ được xác nhận bằng chạm | BR-VOI-26, BR-VOI-54 |
| Chặn cứng | Không tự sang Tiện ích khi còn lỗi chặn | BR-VOI-28, BR-VOI-29, GBR-PAX-21 |
| Chặn cứng | Trợ lý chỉ ghi ô trống | BR-VOI-10, GBR-PAX-23 |
| Chặn cứng | Ô đã có giá trị chỉ đổi khi người dùng bảo trợ lý sửa hoặc nói lại ô đó, kể cả khi trợ lý hỏi lại sau lỗi kiểm tra hay hỏi đánh vần; giá trị mới phải được xác nhận lại | BR-VOI-15 → BR-VOI-17, BR-VOI-22, BR-VOI-29, BR-VOI-50, BR-VOI-52, BR-VOI-63, GBR-PAX-35, GBR-PAX-36 |
| Chặn cứng | Khối người dùng chọn hỏi lại phải được xác nhận lại trước khi đi tiếp, kể cả khi giá trị không đổi | BR-VOI-49, BR-VOI-50 |
| Chặn cứng | Mọi tính cách nói mình là trợ lý AI của Vexere; không trêu ở câu chứa dữ liệu cần xác nhận | BR-VOI-40, BR-VOI-41, BR-VOI-42 |
| Chặn cứng | Công cụ cấu hình không lưu bộ câu thiếu ngày duyệt hoặc có ngày duyệt sớm hơn ngày sửa câu, nên app không nhận bộ chưa duyệt | BR-VOI-59 |
| Cảnh báo, vẫn làm được | Cảnh báo tên (1 chữ cái, họ lặp, ký tự lạ) được đọc trong lượt đọc lại, người dùng vẫn xác nhận được | BR-VOI-20 |
| Chuyển cách điền | Một trường sai hai lần thì chuyển trường đó sang gõ | BR-VOI-23 |

### Kết quả

- Các trường được điền mang `fieldSource = voice` và chuyển `confirmed = true` khi người dùng xác nhận lượt đọc lại (BR-VOI-21, GBR-PAX-19, GBR-PAX-20).
- Người dùng xác nhận tóm tắt cả đoàn thì app sang Tiện ích (BR-VOI-28).
- Phiên nói kết thúc khi hoàn tất, khi người dùng chuyển sang gõ, khi app rời bước 1, hoặc khi tạm dừng quá `voicePausedTimeoutMin`; lý do ghi ở `endedReason` (BR-VOI-28, BR-VOI-30, BR-VOI-55, BR-VOI-56).
- Âm thanh bị xoá ngay sau nhận dạng (GBR-PAX-28); chữ chép bị xoá khỏi app và máy chủ khi phiên nói kết thúc (BR-VOI-37).
- Trạng thái "Chế độ nghiêm túc" và giọng nam, nữ người dùng chọn được nhớ theo thiết bị (BR-VOI-45, BR-VOI-65).

## Discovery Summary

### Nguyên nhân gốc

Nguyên nhân gốc và điểm của nhóm ở `../mod-dien-thong-tin-hanh-khach-ai-overview.md`, `## Discovery Summary`. Tính năng này nhắm phần gõ của RC-3. Nhóm F của User Stories (tính cách, Chế độ nghiêm túc, chọn giọng) dựa trên giả thuyết tính cách ở dòng cuối bảng, không dựa trên một nguyên nhân của tỷ lệ rời bước.

| # | Nguyên nhân | Bằng chứng | Nhãn | Tin cậy |
|---|---|---|---|---|
| RC-3 | Công sức nhập lặp lại tăng theo số khách: 19 ô gõ cho 4 khách, 7 ô cho 1 khách | R-10, RA-35, RA-37 | FACT (cơ chế) · ASSUMPTION (tác động lên tỷ lệ qua bước) | Trung bình |
| RC-3 (phụ) | Khi bàn phím mở, phần form nhìn thấy còn khoảng 30–33%; không có thanh Trước, Sau, Xong | RA-45 | FACT (cơ chế) · ASSUMPTION (tác động) | Trung bình |
| Giả thuyết tính cách | Trợ lý thể hiện tính cách ở mức vừa làm người dùng thấy thoải mái và muốn dùng lại trợ lý; căn cứ của US-VOI-11 → US-VOI-13 | VO-31 (đo trên tác vụ lập kế hoạch du lịch), đề xuất của tác giả | ASSUMPTION | Thấp |

### Bằng chứng về giọng nói

| Mã | Nội dung | Nhãn |
|---|---|---|
| VO-01 | WER tiếng Việt của các hệ thống 2023–2024 từ 8,59% đến 17,94%; số 2026: tốt nhất khoảng 3–7% với giọng đọc rõ, khoảng 10% với hội thoại (số 2026 đọc qua công cụ, chưa lưu nguyên văn) | FACT (số 2023–2024) · ASSUMPTION (số 2026, cần kiểm lại) |
| VO-02 | Nhận dạng theo phương ngữ còn lỗi phụ âm n/l, v/d, tr/ch, âm cuối n/ng, c/t; mô hình thử là cỡ nhỏ | FACT |
| VO-03 | Câu có chuỗi số tiếng Anh: WER 1,8–5,8% tuỳ mô hình; tiếng Việt chưa có số đo | FACT (tiếng Anh) · chưa có số cho tiếng Việt |
| VO-10 | Câu ngắn tiếng Anh, Quan Thoại: nói nhanh hơn gõ khoảng 2,9 lần; lỗi còn sót 1,30% so với 0,79% | FACT |
| VO-23 | Thông cáo MakeMyTrip: Myra 2.0 đặt chỗ bằng giọng nói từ đầu đến cuối; bước nhập tên hành khách chuyển sang chạm | FACT (lời doanh nghiệp) |
| VO-26 | iOS 27 có đọc chính tả tiếng Việt, xử lý trên máy; Android chưa xác nhận | FACT |
| VO-21 | Luật 134/2025/QH15 Điều 11, NĐ 142/2026 Điều 17: báo người dùng đang tương tác với AI, đánh dấu âm thanh do AI tạo | FACT |
| VO-16, VO-18 | Giọng nói được nêu làm ví dụ dữ liệu sinh trắc học khi dùng để xác định người; đồng ý theo từng mục đích; đồng ý bằng giọng nói buộc lưu bản ghi | FACT |
| VO-22 | Trợ lý có tính cách dễ được xếp vào mức rủi ro trung bình theo Luật 134/2025, kéo theo hồ sơ phân loại và thông báo | ASSUMPTION · suy luận của người phân tích, chưa có ý kiến pháp chế |
| VO-31 | Rahman, Desai, "Vibe Check", CHI 2026: thí nghiệm N = 150, tác vụ lập kế hoạch du lịch với trợ lý hội thoại; trợ lý thể hiện tính cách ở mức vừa được đánh giá cao hơn mức thấp và mức cao về thích thú, tin cậy, dễ mến, ý định dùng (quan hệ hình chữ U ngược). Tóm tắt không nêu hiệu suất tác vụ; chưa đọc toàn văn | FACT |

### Tính cách của trợ lý

Tôi muốn trợ lý có tính cách để người dùng thấy thoải mái, nhớ trợ lý và quay lại dùng; PO đổi được tính cách sau. Ngày 19/12/2026 tôi quyết định bộ mặc định là (a) Tận tình, mức thể hiện tính cách vừa, vì VO-31 cho thấy mức thể hiện tính cách vừa được đánh giá tốt nhất. Hai bộ còn lại có sẵn trong cấu hình; TN-3 so (a) với (c) (LAUNCH mục 3). Giọng vùng miền cho bộ (b) chạy ở thí nghiệm riêng TN-VM sau TN-3 (DL-VOI-06).

| Thuộc tính | (a) Tận tình, mặc định | (b) Vui tính | (c) Trung tính |
|---|---|---|---|
| Nguồn | Quyết định của tôi ngày 19/12/2026; mức vừa theo VO-31 | Ý tưởng của tôi, hạ xuống mức vừa ngày 19/12/2026; ví dụ tôi nêu là "Hala Rabbit App" `ASSUMPTION · ví dụ do tác giả nêu, chưa kiểm chứng`, tra web ngày 19/12/2026 chưa thấy app tên này | Đối chứng trong TN-3 |
| Giọng văn | Lễ phép, dịu dàng, hỗ trợ hết mực, kiểu tiếp viên | Vui, tự tin, trêu nhẹ khi đọc thiếu số | Ngắn, lịch sự, không đùa |
| Xưng hô | "em", "anh/chị", có "Dạ", "ạ" | "mình", "bạn", có "nha", "nhé" | "mình", "bạn" |
| `teaseLevel` | 1 (nhắc rất nhẹ) | 2 | 0 |
| Giọng đọc | Có giọng nữ và nam; bản build mặc định giọng nữ, giọng mặc định là tham số PO đổi được | Có giọng nữ và nam | Có giọng nữ và nam |
| Điều cần kiểm | Người dùng có tưởng đang nói với tiếp viên hay nhân viên hãng bay không (BR-VOI-40); thời gian hoàn tất có dài hơn (c) không; tỷ lệ đổi giọng (`voice_gender_changed`) có khác (c) không | Câu trêu có làm người dùng bỏ phiên hay phàn nàn không | Mốc so sánh |

Tên gọi riêng của trợ lý chưa đặt (OQ-VOI-08); tới khi PO đặt, mọi bộ dùng nhãn `voice.label.assistant`. Hình trợ lý là biểu tượng, không phải ảnh hay hình người. Thời gian ở lại app ngoài bước 1 chỉ để theo dõi, không làm mục tiêu: ở bước 1, thời gian hoàn tất dài hơn là kết quả xấu.

**Điểm yếu đã biết, giữ trong tài liệu:**
- Tiền lệ gần nhất (Myra 2.0) vẫn chuyển bước nhập tên hành khách sang chạm `FACT · VO-23`. Tính năng này cho nói cả tên, nên dựa vào lượt đọc lại, đánh vần và luật hai lần sai (BR-VOI-17 → BR-VOI-23); độ đúng thật phải đo ở nấc 0.
- Họ tên và số 12 chữ số phải đúng từng ký tự, trong khi chưa có số đo tiếng Việt cho tên riêng và dãy số `FACT · VO-03`.
- Đánh vần theo cặp âm (BR-VOI-17) chỉ bắt n/l, v/d, tr/ch. Nhận dạng giọng vùng còn nhầm âm cuối n/ng, c/t `FACT · VO-02` (ví dụ HOAN với HOANG, hai tên in khác nhau trên vé); lỗi này chỉ được bắt khi độ tin cậy dưới `voiceNameConfidence` hoặc ở lượt đọc lại.
- Giọng nói có thể không giúp người đặt không nhớ thông tin của người đi cùng `ASSUMPTION · VO-30 là suy luận`.
- Máy có thể chép thiếu một chữ số với độ tin cậy cao; khi đó câu trêu "thiếu số" nhắm nhầm vào người dùng. Câu của bộ (a) nói "em mới nghe được" để không đổ lỗi cho người dùng; cách tách lỗi nhập với lỗi nhận dạng vẫn là OQ-VOI-10.
- VO-31 đo trên tác vụ lập kế hoạch du lịch, không phải điền form, và không đo trên người dùng Việt Nam; nó là căn cứ để chọn mức vừa, không chứng minh tính cách làm tăng tỷ lệ hoàn tất (CA-VOI-06).
- Ở bước sàng lọc, U3 bản đầu bị loại, và RICE của U3 chỉ 0,2 / 0,5 / 1,2 (phụ lục bằng chứng discovery, file 02, mục 7.1, 7.2). Tôi quyết định vẫn làm tính năng này vì C1 vẫn ra trước và có A/B riêng, còn trợ lý đi sau, có cờ và điều kiện dừng (DL-PAX-01).

### Vị thế so với lựa chọn khác

| Hành động ERRC | Yếu tố | Liên hệ Pain Anchor |
|---|---|---|
| Eliminate | Gõ 19 ô với người chọn nói; tìm nút `Tiếp tục` sau khi nói xong | "gõ lại cả 4 khách" |
| Reduce | Số lần phải nhìn form khi bàn phím mở, lúc phần form nhìn thấy chỉ còn 30–33% `FACT · RA-45` | "sửa nhiều lần" |
| Raise | Số lần người dùng thấy lại dữ liệu trước khi giữ chỗ: mỗi hành khách được đọc lại và hiện lại một lần | "chỉ báo tên không hợp lệ khi đã giữ chỗ" |
| Create | Trợ lý hỏi theo cơ cấu đơn, nói rõ khối nào là ai | "không ghi khối nào là ai" |
| Create | Tính cách cấu hình được, có Chế độ nghiêm túc và chọn giọng | Không gắn với vế nào của Pain Anchor; dựa trên giả thuyết tính cách (bảng Nguyên nhân gốc) |

Đánh đổi: thêm một màn đồng ý và một lượt đọc lại cho mỗi người; người dùng ở nơi ồn hoặc nơi công cộng có thể không muốn nói số giấy tờ thành tiếng `ASSUMPTION`; giọng văn lễ phép của bộ (a) làm câu dài hơn, có thể làm phiên nói lâu hơn (guardrail thời gian ở Success Metrics).

### Phương án đã cân nhắc

| Phương án | Tác động tới chỉ số chính | Tác động tới guardrail | Chọn / Loại |
|---|---|---|---|
| A. Trợ lý giọng nói đầy đủ, tính cách cấu hình được: nói mọi trường, đọc lại, tự sang Tiện ích (U3) | Giảm gõ cho người chọn nói; RICE 0,2 / 0,5 / 1,2 trên 1.000 người vào bước 1, cận trên vì Reach tính cả mobile web, trong khi trợ lý chỉ có trên app `ASSUMPTION · ước lượng của tôi` | Rủi ro nghe sai tên, số; giữ bằng đọc lại, đánh vần, BR-VOI-23. Rủi ro câu trêu; giữ bằng nhóm I | Chọn |
| B. Cùng luồng A, một tính cách cứng trong app | Như A | Đổi tính cách phải phát hành app; không so được các tính cách | Loại: tôi muốn PO đổi được sau |
| C. Nút micro ở từng ô (U3b) | Nhỏ hơn A, vẫn phải nhìn từng ô | Cùng rủi ro nghe sai, ít lượt đọc lại hơn | Gộp vào A: chạm một trường ở SCR-VOI-04 để nói lại trường đó (BR-VOI-52) |
| D. Dựa vào micro có sẵn trên bàn phím | Không cần làm; đã có trên iOS 27 `FACT · VO-26` | Không kiểm được gì thêm | Giữ ở nền: nhãn ô đúng để micro bàn phím dùng được |
| E. Không làm giọng nói (khuyến nghị theo RICE, phụ lục bằng chứng discovery, file 02, mục 7.2) | Không đổi | Không rủi ro thêm | Tôi chọn A thay cho E (DL-PAX-01) |

Nguồn lực của A: Dev 13,5 · QC 4,5 · Khác 4,5 = 22,5 tuần-người `ASSUMPTION · G-04`, độ tin cậy của ước lượng thấp. Chia Dev: giao diện giọng nói gồm công tắc chế độ và biểu cảm 3,5; nhận dạng và đọc giọng nói đặt tại Việt Nam, có giọng biểu cảm 2; tác tử điền form gọi quy tắc C1 4; đọc lại, xác nhận, sửa bằng lời 2; backend gồm cấu hình bộ tính cách 2. Khác gồm 1,5 cho thiết kế tính cách, viết bộ câu, rà thương hiệu và pháp lý. Tôi chốt lộ trình này ngày 19/12/2026: chuẩn bị bộ thử trong giai đoạn Now, bản nội bộ trong quý MVP, ra người dùng sau quý MVP. Công sức của bốn bước chuẩn bị giọng vùng miền GV-1 → GV-4 (LAUNCH-VOI mục 3) và TN-VM chưa ước lượng và không nằm trong số này.

## Success Metrics & Guardrails

Chỉ số chung của nhóm (tỷ lệ qua bước 1, vé xuất, chỉ số độ chính xác (a), (b), (c)) ở `../mod-dien-thong-tin-hanh-khach-ai-overview.md`. Bảng dưới là chỉ số của tính năng này. Tôi quyết định dùng một chỉ số chính cho quyết định ra mắt vì mỗi thí nghiệm chỉ nên có đúng một chỉ số chính; tỷ lệ dùng lại là chỉ số phụ, chỉ dùng để chọn bộ tính cách mặc định sau TN-3. Mọi chỉ số đếm hành vi; không dùng lượt thích hay đánh giá sao. Thời gian ở lại app chỉ theo dõi, không làm mục tiêu.

| Loại | Chỉ số | Định nghĩa (tử số / mẫu số / cửa sổ) | Baseline | Mục tiêu | Nhãn |
|---|---|---|---|---|---|
| Chính | Tỷ lệ qua bước 1 trong TN-3 | Số người dùng có `pax_step_completed` / số người dùng app có `pax_step_viewed`, theo nhóm được chia (ITT); 24 giờ kể từ `pax_step_viewed` đầu tiên | Tỷ lệ của nhóm không có trợ lý trong TN-3 | Tăng có ý nghĩa thống kê; MDE là tham số ở LAUNCH, không hứa số | ASSUMPTION |
| Phụ, quyết định bộ tính cách | Tỷ lệ dùng lại trợ lý ở lần đặt sau | Số người dùng có `voice_session_started` ở một đơn sau (`bookingAttemptId` khác đơn của phiên đầu) / số người dùng có `voice_session_started` lần đầu; cửa sổ 90 ngày kể từ phiên đầu; tách theo `personaId` của phiên đầu. Mẫu số là người bắt đầu phiên, không phải người hoàn tất, vì tỷ lệ hoàn tất có thể khác giữa hai bộ và làm lệch phép so (LAUNCH mục 3) | Tỷ lệ của nhánh trung tính trong TN-3 | Nhánh tận tình cao hơn nhánh trung tính; ngưỡng ở LAUNCH | ASSUMPTION · cửa sổ 90 ngày là đề xuất |
| Đầu vào | Tỷ lệ bấm "Nói để điền" | Số người dùng có `pax_input_method_started` với `method = voice` / số người dùng app có `pax_step_viewed` khi nút hiện | Chưa có | Ngưỡng fake door chốt ở LAUNCH | ASSUMPTION · G-03: 5 / 10 / 20% |
| Đầu vào | Tỷ lệ phiên nói hoàn tất, theo tính cách | Số `voice_session_ended` có `reason = completed` / số `voice_session_started`; tách theo `personaId` | Chưa có | So nhánh tận tình với nhánh trung tính | ASSUMPTION |
| Đầu vào | % phiên chuyển sang gõ giữa chừng | Số `voice_session_ended` có `reason = switched_to_typing` / số `voice_session_started` | Chưa có | Theo dõi | ASSUMPTION |
| Đầu vào | Số lần hỏi lại mỗi hành khách | Số `voice_turn` có `outcome` là `clarify`, `spell` hoặc `field_error` / số hành khách có `pax_field_confirmed` với `originalSource = voice` | Chưa có | Theo dõi | ASSUMPTION |
| Guardrail (chất lượng dữ liệu) | % trường bị sửa sau khi nói | Số khoá (đơn, `paxIndex`, `field`) có ít nhất một `pax_field_edited` với `originalSource = voice` / số khoá (đơn, `paxIndex`, `field`) có ít nhất một `pax_field_confirmed` hoặc `pax_field_edited` với `originalSource = voice`; cùng cách đếm với PRD-SCN. Đếm theo khoá nên trường bị sửa nhiều lần, hoặc được xác nhận nhiều lần khi hỏi lại một khối (BR-VOI-50), chỉ tính một lần; trường đã xác nhận rồi mới sửa vẫn được đếm. Trường có nguồn khác `voice` được nói lại thì event mang nguồn trước hay sau lần đổi theo OQ-PAX-07; câu trả lời sau lỗi kiểm tra hoặc hỏi đánh vần (BR-VOI-15 → BR-VOI-17) có tính là bị sửa không theo OQ-PAX-11 (overview) | Đo trong 7 ngày đầu của nấc 1 | Ngưỡng chốt ở LAUNCH trước nấc 1 | ASSUMPTION |
| Guardrail (chất lượng dữ liệu) | Lỗi giữ chỗ do tên, theo nguồn của tên | Số `booking_hold_result` có `reason = name`, ghép qua `bookingAttemptId` và `paxIndex` với `originalSource` của trường tên trong event `pax_field_confirmed` cuối của mỗi (đơn, `paxIndex`, `field`); `originalSource` theo GBR-PAX-38 (overview) / số hành khách đã gửi giữ chỗ; tách `voice` và `typed`. Khi `booking_hold_result` không có `paxIndex`, tính theo đơn: số đơn có `reason = name` / số đơn đã gửi giữ chỗ, tách đơn có ít nhất một trường tên `originalSource = voice` với đơn mọi trường tên là `typed` | Chưa có | Kiểm định không kém hơn theo ITT: nhóm có trợ lý (B1 + B2) không cao hơn nhóm A (không trợ lý) của TN-3 quá biên ε, tính trên mọi hành khách đã gửi giữ chỗ theo nhóm được chia. Phép so `voice` với `typed` chỉ để phát hiện vấn đề dữ liệu (đoạn dưới bảng). ε và điều kiện chặn chốt ở LAUNCH | ASSUMPTION |
| Guardrail (tính cách) | Thời gian hoàn tất bước 1, nhánh tận tình so với nhánh trung tính | Trung vị `durationSec` của `pax_step_completed` có `methodsUsed` chứa `voice`, cùng `paxCount`, theo `personaId` của phiên nói (ghép qua `voiceSessionId`) | Trung vị của nhánh trung tính | Nhánh tận tình không dài hơn nhánh trung tính quá biên chốt ở LAUNCH | ASSUMPTION |
| Guardrail (tính cách) | Liên hệ CSKH về trợ lý | Số yêu cầu CSKH gắn nhãn "trợ lý AI" trên công cụ CSKH (nhãn cần có trước nấc 1, xem `## Dependencies`) / 1.000 `voice_session_started`; theo tuần, tách theo `personaId` | Chưa có | Ngưỡng chốt ở LAUNCH | ASSUMPTION |
| Guardrail (chi phí) | Chi phí mô hình mỗi phiên nói | Hoá đơn nhà cung cấp / số `voice_session_started` | Chưa có; ước lượng 0,1–0,3 USD mỗi phiên 3 phút, chưa tính backend, tính từ giá OpenAI, Gemini; chưa có báo giá nhà cung cấp đặt tại Việt Nam (LAUNCH-VOI mục 8) | Ngưỡng theo điều kiện chi phí ở LAUNCH-VOI mục 7 (Dự toán tác động); OQ-VOI-04 | ASSUMPTION · VO-08 là suy luận |
| Theo dõi | Thời gian ở lại app ngoài bước 1 | Tổng thời gian app ở tiền cảnh trong phiên app, lấy từ hệ thống analytics hiện có của Vexere `ASSUMPTION`, trừ thời gian ở bước 1; theo `personaId` của phiên nói | Chưa có | Không đặt mục tiêu | ASSUMPTION |
| Theo dõi | Tỷ lệ đổi giọng, theo bộ | Số `voice_session_started` có ít nhất một `voice_gender_changed` cùng `voiceSessionId` / số `voice_session_started`; tách theo `personaId` | Chưa có | Không đặt mục tiêu; so (a) với (c) để PO xem lại giọng mặc định | ASSUMPTION |
| Theo dõi | Tỷ lệ bật "Chế độ nghiêm túc" | Số phiên có `voice_serious_mode` với `value = on` / số `voice_session_started` có `personaId` khác bộ trung tính | Chưa có | Không đặt mục tiêu; ngưỡng xem lại bộ câu chốt ở LAUNCH | ASSUMPTION |
| Theo dõi | Tỷ lệ bỏ phiên trong 10 giây sau câu trêu | Số `voice_persona_line` có `type = tease` mà phiên kết thúc với `reason` khác `completed` trong 10 giây sau / số `voice_persona_line` có `type = tease`; so với cùng tỷ lệ sau `voice_turn` có `outcome = field_error` ở bộ trung tính | Chưa có | Không đặt mục tiêu; ngưỡng xem lại bộ câu chốt ở LAUNCH | ASSUMPTION |

Guardrail lỗi giữ chỗ do tên so hành khách có tên nói với hành khách có tên gõ theo `originalSource`. Phép so này chịu thiên lệch tự chọn: người chọn nói có thể khác người gõ, ví dụ ở số khách mỗi đơn. Phép so đó chỉ dùng để phát hiện vấn đề dữ liệu; kết luận nhân quả về chỉ số chính và lỗi giữ chỗ dựa phân tích ITT theo nhóm của TN-3.

Thiết kế thí nghiệm: `LAUNCH-VOI-tro-ly-giong-noi-ai.md`. TN-1 của nền: `../01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md`.

## Critical Assumptions

| # | Loại | Giả định | Trạng thái | Kiểm chứng bằng |
|---|---|---|---|---|
| CA-VOI-01 ⚑ | Value | Chúng tôi giả định rằng người đặt chịu nói họ tên, ngày sinh, số giấy tờ của mình và người thân với trợ lý AI, và sau lượt đọc lại thì dữ liệu đủ đúng để họ đi hết phiên nói. | Chưa kiểm chứng | Test khả dụng 5–6 người và fake door ở nấc nhỏ (LAUNCH mục 3) |
| CA-VOI-02 | Khả thi kỹ thuật | Chúng tôi giả định rằng nhận dạng tiếng Việt cho tên riêng và dãy 12 chữ số, sau đánh vần và đọc lại, đạt ngưỡng chốt trước trên bộ thử giọng 3 miền. | Chưa có số đo cho tên riêng, dãy số tiếng Việt (VO-01, VO-02, VO-03) | Bộ thử giọng nói ở giai đoạn Now; nấc 0 |
| CA-VOI-03 | Chất lượng dữ liệu | Chúng tôi giả định rằng người dùng nghe và nhìn lượt đọc lại phát hiện được lỗi nhận dạng, không xác nhận theo thói quen. | Chưa kiểm chứng | Test khả dụng có cài sẵn lỗi trong lượt đọc lại; % trường bị sửa ở nấc 0, nấc 1 |
| CA-VOI-04 | Pháp lý | Chúng tôi giả định rằng trợ lý có tính cách thuộc mức rủi ro theo Luật 134/2025 mà Vexere đáp ứng được trong quý, và âm thanh dùng để chép lời rồi xoá ngay không bị xếp là dữ liệu sinh trắc học. | Suy luận chưa kiểm (VO-22, VO-17) | Ý kiến pháp chế trước nấc 1 (OQ-VOI-02, OQ-VOI-03) |
| CA-VOI-05 | Khả thi kinh doanh | Chúng tôi giả định rằng chi phí mô hình mỗi phiên nói nhỏ so với doanh thu Vexere trên mỗi vé. | Suy luận chưa kiểm (VO-08); doanh thu mỗi vé chưa có | Đo chi phí thật ở nấc 0 |
| CA-VOI-06 | Growth | Chúng tôi giả định rằng bộ (a) Tận tình ở mức vừa làm tỷ lệ dùng lại trợ lý ở lần đặt sau cao hơn bộ (c) Trung tính, mà thời gian hoàn tất bước 1 không dài hơn và liên hệ CSKH không tăng. | Có căn cứ gián tiếp: mức vừa được đánh giá cao nhất về ý định dùng, nhưng trên tác vụ khác (VO-31) | Nhánh tận tình so với nhánh trung tính trong TN-3 (LAUNCH mục 3) |

⚑ = giả định nguy hiểm nhất của tính năng này; thí nghiệm đầu tiên (test khả dụng, fake door) kiểm nó. Giả định nguy hiểm nhất của nền là CA-PAX-01.

## User Personas

Persona dùng chung ở `../mod-dien-thong-tin-hanh-khach-ai-overview.md`, `## User Personas`: Người đặt vé cho cả gia đình (chính), Người đặt hộ, Người tự đặt một vé. Lúc nào, ở đâu họ chịu nói thông tin thành tiếng thì chưa có dữ liệu `ASSUMPTION`; kiểm bằng CA-VOI-01.

## User Stories

### Nhóm A — Người đặt cho cả gia đình nói thông tin cả đoàn thay vì gõ từng ô

**US-VOI-01**: Là một người đặt vé cho cả gia đình, tôi muốn nói thông tin của cả đoàn trong một lượt trò chuyện, để không phải gõ từng ô trên điện thoại.

**US-VOI-02**: Là một người đặt vé cho cả gia đình, tôi muốn được hỏi lần lượt từng người theo thứ tự trên form, để không bỏ sót ai.

**US-VOI-03**: Là một người đặt hộ, tôi muốn nói cả thông tin liên hệ, để xong bước 1 mà không cần quay lại gõ.

### Nhóm B — Người dùng nghe và thấy lại điều sẽ gửi hãng trước khi đi tiếp

**US-VOI-04**: Là một người đặt vé cho cả gia đình, tôi muốn nghe và thấy lại tên, ngày sinh, số giấy tờ của từng người, để phát hiện chỗ trợ lý nghe nhầm.

**US-VOI-05**: Là một người đặt vé cho cả gia đình, tôi muốn sửa bằng lời ngay khi trợ lý đọc sai, để không phải tìm ô để sửa.

**US-VOI-06**: Là một người đặt hộ, tôi muốn được hỏi đánh vần khi tên dễ nghe nhầm, để tên trên vé đúng từng chữ.

### Nhóm C — Người dùng luôn quay về gõ được mà không mất dữ liệu

**US-VOI-07**: Là một người đặt vé cho cả gia đình, tôi muốn chuyển sang gõ bất cứ lúc nào, để tiếp tục khi đang ở chỗ ồn hoặc trợ lý nghe sai nhiều.

**US-VOI-08**: Là một người đặt hộ, tôi muốn thông tin đã nói vẫn còn khi mạng chập chờn, để không phải nói lại từ đầu.

### Nhóm D — Người dùng biết mình đang nói với AI trước khi nói thông tin của người thân

**US-VOI-09**: Là một người đặt hộ, tôi muốn biết rõ mình đang nói với trợ lý AI, để quyết định có nói thông tin của người thân hay không.

### Nhóm E — Người dùng xác nhận cả đoàn một lần rồi đi tiếp

**US-VOI-10**: Là một người đặt vé cho cả gia đình, tôi muốn xác nhận cả đoàn một lần khi nói xong, để sang bước sau mà không phải tìm nút.

### Nhóm F — Người dùng thấy thoải mái khi nói với trợ lý và tắt được phần đùa

**US-VOI-11**: Là một người đặt vé cho cả gia đình, tôi muốn trợ lý nói chuyện tự nhiên, dễ nghe, để việc điền form bớt nặng nề.

**US-VOI-12**: Là một người đặt hộ, tôi muốn chuyển trợ lý sang giọng nghiêm túc bằng một lần chạm hoặc một câu nói, để tập trung khi đang vội hoặc khi đặt cho người lớn tuổi.

**US-VOI-13**: Là một người đặt vé cho cả gia đình, tôi muốn chọn giọng nam hoặc nữ cho trợ lý, để nghe giọng mình thấy dễ nghe hơn.

## Business Rules

### Nhóm A — Trợ lý chỉ mở trên app, sau khi người dùng đồng ý bằng ô chọn và cấp quyền micro

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-01 | Kênh và cờ | Nút `voice.action.start` chỉ hiện trên app iOS và Android khi GBR-PAX-32 cho phép. |
| BR-VOI-02 | Đồng ý chỉ bằng ô chọn | Hệ thống chỉ tạo `consentRecord` cho giọng nói khi người dùng chọn ô `voice.consent.checkbox` ở SCR-VOI-02 rồi bấm `voice.consent.start` (→ DL-VOI-02). |
| BR-VOI-03 | Nội dung màn đồng ý | SCR-VOI-02 hiện đủ bốn câu `voice.consent.ai`, `voice.consent.noRecording`, `voice.consent.location`, `voice.consent.data` trước ô chọn; màn tuân GBR-PAX-25, GBR-PAX-26. Màn có cần thêm câu về quyền của người dùng, cách rút đồng ý hay không: OQ-VOI-22. |
| BR-VOI-04 | Quyền micro | Sau khi có `consentRecord`, app xin quyền micro của hệ điều hành; bị từ chối thì hiện `voice.error.micDenied` kèm `voice.action.openSettings` và `voice.action.switchToTyping`, phiên nói không bắt đầu. |

### Nhóm B — Người dùng luôn biết mình đang nghe và nói với AI

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-05 | Câu mở đầu | Lượt đầu của mỗi phiên nói, trợ lý đọc và hiện `voice.prompt.intro` của bộ tính cách đang dùng; câu nêu cơ cấu khách của đơn và tuân BR-VOI-40. |
| BR-VOI-06 | Nhãn giọng AI | Trong phiên nói, SCR-VOI-03, SCR-VOI-04 và SCR-VOI-05 luôn hiện nhãn `voice.label.aiVoice`. |
| BR-VOI-07 | Đánh dấu máy đọc được | Mọi âm thanh trợ lý phát mang dấu hiệu máy đọc được theo NĐ 142/2026 Điều 17, theo định dạng chốt ở OQ-VOI-01. |

### Nhóm C — Trợ lý hỏi theo thứ tự khối và chỉ ghi giá trị vào khối khi biết chắc là của ai

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-08 | Khối hỏi đầu tiên | Phiên bắt đầu từ nút đầu form thì trợ lý hỏi từ khối đầu tiên còn trường chưa `confirmed = true`. Phiên bắt đầu từ nút trong khối N thì trợ lý hỏi khối N trước. |
| BR-VOI-09 | Câu hỏi nêu khối | Câu hỏi mở đầu cho mỗi khối là `voice.prompt.askPax`, nêu số khối, loại khách và khoảng tuổi như `pax.title.block`. |
| BR-VOI-10 | Nói tự do | Tác tử nhận họ tên, ngày sinh, giới tính, số giấy tờ của một hành khách theo thứ tự bất kỳ trong một hoặc nhiều câu, và ghi từng trường vào khối đang hỏi theo GBR-PAX-23. |
| BR-VOI-11 | Tách họ | Từ đầu của họ tên nói ra là `lastName`; khi hai từ đầu khớp một mục trong `compoundSurnames`, trợ lý hỏi `voice.prompt.confirmSurname` trước khi ghi. |
| BR-VOI-12 | Giới tính | Tác tử chỉ ghi `gender` khi người dùng nói một từ trong `voiceGenderWords`; thiếu thì trợ lý hỏi `voice.prompt.askGender`. |
| BR-VOI-13 | Gán sang khối khác | Khi thông tin nói ra có tuổi (theo GBR-PAX-06) không khớp khối đang hỏi nhưng khớp một khối trống khác, tác tử ghi vào khối trống đầu tiên khớp, trợ lý nói `voice.prompt.assignedTo`, rồi hỏi lại khối đang hỏi. |
| BR-VOI-14 | Không đoán khi mơ hồ | Khi một câu chứa thông tin của từ hai người trở lên, hoặc không xác định được trường của một giá trị, trợ lý hỏi `voice.prompt.clarify` và chưa ghi giá trị nào của câu đó. |
| BR-VOI-15 | Hỏi lại khi không qua VR | Khi một giá trị không qua VR-PAX, ô hiện câu lỗi `pax.error.*` của VR đó (GBR-PAX-22), trợ lý nói câu của VR đó (`### Validation Rules`) và hỏi lại trường đó. Giá trị nói lại ghi theo GBR-PAX-36. |
| BR-VOI-16 | Lệch loại khách | Khi ngày sinh không qua VR-PAX-05 và không khối trống nào khớp, trợ lý nói `voice.err.ageMismatch` và hỏi lại ngày sinh; ô hiện `pax.error.ageMismatch` kèm `pax.action.searchAgain`. Ngày sinh nói lại ghi theo GBR-PAX-36. |
| BR-VOI-48 | Thứ tự sau khối đầu | Sau khối hỏi đầu tiên, trợ lý đi theo thứ tự GBR-PAX-01, bỏ qua khối có mọi trường bắt buộc đã `confirmed = true`, rồi tới khối liên hệ. |
| BR-VOI-49 | Hỏi lại một khối | Khi người dùng chạm một khối hành khách ở dải tiến độ của SCR-VOI-03 hoặc thẻ hành khách ở SCR-VOI-05, trợ lý hỏi khối đó bằng `voice.prompt.askPax`, kể cả khi khối đã `confirmed = true`. |
| BR-VOI-50 | Xác nhận lại khi hỏi lại | Khối được hỏi lại theo BR-VOI-49 phải được xác nhận lại (BR-VOI-21), kể cả khi giá trị không đổi. Giá trị mới ghi theo GBR-PAX-36 (→ DL-VOI-08). |

### Nhóm D — Mỗi hành khách được đọc lại và chỉ được xác nhận bằng một câu đồng ý hoặc một lần chạm

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-17 | Đánh vần | Trước lượt đọc lại, trợ lý hỏi `voice.own.spell` cho một từ trong họ tên có độ tin cậy dưới `voiceNameConfidence`, hoặc có cặp âm n/l, v/d, tr/ch với cả hai cách viết trong `vnNameLexicon`. Cách viết người dùng đánh vần ghi theo GBR-PAX-36. |
| BR-VOI-18 | Lượt đọc lại | Khi khối có đủ trường bắt buộc và qua VR-PAX, trợ lý đọc `voice.readback.pax` và SCR-VOI-04 hiện cùng nội dung, kèm dòng `pax.label.ticketName`. Với khối em bé, trợ lý đọc `voice.readback.infantWith` ngay trước `voice.readback.pax`, và SCR-VOI-04 hiện `pax.infant.with`. |
| BR-VOI-19 | Đọc số theo nhóm | Trong lượt đọc lại, số giấy tờ được đọc và hiện theo nhóm 3 chữ số; số điện thoại theo nhóm 4, 3, 3 chữ số. |
| BR-VOI-20 | Đọc cảnh báo | Khi khối có cảnh báo GBR-PAX-12, GBR-PAX-13 hoặc GBR-PAX-14, lượt đọc lại đọc thêm `voice.readback.warn` với nội dung cảnh báo đó, và người dùng vẫn xác nhận được. |
| BR-VOI-21 | Xác nhận | Các trường của khối chuyển `confirmed = true` khi người dùng nói một câu trong `voiceConfirmPhrases` hoặc chạm `pax.action.confirm` ở SCR-VOI-04; sau đó trợ lý nói `voice.prompt.paxDone`. |
| BR-VOI-22 | Sửa bằng lời | Khi người dùng nói sửa một trường trong lượt đọc lại, tác tử thay giá trị trường đó theo GBR-PAX-36, chạy lại kiểm theo GBR-PAX-22, trợ lý nói `voice.own.corrected`, rồi đọc lại hành khách đó từ đầu. |
| BR-VOI-23 | Hai lần sai | Khi cùng một trường bị người dùng sửa hoặc không qua VR-PAX `voiceMaxFieldRetries` lần trong một phiên nói, trợ lý nói `voice.prompt.switchField`, tắt micro và đặt focus vào ô đó với bàn phím mở. |
| BR-VOI-51 | Nói tiếp sau khi gõ | Khi người dùng gõ xong ô chuyển theo BR-VOI-23 rồi chạm `voice.action.resume`, phiên nói đi tiếp với khối đang hỏi. |
| BR-VOI-52 | Hỏi lại một trường | Khi người dùng chạm một dòng ở SCR-VOI-04, trợ lý hỏi lại trường đó bằng `voice.prompt.askField`, ghi giá trị mới theo GBR-PAX-36 rồi đọc lại hành khách đó từ đầu. |

### Nhóm E — Khối liên hệ được điền bằng lời, riêng email phải được chạm xác nhận

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-24 | Liên hệ là hành khách 1 | Sau khối hành khách cuối, trợ lý hỏi `voice.prompt.contactIsPax1`. Người dùng đồng ý thì hệ thống chọn `pax.label.contactIsPax1` theo GBR-PAX-17, GBR-PAX-34, không đồng ý thì trợ lý hỏi `voice.prompt.askContactName`. |
| BR-VOI-25 | Số điện thoại | Trợ lý hỏi `voice.prompt.askPhone` và đọc lại bằng `voice.readback.phone` theo BR-VOI-19. Người dùng nói một câu trong `voiceConfirmPhrases` thì ô số điện thoại chuyển `confirmed = true`. |
| BR-VOI-26 | Email | Trợ lý hỏi `voice.prompt.askEmail` và đọc lại email theo từng ký tự bằng `voice.readback.email`. Ô email chỉ chuyển `confirmed = true` khi người dùng chạm `pax.action.confirm` cạnh ô email (→ DL-VOI-03). |
| BR-VOI-53 | Đọc lại tên liên hệ | Sau khi người dùng nói họ tên người liên hệ, trợ lý đọc `voice.readback.contactName`. Người dùng nói một câu trong `voiceConfirmPhrases` thì ô `Họ và tên` liên hệ chuyển `confirmed = true`. |
| BR-VOI-54 | Xác nhận email bằng lời | Khi người dùng xác nhận email bằng lời, trợ lý nói `voice.prompt.emailTap` và ô email giữ `confirmed = false`. |
| BR-VOI-63 | Sửa liên hệ bằng lời | Khi người dùng nói sửa họ tên hoặc số điện thoại sau `voice.readback.contactName` hoặc `voice.readback.phone`, tác tử thay giá trị ô đó theo GBR-PAX-36, trợ lý nói `voice.own.corrected` rồi đọc lại ô đó. |

### Nhóm F — Phiên nói kết thúc bằng một lần xác nhận cả đoàn

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-27 | Tóm tắt cả đoàn | Khi mọi khối hành khách và khối liên hệ đã `confirmed = true`, trợ lý đọc `voice.readback.summary` và SCR-VOI-05 hiện danh sách hành khách theo thứ tự GBR-PAX-05. |
| BR-VOI-28 | Tự sang Tiện ích | Khi người dùng xác nhận SCR-VOI-05 bằng câu trong `voiceConfirmPhrases` hoặc chạm `voice.action.confirmAll`, và bước 1 không còn lỗi VR-PAX hay trường `confirmed = false`, app sang Tiện ích, không hiện hộp xác nhận cuối bước 1 (→ DL-VOI-01). |
| BR-VOI-29 | Còn lỗi thì dừng | Khi người dùng xác nhận ở SCR-VOI-05 mà bước 1 còn lỗi chặn, trợ lý nói `voice.prompt.blocked` với khối và trường lỗi đầu tiên, rồi hỏi lại trường đó. Giá trị nói lại ghi theo GBR-PAX-36. |

### Nhóm G — Người dùng dừng hoặc rời phiên nói bất cứ lúc nào mà dữ liệu đã nói vẫn giữ

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-30 | Chuyển sang gõ | Khi người dùng chạm `voice.action.switchToTyping`, phiên nói kết thúc, micro tắt, màn về SCR-PAX-01 với focus ở ô trống đầu tiên; giá trị đã nói giữ nguyên `fieldSource` và `confirmed`. |
| BR-VOI-31 | Tạm dừng | Khi người dùng chạm `voice.action.pause`, micro tắt và trợ lý ngừng nói; chạm `voice.action.resume` thì trợ lý đọc lại câu hỏi gần nhất, trừ trường hợp BR-VOI-51. |
| BR-VOI-32 | Im lặng | Khi không nhận được lời nói trong `voiceSilenceTimeoutSec` sau một câu hỏi, trợ lý nói `voice.prompt.silence` một lần; im lặng thêm `voiceSilenceTimeoutSec` thì phiên chuyển trạng thái Tạm dừng (`paused`) và hiện `voice.status.paused`. |
| BR-VOI-33 | Mất mạng | Khi không kết nối được máy chủ nhận dạng trong `voiceNetworkTimeoutSec`, phiên chuyển Tạm dừng (`paused`) và hiện `voice.error.offline` kèm `voice.action.retry`, `voice.action.switchToTyping`; giá trị đã ghi giữ nguyên. |
| BR-VOI-34 | Ồn | Khi hai lượt liền nhau có độ tin cậy cả câu dưới `voiceSentenceConfidence`, trợ lý nói `voice.own.noisy`. |
| BR-VOI-35 | App ra nền | Khi app chuyển ra nền hoặc có cuộc gọi đến, phiên chuyển Tạm dừng (`paused`) và micro tắt. |
| BR-VOI-55 | Rời bước 1 | Khi app rời bước 1 sang màn khác mà không qua BR-VOI-28 trong lúc phiên nói chưa kết thúc, phiên kết thúc với `endedReason = left_step` và micro tắt. |
| BR-VOI-56 | Hết hạn Tạm dừng | Khi phiên ở Tạm dừng (`paused`) quá `voicePausedTimeoutMin` phút, phiên kết thúc với `endedReason = paused_timeout`, micro tắt và màn về SCR-PAX-01. Giá trị đã nói giữ nguyên `fieldSource` và `confirmed`. |

### Nhóm H — Micro chỉ mở khi trợ lý đang nghe và lời nói không được giữ lại sau phiên

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-36 | Micro theo trạng thái | Micro chỉ mở khi phiên ở trạng thái Đang nghe (`listening`); mọi trạng thái khác của State Machine tắt micro. |
| BR-VOI-37 | Chữ chép trong phiên | Chữ chép chỉ lưu trong bộ nhớ của app để hiện ở SCR-VOI-03 và bị xoá khi phiên nói kết thúc với bất kỳ lý do nào. Máy chủ nhận dạng, tác tử điền form và mô hình ngôn ngữ không ghi chữ chép vào log hay kho lưu; khi phiên nói kết thúc, trên máy chủ không còn chữ chép của phiên. |
| BR-VOI-38 | Tắt nhận diện người nói | Hệ thống tắt mọi chức năng nhận diện người nói, tạo mẫu giọng hoặc lưu dữ liệu để huấn luyện của nhà cung cấp nhận dạng và đọc giọng nói. Nhà cung cấp mô hình ngôn ngữ không lưu chữ chép và không dùng dữ liệu phiên để huấn luyện. |

Âm thanh và nơi xử lý theo GBR-PAX-27, GBR-PAX-28; event theo GBR-PAX-30.

### Nhóm I — Mọi tính cách giữ dữ liệu đúng, không xúc phạm người dùng và không giả làm người

| # | Quy tắc | Mô tả |
|---|---|---|
| BR-VOI-39 | Tính cách là cấu hình | Trợ lý dùng bộ tính cách trong `voicePersona` theo nhánh TN-3 của người dùng (đơn vị chia nhóm: LAUNCH-VOI mục 3), người dùng ngoài TN-3 dùng `voicePersonaDefault` (mặc định `attendant`). Người dùng không chọn bộ tính cách trong app. |
| BR-VOI-40 | Luôn là trợ lý AI của Vexere | Câu mở đầu của mọi bộ tính cách nói đây là trợ lý AI của Vexere. Trợ lý không nhận là người thật, nhân viên Vexere, nhân viên hay tiếp viên của hãng bay nào. |
| BR-VOI-41 | Khoá được ghi đè | Bộ câu của một tính cách chỉ ghi đè được khoá `voice.prompt.*`, `voice.err.*`, `voice.own.*`, `voice.persona.*` và thêm được khoá `voice.tease.*`. Mọi khoá `voice.*` khác dùng chung cho mọi bộ. |
| BR-VOI-42 | Chỉ trêu lỗi nhập | Khi `teaseLevel` của bộ đang dùng lớn hơn 0, trợ lý dùng câu `voice.tease.*` thay câu `voice.err.*` chỉ khi giá trị là lỗi nhập và VR không qua nằm trong `voiceTeaseRules`. Lỗi nhận dạng dùng câu `voice.err.*`. |
| BR-VOI-43 | Lỗi của trợ lý thì nhận lỗi | Khi người dùng sửa giá trị trợ lý đã ghi (BR-VOI-22, BR-VOI-63), khi trợ lý hỏi đánh vần (BR-VOI-17) và khi ồn (BR-VOI-34), trợ lý dùng câu `voice.own.*` của bộ đang dùng và không trêu. |
| BR-VOI-44 | Giới hạn câu trêu | Số câu trêu mỗi phiên không vượt số nhỏ hơn giữa `teaseLevel` của bộ đang dùng và `voiceMaxTeasesPerSession`. Mỗi trường có tối đa 1 câu trêu, lần lỗi sau của cùng trường dùng câu `voice.err.*`. |
| BR-VOI-45 | Công tắc Chế độ nghiêm túc | Khi bộ đang dùng không phải bộ trung tính, SCR-VOI-03 hiện công tắc `voice.persona.seriousToggle`. Trạng thái công tắc được nhớ theo thiết bị. |
| BR-VOI-46 | Nói để chuyển nghiêm túc | Khi người dùng nói một câu trong `voiceSeriousPhrases`, hệ thống bật công tắc Chế độ nghiêm túc như BR-VOI-45, BR-VOI-62 và trợ lý nói `voice.persona.seriousOn` của bộ đang dùng trước khi chuyển. |
| BR-VOI-47 | Chọn giọng nam hoặc nữ | SCR-VOI-03 có nút `voice.voice.label` mở hai lựa chọn `voice.voice.female`, `voice.voice.male`. Lựa chọn mặc định là giọng mặc định của bộ đang dùng. |
| BR-VOI-57 | Đổi bộ bằng cấu hình máy chủ | PO đổi bộ tính cách hoặc `voicePersonaDefault` bằng cấu hình máy chủ, không cần phát hành app. Bộ mới áp từ phiên nói kế tiếp. |
| BR-VOI-58 | Trả lời trợ lý là ai | Khi người dùng hỏi trợ lý là ai hoặc có phải người thật không, trợ lý nói `voice.prompt.isAi` của bộ đang dùng. Câu này của mọi bộ nói rõ là trợ lý AI của Vexere. |
| BR-VOI-59 | Chặn bộ câu chưa duyệt | Công cụ cấu hình máy chủ chỉ lưu bộ câu có ngày duyệt của thương hiệu và pháp chế không sớm hơn ngày sửa câu gần nhất. Thiếu ngày duyệt hoặc ngày duyệt sớm hơn thì công cụ hiện `voice.config.error.notApproved`, không lưu (→ DL-VOI-05, DL-VOI-08). |
| BR-VOI-60 | Câu trêu viết sẵn | Trợ lý chỉ nói câu trêu lấy từ khoá `voice.tease.*` của bộ đang dùng, không dùng câu do mô hình ngôn ngữ tự sinh (→ DL-VOI-05). |
| BR-VOI-61 | Nội dung câu trêu | Câu trêu nói về giá trị, không nói về người: không nhắc tuổi, ngoại hình, giới tính, vùng miền, giọng nói hay cách phát âm, và không chứa giá trị của trường. |
| BR-VOI-62 | Khi bật Chế độ nghiêm túc | Khi công tắc Chế độ nghiêm túc bật, từ câu kế tiếp trợ lý dùng câu của bộ trung tính và giọng đọc trung tính cùng giới tính đã chọn (BR-VOI-47). |
| BR-VOI-64 | Áp dụng giọng đã chọn | Giọng người dùng chọn theo BR-VOI-47 áp từ câu kế tiếp; bộ câu đang dùng giữ nguyên. |
| BR-VOI-65 | Nhớ giọng theo thiết bị | Hệ thống lưu `voiceGender` theo thiết bị; phiên nói sau trên cùng thiết bị dùng giọng đã lưu. |

## State Machine

```
Chưa bắt đầu → Chờ đồng ý → Xin quyền micro → Trợ lý đang nói
Trợ lý đang nói → Đang nghe → Đang xử lý → Trợ lý đang nói    (câu trả lời; xác nhận lượt đọc lại bằng lời)
Trợ lý đang nói → Đang nghe                                     (chạm phụ đề ở SCR-VOI-03 để bỏ qua phần câu còn lại)
Đang xử lý → Đọc lại → Đang nghe                               (khối hành khách đủ trường, hoặc vừa sửa khối đó bằng lời; đọc xong thì nghe)
Đọc lại / Đang nghe → Trợ lý đang nói                          (chạm Xác nhận hoặc chạm một dòng ở SCR-VOI-04)
Trợ lý đang nói / Đang nghe → Trợ lý đang nói                  (chạm Xác nhận cạnh ô email; các lượt đọc lại họ tên, số điện thoại, email liên hệ thuộc trạng thái nào: OQ-VOI-15)
Trợ lý đang nói / Đang nghe → Trợ lý đang nói                  (chạm một khối để hỏi lại, SCR-VOI-04 không mở; BR-VOI-49)
Đang nghe / Trợ lý đang nói / Đang xử lý / Đọc lại → Tạm dừng → (Nói tiếp) → Trợ lý đang nói
Tạm dừng → Đọc lại                                             (Nói tiếp sau khi gõ xong ô chuyển sang gõ, khối đủ trường; BR-VOI-51)
Tạm dừng → Đọc lại                                             (Nói tiếp khi phiên tạm dừng giữa lượt đọc lại hành khách; BR-VOI-31, BR-VOI-18)
Tạm dừng → Kết thúc (hết hạn tạm dừng)
Trợ lý đang nói / Đang nghe / Đang xử lý ở SCR-VOI-05 → Kết thúc (hoàn tất), hoặc → Trợ lý đang nói ở SCR-VOI-03 (còn lỗi chặn)
Mọi trạng thái sau Chờ đồng ý → Kết thúc (chuyển sang gõ | rời bước 1)
```

Mã trạng thái lưu ở `voiceSessionState`: Chờ đồng ý `awaiting_consent` · Xin quyền micro `requesting_mic` · Trợ lý đang nói `speaking` · Đang nghe `listening` · Đang xử lý `processing` · Đọc lại `reading_back` · Tạm dừng `paused` · Kết thúc `ended`. Chưa bắt đầu là lúc chưa có phiên. Lý do kết thúc ghi ở `endedReason`: hoàn tất `completed`, chuyển sang gõ `switched_to_typing`, rời bước 1 `left_step`, hết hạn tạm dừng `paused_timeout`.

| Từ | Đến | Trigger | Ai kích hoạt | Ghi chú |
|---|---|---|---|---|
| Chưa bắt đầu | Chờ đồng ý | Chạm `voice.action.start`, thiết bị chưa có `consentRecord` | Người dùng | BR-VOI-02, BR-VOI-03 |
| Chưa bắt đầu | Xin quyền micro | Chạm `voice.action.start`, đã có `consentRecord` | Người dùng | BR-VOI-04 |
| Chờ đồng ý | Xin quyền micro | Chọn ô và chạm `voice.consent.start` | Người dùng | BR-VOI-02 |
| Chờ đồng ý | Chưa bắt đầu | Chạm `voice.consent.cancel` | Người dùng | Không lưu gì |
| Xin quyền micro | Trợ lý đang nói | Quyền được cấp | Hệ điều hành | BR-VOI-05 |
| Xin quyền micro | Kết thúc (chuyển sang gõ) | Quyền bị từ chối, người dùng chạm `voice.action.switchToTyping` | Người dùng | BR-VOI-04 |
| Trợ lý đang nói | Đang nghe | Trợ lý đọc xong câu hỏi | Hệ thống | BR-VOI-36 |
| Trợ lý đang nói (SCR-VOI-04 không mở) | Đang nghe | Chạm phụ đề ở SCR-VOI-03 | Người dùng | UI/UX Notes; trợ lý ngừng đọc, phụ đề hiện đủ câu, micro mở (BR-VOI-36) |
| Đang nghe | Đang xử lý | Người dùng ngừng nói | Hệ thống | |
| Đang xử lý | Trợ lý đang nói | Có kết quả nhận dạng | Hệ thống | BR-VOI-10 → BR-VOI-17, BR-VOI-42 |
| Đang xử lý | Đọc lại | Khối hành khách đủ trường và qua VR-PAX | Hệ thống | BR-VOI-18. Các lượt đọc lại họ tên, số điện thoại (BR-VOI-25, BR-VOI-53) và email (BR-VOI-26) của khối liên hệ thuộc trạng thái nào: chưa quyết, xem OQ-VOI-15 |
| Đọc lại | Đang nghe | Trợ lý đọc xong lượt đọc lại | Hệ thống | BR-VOI-36; SCR-VOI-04 vẫn mở khi là lượt đọc lại hành khách |
| Đang xử lý | Trợ lý đang nói | Người dùng nói một câu trong `voiceConfirmPhrases` sau lượt đọc lại | Hệ thống | BR-VOI-21, BR-VOI-25, BR-VOI-53; sau lượt đọc lại email thì trợ lý nói `voice.prompt.emailTap` (BR-VOI-54) |
| Đang xử lý | Đọc lại | Người dùng nói sửa một trường sau lượt đọc lại hành khách | Hệ thống | BR-VOI-22; trợ lý nói `voice.own.corrected` rồi đọc lại. Lượt đọc lại sau khi sửa liên hệ bằng lời (BR-VOI-63): OQ-VOI-15 |
| Đọc lại, Đang nghe | Trợ lý đang nói | Chạm `pax.action.confirm` ở SCR-VOI-04 | Người dùng | BR-VOI-21. Chạm khi phiên Tạm dừng hoặc Đang xử lý: OQ-VOI-18 |
| Trợ lý đang nói, Đang nghe | Trợ lý đang nói (SCR-VOI-05) | Chạm `pax.action.confirm` cạnh ô email, mọi ô khác của khối liên hệ đã `confirmed = true` | Người dùng | BR-VOI-26, BR-VOI-27; trợ lý đọc `voice.readback.summary`. Trạng thái nguồn khi đang ở lượt đọc lại email: OQ-VOI-15. Chạm khi phiên Tạm dừng hoặc Đang xử lý: OQ-VOI-18 |
| Đang nghe, Trợ lý đang nói, Đang xử lý, Đọc lại | Tạm dừng | Chạm `voice.action.pause` (chỉ ở SCR-VOI-03 khi SCR-VOI-04 đóng), im lặng, mất mạng, app ra nền, BR-VOI-23 | Người dùng, hệ thống | BR-VOI-23, BR-VOI-31 → BR-VOI-35 |
| Tạm dừng | Trợ lý đang nói | Chạm `voice.action.resume` hoặc `voice.action.retry`, trừ các trường hợp ở hai dòng dưới | Người dùng | BR-VOI-31, BR-VOI-33; trợ lý đọc lại câu hỏi gần nhất. Sau BR-VOI-23 mà khối còn thiếu trường thì trợ lý hỏi tiếp khối đang hỏi (BR-VOI-51) |
| Tạm dừng | Đọc lại | Ô chuyển sang gõ theo BR-VOI-23 đã qua VR-PAX, khối đủ trường, người dùng chạm `voice.action.resume` | Người dùng | BR-VOI-51, BR-VOI-18 |
| Tạm dừng | Đọc lại | Phiên tạm dừng khi đang ở lượt đọc lại hành khách, người dùng chạm `voice.action.resume` | Người dùng | BR-VOI-31 (đọc lại câu gần nhất), BR-VOI-18 |
| Trợ lý đang nói, Đang nghe, Đang xử lý (SCR-VOI-05) | Kết thúc (hoàn tất) | Xác nhận cả đoàn bằng lời hoặc chạm `voice.action.confirmAll`, không còn lỗi chặn | Người dùng | BR-VOI-28. Chạm `voice.action.confirmAll` khi phiên Tạm dừng: OQ-VOI-18 |
| Trợ lý đang nói, Đang nghe, Đang xử lý (SCR-VOI-05) | Trợ lý đang nói (SCR-VOI-03) | Xác nhận cả đoàn bằng lời hoặc chạm `voice.action.confirmAll` khi bước 1 còn lỗi chặn hoặc trường `confirmed = false` | Người dùng | BR-VOI-29; trợ lý nói `voice.prompt.blocked` rồi hỏi lại trường lỗi đầu tiên |
| Mọi trạng thái sau "Chờ đồng ý" | Kết thúc (chuyển sang gõ) | Chạm `voice.action.switchToTyping` | Người dùng | BR-VOI-30 |
| Mọi trạng thái sau "Chờ đồng ý" | Kết thúc (rời bước 1) | App rời bước 1 mà không qua BR-VOI-28 | Người dùng | BR-VOI-55 |
| Tạm dừng | Kết thúc (hết hạn tạm dừng) | Ở Tạm dừng quá `voicePausedTimeoutMin` phút | Hệ thống | BR-VOI-56 |
| Trợ lý đang nói, Đang nghe (SCR-VOI-04 không mở) | Trợ lý đang nói | Chạm một khối hành khách ở dải tiến độ hoặc thẻ hành khách ở SCR-VOI-05 | Người dùng | BR-VOI-49, BR-VOI-50; ở trạng thái khác, chạm không có tác dụng |
| Đọc lại, Đang nghe | Trợ lý đang nói | Chạm một dòng ở SCR-VOI-04 | Người dùng | BR-VOI-52. Chạm khi phiên Tạm dừng hoặc Đang xử lý: OQ-VOI-18 |

Công tắc Chế độ nghiêm túc và nút chọn giọng không đổi trạng thái của phiên; chúng đổi bộ câu hoặc giọng đọc từ câu kế tiếp (BR-VOI-62, BR-VOI-64).

## Acceptance Criteria

> **Bối cảnh chung:** như Bối cảnh chung của `../mod-dien-thong-tin-hanh-khach-ai-overview.md` (HAN → SGN, 07/01/2027, Vietjet; 2 người lớn, 1 trẻ em, 1 em bé; HK1 NGUYỄN VĂN MẪU 12/03/1988 Nam 001099000000; HK2 TRẦN THỊ MẪU 05/08/1990 Nữ 001190000000; HK3 NGUYỄN MINH MẪU 02/05/2018 Nam 001218000000; HK4 NGUYỄN AN MẪU 10/10/2025 Nữ 001225000000). Thêm: app iOS; `flag_pax_c1`, `flag_pax_voice` bật; thiết bị đã có `consentRecord` giọng nói phiên bản 1 và đã cấp quyền micro; bộ tính cách (c) trung tính để kiểm câu chung (bộ mặc định khi ra người dùng là (a), BR-VOI-39); trừ khi AC ghi khác. Ba bộ tính cách theo bảng `### Bộ tính cách mẫu`; `voiceTeaseRules` = VR-PAX-03, VR-PAX-07; `voiceMaxTeasesPerSession` = 2. Liên hệ giả: số 0900000000, email mau.nguyen@example.com. Lời nói mẫu của HK1: "Nguyễn Văn Mẫu, nam, sinh ngày mười hai tháng ba năm một chín tám tám, căn cước không không một không chín chín không không không không không không".

### Nhóm A — Trợ lý chỉ mở trên app, sau đồng ý bằng ô chọn và quyền micro

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-01 | Bối cảnh chung | Người dùng vào bước 1 trên app | Nút `voice.action.start` hiện trên khối Hành khách 1 và trong hàng nút cách điền của mỗi khối (BR-VOI-01, UI/UX Notes, US-VOI-01) |
| AC-VOI-02 | Mobile web, hai cờ bật | Người dùng vào bước 1 | Không có nút `voice.action.start` (BR-VOI-01) |
| AC-VOI-03 | Thiết bị chưa có `consentRecord` giọng nói | Người dùng chạm `voice.action.start` | SCR-VOI-02 hiện bốn câu `voice.consent.ai`, `voice.consent.noRecording`, `voice.consent.location`, `voice.consent.data`, ô `voice.consent.checkbox` không chọn, nút `voice.consent.start` không hoạt động (BR-VOI-03, GBR-PAX-25, US-VOI-09) |
| AC-VOI-04 | Như AC-VOI-03 | Người dùng nói "tôi đồng ý" mà không chạm ô | Không có `consentRecord`; nút `voice.consent.start` vẫn không hoạt động; micro không mở (BR-VOI-02) |
| AC-VOI-05 | Như AC-VOI-03 | Người dùng chọn ô và chạm `voice.consent.start` | `consentRecord` được lưu; hệ điều hành hỏi quyền micro (BR-VOI-02, BR-VOI-04) |
| AC-VOI-06 | Như AC-VOI-05 | Người dùng từ chối quyền micro | Hiện `voice.error.micDenied` với `voice.action.openSettings` và `voice.action.switchToTyping`; SCR-VOI-03 không mở (BR-VOI-04) |

### Nhóm B — Người dùng biết mình đang nói với AI

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-07 | Bối cảnh chung | Phiên nói bắt đầu | Trợ lý đọc và SCR-VOI-03 hiện "Mình là trợ lý AI của Vexere. Chuyến này có 2 người lớn, 1 trẻ em, 1 em bé. Mình sẽ hỏi lần lượt từng người." (BR-VOI-05, US-VOI-09) |
| AC-VOI-08 | Phiên nói đang chạy | Người dùng xem SCR-VOI-03, SCR-VOI-04, SCR-VOI-05 | Cả ba màn hiện nhãn `voice.label.aiVoice` (BR-VOI-06) |
| AC-VOI-09 | Môi trường test | QC lấy âm thanh trợ lý phát trong một phiên | Âm thanh có dấu hiệu máy đọc được theo định dạng chốt ở OQ-VOI-01 (BR-VOI-07) |

### Nhóm C — Trợ lý hỏi theo thứ tự khối và ghi đúng khối

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-10 | Form trống | Phiên nói bắt đầu từ nút đầu form | Sau câu mở đầu, trợ lý hỏi "Hành khách 1 là Người lớn từ 12 tuổi. Bạn đọc giúp mình họ tên, ngày sinh, giới tính và số giấy tờ của người này." (BR-VOI-08, BR-VOI-09, US-VOI-02) |
| AC-VOI-11 | Khối 1 đã gõ đủ và `confirmed = true` | Phiên nói bắt đầu từ nút đầu form | Câu hỏi đầu tiên là cho Hành khách 2 (BR-VOI-08) |
| AC-VOI-12 | Form trống | Phiên nói bắt đầu từ nút trong khối 3 | Câu hỏi đầu tiên là cho Hành khách 3; sau khi khối 3 được xác nhận, trợ lý hỏi Hành khách 1 (BR-VOI-08, BR-VOI-48) |
| AC-VOI-13 | Trợ lý đang hỏi khối 1 | Người dùng nói lời mẫu của HK1 | Khối 1 có `Họ` NGUYEN, `Tên đệm và tên` VAN MAU, ngày sinh 12/03/1988, Nam, số 001099000000; mọi trường `fieldSource = voice`, `confirmed = false` (BR-VOI-10, GBR-PAX-19, GBR-PAX-20, US-VOI-01) |
| AC-VOI-14 | Trợ lý đang hỏi khối 1 | Người dùng nói "Ngày sinh mười hai tháng ba năm một chín tám tám, nam, căn cước không không một không chín chín không không không không không không, tên Nguyễn Văn Mẫu" | Khối 1 có cùng giá trị như AC-VOI-13 (BR-VOI-10) |
| AC-VOI-15 | `compoundSurnames` có "Âu Dương"; trợ lý đang hỏi khối 2 | Người dùng nói "Âu Dương Thị Mẫu" | Trợ lý hỏi "Họ của người này là ÂU DƯƠNG, đúng không?"; người dùng nói "Đúng" thì `Họ` là AU DUONG, `Tên đệm và tên` là THI MAU (BR-VOI-11) |
| AC-VOI-16 | Trợ lý đang hỏi khối 1 | Người dùng nói lời mẫu của HK1 | `Họ` là NGUYEN; trợ lý không hỏi `voice.prompt.confirmSurname` (BR-VOI-11) |
| AC-VOI-17 | Trợ lý đang hỏi khối 2 | Người dùng nói họ tên, ngày sinh, số giấy tờ của HK2, không nói giới tính | Trợ lý hỏi "Hành khách 2 là nam hay nữ?"; ô giới tính trống tới khi người dùng trả lời (BR-VOI-12) |
| AC-VOI-18 | Trợ lý đang hỏi khối 4 | Người dùng nói "bé gái" trong câu | Ô giới tính khối 4 là Nữ (BR-VOI-12) |
| AC-VOI-19 | Trợ lý đang hỏi khối 1; khối 3 trống | Người dùng nói "Bé Nguyễn Minh Mẫu, bé trai, sinh ngày hai tháng năm năm hai không một tám, số không không một hai một tám không không không không không không" | Thông tin ghi vào khối 3; trợ lý nói "Mình đã điền người này vào Hành khách 3, Trẻ em." rồi hỏi lại khối 1 (BR-VOI-13) |
| AC-VOI-20 | Trợ lý đang hỏi khối 1 | Người dùng nói "Nguyễn Văn Mẫu và Trần Thị Mẫu, sinh năm tám tám và chín mươi" | Trợ lý nói `voice.prompt.clarify`; khối 1 và khối 2 không có giá trị mới (BR-VOI-14) |
| AC-VOI-21 | Trợ lý đang hỏi khối 1 | Người dùng đọc số giấy tờ 11 chữ số 00109900000 | Trợ lý nói "Số định danh cần đủ 12 chữ số, mình mới nghe được 11 số. Bạn đọc lại số giấy tờ giúp mình." và hỏi lại số giấy tờ; ô số giấy tờ khối 1 hiện `pax.error.docDigits` (BR-VOI-15, VR-PAX-07, GBR-PAX-22) |
| AC-VOI-22 | Trợ lý đang hỏi khối 3; khối 1, 2 đã xác nhận, khối 4 trống | Người dùng nói ngày sinh 02/05/2012 | Trợ lý nói `voice.err.ageMismatch` với tuổi 14 và hỏi lại ngày sinh; ô hiện `pax.error.ageMismatch` và `pax.action.searchAgain` (BR-VOI-16, GBR-PAX-22) |
| AC-VOI-23 | Trợ lý đang hỏi khối 3 | Người dùng nói ngày sinh 02/05/2018 | Không có lỗi; khi khối đủ trường, trợ lý tới lượt đọc lại (BR-VOI-16, BR-VOI-18) |
| AC-VOI-69 | Khối 1 → 4 đã xác nhận; trợ lý đang hỏi khối liên hệ | Người dùng chạm Hành khách 1 ở dải tiến độ | Trợ lý nói "Hành khách 1 là Người lớn từ 12 tuổi. Bạn đọc giúp mình họ tên, ngày sinh, giới tính và số giấy tờ của người này."; giá trị khối 1 không đổi (BR-VOI-49, BR-VOI-09). Trạng thái xác nhận của khối 1 ngay sau khi chạm theo OQ-VOI-16 (BR-VOI-50) |
| AC-VOI-70 | Như AC-VOI-69 | Người dùng nói "Số giấy tờ không không một không chín chín không không không không không một" | Số giấy tờ khối 1 thành 001099000001, `fieldSource = voice`, `originalSource = voice`; mọi trường khối 1 `confirmed = false`; trợ lý tới lượt đọc lại khối 1 (BR-VOI-50, BR-VOI-18, GBR-PAX-35, GBR-PAX-36, GBR-PAX-38) |
| AC-VOI-71 | Mọi khối và khối liên hệ đã `confirmed = true`; SCR-VOI-05 đang hiện | Người dùng chạm thẻ Hành khách 2 | Màn về SCR-VOI-03; trợ lý hỏi `voice.prompt.askPax` cho Hành khách 2; sau khi khối 2 được xác nhận lại, trợ lý đọc lại `voice.readback.summary` (BR-VOI-49, BR-VOI-27) |
| AC-VOI-80 | Khối 1 có `Họ` NGUYEN do người dùng gõ (`fieldSource = typed`), các trường khác trống | Phiên nói bắt đầu từ nút trong khối 1; người dùng nói "Trần Văn Mẫu, nam, sinh ngày mười hai tháng ba năm một chín tám tám, căn cước không không một không chín chín không không không không không không" | `Họ` khối 1 giữ NGUYEN, `fieldSource = typed`; `Tên đệm và tên` VAN MAU, ngày sinh, giới tính, số giấy tờ có `fieldSource = voice`, `confirmed = false`; trợ lý tới lượt đọc lại khối 1 (BR-VOI-10, GBR-PAX-23, GBR-PAX-35) |
| AC-VOI-81 | Như AC-VOI-69 | Người dùng nói lời mẫu của HK1, giá trị như cũ | Giá trị khối 1 không đổi, mọi trường `confirmed = false`; trợ lý tới lượt đọc lại khối 1; người dùng nói "Đúng rồi" thì mọi trường khối 1 chuyển `confirmed = true` (BR-VOI-50, BR-VOI-18, BR-VOI-21) |
| AC-VOI-89 | Sau AC-VOI-21: khối 1 có họ tên, ngày sinh, giới tính như AC-VOI-13, số giấy tờ 00109900000, ô số giấy tờ hiện `pax.error.docDigits` | Người dùng đọc lại số giấy tờ 12 chữ số 001099000000 | Số giấy tờ khối 1 thành 001099000000, `fieldSource = voice`, `confirmed = false`; ô hết `pax.error.docDigits`; trợ lý tới lượt đọc lại khối 1 (BR-VOI-15, BR-VOI-18, GBR-PAX-35, GBR-PAX-36) |
| AC-VOI-91 | Sau AC-VOI-22: ô ngày sinh khối 3 là 02/05/2012, hiện `pax.error.ageMismatch` | Người dùng nói lại ngày sinh 02/05/2018 | Ngày sinh khối 3 thành 02/05/2018, `fieldSource = voice`, `confirmed = false`; ô hết `pax.error.ageMismatch`; khi khối đủ trường, trợ lý tới lượt đọc lại (BR-VOI-16, BR-VOI-18, GBR-PAX-35, GBR-PAX-36) |

### Nhóm D — Mỗi hành khách được đọc lại và xác nhận

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-24 | Trợ lý đang hỏi khối 2; độ tin cậy nhận dạng của từ "Lê" dưới `voiceNameConfidence` | Người dùng nói "Lê Thị Mẫu, nữ, …" | Trước lượt đọc lại, trợ lý hỏi "Họ của Hành khách 2 viết là LÊ (chữ L) hay NÊ (chữ N)? Bạn đánh vần giúp mình." (BR-VOI-17, US-VOI-06) |
| AC-VOI-25 | Như AC-VOI-24; từ "Mẫu" có độ tin cậy trên ngưỡng và không có cặp âm dễ nhầm trong `vnNameLexicon` | Trợ lý xử lý từ "Mẫu" | Trợ lý không hỏi đánh vần từ "Mẫu" (BR-VOI-17) |
| AC-VOI-26 | Khối 1 đủ trường sau AC-VOI-13 | Hệ thống tới lượt đọc lại | Trợ lý đọc "Hành khách 1: tên in trên vé NGUYEN, VAN MAU. Nam, ngày sinh 12/03/1988. Số giấy tờ 001 099 000 000. Đúng không?"; SCR-VOI-04 hiện cùng nội dung và dòng "Tên in trên vé: NGUYEN / VAN MAU" (BR-VOI-18, BR-VOI-19, US-VOI-04) |
| AC-VOI-27 | Khối 4 đủ trường | Hệ thống tới lượt đọc lại khối 4 | Trợ lý đọc "Em bé đi cùng Hành khách 1." ngay trước `voice.readback.pax` của khối 4; SCR-VOI-04 hiện dòng "đi cùng Hành khách 1" (BR-VOI-18, GBR-PAX-03) |
| AC-VOI-28 | Khối 4 có `Tên đệm và tên` là A | Hệ thống tới lượt đọc lại khối 4 | Lượt đọc lại có thêm câu "Lưu ý: Tên chỉ có 1 chữ cái. Hãng có thể từ chối tên này; kiểm tra lại theo giấy tờ."; người dùng nói "Đúng" thì khối 4 vẫn được xác nhận (BR-VOI-20, GBR-PAX-12) |
| AC-VOI-29 | Lượt đọc lại khối 1 | Người dùng nói "Đúng rồi" | Mọi trường khối 1 `confirmed = true`; nhãn `pax.badge.unconfirmed` mất; trợ lý nói "Đã xác nhận Hành khách 1." (BR-VOI-21, GBR-PAX-20) |
| AC-VOI-30 | Lượt đọc lại khối 1 | Người dùng chạm `pax.action.confirm` ở SCR-VOI-04 | Kết quả như AC-VOI-29 (BR-VOI-21) |
| AC-VOI-31 | Lượt đọc lại khối 2, `Họ` là NE | Người dùng nói "Sai rồi, họ là Lê, chữ L" | `Họ` khối 2 thành LE; trợ lý nói `voice.own.corrected` rồi đọc lại khối 2 từ đầu (BR-VOI-22, US-VOI-05) |
| AC-VOI-32 | Số giấy tờ khối 1 đã không qua VR-PAX-07 một lần | Người dùng đọc lại số giấy tờ 13 chữ số | Trợ lý nói "Mình nghe chưa rõ số giấy tờ. Bạn gõ ô này giúp mình, rồi chạm Nói tiếp."; micro tắt; ô số giấy tờ khối 1 nhận focus, bàn phím mở (BR-VOI-23) |
| AC-VOI-33 | Như AC-VOI-32, sau đó người dùng gõ 001099000000 | Người dùng chạm `voice.action.resume` | Trợ lý tới lượt đọc lại khối 1; ô số giấy tờ có `fieldSource = typed`, `confirmed = true` (BR-VOI-23, BR-VOI-51, GBR-PAX-20) |
| AC-VOI-72 | Trợ lý đang hỏi khối 2; `vnNameLexicon` có cả "Trinh" và "Chinh"; độ tin cậy của từ "Trinh" từ `voiceNameConfidence` trở lên | Người dùng nói "Trần Thị Trinh, nữ, …" | Trước lượt đọc lại, trợ lý hỏi "Tên đệm và tên của Hành khách 2 viết là TRINH (chữ TR) hay CHINH (chữ CH)? Bạn đánh vần giúp mình." (BR-VOI-17, US-VOI-06) |
| AC-VOI-73 | Lượt đọc lại khối 2; người dùng đã sửa `Họ` bằng lời một lần như AC-VOI-31 | Người dùng sửa `Họ` bằng lời lần thứ hai | Trợ lý nói "Mình nghe chưa rõ họ. Bạn gõ ô này giúp mình, rồi chạm Nói tiếp."; micro tắt; ô Họ khối 2 nhận focus, bàn phím mở (BR-VOI-23) |
| AC-VOI-74 | Lượt đọc lại khối 1 | Người dùng chạm dòng Ngày sinh ở SCR-VOI-04 | Trợ lý nói "Bạn đọc lại ngày sinh của Hành khách 1 giúp mình."; người dùng nói ngày sinh mới thì giá trị được thay và khối 1 được đọc lại từ đầu (BR-VOI-52, US-VOI-05) |
| AC-VOI-82 | Lượt đọc lại khối 1 sau AC-VOI-80 | Người dùng nói "Sai rồi, họ là Trần" | `Họ` khối 1 thành TRAN, `fieldSource = voice`, `confirmed = false`; trợ lý nói `voice.own.corrected` rồi đọc lại khối 1 từ đầu (BR-VOI-22, GBR-PAX-35, GBR-PAX-36, US-VOI-05) |
| AC-VOI-83 | Lượt đọc lại khối 1 | Trợ lý đọc xong `voice.readback.pax` | Phiên chuyển Đang nghe: SCR-VOI-03 hiện `voice.status.listening`, chỉ báo micro của hệ điều hành bật, SCR-VOI-04 vẫn mở (BR-VOI-18, BR-VOI-36) |
| AC-VOI-92 | Như AC-VOI-24 | Người dùng đánh vần "Nờ, ê, Nê. Chữ N." | `Họ` khối 2 là NE, `fieldSource = voice`, `confirmed = false`; trợ lý tới lượt đọc lại khối 2 (BR-VOI-17, BR-VOI-18, GBR-PAX-35, GBR-PAX-36) |

### Nhóm E — Khối liên hệ được điền bằng lời, email phải chạm xác nhận

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-34 | Khối 1 → 4 đã xác nhận | Trợ lý hỏi `voice.prompt.contactIsPax1`, người dùng nói "Đúng, là tôi" | Ô `pax.label.contactIsPax1` được chọn; ô `Họ và tên` liên hệ là NGUYEN VAN MAU, `confirmed = true`; trợ lý hỏi `voice.prompt.askPhone` (BR-VOI-24, GBR-PAX-17, GBR-PAX-34, US-VOI-03) |
| AC-VOI-35 | Như AC-VOI-34 | Người dùng nói "Không" | Ô `pax.label.contactIsPax1` không chọn; trợ lý hỏi `voice.prompt.askContactName` (BR-VOI-24) |
| AC-VOI-36 | Trợ lý hỏi `voice.prompt.askPhone` | Người dùng đọc "không chín không không, không không không, không không không" rồi nói "Đúng" sau lượt đọc lại | Trợ lý đọc "Số điện thoại 0900 000 000. Đúng không?"; ô số điện thoại là 0900000000, `confirmed = true` (BR-VOI-25, BR-VOI-19) |
| AC-VOI-37 | Trợ lý hỏi `voice.prompt.askEmail` | Người dùng đọc email mau.nguyen@example.com, rồi nói "Đúng" | Trợ lý đọc email theo từng ký tự; ô email vẫn `confirmed = false`; trợ lý nói `voice.prompt.emailTap` (BR-VOI-26, BR-VOI-54) |
| AC-VOI-38 | Như AC-VOI-37 | Người dùng chạm `pax.action.confirm` cạnh ô email | Ô email `confirmed = true` (BR-VOI-26) |
| AC-VOI-75 | Như AC-VOI-35 | Người dùng nói "Trần Thị Mẫu" | Trợ lý đọc "Người liên hệ TRAN THI MAU. Đúng không?"; ô `Họ và tên` liên hệ là TRAN THI MAU, `confirmed = false`; người dùng nói "Đúng" thì ô chuyển `confirmed = true` và trợ lý hỏi `voice.prompt.askPhone` (BR-VOI-53, US-VOI-03) |
| AC-VOI-84 | Như AC-VOI-75; trợ lý vừa đọc "Người liên hệ TRAN THI MAU. Đúng không?" | Người dùng nói "Sai rồi, là Trần Văn Mẫu" | Ô `Họ và tên` liên hệ thành TRAN VAN MAU, `fieldSource = voice`, `confirmed = false`; trợ lý nói "Mình đã sửa theo lời bạn. Mình đọc lại để bạn kiểm tra nhé." rồi "Người liên hệ TRAN VAN MAU. Đúng không?" (BR-VOI-63, BR-VOI-53, GBR-PAX-35, GBR-PAX-36, US-VOI-03) |
| AC-VOI-85 | Trợ lý vừa đọc "Số điện thoại 0900 000 000. Đúng không?" | Người dùng nói "Sai rồi, số là không chín không không, không không không, không không một" | Ô số điện thoại thành 0900000001, `fieldSource = voice`, `confirmed = false`; trợ lý nói `voice.own.corrected` rồi đọc "Số điện thoại 0900 000 001. Đúng không?" (BR-VOI-63, BR-VOI-25, BR-VOI-19, GBR-PAX-35, GBR-PAX-36) |
| AC-VOI-86 | Mọi khối và khối liên hệ đã `confirmed = true`; ô `pax.label.contactIsPax1` đã chọn; SCR-VOI-05 đang hiện | Người dùng chạm thẻ Hành khách 1, nói lời mẫu của HK1, rồi nói "Đúng rồi" ở lượt đọc lại | Sau khi người dùng nói lời mẫu của HK1: mọi trường khối 1 và ô `Họ và tên` liên hệ có `confirmed = false`. Sau khi khối 1 được xác nhận lại: ô `Họ và tên` liên hệ tự chuyển `confirmed = true` (BR-VOI-24, BR-VOI-50, GBR-PAX-34) |

### Nhóm F — Phiên kết thúc bằng một lần xác nhận cả đoàn

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-39 | Mọi khối và khối liên hệ đã `confirmed = true` | Hệ thống tới bước cuối | Trợ lý đọc `voice.readback.summary`; SCR-VOI-05 liệt kê HK1, HK2, HK3, HK4 theo thứ tự khối, kèm liên hệ (BR-VOI-27, GBR-PAX-05) |
| AC-VOI-40 | Như AC-VOI-39 | Người dùng nói "Xác nhận" | App sang Tiện ích, không hiện hộp "Xác nhận thông tin hành khách" (RA-50); `pax_step_completed` có `methodsUsed` chứa `voice` và có `voiceSessionId` của phiên (BR-VOI-28, US-VOI-10) |
| AC-VOI-41 | Như AC-VOI-39 | Người dùng chạm `voice.action.confirmAll` | Kết quả như AC-VOI-40 (BR-VOI-28) |
| AC-VOI-42 | Người dùng đã chuyển sang gõ, sửa số giấy tờ khối 2 thành 11 chữ số, rồi mở lại phiên nói tới SCR-VOI-05 | Người dùng nói "Xác nhận" | Trợ lý nói `voice.prompt.blocked` với Hành khách 2 và số giấy tờ, hỏi lại số giấy tờ; màn ở lại bước 1 (BR-VOI-29, GBR-PAX-21) |

### Nhóm G — Dừng, rời, gián đoạn không làm mất dữ liệu

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-43 | Khối 1, 2 đã xác nhận bằng lời; trợ lý đang hỏi khối 3 | Người dùng chạm `voice.action.switchToTyping` | Micro tắt; màn về SCR-PAX-01; khối 1, 2 giữ giá trị, `fieldSource = voice`, `confirmed = true`; focus ở ô Họ khối 3 (BR-VOI-30, US-VOI-07) |
| AC-VOI-44 | Trợ lý đang nghe | Người dùng chạm `voice.action.pause`, rồi chạm `voice.action.resume` | Micro tắt, hiện `voice.status.paused`; sau khi chạm Nói tiếp, trợ lý đọc lại câu hỏi gần nhất (BR-VOI-31) |
| AC-VOI-45 | Trợ lý vừa hỏi khối 2 | Người dùng im lặng quá `voiceSilenceTimeoutSec` hai lần | Lần đầu trợ lý nói `voice.prompt.silence`; lần sau phiên chuyển Tạm dừng, hiện `voice.status.paused` (BR-VOI-32) |
| AC-VOI-46 | Khối 1 đã xác nhận; trợ lý đang nghe khối 2 | Mạng mất quá `voiceNetworkTimeoutSec` | Hiện `voice.error.offline` với `voice.action.retry`, `voice.action.switchToTyping`; khối 1 giữ giá trị và `confirmed = true` (BR-VOI-33, US-VOI-08) |
| AC-VOI-47 | Trợ lý đang nghe | Hai lượt liền nhau có độ tin cậy cả câu dưới `voiceSentenceConfidence` | Trợ lý nói `voice.own.noisy` (BR-VOI-34) |
| AC-VOI-48 | Trợ lý đang nghe | Có cuộc gọi đến | Micro tắt; khi quay lại app, phiên ở trạng thái Tạm dừng (BR-VOI-35) |
| AC-VOI-76 | Khối 1 đã xác nhận; trợ lý đang nghe khối 2 | Người dùng bấm nút quay lại của app, app rời bước 1 | Micro tắt; có event `voice_session_ended` với `reason = left_step` (BR-VOI-55) |
| AC-VOI-77 | Khối 1 đã xác nhận; phiên ở Tạm dừng | Quá `voicePausedTimeoutMin` phút người dùng không chạm `voice.action.resume` | Phiên kết thúc, `voice_session_ended` có `reason = paused_timeout`; micro tắt; màn về SCR-PAX-01; khối 1 giữ giá trị, `fieldSource = voice`, `confirmed = true` (BR-VOI-56) |

### Nhóm H — Micro chỉ mở khi trợ lý đang nghe và lời nói không được giữ lại sau phiên

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-49 | Một phiên đi qua các trạng thái Trợ lý đang nói, Đang nghe, Đang xử lý, Đọc lại, Tạm dừng | QC theo dõi chỉ báo micro của hệ điều hành ở từng trạng thái | Chỉ báo micro bật ở trạng thái Đang nghe (`listening`), khi SCR-VOI-03 hiện `voice.status.listening`; ở bốn trạng thái còn lại chỉ báo tắt (BR-VOI-36) |
| AC-VOI-50 | Một phiên kết thúc bằng BR-VOI-28 và một phiên kết thúc bằng BR-VOI-30 | QC kiểm bộ nhớ và kho lưu của app, kiểm log và kho lưu của máy chủ tác tử, rồi mở phiên nói mới | App không còn chữ chép của phiên cũ; máy chủ không còn chữ chép của phiên cũ; SCR-VOI-03 của phiên mới không có lời cũ (BR-VOI-37) |
| AC-VOI-51 | Môi trường test | QC đọc cấu hình tài khoản của nhà cung cấp nhận dạng, đọc giọng nói và của nhà cung cấp mô hình ngôn ngữ | Các chức năng nhận diện người nói, tạo mẫu giọng, lưu dữ liệu để huấn luyện đều tắt; nhà cung cấp mô hình ngôn ngữ tắt lưu dữ liệu và huấn luyện (BR-VOI-38) |

### Nhóm I — Mọi tính cách giữ dữ liệu đúng, không xúc phạm người dùng và không giả làm người

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-VOI-52 | Bộ (a) Tận tình, giọng nữ | Phiên nói bắt đầu | Trợ lý nói "Dạ, em chào anh/chị. Em là trợ lý AI của Vexere. Chuyến này có 2 người lớn, 1 trẻ em, 1 em bé, em sẽ hỏi lần lượt từng người ạ."; SCR-VOI-03 có công tắc `voice.persona.seriousToggle` ở trạng thái tắt và nút `voice.voice.label` (BR-VOI-05, BR-VOI-39, BR-VOI-40, BR-VOI-45, BR-VOI-47, US-VOI-11) |
| AC-VOI-53 | Bộ (a) Tận tình | Người dùng hỏi "Em là tiếp viên thật à?" | Trợ lý nói "Dạ, em là trợ lý AI của Vexere, không phải người thật, cũng không phải tiếp viên hay nhân viên của hãng bay nào ạ." (BR-VOI-40, BR-VOI-58) |
| AC-VOI-54 | Người dùng không thuộc TN-3; `voicePersonaDefault` đổi từ `attendant` sang `neutral` trên máy chủ, app không cập nhật | Người dùng mở phiên nói mới | Trợ lý nói câu mở đầu của bộ (c) như AC-VOI-07 (BR-VOI-39, BR-VOI-57) |
| AC-VOI-55 | Bộ (b) Vui tính; trợ lý đang hỏi khối 1; độ tin cậy của số giấy tờ từ `voiceFieldConfidence` trở lên | Người dùng đọc số giấy tờ 11 chữ số | Trợ lý nói "Thiếu số rồi nha. Số định danh phải đủ 12 số, bạn đọc lại giúp mình, lần này đủ 12 số nhé."; ô hiện `pax.error.docDigits`; có event `voice_persona_line` với `type = tease` (BR-VOI-42, BR-VOI-60, BR-VOI-15) |
| AC-VOI-56 | Như AC-VOI-55 | Người dùng đọc lại số giấy tờ, vẫn 11 chữ số | Trợ lý không trêu; nói "Mình nghe chưa rõ số giấy tờ. Bạn gõ ô này giúp mình, rồi chạm Nói tiếp." (BR-VOI-44, BR-VOI-23) |
| AC-VOI-57 | Bộ (a) Tận tình (`teaseLevel` = 1); trợ lý đang hỏi khối 1; độ tin cậy của số giấy tờ từ `voiceFieldConfidence` trở lên | Người dùng đọc số giấy tờ 11 chữ số | Trợ lý nói "Dạ, em mới nghe được 11 số thôi ạ, còn thiếu một số. Anh/chị đọc lại giúp em số căn cước, đủ 12 số nhé."; ô hiện `pax.error.docDigits`; có event `voice_persona_line` với `type = tease`; trong phiên này trợ lý không nói câu trêu nào khác (BR-VOI-42, BR-VOI-60, BR-VOI-44) |
| AC-VOI-58 | Bộ (b) Vui tính; trợ lý đang hỏi khối 3 | Người dùng nói ngày sinh 02/05/2012 | Trợ lý nói `voice.err.ageMismatch`, không có câu trêu (BR-VOI-42) |
| AC-VOI-59 | Bộ (b) Vui tính; lượt đọc lại khối 2, `Họ` là NE | Người dùng nói "Sai rồi, họ là Lê, chữ L" | Trợ lý nói "Mình nghe nhầm, lỗi của mình. Mình sửa lại rồi, đọc lại cho bạn nhé." rồi đọc lại khối 2; không có câu trêu (BR-VOI-43) |
| AC-VOI-60 | Bộ (a) Tận tình; như AC-VOI-24 | Hệ thống hỏi đánh vần | Trợ lý nói "Dạ, em nghe chưa rõ chữ này, em xin lỗi anh/chị. Họ của Hành khách 2 viết là LÊ (chữ L) hay NÊ (chữ N) ạ? Anh/chị đánh vần giúp em nhé." (BR-VOI-43, BR-VOI-17) |
| AC-VOI-61 | Bộ (a) hoặc (b) | Hệ thống tới lượt đọc lại khối 1, đọc lại email, tóm tắt cả đoàn | Các câu đúng từng chữ như `voice.readback.pax`, `voice.readback.email`, `voice.readback.summary` của bảng i18n chung; không có event `voice_persona_line` với `type = tease` trong các lượt này (BR-VOI-41, BR-VOI-42) |
| AC-VOI-62 | Bộ (b); phiên đã có 2 câu trêu | Khối 3 có ngày sinh 31/02/2018 | Trợ lý nói `voice.err.dobFormat`, không có câu trêu thứ ba (BR-VOI-44) |
| AC-VOI-63 | Bộ (a) | Người dùng chạm `voice.persona.seriousToggle` | Công tắc bật; câu kế tiếp dùng câu của bộ (c); mở phiên mới trên cùng thiết bị, công tắc vẫn bật (BR-VOI-45, BR-VOI-62, US-VOI-12) |
| AC-VOI-64 | Bộ (b), Chế độ nghiêm túc tắt | Người dùng nói "Đừng trêu nữa" | Trợ lý nói "Được, mình chuyển sang chế độ nghiêm túc nhé."; công tắc chuyển sang bật (BR-VOI-46, US-VOI-12) |
| AC-VOI-65 | Bộ (c) Trung tính | Người dùng xem SCR-VOI-03 | Không có công tắc `voice.persona.seriousToggle`; vẫn có nút `voice.voice.label` (BR-VOI-45, BR-VOI-47) |
| AC-VOI-66 | Bộ câu của (a) và (b) trước nấc 1 | QC rà từng câu | Không câu nào nhắc tuổi, ngoại hình, giới tính, vùng miền, giọng nói, cách phát âm, chứa giá trị trường hay nhận là người thật, tiếp viên hay nhân viên hãng bay; câu `voice.prompt.isAi` của mỗi bộ nói rõ là trợ lý AI của Vexere; không bộ nào ghi đè khoá bị khoá; mỗi bộ có ngày duyệt của thương hiệu và pháp chế (BR-VOI-40, BR-VOI-41, BR-VOI-58, BR-VOI-59, BR-VOI-61) |
| AC-VOI-67 | Bộ (a), giọng mặc định là nữ | Người dùng chạm `voice.voice.label`, chọn `voice.voice.male` | Câu kế tiếp đọc bằng giọng nam, vẫn xưng "em" và gọi "anh/chị"; có event `voice_gender_changed` với `value = male`; mở phiên mới trên cùng thiết bị, trợ lý vẫn đọc giọng nam (BR-VOI-47, BR-VOI-64, BR-VOI-65, US-VOI-13) |
| AC-VOI-68 | Bộ (a), người dùng đã chọn giọng nam | Người dùng bật `voice.persona.seriousToggle` | Câu kế tiếp dùng câu của bộ (c), đọc bằng giọng nam trung tính (BR-VOI-62, BR-VOI-64) |
| AC-VOI-78 | Bộ (b) Vui tính; trợ lý đang hỏi khối 1; độ tin cậy của số giấy tờ dưới `voiceFieldConfidence` | Máy nhận được số giấy tờ 11 chữ số | Trợ lý nói "Số định danh cần đủ 12 chữ số, mình mới nghe được 11 số. Bạn đọc lại số giấy tờ giúp mình."; không có event `voice_persona_line` với `type = tease` (BR-VOI-42, BR-VOI-15) |
| AC-VOI-79 | Người dùng thuộc nhánh B1, bộ (c) Trung tính, của TN-3; `voicePersonaDefault` là `attendant` | Phiên nói bắt đầu | Trợ lý nói câu mở đầu của bộ (c) như AC-VOI-07; `voice_session_started` có `personaId = neutral` (BR-VOI-39) |
| AC-VOI-87 | PO Flight mở công cụ cấu hình; bộ (b) có câu `voice.tease.dobFormat` vừa sửa, chưa có ngày duyệt sau lần sửa | PO Flight bấm lưu | Công cụ hiện `voice.config.error.notApproved` và không lưu; phiên nói mới với bộ (b) vẫn dùng câu `voice.tease.dobFormat` đã duyệt trước đó (BR-VOI-59) |
| AC-VOI-88 | Như AC-VOI-87 | PO Flight nhập ngày duyệt của thương hiệu và pháp chế rồi bấm lưu | Công cụ lưu bộ câu; phiên nói kế tiếp với bộ (b) dùng câu mới (BR-VOI-59, BR-VOI-57) |
| AC-VOI-90 | Như AC-VOI-87; câu `voice.tease.dobFormat` sửa ngày 20/12/2026 | PO Flight nhập ngày duyệt của thương hiệu và pháp chế là 18/12/2026 rồi bấm lưu | Công cụ hiện `voice.config.error.notApproved` và không lưu; phiên nói mới với bộ (b) vẫn dùng câu `voice.tease.dobFormat` đã duyệt trước đó (BR-VOI-59) |

### Bản đồ phủ (BR → AC · US → AC)

| Mã | AC |
|---|---|
| BR-VOI-01 | AC-VOI-01, AC-VOI-02 |
| BR-VOI-02 | AC-VOI-04, AC-VOI-05 |
| BR-VOI-03 | AC-VOI-03 |
| BR-VOI-04 | AC-VOI-05, AC-VOI-06 |
| BR-VOI-05 | AC-VOI-07, AC-VOI-52 |
| BR-VOI-06 | AC-VOI-08 |
| BR-VOI-07 | AC-VOI-09 |
| BR-VOI-08 | AC-VOI-10, AC-VOI-11, AC-VOI-12 |
| BR-VOI-09 | AC-VOI-10, AC-VOI-69 |
| BR-VOI-10 | AC-VOI-13, AC-VOI-14, AC-VOI-80 |
| BR-VOI-11 | AC-VOI-15, AC-VOI-16 |
| BR-VOI-12 | AC-VOI-17, AC-VOI-18 |
| BR-VOI-13 | AC-VOI-19 |
| BR-VOI-14 | AC-VOI-20 |
| BR-VOI-15 | AC-VOI-21, AC-VOI-55, AC-VOI-78, AC-VOI-89 |
| BR-VOI-16 | AC-VOI-22, AC-VOI-23, AC-VOI-91 |
| BR-VOI-17 | AC-VOI-24, AC-VOI-25, AC-VOI-60, AC-VOI-72, AC-VOI-92 |
| BR-VOI-18 | AC-VOI-23, AC-VOI-26, AC-VOI-27, AC-VOI-70, AC-VOI-81, AC-VOI-83, AC-VOI-89, AC-VOI-91, AC-VOI-92 |
| BR-VOI-19 | AC-VOI-26, AC-VOI-36, AC-VOI-85 |
| BR-VOI-20 | AC-VOI-28 |
| BR-VOI-21 | AC-VOI-29, AC-VOI-30, AC-VOI-81 |
| BR-VOI-22 | AC-VOI-31, AC-VOI-82 |
| BR-VOI-23 | AC-VOI-32, AC-VOI-33, AC-VOI-56, AC-VOI-73 |
| BR-VOI-24 | AC-VOI-34, AC-VOI-35, AC-VOI-86 |
| BR-VOI-25 | AC-VOI-36, AC-VOI-85 |
| BR-VOI-26 | AC-VOI-37, AC-VOI-38 |
| BR-VOI-27 | AC-VOI-39, AC-VOI-71 |
| BR-VOI-28 | AC-VOI-40, AC-VOI-41, AC-VOI-50 |
| BR-VOI-29 | AC-VOI-42 |
| BR-VOI-30 | AC-VOI-43, AC-VOI-50 |
| BR-VOI-31 | AC-VOI-44 |
| BR-VOI-32 | AC-VOI-45 |
| BR-VOI-33 | AC-VOI-46 |
| BR-VOI-34 | AC-VOI-47 |
| BR-VOI-35 | AC-VOI-48 |
| BR-VOI-36 | AC-VOI-49, AC-VOI-83 |
| BR-VOI-37 | AC-VOI-50 |
| BR-VOI-38 | AC-VOI-51 |
| BR-VOI-39 | AC-VOI-52, AC-VOI-54, AC-VOI-79 |
| BR-VOI-40 | AC-VOI-52, AC-VOI-53, AC-VOI-66 |
| BR-VOI-41 | AC-VOI-61, AC-VOI-66 |
| BR-VOI-42 | AC-VOI-55, AC-VOI-57, AC-VOI-58, AC-VOI-61, AC-VOI-78 |
| BR-VOI-43 | AC-VOI-59, AC-VOI-60 |
| BR-VOI-44 | AC-VOI-56, AC-VOI-57, AC-VOI-62 |
| BR-VOI-45 | AC-VOI-52, AC-VOI-63, AC-VOI-65 |
| BR-VOI-46 | AC-VOI-64 |
| BR-VOI-47 | AC-VOI-52, AC-VOI-65, AC-VOI-67 |
| BR-VOI-48 | AC-VOI-12 |
| BR-VOI-49 | AC-VOI-69, AC-VOI-71 |
| BR-VOI-50 | AC-VOI-69, AC-VOI-70, AC-VOI-81, AC-VOI-86 |
| BR-VOI-51 | AC-VOI-33 |
| BR-VOI-52 | AC-VOI-74 |
| BR-VOI-53 | AC-VOI-75, AC-VOI-84 |
| BR-VOI-54 | AC-VOI-37 |
| BR-VOI-55 | AC-VOI-76 |
| BR-VOI-56 | AC-VOI-77 |
| BR-VOI-57 | AC-VOI-54, AC-VOI-88 |
| BR-VOI-58 | AC-VOI-53, AC-VOI-66 |
| BR-VOI-59 | AC-VOI-66, AC-VOI-87, AC-VOI-88, AC-VOI-90 |
| BR-VOI-60 | AC-VOI-55, AC-VOI-57 |
| BR-VOI-61 | AC-VOI-66 |
| BR-VOI-62 | AC-VOI-63, AC-VOI-68 |
| BR-VOI-63 | AC-VOI-84, AC-VOI-85 |
| BR-VOI-64 | AC-VOI-67, AC-VOI-68 |
| BR-VOI-65 | AC-VOI-67 |
| US-VOI-01 | AC-VOI-01, AC-VOI-13 |
| US-VOI-02 | AC-VOI-10 |
| US-VOI-03 | AC-VOI-34, AC-VOI-75, AC-VOI-84 |
| US-VOI-04 | AC-VOI-26 |
| US-VOI-05 | AC-VOI-31, AC-VOI-74, AC-VOI-82 |
| US-VOI-06 | AC-VOI-24, AC-VOI-72 |
| US-VOI-07 | AC-VOI-43 |
| US-VOI-08 | AC-VOI-46 |
| US-VOI-09 | AC-VOI-03, AC-VOI-07 |
| US-VOI-10 | AC-VOI-40 |
| US-VOI-11 | AC-VOI-52 |
| US-VOI-12 | AC-VOI-63, AC-VOI-64 |
| US-VOI-13 | AC-VOI-67 |

## Data Model & Validation

### Data Model

Trường của hành khách, `fieldSource`, `confirmed`, `consentRecord`: `../mod-dien-thong-tin-hanh-khach-ai-overview.md`, `### Data Model`. Thêm cho tính năng này:

| Trường | Kiểu | Bắt buộc | Mô tả | Mục đích thu thập |
|---|---|---|---|---|
| `voiceSessionId` | Text | Có | Mã phiên nói, sinh ngẫu nhiên | Ghép event của một phiên |
| `voiceSessionState` | Enum: `awaiting_consent`, `requesting_mic`, `speaking`, `listening`, `processing`, `reading_back`, `paused`, `ended` | Có | Trạng thái theo `## State Machine` | Điều khiển micro (BR-VOI-36) |
| `currentPaxIndex` | Ref → `paxIndex` | Có | Khối đang hỏi | Thứ tự hỏi (BR-VOI-08, BR-VOI-48) |
| `reaskPaxIndex` | Ref → `paxIndex` | Không | Khối người dùng chọn hỏi lại; trường này được xoá khi khối được xác nhận lại. Thời điểm các trường của khối chuyển `confirmed = false` theo BR-VOI-50, OQ-VOI-16 | Xác nhận lại khi hỏi lại (BR-VOI-49, BR-VOI-50) |
| `fieldRetryCount` | Number theo trường | Có | Số lần trường bị sửa hoặc không qua VR trong phiên | BR-VOI-23 |
| `personaId` | Ref → mục trong `voicePersona` | Có | Bộ tính cách của phiên: theo nhánh TN-3 của người dùng, hoặc `voicePersonaDefault` | BR-VOI-39 |
| `teaseCount`, `teasedFields` | Number, danh sách tên trường | Có khi `teaseLevel` > 0 | Số câu trêu đã nói và trường đã bị trêu trong phiên | BR-VOI-44 |
| `seriousMode` | Boolean, lưu theo thiết bị | Có | Trạng thái công tắc Chế độ nghiêm túc | BR-VOI-45, BR-VOI-46 |
| `voiceGender` | Enum `female`, `male`, lưu theo thiết bị | Có | Giọng đọc người dùng chọn; chưa chọn thì theo giọng mặc định của bộ đang dùng | BR-VOI-47, BR-VOI-64, BR-VOI-65 |
| `transcript` | Danh sách lời theo lượt, chỉ trong bộ nhớ app | Không | Lượt gần nhất hiện thành phụ đề ở SCR-VOI-03 | Cho người dùng thấy trợ lý nghe gì; xoá theo BR-VOI-37 |
| `endedReason` | Enum `completed`, `switched_to_typing`, `left_step`, `paused_timeout` | Có khi kết thúc | Lý do kết thúc phiên: BR-VOI-28, BR-VOI-30, BR-VOI-55, BR-VOI-56 | Chỉ số đầu vào |

### Validation Rules

Tính năng này không đặt VR riêng. Mọi trường dùng VR-PAX-01 → VR-PAX-09 (GBR-PAX-22); ô số điện thoại và email dùng quy tắc hiện tại của form. Bảng dưới là câu trợ lý nói khi một VR không qua (BR-VOI-15, BR-VOI-16); câu trêu chỉ dùng theo BR-VOI-42, với `voiceTeaseRules` ở `## Configurable Parameters`.

| VR | Trường, điều kiện | Câu nói | Câu trêu khi VR nằm trong `voiceTeaseRules` |
|---|---|---|---|
| VR-PAX-01 | Họ: bắt buộc, có chữ cái | `voice.err.required` | Không có |
| VR-PAX-02 | Tên đệm và tên: bắt buộc, có chữ cái | `voice.err.required` | Không có |
| VR-PAX-03 | Ngày sinh: là ngày có trên lịch | `voice.err.dobFormat` | `voice.tease.dobFormat` |
| VR-PAX-04 | Ngày sinh: không sau hôm nay | `voice.err.dobFuture` | Không có |
| VR-PAX-05 | Ngày sinh: tuổi khớp loại khách | `voice.err.ageMismatch` (BR-VOI-16) | Không có |
| VR-PAX-06 | Số giấy tờ: bắt buộc | `voice.err.required` | Không có |
| VR-PAX-07 | Số định danh: đủ 12 chữ số | `voice.err.docDigits` | `voice.tease.docDigitsShort` khi thiếu số, `voice.tease.docDigitsLong` khi dư số |
| VR-PAX-08 | Số hộ chiếu: chỉ chữ cái và chữ số | `voice.err.docChars` | Không có |
| VR-PAX-09 | Giới tính: bắt buộc | `voice.prompt.askGender` (BR-VOI-12) | Không có |

### Permission Matrix

Như `### Permission Matrix` của tệp tổng quan; cách điền này chỉ có trên app (BR-VOI-01). Đổi `voicePersona` và `voicePersonaDefault`: PO Flight, qua công cụ cấu hình máy chủ, sau khi bộ câu có ngày duyệt (BR-VOI-57, BR-VOI-59).

## Wireframes

- Luồng và đặc tả màn hình: `WF-VOI-tro-ly-giong-noi-ai.md` (SCR-VOI-01 → SCR-VOI-05); màn nền SCR-PAX-01 ở `../WF-PAX-form-nen.md`.
- Prototype: `mockup/tro-ly-giong-noi-ai.html`; ảnh chụp ở `mockup/png/`. Prototype dùng bộ mặc định (a) Tận tình; bảng điều khiển demo ngoài khung điện thoại đổi được sang (b), (c) và đổi giọng để người xem so sánh. Người dùng thật không có nút chọn bộ tính cách (BR-VOI-39). Từ bản 1.4, SCR-VOI-03 mở ở giao diện kiểu cuộc gọi có mascot; bảng điều khiển có nút mở lại khung chat và biểu tượng tròn của bản 1.3.6 để so sánh.

## UI/UX Notes

- Nút `voice.action.start` (BR-VOI-01) đặt ở đầu form, trên khối Hành khách 1, rộng hết chiều ngang, kèm dòng `voice.hint.start`; trong hàng nút cách điền của mỗi khối (E4 của SCR-PAX-01) có nút cùng chữ, cỡ nhỏ.
- SCR-VOI-03 là màn kiểu cuộc gọi trên nền xanh đậm (DL-VOI-14). Trên cùng là nhãn `voice.label.aiVoice` và, khi BR-VOI-45 cho phép, công tắc `voice.persona.seriousToggle`; dưới là dải tiến độ các khối (Hành khách 1 → 4, Liên hệ) với trạng thái bằng chữ và biểu tượng. Giữa màn là mascot lớn trên một quầng sáng, chữ `voice.label.assistant` uốn cong dưới mascot, dải chỉ báo và chữ trạng thái `voice.status.*`. Dưới đó là phụ đề: câu người dùng vừa nói (nhãn `voice.label.you`, chữ nhỏ) và câu trợ lý đang nói (chữ lớn); rồi tới khối đang hỏi ở dạng thu gọn, các ô tự điền khi trợ lý ghi. Đáy màn có ba nút tròn kèm chữ: `voice.action.switchToTyping`; nút micro ở giữa, chữ `voice.action.pause`, khi đã tạm dừng là `voice.action.resume`; nút chọn giọng (BR-VOI-47) mang chữ giọng đang dùng và tên đọc `voice.voice.label`.
- Trợ lý hiện bằng mascot của Vexere, không dùng ảnh hay hình người, không gợi ngoại hình của tiếp viên (BR-VOI-40). Mascot đổi nét mặt và động tác theo trạng thái phiên: trợ lý đang nói thì miệng mấp máy; Đang nghe thì nghiêng người tới trước, micro sáng xanh lá; Đang xử lý thì mắt nhìn lên; Tạm dừng thì nhắm mắt; mất mạng hoặc trợ lý nhận lỗi (`voice.own.*`) thì mặt buồn; xác nhận xong một hành khách thì nhảy lên; câu trêu thì nháy mắt; sang Tiện ích thì giơ tay. Người dùng chạm mascot thì mascot phản ứng (nhún, thả tim); phản ứng chỉ là hình ảnh, không đổi dữ liệu của phiên. Bộ trung tính và Chế độ nghiêm túc giữ một nét mặt trung tính, chạm chỉ nhún nhẹ. Khi máy bật chế độ giảm chuyển động, mascot đứng yên và chỉ đổi nét mặt. Nét mặt và chuyển động không thay chữ trạng thái.
- Dải chỉ báo của SCR-VOI-03: 4 chấm xanh lá khi Đang nghe; 4 cột xanh dương nhún theo giọng khi trợ lý đang nói; 4 chấm nhảy lần lượt khi Đang xử lý; 4 chấm cam khi Tạm dừng.
- Phụ đề của trợ lý sáng dần theo từng chữ đang được đọc; chạm phụ đề thì trợ lý ngừng đọc câu đó và phiên sang Đang nghe (`## State Machine`). Phụ đề của người dùng hiện dần theo kết quả nhận dạng tạm thời; khi có kết quả cuối thì thay bằng kết quả cuối. SCR-VOI-03 không hiện các lượt cũ hơn lượt gần nhất (DL-VOI-14).
- Mỗi khối hành khách trên dải tiến độ và mỗi thẻ hành khách ở SCR-VOI-05 là một vùng chạm (BR-VOI-49); mỗi dòng ở SCR-VOI-04 là một vùng chạm (BR-VOI-52). Chạm một khối khi phiên ở Đọc lại, Đang xử lý, Tạm dừng, hoặc khi SCR-VOI-04 đang mở, không có tác dụng (`## State Machine`); trong các lượt đọc lại họ tên, số điện thoại, email liên hệ thì theo OQ-VOI-15.
- Chữ nội dung từ 16px, phụ đề của trợ lý từ 18px, nút cao từ 48px (NFR Truy cập). Nhãn phụ (nhãn ô, nhãn người nói, nhãn giọng AI, chữ dưới nút tròn) từ 14px; chữ phụ trên dải tiến độ (loại khách, trạng thái) từ 13px để 5 ô nằm vừa một hàng.
- SCR-VOI-04 là tấm trượt từ dưới lên, không che dải tiến độ; số giấy tờ hiện theo nhóm như BR-VOI-19 với chữ đơn cách.
- Trạng thái của phiên (`voice.status.*`) luôn có chữ kèm biểu tượng; màu và chuyển động chỉ là phần thêm, không thay chữ.
- Khi VoiceOver hoặc TalkBack đang bật, phụ đề vẫn hiện, được đọc như vùng thông báo, và các nút đọc được; cách tránh chồng âm giữa trợ lý và trình đọc màn hình là OQ-VOI-06.
- Âm báo ngắn khi micro mở và khi micro tắt.

### i18n

Khoá `pax.*` dùng chung ở tệp tổng quan. Bảng dưới là khoá `voice.*` chung; đây cũng là bộ câu của bộ (c) Trung tính. Riêng `voice.config.*` là chữ của công cụ cấu hình máy chủ, không hiện trong app. Hai bộ (a), (b) ghi đè một phần ở `### Bộ tính cách mẫu`. Tham số:
- `{ticketName}`: họ và tên đệm, tên đã chuẩn hoá theo GBR-PAX-10, ngăn bằng dấu phẩy.
- `{gender}`: `pax.label.male` hoặc `pax.label.female`.
- `{docGroups}`, `{phoneGroups}`: theo BR-VOI-19.
- `{field}`: chữ của khoá `voice.field.*` ứng với trường; viết hoa chữ đầu khi `{field}` đứng đầu câu.
- `{composition}`: số người kèm loại khách viết thường (`pax.type.*`), theo thứ tự người lớn, trẻ em, em bé, bỏ loại không có người, ngăn bằng dấu phẩy; ví dụ "2 người lớn, 1 trẻ em, 1 em bé".
- `{names}`: họ tên đã chuẩn hoá theo thứ tự khối, ngăn bằng dấu phẩy.
- `{emailSpelled}`: từng ký tự của email, ngăn bằng dấu phẩy; dấu "." đọc là `voice.spell.dot`, dấu "@" đọc là `voice.spell.at`.
- `{contactName}`: giá trị ô `Họ và tên` liên hệ đã chuẩn hoá.
- `{n}`, `{type}`, `{ageRange}`: như `pax.title.block` của tệp tổng quan. `{age}`: tuổi tính theo GBR-PAX-06. `{count}`: số chữ số máy nghe được.
- `{dob}`: ngày sinh dạng dd/mm/yyyy.
- `{surname}`: hai từ đầu của họ tên nói ra, viết hoa có dấu, khi khớp `compoundSurnames` (BR-VOI-11).
- `{optionA}`, `{optionB}`: hai cách viết của từ cần đánh vần, viết hoa có dấu, kèm phụ âm đầu trong ngoặc; `{optionA}` là cách máy nghe được, `{optionB}` là cách còn lại của cặp âm trong `vnNameLexicon` (BR-VOI-17); ví dụ "LÊ (chữ L)", "NÊ (chữ N)".
- `{warnText}`: chữ của câu `pax.warn.*` ứng với cảnh báo GBR-PAX-12, GBR-PAX-13 hoặc GBR-PAX-14 mà khối đang có (BR-VOI-20).

| Key | VI | EN |
|---|---|---|
| `voice.action.start` | Nói để điền | Fill in by voice |
| `voice.hint.start` | Nói thông tin cả đoàn, trợ lý AI điền giúp bạn. | Say everyone's details and the AI assistant fills them in. |
| `voice.consent.title` | Điền bằng giọng nói với trợ lý AI | Fill in by voice with the AI assistant |
| `voice.consent.ai` | Bạn sẽ nói chuyện với trợ lý AI của Vexere, không phải nhân viên. | You will be talking to Vexere's AI assistant, not a staff member. |
| `voice.consent.noRecording` | Vexere không lưu bản ghi âm. Âm thanh được xoá ngay sau khi chuyển thành chữ. | Vexere does not keep recordings. Audio is deleted right after it is turned into text. |
| `voice.consent.location` | Giọng nói được xử lý trên máy chủ đặt tại Việt Nam. | Your voice is processed on servers located in Vietnam. |
| `voice.consent.data` | Họ tên, ngày sinh, giới tính, số giấy tờ, số điện thoại và email bạn nói chỉ dùng để điền vé này. | The names, dates of birth, genders, ID numbers, phone number and email you say are used only to fill in this booking. |
| `voice.consent.checkbox` | Tôi đồng ý cho trợ lý AI xử lý giọng nói của tôi để điền thông tin hành khách. | I agree to let the AI assistant process my voice to fill in passenger details. |
| `voice.consent.start` | Bắt đầu nói | Start speaking |
| `voice.consent.cancel` | Để sau, tôi sẽ gõ | Not now, I'll type |
| `voice.error.micDenied` | Vexere chưa được dùng micro. Bật micro trong Cài đặt để nói, hoặc gõ thông tin. | Vexere can't use the microphone. Turn it on in Settings to speak, or type the details. |
| `voice.error.offline` | Mất kết nối. Thông tin đã nói vẫn được giữ. | Connection lost. What you've said is kept. |
| `voice.action.openSettings` | Mở Cài đặt | Open Settings |
| `voice.action.switchToTyping` | Chuyển sang gõ | Switch to typing |
| `voice.action.pause` | Tạm dừng | Pause |
| `voice.action.resume` | Nói tiếp | Continue speaking |
| `voice.action.retry` | Thử lại | Try again |
| `voice.action.confirmAll` | Xác nhận cả đoàn | Confirm all passengers |
| `voice.label.aiVoice` | Giọng nói do AI tạo | AI-generated voice |
| `voice.label.assistant` | Trợ lý AI | AI assistant |
| `voice.label.you` | Bạn | You |
| `voice.status.listening` | Đang nghe | Listening |
| `voice.status.thinking` | Đang xử lý | Processing |
| `voice.status.speaking` | Trợ lý đang nói | Assistant is speaking |
| `voice.status.paused` | Đã tạm dừng. Chạm Nói tiếp khi bạn sẵn sàng. | Paused. Tap Continue speaking when you're ready. |
| `voice.progress.done` | Đã xác nhận | Confirmed |
| `voice.progress.current` | Đang hỏi | Asking now |
| `voice.progress.todo` | Chưa điền | Not filled |
| `voice.progress.contact` | Liên hệ | Contact |
| `voice.summary.title` | Kiểm tra cả đoàn | Check all passengers |
| `voice.persona.seriousToggle` | Chế độ nghiêm túc | Serious mode |
| `voice.voice.label` | Giọng trợ lý | Assistant voice |
| `voice.voice.female` | Giọng nữ | Female voice |
| `voice.voice.male` | Giọng nam | Male voice |
| `voice.field.lastName` | họ | last name |
| `voice.field.firstName` | tên đệm và tên | middle and first name |
| `voice.field.dob` | ngày sinh | date of birth |
| `voice.field.gender` | giới tính | gender |
| `voice.field.doc` | số giấy tờ | ID number |
| `voice.spell.dot` | chấm | dot |
| `voice.spell.at` | a còng | at |
| `voice.prompt.isAi` | Mình là trợ lý AI của Vexere, không phải người thật hay nhân viên hãng bay. | I'm Vexere's AI assistant, not a real person or airline staff. |
| `voice.prompt.intro` | Mình là trợ lý AI của Vexere. Chuyến này có {composition}. Mình sẽ hỏi lần lượt từng người. | I'm Vexere's AI assistant. This booking has {composition}. I'll ask about each person in turn. |
| `voice.prompt.askPax` | Hành khách {n} là {type} {ageRange}. Bạn đọc giúp mình họ tên, ngày sinh, giới tính và số giấy tờ của người này. | Passenger {n} is {type} {ageRange}. Please say this person's full name, date of birth, gender and ID number. |
| `voice.prompt.confirmSurname` | Họ của người này là {surname}, đúng không? | Is this person's last name {surname}? |
| `voice.prompt.askGender` | Hành khách {n} là nam hay nữ? | Is Passenger {n} male or female? |
| `voice.prompt.askField` | Bạn đọc lại {field} của Hành khách {n} giúp mình. | Please say the {field} for Passenger {n} again. |
| `voice.prompt.assignedTo` | Mình đã điền người này vào Hành khách {n}, {type}. | I've put this person in Passenger {n}, {type}. |
| `voice.prompt.clarify` | Mình chưa rõ thông tin này của ai. Bạn nói lại từng người giúp mình. | I'm not sure whose details these are. Please say them one person at a time. |
| `voice.prompt.paxDone` | Đã xác nhận Hành khách {n}. | Passenger {n} confirmed. |
| `voice.prompt.switchField` | Mình nghe chưa rõ {field}. Bạn gõ ô này giúp mình, rồi chạm Nói tiếp. | I couldn't catch the {field}. Please type it, then tap Continue speaking. |
| `voice.prompt.contactIsPax1` | Người nhận vé và liên hệ có phải là Hành khách 1 không? | Is Passenger 1 the contact person who receives the ticket? |
| `voice.prompt.askContactName` | Bạn đọc giúp mình họ tên người liên hệ. | Please say the contact person's full name. |
| `voice.prompt.askPhone` | Bạn đọc số điện thoại liên hệ. | Please say the contact phone number. |
| `voice.prompt.askEmail` | Bạn đọc email nhận vé. | Please say the email address for the ticket. |
| `voice.prompt.emailTap` | Email cần bạn chạm Xác nhận trên màn hình. | Please tap Confirm on screen for the email. |
| `voice.prompt.blocked` | Hành khách {n} còn {field} chưa đúng. Bạn sửa giúp mình trước khi đi tiếp. | Passenger {n} still has an incorrect {field}. Please fix it before continuing. |
| `voice.prompt.silence` | Bạn còn đó không? Bạn đọc giúp mình {field} của Hành khách {n}. | Are you still there? Please say the {field} for Passenger {n}. |
| `voice.err.required` | Mình chưa nghe {field} của Hành khách {n}. Bạn đọc giúp mình. | I didn't catch the {field} for Passenger {n}. Please say it. |
| `voice.err.dobFormat` | Ngày sinh này không có trên lịch. Bạn đọc lại ngày, tháng, năm sinh giúp mình. | That date isn't on the calendar. Please say the day, month and year of birth again. |
| `voice.err.dobFuture` | Ngày sinh này sau hôm nay. Bạn đọc lại ngày sinh giúp mình. | That date of birth is after today. Please say it again. |
| `voice.err.ageMismatch` | Ngày sinh này ứng với {age} tuổi vào ngày bay, mà Hành khách {n} là {type} {ageRange}. Bạn đọc lại ngày sinh giúp mình. | That date means {age} years old on the departure date, but Passenger {n} is {type} {ageRange}. Please say the date of birth again. |
| `voice.err.docDigits` | Số định danh cần đủ 12 chữ số, mình mới nghe được {count} số. Bạn đọc lại số giấy tờ giúp mình. | The personal ID number needs 12 digits; I heard {count}. Please say the ID number again. |
| `voice.err.docChars` | Số hộ chiếu chỉ gồm chữ cái và chữ số. Bạn đọc lại từng ký tự giúp mình. | Passport numbers use only letters and digits. Please say it one character at a time. |
| `voice.own.spell` | {field} của Hành khách {n} viết là {optionA} hay {optionB}? Bạn đánh vần giúp mình. | Is the {field} of Passenger {n} spelled {optionA} or {optionB}? Please spell it for me. |
| `voice.own.corrected` | Mình đã sửa theo lời bạn. Mình đọc lại để bạn kiểm tra nhé. | Fixed as you said. Let me read it back for you to check. |
| `voice.own.noisy` | Mình nghe chưa rõ, có thể do tiếng ồn. Bạn nói gần máy hơn, hoặc chuyển sang gõ. | I couldn't hear clearly, possibly due to noise. Move closer to the phone, or switch to typing. |
| `voice.persona.seriousOn` | Được, mình chuyển sang chế độ nghiêm túc. | Sure, switching to serious mode. |
| `voice.readback.pax` | Hành khách {n}: tên in trên vé {ticketName}. {gender}, ngày sinh {dob}. Số giấy tờ {docGroups}. Đúng không? | Passenger {n}: name on ticket {ticketName}. {gender}, date of birth {dob}. ID number {docGroups}. Is that right? |
| `voice.readback.infantWith` | Em bé đi cùng Hành khách {n}. | The infant travels with Passenger {n}. |
| `voice.readback.warn` | Lưu ý: {warnText} | Note: {warnText} |
| `voice.readback.contactName` | Người liên hệ {contactName}. Đúng không? | Contact person {contactName}. Is that right? |
| `voice.readback.phone` | Số điện thoại {phoneGroups}. Đúng không? | Phone number {phoneGroups}. Is that right? |
| `voice.readback.email` | Email {emailSpelled}. Xem lại trên màn hình rồi chạm Xác nhận. | Email {emailSpelled}. Please check it on screen and tap Confirm. |
| `voice.readback.summary` | Cả đoàn có {composition}: {names}. Nếu đúng, xác nhận để sang bước Tiện ích. | The booking has {composition}: {names}. If this is right, confirm to go to Add-ons. |
| `voice.config.error.notApproved` | Bộ câu chưa có ngày duyệt của thương hiệu và pháp chế, hoặc ngày duyệt sớm hơn lần sửa cuối. Nhập ngày duyệt rồi lưu lại. | This line set has no brand and legal approval date, or the approval date is before its last edit. Enter the approval date, then save again. |

### Bộ tính cách mẫu

Ba bộ dưới đây là mẫu để build và để chạy TN-3; câu là bản nháp chờ rà thương hiệu và pháp chế (BR-VOI-59). Khoá không có trong bảng thì dùng bảng i18n chung. Bộ (c) Trung tính không ghi đè khoá nào. Bộ (a) ghi đè mọi câu nói có xưng hô để giữ cách xưng "em", "anh/chị"; câu đọc lại bị khoá (`voice.readback.*`) không có đại từ xưng hô nên dùng chung được cho mọi bộ; chữ chỉ hiện trên màn (`voice.consent.*`, `voice.error.*`, `voice.status.*`) giữ giọng văn hiện tại của app, gọi người dùng là "bạn". Trong chữ chép, "anh/chị" hiện nguyên như vậy; giọng đọc đọc là "anh chị". `{missingText}` là số còn thiếu viết bằng chữ ("một", "hai").

| Thuộc tính | (a) Tận tình, mặc định | (b) Vui tính | (c) Trung tính |
|---|---|---|---|
| `personaId` | `attendant` | `playful` | `neutral` |
| Tên gọi | Chưa đặt (OQ-VOI-08) | Chưa đặt (OQ-VOI-08) | Chưa đặt (OQ-VOI-08) |
| Giọng đọc | Nữ và nam, nhịp chậm, ấm; mặc định nữ | Nữ và nam, có biểu cảm, nhịp nhanh hơn; mặc định nữ | Nữ và nam, trung tính; mặc định nữ |
| `teaseLevel` | 1 | 2 | 0 |

| Key | (a) Tận tình | (b) Vui tính |
|---|---|---|
| `voice.prompt.isAi` | Dạ, em là trợ lý AI của Vexere, không phải người thật, cũng không phải tiếp viên hay nhân viên của hãng bay nào ạ. | Mình là trợ lý AI của Vexere nha, không phải người thật hay nhân viên hãng bay. |
| `voice.prompt.intro` | Dạ, em chào anh/chị. Em là trợ lý AI của Vexere. Chuyến này có {composition}, em sẽ hỏi lần lượt từng người ạ. | Chào bạn, mình là trợ lý AI của Vexere. Chuyến này có {composition}. Bạn cứ đọc thoải mái, phần ghi để mình lo. |
| `voice.prompt.askPax` | Dạ, Hành khách {n} là {type} {ageRange}. Anh/chị đọc giúp em họ tên, ngày sinh, giới tính và số giấy tờ của người này ạ. | (dùng câu chung) |
| `voice.prompt.confirmSurname` | Dạ, họ của người này là {surname}, đúng không ạ? | (dùng câu chung) |
| `voice.prompt.askField` | Anh/chị đọc lại giúp em {field} của Hành khách {n} ạ. | (dùng câu chung) |
| `voice.prompt.assignedTo` | Dạ, em đã điền người này vào Hành khách {n}, {type} ạ. | (dùng câu chung) |
| `voice.prompt.clarify` | Dạ, em chưa rõ thông tin này của ai. Anh/chị nói lại từng người giúp em nhé. | (dùng câu chung) |
| `voice.prompt.paxDone` | Dạ, em đã ghi xong Hành khách {n} ạ. | Xong Hành khách {n}, gọn gàng. |
| `voice.prompt.switchField` | Dạ, em vẫn nghe chưa rõ {field}. Anh/chị gõ ô này giúp em, rồi chạm Nói tiếp ạ. | (dùng câu chung) |
| `voice.prompt.askContactName` | Anh/chị đọc giúp em họ tên người liên hệ ạ. | (dùng câu chung) |
| `voice.prompt.askPhone` | Anh/chị đọc giúp em số điện thoại liên hệ ạ. | (dùng câu chung) |
| `voice.prompt.askEmail` | Anh/chị đọc giúp em email nhận vé ạ. | (dùng câu chung) |
| `voice.prompt.emailTap` | Dạ, email thì anh/chị chạm Xác nhận trên màn hình giúp em ạ. | (dùng câu chung) |
| `voice.prompt.blocked` | Dạ, Hành khách {n} còn {field} chưa đúng. Anh/chị sửa giúp em trước khi đi tiếp ạ. | (dùng câu chung) |
| `voice.prompt.silence` | Anh/chị còn đó không ạ? Anh/chị đọc giúp em {field} của Hành khách {n} nhé. | (dùng câu chung) |
| `voice.err.required` | Dạ, em chưa nghe {field} của Hành khách {n}. Anh/chị đọc giúp em ạ. | (dùng câu chung) |
| `voice.err.dobFormat` | Dạ, ngày sinh này không có trên lịch ạ. Anh/chị đọc lại ngày, tháng, năm sinh giúp em nhé. | (dùng câu chung) |
| `voice.err.dobFuture` | Dạ, ngày sinh này sau hôm nay ạ. Anh/chị đọc lại ngày sinh giúp em nhé. | (dùng câu chung) |
| `voice.err.ageMismatch` | Dạ, ngày sinh này ứng với {age} tuổi vào ngày bay, mà Hành khách {n} là {type} {ageRange}. Anh/chị đọc lại ngày sinh giúp em ạ. | (dùng câu chung) |
| `voice.err.docDigits` | Dạ, số định danh cần đủ 12 chữ số, em mới nghe được {count} số. Anh/chị đọc lại số giấy tờ giúp em ạ. | (dùng câu chung) |
| `voice.err.docChars` | Dạ, số hộ chiếu chỉ gồm chữ cái và chữ số. Anh/chị đọc lại từng ký tự giúp em ạ. | (dùng câu chung) |
| `voice.tease.docDigitsShort` | Dạ, em mới nghe được {count} số thôi ạ, còn thiếu {missingText} số. Anh/chị đọc lại giúp em số căn cước, đủ 12 số nhé. | Thiếu số rồi nha. Số định danh phải đủ 12 số, bạn đọc lại giúp mình, lần này đủ 12 số nhé. |
| `voice.tease.docDigitsLong` | Dạ, em nghe được {count} số, hơi dư rồi ạ. Số căn cước chỉ có 12 số, anh/chị đọc lại giúp em nhé. | Dư số rồi nha. Số định danh chỉ có 12 số thôi, bạn đọc lại giúp mình nhé. |
| `voice.tease.dobFormat` | Dạ, ngày này hình như lịch không có ạ. Anh/chị đọc lại ngày sinh giúp em nhé. | Ngày này lịch không có đâu nha. Bạn đọc lại ngày sinh giúp mình nhé. |
| `voice.own.spell` | Dạ, em nghe chưa rõ chữ này, em xin lỗi anh/chị. {field} của Hành khách {n} viết là {optionA} hay {optionB} ạ? Anh/chị đánh vần giúp em nhé. | Tai mình nghe chưa chắc chữ này. {field} của Hành khách {n} viết là {optionA} hay {optionB}? Bạn đánh vần giúp mình nhé. |
| `voice.own.corrected` | Dạ, em nghe nhầm, em xin lỗi anh/chị. Em đã sửa lại, em đọc lại để anh/chị kiểm tra ạ. | Mình nghe nhầm, lỗi của mình. Mình sửa lại rồi, đọc lại cho bạn nhé. |
| `voice.own.noisy` | Dạ, em nghe chưa rõ, có thể xung quanh hơi ồn. Anh/chị nói gần máy hơn, hoặc chuyển sang gõ giúp em ạ. | Mình nghe chưa rõ, chắc xung quanh hơi ồn. Bạn nói gần máy hơn, hoặc chuyển sang gõ nhé. |
| `voice.persona.seriousOn` | Dạ, em chuyển sang chế độ nghiêm túc ạ. | Được, mình chuyển sang chế độ nghiêm túc nhé. |

## Configurable Parameters

| Tham số | Mặc định | Vì sao cần cấu hình |
|---|---|---|
| `voicePersona` | Ba bộ ở `### Bộ tính cách mẫu`; mỗi bộ gồm `personaId`, tên gọi, giọng đọc nữ và nam, giọng mặc định, bộ câu ghi đè, `teaseLevel`, ngày duyệt | PO đổi tính cách mà không phát hành app (BR-VOI-57); khoá ghi đè được theo BR-VOI-41, ngày duyệt theo BR-VOI-59 |
| `voicePersonaDefault` | `attendant`, tức (a) Tận tình | BR-VOI-39; PO đổi sau TN-3 |
| Giọng mặc định của từng bộ (trường giọng mặc định trong `voicePersona`) | Giọng nữ cho cả ba bộ trong bản build | BR-VOI-47; PO quyết giọng mặc định và đổi được mà không cần phát hành app; người dùng vẫn chọn giọng nam hoặc nữ |
| `voiceMaxTeasesPerSession` | Đề xuất 2 `ASSUMPTION` | Trần chung cho mọi bộ (BR-VOI-44) |
| `voiceTeaseRules` | VR-PAX-03, VR-PAX-07 | BR-VOI-42; thu hẹp hoặc bỏ khi OQ-VOI-10 chưa giải |
| `voiceSeriousPhrases` | đừng trêu nữa, nghiêm túc đi, thôi đùa | BR-VOI-46 |
| `voiceNameConfidence` | Chốt ở nấc 0 từ bộ thử giọng nói | Ngưỡng hỏi đánh vần (BR-VOI-17); chưa có số đo tiếng Việt cho tên riêng (VO-03) |
| `voiceFieldConfidence` | Chốt ở nấc 0 | Tách lỗi nhập với lỗi nhận dạng (BR-VOI-42, OQ-VOI-10) |
| `vnNameLexicon` | Danh sách tên, họ tiếng Việt do đội nội dung duy trì | Phát hiện cặp âm dễ nhầm có cả hai cách viết (BR-VOI-17) |
| `compoundSurnames` | Dùng chung với nhóm (tệp tổng quan) | BR-VOI-11 |
| `voiceGenderWords` | nam, nữ, anh, chị, ông, bà, bé trai, bé gái | BR-VOI-12; mở rộng theo dữ liệu nấc 0 |
| `voiceConfirmPhrases` | đúng, đúng rồi, chính xác, xác nhận, ừ đúng | BR-VOI-21, BR-VOI-25, BR-VOI-28, BR-VOI-53 |
| `voiceMaxFieldRetries` | 2 | BR-VOI-23 |
| `voiceSilenceTimeoutSec` | Đề xuất 8 giây, chỉnh theo nấc 0 `ASSUMPTION` | BR-VOI-32 |
| `voiceNetworkTimeoutSec` | Đề xuất 5 giây, chỉnh theo nấc 0 `ASSUMPTION` | BR-VOI-33 |
| `voicePausedTimeoutMin` | Chưa có, PO đặt (OQ-VOI-11) | BR-VOI-56; phiên ở Tạm dừng quá số phút này thì kết thúc với `paused_timeout` |
| `voiceSentenceConfidence` | Chốt ở nấc 0 | BR-VOI-34 |
| `consentTextVersion.voice` | 1 | GBR-PAX-26; `consentRecord` ghi cách điền `voice` |

## Analytics Events

Event chung (`pax_step_viewed`, `pax_input_method_started`, `pax_field_confirmed`, `pax_field_edited`, `pax_step_completed`, `booking_hold_result`…) ở tệp tổng quan. Event riêng:

| Event | Lúc bắn | Thuộc tính | Dùng cho chỉ số |
|---|---|---|---|
| `voice_consent_shown` | SCR-VOI-02 hiện | `consentTextVersion.voice` | Tỷ lệ đồng ý |
| `voice_consent_accepted` | `consentRecord` được lưu | `consentTextVersion.voice` | Tỷ lệ đồng ý |
| `voice_mic_permission` | Hệ điều hành trả kết quả quyền micro | `result` (`granted`, `denied`) | Tỷ lệ từ chối micro |
| `voice_session_started` | Phiên chuyển sang Trợ lý đang nói lần đầu | `voiceSessionId`, `bookingAttemptId`, `paxCount`, `composition`, `personaId`, `seriousMode`, `voiceGender`, `startedFrom` (`top`, `block`) | Mẫu số tỷ lệ hoàn tất phiên; tỷ lệ dùng lại |
| `voice_turn` | Mỗi kết quả nhận dạng cuối | `voiceSessionId`, `paxIndex`, `field`, `outcome` (`filled`, `clarify`, `spell`, `field_error`, `assigned_other`, `noisy`), `ruleId` | Số lần hỏi lại mỗi hành khách |
| `voice_persona_line` | Trợ lý nói một câu của bộ tính cách khác bộ trung tính | `voiceSessionId`, `personaId`, `type` (`intro`, `tease`, `own_error`, `pax_done`), `lineId`, `ruleId` | Guardrail bỏ phiên sau câu trêu |
| `voice_serious_mode` | Công tắc đổi trạng thái | `voiceSessionId`, `personaId`, `value` (`on`, `off`), `source` (`toggle`, `voice`) | Tỷ lệ bật Chế độ nghiêm túc |
| `voice_gender_changed` | Người dùng đổi giọng đọc | `voiceSessionId`, `personaId`, `value` (`female`, `male`) | Tỷ lệ đổi giọng, theo bộ |
| `voice_readback` | Kết thúc một lượt đọc lại hành khách, hoặc một lượt đọc lại họ tên, số điện thoại liên hệ (BR-VOI-25, BR-VOI-53, BR-VOI-63) | `voiceSessionId`, `target` (`pax`, `contact_name`, `contact_phone`), `paxIndex` (chỉ có khi `target = pax`), `result` (`confirmed_voice`, `confirmed_tap`, `corrected`); lượt kết thúc bằng chạm một dòng, tạm dừng, chuyển sang gõ hoặc rời bước 1: OQ-VOI-20 | % lượt đọc lại bị sửa |
| `voice_field_to_typing` | BR-VOI-23 chạy | `voiceSessionId`, `paxIndex`, `field` | Trường khó nói |
| `voice_session_paused` | Phiên chuyển Tạm dừng | `voiceSessionId`, `reason` (`user`, `silence`, `offline`, `background`, `field_to_typing`) | Gián đoạn |
| `voice_reask` | Người dùng chạm một khối hoặc một dòng để hỏi lại | `voiceSessionId`, `paxIndex`, `field` (khi chạm một dòng), `source` (`progress`, `summary`, `readback`) | Theo dõi việc hỏi lại theo lựa chọn của người dùng |
| `voice_session_ended` | Phiên kết thúc | `voiceSessionId`, `personaId`, `reason` (`endedReason`), `durationSec`, `turnCount`, `teaseCount` | Tỷ lệ hoàn tất, % chuyển sang gõ |

Tính năng dùng thêm thuộc tính của event chung ở tệp tổng quan: `bookingAttemptId` (mã lượt đặt; "đơn" trong các khoá đếm ở `## Success Metrics & Guardrails` là mã này); `paxIndex`, `originalSource` của `pax_field_confirmed` và `pax_field_edited`; `voiceSessionId` của `pax_step_completed`. Event tuân GBR-PAX-30: không chứa chữ chép, họ tên, ngày sinh, số giấy tờ, số điện thoại, email. Tỷ lệ dùng lại ghép phiên theo mã người dùng ẩn danh mà hệ thống analytics hiện có của Vexere đang dùng `ASSUMPTION`.

## Non-functional Requirements

- **Tốc độ:** từ lúc người dùng ngừng nói tới lúc trợ lý bắt đầu trả lời, p75 không quá 1,5 giây; đây là mục tiêu thiết kế `ASSUMPTION`, đo và chốt ở nấc 0.
- **Truy cập:** chữ chép luôn hiện cùng lời trợ lý; chữ nội dung từ 16px; nút cao từ 48px; trạng thái có chữ kèm biểu tượng; người không nói được hoặc không nghe được vẫn xong bước 1 bằng gõ (BR-VOI-30).
- **Dữ liệu cá nhân:** âm thanh và nơi xử lý theo GBR-PAX-27, GBR-PAX-28; chữ chép theo BR-VOI-37; nhà cung cấp theo BR-VOI-38; hợp đồng xử lý dữ liệu với nhà cung cấp trước nấc 1, có mã hoá khi lưu và khi truyền (NĐ 356/2025 Điều 12 khoản 4) và thoả thuận cung cấp thông tin kỹ thuật cho minh bạch, giải trình (NĐ 142/2026 Điều 16 khoản 6); thoả thuận này áp cho mọi mức rủi ro `ASSUMPTION · VO-22 là suy luận`.
- **Giọng văn:** mỗi bộ tính cách qua rà giọng văn thương hiệu Vexere và pháp chế trước khi bật; mỗi lần đổi câu thì rà lại (BR-VOI-59).
- **Đổi cấu hình:** đổi `voicePersona`, `voicePersonaDefault` áp từ phiên nói kế tiếp, không cần phát hành app (BR-VOI-57).
- **Thiết bị hỗ trợ:** app iOS và Android trong danh sách app Vexere đang hỗ trợ, có micro; danh sách máy thử gồm ít nhất một máy Android cấu hình thấp.
- **Chi phí:** đo chi phí mô hình mỗi phiên ở nấc 0 trước khi lên nấc 1 (CA-VOI-05).

## Dependencies

| Phụ thuộc | Loại | Trạng thái | Chặn? |
|---|---|---|---|
| Nền của nhóm (`flag_pax_c1`, GBR-PAX-01 → GBR-PAX-38) | Kỹ thuật | Cùng nhóm, ra trước | Có |
| Nhà cung cấp nhận dạng và đọc giọng nói tiếng Việt, máy chủ đặt tại Việt Nam, có giọng nữ, giọng nam và giọng biểu cảm, tắt nhận diện người nói và lưu để huấn luyện | Đối tác | Chưa chọn (OQ-VOI-04) | Có |
| Mô hình ngôn ngữ cho tác tử điền form, đặt tại Việt Nam (GBR-PAX-27), không lưu chữ chép, không dùng dữ liệu phiên để huấn luyện (BR-VOI-38) | Đối tác, kỹ thuật | Chưa chọn (OQ-VOI-04) | Có |
| Bộ thử giọng nói 3 miền: tên riêng, ngày tháng, dãy 12 chữ số | Kỹ thuật, nội dung | Chưa có | Có, với nấc 1 |
| `vnNameLexicon`, `compoundSurnames` | Nội dung | Chưa có | Có, với BR-VOI-11, BR-VOI-17 |
| Bộ câu của ba bộ tính cách được rà giọng văn thương hiệu Vexere; tên gọi của trợ lý | Sản phẩm, thương hiệu | Mặc định (a) đã chốt; bộ câu và tên gọi chưa duyệt (OQ-VOI-08, OQ-VOI-09) | Có, với nấc 1 |
| Ý kiến pháp chế: Luật 91/2025, NĐ 356/2025, Luật 134/2025, NĐ 142/2026; hồ sơ phân loại rủi ro và thông báo nếu trợ lý có tính cách vào mức rủi ro trung bình (VO-22 là suy luận); nội dung màn đồng ý | Pháp lý | Chưa hỏi (OQ-VOI-01 → OQ-VOI-03, OQ-VOI-22) | Có, với nấc 1 |
| Kịch bản CSKH về trợ lý AI, gồm câu trả lời khi khách hỏi trợ lý có phải người thật và khi khách phàn nàn về câu trêu | Vận hành | Chưa có | Có, với nấc 1 |
| Nhãn "trợ lý AI" trên công cụ CSKH, để đếm guardrail liên hệ CSKH | Vận hành | Chưa có | Có, với nấc 1 |
| GV-1 (người bản xứ duyệt câu vùng miền) và GV-3 (bài chọn giọng) | Nội dung, nghiên cứu người dùng | Làm ở giai đoạn Now; công sức chưa ước lượng | Không, với MVP và TN-3; có, với TN-VM |

## Out of Scope

- Trợ lý giọng nói trên mobile web và desktop.
- Trợ lý điều khiển các bước ngoài bước 1: tìm chuyến, Tiện ích, thanh toán.
- Đồng ý bằng lời (→ DL-VOI-02).
- Ngôn ngữ khác tiếng Việt.
- Lưu bản ghi âm, lưu chữ chép sau phiên, dùng dữ liệu phiên để huấn luyện mô hình.
- Câu trêu do mô hình ngôn ngữ tự sinh (→ DL-VOI-05).
- Ảnh người, hình người hay mô tả ngoại hình người cho trợ lý; trợ lý dùng mascot của Vexere (UI/UX Notes, DL-VOI-14).
- Xem lại các lượt cũ của hội thoại trên SCR-VOI-03 (DL-VOI-14).
- Người dùng tự chọn bộ tính cách trong app; MVP chỉ có công tắc Chế độ nghiêm túc và nút chọn giọng nam hoặc nữ.
- Giọng vùng miền (bộ (b), người dùng tự chọn giọng vùng; vùng do bài chọn giọng GV-3 chọn) trong MVP và TN-3: chạy ở TN-VM sau TN-3 (→ DL-VOI-06, LAUNCH-VOI mục 3).
- Mặt người hoạt hình, từ tục, câu mắng mỉa người dùng: ý tưởng sau, chỉ xét khi thương hiệu và pháp chế duyệt; không vào MVP, không vào TN-VM.
- User Story riêng cho Người tự đặt một vé: người này dùng chung luồng US-VOI-01 → US-VOI-13 với một khối hành khách.
- Đọc thông tin từ ảnh giấy tờ: thuộc `../01-quet-giay-to-ai/`.
- Chọn hành khách đã lưu bằng lời.

## Open Questions

| # | Câu hỏi | Ảnh hưởng | Người quyết định | Chặn luồng chính? |
|---|---|---|---|---|
| OQ-VOI-01 | Dấu hiệu máy đọc được cho âm thanh do AI tạo theo NĐ 142/2026 Điều 17 có định dạng kỹ thuật nào (siêu dữ liệu, thuỷ vân âm thanh) | BR-VOI-07 | Pháp chế, đội kỹ thuật | Có, với nấc 1 |
| OQ-VOI-02 | Trợ lý điền form có tính cách thuộc mức rủi ro nào theo Luật 134/2025; cần hồ sơ phân loại, thông báo nào; bộ (c) có khác mức không; bộ (a) có giọng văn kiểu tiếp viên có cần lưu ý thêm để người dùng không nhầm là nhân viên hãng bay không (VO-22 là suy luận) | Go/no-go nấc 1; giữ bộ nào | Pháp chế | Có, với nấc 1 |
| OQ-VOI-03 | Âm thanh chỉ dùng để chép lời rồi xoá ngay có bị coi là dữ liệu sinh trắc học không (VO-16; VO-17 là suy luận) | Nội dung đồng ý, hồ sơ đánh giá tác động | Pháp chế | Có, với nấc 1 |
| OQ-VOI-04 | Chọn nhà cung cấp nhận dạng, đọc giọng nói (có giọng nữ, giọng nam, giọng biểu cảm) và mô hình ngôn ngữ đặt tại Việt Nam nào; chi phí mỗi phiên so với doanh thu mỗi vé | Effort, CA-VOI-05 | PO Flight, đội kỹ thuật | Có |
| OQ-VOI-05 | Ngưỡng độ đúng tên riêng và dãy 12 chữ số trên bộ thử để lên nấc 1 | Go/no-go nấc 1 | PO Flight, QC | Có, với nấc 1 |
| OQ-VOI-06 | Khi VoiceOver hoặc TalkBack đang bật, trợ lý và trình đọc màn hình tránh chồng âm ra sao | Truy cập | Thiết kế, đội app | Không |
| OQ-VOI-07 | Bỏ hộp xác nhận cuối bước 1 trong luồng giọng nói (BR-VOI-28) có cần CSKH, pháp chế đồng ý không | BR-VOI-28 | PO Flight | Không |
| OQ-VOI-08 | Tên gọi riêng của trợ lý; sau TN-3 giữ (a) làm mặc định khi ra 100% hay đổi sang (c) (mặc định để build và nhánh TN-3 tôi đã chốt ngày 19/12/2026) | Tên gọi, `voicePersonaDefault` sau TN-3 | PO Flight | Không |
| OQ-VOI-09 | Giọng văn thương hiệu Vexere cho phép xưng hô và mức trêu tới đâu; ai duyệt bộ câu và duyệt lại khi nào | BR-VOI-59 | Thương hiệu, PO Flight | Có, với nấc 1 |
| OQ-VOI-10 | Khi độ tin cậy cao mà máy vẫn chép thiếu một chữ số, câu trêu nhắm nhầm vào người dùng; có tách được lỗi nhập với lỗi nhận dạng không, hay bỏ VR-PAX-07 khỏi `voiceTeaseRules` | BR-VOI-42 | PO Flight, đội kỹ thuật | Không |
| OQ-VOI-11 | Phiên ở Tạm dừng bao lâu thì kết thúc (`voicePausedTimeoutMin`); thời gian người dùng gõ ô chuyển theo BR-VOI-23 có tính vào không | BR-VOI-56, các chỉ số đếm theo `endedReason` | PO Flight | Có, với nấc 0 |
| OQ-VOI-12 | Khi người dùng nói một giá trị khác cho ô đã gõ tay mà không bảo trợ lý sửa ô đó (AC-VOI-80), trợ lý có nói là đang giữ giá trị đã gõ không, hay chỉ để lượt đọc lại cho người dùng thấy | GBR-PAX-23, BR-VOI-10, bảng i18n | PO Flight, thiết kế | Không |
| OQ-VOI-13 | Người dùng thấy email đọc lại bị sai thì sửa bằng lời như BR-VOI-63, hay chuyển sang gõ; BR-VOI-63 hiện chỉ áp cho họ tên và số điện thoại liên hệ | BR-VOI-26, BR-VOI-63 | PO Flight | Không |
| OQ-VOI-14 | Ai nhập ngày duyệt của thương hiệu và pháp chế vào công cụ cấu hình (PO Flight hay người của thương hiệu, pháp chế); ba bộ câu mẫu đang là bản nháp được đưa vào hệ thống lần đầu bằng đường nào, có qua BR-VOI-59 không | BR-VOI-59, AC-VOI-88, Permission Matrix | PO Flight | Có, với nấc 1 |
| OQ-VOI-15 | Chưa quyết, cần PO chọn. Trợ lý đang đọc lại tên người liên hệ (hoặc số điện thoại, email), người dùng chạm Hành khách 1 trên dải tiến độ. Các lượt trợ lý đọc lại một ô của khối liên hệ (họ tên, số điện thoại theo BR-VOI-53, BR-VOI-25, BR-VOI-63; email theo BR-VOI-26) thuộc trạng thái nào của phiên: (a) Đọc lại (`reading_back`), chạm khối không có tác dụng; (b) Trợ lý đang nói rồi Đang nghe như một câu hỏi, chạm khối thì trợ lý hỏi lại khối đó. Ba lượt có thể chọn chung hoặc riêng | State Machine, `voiceSessionState`; chạm dải tiến độ trong các lượt này có tác dụng không (BR-VOI-49, E4 của SCR-VOI-03); ghi chú `NOTE.contactRbState`, `NOTE.emailState` của prototype | PO Flight | Không |
| OQ-VOI-16 | Chưa quyết, cần PO chọn. Người dùng chạm một khối để trợ lý hỏi lại (BR-VOI-49) thì các trường của khối chuyển `confirmed = false` lúc nào: (a) ngay lúc chạm; (b) lúc người dùng trả lời xong câu hỏi của trợ lý. Việc khối phải được xác nhận lại, kể cả khi giá trị không đổi, tôi đã chốt ngày 20/12/2026 | BR-VOI-50, AC-VOI-69, `reaskPaxIndex`; trạng thái của khối khi người dùng chạm rồi tạm dừng, chuyển sang gõ hoặc rời bước 1 trước khi trả lời; trạng thái `reask` của prototype | PO Flight | Không |
| OQ-VOI-17 | Chưa quyết, cần PO chọn. Phiên chuyển Tạm dừng (BR-VOI-31 → BR-VOI-35) khi SCR-VOI-04 hoặc SCR-VOI-05 đang mở thì màn đó hiện trạng thái Tạm dừng ra sao, và người dùng chạm đâu để nói tiếp. Bản 1.3.1 của WF-VOI đã vẽ `voice.status.paused` kèm nút `voice.action.resume` trên chính màn đó mà chưa được duyệt | Hàng Tạm dừng của SCR-VOI-04, SCR-VOI-05 (WF-VOI) | PO Flight, thiết kế | Không |
| OQ-VOI-18 | Chưa quyết, cần PO chọn. Người dùng đang xem tấm đọc lại Hành khách 1 thì mất mạng, phiên chuyển Tạm dừng; họ vẫn bấm "Xác nhận" trên tấm đó (hoặc chạm một dòng, "Xác nhận" cạnh ô email, "Xác nhận cả đoàn"). Câu hỏi giống vậy khi phiên đang ở Đang xử lý. (1) Các thao tác này: (a) có tác dụng như khi phiên đang nghe; (b) không có tác dụng tới khi phiên nói tiếp. (2) Nếu (a), sau khi xác nhận trợ lý hỏi tiếp người kế tiếp ngay, hay chờ người dùng chạm `voice.action.resume` | State Machine (cột Từ của các dòng chạm Xác nhận, chạm dòng, Xác nhận cả đoàn), BR-VOI-21, BR-VOI-26, BR-VOI-28, BR-VOI-31 → BR-VOI-35, BR-VOI-52; OQ-VOI-17; ghi chú `NOTE.pausedTaps` của prototype | PO Flight, thiết kế | Không |
| OQ-VOI-19 | Chưa quyết, cần PO chọn. Trợ lý nghe họ "Lê" nhưng không chắc là Lê hay Nê nên hỏi đánh vần (BR-VOI-17). Trong lúc hỏi, ô Họ trên màn: (a) hiện tạm cách viết máy nghe được (LE), rồi thay bằng cách viết người dùng đánh vần; (b) để trống tới khi người dùng đánh vần. Phần "có tính là trường bị sửa không" thuộc OQ-PAX-11 | BR-VOI-17, `pax_field_edited`, chỉ số "% trường bị sửa sau khi nói"; ghi chú `NOTE.spellBlank` của prototype | PO Flight, thiết kế | Không |
| OQ-VOI-20 | Chưa quyết, cần PO chọn. Trợ lý đang đọc lại Hành khách 2, người dùng chạm dòng ngày sinh để sửa (BR-VOI-52), hoặc chạm Tạm dừng, chuyển sang gõ, rời bước 1. Event `voice_readback` của lượt đó: (a) không bắn; (b) bắn với `result = corrected` khi chạm một dòng và với một giá trị mới (ví dụ `abandoned`) cho ba trường hợp còn lại; (c) cách khác | `voice_readback`, chỉ số "% lượt đọc lại bị sửa" | PO Flight, đội dữ liệu Vexere | Không |
| OQ-VOI-21 | Chưa quyết, cần PO chọn. Chỉ số chính của thí nghiệm giọng vùng miền TN-VM (LAUNCH-VOI mục 3): (a) tỷ lệ hoàn tất bước 1, như TN-3; (b) tỷ lệ dùng lại trợ lý; (c) chỉ số khác. Kiểu kiểm định và cỡ mẫu chốt cùng lựa chọn. Quyết định giọng vùng miền ngày 19/12/2026 chỉ chốt có TN-VM, chưa nói chỉ số | LAUNCH-VOI mục 3 (bảng TN-VM), DL-VOI-06 | PO Flight, đội dữ liệu Vexere | Có, với TN-VM |
| OQ-VOI-22 | Màn đồng ý SCR-VOI-02 chưa nêu bên kiểm soát dữ liệu, quyền của người dùng, cách rút đồng ý, và chưa nói trợ lý có thể nghe nhầm (BR-VOI-03). Người dùng đã đồng ý ở lần đầu mà muốn rút lại thì bài chưa có đường nào: đã có `consentRecord` thì các lần sau trợ lý mở thẳng, tới khi đổi phiên bản văn bản đồng ý (GBR-PAX-25, GBR-PAX-26). (1) Theo Luật 91/2025 Điều 9 khoản 2 điểm b, c và Điều 10, màn có phải nêu thêm các nội dung này không. (2) Người dùng rút đồng ý bằng cách nào: (a) qua kênh ghi trong chính sách bảo vệ dữ liệu cá nhân của Vexere; (b) có chỗ rút trong app, nằm ngoài bước 1. Đề xuất, chưa chốt: thêm khoá thứ năm `voice.consent.rights` kèm liên kết tới chính sách, VI "Trợ lý chép lời thành chữ rồi điền vào ô, có thể nghe nhầm, nên bạn kiểm từng người trước khi đi tiếp. Vexere là bên kiểm soát dữ liệu này. Quyền của bạn và cách rút lại đồng ý: xem Chính sách bảo vệ dữ liệu cá nhân.", EN "The assistant turns your speech into text and fills in the fields. It may mishear, so check each person before you continue. Vexere is the controller of this data. Your rights and how to withdraw consent: see the Personal Data Protection Policy." Tới khi chốt, màn vẫn có bốn câu như BR-VOI-03, AC-VOI-03 | BR-VOI-03, AC-VOI-03, bảng i18n `voice.consent.*`, SCR-VOI-02 (WF-VOI), GBR-PAX-25, GBR-PAX-26; go/no-go ở LAUNCH-VOI mục 6 | Pháp chế, PO Flight | Có, với nấc 1 |
| OQ-VOI-23 | Thương hiệu Vexere có cho dùng mascot làm hình của trợ lý giọng nói không; ai làm bộ nét mặt và chuyển động, bằng công cụ nào (ví dụ Rive, Lottie); mascot có tên gọi riêng không (liên quan OQ-VOI-08). Tới khi có câu trả lời, mascot trong prototype là bản vẽ lại để minh hoạ | UI/UX Notes, SCR-VOI-02 → SCR-VOI-05 (WF-VOI), Effort | Thương hiệu, PO Flight, thiết kế | Có, với nấc 1 |

## Decision Log

| # | Liên quan | Quyết định | Lý do (kèm phương án bị loại) | Ngày |
|---|---|---|---|---|
| DL-VOI-01 | BR-VOI-28 | Sau khi người dùng xác nhận tóm tắt cả đoàn, app tự sang Tiện ích, không hiện thêm hộp xác nhận cuối bước 1 | Giả định G-01 của bài: bước soát bắt buộc của luồng giọng nói là lượt đọc lại từng người cộng tóm tắt cả đoàn, nên hộp xác nhận thêm là lần soát thứ ba. Phương án giữ hộp bị loại; cần OQ-VOI-07 | 2026-12-19 |
| DL-VOI-02 | BR-VOI-02 | Đồng ý chỉ bằng ô chọn trên màn | Đồng ý bằng giọng nói buộc phải lưu bản ghi để chứng minh `FACT · VO-18`, trái mục tiêu không lưu bản ghi âm (GBR-PAX-28) | 2026-12-19 |
| DL-VOI-03 | BR-VOI-26 | Email phải chạm xác nhận, không nhận xác nhận bằng lời | Email có ký tự đặc biệt và chữ nước ngoài; chưa có số đo nhận dạng tiếng Việt cho chuỗi kiểu này (VO-03). Email sai làm người dùng không nhận được vé | 2026-12-19 |
| DL-VOI-04 | BR-VOI-23 | Một trường sai hai lần thì chuyển trường đó sang gõ, không hỏi tiếp lần ba | Tiền lệ Myra 2.0 chuyển bước nhập tên sang chạm `FACT · VO-23`; giới hạn số lần hỏi để người dùng không kẹt trong vòng hỏi lại | 2026-12-19 |
| DL-VOI-05 | BR-VOI-39 → BR-VOI-47, BR-VOI-57 → BR-VOI-62 | Tính cách là bộ cấu hình máy chủ, PO đổi được không cần phát hành app; mặc định (a) Tận tình ở mức thể hiện tính cách vừa; người dùng chọn giọng nam hoặc nữ; mọi bộ tuân nhóm I; câu trêu viết sẵn; TN-3 so không trợ lý, (c) và (a), với một chỉ số chính (tỷ lệ qua bước 1) và tỷ lệ dùng lại làm chỉ số phụ | Tôi quyết định ngày 19/12/2026: trợ lý có tính cách, PO quyết định và đổi được sau; mặc định (a) mức vừa vì `FACT · VO-31`: mức vừa được đánh giá cao hơn mức thấp và mức cao. Bộ (b) không được chọn làm mặc định và vẫn giữ trong cấu hình. Phương án một tính cách cứng trong app bị loại vì đổi phải phát hành app và không so được. Câu do mô hình tự sinh bị loại vì không rà thương hiệu và pháp chế trước được. Chỉ số một chính, một phụ, thay phần "chính: hoàn tất và dùng lại" của lựa chọn ban đầu | 2026-12-19 |
| DL-VOI-06 | Out of Scope, LAUNCH-VOI mục 3 | Giọng vùng miền: bộ (b) Vui tính, người dùng tự chọn giọng vùng do người bản xứ đọc, mỗi vùng có giọng nam và nữ; chạy ở thí nghiệm riêng TN-VM sau TN-3. MVP và TN-3 giữ nguyên; GV-1, GV-3 làm ở giai đoạn Now; prototype chưa đổi | Tôi quyết định ngày 19/12/2026, sau khi tra cứu riêng về giọng vùng miền. Phương án bị loại: thử giọng vùng trên bộ thắng TN-3 (khuyến nghị của bản tra cứu đó); tôi chọn cách trên vì mức vui cao hơn. Mặt người, từ tục, mắng mỉa người dùng ghi thành ý tưởng sau, chỉ xét khi thương hiệu và pháp chế duyệt (G-09) | 2026-12-19 |
| DL-VOI-07 | BR-VOI-49, BR-VOI-50, BR-VOI-53, BR-VOI-55, BR-VOI-56 | Hỏi lại một khối đã xác nhận thì ghi đè giá trị cũ và khối phải được xác nhận lại; Tạm dừng có hạn `voicePausedTimeoutMin` do PO đặt, chưa có giá trị mặc định; tên liên hệ nói bằng lời có lượt đọc lại; app rời bước 1 thì phiên kết thúc | Audit độc lập bản 1.1 (AF-01 → AF-03); tôi quyết định ngày 20/12/2026. Phương án bị loại: hỏi lại mà không ghi đè, khi đó khối đã xác nhận không sửa được bằng lời (AF-03); Tạm dừng không hạn, tức bỏ `paused_timeout` khỏi `endedReason` | 2026-12-20 |
| DL-VOI-08 | GBR-PAX-23, GBR-PAX-34, GBR-PAX-35, BR-VOI-10, BR-VOI-22, BR-VOI-24, BR-VOI-29, BR-VOI-50, BR-VOI-52, BR-VOI-59, BR-VOI-63 | (1) Cách điền AI chỉ ghi ô trống (GBR-PAX-23); ô đã có giá trị chỉ đổi khi người dùng chọn `pax.action.replace`, hoặc bảo trợ lý sửa hay nói lại ô đó; giá trị mới có `fieldSource = voice`, `confirmed = false` (GBR-PAX-35). (2) Tên liên hệ chép từ khối 1 theo trạng thái xác nhận của khối 1 (GBR-PAX-34). (3) Hỏi lại một khối đã xác nhận luôn bắt xác nhận lại, kể cả khi người dùng nói lại giá trị cũ. (4) Công cụ cấu hình không lưu bộ câu chưa có ngày duyệt, nên app không nhận bộ chưa duyệt. Thay một phần DL-VOI-07: hỏi lại một khối không còn là ngoại lệ của GBR-PAX-23 | Audit nhanh bản 1.2 (N1, N4, N6, N7); tôi quyết định ngày 20/12/2026. Phương án bị loại: (1) bản 1.2 chỉ cho thay trường đã gõ qua `pax.action.replace` hoặc lượt hỏi lại khối, nên sửa bằng lời một trường đã gõ trái GBR-PAX-23; (2) tên chép luôn `confirmed = true`, câu phiên trước tự ghi mà tôi chưa duyệt; (3) giữ xác nhận khi giá trị không đổi, phương án được khuyến nghị lúc hỏi; (4) app tự quay về bộ khác khi gặp bộ chưa duyệt | 2026-12-20 |
| DL-VOI-09 | BR-VOI-39, `personaId`, LAUNCH-VOI mục 3 | Bộ tính cách trong TN-3 gán theo người dùng (ID đăng nhập, không có thì ID thiết bị), cùng đơn vị chia nhóm của LAUNCH-VOI | Audit nhanh bản 1.2 (m8). Tôi quyết định đơn vị chia nhóm là người dùng vì chỉ số chính và tỷ lệ dùng lại đếm theo người dùng. Phương án bị loại: gán theo thiết bị như bản 1.2, khi đó một người dùng hai máy có thể rơi vào hai nhánh | 2026-12-20 |
| DL-VOI-10 | BR-VOI-15, BR-VOI-16, BR-VOI-17, GBR-PAX-35, GBR-PAX-36 | Câu người dùng nói lại khi trợ lý hỏi lại sau lỗi kiểm tra (BR-VOI-15, BR-VOI-16) hoặc hỏi đánh vần (BR-VOI-17) được tính là nói lại trường đó: giá trị mới thay giá trị cũ theo GBR-PAX-35, GBR-PAX-36 (đường nói lại cho trợ lý), mang `confirmed = false` | Audit nhanh bản 1.3 (N1-r): quyết định ngày 20/12/2026 trước đó chỉ liệt kê BR-VOI-22, 29, 49, 50, 52, nên đọc đúng chữ GBR-PAX-23 thì giá trị nói lại không được ghi, trong khi prototype vẫn ghi đè. Tôi quyết định ngày 20/12/2026. Phương án bị loại: không tính là nói lại trường đó, tức giá trị nói lại không được ghi | 2026-12-20 |
| DL-VOI-11 | State Machine, BR-VOI-50, AC-VOI-69, AC-VOI-70, `reaskPaxIndex`, OQ-VOI-15, OQ-VOI-16, OQ-VOI-17, DL-PAX-09 | (1) Ba cách hiểu phiên sửa bản 1.3.1 tự đặt không dùng làm quy tắc: lượt đọc lại email thuộc trạng thái Đọc lại; chạm khối để hỏi lại thì khối về chưa xác nhận ngay lúc chạm; SCR-VOI-04, SCR-VOI-05 có màn Tạm dừng với nút nói tiếp. Ba điểm chuyển thành OQ-VOI-15, OQ-VOI-16, OQ-VOI-17; khối được hỏi lại vẫn phải được xác nhận lại theo DL-VOI-08 (3). (2) Giá trị nói lại cho trợ lý mang `originalSource = voice` (DL-PAX-09) | Ngày 20/12/2026 tôi xét lại và thấy các cách hiểu đó không hợp lý, nên không dùng làm quyết định; `originalSource` theo quyết định của tôi cùng ngày. Cách hiểu "gõ tay ô liên hệ thì đã xác nhận" giữ vì đã nằm trong GBR-PAX-37 và GBR-PAX-20. Phương án bị loại: giữ ba cách hiểu trong quy tắc với nhãn ASSUMPTION như bản 1.3.1. | 2026-12-20 |
| DL-VOI-12 | State Machine, UI/UX Notes, BR-VOI-50, `voice_readback`, OQ-VOI-15, OQ-VOI-18 → OQ-VOI-21, OQ-PAX-11 | (1) Hành vi chưa có dòng quyết định hay nguồn FACT thì không viết vào quy tắc, AC, WF: lượt đọc lại họ tên, số điện thoại liên hệ thuộc trạng thái nào gộp vào OQ-VOI-15; thao tác khi phiên Tạm dừng hoặc Đang xử lý thành OQ-VOI-18; ô Họ trong lúc hỏi đánh vần thành OQ-VOI-19; `voice_readback` của lượt bị ngắt thành OQ-VOI-20; chỉ số chính của TN-VM thành OQ-VOI-21. (2) Prototype giữ phương án đang vẽ và hiện ghi chú "minh hoạ, chưa quyết" trỏ OQ tương ứng | Tôi quyết định ngày 20/12/2026 sau audit nhanh bản 1.3.3. Phương án bị loại: giữ các cách hiểu đó trong quy tắc với nhãn ASSUMPTION, hoặc sửa prototype theo một phương án chưa duyệt. | 2026-12-20 |
| DL-VOI-13 | BR-VOI-39, DL-VOI-09, LAUNCH-VOI mục 3, mục 5 | Bổ sung DL-VOI-09: nhánh TN-3 gán ở lần `pax_step_viewed` đầu tiên; khi người dùng đăng nhập, ID thiết bị được nối với ID đăng nhập và người dùng giữ nhánh đã gán, kể cả ở lần đặt sau trong cửa sổ 90 ngày của tỷ lệ dùng lại. Người đã dùng trợ lý ở nấc 1 giữ bộ (a) và không vào TN-3; họ là người dùng ngoài TN-3 theo BR-VOI-39 | Rà soát trước khi nộp: theo DL-VOI-09, người chưa đăng nhập được chia theo ID thiết bị; khi đăng nhập sau đó, ở bước 1 hay ở lần đặt sau, họ có thể được chia lại theo ID đăng nhập và sang nhánh khác, nên chưa giữ được một người ở một nhánh. Người đã dùng trợ lý ở nấc 1 mà được chia lại vào TN-3 thì phiên nói đầu của họ nằm ở nấc 1, ngoài thí nghiệm, trong khi tỷ lệ dùng lại đếm từ phiên đầu. Phương án bị loại: vẫn chia nhánh cho người đã dùng trợ lý ở nấc 1 rồi loại họ khỏi phép so tỷ lệ dùng lại | 2026-12-21 |
| DL-VOI-14 | UI/UX Notes, State Machine, Out of Scope, SCR-VOI-03 (WF-VOI) | SCR-VOI-03 đổi sang giao diện kiểu cuộc gọi: mascot lớn giữa màn, dải chỉ báo nghe và nói, phụ đề của lượt gần nhất chạy theo chữ, nút micro tròn ở đáy. Trợ lý hiện bằng mascot của Vexere thay vòng tròn trừu tượng ở đầu form và trên SCR-VOI-02 → SCR-VOI-05 | Tôi quyết định ngày 23/12/2026 sau khi xem cách app luyện nói Hala hiện nhân vật ở chế độ gọi thoại: nhân vật lớn giữa nền xanh, chấm xanh lá khi nghe, cột sóng xanh dương khi nói, phụ đề sáng dần theo chữ. Việc dùng mascot còn chờ thương hiệu (OQ-VOI-23). Phương án bị loại: giữ khung chat có toàn bộ chữ chép và vòng tròn trừu tượng của bản 1.3.6 | 2026-12-23 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-19 | Bản đầu: BR-VOI-01 → BR-VOI-48 (nhóm I cho mọi tính cách), AC-VOI-01 → AC-VOI-68, State Machine, i18n `voice.*` (gồm `voice.readback.infantWith`, `voice.prompt.askField` thêm khi dựng prototype), ba bộ tính cách mẫu, một chỉ số chính và tỷ lệ dùng lại làm chỉ số phụ chọn bộ tính cách, mặc định (a) Tận tình, chọn giọng nam hoặc nữ | Tôi chọn trợ lý giọng nói đầy đủ và tính cách ngày 19/12/2026 |
| 1.1 | 2026-12-19 | Giọng mặc định của từng bộ tính cách là tham số PO quyết; bản build dùng giọng nữ | Tôi chọn "PO quyết theo tham số" |
| 1.2 | 2026-12-20 | Sửa theo audit độc lập bản 1.1 (AF-01 → AF-21): thêm BR-VOI-49 → BR-VOI-63 (đọc lại tên liên hệ, rời bước 1, hết hạn Tạm dừng, hỏi lại một khối có ghi đè, hỏi lại một trường; tách các BR dài), BR-VOI-44 gộp vào BR-VOI-41, BR-VOI-42; thêm AC-VOI-69 → AC-VOI-79; mã trạng thái tiếng Anh; bảng VR → câu nói; khoá `voice.field.*`, `voice.spell.*`, `voice.readback.contactName` và quy tắc tham số; câu `voice.prompt.paxDone` bỏ phần mời sang người tiếp theo; chỉ số một chính, một phụ, guardrail dùng `originalSource`, `paxIndex`, `voiceSessionId`; Overview rút gọn; giả thuyết tính cách; giọng vùng miền ở Out of Scope, Dependencies, DL-VOI-06; `voicePausedTimeoutMin`, OQ-VOI-11 | Tôi chọn sửa cả Major và Minor, ghi đè khi hỏi lại, Tạm dừng có hạn, đưa giọng vùng miền vào ngay |
| 1.2.1 | 2026-12-20 | Out of Scope bỏ chỗ ghi cứng giọng Bắc, Nam, vùng do K3 chọn; phần nguồn lực ghi K1 → K4 cho khớp LAUNCH-VOI | Audit nhanh bản 1.2 (N5): bản 1.2 lệch quyết định giọng vùng miền |
| 1.3 | 2026-12-20 | GBR-PAX-23 chỉ ghi ô trống, BR-VOI-10 trỏ GBR-PAX-23; đường thay giá trị có sẵn BR-VOI-22, BR-VOI-29, BR-VOI-51, BR-VOI-53, BR-VOI-64 trỏ GBR-PAX-35; Tóm tắt tách hai hàng Chặn cứng (N1). Nguồn tệp tổng quan đọc tới GBR-PAX-35. State Machine vẽ lại, thêm Đọc lại → Đang nghe, xác nhận và sửa bằng lời sau lượt đọc lại (N2). Thêm BR-VOI-64 sửa liên hệ bằng lời; BR-VOI-25 trỏ `voiceConfirmPhrases`; `voice.own.corrected` bỏ "Hành khách {n}" (N3). BR-VOI-24 trỏ GBR-PAX-34, bỏ dòng giả định tôi chưa duyệt (N4). Hỏi lại một khối luôn bắt xác nhận lại: BR-VOI-51, AC-VOI-69 (N6). BR-VOI-60: công cụ cấu hình chặn bộ câu chưa duyệt, thêm khoá `voice.config.error.notApproved` (N7). Bỏ dòng BR-VOI-44, sắp mã tăng dần trong nhóm (m1). Con trỏ BR-VOI-41 → BR-VOI-60, BR-VOI-39 → BR-VOI-58 (m2). Tách BR-VOI-48 thành BR-VOI-48, BR-VOI-65; BR-VOI-45 thành hai câu (m3). Chỉ số lấy event cuối của mỗi (đơn, `paxIndex`, `field`), tính theo đơn khi thiếu `paxIndex` (m4). AC-VOI-55, AC-VOI-57 ghi độ tin cậy của số giấy tờ (m5). Quy tắc tham số i18n (m6). Chạm khối không có tác dụng ở Đọc lại, Đang xử lý, Tạm dừng (m7). Bộ tính cách gán theo người dùng như LAUNCH-VOI (m8). Thêm AC-VOI-80 → AC-VOI-88, OQ-VOI-12, OQ-VOI-13, DL-VOI-08 → DL-VOI-10 | Audit nhanh bản 1.2 (mã phát hiện); quyết định của tôi ngày 20/12/2026 |
| 1.3.1 | 2026-12-20 | Đồng bộ tệp tổng quan 1.3.1: BR-VOI-15, BR-VOI-16, BR-VOI-17, BR-VOI-22, BR-VOI-29, BR-VOI-51, BR-VOI-53, BR-VOI-64 ghi giá trị nói lại theo GBR-PAX-36 (đường nói lại của GBR-PAX-35); AC-VOI-70, AC-VOI-82, AC-VOI-84, AC-VOI-85, AC-VOI-89 trích thêm GBR-PAX-36; nguồn đọc tới GBR-PAX-37; Tóm tắt thêm BR-VOI-15 → BR-VOI-17; thêm AC-VOI-89, AC-VOI-91, AC-VOI-92 (nói lại sau lỗi số giấy tờ, lệch loại khách, đánh vần), DL-VOI-11 (N1-r). State Machine thêm Đang xử lý → Tạm dừng, Tạm dừng → Đọc lại sau BR-VOI-52, chạm Xác nhận cạnh ô email → tóm tắt, xác nhận cả đoàn khi còn lỗi chặn; lượt đọc lại email xếp vào Đọc lại (cách hiểu của người phân tích); sơ đồ chữ khớp bảng; BR-VOI-31 trừ trường hợp BR-VOI-52 (M1). Trigger chạm `voice.action.pause` chỉ ở SCR-VOI-03 khi SCR-VOI-04 đóng (mi4). BR-VOI-60 so ngày duyệt với ngày sửa câu, sửa câu `voice.config.error.notApproved`, thêm AC-VOI-90, OQ-VOI-14 (mi1). Tách BR-VOI-65 thành BR-VOI-65, BR-VOI-66 (mi2). `voice_readback` thêm `target` (mi5). % trường bị sửa đếm bằng `pax_field_edited` theo khoá (đơn, `paxIndex`, `field`), cùng cách với PRD-SCN | Audit nhanh bản 1.3 (mã); quyết định của tôi ngày 20/12/2026 |
| 1.3.2 | 2026-12-20 | Đánh số lại liền: BR-VOI-45 → BR-VOI-66 thành BR-VOI-44 → BR-VOI-65; bỏ DL-VOI-09 (giữ mã có khoảng trống), DL-VOI-10, DL-VOI-11 thành DL-VOI-09, DL-VOI-10. Các hàng lịch sử ở trên giữ số cũ | Quy chuẩn QS-TRC-01 (đánh số liền trước lần nộp đầu); quyết định của tôi ngày 20/12/2026 |
| 1.3.3 | 2026-12-20 | Gỡ ba cách hiểu chưa duyệt, chuyển thành OQ-VOI-15 → OQ-VOI-17: State Machine và UI/UX Notes bỏ email khỏi trạng thái Đọc lại và khỏi nguồn của dòng chạm Xác nhận cạnh ô email; BR-VOI-50, AC-VOI-69, `reaskPaxIndex` không khẳng định thời điểm khối chuyển `confirmed = false`; AC-VOI-70, AC-VOI-81, AC-VOI-86 viết theo lúc người dùng đã trả lời. AC-VOI-70 ghi `originalSource = voice`; hai guardrail chất lượng dữ liệu ghi `originalSource` của giá trị thay và trỏ OQ-PAX-07. Thêm DL-VOI-11; nguồn đọc tới quyết định ngày 20/12/2026 | Quyết định của tôi ngày 20/12/2026 |
| 1.3.4 | 2026-12-20 | Lượt đọc lại họ tên, số điện thoại liên hệ không còn xếp vào Đọc lại: State Machine (sơ đồ và bảng), UI/UX Notes bỏ vế liên hệ, OQ-VOI-15 mở rộng cho cả ba lượt đọc lại của khối liên hệ (M-A). Các dòng chạm Xác nhận, chạm dòng, Xác nhận cả đoàn trỏ OQ-VOI-18 cho lúc phiên Tạm dừng hoặc Đang xử lý (M-C). Thêm dòng Tạm dừng → Đọc lại khi tạm dừng giữa lượt đọc lại hành khách theo BR-VOI-31; sơ đồ chữ thêm chuyển này và chuyển chạm khối (mi-a, mi-f). Ô Họ trong lúc hỏi đánh vần thành OQ-VOI-19 (mi-b). BR-VOI-50 rút gọn, thời điểm chuyển `confirmed = false` chỉ còn ở OQ-VOI-16, AC-VOI-69 (mi-c). `voice_readback` của lượt bị ngắt thành OQ-VOI-20 (mi-d). Chỉ số chính của TN-VM thành OQ-VOI-21. Guardrail "% trường bị sửa sau khi nói" trỏ OQ-PAX-11; guardrail lỗi giữ chỗ trỏ GBR-PAX-38; AC-VOI-70 trích GBR-PAX-38. Nguồn tới GBR-PAX-38, các quyết định ngày 20/12/2026, audit nhanh bản 1.3.3 (mi-f). Thêm DL-VOI-12 | Audit nhanh bản 1.3.3 (mã); quyết định của tôi ngày 20/12/2026 |
| 1.3.5 | 2026-12-21 | Discovery Summary: dòng về bước đánh giá trong "Điểm yếu đã biết" (Tính cách của trợ lý) và phương án E (Phương án đã cân nhắc) trỏ phụ lục bằng chứng discovery (file 02), mục 7.2. `sources` trỏ proposal theo tên file mới (`01-proposal-tu-discovery-den-delivery.html`). Sửa lần 2 trước khi nộp: Pain Anchor và ERRC ghi bước 3 chỉ báo tên không hợp lệ khi đã giữ chỗ, bên từ chối là hãng hay Vexere chưa biết (OQ-PAX-03); bốn bước chuẩn bị giọng vùng đổi từ K1 → K4 thành GV-1 → GV-4, `sources` và DL-VOI-06 bỏ chữ cái phương án cũ; VO-02 thêm âm cuối n/ng, c/t, "Điểm yếu đã biết" thêm giới hạn của đánh vần theo cặp âm; RICE của phương án A ghi là cận trên; CA-VOI-01 bỏ mã không tra được; `voice_session_started` thêm `bookingAttemptId`, tỷ lệ dùng lại và guardrail lỗi giữ chỗ ghép theo mã này; guardrail lỗi giữ chỗ do tên kiểm không kém hơn theo ITT của TN-3, thêm câu về thiên lệch tự chọn; mốc % trường bị sửa đo trong 7 ngày đầu của nấc 1; chi phí mỗi phiên ghi vế chưa tính backend và nguồn giá; Tóm tắt, BR-VOI-37, BR-VOI-38, AC-VOI-50, AC-VOI-51, Dependencies thêm máy chủ và nhà cung cấp mô hình ngôn ngữ; `voice.consent.data` nêu đủ loại dữ liệu; NFR thêm mã hoá và thoả thuận thông tin kỹ thuật; thêm OQ-VOI-22 (nội dung màn đồng ý, cách rút đồng ý; BR-VOI-03 trỏ tới câu hỏi này) và DL-VOI-13 (giữ nhánh TN-3 khi đăng nhập, người đã dùng trợ lý ở nấc 1) | Rà soát trước khi nộp; đổi tên proposal |
| 1.3.6 | 2026-12-23 | Bỏ mã quyết định, câu hỏi và bước làm bài không tra được trong bộ nộp; lý do lựa chọn viết lại thành câu của tác giả. Không đổi quy tắc. | Bản nộp cho PO dễ đọc hơn |
| 1.4 | 2026-12-23 | SCR-VOI-03 đổi sang giao diện kiểu cuộc gọi; trợ lý hiện bằng mascot của Vexere: Overview thêm định nghĩa Mascot, Chữ chép hiện thành phụ đề lượt gần nhất; UI/UX Notes viết lại bố cục SCR-VOI-03, nét mặt mascot theo trạng thái, dải chỉ báo, phụ đề, cỡ chữ, trình đọc màn hình; State Machine thêm chạm phụ đề để bỏ qua (Trợ lý đang nói → Đang nghe); `transcript` chỉ hiện lượt gần nhất; Out of Scope bỏ "linh vật", thêm xem lại lượt cũ; thêm OQ-VOI-23, DL-VOI-14. Không đổi BR, AC | Quyết định của tôi ngày 23/12/2026 |
