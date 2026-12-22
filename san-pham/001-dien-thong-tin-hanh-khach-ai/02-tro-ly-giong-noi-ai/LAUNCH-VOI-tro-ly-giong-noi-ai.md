---
title: "Trợ lý giọng nói AI điền thông tin hành khách: kế hoạch ra mắt"
code: VOI
prd: "PRD-VOI-tro-ly-giong-noi-ai.md"
status: draft
version: "1.4"
date_created: 2026-12-19
date_updated: 2026-12-23
---

# Trợ lý giọng nói AI điền thông tin hành khách: kế hoạch ra mắt

> Ngưỡng và ma trận quyết định chốt trước khi chạy. TN-1 (nền C1) và TN-2 (quét giấy tờ) ở `../01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md`; tệp này chỉ trỏ tới, không chép lại. Độ dài 4–6 trang vì TN-3 có ba nhánh và đo cả tính cách của trợ lý.

## 1. Tóm tắt

Tính năng thêm nút "Nói để điền" trên app: trợ lý AI hỏi lần lượt từng hành khách, đọc lại để người dùng xác nhận, đọc tóm tắt cả đoàn rồi sang Tiện ích. Trợ lý có tính cách cấu hình được, mặc định là (a) Tận tình. Thứ tự kiểm theo lộ trình tôi chốt ngày 19/12/2026: ở giai đoạn Now, bộ thử giọng nói 3 miền đo độ đúng tên riêng và dãy 12 chữ số (CA-VOI-02); trong quý MVP, bản nội bộ ở nấc 0, cùng test khả dụng 5–6 người và fake door ở 2–5% người dùng app để kiểm giả định nguy hiểm nhất CA-VOI-01 (G-07); sau quý MVP, TN-3 so ba nhánh: không trợ lý, trợ lý trung tính (c), trợ lý tận tình (a). Ra mắt hết khi ma trận của TN-3 ra PASS và không điều kiện chặn nào bật; bộ tính cách mặc định khi ra 100% chốt theo ma trận thứ hai, đọc sau 90 ngày. Giọng vùng miền cho bộ (b) Vui tính không thuộc MVP và TN-3: người bản xứ duyệt câu (GV-1) và bài chọn giọng (GV-3) làm ở giai đoạn Now, thí nghiệm riêng TN-VM chạy sau TN-3 (mục 3). Mọi số dưới đây là tham số thiết kế thí nghiệm, không phải mục tiêu cam kết.

## 2. Giả định sinh tử

Lấy từ `## Critical Assumptions` của PRD-VOI.

| Mã | Giả định | Loại | Vì sao kiểm trước |
|---|---|---|---|
| CA-VOI-01 ⚑ | Chúng tôi giả định rằng người đặt chịu nói họ tên, ngày sinh, số giấy tờ của mình và người thân với trợ lý AI, và sau lượt đọc lại thì dữ liệu đủ đúng để họ đi hết phiên nói. | Value | Sai thì 22,5 tuần-người của U3 không có người dùng; chưa có số nào về việc người Việt chịu đọc số căn cước thành tiếng `ASSUMPTION · G-03` |
| CA-VOI-02 | Chúng tôi giả định rằng nhận dạng tiếng Việt cho tên riêng và dãy 12 chữ số, sau đánh vần và đọc lại, đạt ngưỡng chốt trước trên bộ thử giọng 3 miền. | Khả thi kỹ thuật | Chưa có số đo tiếng Việt cho tên riêng và dãy số `FACT · VO-03`; lỗi phụ âm vùng n/l, v/d, tr/ch, âm cuối n/ng, c/t `FACT · VO-02` |
| CA-VOI-03 | Chúng tôi giả định rằng người dùng nghe và nhìn lượt đọc lại phát hiện được lỗi nhận dạng, không xác nhận theo thói quen. | Chất lượng dữ liệu | Sai thì lỗi tên đi tới bước giữ chỗ; lỗi còn sót khi nói cao hơn khi gõ `FACT · VO-10` |
| CA-VOI-04 | Chúng tôi giả định rằng trợ lý có tính cách thuộc mức rủi ro mà Vexere đáp ứng được trong quý, và âm thanh chép lời rồi xoá ngay không bị xếp là dữ liệu sinh trắc học. | Pháp lý | Chặn nấc 1; VO-22 và VO-17 là suy luận, chưa có ý kiến pháp chế |
| CA-VOI-05 | Chúng tôi giả định rằng chi phí mô hình mỗi phiên nhỏ so với doanh thu Vexere trên mỗi vé. | Khả thi kinh doanh | Ước lượng 0,1–0,3 USD mỗi phiên 3 phút là suy luận, chưa tính backend, tính từ giá OpenAI, Gemini `ASSUMPTION · VO-08`; chưa có báo giá nhà cung cấp đặt tại Việt Nam (mục 8); doanh thu mỗi vé chưa có |
| CA-VOI-06 | Chúng tôi giả định rằng bộ (a) Tận tình ở mức vừa làm tỷ lệ dùng lại cao hơn bộ (c) Trung tính, mà thời gian hoàn tất bước 1 không dài hơn và liên hệ CSKH không tăng. | Growth | Căn cứ gián tiếp `FACT · VO-31` đo trên tác vụ lập kế hoạch du lịch, không phải điền form, không đo người dùng Việt Nam |

Thí nghiệm người dùng đầu tiên kiểm CA-VOI-01: nếu người đặt không chịu nói thông tin của người thân thành tiếng thì độ đúng nhận dạng và tính cách không còn ý nghĩa. CA-VOI-02 kiểm bằng bộ thử, không cần người dùng thật, nên làm sớm hơn, ở giai đoạn Now. CA-VOI-04 là việc của pháp chế, chạy song song.

## 3. Thí nghiệm

Bốn bước; V1 chạy song song nấc 0. Một bước ra FAIL thì làm theo hành động ở bảng ngưỡng dưới: FAIL của V0 và của test khả dụng V1 vẫn đi tiếp sau khi sửa; FAIL của fake door V1 dừng dựng trợ lý. Giọng vùng miền đi nhánh riêng: GV-1 → GV-4 rồi TN-VM sau TN-3, ở cuối mục này.

| Bước | Kiểm | Phương pháp | Khi nào |
|---|---|---|---|
| V0 | CA-VOI-02 | Bộ thử giọng nói 3 miền Bắc, Trung, Nam: người đọc đọc tên riêng, ngày tháng, dãy 12 chữ số từ thẻ dữ liệu giả; đo độ đúng từng ký tự trước và sau đánh vần, đọc lại; dùng tiếp ở nấc 0 để chốt các ngưỡng độ tin cậy | Now (tới code freeze trước Tết) |
| V1 | CA-VOI-01, CA-VOI-03 | Test khả dụng 5–6 người với `mockup/tro-ly-giong-noi-ai.html`: người tham gia nói thành tiếng như với trợ lý thật, người điều phối chạm câu mô phỏng tương ứng (Wizard of Oz), có cài một lỗi họ NE/LE trong lượt đọc lại; sau phiên hỏi về lần đặt hộ gần nhất: ở đâu, có chịu đọc số căn cước của người thân thành tiếng ở đó không. Fake door: nút "Nói để điền" ở 2–5% người dùng app, trên form hiện tại, bấm thì hiện "Tính năng đang làm" và nút "Nhập tay" (G-07) | Đầu quý MVP, song song E0 và bản nội bộ |
| Nấc 0 | CA-VOI-02, CA-VOI-05 | Bản nội bộ với tài khoản test và bộ thử V0; đo chi phí mỗi phiên, độ trễ | Quý MVP |
| TN-3 | Chỉ số chính; CA-VOI-06 | A/B ba nhánh trên sản phẩm thật, đồng thời là nấc 2 của `flag_pax_voice` | Sau quý MVP, sau khi TN-1 ra PASS |

