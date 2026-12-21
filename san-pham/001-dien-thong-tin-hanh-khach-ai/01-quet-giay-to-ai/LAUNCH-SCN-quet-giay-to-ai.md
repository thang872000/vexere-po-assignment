---
title: "Quét giấy tờ bằng AI, xử lý trong nước: kế hoạch ra mắt"
code: SCN
prd: "PRD-SCN-quet-giay-to-ai.md"
status: draft
version: "1.3.5"
date_created: 2026-12-19
date_updated: 2026-12-21
---

# Quét giấy tờ bằng AI, xử lý trong nước: kế hoạch ra mắt

> Chuẩn ở `_quy-chuan/san-pham/06-launching-document.md`. Ngưỡng và ma trận quyết định chốt trước khi chạy. Tệp này chứa cả TN-1 (nền C1) theo overview, mục `## Success Metrics & Guardrails`, vì quét chỉ chạy trên nền. Độ dài 4–6 trang (hai thí nghiệm, một tính năng có hai trường hợp).

## 1. Tóm tắt

Nhóm tính năng thêm nền C1 (form biết từng khối là ai, kiểm ngay tại ô) rồi thêm nút "Quét giấy tờ" với hai trường hợp: A đọc mã QR trên thẻ ngay trên điện thoại, B gửi một ảnh cho tác tử AI đặt tại Việt Nam. Thứ tự kiểm: 4 tuần đo baseline và micro-funnel (CA-PAX-01), rồi TN-1 so form hiện tại với nền C1; song song là test khả dụng 5–6 người và fake door cho nút quét (CA-SCN-01, G-07); quét lên nấc 0, rồi lên nấc 1 trong quý MVP khi TN-1 ra PASS và pháp chế đồng ý, rồi TN-2 đo phần quét thêm được trên nền C1. Ra mắt hết chỉ khi ma trận quyết định ra PASS và không điều kiện chặn nào bật. Mọi số dưới đây là tham số thiết kế thí nghiệm, không phải mục tiêu cam kết (Q-D4).

## 2. Giả định sinh tử

| Mã | Giả định | Loại | Vì sao kiểm trước |
|---|---|---|---|
| CA-PAX-01 ⚑ nền | Chúng tôi giả định rằng một phần đáng kể người rời bước 1 rời trong lúc điền đơn nhiều khách hoặc sau hộp lệch, lỗi đỏ, không phải trước khi chạm ô nào. | Value | Sai thì cả nhóm tính năng không có lý do; kiểm rẻ nhất bằng event trong 4 tuần baseline, chưa cần dựng gì |
| CA-SCN-01 ⚑ | Chúng tôi giả định rằng lúc điền bước 1, người đặt có trong tay thẻ của người đi cùng hoặc một ảnh có thông tin của họ, và chọn quét thay vì gõ. | Demand | Sai thì cả hai trường hợp không có người dùng, 19 tuần-người của U2 mất; hiện không có số nào (P7 § 5.1: s_scan "không tìm thấy số liệu") |
| CA-SCN-05 | Chúng tôi giả định rằng ảnh giấy tờ và ghi chú thường có định dạng cố định, dễ nhận biết, nên tác tử đọc đúng đủ để màn soát chỉ phải sửa ít trường (M2-8). | Khả thi kỹ thuật | Quyết định trường hợp B có qua nấc 0 không; mô hình đọc ảnh có thể bịa `FACT · OC-17` |
| CA-SCN-04 | Chúng tôi giả định rằng pháp chế chấp nhận A và B, gồm ảnh chọn từ thư viện có ô xác nhận đồng ý. | Pháp lý | Chặn nấc 1; ảnh thẻ là dữ liệu nhạy cảm `FACT · OC-18` |

Thí nghiệm đầu tiên của tính năng con kiểm CA-SCN-01, vì nó là giả định ít bằng chứng nhất mà nếu sai thì không còn gì để đo. CA-SCN-05 kiểm bằng bộ ảnh thử ở nấc 0, không cần người dùng thật.

## 3. Thí nghiệm

Bốn bước; E1 chạy song song E0. Một bước ra FAIL thì làm theo hành động ở ngưỡng của bước đó: ngưỡng E1 ở ngay dưới bảng, ma trận của TN-1 và TN-2 ở mục 4. E0 ra FAIL thì không chạy TN-1; ngưỡng số của E0 chưa chốt (mục 8). E1 ra FAIL không chặn TN-1.

