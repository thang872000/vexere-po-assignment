---
title: "Điền thông tin hành khách bằng AI: launching document tổng hợp"
version: "1.0"
date_created: 2026-12-23
date_updated: 2026-12-23
nguoi_doc: "PO, đội Flight, CSKH, pháp chế, data"
nguon:
  - san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md (bản 1.3.6)
  - san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md (bản 1.3.6)
  - san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md (bản 1.3.6)
  - san-pham/01-proposal-tu-discovery-den-delivery.html (mục 7, 8)
---

# Điền thông tin hành khách bằng AI: launching document tổng hợp

> Một file cho cả ba lớp ra mắt: nền C1 (form ghi loại khách, kiểm tại ô, "Tên in trên vé"), quét giấy tờ, trợ lý giọng nói. File này gom phần chung của LAUNCH-SCN (file `22`), LAUNCH-VOI (file `32`) và proposal mục 7–8, rồi thêm phần vận hành mà hai file kia chưa có: lịch có ngày và người phụ trách, RACI, truyền thông trong app, kịch bản CSKH, dashboard, quyền rollback và ngưỡng E0. Ma trận quyết định đầy đủ của từng thí nghiệm vẫn nằm ở file `22` và `32`; nếu hai nơi lệch nhau thì theo file `22`, `32` cho phần thí nghiệm và theo file này cho phần vận hành.
>
> Mọi ngày, vai trò, ngưỡng mới trong file này là đề xuất của tôi `ASSUMPTION`: bài không có dữ liệu nội bộ, cơ cấu đội hay lịch phát hành của Vexere.

## 1. Tóm tắt

| Mục | Nội dung |
|---|---|
| Ra mắt cái gì | Ba lớp, mỗi lớp một cờ: `flag_pax_c1` (nền), `flag_pax_scan` và cờ con `flag_pax_scan_image` (quét), `flag_pax_voice` (giọng nói). Quét và giọng nói chỉ bật khi cờ C1 bật (GBR-PAX-32) |
| Chỉ số chính | Tỷ lệ người vào bước 1 sang được Tiện ích (`pax_step_completed` / `pax_step_viewed`, cửa sổ 24 giờ) |
| Điều kiện thắng | Chỉ số chính tăng có ý nghĩa thống kê, và giữ đủ: vé xuất không giảm quá 1 điểm %; chỉ số độ chính xác không xấu đi; lỗi giữ chỗ không tăng quá 0,5 điểm % `ASSUMPTION` |
| Thứ tự | Đo baseline (E0) → A/B nền C1 (TN-1) → quét lên nấc 1, A/B nút quét (TN-2) → trợ lý lên nấc 1, A/B ba nhánh (TN-3) → giọng vùng miền (TN-VM) |
| Mốc | Trước Tết: sửa nhỏ, gắn event, dựng C1 sau cờ tắt. Quý MVP (02 → 04/2027): E0, TN-1, quét nấc 0–1. Sau MVP (05 → 08/2027): TN-2, TN-3, nấc 3 |
| Quay lại | Tắt cờ của lớp đó; form về trạng thái trước trong vài phút, không cần phát hành app `ASSUMPTION` (mục 10) |

## 2. Phạm vi theo kênh

| Lớp | App iOS, Android | Mobile web | Desktop |
|---|---|---|---|
| C1 | Có | Có | Có |
| Quét giấy tờ | Có | Dựng cùng đợt, bật sau khi TN-2 ra PASS (DL-SCN-05) | Không, nhập tay |
| Trợ lý giọng nói | Có | Không | Không |

## 3. Chuỗi kiểm và ngưỡng E0

### 3.1 Chuỗi kiểm