**Ngưỡng của V0 và V1, chốt trước** (đề xuất `ASSUMPTION`, chốt cùng OQ-VOI-05):

| Bước | PASS | GRAY ZONE | FAIL |
|---|---|---|---|
| V0, tên riêng | ≥ 98% tên đúng từng ký tự sau tối đa một lần đánh vần, ở cả 3 miền | 95% đến dưới 98% ở ít nhất một miền: thêm tên, họ có cặp âm hay nhầm ở miền đó vào `vnNameLexicon`, đo lại một lần; vẫn trong khoảng này thì làm như FAIL | < 95% ở một miền: trường họ tên chuyển sang chạm như Myra 2.0 `FACT · VO-23`, giữ nói cho ngày sinh, giới tính, số giấy tờ |
| V0, dãy 12 chữ số | ≥ 99% dãy đúng sau lượt đọc lại, ở cả 3 miền | 97% đến dưới 99%: đọc lại theo nhóm 3 chữ số chậm hơn, đo lại một lần; vẫn trong khoảng này thì làm như FAIL | < 97%: số giấy tờ chuyển sang gõ, không nói |
| V1, test khả dụng | ≥ 4/6 người tự đi hết phiên cho 4 khách và ≥ 4/6 người phát hiện lỗi cài sẵn | 3/6 ở một trong hai tiêu chí: sửa màn đọc lại, thử lại với 5 người mới | ≤ 2/6 phát hiện lỗi: thêm câu hỏi họ riêng `voice.prompt.confirmSurname` cho mọi tên trước nấc 1 |
| V1, fake door | Tỷ lệ người bấm trên người thấy nút trong 14 ngày ≥ 5%, mức thấp của s_voice `ASSUMPTION · G-03` | 2,5% đến dưới 5%: đổi chữ `voice.hint.start` một lần, chạy lại 14 ngày | < 2,5%: dừng dựng trợ lý ở quý MVP, giữ phương án D của PRD (nhãn ô đúng để micro bàn phím dùng được `FACT · VO-26`) |

Ô GRAY ZONE của V0 đo lại mà vẫn GRAY thì làm như FAIL, cùng luật "lần chạy lại vẫn GRAY" của TN-1. Sau hành động FAIL, V0 được chấm lại chỉ trên các trường còn nói; ra PASS thì nấc 0 được sang nấc 1 (mục 5).

Ngưỡng FAIL của fake door bằng nửa mức thấp của s_voice, theo cùng cách đặt của fake door nút quét ở LAUNCH-SCN. Người thấy fake door không tính vào số của E0 và không được chia vào TN-1. Nhóm thấy fake door nút nói và nhóm thấy fake door nút quét (E1 của LAUNCH-SCN) tách nhau: mỗi người thấy nhiều nhất một nút. Fake door làm một số người bấm rồi phải gõ, nên báo tỷ lệ qua bước 1 của nhóm thấy nút kèm khoảng tin cậy 95%. Nếu cận trên của chênh lệch (nhóm thấy nút trừ nhóm không thấy) thấp hơn −1 điểm % thì tắt fake door sớm `ASSUMPTION`.

**TN-3**

| Mục | Nội dung |
|---|---|
| Phương pháp | A/B ba nhánh trên sản phẩm thật, lớp thứ ba của thí nghiệm tách lớp (G-08): đo phần trợ lý thêm được trên nền C1 |
| Asset | Nút "Nói để điền" ở đầu form và trong mỗi khối; SCR-VOI-02 → SCR-VOI-05 |
| Giả thuyết | Nếu người đặt nói thay cho gõ 19 ô thì tỷ lệ qua bước 1 của nhóm có trợ lý tăng ít nhất δ so với nhóm không có, vì RC-3 |
| Đơn vị chia nhóm | Người dùng (ID đăng nhập, không có thì ID thiết bị); giữ một người ở một nhánh suốt thí nghiệm và suốt cửa sổ 90 ngày của chỉ số dùng lại. Gán nhánh ở lần `pax_step_viewed` đầu tiên; khi người dùng đăng nhập, nối ID thiết bị với ID đăng nhập và giữ nhánh đã gán. Bộ tính cách gán theo cùng đơn vị này (BR-VOI-39, DL-VOI-09 của PRD-VOI) |
| Phạm vi, loại trừ | Người dùng app iOS, Android có C1 (sau TN-1, ngoài holdout của C1); vé nội địa; loại tài khoản nội bộ, bot; người đã dùng trợ lý ở nấc 1 giữ bộ (a) và không vào TN-3; mobile web và desktop không có trợ lý (Out of Scope của PRD-VOI) |
| Nhóm và tỷ lệ | A không trợ lý (nền C1, quét theo trạng thái đang chạy) 50% · B1 trợ lý (c) Trung tính 25% · B2 trợ lý (a) Tận tình 25% |
| Chỉ số chính H1 (ITT) | Tỷ lệ qua bước 1: người dùng có `pax_step_completed` / người dùng có `pax_step_viewed`, cửa sổ 24 giờ; so A với B1 + B2 gộp, tính trên mọi người được chia, kể cả không bấm nút |
| Chỉ số phụ H2, quyết định bộ tính cách | Tỷ lệ dùng lại trong 90 ngày: người dùng có `voice_session_started` ở một đơn sau (`bookingAttemptId` khác đơn của phiên đầu) / người dùng có `voice_session_started` lần đầu; so B2 với B1 |
| Guardrail | (1) Tỷ lệ vé xuất không giảm quá δ_vx; (2) lỗi giữ chỗ do tên theo nguồn của tên; (3) % trường bị sửa sau khi nói; (4) thời gian hoàn tất bước 1 của B2 so với B1; (5) liên hệ CSKH về trợ lý trên 1.000 phiên; (6) chi phí mô hình mỗi phiên |
| Không kém hơn | Vé xuất: biên δ_vx = 1 điểm % `ASSUMPTION`, như TN-1. Lỗi giữ chỗ do tên: nhóm B1 + B2 không cao hơn nhóm A quá biên ε = 0,5 điểm % (ITT, như TN-1) `ASSUMPTION`; phép so hành khách có tên điền bằng giọng nói với hành khách gõ tay chịu thiên lệch tự chọn, nên không dùng để kết luận về trợ lý, chỉ để phát hiện vấn đề dữ liệu, như điều kiện chặn ở mục 4. Thời gian hoàn tất: trung vị của B2 không dài hơn B1 quá 10%, cùng số khách mỗi đơn `ASSUMPTION`. CSKH: liên hệ về trợ lý trên 1.000 phiên của B2 không cao hơn B1 quá 50% `ASSUMPTION` |
| MDE, cỡ mẫu | Bảng dưới |
| Thời gian | H1: chạy tới khi đủ cỡ mẫu và tối thiểu 2 tuần trọn; không chạy trong 2 tuần quanh Tết. H2: đọc sau 90 ngày kể từ người cuối cùng vào thí nghiệm |
| Kiểm tra sức khỏe | SRM bằng chi-square với tỷ lệ 50 · 25 · 25, kiểm riêng cho khách đã đăng nhập và khách chưa đăng nhập; event đủ ở cả ba nhánh; tỷ lệ bấm nút ở B1 và B2 phải như nhau (tính cách chỉ lộ ra sau khi bấm, nên lệch là lỗi chia nhóm); so tuần 1 với tuần 2 để thấy hiệu ứng mới lạ |
| Nhóm con định trước | Số khách mỗi đơn (1, 2–3, từ 4); có trẻ em hoặc em bé; iOS, Android; giọng nữ, giọng nam (`voiceGender`); khách mới, khách cũ |

