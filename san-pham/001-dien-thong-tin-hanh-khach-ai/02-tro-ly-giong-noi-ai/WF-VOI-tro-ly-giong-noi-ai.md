---
title: "Trợ lý giọng nói AI: luồng và đặc tả màn hình"
code: VOI
prd: "PRD-VOI-tro-ly-giong-noi-ai.md"
status: draft
version: "1.4"
date_created: 2026-12-19
date_updated: 2026-12-23
---

# Trợ lý giọng nói AI: luồng và đặc tả màn hình

> Số hiệu màn mang tiền tố `SCR-VOI`. Rule trích từ `PRD-VOI-tro-ly-giong-noi-ai.md` và `../mod-dien-thong-tin-hanh-khach-ai-overview.md`; file này không đặt rule riêng.

> Chữ giao diện lấy nguyên từ `### i18n` và `### Bộ tính cách mẫu` của PRD-VOI, và `### i18n` của tệp tổng quan. Màn nền SCR-PAX-01 đặc tả ở `../WF-PAX-form-nen.md`; mục 3 dưới đây chỉ ghi phần khác.

> Bộ tính cách vẽ trên mọi màn là bộ mặc định (a) Tận tình, giọng nữ (BR-VOI-39). Hai bộ (b), (c) dùng cùng bố cục, chỉ khác câu của trợ lý và có hay không có công tắc Chế độ nghiêm túc (BR-VOI-45).

## 1. Luồng hiện tại

Hiện tại app chưa có cách điền bằng giọng nói; người dùng gõ cả 19 ô. Đơn mẫu 2 người lớn, 1 trẻ em, 1 em bé trên app iOS, ngày 17/12/2026. Cột cảm xúc là ước lượng của người phân tích `ASSUMPTION`.

| # | Bước | Màn / ảnh | Cảm xúc (–2…+2) | Điểm gãy | Nhãn |
|---|---|---|---|---|---|
| 1 | Vào bước 1, thấy 4 khối "Hành khách N" giống nhau, 19 ô gõ | 5461, 5468 | 0 | Đơn 4 khách có 19 ô gõ, đơn 1 khách có 7 ô | FACT · RA-32, RA-35 |
| 2 | Gõ họ tên khối 1: phần form nhìn thấy còn khoảng 30–33% | 5472 → 5479 | –1 | Không có thanh chuyển ô; phải đóng bàn phím để thấy khối kế | FACT · RA-45 |
| 3 | Gõ ngày sinh: ô không có phím "/" | 5472 → 5479 | –1 | Gõ ngày khó | FACT · RA-43 |
| 4 | Gõ số giấy tờ 12 chữ số cho từng người | 5469 | –1 | Số 11 chữ số không bị báo lỗi | FACT · RA-44 |
| 5 | Gõ lại họ tên người liên hệ dù đã gõ ở khối 1 | 5469 | –1 | Lặp lại thông tin đã có | FACT · RA-37 |
| 6 | Sau Tiện ích, đầu bước 3: tên không hợp lệ | ảnh lúc 12:01:40 | –2 | Chỉ có "Về trang chủ", "Tìm lại vé": gõ lại cả đoàn | FACT · RA-52 |

Micro trên bàn phím của hệ điều hành đã có đọc chính tả tiếng Việt trên iOS 27 `FACT · VO-26`; micro đó điền từng ô một, không biết ô nào thuộc khối nào và không đọc lại. Người làm bài chưa thử micro bàn phím trên form của app `ASSUMPTION`.

## 2. Luồng mới

Một người dùng, app iOS hoặc Android, điện thoại dọc. Lời nói được nhận dạng trên máy chủ đặt tại Việt Nam (GBR-PAX-27); kiểm VR-PAX chạy như khi gõ (GBR-PAX-22).

```mermaid
flowchart TD
  Start([Bắt đầu: chọn chuyến xong, vào bước 1 trên app]) --> V1["SCR-VOI-01: SCR-PAX-01 có nút Nói để điền"]
  V1 -- "Chạm Nói để điền" --> C0{"Thiết bị đã có consentRecord giọng nói?"}
  C0 -- Chưa --> V2["SCR-VOI-02: màn đồng ý, ô chọn"]
  V2 -- "Để sau, tôi sẽ gõ" --> V1
  V2 -- "Chọn ô, Bắt đầu nói" --> M{"Quyền micro?"}
  C0 -- Có --> M
  M -- "Từ chối" --> EM[/"SCR-VOI-01: voice.error.micDenied, Mở Cài đặt hoặc Chuyển sang gõ (BR-VOI-04)"/]
  EM --> P0
  M -- "Cho phép" --> V3["SCR-VOI-03: câu mở đầu, hỏi Hành khách N"]
  V3 --> L["SCR-VOI-03: Đang nghe, người dùng nói tự do"]
  L --> K{"Kết quả nhận dạng"}
  K -- "Nhiều người trong một câu" --> CL[/"voice.prompt.clarify, chưa ghi giá trị nào (BR-VOI-14)"/]
  CL --> L
  K -- "Tên có cặp âm dễ nhầm" --> SP["SCR-VOI-03: hỏi đánh vần (BR-VOI-17)"]
  SP --> L
  K -- "Thiếu giới tính" --> AG["voice.prompt.askGender (BR-VOI-12)"]
  AG --> L
  K -- "Không qua VR-PAX" --> VR{"Lỗi nào?"}
  VR -- "Ngày sinh lệch loại khách, VR-PAX-05" --> AM{"Có khối trống khớp tuổi?"}
  AM -- Có --> AS["Ghi vào khối đó, voice.prompt.assignedTo (BR-VOI-13)"]
  AS --> L
  AM -- Không --> EA[/"Lỗi nghiệp vụ: voice.err.ageMismatch; ô hiện pax.error.ageMismatch và Tìm vé mới (BR-VOI-16)"/]
  EA --> R2
  VR -- "Số giấy tờ không đủ 12 chữ số, VR-PAX-07" --> ED[/"Lỗi nghiệp vụ: câu nhắc nhẹ của bộ (a) khi là lỗi nhập (độ tin cậy từ voiceFieldConfidence trở lên) và còn lượt trêu, voice.err.docDigits trong các trường hợp khác; ô hiện pax.error.docDigits (BR-VOI-15, BR-VOI-42, BR-VOI-44)"/]
  ED --> R2{"Cùng trường đã sai voiceMaxFieldRetries lần?"}
  R2 -- Chưa --> L
  R2 -- Rồi --> TY["SCR-PAX-01: trường đó chuyển sang gõ, bàn phím mở (BR-VOI-23)"]
  TY -- "Gõ xong, chạm Nói tiếp (BR-VOI-51)" --> TQ{"Khối đủ trường, qua VR-PAX?"}
  TQ -- Có --> V4
  TQ -- Chưa --> V3
  K -- "Đủ trường, qua VR-PAX" --> V4["SCR-VOI-04: đọc lại Hành khách N"]
  V4 -- "Đọc xong, nghe: sửa bằng lời, hoặc chạm một dòng (BR-VOI-22, BR-VOI-52)" --> V4
  V4 -- "Đúng rồi, hoặc chạm Xác nhận" --> N{"Còn khối hành khách chưa xác nhận?"}
  N -- Còn --> V3
  N -- Hết --> CT["SCR-VOI-03: khối liên hệ; tên, số điện thoại được đọc lại và sửa được bằng lời; email phải chạm Xác nhận (BR-VOI-24 → BR-VOI-26, BR-VOI-53, BR-VOI-63)"]
  CT -- "Chạm Xác nhận cạnh ô email (BR-VOI-26, BR-VOI-27)" --> V5["SCR-VOI-05: tóm tắt cả đoàn"]
  V5 -- "Chạm thẻ hành khách: khối phải xác nhận lại (BR-VOI-49, BR-VOI-50)" --> V3
  V5 -- "Xác nhận" --> BL{"Còn lỗi chặn hoặc trường chưa xác nhận?"}
  BL -- Còn --> EB[/"voice.prompt.blocked, hỏi lại trường lỗi đầu tiên (BR-VOI-29)"/]
  EB --> V3
  BL -- Không --> End([Hoàn thành: sang Tiện ích với cả đoàn đã được đọc lại và xác nhận])
  V3 -. "Mất mạng quá voiceNetworkTimeoutSec" .-> OF[/"SCR-VOI-03: voice.error.offline; dữ liệu đã ghi giữ nguyên (BR-VOI-33)"/]
  OF -. "Thử lại" .-> V3
  OF -. "Chuyển sang gõ" .-> P0
  V3 -. "Chuyển sang gõ, bất cứ lúc nào" .-> P0["SCR-PAX-01: giữ giá trị đã nói, focus ô trống đầu tiên (BR-VOI-30)"]
  V3 -. "Tạm dừng quá voicePausedTimeoutMin (BR-VOI-56)" .-> P0
  V3 -. "App rời bước 1" .-> LS(["Phiên kết thúc, micro tắt, endedReason = left_step (BR-VOI-55)"])
  P0 --> PAX[["Luồng gõ của WF-PAX-form-nen"]]
```