| Bước | Kiểm | Phương pháp | Khi nào |
|---|---|---|---|
| E0 | CA-PAX-01 | Event micro-funnel bước 1 (ô đầu tiên chạm, hộp lệch, lỗi giữ chỗ) trên form hiện tại | 4 tuần baseline đầu quý MVP |
| E1 | CA-SCN-01, CA-SCN-06 | Test khả dụng 5–6 người với `mockup/quet-giay-to-ai.html` trên điện thoại, dùng thẻ và ảnh giả của prototype, kèm câu hỏi về lần đặt hộ gần nhất: lúc đó người đặt có thẻ hay ảnh của người đi cùng trong tay không; fake door: nút "Quét giấy tờ" ở 5% người dùng app, bấm thì hiện "Tính năng đang làm" và nút "Nhập tay" (G-07) | Song song E0 |
| TN-1 | CA-PAX-02 | A/B: form hiện tại so với nền C1 | Sau E0 |
| TN-2 | CA-SCN-01, phần quét thêm được | A/B trong nhóm có C1: có nút quét so với không có | Sau khi quét qua nấc 1, sau quý MVP |

**Ngưỡng của E1, chốt trước** (đề xuất `ASSUMPTION`; test khả dụng theo cùng cấu trúc với V1 ở LAUNCH-VOI mục 3):

| Bước | PASS | GRAY ZONE | FAIL |
|---|---|---|---|
| E1, test khả dụng | ≥ 4/6 người tự đi hết luồng A và luồng B, và ≥ 4/6 người xử lý đúng một trường gắn cờ mà không cần người dẫn chỉ | 3/6 ở một trong hai tiêu chí: sửa luồng hoặc màn soát theo lỗi gặp, thử lại với 5 người mới | ≤ 2/6 ở một tiêu chí: phần chưa đạt không lên nấc 1 tới khi làm lại và thử lại đạt (chỉ luồng B chưa đạt thì nấc 1 chạy với `flag_pax_scan_image` tắt) |
| E1, fake door | Tỷ lệ người bấm nút trên người thấy nút trong 14 ngày ≥ 10%, mức thấp của s_scan `ASSUMPTION · P7 § 5.1` | 5% đến dưới 10%: đổi chữ của nút một lần, chạy lại 14 ngày | < 5%: dừng dựng trường hợp B, giữ trường hợp A ở nấc 0 và xem lại sau 4 tuần baseline |

Người thấy fake door không tính vào số của E0 và không được chia vào TN-1; nhóm thấy fake door nút quét và nhóm thấy fake door nút nói (LAUNCH-VOI mục 3) tách nhau. Fake door làm một số người bấm rồi phải gõ, nên báo tỷ lệ qua bước 1 của nhóm thấy nút kèm khoảng tin cậy 95%. Nếu cận trên của chênh lệch (nhóm thấy nút trừ nhóm không thấy) thấp hơn −1 điểm % thì tắt fake door sớm `ASSUMPTION`.

**TN-1 và TN-2**