**Vì sao ba nhánh lồng nhau.** H1 trả lời "bật trợ lý cho mọi người thì bước 1 tăng bao nhiêu", là số dùng cho quyết định ra mắt; gộp B1 và B2 thành một nhóm 50% cho phép so A với B bằng một phép so, không cần hiệu chỉnh. H2 so hai tính cách trên người đã bấm nút: nút giống hệt ở B1 và B2, nên người bấm ở hai nhánh tương đương nhau, và phép so không lệch dù chỉ tính trên người bấm. Mẫu số của H2 là người bắt đầu phiên, không phải người hoàn tất, vì tỷ lệ hoàn tất có thể khác giữa hai bộ. Hai giả thuyết kiểm theo thứ bậc: H2 chỉ được kiểm khi H1 ra PASS, mỗi giả thuyết ở α = 0,05 (H1 chia α này cho hai lần đọc, mục 4), nên xác suất báo nhầm của cả họ giả thuyết vẫn giữ ở 0,05. Nếu thay vào đó so riêng từng nhánh trợ lý với A (ba nhánh bằng nhau, hiệu chỉnh Bonferroni cho 2 phép so), tổng cỡ mẫu tăng khoảng 1,8 lần: 1,5 lần vì ba nhánh thay hai, nhân 1,2 lần vì α giảm còn 0,025.

**MDE minh hoạ cho H1** `ASSUMPTION · G-03`: p = 50% (con số của đề `FACT · ĐỀ`, dùng làm minh hoạ vì baseline sau C1 chưa có), α = 0,05, power 80%, n ≈ 16 · p(1 − p) / δ² = 4 / δ² mỗi nhóm. Hiệu ứng chung bị pha loãng: chỉ người bấm nút nhận tác động, nên δ_ITT = s_voice × Δ_u, với Δ_u là mức tăng ở người dùng trợ lý. Ví dụ Δ_u = 10 điểm %:

| s_voice (G-03) | δ_ITT (điểm %) | n mỗi nhóm A, B (ước lượng) | Người mỗi nhánh B1, B2 | Người bắt đầu phiên mỗi nhánh | δ_r phát hiện được cho H2 |
|---|---|---|---|---|---|
| 5% | 0,5 | 160.000 | 80.000 | 4.000 | ≈ 3,2 điểm |
| 10% | 1 | 40.000 | 20.000 | 2.000 | ≈ 4,5 điểm |
| 20% | 2 | 10.000 | 5.000 | 1.000 | ≈ 6,3 điểm |

Cột cuối tính bằng cùng công thức với p_r = 50%, trường hợp phương sai lớn nhất vì chưa có baseline dùng lại. Thời gian chạy H1 = 2n chia số người dùng app vào bước 1 mỗi ngày; Vexere chưa cho số này, nên chưa tính được số ngày. Ở s_voice thấp nhất (5%) và Δ_u = 10 điểm, H1 cần 320.000 người dùng app: có thể không đủ trong một quý. Nếu Δ_u chỉ 5 điểm thì cần khoảng 1.280.000 người.

Vì vậy TN-3 báo hai số cho H1. ITT là số dùng cho quyết định. CACE (Complier Average Causal Effect) = ITT chia tỷ lệ người bấm nút ở nhóm B; nhóm A không có nút nên không có người dùng trợ lý ở A. CACE ước lượng tác động trên người thật sự nói, chỉ để giải thích, không dùng để quyết định.

Biên vé xuất δ_vx cần cùng cỡ mẫu như ở LAUNCH-SCN: phép kiểm không kém hơn với biên 1 điểm % cần khoảng 20.000 đến 31.000 người mỗi nhóm khi tỷ lệ vé xuất từ 20% đến 50% (chênh lệch thật bằng 0, α một phía 0,05, power 80%) `ASSUMPTION`. Ở s_voice 20% (10.000 người mỗi nhóm), power của phép kiểm này chỉ khoảng 0,41 đến 0,55. TN-3 chạy tới khi đủ số lớn hơn trong hai phép kiểm, như TN-1.

**Chồng với TN-2.** TN-2 (quét) và TN-3 cùng chạy sau quý MVP. Nếu hệ thống thí nghiệm của Vexere cho phép hai lần chia ngẫu nhiên độc lập, TN-3 chia độc lập với TN-2 và báo tương tác quét × trợ lý như một nhóm con định trước; nếu không, TN-3 chạy sau khi TN-2 xong `ASSUMPTION`.

**Giọng vùng miền.** Tôi quyết định cách sau, vì đây là cách vui nhất trong các ràng buộc đã đặt: bộ (b) Vui tính, người dùng tự chọn giọng vùng do người bản xứ đọc. Vùng nào được làm chưa chọn: GV-3 quyết, kết hợp số khách theo vùng khi có. Mỗi vùng có giọng nam và nữ, nút nghe thử một câu mẫu, nhãn chỉ ghi vùng. MVP và TN-3 không đổi. Bộ (b) không thuộc TN-3 nên chưa có số đo nào. Mọi ngưỡng dưới đây là đề xuất `ASSUMPTION`, chốt trước khi chạy.

| Bước | Cách làm | Ngưỡng | Khi nào |
|---|---|---|---|
| GV-1 Người bản xứ duyệt câu | Mỗi câu vùng do 2 người bản xứ duyệt độc lập; bất đồng thì người thứ ba am hiểu phương ngữ quyết; thêm 1 người vùng khác soát từ dễ hiểu lầm | Câu bị cả hai người bác, hoặc sửa một lần vẫn không đạt, thì bỏ | Now |
| GV-3 Bài chọn giọng | Người dùng, có cả người trên 55 tuổi, nghe câu mẫu các giọng, chọn giọng muốn dùng và nói lý do | Tỷ lệ chọn giọng vùng chốt trước, đề xuất dùng cùng mốc 10% và 5% với Cửa 1 của TN-VM | Now |
| GV-2 Bài nghe đọc lại | Người nghe ở 3 miền vừa nghe vừa nhìn lượt đọc lại tên riêng, ngày sinh, dãy 12 chữ số từ thẻ dữ liệu giả của V0; so từng giọng vùng với giọng mặc định trên cùng nhóm người nghe | Độ đúng của giọng vùng không thấp hơn giọng mặc định quá 1 điểm %. FAIL ở một vùng thì lượt đọc lại của vùng đó dùng giọng mặc định | Trước TN-VM |
| GV-4 Rà thương hiệu, pháp chế (G-09) | Duyệt câu, giọng, biểu tượng; hạng tuổi; văn bản đồng ý của người cho giọng; nhãn âm thanh do AI tạo | Có văn bản đồng ý; không phải đổi hạng tuổi. G-09 từ chối thì dừng | Trước TN-VM |