| Bước | Kiểm điều gì | Ngưỡng và hành động | Chi tiết |
|---|---|---|---|
| E0 · Baseline | Người rời bước 1 rời trước khi chạm ô nào (K1), hay khi đang điền và sau khi bấm Tiếp tục (K2, K3) (CA-PAX-01) | Mục 3.2 | File này |
| E1 · Nhu cầu quét | Test khả dụng 5–6 người; fake door nút quét ở 5% người dùng app | PASS khi tỷ lệ bấm ≥ 10%; < 5% thì dừng dựng trường hợp B | File `22` mục 3 |
| V0 · Bộ thử giọng | Tên riêng và dãy 12 chữ số ở 3 miền | Tên ≥ 98%, số ≥ 99% ở cả 3 miền; thấp hơn thì chuyển trường đó sang chạm hoặc gõ | File `32` mục 3 |
| V1 · Nhu cầu nói | Test khả dụng 5–6 người; fake door nút nói ở 2–5% người dùng app | PASS khi tỷ lệ bấm ≥ 5%; < 2,5% thì dừng dựng trợ lý | File `32` mục 3 |
| TN-1 · Nền C1 | A form hiện tại · B C1, 50/50 theo người dùng | PASS thì bật C1 100%, holdout 5% | File `22` mục 3–4 |
| TN-2 · Quét | Trong nhóm có C1: có nút quét / không | PASS thì nấc 3; lần đọc cuối GRAY thì giữ trường hợp A, tắt B | File `22` mục 3–4 |
| TN-3 · Giọng nói | Không trợ lý 50% · trung tính 25% · tận tình 25% | H1 PASS thì nấc 3; H2 chọn bộ tính cách mặc định | File `32` mục 3–4 |
| TN-VM · Giọng vùng | Giọng mặc định / có chỗ chọn giọng vùng | Chỉ số chính chờ PO chọn (OQ-VOI-21) | File `32` mục 3 |

Người thấy fake door (E1, V1) không tính vào E0 và không được chia vào TN-1. Mỗi người thấy nhiều nhất một nút giả.

### 3.2 Ngưỡng E0 (chốt ngày 23/12/2026)

**Đo gì.** Trong 4 tuần baseline trên form hiện tại, lấy mọi lượt vào bước 1 (`pax_step_viewed`) không có `pax_step_completed` trong 24 giờ. Tỷ lệ K1 là phần trong số đó không có `pax_field_focus` nào.

| Kết quả | Tỷ lệ K1 | Hành động đã cam kết |
|---|---|---|
| PASS | ≤ 40% | Chạy TN-1 như kế hoạch |
| GRAY ZONE | trên 40% đến 60% | Vẫn chạy TN-1; song song, đội data đo lại định nghĩa con số 50% (OQ-PAX-06) và tôi bàn deep link của banner "Mở app" (C4) với Growth |
| FAIL | > 60% | Không chạy TN-1. Ưu tiên đo lại con số 50% và làm C4; C1 vẫn giữ sau cờ tắt, xét lại sau khi có số mới |

Ngưỡng do tôi chọn ngày 23/12/2026 `ASSUMPTION`: chưa có số liệu Vexere để biết tỷ lệ K1 bình thường là bao nhiêu. Báo kèm tỷ lệ K1 theo nền tảng và theo số khách mỗi đơn, vì C1 chỉ tác động mạnh ở đơn nhiều khách. Ngưỡng này thay cho câu "ngưỡng số của E0 chưa chốt" ở file `22` mục 3 và mục 8.

## 4. Ra mắt theo nấc

| Nấc | C1 | Quét giấy tờ | Trợ lý giọng nói |
|---|---|---|---|
| 0 · Nội bộ | Tài khoản test, 1 tuần trước TN-1 | 2 tuần, bộ ảnh thử giả; tỷ lệ đọc thành công mỗi loại ảnh ≥ 60% | 4 tuần, bộ thử V0; độ trễ p75 ≤ 1,5 giây |
| 1 · Nhỏ | TN-1 nhóm B (50%) | 5–10% người dùng app có C1, sau khi TN-1 ra PASS | 5% người dùng app có C1, bộ tận tình |
| 2 · Thí nghiệm | Không có (C1 đi thẳng từ TN-1) | 50% người dùng app có C1 (TN-2) | TN-3, chia 50 · 25 · 25 |
| 3 · Toàn bộ | 100%, holdout 5% | 100% người dùng app có C1, holdout 5%; mở mobile web | 100% người dùng app có C1, holdout 5% |