- [x] Start, End rõ
- [x] ≥1 nhánh
- [x] 2 lỗi nghiệp vụ (ngày sinh lệch loại khách, số giấy tờ không đủ 12 chữ số)
- [x] đường mất mạng
- [x] một người dùng, một thiết bị
- [x] mỗi nút có mã màn
- Hết phiên: bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`. Phiên nói có hai mốc chờ: im lặng (BR-VOI-32) và app ra nền (BR-VOI-35); cả hai đưa phiên về Tạm dừng, dữ liệu giữ nguyên. Phiên ở Tạm dừng quá `voicePausedTimeoutMin` thì kết thúc và màn về SCR-PAX-01 (BR-VOI-56); app rời bước 1 thì phiên kết thúc (BR-VOI-55).
- Tạm dừng (BR-VOI-31), ồn (BR-VOI-34), Chế độ nghiêm túc (BR-VOI-45, BR-VOI-62) và đổi giọng (BR-VOI-47) không đổi nhánh của luồng nên không vẽ; chúng có ở Ma trận trạng thái của SCR-VOI-03.

## 3. Màn hình

### SCR-VOI-01 — Phần thêm trên SCR-PAX-01 khi `flag_pax_voice` bật

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-VOI-01 (phần khác so với SCR-PAX-01 ở `../WF-PAX-form-nen.md`) |
| Thiết bị, hướng | App iOS và Android, điện thoại dọc; mobile web và desktop không có phần này (BR-VOI-01) |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập (Permission Matrix của tệp tổng quan) |
| US liên kết | US-VOI-01, US-VOI-07 |
| Flow | Mục 2, nút `SCR-VOI-01` và `SCR-PAX-01` |
| Phiên bản | v1.3.1 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Khi đặt vé cho cả nhà trên app, người đặt muốn nói thông tin cả đoàn một lần thay vì gõ 19 ô, rồi đi tiếp sang Tiện ích. Bối cảnh: ở nhà hoặc nơi đủ yên để nói thành tiếng `ASSUMPTION · CA-VOI-01`, thông tin của người đi cùng nằm trong trí nhớ hoặc trong ảnh. Tần suất: mỗi đơn tối đa một phiên nói từ đầu, có thể mở lại sau khi chuyển sang gõ.

**3. Bố cục và phân cấp thị giác:** Giữ bố cục SCR-PAX-01. Thêm nút `voice.action.start` rộng hết chiều ngang, ngay dưới dòng `pax.hint.ageRule` và trên khối Hành khách 1, kèm dòng `voice.hint.start` bên dưới; đây là điểm nhìn đầu tiên của form. Trong hàng nút cách điền (E4) của mỗi khối có nút cùng chữ, cỡ nhỏ, cạnh nút `scan.action.start`.

**4. Bảng Element** (chỉ phần thêm; E1 → E18 của SCR-PAX-01 giữ nguyên)

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| V1 | Nút nói đầu form | `voice.action.start` có biểu tượng micro; chạm thì mở SCR-VOI-02 khi chưa có `consentRecord`, ngược lại xin quyền micro; trợ lý hỏi từ khối đầu tiên còn trường chưa xác nhận | BR-VOI-01, BR-VOI-02, BR-VOI-04, BR-VOI-08, UI/UX Notes của PRD-VOI | Nút phụ viền, cao 48px |
| V2 | Dòng gợi ý | `voice.hint.start` | BR-VOI-01 | Chữ phụ |
| V3 | Nút nói trong khối | `voice.action.start` trong E4; trợ lý hỏi khối này trước | BR-VOI-01, BR-VOI-08, UI/UX Notes của PRD-VOI | Nút phụ, cao 48px |
| V4 | Nhãn nguồn | `pax.badge.source.voice` cạnh nhãn ô có `fieldSource = voice` | GBR-PAX-19 | Nhãn nhỏ (E13) |
| V5 | Nhãn chưa xác nhận | `pax.badge.unconfirmed` khi trường do trợ lý ghi chưa qua lượt đọc lại, ví dụ người dùng chuyển sang gõ giữa khối | GBR-PAX-20, GBR-PAX-21 | Nhãn nhỏ (E13) |
| V6 | Hộp lỗi micro | `voice.error.micDenied` kèm `voice.action.openSettings` và `voice.action.switchToTyping` | BR-VOI-04 | Tấm trượt từ dưới |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | V1, V2 trên khối 1; V3 trong mỗi khối | BR-VOI-01, UI/UX Notes của PRD-VOI |
| Loading | Không áp dụng: nút không gọi máy chủ; chờ của phiên nói nằm ở SCR-VOI-03 | NFR Tốc độ |
| Success | Sau phiên hoàn tất, app đã sang Tiện ích, không quay về màn này | BR-VOI-28 |
| Exception: quyền micro bị từ chối | V6 hiện; phiên nói không bắt đầu | BR-VOI-04 |
| Exception: trở về sau Chuyển sang gõ | Giá trị đã nói giữ `fieldSource = voice`; khối đã đọc lại có `confirmed = true`, khối đang hỏi dở có V5; focus ở ô trống đầu tiên | BR-VOI-30, GBR-PAX-20 |
| Exception: trường chuyển sang gõ sau hai lần sai | Ô đó nhận focus, bàn phím mở; các ô khác giữ giá trị; chạm `voice.action.resume` để quay lại phiên nói: khối đủ trường và qua VR-PAX thì mở SCR-VOI-04, chưa đủ thì SCR-VOI-03 hỏi tiếp khối đó | BR-VOI-23, BR-VOI-51, BR-VOI-18 |
| Mất mạng | Nút vẫn hiện; khi phiên không kết nối được máy chủ nhận dạng, SCR-VOI-03 hiện `voice.error.offline` | BR-VOI-33 |
| Hết phiên | Bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`. Phiên nói ở Tạm dừng quá `voicePausedTimeoutMin` thì kết thúc, màn về đây; giá trị đã nói giữ `fieldSource` và `confirmed` | BR-VOI-56 |
| Mobile web, desktop, hoặc cờ tắt | Không có V1 → V3 | BR-VOI-01, GBR-PAX-32 |

**6. Dữ liệu mẫu (giả):** Bối cảnh chung của Acceptance Criteria ở PRD-VOI: chuyến HAN → SGN 07/01/2027, Vietjet; HK1 NGUYỄN VĂN MẪU 12/03/1988 Nam 001099000000; HK2 TRẦN THỊ MẪU 05/08/1990 Nữ 001190000000; HK3 NGUYỄN MINH MẪU 02/05/2018 Nam 001218000000; HK4 NGUYỄN AN MẪU 10/10/2025 Nữ 001225000000, đi cùng Hành khách 1. Liên hệ 0900000000, mau.nguyen@example.com.

**7. Trường và validation:** như mục 7 của SCR-PAX-01; nguồn "Tự điền (nói)" ghi `fieldSource = voice`.

**8. Phi chức năng:** Time-to-task: đo thời gian từ chạm V1 tới lúc sang Tiện ích, theo số khách, tách theo `personaId` (chỉ số guardrail của PRD-VOI) · Độ mới dữ liệu: không áp dụng, màn không hiện giá hay chỗ mới · Truy cập: V1, V3 cao 48px, chữ 16px, có biểu tượng kèm chữ; VoiceOver đọc "Nói để điền" như nút.

**9. Acceptance criteria:** AC-VOI-01 → AC-VOI-06, AC-VOI-43, AC-VOI-77. Không có AC riêng của màn.

**10. Design system và prompt-seed**

Dùng component nút phụ và nhãn nhỏ đang có của SCR-PAX-01. Prototype dựng lại không dùng logo Vexere và có dải chữ "Prototype cho bài take-home, không phải trang của Vexere".

```
Bối cảnh: bước 1 "Nhập thông tin hành khách" của đặt vé máy bay nội địa trên app, đơn 2 người lớn, 1 trẻ em, 1 em bé.
Ràng buộc: điện thoại dọc 390px, nút cao ≥48px, chữ ≥16px, chữ lấy nguyên từ i18n pax.* và voice.*.
Bố cục: dòng tuổi tính vào ngày bay; nút rộng "Nói để điền" có biểu tượng micro và dòng gợi ý dưới nút; 4 khối theo thứ tự người lớn, trẻ em, em bé; mỗi khối có hàng nút "Quét giấy tờ" và "Nói để điền".
Trạng thái phải có: mặc định; tấm trượt lỗi micro; khối 1, 2 đã điền bằng giọng nói và gấp; khối 3 đang dở có nhãn Chưa xác nhận.
Dữ liệu mẫu (giả): NGUYEN VAN MAU 12/03/1988; TRAN THI MAU 05/08/1990.
```

### SCR-VOI-02 — Đồng ý điền bằng giọng nói

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-VOI-02 |
| Thiết bị, hướng | App iOS và Android, điện thoại dọc |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập |
| US liên kết | US-VOI-09 |
| Flow | Mục 2, nút `SCR-VOI-02` |
| Phiên bản | v1.3.5 · 2026-12-21 |

**2. Mục tiêu và bối cảnh (JTBD):** Trước lần nói đầu tiên trên thiết bị, người dùng muốn biết mình nói với ai, lời nói đi đâu và bị giữ bao lâu, rồi quyết định nói hay gõ. Bối cảnh: người đặt sắp nói thông tin của người thân, kể cả trẻ em. Tần suất: một lần mỗi thiết bị, và khi `consentTextVersion.voice` đổi (GBR-PAX-26).

**3. Bố cục và phân cấp thị giác:** Màn toàn trang. Trên xuống: tiêu đề `voice.consent.title` → mascot của trợ lý (UI/UX Notes của PRD-VOI) → bốn dòng có biểu tượng: `voice.consent.ai`, `voice.consent.noRecording`, `voice.consent.location`, `voice.consent.data` → ô chọn `voice.consent.checkbox` → nút chính `voice.consent.start` ở nửa dưới → nút chữ `voice.consent.cancel`. Chưa quyết màn có cần thêm dòng về bên kiểm soát dữ liệu, quyền của người dùng, cách rút đồng ý và việc trợ lý có thể nghe nhầm (OQ-VOI-22 của PRD-VOI); tới khi chốt, màn giữ bốn dòng trên.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề | `voice.consent.title` | BR-VOI-03 | Tiêu đề trang |
| E2 | Bốn dòng thông tin | `voice.consent.ai`, `voice.consent.noRecording`, `voice.consent.location`, `voice.consent.data`, mỗi dòng một biểu tượng | BR-VOI-03, GBR-PAX-25 | Dòng có biểu tượng |
| E3 | Ô chọn đồng ý | `voice.consent.checkbox`, mặc định không chọn; cả dòng chữ chạm được | BR-VOI-02, GBR-PAX-25 | Ô chọn |
| E4 | Nút bắt đầu | `voice.consent.start`; không hoạt động khi E3 chưa chọn; chạm thì lưu `consentRecord` rồi xin quyền micro | BR-VOI-02, BR-VOI-04, GBR-PAX-26 | Nút chính |
| E5 | Nút huỷ | `voice.consent.cancel`; về SCR-PAX-01, không lưu gì | State Machine của PRD-VOI | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | E3 không chọn; E4 không hoạt động, có chữ và màu xám | BR-VOI-02, GBR-PAX-25 |
| E3 đã chọn | E4 hoạt động | BR-VOI-02 |
| Loading | Không áp dụng: màn tĩnh, micro chưa mở | BR-VOI-36 |
| Success | `consentRecord` được lưu; hệ điều hành hỏi quyền micro | BR-VOI-02, BR-VOI-04 |
| Exception: người dùng nói "tôi đồng ý" | Không có tác dụng; micro chưa mở nên không nghe | BR-VOI-02, AC-VOI-04 |
| Exception: quyền micro bị từ chối sau khi đồng ý | Về SCR-VOI-01 với V6 | BR-VOI-04 |
| Mất mạng | Không áp dụng riêng: màn không cần mạng để hiện; lưu `consentRecord` theo GBR-PAX-26 | GBR-PAX-26 |
| Hết phiên | Không áp dụng: bước 1 không có đồng hồ giữ chỗ `FACT · RA-54` | |

**6. Dữ liệu mẫu (giả):** không có dữ liệu hành khách trên màn.

**7. Trường và validation**