**TN-VM**

| Mục | Nội dung |
|---|---|
| Phương pháp | A/B hai nhánh trên bộ (b), sau TN-3: chia ngẫu nhiên 50 · 50 người dùng mở phiên trợ lý, giọng mặc định · có chỗ chọn giọng vùng (các vùng GV-3 chọn) |
| Chỉ số chính (ITT) | Chưa quyết, cần PO chọn (OQ-VOI-21 của PRD-VOI): (a) tỷ lệ qua bước 1 của mọi người được chia, như TN-3; (b) tỷ lệ dùng lại trợ lý; (c) chỉ số khác. Kiểu kiểm định (không kém hơn hay hơn hẳn) và biên chốt cùng lựa chọn, trước khi chạy |
| Chỉ số phụ | Tỷ lệ qua bước 1 và tỷ lệ dùng lại trợ lý ở đơn sau trong 90 ngày (cùng định nghĩa H2), trừ chỉ số được chọn làm chỉ số chính ở OQ-VOI-21; báo ITT và CACE (ITT chia tỷ lệ người chọn giọng vùng, chỉ để giải thích) |
| Cửa 1, 14 ngày | Tỷ lệ chọn giọng vùng trên số người mở bảng chọn giọng: từ 10% thì chạy tiếp; 5% đến dưới 10% thì đổi chữ hoặc vị trí chỗ chọn một lần, chạy lại 14 ngày; dưới 5% thì dừng, giữ giọng mặc định |
| Không kém hơn | Trung vị thời gian hoàn tất bước 1 không dài hơn nhánh giọng mặc định quá 10%, cùng số khách mỗi đơn. % trường bị sửa sau khi nói (định nghĩa ở PRD-VOI `## Success Metrics & Guardrails`) không cao hơn quá 0,5 điểm %. Liên hệ CSKH về trợ lý trên 1.000 phiên không cao hơn quá 50% |
| Theo dõi | Tỷ lệ sai dữ liệu theo giọng (% trường bị sửa, lỗi giữ chỗ do tên); báo cáo xúc phạm; tỷ lệ bật Chế độ nghiêm túc; tỷ lệ chọn rồi đổi về giọng mặc định |
| Nhóm con định trước | Giọng đã chọn; giới của giọng; nhóm tuổi nếu dữ liệu có; số khách mỗi đơn |
| Cỡ mẫu minh hoạ | Tính cho phương án (a) của OQ-VOI-21, cùng công thức với bảng MDE của H1. Hiệu ứng bị pha loãng: δ_ITT = tỷ lệ chọn × Δ_u. Với Δ_u = 5 điểm %: tỷ lệ chọn 20% thì δ_ITT = 1 điểm, cần khoảng 40.000 người bắt đầu phiên mỗi nhánh; tỷ lệ chọn 50% thì 2,5 điểm, khoảng 6.400 người. Với cỡ mẫu như TN-3, tỷ lệ dùng lại chỉ để báo cáo |
| Ma trận quyết định | Sau khi đủ cỡ mẫu và tối thiểu 2 tuần trọn. PASS: chỉ số chính và mọi biên không kém hơn giữ, tỷ lệ chọn rồi đổi về mặc định ≤ 30% → giữ chỗ chọn giọng vùng cho mọi người dùng bộ (b). GRAY ZONE: một biên chưa đủ mẫu để kết luận → chạy thêm tối đa 4 tuần. FAIL: vỡ một biên → bỏ chỗ chọn giọng vùng |
| Điều kiện chặn | Vỡ biên, hoặc có báo cáo xúc phạm vùng miền được xác nhận → dừng và gỡ câu, kể cả khi đã PASS |
| Ứng phó | Tắt chỗ chọn giọng vùng hoặc từng câu bằng cấu hình máy chủ, áp từ phiên kế tiếp như khi đổi bộ tính cách (BR-VOI-57); người quyết là đại diện thương hiệu và pháp chế; theo dõi báo cáo trong app và trên mạng xã hội hằng ngày trong 2 tuần đầu |

## 4. Ma trận quyết định

**H1: có trợ lý so với không có.**

| Kết quả | Khoảng số | Hành động đã cam kết |
|---|---|---|
| PASS | ITT tăng có ý nghĩa (p < 0,0294 ở lần đọc đó) và không điều kiện chặn nào bật | Nấc 3: trợ lý cho 100% người dùng app có C1, holdout 5% không trợ lý trong 4–8 tuần; bắt đầu với bộ (a), đổi theo H2 khi có kết quả |
| GRAY ZONE | ITT không có ý nghĩa, không điều kiện chặn nào bật | Giữ ở nấc 2 thêm tối đa 4 tuần nếu chưa đủ cỡ mẫu; đủ rồi mà vẫn GRAY thì đổi một biến (chỉ giữ nút trong khối, bỏ nút đầu form, hoặc đổi chữ `voice.hint.start`) và chạy lại một lần |
| FAIL | ITT giảm có ý nghĩa, hoặc lần chạy lại vẫn GRAY | Tắt `flag_pax_voice`; không làm trợ lý cho mobile web; không kiểm H2; giữ phương án D (micro bàn phím) |

Ma trận H1 đọc nhiều nhất hai lần: lần một khi đủ cỡ mẫu hoặc hết thời gian dự kiến (mục 3), lần hai sau tối đa 4 tuần chạy thêm ở dòng GRAY ZONE. Cả hai lần dùng ngưỡng p < 0,0294 (ngưỡng Pocock cho hai lần đọc), để xác suất báo nhầm của H1 giữ ở khoảng 0,05.

**H2: bộ (a) Tận tình so với bộ (c) Trung tính**, quyết định `voicePersonaDefault` khi ra 100% (OQ-VOI-08).

| Kết quả | Khoảng số | Hành động đã cam kết |
|---|---|---|
| PASS | Tỷ lệ dùng lại của B2 cao hơn B1 có ý nghĩa; thời gian hoàn tất và CSKH của B2 trong biên | Giữ (a) làm `voicePersonaDefault` |
| GRAY ZONE | Không khác có ý nghĩa; guardrail của B2 trong biên | Không chạy lại vì chu kỳ 90 ngày quá dài. Đề xuất đổi mặc định sang (c), vì câu của (c) ngắn hơn và ít câu phải rà thương hiệu hơn (PRD-VOI, Đánh đổi); (a) giữ trong cấu hình; PO Flight quyết theo OQ-VOI-08 |
| FAIL | Tỷ lệ dùng lại của B2 thấp hơn B1 có ý nghĩa, hoặc B2 vượt biên thời gian hoàn tất | Đổi `voicePersonaDefault` sang (c) trên máy chủ, không cần phát hành app; không thêm bộ tính cách mới tới khi có bằng chứng mới |