Điều kiện chặn áp cho mọi nấc (lỗi giữ chỗ, vé xuất, % trường bị sửa, sự cố dữ liệu cá nhân…) ở file `22` mục 4 và file `32` mục 4.

## 5. Lịch có ngày và người phụ trách

Ngày tính từ hôm nay (23/12/2026). Tết Đinh Mùi rơi vào 06/02/2027; không chạy thí nghiệm trong 2 tuần quanh Tết. Ngày code freeze trước Tết chưa biết, tôi giả định 22/01/2027. Ngày kết thúc thí nghiệm phụ thuộc số người vào bước 1 mỗi ngày, Vexere chưa cho số này; các ngày dưới đây là mức dự kiến `ASSUMPTION`.

| Tuần | Ngày | Việc | Người phụ trách | Đầu ra |
|---|---|---|---|---|
| Now | 28/12/2026 → 08/01/2027 | Gắn event bước 1, dựng dashboard mục 9 | Eng lead app, Data analyst | Event bắn đúng trên môi trường test |
| Now | 28/12/2026 → 22/01/2027 | 13 sửa nhỏ (C0); dựng C1 sau cờ tắt | Eng lead app, Eng lead web, QC lead | Bản có C1 sau cờ, qua QC |
| Now | 28/12/2026 → 22/01/2027 | Thử thẻ thật hai mẫu; thu bộ ảnh thử giả; thu bộ thử giọng V0 | Eng lead app, Designer | Định dạng QR đã chốt; bộ ảnh, bộ giọng |
| Now | 04/01 → 22/01/2027 | Pháp chế bắt đầu rà quét và giọng nói; chọn nhà cung cấp AI đặt tại Việt Nam | PO Flight, Pháp chế | Danh sách câu hỏi pháp lý có người trả lời và hạn |
| Now | 11/01 → 22/01/2027 | Viết kịch bản CSKH (mục 8) cho C1 | PO Flight, CSKH lead | Kịch bản bản 1 |
| — | 22/01/2027 | Code freeze trước Tết `ASSUMPTION` | Eng lead app | Bản phát hành có event và C1 sau cờ tắt |
| Tết | 30/01 → 14/02/2027 | Không chạy thí nghiệm; event vẫn chạy | Trực sự cố | — |
| MVP | 15/02 → 14/03/2027 | E0 (4 tuần baseline); E1, V1 chạy song song | Data analyst, PO Flight | Kết quả E0 theo mục 3.2; kết quả E1, V1 |
| MVP | 08/03/2027 | Go/no-go của TN-1 (mục 11) | PO Flight | Biên bản go/no-go |
| MVP | 15/03 → khoảng 25/04/2027 | TN-1, nếu E0 không ra FAIL | PO Flight, Data analyst | Ma trận TN-1 |
| MVP | 29/03 → 11/04/2027 | Quét nấc 0 | Eng lead app, QC lead | Ngưỡng độ tin cậy của tác tử đọc ảnh |
| MVP | 05/04 → 02/05/2027 | Trợ lý nấc 0 | Eng lead app, Eng lead backend | V0 PASS trên bản thật; chi phí mỗi phiên |
| MVP | khoảng 26/04/2027 | TN-1 PASS: bật C1 100%, holdout 5%; quét nấc 1 nếu pháp chế đồng ý | PO Flight | Thông báo nội bộ (mục 7) |
| Sau MVP | 10/05 → khoảng 20/06/2027 | TN-2 (quét nấc 2) | PO Flight, Data analyst | Ma trận TN-2 |
| Sau MVP | 10/05 → 23/05/2027 | Trợ lý nấc 1 | PO Flight | 14 ngày không điều kiện chặn nào bật |
| Sau MVP | khoảng 21/06 → 08/2027 | TN-3; chạy cùng TN-2 nếu hệ thống thí nghiệm cho hai lần chia độc lập | PO Flight, Data analyst | Kết quả H1; H2 có sau 90 ngày |
| Sau MVP | 06 → 08/2027 | Holdout 5% qua mùa hè để đo lại hiệu ứng | Data analyst | Báo cáo hiệu ứng mùa cao điểm |