| Trường | Kiểu | Bắt buộc | Validation | Nguồn |
|---|---|---|---|---|
| `consentRecord` | Bản ghi: cách điền `voice`, phiên bản văn bản theo `consentTextVersion.voice`, thời điểm, mã thiết bị, mã tài khoản (nếu có) | Có trước phiên đầu | GBR-PAX-26 | Hệ thống, khi chạm E4 |

**8. Phi chức năng:** Time-to-task: đo từ lúc màn hiện tới chạm E4 qua `voice_consent_shown`, `voice_consent_accepted` · Độ mới dữ liệu: không áp dụng · Truy cập: E3 có vùng chạm cao 48px gồm cả dòng chữ; trình đọc màn hình đọc E2 theo thứ tự.

**9. Acceptance criteria:** AC-VOI-03 → AC-VOI-06.

**10. Design system và prompt-seed**

```
Bối cảnh: màn đồng ý trước lần đầu điền thông tin hành khách bằng giọng nói với trợ lý AI trên app đặt vé máy bay.
Ràng buộc: 390px, chữ ≥16px, nút chính cao ≥48px ở nửa dưới, nút chính xám và có chữ khi chưa chọn ô.
Bố cục: tiêu đề; mascot Vexere (thân xanh, mặt màn hình trắng, tai nghe) đang vẫy chào, không phải hình người; bốn dòng có biểu tượng (trợ lý AI không phải nhân viên; không lưu bản ghi âm; xử lý tại Việt Nam; dữ liệu chỉ dùng cho vé này); ô chọn đồng ý; nút Bắt đầu nói; nút chữ Để sau, tôi sẽ gõ.
Trạng thái phải có: ô chưa chọn; ô đã chọn.
```

### SCR-VOI-03 — Hội thoại với trợ lý

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-VOI-03 |
| Thiết bị, hướng | App iOS và Android, điện thoại dọc |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập |
| US liên kết | US-VOI-01, US-VOI-02, US-VOI-03, US-VOI-05 → US-VOI-08, US-VOI-11 → US-VOI-13 |
| Flow | Mục 2, các nút `SCR-VOI-03` |
| Phiên bản | v1.4 · 2026-12-23 |

**2. Mục tiêu và bối cảnh (JTBD):** Khi đã bắt đầu nói, người đặt muốn nghe trợ lý hỏi từng người, nói tự nhiên và thấy ngay giá trị được ghi vào đúng khối, để không phải nhìn từng ô. Bối cảnh: cầm máy hoặc đặt máy trên bàn, có thể bị ngắt bởi cuộc gọi, tiếng ồn hay trẻ nhỏ. Tần suất: một màn cho cả phiên, 4 khối hành khách và khối liên hệ.

**3. Bố cục và phân cấp thị giác:** Màn kiểu cuộc gọi trên nền xanh đậm (DL-VOI-14 của PRD-VOI). Trên xuống: hàng trên cùng có nhãn `voice.label.aiVoice` và công tắc `voice.persona.seriousToggle` → dải tiến độ (Hành khách 1 → 4, `voice.progress.contact`) với trạng thái bằng chữ và biểu tượng → sân khấu: mascot lớn trên quầng sáng, chữ `voice.label.assistant` uốn cong dưới mascot, dải chỉ báo, chữ trạng thái → phụ đề lượt gần nhất → khối đang hỏi ở dạng thu gọn, ô tự điền khi trợ lý ghi (phần từ sân khấu tới khối đang hỏi cuộn được) → đáy màn: ba nút tròn có chữ, `voice.action.switchToTyping`, nút micro ở giữa, nút chọn giọng. Điểm nhìn đầu tiên là mascot và phụ đề của câu trợ lý đang nói; ba nút ở đáy, trong tầm ngón cái.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Nhãn giọng AI | `voice.label.aiVoice` kèm biểu tượng | BR-VOI-06 | Nhãn |
| E2 | Nút giọng trợ lý | Nút tròn ở góc phải đáy màn, chữ dưới nút là giọng đang dùng (`voice.voice.female` hoặc `voice.voice.male`), tên đọc cho trình đọc màn hình là `voice.voice.label`; chạm mở tấm chọn hai giọng, lựa chọn đang dùng có dấu chọn | BR-VOI-47 | Nút tròn, tấm chọn |
| E3 | Công tắc nghiêm túc | `voice.persona.seriousToggle`; chỉ hiện khi bộ đang dùng không phải (c); trình đọc màn hình đọc trạng thái như công tắc hệ thống | BR-VOI-45, BR-VOI-46 | Công tắc |
| E4 | Dải tiến độ | Một ô cho mỗi khối và ô `voice.progress.contact`; mỗi ô có chữ `voice.progress.done`, `voice.progress.current` hoặc `voice.progress.todo` kèm biểu tượng; chạm ô của một khối hành khách thì trợ lý hỏi lại khối đó, kể cả khối đã xác nhận; chạm khi phiên ở Đọc lại, Đang xử lý, Tạm dừng, hoặc khi SCR-VOI-04 đang mở, không có tác dụng; trong các lượt đọc lại họ tên, số điện thoại, email liên hệ thì theo OQ-VOI-15 của PRD-VOI | BR-VOI-08, BR-VOI-48, BR-VOI-49, BR-VOI-50, State Machine của PRD-VOI | Thanh bước |
| E5 | Khối đang hỏi | `pax.title.block`; các ô Họ, Tên đệm và tên, Ngày sinh, Nam/Nữ, ô giấy tờ, chỉ đọc; tiêu đề khối có `pax.badge.source.voice` khi có ô do trợ lý ghi và `pax.badge.unconfirmed` khi còn ô chưa xác nhận (khối thu gọn nên nhãn gộp lên tiêu đề; trên SCR-PAX-01 nhãn vẫn ở từng ô); ô lỗi chữ đỏ, câu `pax.error.*` hiện dưới lưới ô | BR-VOI-10, BR-VOI-15, BR-VOI-16, GBR-PAX-19, GBR-PAX-20, GBR-PAX-22 | Khối hành khách thu gọn |
| E6 | Khối liên hệ | Khi tới khối liên hệ, E5 thay bằng ô chọn `pax.label.contactIsPax1`, ô họ tên, số điện thoại, email; họ tên nói bằng lời có nhãn `pax.badge.unconfirmed` tới khi người dùng xác nhận lượt đọc lại tên; họ tên chép từ khối 1 có nhãn này khi khối 1 chưa xác nhận; cạnh ô email, ngay dưới giá trị, có nhãn `pax.badge.unconfirmed` và nút `pax.action.confirm` | BR-VOI-24 → BR-VOI-26, BR-VOI-53, BR-VOI-54, BR-VOI-63, GBR-PAX-17, GBR-PAX-34 | Khối liên hệ |
| E7 | Phụ đề | Dòng nhỏ: `voice.label.you` và câu người dùng vừa nói, hiện dần theo kết quả nhận dạng tạm thời. Dòng lớn: câu trợ lý đang nói, sáng dần theo từng chữ đang đọc; chạm vào thì trợ lý ngừng đọc, phụ đề hiện đủ câu, phiên sang Đang nghe. Không hiện lượt cũ hơn; xoá khi phiên kết thúc | BR-VOI-05, BR-VOI-37, State Machine và UI/UX Notes của PRD-VOI | Phụ đề, vùng thông báo cho trình đọc màn hình |
| E8 | Mascot | Mascot Vexere lớn giữa màn trên quầng sáng, dưới có chữ `voice.label.assistant` uốn cong; nét mặt và động tác theo trạng thái phiên như UI/UX Notes của PRD-VOI; chạm thì mascot phản ứng, không đổi dữ liệu; bộ (c) và Chế độ nghiêm túc giữ nét mặt trung tính | UI/UX Notes của PRD-VOI, BR-VOI-40 | Hình vector có chuyển động |
| E9 | Dải chỉ báo và chữ trạng thái | Dải 4 chấm hoặc 4 cột: chấm xanh lá khi `voice.status.listening`, cột xanh dương nhún khi `voice.status.speaking`, chấm nhảy lần lượt khi `voice.status.thinking`, chấm cam khi `voice.status.paused`; dưới dải là chữ trạng thái kèm biểu tượng | BR-VOI-36, BR-VOI-31, BR-VOI-32 | Chỉ báo trạng thái |
| E10 | Nút micro | Nút tròn lớn ở giữa đáy màn, chữ `voice.action.pause`, xanh lá và có vòng lan khi Đang nghe; khi đã tạm dừng thì màu cam, biểu tượng phát, chữ `voice.action.resume` | BR-VOI-31 | Nút tròn, đường kính 66px |
| E11 | Nút chuyển sang gõ | Nút tròn ở góc trái đáy màn, biểu tượng bàn phím, chữ `voice.action.switchToTyping`; kết thúc phiên, về SCR-PAX-01 | BR-VOI-30 | Nút tròn, đường kính 52px |
| E12 | Hộp mất mạng | `voice.error.offline` kèm `voice.action.retry`, `voice.action.switchToTyping` | BR-VOI-33 | Hộp báo đỏ có biểu tượng |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Trợ lý đọc `voice.prompt.intro` của bộ (a), rồi `voice.prompt.askPax` cho khối đầu; E9 là `voice.status.speaking`, E7 sáng dần theo chữ, E8 mấp máy miệng | BR-VOI-05, BR-VOI-08, BR-VOI-09 |
| Loading | E9 là `voice.status.thinking`, E8 nhìn lên; micro tắt | BR-VOI-36 |
| Đang nghe | E9 là `voice.status.listening`, dải chấm xanh lá, micro của E8 sáng xanh lá; chỉ báo micro của hệ điều hành bật | BR-VOI-36 |
| Chạm phụ đề khi trợ lý đang nói | Trợ lý ngừng đọc; E7 hiện đủ câu; E9 thành `voice.status.listening`; khi SCR-VOI-04 mở thì phụ đề bị che, không chạm được | State Machine của PRD-VOI |
| Success (một khối) | Đủ trường và qua VR-PAX: mở SCR-VOI-04 | BR-VOI-18 |
| Exception: hỏi đánh vần LÊ/NÊ | Trợ lý nói `voice.own.spell` của bộ đang dùng; E8 mặt buồn; cách viết người dùng đánh vần ghi vào ô theo GBR-PAX-36. Ô Họ hiện gì trong lúc hỏi: chưa quyết, OQ-VOI-19 của PRD-VOI | BR-VOI-17, BR-VOI-43, GBR-PAX-36 |
| Exception: số giấy tờ 11 chữ số | Lỗi nhập (độ tin cậy từ `voiceFieldConfidence` trở lên) và còn lượt trêu, bộ (a): "Dạ, em mới nghe được 11 số thôi ạ, còn thiếu một số. Anh/chị đọc lại giúp em số căn cước, đủ 12 số nhé." Dưới ngưỡng hoặc hết lượt trêu: câu `voice.err.docDigits`, không trêu (BR-VOI-42, BR-VOI-44, AC-VOI-78). Ô giấy tờ hiện `pax.error.docDigits`; số người dùng đọc lại thay số lỗi, ô hết lỗi khi đủ 12 chữ số | BR-VOI-15, BR-VOI-42, BR-VOI-44, GBR-PAX-36 |
| Exception: ngày sinh trẻ em lệch loại khách | Trợ lý nói `voice.err.ageMismatch`, không có câu nhắc nhẹ; ô ngày sinh hiện `pax.error.ageMismatch` kèm `pax.action.searchAgain`; ngày sinh người dùng nói lại thay giá trị lỗi | BR-VOI-16, BR-VOI-42, GBR-PAX-36 |
| Exception: ngày sinh khớp một khối trống khác | Ghi vào khối đó; trợ lý nói `voice.prompt.assignedTo`; ô khối đó trong E4 đổi chữ | BR-VOI-13 |
| Exception: nhiều người trong một câu | Trợ lý nói `voice.prompt.clarify`; E5 không đổi | BR-VOI-14 |
| Exception: giá trị không qua VR khác (VR-PAX-01 → VR-PAX-04, VR-PAX-06, VR-PAX-08) | Trợ lý nói câu của VR đó theo bảng `### Validation Rules` của PRD-VOI và hỏi lại trường đó; ô hiện `pax.error.*` của VR đó; giá trị người dùng nói lại thay giá trị lỗi | BR-VOI-15, GBR-PAX-22, GBR-PAX-36 |
| Exception: hai từ đầu khớp họ kép | Trợ lý nói `voice.prompt.confirmSurname` trước khi ghi `Họ` | BR-VOI-11 |
| Exception: thiếu giới tính | Trợ lý nói `voice.prompt.askGender`; ô Nam/Nữ của E5 chưa chọn | BR-VOI-12 |
| Exception: chạm một khối đã xác nhận ở E4 | Trợ lý nói `voice.prompt.askPax` cho khối đó; E5 hiện khối đó với giá trị cũ; khối phải được xác nhận lại, kể cả khi người dùng nói lại giá trị cũ; giá trị nói mới thay giá trị cũ. Lúc nào các trường chuyển `confirmed = false` và E5 hiện `pax.badge.unconfirmed` (lúc chạm hay lúc người dùng trả lời xong): OQ-VOI-16 của PRD-VOI | BR-VOI-49, BR-VOI-50, GBR-PAX-36 |
| Exception: khối có ô người dùng đã gõ | Trợ lý chỉ ghi ô trống; ô đã có giá trị chỉ đổi khi người dùng nói lại ô đó theo GBR-PAX-36 | BR-VOI-10, GBR-PAX-23, GBR-PAX-35, GBR-PAX-36 |
| Exception: cùng trường sai 2 lần | Trợ lý nói `voice.prompt.switchField`; micro tắt; màn về SCR-PAX-01 với focus ở ô đó; gõ xong, chạm `voice.action.resume` thì phiên đi tiếp | BR-VOI-23, BR-VOI-51 |
| Exception: tên liên hệ nói bằng lời | Trợ lý đọc `voice.readback.contactName`; ô họ tên ở E6 có `pax.badge.unconfirmed` tới khi người dùng nói một câu xác nhận | BR-VOI-53 |
| Exception: sửa tên hoặc số điện thoại liên hệ bằng lời | Ô ở E6 đổi giá trị, có `pax.badge.unconfirmed`; trợ lý nói `voice.own.corrected` rồi đọc lại ô đó | BR-VOI-63, GBR-PAX-36 |
| Exception: liên hệ là Hành khách 1 | Ô họ tên ở E6 chép từ khối 1; có `pax.badge.unconfirmed` khi hai ô tên của khối 1 chưa cùng xác nhận, mất nhãn khi khối 1 được xác nhận | BR-VOI-24, GBR-PAX-34 |
| Exception: email | Trợ lý đọc `voice.readback.email`; người dùng nói "Đúng" thì trợ lý nói `voice.prompt.emailTap`; ô email chỉ xác nhận khi chạm `pax.action.confirm`; chạm khi mọi ô liên hệ khác đã xác nhận thì màn sang SCR-VOI-05. Chạm khi phiên Tạm dừng hoặc Đang xử lý: chưa quyết, OQ-VOI-18 của PRD-VOI | BR-VOI-26, BR-VOI-54, BR-VOI-27 |
| Exception: ồn | Trợ lý nói `voice.own.noisy` | BR-VOI-34 |
| Tạm dừng | E9 là `voice.status.paused`, micro tắt; E10 thành `voice.action.resume`; chạm E10 thì trợ lý đọc lại câu hỏi gần nhất. Tạm dừng được cả lúc Đang xử lý (mất mạng, app ra nền) | BR-VOI-31, BR-VOI-32, BR-VOI-33, BR-VOI-35 |
| Chế độ nghiêm túc bật | Từ câu kế tiếp dùng câu của bộ (c), giọng trung tính cùng giới tính đã chọn; E8 một biểu cảm | BR-VOI-62, BR-VOI-46 |
| Đổi giọng | Câu kế tiếp đọc bằng giọng đã chọn, bộ câu không đổi | BR-VOI-47, BR-VOI-64 |
| Bộ (c) Trung tính | Không có E3 | BR-VOI-45 |
| Mất mạng | E12 hiện; phiên Tạm dừng; E5 giữ giá trị đã ghi | BR-VOI-33 |
| Hết phiên | Không áp dụng cho giữ chỗ `FACT · RA-54`; im lặng và app ra nền đưa về Tạm dừng; Tạm dừng quá `voicePausedTimeoutMin` thì phiên kết thúc, màn về SCR-PAX-01 | BR-VOI-32, BR-VOI-35, BR-VOI-56 |
| Rời bước 1 | App rời bước 1 khi phiên chưa kết thúc: phiên kết thúc với `endedReason = left_step`, micro tắt | BR-VOI-55 |