**Điều kiện chặn, áp cho mọi nấc và mọi kết quả, chốt trước** (ngưỡng là đề xuất `ASSUMPTION`, bên giao bài chỉnh theo dữ liệu thật):

| Chỉ số | Ngưỡng dừng | Phạm vi dừng |
|---|---|---|
| Lỗi giữ chỗ do tên của hành khách có tên điền bằng giọng nói, trừ của hành khách gõ tay | Đã đủ số hành khách tối thiểu (chốt trước nấc 1), chênh lệch quan sát > ε = 0,5 điểm % và cận dưới khoảng tin cậy 95% của chênh lệch lớn hơn 0 | Cả tính năng: về nấc trước |
| % trường bị sửa sau khi nói | Cao hơn mức đo trong 7 ngày đầu của nấc 1 quá 5 điểm % trong 7 ngày; áp từ ngày thứ 8 của nấc 1 | Cả tính năng: về nấc trước |
| Tỷ lệ vé xuất | Đã đủ số người dùng tối thiểu (chốt trước nấc 1), mức giảm quan sát so với nhóm không trợ lý lớn hơn δ_vx và cận dưới khoảng tin cậy 95% của mức giảm lớn hơn 0 | Cả tính năng |
| Thời gian hoàn tất của B2 so với B1 | Sau 2 tuần trọn, đã đủ số đơn tối thiểu mỗi nhánh (chốt trước nấc 1), trung vị của B2 dài hơn B1 quá 10% và cận dưới khoảng tin cậy 95% của chênh lệch (B2 trừ B1) lớn hơn 0 | Nhánh (a): chuyển người của B2 sang (c), ghi H2 là FAIL |
| Người dùng nhầm trợ lý là người, tiếp viên hay nhân viên hãng (BR-VOI-40, BR-VOI-58) | Một trường hợp CSKH xác nhận: rà câu `voice.prompt.isAi`, `voice.prompt.intro` của bộ đó trong 24 giờ; trường hợp thứ hai | Bộ tính cách đó: chuyển sang (c) |
| Chi phí mô hình mỗi phiên | Vượt điều kiện chi phí ở mục 7 (r × v nhỏ hơn chi phí chia số người qua bước 1 thêm được) trong 7 ngày; OQ-VOI-04 | Giữ nấc hiện tại, không mở rộng |
| Sự cố dữ liệu cá nhân: âm thanh còn lại sau khi nhận dạng trả kết quả (GBR-PAX-28) hoặc chữ chép còn lại sau phiên, gửi tới máy chủ ngoài Việt Nam | Một lần | Tắt `flag_pax_voice` ngay; báo pháp chế để xét việc thông báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân chậm nhất 72 giờ kể từ khi phát hiện `FACT · Luật 91/2025 Điều 23` |

**Ngưỡng rà bộ câu**, không dừng thí nghiệm (hai chỉ số Theo dõi của PRD-VOI): tỷ lệ bật Chế độ nghiêm túc > 20% số phiên của một bộ thì rà bộ câu đó; tỷ lệ bỏ phiên trong 10 giây sau câu trêu cao hơn gấp đôi tỷ lệ bỏ phiên sau câu lỗi của bộ (c) thì hạ `teaseLevel` của bộ đó về 0 `ASSUMPTION`. Mỗi lần đổi bộ câu giữa thí nghiệm được ghi ngày, và H2 báo riêng trước và sau ngày đổi.

## 5. Ra mắt theo nấc

| Nấc | Tỷ lệ | Thời gian tối thiểu | Điều kiện sang nấc sau | Điều kiện quay lại |
|---|---|---|---|---|
| 0 | Nội bộ, tài khoản test; bộ thử V0 | 4 tuần, trong quý MVP | Hết lỗi chặn; event đúng; V0 ra PASS, kể cả PASS khi chấm lại sau hành động FAIL (mục 3); chốt `voiceNameConfidence`, `voiceFieldConfidence`, `voiceSentenceConfidence`, `voiceSilenceTimeoutSec`, `voiceNetworkTimeoutSec`; PO đặt `voicePausedTimeoutMin` (OQ-VOI-11); đo chi phí mỗi phiên; độ trễ p75 ≤ 1,5 giây; mục 6 đủ | Lỗi chặn |
| 1 | 5% người dùng app có C1, bộ (a) | 14 ngày | Không điều kiện chặn nào bật; CSKH không báo tăng câu hỏi về trợ lý | Điều kiện chặn bật; lỗi app tăng; CSKH báo tăng |
| 2 | TN-3: người dùng app có C1, chia 50 · 25 · 25; người đã dùng trợ lý ở nấc 1 giữ bộ (a), không vào TN-3 | Theo cỡ mẫu, tối thiểu 2 tuần trọn | Ma trận H1 ra PASS | FAIL hoặc điều kiện chặn |
| 3 | 100% người dùng app có C1, holdout 5% | 4–8 tuần | Hiệu ứng giữ được qua thời gian; H2 có kết quả thì đổi `voicePersonaDefault` theo ma trận H2 | Hiệu ứng mất dần |

**Cờ và cấu hình.** `flag_pax_voice` bật tắt cả tính năng; nút chỉ hiện khi `flag_pax_c1` cũng bật (GBR-PAX-32). Tính cách đổi bằng `voicePersonaDefault` trên máy chủ, áp từ phiên kế tiếp, không cần phát hành app (BR-VOI-39, BR-VOI-57); trong TN-3, nhánh của người dùng ghi đè giá trị mặc định và giữ nguyên tới hết cửa sổ 90 ngày, kể cả khi đã sang nấc 3. PO Flight là người được bật tắt; tắt cờ là quay về form C1 trong vài phút `ASSUMPTION`. Nếu tới nấc 1 pháp chế đã phân loại xong trợ lý chạy bộ (c) và bộ này đã có hồ sơ, thông báo theo mức được xếp, nhưng chưa có ý kiến về bộ (a), (b) (OQ-VOI-02), thì nấc 1 chạy bộ (c) và TN-3 thành hai nhánh: không trợ lý, (c). Bộ (c) chưa được phân loại thì giữ nấc 0 theo mục 6, vì luật buộc tự phân loại trước khi đưa vào sử dụng `FACT · Luật 134/2025 Điều 10 khoản 1`.

## 6. Go / no-go

Trước nấc 1, mỗi dòng có người xác nhận:

- [ ] PRD-VOI đạt audit, hoặc có lý do chấp nhận. Người xác nhận: PO Flight.
- [ ] Event ở `## Analytics Events` của PRD-VOI bắn đúng trên môi trường test, không chứa họ tên, ngày sinh, số giấy tờ, chữ chép (GBR-PAX-30); dashboard xem được theo nhánh, `personaId`, `voiceGender`. Người xác nhận: data analyst.
- [ ] Ngưỡng ở mục 3, mục 4 đã chốt, lưu cùng ngày bật nấc 1. Người xác nhận: PO Flight.
- [ ] Đã thử tắt `flag_pax_voice` và đổi `voicePersonaDefault` trên môi trường test. Người xác nhận: QC.
- [ ] Pháp chế xác nhận: Luật Bảo vệ dữ liệu cá nhân 91/2025 và NĐ 356/2025 (căn cứ xử lý, văn bản đồng ý `consentTextVersion.voice`; màn đồng ý đã đủ nội dung hai văn bản này đòi chưa, gồm bên kiểm soát dữ liệu, quyền của người dùng, cách rút đồng ý, và có cần nói trợ lý có thể nghe nhầm không, OQ-VOI-22; âm thanh dùng để chép lời có bị xếp là dữ liệu sinh trắc học không, OQ-VOI-03, hồ sơ đánh giá tác động); Luật 134/2025 Điều 11 và NĐ 142/2026 Điều 17 (báo người dùng đang nói với AI, dấu hiệu âm thanh do AI tạo, OQ-VOI-01); Vexere là nhà cung cấp hay bên triển khai (Luật 134/2025 Điều 3 khoản 4, Điều 10 khoản 2); mức rủi ro của trợ lý có tính cách, hồ sơ phân loại và thông báo nếu vào mức trung bình (OQ-VOI-02; VO-22 là suy luận của người phân tích). Người xác nhận: pháp chế.
- [ ] Nhà cung cấp nhận dạng, đọc giọng nói và mô hình ngôn ngữ đặt tại Việt Nam (OQ-VOI-04), có giọng nữ, giọng nam, giọng biểu cảm; thoả thuận xử lý dữ liệu: không lưu âm thanh, không lưu chữ chép, không dùng để huấn luyện, tắt nhận diện người nói; mã hoá khi lưu và khi truyền, phân quyền truy cập chặt (NĐ 356/2025 Điều 12 khoản 4); thoả thuận cung cấp thông tin kỹ thuật phục vụ minh bạch, giải trình (NĐ 142/2026 Điều 16 khoản 6). Người xác nhận: PO Flight, pháp chế, đội hạ tầng.
- [ ] V0 ra PASS, kể cả PASS khi chấm lại sau hành động FAIL (mục 3), và ngưỡng độ đúng đã chốt (OQ-VOI-05). Người xác nhận: QC.
- [ ] Bộ câu của (a), (b), (c) qua rà giọng văn thương hiệu Vexere và pháp chế, có ngày duyệt; QC rà theo AC-VOI-66 và thử chặn lưu bộ chưa duyệt theo AC-VOI-87, AC-VOI-90; đã chốt ai nhập ngày duyệt (BR-VOI-41, BR-VOI-59, OQ-VOI-09, OQ-VOI-14). Người xác nhận: thương hiệu, pháp chế.
- [ ] Thương hiệu Vexere đồng ý dùng mascot làm hình của trợ lý; đã có bộ nét mặt và chuyển động cho app iOS, Android, gồm bản đứng yên khi máy bật giảm chuyển động (OQ-VOI-23, DL-VOI-14 của PRD-VOI).
- [ ] Đội tích hợp hãng xác nhận dữ liệu gửi giữ chỗ không đổi định dạng. Người xác nhận: đội tích hợp.
- [ ] CSKH có kịch bản trả lời: trợ lý có phải người thật không; âm thanh đi đâu, có lưu không; khách phàn nàn câu trêu thì chỉ cách bật Chế độ nghiêm túc; nghe sai tên thì sửa ở đâu; vì sao không còn hộp xác nhận cuối bước 1 (OQ-VOI-07). Người xác nhận: trưởng nhóm CSKH.
- [ ] Công cụ CSKH có nhãn "trợ lý AI" để đếm guardrail liên hệ CSKH theo `personaId`. Người xác nhận: trưởng nhóm CSKH, data analyst.

## 7. Sau ra mắt

**North Star (đề xuất):** số vé xuất thành công mỗi tuần, chung với nhóm tính năng. Chỉ số theo dõi: chỉ số chính và guardrail ở mục 3; chỉ số đầu vào của PRD-VOI (tỷ lệ bấm "Nói để điền", tỷ lệ phiên hoàn tất theo tính cách, % phiên chuyển sang gõ, số lần hỏi lại mỗi hành khách). Thời gian ở lại app ngoài bước 1 chỉ để theo dõi, không làm mục tiêu.

**Dự toán tác động** theo 1.000 người vào bước 1. Mọi tham số là giả định minh hoạ `ASSUMPTION · G-03`, trừ baseline.

| Tham số | Thấp | Giữa | Cao | Nguồn / nhãn |
|---|---|---|---|---|
| Người vào bước 1 | 1.000 | 1.000 | 1.000 | Đơn vị tính |
| s_mob: tỷ lệ dùng app hoặc mobile web | 60% | 75% | 90% | ASSUMPTION · G-03; trợ lý chỉ có trên app nên đây là cận trên |
| s_voice: trong số đó, tỷ lệ chọn nói | 5% | 10% | 20% | ASSUMPTION · G-03 |
| Reach: người dùng trợ lý | 30 | 75 | 180 | Tính từ hai dòng trên; khớp Reach của RICE U3 |
| Δ_u: mức tăng tỷ lệ qua bước 1 ở người dùng trợ lý | 5 điểm | 10 điểm | 15 điểm | ASSUMPTION |
| **Thêm người qua bước 1** | **1,5** | **7,5** | **27** | Reach × Δ_u |
| Chi phí mô hình, 0,1–0,3 USD mỗi phiên | 3–9 USD | 7,5–22,5 USD | 18–54 USD | ASSUMPTION · VO-08 là suy luận, tính từ giá OpenAI, Gemini, chưa tính backend; chưa có báo giá nhà cung cấp đặt tại Việt Nam; một phiên mỗi người dùng |
| Tỷ lệ từ Tiện ích tới vé xuất | r | r | r | Chưa có số; Vexere cung cấp |
| Doanh thu Vexere mỗi đơn | v | v | v | Chưa có số; Vexere cung cấp |

Tác động mỗi tháng = (số người vào bước 1 mỗi tháng / 1.000) × thêm người qua bước 1 × r × v. Điều kiện để chi phí mô hình không lớn hơn phần thu thêm: r × v ≥ chi phí chia thêm người qua bước 1, tức r × v phải đạt ít nhất 2–6 USD ở mức thấp, 1–3 USD ở mức giữa, 0,7–2 USD ở mức cao; vì r nhỏ hơn 1 nên doanh thu mỗi đơn v phải cao hơn các mức này. Chưa có r và v nên bài không đưa ra số tiền; hai số này cùng chi phí đo ở nấc 0 trả lời CA-VOI-05.

**Nguồn lực và lịch** (lộ trình G-06, tôi chốt ngày 19/12/2026; tuần-người, `ASSUMPTION · G-04`):