## 6. RACI

R làm, A người ký duyệt cuối, C được hỏi ý kiến, I được báo. Vai trò là đề xuất `ASSUMPTION`.

| Việc | PO Flight | Head of Product | Eng lead (app, web, backend) | QC lead | Data analyst | Designer | Pháp chế | CSKH lead | Đội tích hợp hãng | Thương hiệu |
|---|---|---|---|---|---|---|---|---|---|---|
| Chốt ngưỡng, ma trận quyết định | A, R | C | I | C | C | I | I | I | I | I |
| Gắn event, dashboard | A | I | R | C | R | I | I | I | I | I |
| Dựng C1, quét, trợ lý | A | I | R | C | I | C | I | I | C | I |
| Kiểm thử, thử tắt cờ | A | I | C | R | I | I | I | I | I | I |
| Duyệt đồng ý, xử lý dữ liệu | C | I | C | I | I | I | A, R | I | I | I |
| Duyệt câu chữ và tính cách trợ lý | A | I | I | I | I | R | C | C | I | R |
| Đọc kết quả thí nghiệm | A | I | I | C | R | I | I | I | I | I |
| Quyết định lên nấc | R | A | C | C | C | I | C | I | I | I |
| Tắt cờ khi điều kiện chặn bật | A, R | I | R (trực sự cố) | I | C | I | C | I | I | I |
| Kịch bản CSKH | R | I | I | I | I | I | C | A, R | I | C |
| Xác nhận dữ liệu gửi hãng không đổi | C | I | C | I | I | I | I | I | A, R | I |

## 7. Truyền thông trong app và nội bộ

**Nguyên tắc.** Bước 1 là bước người dùng đang trả tiền. Không thêm popup giới thiệu cho C1, vì thay đổi nằm ngay trên khối và popup là một lần chạm thêm. Quét và giọng nói chỉ có một dòng gợi ý nhỏ ở lần đầu thấy nút; màn đồng ý của mỗi tính năng (PRD-SCN, PRD-VOI) đã nói ảnh, âm thanh đi đâu.

| Kênh | Lớp | Nội dung đề xuất | Khi nào | Người làm |
|---|---|---|---|---|
| Trong form | C1 | Không có thông báo riêng; dòng "Tuổi tính vào ngày bay …" và tiêu đề khối có loại khách là đủ | Từ nấc 1 | — |
| Gợi ý lần đầu dưới nút | Quét | "Mới: quét CCCD hoặc chọn ảnh giấy tờ để điền nhanh. Bạn vẫn kiểm lại trước khi đi tiếp." | Lần đầu người dùng thấy nút, từ nấc 1; tắt khi đã bấm nút hoặc sau 3 lần thấy | Designer, PO |
| Gợi ý lần đầu dưới nút | Giọng nói | "Mới: nói để điền cả đoàn. Trợ lý AI đọc lại để bạn xác nhận." | Như trên, từ nấc 1 của trợ lý | Designer, PO |
| Ghi chú phát hành trên App Store, Google Play | Quét, giọng nói | Một dòng mô tả và câu "ảnh, âm thanh không được lưu" | Bản phát hành bật nấc 3 | PO |
| Trang trợ giúp, FAQ | Cả ba | Sửa FAQ giấy tờ (bỏ CMND, thêm giấy tờ của trẻ em); thêm "Cách điền thông tin hành khách", "Quét giấy tờ có an toàn không" | Trước nấc 1 của mỗi lớp | CSKH lead |
| Nội bộ (Slack đội Flight, CSKH) | Cả ba | Ngày bật, tỷ lệ người dùng, cách nhận biết người dùng ở nhóm nào, link dashboard, người trực | 3 ngày làm việc trước mỗi lần đổi nấc | PO |