| Mục | TN-1 (nền C1) | TN-2 (quét trên nền C1) |
|---|---|---|
| Phương pháp | A/B trên sản phẩm thật | A/B trên sản phẩm thật, cùng là nấc 2 của `flag_pax_scan` |
| Asset | Form bước 1 theo SCR-PAX-01 | Nút "Quét giấy tờ" trong mỗi khối, SCR-SCN-02 → SCR-SCN-07 |
| Giả thuyết | Nếu form cho biết mỗi khối là ai và kiểm tại ô thì tỷ lệ qua bước 1 tăng từ 50% ít nhất δ, vì RC-1, RC-2 | Nếu người đặt quét thay vì gõ thì tỷ lệ qua bước 1 của nhóm có nút tăng ít nhất δ so với nhóm chỉ có C1, vì RC-3 |
| Đơn vị chia nhóm | Người dùng (ID đăng nhập, không có thì ID thiết bị); giữ một người ở một nhóm suốt thí nghiệm. Gán nhóm ở lần `pax_step_viewed` đầu tiên; khi người dùng đăng nhập, nối ID thiết bị với ID đăng nhập và giữ nhóm đã gán. Người chuyển qua lại web và app được báo riêng (kế hoạch đã duyệt, KE-HOACH-PHAN-TICH § 7.6) | Như TN-1 |
| Phạm vi, loại trừ | Mọi kênh, vé nội địa; loại tài khoản nội bộ, bot và người đã thấy fake door nút quét hoặc nút nói (E1, V1) | Chỉ người dùng app thuộc `scanEnabledPlatforms`, trong nhóm có C1; loại desktop và mobile web (DL-SCN-05) |
| Nhóm và tỷ lệ | A form hiện tại 50% · B C1 50% | A C1 không có nút quét 50% · B C1 có nút quét 50% |
| Chỉ số chính | Tỷ lệ qua bước 1: người dùng có `pax_step_completed` / người dùng có `pax_step_viewed`, cửa sổ 24 giờ, ITT | Như TN-1, ITT trên mọi người dùng được chia, kể cả không bấm quét; kèm CACE (mục dưới) |
| Guardrail | (1) Tỷ lệ vé xuất không giảm quá δ_vx; (2) chỉ số độ chính xác (b), (c) của overview không tăng; (3) tỷ lệ lỗi giữ chỗ, chỉ số (a) của overview, không tăng quá biên ở dòng dưới, tách theo nguyên nhân (Q-D7) | Ba điều kiện của TN-1, thêm: lỗi giữ chỗ của hành khách điền bằng quét so với gõ; % trường bị sửa hoặc bỏ sau quét; tỷ lệ đọc thành công theo `method`, `docType` |
| Không kém hơn | Vé xuất: biên δ_vx = 1 điểm % `ASSUMPTION`; lỗi giữ chỗ: nhóm B không cao hơn nhóm A quá 0,5 điểm % `ASSUMPTION`; (b), (c): biên bằng 0, vì điều kiện là không tăng | Lỗi giữ chỗ: nhóm B không cao hơn nhóm A quá 0,5 điểm % (ITT, như TN-1) `ASSUMPTION`. Phép so hành khách quét với gõ chỉ để phát hiện vấn đề dữ liệu (PRD-SCN `## Success Metrics & Guardrails`) |
| MDE, cỡ mẫu | Bảng MDE dưới đây | Bảng pha loãng dưới đây |
| Thời gian | Chạy tới khi đủ cỡ mẫu và tối thiểu 2 tuần trọn; không chạy trong 2 tuần quanh Tết | Như TN-1; báo cả tuần 1 và tuần 2 để thấy hiệu ứng mới lạ của nút quét |
| Kiểm tra sức khỏe | SRM bằng chi-square, kiểm cả riêng cho khách đã đăng nhập và khách chưa đăng nhập; event đủ ở hai nhóm; so tuần 1 với tuần 2 | Như TN-1, thêm: tỷ lệ `scan_result` của nhánh B không có `scan_image_submitted` trước đó (event lệch) |
| Nhóm con định trước | Nền tảng; số khách mỗi đơn (1, 2–3, từ 4); có trẻ em hoặc em bé | Như TN-1, thêm: báo riêng nhánh A và nhánh B theo `scan_method_chosen` |

**MDE minh hoạ** `ASSUMPTION · Q-F6`: p = 50% (con số của đề `FACT · ĐỀ`), α = 0,05, power 80%, n ≈ 16 · p(1 − p) / δ² = 4 / δ².

| δ (điểm %) | n mỗi nhóm (ước lượng) |
|---|---|
| 2 | 10.000 |
| 3 | 4.400 |
| 5 | 1.600 |

Phép kiểm không kém hơn cho vé xuất với biên 1 điểm % cần khoảng 20.000 đến 31.000 người mỗi nhóm khi tỷ lệ vé xuất từ 20% đến 50% (chênh lệch thật bằng 0, α một phía 0,05, power 80%) `ASSUMPTION · Q-F6`, nhiều hơn mọi dòng của bảng trên. TN-1 chạy tới khi đủ số lớn hơn trong hai phép kiểm.

Thời gian chạy = 2n chia số người vào bước 1 mỗi ngày; Vexere chưa cho số này, nên chưa tính được số ngày.

**Pha loãng ở TN-2.** Chỉ số chính tính trên mọi người dùng được chia, nhưng chỉ người bấm quét mới nhận tác động. Hiệu ứng chung = tỷ lệ dùng × mức tăng ở người dùng; n ≈ 16 · p(1 − p) / δ². Baseline của TN-2 là nhóm A của TN-2 (người dùng app có C1, không có nút quét), không phải E0 vì E0 đo form chưa có C1. Trước khi chạy TN-2, p lấy từ tỷ lệ của nhóm B trong TN-1, tính riêng trên người dùng app; bảng dưới tạm dùng p = 50%, tức p(1 − p) = 0,25.

| Tỷ lệ dùng × mức tăng ở người dùng `ASSUMPTION` | Hiệu ứng chung (điểm %) | n mỗi nhóm (ước lượng) |
|---|---|---|
| 10% × 5 điểm | 0,5 | ≈160.000 |
| 20% × 10 điểm | 2 | 10.000 |
| 30% × 15 điểm | 4,5 | ≈2.000 |

Hệ quả: ở mức thấp, TN-2 không đủ người để đọc ITT trong một quý. Vì vậy TN-2 báo hai số. ITT trả lời "bật nút quét cho mọi người thì bước 1 tăng bao nhiêu", là số dùng cho quyết định ra mắt. CACE (Complier Average Causal Effect: hiệu ứng ITT chia tỷ lệ người bấm quét ở nhóm B, vì nhóm A không có nút) ước lượng tác động trên người thật sự quét, chỉ để giải thích, không dùng để quyết định. Nhánh A và nhánh B được báo riêng theo cách vào (`scan_method_chosen`), không chia nhóm riêng, vì thêm một nhóm cỡ n làm tổng số người cần có tăng 1,5 lần.