| Giai đoạn | Dev | QC | Khác | Việc của tính năng con này |
|---|---|---|---|---|
| Now (tới code freeze trước Tết) | 10,5 | 3,5 | 6 | V0: thu bộ thử giọng 3 miền với dữ liệu giả; chọn nhà cung cấp đặt tại Việt Nam; pháp chế bắt đầu rà Luật 134/2025, NĐ 142/2026, Luật 91/2025, NĐ 356/2025; viết bản nháp bộ câu (a), (b), (c); GV-1 người bản xứ duyệt câu vùng, GV-3 bài chọn giọng |
| Quý MVP (khoảng 02 → 04/2027) | 29,5 | 8 | 7 | Dựng trợ lý; nấc 0 bản nội bộ; V1 test khả dụng và fake door đầu quý; rà thương hiệu bộ câu; chốt ngưỡng độ tin cậy |
| Sau MVP (khoảng 05 → 07/2027) | 3,5 | 1,5 | 0 | Nấc 1; TN-3 (nấc 2); nấc 3, holdout; bắt đầu đếm 90 ngày cho H2 (H2 đọc sau khung này, 90 ngày kể từ người cuối cùng vào TN-3, mục 3); GV-2, GV-4 rồi TN-VM sau TN-3 |
| **Tổng nhóm tính năng** | **43,5** | **13** | **13** | **69,5** |

Phần của U3 trong tổng: 22,5 tuần-người (Dev 13,5 · QC 4,5 · Khác 4,5), độ tin cậy của ước lượng thấp. RICE của U3 là 0,2 / 0,5 / 1,2; của gói C1 + U2 + U3 (Effort 51,5) là 2,5 / 3,9 / 5,3 (ước lượng của tôi). Trợ lý ra người dùng sau quý MVP; đội nhỏ hơn thì trợ lý lùi trước, C1 và quét giữ nguyên. Tôi quyết định thêm GV-1, GV-3 vào giai đoạn Now của lộ trình; công sức của GV-1 → GV-4 và TN-VM chưa ước lượng, không nằm trong 69,5 tuần-người.

**Ai làm gì**

| Việc | Người làm | Người duyệt | Được hỏi ý kiến | Được báo |
|---|---|---|---|---|
| Chốt ngưỡng mục 3, mục 4 | PO Flight | Head of Product | Data analyst, QC | Đội app, CSKH |
| Viết và rà bộ câu tính cách | Người viết nội dung | Thương hiệu, pháp chế | PO Flight | CSKH |
| Duyệt câu vùng (GV-1), bài chọn giọng (GV-3) | Người viết nội dung, nghiên cứu người dùng | Thương hiệu | Người bản xứ, PO Flight | Pháp chế |
| Chạy V0 (bộ thử) | QC | PO Flight | Đội app, nhà cung cấp | Head of Product |
| Bật nấc 0 → 1 | PO Flight | Head of Product | Pháp chế, đội app | CSKH, đội tích hợp |
| Đọc kết quả TN-3 (H1, H2) và TN-VM | Data analyst | PO Flight | QC | Head of Product |
| Đổi `voicePersonaDefault` | PO Flight | Head of Product | Thương hiệu, data analyst | CSKH |
| Quyết định ra mắt hết | PO Flight | Head of Product | Data analyst, pháp chế | Toàn đội Flight, CSKH |

**Thông báo**

| Ai | Biết gì | Khi nào |
|---|---|---|
| CSKH | Có trợ lý AI trên app; âm thanh không lưu; nghe sai thì sửa ở lượt đọc lại hoặc ở form; cách bật Chế độ nghiêm túc; kịch bản trả lời | 1 tuần trước nấc 1; mỗi lần đổi bộ câu |
| Đội tích hợp hãng | Dữ liệu gửi giữ chỗ không đổi định dạng; theo dõi lỗi giữ chỗ do tên theo `originalSource` | Trước nấc 1 |
| Pháp chế | Ngày bật từng nấc, bộ tính cách đang chạy, số phiên mỗi tuần | Mỗi lần đổi nấc hoặc đổi bộ |
| Thương hiệu | Bộ câu đang chạy, tỷ lệ bật Chế độ nghiêm túc theo bộ | Mỗi lần đổi bộ câu; hằng tháng |
| Đội vận hành, trực sự cố | Điều kiện chặn và cách tắt cờ | Trước nấc 1 |

**Rủi ro.** Ba rủi ro đã có ngưỡng và hành động ở mục 3, mục 4 không nhắc lại ở đây: nghe sai tên, dãy số theo miền (ma trận V0); người dùng nhầm trợ lý là người; dời ma sát sang bước giữ chỗ (điều kiện chặn).

| Rủi ro | Dấu hiệu sớm | Xử lý |
|---|---|---|
| Người đặt không chịu nói số giấy tờ của người thân thành tiếng (CA-VOI-01 sai) | Fake door < 2,5%; ở test khả dụng, người tham gia ngại nói ở nơi công cộng | Dừng dựng trợ lý; giữ phương án D |
| Người dùng xác nhận lượt đọc lại theo thói quen (CA-VOI-03) | % trường bị sửa thấp mà lỗi giữ chỗ do tên của nhóm giọng nói cao | Thêm câu hỏi họ riêng cho mọi tên; điều kiện chặn |
| Câu trêu nhắm nhầm người dùng khi máy chép thiếu số (OQ-VOI-10) | Tỷ lệ bỏ phiên sau câu trêu cao; CSKH nhận phàn nàn | Bỏ VR-PAX-07 khỏi `voiceTeaseRules`; hạ `teaseLevel` về 0 |
| Pháp chế xếp trợ lý có tính cách vào mức cần hồ sơ dài (VO-22) | OQ-VOI-02 còn mở cuối Now | Bộ (c) đã được phân loại, đủ hồ sơ theo mức được xếp: nấc 1 chạy bộ (c), TN-3 hai nhánh. Chưa có thì giữ nấc 0 |
| Chi phí hoặc độ trễ cao hơn dự kiến (CA-VOI-05) | Đo ở nấc 0: chi phí mỗi phiên, p75 > 1,5 giây | Giới hạn thời lượng phiên; đổi nhà cung cấp; mô hình nhỏ hơn cho tác tử |
| Hiệu ứng mới lạ của tính cách | B2 tốt ở tuần 1, giảm ở tuần 2 | H2 đọc trên 90 ngày, không đọc trên tuần đầu |
| Câu hoặc giọng vùng miền bị coi là xúc phạm | Báo cáo trong app hoặc trên mạng xã hội trong 2 tuần đầu của TN-VM | Gỡ câu hoặc tắt chỗ chọn giọng vùng bằng cấu hình máy chủ; điều kiện chặn của TN-VM |

## 8. Giới hạn của bài