**6. Dữ liệu mẫu (giả):** như SCR-VOI-01. Lời nói mẫu của HK1 theo Bối cảnh chung của AC ở PRD-VOI: "Nguyễn Văn Mẫu, nam, sinh ngày mười hai tháng ba năm một chín tám tám, căn cước không không một không chín chín không không không không không không". Sau khi ghi, E5 hiện NGUYEN / VAN MAU, 12/03/1988, Nam, 001099000000 (AC-VOI-13).

**7. Trường và validation**

| Trường | Kiểu | Bắt buộc | Validation | Nguồn |
|---|---|---|---|---|
| `lastName`, `firstAndMiddleName` | Text | Có | VR-PAX-01, VR-PAX-02, GBR-PAX-10 → GBR-PAX-14 | Tự điền (nói), `fieldSource = voice` |
| `dateOfBirth` | Date | Có | VR-PAX-03 → VR-PAX-05 | Tự điền (nói) |
| `gender` | Enum | Có | VR-PAX-09, BR-VOI-12 | Tự điền (nói) |
| `documentNumber` | Text | Có | VR-PAX-06 → VR-PAX-08 | Tự điền (nói) |
| Số điện thoại, email liên hệ | Text | Có | Quy tắc hiện tại của form | Tự điền (nói); email xác nhận bằng chạm |
| `voiceSessionState`, `currentPaxIndex`, `reaskPaxIndex`, `fieldRetryCount`, `transcript` | Theo Data Model của PRD-VOI | Có | Không áp dụng | Hệ thống |

**8. Phi chức năng:** Time-to-task: thời gian từ câu mở đầu tới SCR-VOI-05, theo số khách và `personaId`; độ trễ từ lúc ngừng nói tới lúc trợ lý trả lời p75 không quá 1,5 giây là mục tiêu thiết kế `ASSUMPTION`, chốt ở nấc 0 · Độ mới dữ liệu: E5 đổi ngay khi tác tử ghi một trường · Truy cập: phụ đề luôn hiện cùng lời trợ lý và được đọc như vùng thông báo; phụ đề của trợ lý từ 18px; chữ từ 16px, trừ nhãn phụ (từ 14px) và chữ phụ của E4 (13px) theo UI/UX Notes của PRD-VOI; trạng thái có chữ kèm biểu tượng; người không nói được vẫn chuyển sang gõ bằng E11.

**9. Acceptance criteria:** AC-VOI-07 → AC-VOI-25, AC-VOI-32 → AC-VOI-38, AC-VOI-43 → AC-VOI-72, AC-VOI-75 → AC-VOI-81, AC-VOI-84 → AC-VOI-86, AC-VOI-89, AC-VOI-91, AC-VOI-92. AC riêng của màn:

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCR-VOI-03-01 | Trợ lý đang hỏi khối 2 | Trợ lý nói câu mới | E7 thay bằng câu mới, sáng dần theo chữ; câu cũ không còn trên màn; E4 giữ vị trí (UI/UX Notes) |
| AC-SCR-VOI-03-02 | Khối 1, 2 đã xác nhận, trợ lý đang hỏi khối 3 | Người dùng chạm ô Hành khách 1 trong E4 | Ô Hành khách 1 trong E4 thành `voice.progress.current`; E5 hiện khối 1 với giá trị cũ; trợ lý nói `voice.prompt.askPax` cho khối 1 (BR-VOI-49). Nhãn `pax.badge.unconfirmed` ngay sau khi chạm theo OQ-VOI-16 của PRD-VOI (BR-VOI-50) |
| AC-SCR-VOI-03-03 | Trợ lý đang đọc `voice.prompt.askPax` cho khối 1, SCR-VOI-04 đóng | Người dùng chạm E7 | Trợ lý ngừng đọc; E7 hiện đủ câu; E9 là `voice.status.listening`, dải chấm xanh lá; chỉ báo micro của hệ điều hành bật (BR-VOI-36) |
| AC-SCR-VOI-03-04 | Phiên lần lượt ở Trợ lý đang nói, Đang nghe, Đang xử lý, Tạm dừng | QC xem E8, E9 | E9 lần lượt là cột xanh dương nhún, chấm xanh lá, chấm nhảy, chấm cam, mỗi trạng thái kèm đúng chữ `voice.status.*`; E8 lần lượt mấp máy miệng, micro xanh lá, nhìn lên, nhắm mắt |
| AC-SCR-VOI-03-05 | Chế độ nghiêm túc bật | Trợ lý nói câu nhận lỗi, rồi người dùng chạm E8 | E8 giữ nét mặt trung tính, không đổi sang mặt buồn; chạm E8 chỉ làm mascot nhún nhẹ; dữ liệu của phiên không đổi |

**10. Design system và prompt-seed**

Mascot là nhân vật của Vexere; bộ nét mặt và chuyển động là phần mới, chờ thương hiệu theo OQ-VOI-23 của PRD-VOI; các ô của E5 dùng component ô nhập của SCR-PAX-01 ở chế độ chỉ đọc.