Hai câu gợi ý ở bảng trên chưa có trong bảng i18n của PRD-SCN, PRD-VOI. Khi PO đồng ý, thêm hai khoá `scan.hint.firstTime`, `voice.hint.firstTime` vào PRD tương ứng rồi mới dựng.

## 8. Kịch bản CSKH

Câu trả lời bám quy tắc của PRD; chỗ PRD còn câu hỏi mở thì CSKH chuyển tuyến 2, không tự trả lời.

| Khách hỏi | Trả lời | Căn cứ |
|---|---|---|
| "Sao app báo ngày sinh không khớp, tôi nhập đúng mà?" | Tuổi được tính vào ngày bay, không phải hôm nay. Khối đó dành cho loại khách đã chọn khi tìm vé (ví dụ Trẻ em 2–11 tuổi). Nếu ngày sinh đúng thì cơ cấu khách đã đổi; cần tìm vé mới với số người lớn, trẻ em, em bé đúng | GBR-PAX-06, VR-PAX-05 |
| "Tên in trên vé là gì? Có cần dấu không?" | Đó là tên sẽ gửi hãng: in hoa, không dấu, Đ thành D. Kiểm dòng đó khớp giấy tờ là đủ | GBR-PAX-10, GBR-PAX-11 |
| "App cảnh báo họ bị lặp" | Ô "Tên đệm và tên" chỉ ghi tên đệm và tên, không ghi lại họ. Ví dụ Họ NGUYEN, Tên đệm và tên VAN MAU | GBR-PAX-13 |
| "Con tôi chưa có số định danh / giấy khai sinh không in số" | Chuyển tuyến 2. Hãng có bắt buộc số giấy tờ với trẻ em hay không đang chờ xác nhận | OQ-PAX-02 |
| "Ảnh CCCD tôi quét có bị lưu không?" | Không. Quét mã QR giải mã ngay trên điện thoại. Ảnh gửi đi đọc được xử lý trên máy chủ đặt tại Việt Nam và xoá ngay sau khi đọc; các thông tin không cần (nơi cư trú, ngày cấp…) bị bỏ | GBR-PAX-27, PRD-SCN nhóm C |
| "Quét ra sai tên, sai số" | Sửa trực tiếp trong ô trước khi bấm Tiếp tục; mọi giá trị quét phải được xác nhận ở màn kiểm tra | GBR-PAX-20, GBR-PAX-21 |
| "Tôi đã quét và bị hãng từ chối tên, ai trả phí sửa tên?" | Chuyển tuyến 2 | OQ-SCN-05 |
| "Trợ lý có ghi âm tôi không?" | Không. Âm thanh xoá ngay sau khi chuyển thành chữ; xử lý trên thiết bị hoặc máy chủ đặt tại Việt Nam | BR-VOI-03, GBR-PAX-28 |
| "Tôi đang nói chuyện với người thật à?" | Không, đó là trợ lý AI của Vexere. Ghi nhận trường hợp này cho PO (điều kiện chặn ở file `32` mục 4) | BR-VOI-40, BR-VOI-58 |
| "Trợ lý nói đùa, tôi không thích" | Bật "Chế độ nghiêm túc" ở đầu màn trợ lý, hoặc chuyển sang gõ; dữ liệu đã nói vẫn giữ | BR-VOI-45 |
| "Trợ lý nghe sai tên" | Nói "sửa" ở lượt đọc lại, hoặc chạm khối để trợ lý hỏi lại; sai hai lần thì ô đó chuyển sang gõ | BR-VOI-23 |
| "Bước thanh toán báo tên không hợp lệ" (lỗi hiện tại) | Ghi lại hãng, chuyến, khối bị lỗi; hướng dẫn tìm lại vé. Lỗi này là đầu vào cho lưới an toàn giữ chỗ (C1b) | Proposal mục 4, thẻ C1b |

CSKH gắn nhãn phiếu theo lớp (`c1`, `scan`, `voice`) để dashboard đếm được "liên hệ CSKH trên 1.000 phiên" (guardrail của TN-3).