## 4. Ma trận quyết định

**TN-1 (nền C1).** Điều kiện thắng theo Q-D7: chỉ số chính tăng có ý nghĩa thống kê và đủ ba điều kiện của dòng Guardrail. Mỗi điều kiện đọc trên chênh lệch B − A, với biên ở dòng Không kém hơn (mục 3), và có ba trạng thái:

- **Đủ:** kiểm định không kém hơn đạt. Với vé xuất, cận dưới của khoảng tin cậy một phía 95% của B − A lớn hơn −δ_vx; với lỗi giữ chỗ và (b), (c), cận trên nhỏ hơn biên.
- **Vỡ:** ước lượng điểm của B − A vượt biên theo hướng xấu.
- **Ở giữa:** chưa đủ, cũng chưa vỡ.

| Kết quả | Khoảng số | Hành động đã cam kết |
|---|---|---|
| PASS | Chỉ số chính tăng có ý nghĩa (p < 0,05) và cả ba điều kiện đủ | Bật C1 cho 100%, giữ holdout 5%; cho phép quét lên nấc 1 |
| GRAY ZONE | Không điều kiện nào vỡ, và chỉ số chính không có ý nghĩa, hoặc tăng có ý nghĩa mà có điều kiện ở giữa | Đổi một biến (chữ của dòng tuổi tính vào ngày bay, hoặc thời điểm hiện cảnh báo mềm), chạy lại một lần |
| FAIL | Chỉ số chính giảm có ý nghĩa; hoặc một trong ba điều kiện vỡ, dù chỉ số chính tăng hay không; hoặc lần chạy lại vẫn GRAY | Tắt `flag_pax_c1`; quét không lên nấc 1 vì cần nền (GBR-PAX-32); quay lại P6 với số micro-funnel; đọc điều kiện vỡ theo nguyên nhân (Q-D7) trước khi sửa thiết kế |

**TN-2 (quét).** Ma trận đọc tối đa hai lần: dòng GRAY ZONE cho chạy thêm tối đa 4 tuần rồi đọc lại. Ở mỗi lần đọc, "có ý nghĩa" là p < 0,0294, ngưỡng Pocock cho hai lần đọc để tổng α vẫn là 0,05.

| Kết quả | Khoảng số | Hành động đã cam kết |
|---|---|---|
| PASS | ITT tăng có ý nghĩa (p < 0,0294), ba điều kiện của TN-1 đều Đủ và mọi điều kiện chặn dưới đây đều không bật | Nấc 3: 100% người dùng app có C1, holdout 5% trong 4–8 tuần; mở `scanEnabledPlatforms` cho mobile web |
| GRAY ZONE | ITT không có ý nghĩa, hoặc ITT có ý nghĩa mà có điều kiện của TN-1 ở giữa; không điều kiện nào vỡ, không điều kiện chặn nào bật | Giữ ở 50% thêm tối đa 4 tuần nếu cỡ mẫu chưa đủ, rồi đọc lần hai; lần đọc cuối vẫn GRAY thì giữ trường hợp A, tắt trường hợp B bằng `flag_pax_scan_image` |
| FAIL | ITT giảm có ý nghĩa, hoặc một điều kiện của TN-1 vỡ | Tắt `flag_pax_scan`; không làm tiếp quét trên mobile web; không mở thêm loại ảnh |

**Điều kiện chặn, áp cho mọi nấc và mọi kết quả, chốt trước** (ngưỡng là đề xuất `ASSUMPTION`, bên giao bài chỉnh theo dữ liệu thật):

| Chỉ số | Ngưỡng dừng | Phạm vi dừng |
|---|---|---|
| Lỗi giữ chỗ của hành khách điền bằng quét, trừ của hành khách gõ tay (cách xếp hành khách có trường khác nguồn chờ OQ-SCN-08 của PRD-SCN) | Đã có số hành khách tối thiểu chốt trước nấc 1, chênh lệch quan sát > 0,5 điểm % và cận dưới khoảng tin cậy 95% của chênh lệch > 0 | Cả tính năng |
| % trường bị sửa hoặc bỏ sau quét, theo `method` (định nghĩa ở PRD-SCN `## Success Metrics & Guardrails`) | Nhánh A > 5%; nhánh B > 20% trong 7 ngày | Nhánh vượt ngưỡng |
| Tỷ lệ đọc thành công theo `docType` | Một loại ảnh < 60% sau 200 lượt | Loại ảnh đó: tác tử trả `scan.error.blurry` cho loại đó, chờ bộ quy tắc mới (câu báo cho người dùng: OQ-SCN-14) |
| Tỷ lệ vé xuất | Đã có số người dùng tối thiểu chốt trước nấc 1, mức giảm quan sát so với nhóm đối chứng > δ_vx và cận dưới khoảng tin cậy 95% của mức giảm > 0 | Cả tính năng |
| Sự cố dữ liệu cá nhân (ảnh hoặc chữ đọc được còn trên máy chủ, gửi tới máy chủ ngoài `approvedProcessingHosts`) | Một lần | Tắt `flag_pax_scan_image` ngay; báo pháp chế để xét việc thông báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân chậm nhất 72 giờ kể từ khi phát hiện `FACT · Luật 91/2025 Điều 23` |