```
Bối cảnh: màn hội thoại với trợ lý AI điền thông tin hành khách bằng giọng nói, bước 1 đặt vé máy bay nội địa trên app, đơn 2 người lớn, 1 trẻ em, 1 em bé.
Ràng buộc: 390px dọc; chữ ≥16px; nút cao ≥48px ở nửa dưới; trạng thái có chữ và biểu tượng, không dựa riêng vào màu; chữ lấy nguyên từ i18n voice.* và pax.*; trợ lý xưng "em", gọi "anh/chị".
Bố cục: màn kiểu cuộc gọi nền xanh đậm; hàng trên có nhãn "Giọng nói do AI tạo", công tắc "Chế độ nghiêm túc"; dải 5 bước (4 hành khách, Liên hệ) có chữ trạng thái; giữa màn là mascot Vexere lớn trên quầng sáng, chữ "Trợ lý AI" uốn cong bên dưới, dải 4 chấm xanh lá khi nghe hoặc 4 cột xanh dương khi trợ lý nói, chữ trạng thái; phụ đề: câu người dùng vừa nói chữ nhỏ, câu trợ lý đang nói chữ lớn sáng dần theo chữ; khối đang hỏi thu gọn với các ô tự điền và nhãn "Điền bằng giọng nói", "Chưa xác nhận"; đáy màn ba nút tròn có chữ: "Chuyển sang gõ", micro "Tạm dừng" ở giữa, "Giọng nữ".
Trạng thái phải có: trợ lý đang nói câu mở đầu; đang nghe; số giấy tờ 11 chữ số; ngày sinh trẻ em lệch loại khách; hỏi đánh vần LÊ/NÊ; tạm dừng; mất mạng; Chế độ nghiêm túc bật; hỏi lại một khối đã xác nhận; đọc lại tên người liên hệ; sửa tên người liên hệ bằng lời; khối liên hệ với email chờ chạm Xác nhận.
Dữ liệu mẫu (giả): NGUYEN VAN MAU 12/03/1988 Nam 001099000000; TRAN THI MAU 05/08/1990 Nữ 001190000000.
```

### SCR-VOI-04 — Đọc lại một hành khách

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-VOI-04 |
| Thiết bị, hướng | App iOS và Android, điện thoại dọc; tấm trượt trên SCR-VOI-03 |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập |
| US liên kết | US-VOI-04, US-VOI-05, US-VOI-06 |
| Flow | Mục 2, nút `SCR-VOI-04` |
| Phiên bản | v1.3.4 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Sau khi nói xong một người, người đặt muốn nghe và nhìn lại đúng điều sẽ gửi hãng, nhất là tên in trên vé và số giấy tờ, để sửa trước khi đi tiếp. Bối cảnh: đang nói nhiều người liên tiếp nên dễ xác nhận theo thói quen `ASSUMPTION · CA-VOI-03`. Tần suất: một lần cho mỗi hành khách, thêm một lần sau mỗi lần sửa.

**3. Bố cục và phân cấp thị giác:** Tấm trượt từ dưới, không che E4 của SCR-VOI-03. Trên xuống: mascot nhỏ, `pax.title.block` và E1 nhãn giọng AI → dòng `pax.label.ticketName` cỡ chữ lớn nhất màn → các dòng trường (nhãn trái, giá trị phải) → dòng `pax.infant.with` với khối em bé → cảnh báo nếu có → nút chính `pax.action.confirm` → nút chữ `voice.action.switchToTyping`.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề và nhãn | `pax.title.block`; `voice.label.aiVoice` | BR-VOI-06, BR-VOI-18 | Tiêu đề tấm trượt |
| E2 | Tên in trên vé | `pax.label.ticketName`, giá trị đã chuẩn hoá | BR-VOI-18, GBR-PAX-11 | Chữ đậm 20px |
| E3 | Dòng trường | `pax.label.lastName`, `pax.label.firstName`, `pax.label.dob`, giới tính (`pax.label.male` hoặc `pax.label.female`), nhãn giấy tờ theo GBR-PAX-15; số giấy tờ theo nhóm 3 chữ số, chữ đơn cách; chạm một dòng thì trợ lý hỏi lại trường đó bằng `voice.prompt.askField` | BR-VOI-18, BR-VOI-19, BR-VOI-52 | Danh sách nhãn và giá trị |
| E4 | Dòng đi cùng | `pax.infant.with`, chỉ ở khối em bé | BR-VOI-18, GBR-PAX-03 | Chữ phụ |
| E5 | Cảnh báo | `pax.warn.*` kèm biểu tượng cam; trợ lý đọc `voice.readback.warn` | BR-VOI-20 | Cảnh báo |
| E6 | Nút xác nhận | `pax.action.confirm`; người dùng cũng nói được một câu trong `voiceConfirmPhrases` | BR-VOI-21 | Nút chính |
| E7 | Nút chuyển sang gõ | `voice.action.switchToTyping` | BR-VOI-30 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Trợ lý đọc `voice.readback.pax`; E2, E3 hiện cùng nội dung. Đọc xong, phiên chuyển Đang nghe để nhận câu xác nhận hoặc câu sửa; tấm trượt vẫn mở | BR-VOI-18, BR-VOI-19, BR-VOI-36 |
| Loading | Không áp dụng: giá trị đã có trên thiết bị khi tấm trượt mở | |
| Success | Trường của khối `confirmed = true`; trợ lý nói `voice.prompt.paxDone`; tấm trượt đóng, E4 của SCR-VOI-03 ghi `voice.progress.done` | BR-VOI-21 |
| Exception: người dùng sửa bằng lời | Giá trị đổi, kể cả ô người dùng đã gõ; chạy lại kiểm; trợ lý nói `voice.own.corrected` rồi đọc lại từ đầu | BR-VOI-22, BR-VOI-43, GBR-PAX-36 |
| Exception: người dùng chạm một dòng | Trợ lý nói `voice.prompt.askField` cho trường đó; giá trị mới thay giá trị cũ, rồi trợ lý đọc lại từ đầu | BR-VOI-52 |
| Exception: khối đang được hỏi lại theo lựa chọn của người dùng | Mọi trường của khối `confirmed = false` tới khi người dùng chạm E6 hoặc nói một câu xác nhận, kể cả khi giá trị không đổi | BR-VOI-50, BR-VOI-21 |
| Exception: khối có cảnh báo tên | E5 hiện; trợ lý đọc thêm `voice.readback.warn`; vẫn xác nhận được | BR-VOI-20 |
| Exception: sửa cùng trường lần thứ 2 | Như SCR-VOI-03, trường đó chuyển sang gõ | BR-VOI-23 |
| Mất mạng | Như E12 của SCR-VOI-03; giá trị đã ghi giữ nguyên | BR-VOI-33 |
| Tạm dừng | Im lặng hoặc app ra nền: micro tắt, phiên chuyển Tạm dừng; giá trị đã ghi giữ nguyên. Màn này hiện trạng thái Tạm dừng ra sao và người dùng chạm đâu để nói tiếp: chưa quyết, OQ-VOI-17 của PRD-VOI. Các nút xác nhận và vùng chạm của màn có tác dụng khi Tạm dừng không: chưa quyết, OQ-VOI-18 của PRD-VOI | BR-VOI-31, BR-VOI-32, BR-VOI-35 |
| Hết phiên | Bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`. Phiên ở Tạm dừng quá `voicePausedTimeoutMin` thì kết thúc, tấm trượt đóng, màn về SCR-PAX-01; giá trị đã nói giữ `fieldSource` và `confirmed` | BR-VOI-56 |
| Rời bước 1 | App rời bước 1 khi phiên chưa kết thúc: phiên kết thúc với `endedReason = left_step`, micro tắt | BR-VOI-55 |

**6. Dữ liệu mẫu (giả):** HK1: "Tên in trên vé: NGUYEN / VAN MAU"; Họ NGUYEN; Tên đệm và tên VAN MAU; Ngày sinh 12/03/1988; Nam; Số định danh 001 099 000 000. HK4 thêm "đi cùng Hành khách 1".

**7. Trường và validation:** như SCR-VOI-03; màn này chỉ đổi `confirmed` (GBR-PAX-20).

**8. Phi chức năng:** Time-to-task: số giây từ lúc tấm trượt mở tới xác nhận, theo `voice_readback` · Độ mới dữ liệu: sau một lần sửa, E2, E3 đổi trước khi trợ lý đọc lại · Truy cập: số giấy tờ theo nhóm và chữ đơn cách để dễ so với giấy tờ; E6 cao 48px.

**9. Acceptance criteria:** AC-VOI-24 → AC-VOI-33, AC-VOI-61, AC-VOI-70, AC-VOI-72 → AC-VOI-74, AC-VOI-81 → AC-VOI-83.

**10. Design system và prompt-seed**

```
Bối cảnh: tấm trượt đọc lại thông tin một hành khách vừa nói, trên màn hội thoại với trợ lý AI.
Ràng buộc: 390px; không che dải tiến độ; chữ ≥16px; tên in trên vé là chữ to nhất; số giấy tờ theo nhóm 3 chữ số, chữ đơn cách; nút Xác nhận cao ≥48px.
Bố cục: tiêu đề "Hành khách 1 · Người lớn từ 12 tuổi" và nhãn "Giọng nói do AI tạo"; dòng "Tên in trên vé: NGUYEN / VAN MAU"; các dòng Họ, Tên đệm và tên, Ngày sinh, giới tính, số giấy tờ; nút Xác nhận; nút chữ Chuyển sang gõ.
Trạng thái phải có: khối người lớn; khối em bé có dòng đi cùng; khối có cảnh báo tên 1 chữ cái.
```

### SCR-VOI-05 — Tóm tắt cả đoàn

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-VOI-05 |
| Thiết bị, hướng | App iOS và Android, điện thoại dọc |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập |
| US liên kết | US-VOI-10 |
| Flow | Mục 2, nút `SCR-VOI-05` |
| Phiên bản | v1.3.4 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Khi mọi người đã được đọc lại, người đặt muốn xem cả đoàn một lần theo đúng thứ tự sẽ gửi hãng, xác nhận rồi sang Tiện ích. Tần suất: một lần mỗi phiên nói.

**3. Bố cục và phân cấp thị giác:** Màn toàn trang. Trên xuống: tiêu đề `voice.summary.title` và E1 nhãn giọng AI → mascot nhỏ cạnh câu trợ lý vừa đọc → danh sách khối theo thứ tự GBR-PAX-05, mỗi khối một thẻ: `pax.title.block`, dòng `pax.summary.collapsed`, dòng `pax.infant.with` với em bé → thẻ liên hệ → nút chính `voice.action.confirmAll` ở nửa dưới → nút chữ `voice.action.switchToTyping`.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề và nhãn | `voice.summary.title`; `voice.label.aiVoice` | BR-VOI-06, BR-VOI-27 | Tiêu đề trang |
| E2 | Thẻ hành khách | `pax.title.block`; `pax.summary.collapsed`; `pax.infant.with` với em bé; chạm thẻ thì về SCR-VOI-03, trợ lý hỏi lại khối đó; khối phải được xác nhận lại, kể cả khi giá trị không đổi; giá trị nói mới thay giá trị cũ | BR-VOI-27, BR-VOI-49, BR-VOI-50, GBR-PAX-05, GBR-PAX-36 | Thẻ tóm tắt |
| E3 | Thẻ liên hệ | Họ tên, số điện thoại theo nhóm 4, 3, 3, email | BR-VOI-24 → BR-VOI-26, GBR-PAX-34 | Thẻ tóm tắt |
| E4 | Nút xác nhận cả đoàn | `voice.action.confirmAll`; người dùng cũng nói được một câu trong `voiceConfirmPhrases` | BR-VOI-28 | Nút chính |
| E5 | Nút chuyển sang gõ | `voice.action.switchToTyping` | BR-VOI-30 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Trợ lý đọc `voice.readback.summary`; E2, E3 hiện | BR-VOI-27 |
| Loading | Không áp dụng: dữ liệu đã có trên thiết bị | |
| Success | App sang Tiện ích, không hiện hộp "Xác nhận thông tin hành khách" | BR-VOI-28, DL-VOI-01 |
| Exception: còn lỗi chặn | Trợ lý nói `voice.prompt.blocked` với khối và trường lỗi đầu tiên; về SCR-VOI-03 hỏi lại trường đó | BR-VOI-29, GBR-PAX-21 |
| Exception: chạm thẻ hành khách | Về SCR-VOI-03 hỏi lại khối đó; sau khi khối được xác nhận lại, trợ lý đọc lại `voice.readback.summary` | BR-VOI-49, BR-VOI-27 |
| Exception: chạm thẻ Hành khách 1 khi liên hệ là Hành khách 1 | Khối 1 phải được xác nhận lại; họ tên liên hệ mang trạng thái xác nhận của khối 1: `confirmed = false` khi các trường khối 1 `confirmed = false` (thời điểm theo OQ-VOI-16 của PRD-VOI), tự chuyển `confirmed = true` khi khối 1 được xác nhận lại | BR-VOI-50, GBR-PAX-34 |
| Mất mạng | Theo BR-VOI-33 | BR-VOI-33 |
| Tạm dừng | Im lặng hoặc app ra nền: micro tắt, phiên chuyển Tạm dừng; giá trị đã ghi giữ nguyên. Màn này hiện trạng thái Tạm dừng ra sao và người dùng chạm đâu để nói tiếp: chưa quyết, OQ-VOI-17 của PRD-VOI. Các nút xác nhận và vùng chạm của màn có tác dụng khi Tạm dừng không: chưa quyết, OQ-VOI-18 của PRD-VOI | BR-VOI-31, BR-VOI-32, BR-VOI-35 |
| Hết phiên | Bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`. Phiên ở Tạm dừng quá `voicePausedTimeoutMin` thì kết thúc, màn về SCR-PAX-01; giá trị đã nói giữ `fieldSource` và `confirmed` | BR-VOI-56 |
| Rời bước 1 | App rời bước 1 khi phiên chưa kết thúc: phiên kết thúc với `endedReason = left_step`, micro tắt | BR-VOI-55 |