## 9. Dashboard

Một dashboard, lọc được theo nền tảng, số khách mỗi đơn, nhóm thí nghiệm, cách điền. Người dựng: Data analyst; người dùng chính: PO Flight, trực sự cố.

| Khu | Chỉ số | Event | Cảnh báo tự động |
|---|---|---|---|
| Phễu bước 1 | Vào bước → chạm ô đầu → bấm Tiếp tục → qua → sang Tiện ích; tỷ lệ K1, K2, K3 | `pax_step_viewed`, `pax_field_focus`, `pax_continue_clicked`, `pax_step_completed` | Chỉ số chính giảm > 3 điểm % so với 7 ngày trước `ASSUMPTION` |
| Sau bước 1 | Giữ chỗ thành công theo nguyên nhân lỗi; vé xuất | `booking_hold_result`, `ticket_issued` | Theo điều kiện chặn của file `22`, `32` |
| Chất lượng dữ liệu | % họ lặp, % số giấy tờ sai định dạng, % trường bị sửa sau khi AI điền, theo cách điền | `pax_rule_shown`, `pax_field_confirmed`, `pax_field_edited` | % trường bị sửa vượt ngưỡng của từng nhánh |
| Quy tắc | Số lần mỗi lỗi, cảnh báo hiện; % người sửa ngày sinh sau cảnh báo lệch | `pax_rule_shown` | — |
| Quét | Tỷ lệ bấm, đồng ý, cấp quyền camera; đọc thành công theo trường hợp A, B và loại ảnh; % đổi khối ở màn soát | `scan_method_chosen`, `scan_consent_result`, `scan_permission_result`, `scan_result`, `scan_review_action` | Một loại ảnh < 60% sau 200 lượt |
| Giọng nói | Phiên bắt đầu, kết thúc; % chuyển sang gõ; số lần hỏi lại mỗi khách; bật Chế độ nghiêm túc | `voice_session_started`, `voice_session_ended`, `voice_field_to_typing`, `voice_reask`, `voice_serious_mode` | Bật nghiêm túc > 20% số phiên của một bộ |
| Sức khoẻ thí nghiệm | SRM (chi-square), event đủ ở mọi nhóm | Mọi event có `variant` | SRM p < 0,001 |
| Vận hành | Lỗi app, độ trễ trợ lý p75, chi phí mỗi lượt đọc ảnh và mỗi phiên nói | Log hạ tầng | p75 > 1,5 giây trong 1 giờ |

Cảnh báo tự động gửi vào kênh trực sự cố của đội Flight.

## 10. Quyền rollback

| Mục | Quy định |
|---|---|
| Ai được tắt cờ | PO Flight; ngoài giờ làm việc, kỹ sư trực sự cố được tắt mà không chờ PO khi điều kiện chặn bật, rồi báo PO trong 1 giờ |
| Ai được bật lại hoặc lên nấc | Chỉ PO Flight, có Head of Product duyệt (mục 6). Bật lại `flag_pax_scan_image` cần thêm pháp chế đồng ý |
| Khi nào tắt | Bất kỳ điều kiện chặn nào ở file `22`, `32` mục 4 bật; sự cố dữ liệu cá nhân thì tắt ngay, không chờ đủ mẫu |
| Tắt cái gì | Nhỏ nhất đủ chặn: cờ con `flag_pax_scan_image` trước `flag_pax_scan`; bộ tính cách sang trung tính trước khi tắt `flag_pax_voice`; tắt `flag_pax_c1` thì tắt luôn quét và giọng nói (GBR-PAX-32) |
| Mục tiêu thời gian | Tắt cờ trong 15 phút kể từ khi cảnh báo bật; người dùng về form trước trong vài phút, không cần phát hành app `ASSUMPTION` |
| Sau khi tắt | Ghi lý do, giờ tắt, số người bị ảnh hưởng; báo kênh nội bộ và CSKH trong 1 giờ; sự cố dữ liệu cá nhân báo pháp chế ngay để xét thông báo cơ quan chuyên trách trong 72 giờ `FACT · Luật 91/2025 Điều 23` |
| Diễn tập | QC thử tắt từng cờ trên môi trường test trước nấc 1 (go/no-go) |