## 5. Ra mắt theo nấc

| Nấc | Tỷ lệ | Thời gian tối thiểu | Điều kiện sang nấc sau | Điều kiện quay lại |
|---|---|---|---|---|
| 0 | Nội bộ, tài khoản test; bộ ảnh thử giả theo loại ảnh | 2 tuần | Hết lỗi chặn; event đúng; chốt `scanAiBlankBelow`, `scanAiConfirmBelow` (OQ-SCN-04); đo tỷ lệ trường sai mà không gắn cờ theo `docType` trên bộ ảnh thử, ngưỡng chốt cùng `scanAiConfirmBelow` (PRD-SCN `## Success Metrics & Guardrails`); đo chi phí mỗi lượt đọc ảnh; tỷ lệ đọc thành công mỗi loại ảnh ≥ 60% | Lỗi chặn |
| 1 | 5–10% người dùng app trong nhóm có C1, bật sau khi TN-1 ra PASS để không lẫn vào TN-1 | 14 ngày | Không điều kiện chặn nào bật; CSKH không báo tăng câu hỏi về ảnh | Điều kiện chặn bật; lỗi app tăng; CSKH báo tăng |
| 2 | 50% người dùng app có C1, đồng thời là TN-2 | Theo cỡ mẫu, tối thiểu 2 tuần trọn | Ma trận TN-2 ra PASS | FAIL hoặc điều kiện chặn |
| 3 | 100% người dùng app có C1, holdout 5% | 4–8 tuần | Hiệu ứng giữ được qua thời gian | Hiệu ứng mất dần |

**Cờ.** `flag_pax_scan` bật tắt cả tính năng; cờ con `flag_pax_scan_image` bật tắt trường hợp B. Cờ con tồn tại vì rủi ro pháp lý của B (ảnh gửi lên máy chủ, ảnh chọn từ thư viện có thông tin người khác, OQ-SCN-02) khác hẳn A (giải mã trên máy, không gửi ảnh): pháp chế có thể đồng ý A trước. Khi pháp chế chưa có ý kiến về B, nấc 1 chạy với cờ con tắt; nút quét mở thẳng camera (BR-SCN-02). PO Flight là người được bật tắt; tắt cờ là quay về form C1 trong vài phút, không cần phát hành bản app mới `ASSUMPTION`. Quét chỉ bật khi `flag_pax_c1` bật (GBR-PAX-32).

## 6. Go / no-go

Trước nấc 1, mỗi dòng có người xác nhận:

- [ ] PRD-SCN đạt audit, hoặc có lý do chấp nhận. Người xác nhận: PO Flight.
- [ ] Event của PRD-SCN mục `## Analytics Events` bắn đúng trên môi trường test; dashboard xem được nhánh A, nhánh B, theo `docType`. Người xác nhận: data analyst.
- [ ] Ngưỡng ở mục 4 đã chốt, lưu cùng ngày bật nấc 1. Người xác nhận: PO Flight.
- [ ] Đã thử tắt `flag_pax_scan` và `flag_pax_scan_image` trên môi trường test. Người xác nhận: QC.
- [ ] Pháp chế xác nhận theo Luật Bảo vệ dữ liệu cá nhân 91/2025 và NĐ 356/2025: căn cứ xử lý, văn bản đồng ý bản A và bản B, màn đồng ý có đủ nội dung Luật 91/2025 đòi (bên kiểm soát dữ liệu, quyền của người dùng, cách rút đồng ý), cách lấy đồng ý của người có thông tin trong ảnh chọn từ thư viện, cách lấy đồng ý thay trẻ em trong ảnh giấy khai sinh và thẻ của trẻ, không lưu ảnh, hồ sơ đánh giá tác động (OQ-SCN-02). Người xác nhận: pháp chế.
- [ ] Nhà cung cấp tác tử đọc ảnh đặt tại Việt Nam có thoả thuận xử lý dữ liệu: không lưu ảnh, không lưu chữ đọc được, không dùng để huấn luyện (OQ-SCN-03); ảnh được mã hoá khi truyền từ app tới tác tử (NĐ 356/2025 Điều 7 khoản 2). Người xác nhận: PO Flight, pháp chế, đội hạ tầng.
- [ ] Thử thẻ thật hai mẫu trên danh sách máy thử (có ít nhất một máy Android cấu hình thấp) và chốt `scanQrFormats` (OQ-SCN-01). Người xác nhận: đội app.
- [ ] Quy tắc tách họ BR-SCN-23 đã chạy trên tên đã xuất vé (CA-SCN-03). Người xác nhận: đội nội dung, data analyst.
- [ ] Đội tích hợp hãng xác nhận dữ liệu gửi giữ chỗ không đổi định dạng. Người xác nhận: đội tích hợp.
- [ ] CSKH có kịch bản trả lời: ảnh đi đâu, có lưu không, quét sai thì làm gì, ai trả phí sửa tên (OQ-SCN-05). Người xác nhận: trưởng nhóm CSKH.