**6. Dữ liệu mẫu (giả):** NGUYEN VAN MAU · 12/03/1988 · 0000; TRAN THI MAU · 05/08/1990 · 0000; NGUYEN MINH MAU · 02/05/2018 · 0000; NGUYEN AN MAU · 10/10/2025 · 0000, đi cùng Hành khách 1. Liên hệ NGUYEN VAN MAU, 0900 000 000, mau.nguyen@example.com.

**7. Trường và validation:** không nhập trên màn này; điều kiện đi tiếp là BR-VOI-28.

**8. Phi chức năng:** Time-to-task: số giây từ lúc màn hiện tới sang Tiện ích · Độ mới dữ liệu: không áp dụng · Truy cập: E4 cao 48px; thẻ đọc được bằng trình đọc màn hình theo thứ tự khối.

**9. Acceptance criteria:** AC-VOI-39 → AC-VOI-42, AC-VOI-71, AC-VOI-86.

**10. Design system và prompt-seed**

```
Bối cảnh: màn tóm tắt cả đoàn sau khi trợ lý AI đã đọc lại từng hành khách, trước khi sang bước Tiện ích.
Ràng buộc: 390px; chữ ≥16px; nút chính cao ≥48px ở nửa dưới; chữ lấy nguyên từ i18n.
Bố cục: tiêu đề "Kiểm tra cả đoàn" và nhãn "Giọng nói do AI tạo"; 4 thẻ hành khách theo thứ tự người lớn, trẻ em, em bé; thẻ liên hệ; nút "Xác nhận cả đoàn"; nút chữ "Chuyển sang gõ".
Trạng thái phải có: đủ 4 người; còn lỗi chặn ở Hành khách 2.
```

### Trạng thái mở được trong prototype

Prototype: `mockup/tro-ly-giong-noi-ai.html`, mở offline. Thêm `#state=<tên>` để mở một trạng thái; thêm `&persona=playful` hoặc `&persona=neutral` để xem bộ (b), (c); `&voice=male` cho giọng nam; `&shot=1` ẩn bảng điều khiển. Ảnh chụp ở `mockup/png/`, khung 390px.

| `#state=` | Màn | Nội dung | AC minh hoạ | Ảnh |
|---|---|---|---|---|
| `form` | SCR-VOI-01 | Form có nút Nói để điền ở đầu và ở mỗi khối | AC-VOI-01 | `01-form-nut-noi.png` |
| `micDenied` | SCR-VOI-01 | Quyền micro bị từ chối | AC-VOI-06 | `14-micro-bi-tu-choi.png` |
| `typingField` | SCR-VOI-01 | Sai hai lần ở số giấy tờ, ô đó chuyển sang gõ | AC-VOI-32, AC-VOI-56 | `09-sai-2-lan-chuyen-go.png` |
| `afterSwitch` | SCR-VOI-01 | Chuyển sang gõ khi đang hỏi Hành khách 3 | AC-VOI-43 | `11-chuyen-sang-go.png` |
| `reaskTyping` | SCR-VOI-01 | Chạm Hành khách 1 đã xác nhận rồi chuyển sang gõ: khối 1 hiện nhãn chưa xác nhận kèm ghi chú khung tím OQ-VOI-16 | AC-VOI-69, AC-VOI-43 | `27-hoi-lai-roi-chuyen-go.png` |
| `consent`, `consentChecked` | SCR-VOI-02 | Màn đồng ý, ô chưa chọn và đã chọn | AC-VOI-03, AC-VOI-05 | `02-dong-y.png` |
| `intro` | SCR-VOI-03 | Câu mở đầu của bộ (a) | AC-VOI-52 | `03-mo-dau.png` |
| `listening` | SCR-VOI-03 | Đang nghe Hành khách 1 | AC-VOI-10 | `04-dang-nghe.png` |
| `docShort` | SCR-VOI-03 | Số giấy tờ 11 chữ số, câu nhắc nhẹ của bộ (a); với `persona=playful` là câu của (b), với `persona=neutral` là câu lỗi chung | AC-VOI-57, AC-VOI-55, AC-VOI-21 | `06-thieu-so.png`, `17-thieu-so-vui-tinh.png`, `18-thieu-so-trung-tinh.png` |
| `spell` | SCR-VOI-03 | Hỏi đánh vần LÊ hay NÊ; ô Họ để trống trong lúc hỏi, ghi chú khung tím trỏ OQ-VOI-19 | AC-VOI-60, AC-VOI-24 | `07-danh-van.png` |
| `ageMismatch` | SCR-VOI-03 | Ngày sinh trẻ em lệch loại khách | AC-VOI-22, AC-VOI-58 | `08-lech-loai-khach.png` |
| `assigned` | SCR-VOI-03 | Nói thông tin trẻ em khi đang hỏi Hành khách 1 | AC-VOI-19 | `22-gan-sang-khoi-khac.png` |
| `offline` | SCR-VOI-03 | Mất mạng khi đang hỏi Hành khách 2 | AC-VOI-46 | `10-mat-mang.png` |
| `paused` | SCR-VOI-03 | Tạm dừng | AC-VOI-44 | |
| `serious` | SCR-VOI-03 | Chế độ nghiêm túc bật, câu của bộ (c) | AC-VOI-63 | `15-che-do-nghiem-tuc.png` |
| `voicePick` | SCR-VOI-03 | Chọn giọng nữ hoặc nam | AC-VOI-67 | `19-chon-giong.png` |
| `emailReadback` | SCR-VOI-03 | Trợ lý đọc lại email; ghi chú khung tím: lượt này đang vẽ như một câu hỏi, chưa quyết (OQ-VOI-15) | AC-VOI-37 | `28-doc-lai-email.png` |
| `email` | SCR-VOI-03 | Email chờ chạm Xác nhận | AC-VOI-37 | `12-email-cham-xac-nhan.png` |
| `contactName` | SCR-VOI-03 | Người liên hệ không phải Hành khách 1: người dùng nói tên, trợ lý đọc lại để xác nhận; ghi chú khung tím: lượt này đang vẽ như Đọc lại, chưa quyết (OQ-VOI-15) | AC-VOI-75 | `23-doc-lai-ten-lien-he.png` |
| `contactFix` | SCR-VOI-03 | Sửa tên người liên hệ bằng lời sau lượt đọc lại: TRAN THI MAU thành TRAN VAN MAU; ghi chú OQ-VOI-15 như `contactName` | AC-VOI-84 | `25-sua-ten-lien-he.png` |
| `readback1` | SCR-VOI-04 | Đọc lại Hành khách 1 | AC-VOI-26 | `05-doc-lai-hk1.png` |
| `readbackOffline` | SCR-VOI-04 | Mất mạng khi tấm đọc lại Hành khách 1 đang mở; ghi chú khung tím: các nút vẫn có tác dụng khi Tạm dừng, chưa quyết (OQ-VOI-18) | AC-VOI-26, AC-VOI-46 | `26-doc-lai-mat-mang.png` |
| `readback4` | SCR-VOI-04 | Đọc lại em bé, đi cùng Hành khách 1 | AC-VOI-27 | `16-doc-lai-em-be.png` |
| `correct` | SCR-VOI-04 | Sửa họ bằng lời, NE thành LE | AC-VOI-31, AC-VOI-59 | `21-sua-ho-bang-loi.png` |
| `reask` | SCR-VOI-04 | Chạm Hành khách 1 đã xác nhận ở dải tiến độ, nói lại số giấy tờ; khối 1 chờ xác nhận lại. Prototype chuyển khối về chưa xác nhận ngay lúc chạm và ghi chú khung tím "minh hoạ"; thời điểm theo OQ-VOI-16 của PRD-VOI | AC-VOI-69, AC-VOI-70 | `24-hoi-lai-khoi.png` |
| `summary` | SCR-VOI-05 | Tóm tắt cả đoàn | AC-VOI-39 | `13-tom-tat.png` |
| `blocked` | SCR-VOI-05 → SCR-VOI-03 | Còn lỗi chặn ở số giấy tờ Hành khách 2 | AC-VOI-42 | `20-loi-chan-khi-xac-nhan.png` |
| `step2` | Tiện ích | Đã sang bước Tiện ích (màn giả) | AC-VOI-40 | |