## 11. Go / no-go chung

Trước nấc 1 của mỗi lớp, mỗi dòng có người ký. Danh sách riêng của quét và giọng nói ở file `22`, `32` mục 6.

- [ ] E0 đã đọc theo mục 3.2, không ra FAIL (chỉ cho TN-1). Người xác nhận: Data analyst.
- [ ] Event bắn đúng trên môi trường test; dashboard mục 9 xem được từng nhóm. Người xác nhận: Data analyst.
- [ ] Ngưỡng và ma trận quyết định đã chốt, lưu cùng ngày bật. Người xác nhận: PO Flight.
- [ ] Đã diễn tập tắt cờ theo mục 10. Người xác nhận: QC lead.
- [ ] Kịch bản CSKH mục 8 đã gửi, CSKH có nhãn phiếu theo lớp. Người xác nhận: CSKH lead.
- [ ] FAQ giấy tờ đã sửa. Người xác nhận: CSKH lead.
- [ ] Đội tích hợp hãng xác nhận dữ liệu gửi giữ chỗ không đổi định dạng. Người xác nhận: Đội tích hợp hãng.
- [ ] Mốc tuổi trẻ em, em bé (OQ-PAX-01) và việc bắt buộc số giấy tờ với trẻ em (OQ-PAX-02) đã có câu trả lời. Người xác nhận: PO Flight.

## 12. Rủi ro chính

| Rủi ro | Dấu hiệu sớm | Xử lý |
|---|---|---|
| Phần lớn người rời trước khi chạm ô (CA-PAX-01 sai) | E0 ra FAIL | Mục 3.2 |
| Dời ma sát: qua bước 1 nhiều hơn nhưng lỗi giữ chỗ tăng | Lỗi giữ chỗ nhóm B cao hơn nhóm A | Điều kiện thắng; tắt cờ theo mục 10 |
| Pháp chế chưa đồng ý trường hợp B của quét hoặc chưa phân loại trợ lý | Câu hỏi pháp lý còn mở ngày 22/01/2027 | Ra C1 trước; quét chỉ trường hợp A; trợ lý giữ nấc 0 |
| Ít người dùng hai cách điền | Fake door dưới ngưỡng FAIL | Dừng dựng phần đó (mục 3.1) |
| Không đủ người cho TN-2, TN-3 trong một quý | Cỡ mẫu tính từ số người vào bước 1 mỗi ngày | Báo ITT và CACE; kéo dài theo ma trận; chấp nhận kết quả sau mùa hè |
| CSKH bị hỏi nhiều sau khi bật | Phiếu gắn nhãn tăng gấp đôi tuần trước `ASSUMPTION` | Giữ nấc, sửa câu chữ, bổ sung kịch bản |

## 13. Giới hạn

- Ngày, vai trò, ngưỡng mới (E0, cảnh báo dashboard, thời gian tắt cờ, câu gợi ý lần đầu) là đề xuất `ASSUMPTION`; cần chỉnh theo lịch phát hành, cơ cấu đội và dữ liệu thật của Vexere.
- Ngày kết thúc TN-1, TN-2, TN-3 chưa tính được vì chưa có số người vào bước 1 mỗi ngày.
- Nguồn lực: 69,5 tuần-người cho ba giai đoạn đầu (proposal mục 8.1, file `22` mục 7); phần giọng vùng miền chưa ước lượng.

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-23 | Bản đầu: gom phần chung của file `22`, `32`, proposal mục 7–8; thêm lịch có ngày và người phụ trách, RACI, truyền thông trong app, kịch bản CSKH, dashboard, quyền rollback; chốt ngưỡng E0 | Một launching document cho người đọc bài; tôi chọn ngưỡng E0 ngày 23/12/2026 |