- **Số ước lượng:** MDE, cỡ mẫu, s_mob, s_voice, Δ_u, chi phí mỗi phiên, Effort, RICE, ngưỡng của V0, V1, GV-1 → GV-4, TN-VM và mọi ngưỡng ở mục 4. Bài take-home không chạy được thí nghiệm nào; prototype chạy theo kịch bản, không đo được độ đúng nhận dạng.
- **Ngưỡng cần bên giao bài chỉnh theo dữ liệu thật:** δ_vx, ε, biên thời gian hoàn tất 10%, ngưỡng % trường bị sửa, ngưỡng độ đúng của V0, ngưỡng fake door, ngưỡng rà bộ câu, biên chỉ số chính và các mốc tỷ lệ chọn của TN-VM.
- **Vai trò ở bảng Ai làm gì** (PO Flight, Head of Product, data analyst, người viết nội dung, thương hiệu, pháp chế, đội tích hợp) là đề xuất; cơ cấu đội Vexere chưa biết `ASSUMPTION`.
- **Dữ liệu cần lấy để chốt:** số người dùng app vào bước 1 mỗi ngày; tỷ lệ app trong mọi kênh; tỷ lệ lỗi giữ chỗ do tên hiện tại; tỷ lệ từ Tiện ích tới vé xuất; doanh thu Vexere mỗi đơn; báo giá nhà cung cấp giọng nói đặt tại Việt Nam; hệ thống thí nghiệm có chạy được hai lần chia ngẫu nhiên độc lập không.
- **Điểm chưa chốt, chốt trước khi chạy bước liên quan:** hành động khi test khả dụng V1 có ≤ 2/6 người tự đi hết phiên, và ngưỡng của lần thử lại với 5 người mới ở dòng GRAY ZONE của V1; hành động khi TN-VM vẫn GRAY ZONE sau 4 tuần chạy thêm, và ngưỡng cho hai lần đọc của TN-VM, chốt cùng OQ-VOI-21; số hành khách, người dùng, đơn tối thiểu của các điều kiện chặn so bằng khoảng tin cậy ở mục 4, chốt trước nấc 1.

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 0.1 | 2026-12-19 | Bản nháp đầu: V0, V1, nấc 0, TN-3 ba nhánh lồng nhau (H1 ITT, H2 tính cách), hai ma trận quyết định, điều kiện chặn, nấc 0 → 3, lộ trình đã chốt | Đi cùng PRD-VOI 1.0; tính cách và lộ trình theo quyết định của tôi ngày 19/12/2026 |
| 1.2 | 2026-12-20 | Đồng bộ số phiên bản với PRD-VOI 1.2. Thêm giọng vùng miền: K1 → K4 và TN-VM sau TN-3, K1, K3 ở giai đoạn Now; H1 là chỉ số chính, H2 là chỉ số phụ; điều kiện chặn chi phí trỏ tới mục 7; nấc 0 chốt `voicePausedTimeoutMin`; go/no-go thêm nhãn "trợ lý AI" trên công cụ CSKH; theo dõi lỗi giữ chỗ theo `originalSource` | Quyết định của tôi về giọng vùng miền (19/12/2026); audit độc lập PRD-VOI 1.1 (AF-05, AF-06, AF-12); quyết định của tôi ngày 20/12/2026 |
| 1.2.1 | 2026-12-20 | Giọng vùng miền: bỏ chỗ ghi cứng giọng Bắc, Nam, vùng do K3 chọn; chỉ số chính của TN-VM dẫn quyết định giọng vùng miền | Audit nhanh bản 1.2 (N5): bản 1.2 lệch quyết định giọng vùng miền |
| 1.3 | 2026-12-20 | Đồng bộ số phiên bản với PRD-VOI 1.3. Đơn vị chia nhóm của TN-3 ghi căn cứ và ghi bộ tính cách gán theo cùng đơn vị (BR-VOI-39); go/no-go thêm thử chặn lưu bộ câu chưa duyệt (AC-VOI-87) | Audit nhanh bản 1.2 (m8, N7); quyết định của tôi ngày 20/12/2026 |
| 1.3.1 | 2026-12-20 | Đồng bộ số phiên bản với PRD-VOI 1.3.1. Chỉ số chính của TN-VM ghi là đề xuất, bỏ chỗ gán cho quyết định giọng vùng miền điều quyết định đó không nói (N5-r); go/no-go thêm AC-VOI-90 và OQ-VOI-14 | Audit nhanh bản 1.3 (mã); quyết định của tôi ngày 20/12/2026 |
| 1.3.2 | 2026-12-20 | Đánh số lại liền: BR-VOI-45 → BR-VOI-66 thành BR-VOI-44 → BR-VOI-65. Các hàng lịch sử ở trên giữ số cũ | Quy chuẩn QS-TRC-01 (đánh số liền trước lần nộp đầu); quyết định của tôi ngày 20/12/2026 |
| 1.3.4 | 2026-12-20 | Chỉ số chính của TN-VM thành câu hỏi mở OQ-VOI-21 của PRD-VOI, bỏ nhãn ASSUMPTION "đề xuất"; chỉ số phụ và cỡ mẫu minh hoạ ghi theo lựa chọn đó. Biên không kém hơn dùng đúng tên "% trường bị sửa sau khi nói" và trỏ định nghĩa ở PRD-VOI (mi-e). H1 bỏ gạch dài | Audit nhanh bản 1.3.3 (mi-e, câu hỏi về TN-VM); quyết định của tôi ngày 20/12/2026 |
| 1.3.5 | 2026-12-21 | Đồng bộ số phiên bản với bộ tài liệu 1.3.5. Sửa lần 2 trước khi nộp: fake door nút nói chạy trên form hiện tại, song song E0, người thấy nút không vào E0 và TN-1, tắt sớm theo khoảng tin cậy; mục 3 ghi hành động khi một bước ra FAIL thay cho thứ tự cứng; V0 có luật cho lần đo lại vẫn GRAY và chấm lại sau FAIL, ô GRAY của tên thêm tên, họ vào `vnNameLexicon`; CA-VOI-01 bỏ mã không tra được, CA-VOI-02 thêm lỗi âm cuối n/ng, c/t; TN-3 chạy sau khi TN-1 ra PASS, giữ nhánh khi đăng nhập, không nhận người đã dùng trợ lý ở nấc 1, lỗi giữ chỗ do tên so theo ITT, thêm cỡ mẫu cho biên vé xuất, H1 dùng ngưỡng Pocock cho hai lần đọc; điều kiện chặn so bằng khoảng tin cậy, mốc % trường bị sửa lấy từ 7 ngày đầu của nấc 1, sự cố dữ liệu cá nhân báo pháp chế xét mốc 72 giờ; nấc 1 chạy bộ (c) chỉ khi bộ này đã được phân loại; go/no-go thêm vai của Vexere theo Luật 134/2025, mã hoá, thoả thuận thông tin kỹ thuật, nội dung màn đồng ý (OQ-VOI-22); chi phí mỗi phiên ghi nguồn giá và vế chưa tính backend; điều kiện hoà vốn viết theo r × v; bước giọng vùng đổi từ K1 → K4 thành GV-1 → GV-4, bỏ chữ cái phương án cũ; mục 8 thêm điểm chưa chốt | Rà soát trước khi nộp |
| 1.3.6 | 2026-12-23 | Bỏ mã quyết định, câu hỏi và bước làm bài không tra được trong bộ nộp; lý do lựa chọn viết lại thành câu của tác giả. Không đổi quy tắc. | Bản nộp cho PO dễ đọc hơn |
| 1.4 | 2026-12-23 | Đồng bộ với PRD-VOI 1.4: điều kiện go/no-go của nấc 1 thêm mục thương hiệu duyệt mascot và bộ chuyển động (OQ-VOI-23) | SCR-VOI-03 đổi sang kiểu cuộc gọi có mascot, quyết định của tôi ngày 23/12/2026 |