Luồng chính bấm được ngay trên khung điện thoại từ `form`: Nói để điền → chọn ô đồng ý, Bắt đầu nói → Cho phép (hộp giả lập của hệ điều hành) → chạm câu trong khung tím để mô phỏng lời người dùng → Xác nhận từng người → liên hệ → chạm Xác nhận cạnh email → Xác nhận cả đoàn. Khung tím nét đứt là chú thích của prototype, không thuộc giao diện. Bảng điều khiển của prototype có thêm hai nút mô phỏng: app rời bước 1 (BR-VOI-55) và Tạm dừng quá `voicePausedTimeoutMin` (BR-VOI-56). Ở những chỗ PRD-VOI còn câu hỏi mở, prototype vẽ một phương án và hiện ghi chú khung tím "minh hoạ, chưa quyết" kèm mã OQ: lượt đọc lại liên hệ, email (OQ-VOI-15); chạm khối để hỏi lại, kể cả khi đã chuyển sang gõ (OQ-VOI-16); chạm Xác nhận, chạm dòng, Xác nhận cả đoàn khi phiên Tạm dừng (OQ-VOI-18); ô Họ trong lúc hỏi đánh vần (OQ-VOI-19); nói lại đúng giá trị cũ của ô có nguồn khác `voice` (OQ-PAX-10 của tệp tổng quan).

### Ảnh các màn chính

Ảnh chụp prototype, khung 390px. Bảng trên liệt kê đủ 29 trạng thái mở được trong `mockup/tro-ly-giong-noi-ai.html`; tám ảnh dưới đây là các màn chính của luồng nói.

<table>
<tr>
<td width="25%"><img src="mockup/png/01-form-nut-noi.png" width="180" alt="Form nền có nút Nói để điền"><br><sub>1. Form có nút Nói để điền ở đầu form và trong khối Hành khách 1 · <code>form</code> · SCR-VOI-01</sub></td>
<td width="25%"><img src="mockup/png/02-dong-y.png" width="180" alt="Màn đồng ý trước khi nói, ô chưa chọn"><br><sub>2. Màn đồng ý, ô chưa chọn · <code>consent</code> · SCR-VOI-02</sub></td>
<td width="25%"><img src="mockup/png/03-mo-dau.png" width="180" alt="Câu mở đầu của trợ lý"><br><sub>3. Câu mở đầu của bộ (a) · <code>intro</code> · SCR-VOI-03</sub></td>
<td width="25%"><img src="mockup/png/04-dang-nghe.png" width="180" alt="Trợ lý đang nghe Hành khách 1"><br><sub>4. Đang nghe Hành khách 1 · <code>listening</code> · SCR-VOI-03</sub></td>
</tr>
<tr>
<td width="25%"><img src="mockup/png/05-doc-lai-hk1.png" width="180" alt="Tấm đọc lại Hành khách 1"><br><sub>5. Đọc lại Hành khách 1, có dòng Tên in trên vé · <code>readback1</code> · SCR-VOI-04</sub></td>
<td width="25%"><img src="mockup/png/08-lech-loai-khach.png" width="180" alt="Lỗi ngày sinh lệch loại khách ở khối Trẻ em"><br><sub>6. Ngày sinh ở khối 3 Trẻ em lệch loại khách · <code>ageMismatch</code> · SCR-VOI-03</sub></td>
<td width="25%"><img src="mockup/png/21-sua-ho-bang-loi.png" width="180" alt="Tấm đọc lại Hành khách 2 sau khi sửa họ"><br><sub>7. Sửa họ bằng lời: tấm đọc lại Hành khách 2 đã ghi họ LE · <code>correct</code> · SCR-VOI-04</sub></td>
<td width="25%"><img src="mockup/png/13-tom-tat.png" width="180" alt="Màn tóm tắt cả đoàn"><br><sub>8. Tóm tắt cả đoàn · <code>summary</code> · SCR-VOI-05</sub></td>
</tr>
</table>

## 4. So sánh trước / sau

| Thay đổi | Trước | Sau | Nguyên nhân gốc | Rule |
|---|---|---|---|---|
| Số ô phải gõ | 19 ô cho 4 khách `FACT · RA-35` | 0 ô khi nói hết; email cần một lần chạm xác nhận | RC-3 | BR-VOI-10, BR-VOI-26 |
| Bàn phím | Phần form nhìn thấy còn khoảng 30–33% `FACT · RA-45` | Không mở bàn phím trong phiên nói, trừ trường chuyển sang gõ | RC-3 (phụ) | BR-VOI-23, BR-VOI-30 |
| Biết khối nào là ai | "Hành khách N" giống nhau `FACT · RA-32` | Trợ lý hỏi "Hành khách N là {loại khách} {khoảng tuổi}" và tự ghi sang khối khớp tuổi | RC-1 | BR-VOI-09, BR-VOI-13 |
| Người liên hệ | Gõ lại họ tên `FACT · RA-37` | Một câu "có phải Hành khách 1 không"; người khác thì nói tên và nghe đọc lại | RC-3 | BR-VOI-24, BR-VOI-53 |
| Soát trước khi đi tiếp | Hộp xác nhận cuối bước, không bắt lỗi tên `FACT · RA-50` | Đọc lại từng người có tên in trên vé, rồi tóm tắt cả đoàn | RC-2 | BR-VOI-18 → BR-VOI-21, BR-VOI-27 |
| Lỗi số giấy tờ | 11 chữ số không bị báo `FACT · RA-44` | Trợ lý nói ngay số chữ số đã nghe và hỏi lại | RC-2 | BR-VOI-15, BR-VOI-42 |

## 5. Review

| # | Nguyên tắc | Đạt / Chưa | Ví dụ cụ thể |
|---|---|---|---|
| 1 | Phân cấp thị giác | Đạt | SCR-VOI-04: "Tên in trên vé" cỡ 20px, lớn nhất tấm trượt, vì đây là giá trị hãng kiểm |
| 2 | Nhất quán | Đạt | Lỗi trên ô dùng `pax.error.*` như SCR-PAX-01; nhãn nguồn và nhãn chưa xác nhận giống quét giấy tờ |
| 3 | Tối giản | Chưa | SCR-VOI-03 có 12 thành phần; bản 1.4 đưa E2 xuống đáy màn cùng E10, E11 nên hàng trên chỉ còn E1, E3, nhưng khối đang hỏi E5 nằm dưới sân khấu và phụ đề, có thể phải cuộn mới thấy. Thu nhỏ mascot khi khối có lỗi là phương án cần test |
| 4 | Gần nhau | Đạt | Phụ đề E7 nằm ngay trên khối đang hỏi E5, nên câu vừa nói và ô được ghi cùng trong một vùng nhìn |
| 5 | Phản hồi | Đạt | Mỗi lượt có phụ đề sáng dần, dải chỉ báo và nét mặt mascot đổi, chữ trạng thái đổi, ô được ghi có nhãn nguồn |
| 6a | Một tay | Đạt | E2, E10, E11 của SCR-VOI-03 ở đáy màn, đường kính từ 52px; nút chính của SCR-VOI-04, SCR-VOI-05 ở nửa dưới, cao 48px |
| 6b | Truy cập | Chưa | Chữ nội dung từ 16px, nút cao từ 48px; nhãn phụ từ 14px và chữ phụ của dải tiến độ 13px là miễn trừ ghi ở UI/UX Notes của PRD-VOI. Cách tránh chồng âm giữa trợ lý và VoiceOver, TalkBack chưa có (OQ-VOI-06) |
| 6c | Mất mạng, hết phiên | Đạt | E12 báo mất mạng, dữ liệu giữ; im lặng và app ra nền đưa về Tạm dừng; Tạm dừng quá `voicePausedTimeoutMin` thì phiên kết thúc, dữ liệu giữ (BR-VOI-56) |
| 6d | Trạng thái lỗi | Đạt | Prototype mở được qua `#state=` các trạng thái: micro bị từ chối, hỏi đánh vần, số giấy tờ 11 chữ số, ngày sinh trẻ em lệch loại khách, sai hai lần chuyển sang gõ, mất mạng, chuyển sang gõ giữa chừng, email chờ chạm xác nhận, đọc lại tên liên hệ, sửa tên liên hệ bằng lời, hỏi lại một khối đã xác nhận, còn lỗi chặn ở tóm tắt; các chỗ PRD-VOI còn câu hỏi mở có trạng thái riêng kèm ghi chú (`emailReadback`, `readbackOffline`, `reaskTyping`) |

- **Aesthetic-usability effect:** prototype chạy kịch bản viết sẵn, người dùng không nói lần nào và máy không nghe sai lần nào ngoài các ca dựng sẵn. Người xem dễ tin luồng nói nhanh hơn gõ trong khi chưa có số đo tiếng Việt cho tên riêng và dãy 12 chữ số `FACT · VO-03`. Cần bộ thử giọng nói 3 miền và test khả dụng trước khi tin thời gian hoàn tất.
- **Automation bias:** người dùng dễ nói "Đúng rồi" ở mọi lượt đọc lại mà không nhìn. Màn đã đặt tên in trên vé to nhất và đọc thành tiếng, nhưng chưa có gì buộc người dùng nhìn; test khả dụng cần cài sẵn một lỗi trong lượt đọc lại để đo (CA-VOI-03). Lựa chọn của AI đã bị phản biện: câu đọc lại `voice.readback.pax` do AI viết ở bản đầu không có giới tính; khi vẽ SCR-VOI-04 thấy giới tính hiện trên màn mà không được đọc, nên đã thêm `{gender}` vào câu và AC-VOI-26.
- **Kết luận:** 7/9 · việc sửa quan trọng nhất: test khả dụng với lỗi cài sẵn trong lượt đọc lại, đo tỷ lệ người dùng phát hiện lỗi trước khi xác nhận.
- **Reviewer:** AI đóng vai, chưa phải phản biện bởi người thật.