## 7. Sau ra mắt

**North Star (đề xuất):** số vé xuất thành công mỗi tuần. Chỉ số theo dõi: chỉ số chính, guardrail và hai chỉ số đầu vào của PRD-SCN (tỷ lệ bấm quét, tỷ lệ đọc thành công theo loại ảnh).

**Dự toán tác động** theo 1.000 người vào bước 1. Mọi tham số là giả định minh hoạ `ASSUMPTION · G-03, Q-F6`, trừ baseline.

| Tham số | Thấp | Giữa | Cao | Nguồn / nhãn |
|---|---|---|---|---|
| Người vào bước 1 | 1.000 | 1.000 | 1.000 | Đơn vị tính |
| s_mob: tỷ lệ dùng app hoặc mobile web | 60% | 75% | 90% | ASSUMPTION · G-03 |
| s_scan: trong số đó, tỷ lệ chọn quét | 10% | 20% | 30% | ASSUMPTION · P7 § 5.1 |
| Reach: người quét | 60 | 150 | 270 | Tính từ hai dòng trên |
| Mức tăng tỷ lệ qua bước 1 ở người quét | 5 điểm | 10 điểm | 15 điểm | ASSUMPTION |
| **Thêm người qua bước 1** | **3** | **15** | **40,5** | Reach × mức tăng |
| Tỷ lệ từ Tiện ích tới vé xuất | r | r | r | Chưa có số; Vexere cung cấp |
| Doanh thu mỗi đơn | v | v | v | Chưa có số; Vexere cung cấp |

Tác động mỗi tháng = (số người vào bước 1 mỗi tháng / 1.000) × thêm người qua bước 1 × r × v. Chưa có số người vào bước, r và v nên bài để dạng công thức, không đưa ra số tiền.

**Nguồn lực và lịch** (lộ trình G-06 đã được duyệt ở M2-12, tuần-người, `ASSUMPTION · G-04`):

| Giai đoạn | Dev | QC | Khác | Việc của tính năng con này |
|---|---|---|---|---|
| Now (tới code freeze trước Tết) | 10,5 | 3,5 | 6 | Thử thẻ thật hai mẫu; thu bộ ảnh thử giả theo loại ảnh; pháp chế bắt đầu rà A, B và ảnh từ thư viện; chọn nhà cung cấp tác tử đặt tại Việt Nam |
| Quý MVP (khoảng 02 → 04/2027) | 29,5 | 8 | 7 | 4 tuần baseline (E0); E1; TN-1; dựng quét; nấc 0 rồi nấc 1 khi TN-1 ra PASS và pháp chế đồng ý, B sau cờ con |
| Sau MVP (khoảng 05 → 07/2027) | 3,5 | 1,5 | 0 | Nấc 2 (TN-2), nấc 3, holdout qua mùa hè |
| **Tổng nhóm tính năng** | **43,5** | **13** | **13** | **69,5** |

Phần của U2 trong tổng: 19 tuần-người (Dev 12 · QC 3,5 · Khác 3,5). RICE của U2 là 0,6 / 1,6 / 2,8; của gói C1 + U2 + U3 (Effort 51,5) là 2,5 / 3,9 / 5,3 (P7 § 12.1). Đội nhỏ hơn thì trợ lý giọng nói lùi trước, C1 và quét giữ nguyên.

**Ai làm gì**

| Việc | Người làm | Người duyệt | Được hỏi ý kiến | Được báo |
|---|---|---|---|---|
| Chốt ngưỡng mục 4 | PO Flight | Head of Product | Data analyst, QC | Đội app, CSKH |
| Bật nấc 0 → 1 | PO Flight | Head of Product | Pháp chế, đội app | CSKH, đội tích hợp |
| Đọc kết quả TN-1, TN-2 | Data analyst | PO Flight | QC | Head of Product |
| Bật, tắt `flag_pax_scan_image` | PO Flight | Pháp chế | Đội hạ tầng | CSKH |
| Quyết định ra mắt hết | PO Flight | Head of Product | Data analyst, pháp chế | Toàn đội Flight, CSKH |

**Thông báo**

| Ai | Biết gì | Khi nào |
|---|---|---|
| CSKH | Có nút quét; ảnh không lưu; quét sai sửa ở form trước khi bấm Tiếp tục; kịch bản trả lời | 1 tuần trước nấc 1 |
| Đội tích hợp hãng | Dữ liệu gửi giữ chỗ không đổi định dạng; `booking_hold_result` trả `paxIndex` khi lỗi chỉ ra hành khách, để ghép lỗi giữ chỗ với `originalSource` của `pax_field_confirmed` (OQ-PAX-03) | Trước nấc 1 |
| Pháp chế | Ngày bật từng nấc, ngày bật cờ con, số lượt đọc ảnh mỗi tuần | Mỗi lần đổi nấc |
| Đội vận hành, trực sự cố | Điều kiện chặn và cách tắt cờ | Trước nấc 1 |

**Rủi ro**

| Rủi ro | Dấu hiệu sớm | Xử lý |
|---|---|---|
| Ít người có giấy tờ hay ảnh lúc điền (CA-SCN-01 sai) | Fake door < 5%; ở test khả dụng, người dùng không mang được thẻ của người đi cùng | Dừng dựng B; giữ A ở nấc 0; xem lại sau 4 tuần baseline |
| Pháp chế chưa đồng ý B kịp quý MVP | Câu hỏi OQ-SCN-02 còn mở cuối Now | Nấc 1 chỉ có A (`flag_pax_scan_image` tắt) |
| Tác tử đọc sai hoặc bịa trên ảnh kém | % trường bị bỏ ở nhánh B cao ở nấc 0; tỷ lệ đọc thành công của `note` thấp; tỷ lệ trường sai mà không gắn cờ cao trên bộ ảnh thử | Nâng `scanAiConfirmBelow` để gắn cờ nhiều hơn; tắt loại ảnh đó |
| Tác tử gán nhầm người vào khối | % bản ghi được đổi khối (`move_block`) cao ở nấc 0 | Bắt chọn khối cho từng người thay vì tự gán |
| Dời ma sát: qua bước 1 nhiều hơn nhưng lỗi giữ chỗ tăng | Lỗi giữ chỗ của hành khách quét cao hơn gõ | Điều kiện chặn của lỗi giữ chỗ, có phạm vi cả tính năng: tắt `flag_pax_scan` |
| Chi phí mỗi lượt đọc ảnh cao hơn doanh thu mỗi vé cho phép | Chi phí đo ở nấc 0 | Ưu tiên A khi người dùng cầm thẻ; giới hạn số lượt B mỗi đơn; đổi nhà cung cấp |
| Thẻ trầy, thiếu sáng, máy Android cấu hình thấp không đọc được mã | `scan_code_detected` ít, `scan.camera.noCode` nhiều theo dòng máy | Gợi ý chụp ảnh (B) sau `scanTimeoutSec`; thêm máy vào danh sách thử |

## 8. Giới hạn của bài