## Decision Log

| # | Liên quan | Quyết định vẽ | Lý do | Ngày |
|---|---|---|---|---|
| DL-WF-VOI-01 | SCR-VOI-04 | Đọc lại là tấm trượt trên SCR-VOI-03, không phải màn mới | Giữ dải tiến độ trong tầm nhìn để người dùng biết còn mấy người; một màn mới làm mất vị trí trong phiên | 2026-12-19 |
| DL-WF-VOI-02 | SCR-VOI-03, E5 | Khối đang hỏi hiện thu gọn (bản 1.4: dưới phụ đề), không hiện cả form | Màn 390px không đủ chỗ cho 4 khối và chữ chép; người dùng chỉ cần thấy khối đang được ghi | 2026-12-19 |
| DL-WF-VOI-03 | SCR-VOI-03, E8 | Hình trợ lý là vòng tròn trừu tượng, không phải hình người. Thay bằng DL-WF-VOI-04 từ bản 1.4 | Tôi quyết định ngày 19/12/2026: dùng biểu tượng, không mô tả ngoại hình; tránh người dùng tưởng là nhân viên thật (BR-VOI-40) | 2026-12-19 |
| DL-WF-VOI-04 | SCR-VOI-03, E2, E7 → E11; SCR-VOI-02, SCR-VOI-04, SCR-VOI-05 | SCR-VOI-03 vẽ theo kiểu cuộc gọi: mascot lớn giữa màn, dải chỉ báo, phụ đề lượt gần nhất, ba nút tròn ở đáy; mascot thay vòng tròn trên các màn của phiên | Theo DL-VOI-14 của PRD-VOI, tôi quyết định ngày 23/12/2026. Mascot vẫn không phải hình người nên giữ được lý do của DL-WF-VOI-03 (BR-VOI-40). Phương án bị loại: khung chat bong bóng với vòng tròn trừu tượng của bản 1.3.6 | 2026-12-23 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 0.1 | 2026-12-19 | Bản nháp đầu: luồng hiện tại, luồng mới, SCR-VOI-01 → SCR-VOI-05, bảng trạng thái mở được trong prototype, so sánh, review | Đặc tả màn cho prototype trợ lý giọng nói, bộ mặc định (a) |
| 1.2 | 2026-12-20 | Đồng bộ số phiên bản với PRD-VOI 1.2. Luồng mới thêm chạm thẻ hành khách, chạm một dòng, đọc lại tên liên hệ, hết hạn Tạm dừng, rời bước 1. Ma trận SCR-VOI-03 thêm hàng cho VR khác, họ kép, thiếu giới tính, hỏi lại khối đã xác nhận (ghi đè), tên liên hệ, rời bước 1; AC-SCR-VOI-03-02 có kết quả cụ thể; trạng thái prototype `contactName`, `reask` | Audit độc lập PRD-VOI 1.1 (AF-01 → AF-03, AF-11, AF-18); quyết định của tôi ngày 20/12/2026 |
| 1.3 | 2026-12-20 | Đồng bộ với PRD-VOI 1.3. Luồng mới: lượt đọc lại xong thì nghe; liên hệ sửa được bằng lời; chạm thẻ thì khối phải xác nhận lại. SCR-VOI-03: E4 ghi lúc chạm không có tác dụng; E6 và ma trận thêm sửa liên hệ bằng lời (BR-VOI-64), liên hệ là Hành khách 1 (GBR-PAX-34), khối có ô đã gõ (GBR-PAX-23, GBR-PAX-35); đường thay giá trị có sẵn trỏ GBR-PAX-35; hỏi lại khối bắt xác nhận lại kể cả khi giá trị không đổi. SCR-VOI-04, SCR-VOI-05: hàng Hết phiên theo BR-VOI-57, thêm hàng Tạm dừng, Rời bước 1. Trạng thái prototype `contactFix` | Audit nhanh bản 1.2 (N1 → N4, N6, N8, m7); quyết định của tôi ngày 20/12/2026 |
| 1.3.1 | 2026-12-20 | Đồng bộ với PRD-VOI 1.3.1. Luồng mới: gõ xong ô chuyển sang gõ, chạm Nói tiếp thì khối đủ trường sang đọc lại (BR-VOI-52); chạm Xác nhận cạnh ô email thì sang tóm tắt. SCR-VOI-01: hàng ô chuyển sang gõ ghi đích khi Nói tiếp. SCR-VOI-03: ô đã có giá trị chỉ đổi khi người dùng nói lại ô đó theo GBR-PAX-36 (tệp tổng quan 1.3.1); đường nói lại trỏ GBR-PAX-36; các hàng hỏi lại sau lỗi kiểm tra, hỏi đánh vần ghi giá trị nói lại thay giá trị cũ; thêm AC-VOI-91, AC-VOI-92 vào danh sách AC; E4 không có tác dụng ở lượt đọc lại liên hệ; hàng email, Tạm dừng ghi đích và nguồn; thêm AC-VOI-89. Prototype: chạm dải tiến độ khi trợ lý đang đọc lại liên hệ và chạm thẻ tóm tắt khi Tạm dừng không có tác dụng; `voice_readback` có `target`; trên SCR-PAX-01, `pax.action.continue` chặn khi khối liên hệ còn ô `confirmed = false` và hiện `pax.error.unconfirmedContact` (GBR-PAX-21), bỏ chọn `pax.label.contactIsPax1` thì tên liên hệ giữ giá trị và `confirmed` (GBR-PAX-37), ô liên hệ gõ tay mang `confirmed = true` (GBR-PAX-20) | Audit nhanh bản 1.3 (mã); quyết định của tôi ngày 20/12/2026; tệp tổng quan 1.3.1 |
| 1.3.2 | 2026-12-20 | Đánh số lại liền: BR-VOI-45 → BR-VOI-66 thành BR-VOI-44 → BR-VOI-65. Các hàng lịch sử ở trên giữ số cũ | Quy chuẩn QS-TRC-01 (đánh số liền trước lần nộp đầu); quyết định của tôi ngày 20/12/2026 |
| 1.3.3 | 2026-12-20 | Đồng bộ với PRD-VOI 1.3.3. SCR-VOI-03: E4 bỏ lượt đọc lại email khỏi trạng thái Đọc lại, trỏ OQ-VOI-15; hàng chạm khối đã xác nhận và AC-SCR-VOI-03-02 không khẳng định thời điểm khối chuyển `confirmed = false`, trỏ OQ-VOI-16. SCR-VOI-04, SCR-VOI-05: hàng Tạm dừng bỏ phần màn hiện `voice.status.paused` kèm nút `voice.action.resume`, trỏ OQ-VOI-17. SCR-VOI-05: hàng chạm thẻ Hành khách 1 khi liên hệ là Hành khách 1 viết theo GBR-PAX-34. Prototype: lượt đọc lại email không còn xếp vào Đọc lại; trạng thái `reask` có ghi chú minh hoạ cho thời điểm chuyển | Quyết định của tôi ngày 20/12/2026 |
| 1.3.4 | 2026-12-20 | Đồng bộ với PRD-VOI 1.3.4. SCR-VOI-03: E4 bỏ vế "kể cả lượt đọc lại họ tên, số điện thoại liên hệ", các lượt đọc lại liên hệ trỏ OQ-VOI-15 (M-A); hàng hỏi đánh vần ghi giá trị theo GBR-PAX-36 và trỏ OQ-VOI-19 (mi-b); hàng email trỏ OQ-VOI-18. SCR-VOI-04, SCR-VOI-05: hàng Tạm dừng trỏ OQ-VOI-18 (M-C). Phiên bản của SCR-VOI-03, SCR-VOI-04, SCR-VOI-05 lên v1.3.4 (mi-f). Bảng trạng thái prototype ghi các ghi chú "minh hoạ, chưa quyết"; thêm trạng thái `emailReadback`, `readbackOffline`, `reaskTyping`. Prototype: tên liên hệ đổi theo khối 1 khi gõ trên SCR-PAX-01, khối 1 trống thì tên liên hệ trống (M-B, GBR-PAX-17, GBR-PAX-34); ghi chú `NOTE.contactRbState`, `NOTE.emailState`, `NOTE.pausedTaps`, `NOTE.spellBlank`, `NOTE.reaskSame`; `NOTE.reaskTiming` hiện cả trên SCR-PAX-01 khi khối đang chờ hỏi lại | Audit nhanh bản 1.3.3 (M-A → M-C, mi-b, mi-f); quyết định của tôi ngày 20/12/2026 |
| 1.3.5 | 2026-12-21 | Mục 3: thêm "Ảnh các màn chính", tám ảnh PNG của prototype (`form`, `consent`, `intro`, `listening`, `readback1`, `ageMismatch`, `correct`, `summary`). Mục 2: danh mục kiểm của sơ đồ tách mỗi mục một dòng, giữ nguyên chữ. H1 bỏ gạch dài, khớp `title`. Sửa lần 2 trước khi nộp: nút lỗi số giấy tờ của sơ đồ và hàng số giấy tờ 11 chữ số của SCR-VOI-03 chỉ trêu khi là lỗi nhập (độ tin cậy từ `voiceFieldConfidence` trở lên) và còn lượt trêu, các trường hợp khác dùng `voice.err.docDigits` (BR-VOI-42, BR-VOI-44, AC-VOI-78); `consentRecord` thêm mã tài khoản (nếu có) theo GBR-PAX-26; SCR-VOI-02 trỏ câu hỏi mở về nội dung màn đồng ý (OQ-VOI-22); phiên bản của SCR-VOI-02, SCR-VOI-03 lên v1.3.5 | Rà soát trước khi nộp |
| 1.3.6 | 2026-12-23 | Bỏ mã quyết định, câu hỏi và bước làm bài không tra được trong bộ nộp; lý do lựa chọn viết lại thành câu của tác giả. Không đổi quy tắc. | Bản nộp cho PO dễ đọc hơn |
| 1.4 | 2026-12-23 | Đồng bộ với PRD-VOI 1.4. SCR-VOI-03 vẽ lại theo kiểu cuộc gọi: bố cục, E2 xuống đáy màn, E7 phụ đề thay chữ chép, E8 mascot, E9 dải chỉ báo, E10, E11 nút tròn; ma trận thêm chạm phụ đề, Default, Loading, Đang nghe ghi nét mặt mascot; AC-SCR-VOI-03-01 viết lại, thêm AC-SCR-VOI-03-03 → AC-SCR-VOI-03-05; prompt-seed vẽ lại. SCR-VOI-02, SCR-VOI-04, SCR-VOI-05 dùng mascot. Review mục 3 → 6a cập nhật. Thêm DL-WF-VOI-04 | Quyết định của tôi ngày 23/12/2026 |