- **Số ước lượng:** MDE, cỡ mẫu (kể cả của phép kiểm không kém hơn cho vé xuất), bảng pha loãng, s_mob, s_scan, mức tăng ở người quét, Effort, RICE, ngưỡng dừng ở mục 4, ngưỡng test khả dụng và ngưỡng fake door của E1. Bài take-home không chạy được thí nghiệm nào.
- **Ngưỡng cần bên giao bài chỉnh theo dữ liệu thật:** δ_vx, biên không kém hơn của lỗi giữ chỗ, ngưỡng % trường bị sửa theo nhánh, ngưỡng tỷ lệ đọc thành công, ngưỡng test khả dụng, ngưỡng fake door và điều kiện bảo vệ của fake door.
- **Vai trò ở bảng Ai làm gì** (PO Flight, Head of Product, data analyst, pháp chế, đội tích hợp) là đề xuất; cơ cấu đội Vexere chưa biết `ASSUMPTION`.
- **Dữ liệu cần lấy để chốt:** con số 50% đếm theo người dùng hay phiên (Q-D1); số người vào bước 1 mỗi ngày theo nền tảng; phân bố số khách mỗi đơn; tỷ lệ lỗi giữ chỗ hiện tại theo nguyên nhân; tỷ lệ từ Tiện ích tới vé xuất; doanh thu mỗi đơn; năng lực đội trong quý MVP.
- **Điểm chưa chốt, chốt trước khi chạy bước liên quan:** ngưỡng số của E0 cho kịch bản K1 "phần lớn người rời trước khi chạm ô" (phụ lục bằng chứng discovery, mục 2), chốt trước khi chạy TN-1; ngưỡng test khả dụng của E1 khi chỉ có 5 người, và ngưỡng của lần thử lại với 5 người mới ở dòng GRAY ZONE của E1; số hành khách, người dùng tối thiểu của hai điều kiện chặn so bằng khoảng tin cậy ở mục 4, chốt trước nấc 1; hành động khi TN-2 đọc lần cuối vẫn GRAY ZONE sau khi đã giữ trường hợp A, tắt trường hợp B: lên nấc 3 chỉ với trường hợp A, hay giữ nấc 2.

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-19 | Bản đầu: E0, E1, TN-1, TN-2, ma trận quyết định, điều kiện chặn, nấc 0 → 3 với cờ con, lộ trình đã duyệt | Đi cùng PRD-SCN 1.1; lộ trình theo M2-12 |
| 1.1 | 2026-12-20 | Việc của đội tích hợp hãng: `paxIndex` trong `booking_hold_result` để ghép với `originalSource` | Đi cùng PRD-SCN 1.2 (chỉ số chất lượng dữ liệu dùng `originalSource`, M2-17) |
| 1.3 | 2026-12-20 | Điều kiện chặn "% trường bị sửa hoặc bỏ sau quét" trỏ định nghĩa mới ở PRD-SCN (đếm `pax_field_edited`); mục pha loãng ghi baseline của TN-2 là nhóm A của TN-2 và p lấy từ nhóm B của TN-1 trên người dùng app. Số phiên bản nhảy từ 1.1 lên 1.3 để khớp bộ tài liệu | Audit nhanh bản 1.2 (AF-09, N-14); quyết định M2-18; đi cùng PRD-SCN 1.3 |
| 1.3.1 | 2026-12-20 | Điều kiện chặn lỗi giữ chỗ trỏ OQ-SCN-08; điều kiện chặn "% trường bị sửa hoặc bỏ sau quét" trỏ định nghĩa theo khoá ở PRD-SCN 1.3.1; `title` bỏ gạch dài | Audit nhanh bản 1.3 (N-19 và nhận xét thêm); đi cùng PRD-SCN 1.3.1 |
| 1.3.4 | 2026-12-20 | Điều kiện chặn "% trường bị sửa hoặc bỏ sau quét" chỉ trỏ định nghĩa ở PRD-SCN, bỏ phần chép lại (câu "thay qua `pax.action.replace` không tính" đã thành OQ-PAX-09 của overview) | Audit nhanh bản 1.3.3 (N-25); quyết định M2-21; đi cùng PRD-SCN 1.3.4 |
| 1.3.5 | 2026-12-21 (sửa 2026-12-22: ma trận TN-2 gắn với ba điều kiện của TN-1) | s_scan trỏ đúng nơi đặt số trong P7: ngưỡng fake door của E1 (mục 3) ghi `ASSUMPTION · P7 § 5.1` thay cho G-03, vì G-03 chỉ gồm s_mob và s_voice; CA-SCN-01 (mục 2) và dòng s_scan của bảng dự toán (mục 7) trỏ P7 § 5.1 thay cho P7 § 12. H1 bỏ gạch dài, khớp `title`. Sửa lần 2 trước khi nộp: ma trận TN-1 đọc mỗi điều kiện theo ba trạng thái và có hành động khi một điều kiện vỡ; TN-2 dùng ngưỡng Pocock cho hai lần đọc, lần đọc cuối vẫn GRAY thì giữ trường hợp A; E1 có ba mức cho test khả dụng, người thấy fake door không tính vào E0 và TN-1, thêm điều kiện bảo vệ của fake door; thêm cỡ mẫu của phép kiểm không kém hơn cho vé xuất; TN-2 so lỗi giữ chỗ theo ITT; hai điều kiện chặn lỗi giữ chỗ và vé xuất cần số tối thiểu và khoảng tin cậy; sự cố dữ liệu cá nhân có mốc 72 giờ; nấc 1 bật khi TN-1 ra PASS, nấc 3 là người dùng app có C1; cổng nấc 0 đo tỷ lệ trường sai mà không gắn cờ; go/no-go thêm nội dung màn đồng ý, đồng ý thay trẻ em, mã hoá khi truyền ảnh; bảng rủi ro nâng `scanAiConfirmBelow` thay cho hạ; mục 8 thêm điểm chưa chốt; bỏ mã không tra được trong bộ nộp | Rà soát trước khi nộp (P9) |
