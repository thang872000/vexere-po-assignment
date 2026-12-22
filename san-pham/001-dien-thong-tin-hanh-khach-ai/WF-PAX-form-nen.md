---
title: "Form nền bước 1: luồng và đặc tả màn hình"
code: PAX
prd: "mod-dien-thong-tin-hanh-khach-ai-overview.md"
status: draft
version: "1.3.6"
date_created: 2026-12-19
date_updated: 2026-12-23
---

# Form nền bước 1: luồng và đặc tả màn hình

> Số hiệu màn mang tiền tố `SCR-PAX`. Rule trích từ `mod-dien-thong-tin-hanh-khach-ai-overview.md`; file này không đặt rule riêng.

> Mọi chữ giao diện lấy nguyên từ `### i18n` của tệp tổng quan; chữ của nút quét và nút trợ lý lấy từ `### i18n` của PRD-SCN và PRD-VOI.

## 1. Luồng hiện tại

Đơn mẫu 2 người lớn, 1 trẻ em, 1 em bé trên app iOS, ngày 17/12/2026. Cột cảm xúc là ước lượng của người phân tích `ASSUMPTION`.

| # | Bước | Màn / ảnh | Cảm xúc (–2…+2) | Điểm gãy | Nhãn |
|---|---|---|---|---|---|
| 1 | Vào bước 1, thấy 4 khối "Hành khách N" giống nhau, 19 ô gõ | Ảnh 1 | 0 | Không biết khối nào là trẻ em, em bé | FACT · RA-32, RA-35 |
| 2 | Điền khối 1: bàn phím che khoảng 70% form; ô ngày sinh không có phím "/" | Ảnh 5, Ảnh 7 | –1 | Không có thanh chuyển ô; gõ ngày khó | FACT · RA-43, RA-45 |
| 3 | Điền khối 3, 4 mà không biết tuổi nào hợp lệ | Ảnh 1 | –1 | Ngày sinh lệch loại khách chưa được báo | FACT · RA-32 |
| 4 | Bấm `Tiếp tục`: lỗi chữ đỏ rải ở nhiều khối, viền ô vẫn xám | Ảnh 4 (lỗi ở khối liên hệ) | –1 | Phải cuộn dò lỗi | FACT · RA-36 |
| 5 | Ngày sinh lệch cơ cấu: hộp "Bạn có thay đổi hành khách ?" chỉ có "Trở lại", "Tìm vé mới" | Ảnh 8 (lần 11:56) | –2 | Không nói khối nào lệch | FACT · RA-48 |
| 6 | Hộp "Xác nhận thông tin hành khách": họ lặp, tên 1 chữ cái vẫn qua | Ảnh 9 | 0 | Lỗi tên chưa được bắt | FACT · RA-42, RA-46, RA-50 |
| 7 | Sau Tiện ích, đầu bước 3: "Không thể kết nối với hãng bay", tên không hợp lệ | Ảnh 10 | –2 | Chỉ có "Về trang chủ", "Tìm lại vé": gõ lại cả đoàn | FACT · RA-52 |

Số ảnh theo phụ lục bằng chứng discovery, file 02, mục 10.

## 2. Luồng mới

```mermaid
flowchart TD
  Start([Bắt đầu: chọn chuyến xong]) --> S1[SCR-PAX-01: form bước 1, khối ghi loại khách]
  S1 --> M{Cách điền khối?}
  M -- Gõ --> T[Gõ từng ô; kiểm khi rời ô]
  M -- Quét --> SCN[[Luồng của PRD-SCN]]
  M -- Nói --> VOI[[Luồng của PRD-VOI]]
  SCN --> D[Giá trị vào trường trống của khối, confirmed = false đến khi soát xong; GBR-PAX-23]
  VOI --> D
  D --> T
  T --> C1{Ngày sinh khớp loại khách? VR-PAX-05}
  C1 -- Không --> E1[/Lỗi nghiệp vụ: pax.error.ageMismatch tại khối/]
  E1 --> T
  C1 -- Có --> W{Tên có dấu hiệu gõ nhầm?}
  W -- Có --> W1[/Cảnh báo mềm GBR-PAX-12 → GBR-PAX-14/]
  W1 --> G
  W -- Không --> G[Khối đủ và sạch thì gấp, GBR-PAX-18]
  G --> B[Bấm Tiếp tục]
  B --> C2{Còn lỗi VR hoặc trường chưa xác nhận?}
  C2 -- Có --> E2[/Ở lại bước 1, cuộn tới khối đầu tiên: GBR-PAX-08, GBR-PAX-21/]
  E2 --> T
  C2 -- Không --> X[Hộp xác nhận, thứ tự khối GBR-PAX-05]
  X --> End([Hoàn thành: sang Tiện ích])
  S1 -. Mất mạng .-> N[Kiểm tại ô vẫn chạy trên thiết bị; nút quét và nói báo lỗi theo PRD con]
  N -.-> T
```

- [x] Start, End rõ
- [x] ≥1 nhánh
- [x] ≥1 lỗi nghiệp vụ
- [x] đường mất mạng
- [x] một người dùng, một thiết bị
- Hết phiên: bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`; giữ hành vi hiện tại, ngoài phạm vi.

## 3. Màn hình

### SCR-PAX-01 — Form bước 1 khi `flag_pax_c1` bật

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-PAX-01 |
| Thiết bị, hướng | Điện thoại dọc (app, mobile web); desktop dùng cùng thứ tự thành phần |
| Vai trò | Khách chưa đăng nhập và khách đã đăng nhập (Permission Matrix của tệp tổng quan) |
| US liên kết | US-PAX-01 → US-PAX-08 |
| Flow | Mục 2, nút `SCR-PAX-01` |
| Phiên bản | v1.3.1 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Khi đặt vé cho cả nhà trên điện thoại, người đặt muốn điền đúng người vào đúng khối ngay lần đầu, để không bị trả về ở hộp lệch cơ cấu hay ở bước giữ chỗ. Bối cảnh: một tay cầm máy, thông tin của người đi cùng nằm trong trí nhớ, trong ảnh hoặc trong tin nhắn. Tần suất: mỗi đơn một lần; đơn 1 khách có 7 ô gõ, đơn 4 khách có 19 ô gõ `FACT · RA-35`.

**3. Bố cục và phân cấp thị giác:** Trên xuống: thanh đầu trang và tóm tắt chuyến (giữ nguyên) → hộp hướng dẫn tên (giữ nguyên) → dòng `pax.hint.ageRule` → các khối theo GBR-PAX-01, mỗi khối có tiêu đề, hàng nút cách điền, các ô, dòng "Tên in trên vé" → khối liên hệ → tổng tiền và nút `pax.action.continue` ở cuối form (giữ vị trí hiện tại). Điểm nhìn đầu tiên của mỗi khối là tiêu đề ghi loại khách.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Dòng tuổi | `pax.hint.ageRule` với ngày bay của chặng đầu, một lần trên khối 1 | GBR-PAX-06 | Chữ phụ |
| E2 | Tiêu đề khối | `pax.title.block`, ví dụ "Hành khách 3 · Trẻ em 2–11 tuổi"; có ^ để gấp tay như hiện tại | GBR-PAX-01, GBR-PAX-02 | Tiêu đề khối có sẵn |
| E3 | Dòng đi cùng | Chỉ ở khối em bé: `pax.infant.with`; chạm để mở danh sách người lớn chưa gắn em bé | GBR-PAX-03, GBR-PAX-04 | Ô chọn |
| E4 | Hàng nút cách điền | Nút quét và nút trợ lý; hiện theo cờ | GBR-PAX-32 | Nút phụ, chữ từ PRD-SCN, PRD-VOI |
| E5 | Ô Họ | `pax.label.lastName`; chuẩn hoá khi gõ | VR-PAX-01, GBR-PAX-10 | Ô nhập có sẵn |
| E6 | Ô Tên đệm và tên | `pax.label.firstName` | VR-PAX-02, GBR-PAX-10 | Ô nhập có sẵn |
| E7 | Dòng Tên in trên vé | `pax.label.ticketName`, cập nhật sau mỗi ký tự; ẩn khi hai ô tên trống | GBR-PAX-11 | Chữ phụ đậm |
| E8 | Cảnh báo tên | `pax.warn.nameOneChar`, `pax.warn.surnameRepeated`, `pax.warn.nonLatin` dưới ô gây ra; viền cam, có biểu tượng | GBR-PAX-12 → GBR-PAX-14 | Cảnh báo dưới ô |
| E9 | Ô Ngày sinh | `pax.label.dob`; bàn phím số, tự chèn "/"; kiểm khi rời ô | VR-PAX-03 → VR-PAX-05, GBR-PAX-07 | Ô nhập có sẵn |
| E10 | Lỗi lệch loại khách | `pax.error.ageMismatch` kèm nút chữ `pax.action.searchAgain` | VR-PAX-05, GBR-PAX-08 | Lỗi dưới ô |
| E11 | Nam / Nữ | `pax.label.male`, `pax.label.female`; nhóm nút có nhãn `pax.label.gender` cho trình đọc màn hình | VR-PAX-09 | Nút chọn có sẵn |
| E12 | Ô giấy tờ | `pax.label.docAdult` hoặc `pax.label.docChild` kèm `pax.hint.docChild` | GBR-PAX-15, GBR-PAX-16, VR-PAX-06 → VR-PAX-08 | Ô nhập có sẵn |
| E13 | Nhãn nguồn, nhãn chưa xác nhận | `pax.badge.source.scan` hoặc `pax.badge.source.voice`; `pax.badge.unconfirmed` cạnh nhãn ô | GBR-PAX-19, GBR-PAX-20 | Nhãn nhỏ |
| E14 | Gợi ý nhập tay | `pax.hint.fillManually` dưới ô AI để trống | GBR-PAX-24 | Chữ phụ |
| E15 | Dòng gấp | `pax.summary.collapsed`; chạm để mở lại | GBR-PAX-18 | Dòng tóm tắt |
| E16 | Ô chọn liên hệ | `pax.label.contactIsPax1`, mặc định không chọn; khi chọn mà hai ô tên của khối 1 chưa xác nhận, ô `Họ và tên` của liên hệ có `pax.badge.unconfirmed`; bỏ chọn thì ô giữ giá trị và nhãn đang có, sửa tay được | GBR-PAX-17, GBR-PAX-34, GBR-PAX-37 | Ô chọn |
| E17 | Nút Tiếp tục | `pax.action.continue`; khi bị giữ lại thì cuộn tới khối đầu tiên có lỗi | GBR-PAX-08, GBR-PAX-21 | Nút chính có sẵn |
| E18 | Thanh trên bàn phím | `pax.kb.prev`, `pax.kb.next`, `pax.kb.done` | UI/UX Notes | Thanh phụ của bàn phím |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Các khối mở, trống, theo thứ tự người lớn, trẻ em, em bé; ô liên hệ không chọn | GBR-PAX-01, GBR-PAX-17 |
| Loading | Không áp dụng cho nền: kiểm tại ô chạy trên thiết bị, không chờ máy chủ. Trạng thái chờ của quét và nói ở PRD con | NFR Tốc độ |
| Success | Mọi khối gấp thành dòng tóm tắt; `Tiếp tục` mở hộp xác nhận theo thứ tự khối rồi sang Tiện ích | GBR-PAX-05, GBR-PAX-18 |
| Exception: ngày sinh lệch loại khách | `pax.error.ageMismatch` dưới ô, kèm `pax.action.searchAgain`; `Tiếp tục` giữ lại | VR-PAX-05, GBR-PAX-08 |
| Exception: ngày sinh sai | `pax.error.dobFormat` hoặc `pax.error.dobFuture` | VR-PAX-03, VR-PAX-04 |
| Exception: số giấy tờ sai định dạng | `pax.error.docDigits` hoặc `pax.error.docChars` | VR-PAX-07, VR-PAX-08 |
| Exception: thiếu trường | `pax.error.required` với tên ô; `pax.error.genderRequired` | VR-PAX-01, VR-PAX-02, VR-PAX-06, VR-PAX-09 |
| Exception: ô tên không có chữ cái | `pax.error.nameNoLetter` với tên ô | VR-PAX-01, VR-PAX-02 |
| Exception: tên có dấu hiệu gõ nhầm | Cảnh báo cam, vẫn cho đi tiếp | GBR-PAX-12 → GBR-PAX-14 |
| Exception: còn trường AI chưa xác nhận | `pax.error.unconfirmed` ở khối hành khách, `pax.error.unconfirmedContact` ở khối liên hệ; cuộn tới trường đó. Tên liên hệ chép từ khối 1 chưa xác nhận đổi theo khối 1 khi ô chọn đang chọn | GBR-PAX-21, GBR-PAX-34, GBR-PAX-37 |
| Mất mạng | Gõ và kiểm tại ô vẫn chạy; nút quét, nút trợ lý xử lý theo PRD con; bấm `Tiếp tục` khi mất mạng giữ hành vi hiện tại | NFR Tốc độ |
| Hết phiên | Không áp dụng: bước 1 không có đồng hồ giữ chỗ `FACT · RA-54` | Out of Scope |
| Cờ `flag_pax_c1` tắt | Form hiện tại | GBR-PAX-31 |

**6. Dữ liệu mẫu (giả):** theo Bối cảnh chung của Acceptance Criteria ở tệp tổng quan: chuyến HAN → SGN 07/01/2027, Vietjet; HK1 NGUYỄN VĂN MẪU 12/03/1988 Nam 001099000000; HK2 TRẦN THỊ MẪU 05/08/1990 Nữ 001190000000; HK3 NGUYỄN MINH MẪU 02/05/2018 Nam 001218000000; HK4 NGUYỄN AN MẪU 10/10/2025 Nữ 001225000000, đi cùng Hành khách 1.

**7. Trường và validation**

| Trường | Kiểu | Bắt buộc | Validation | Nguồn |
|---|---|---|---|---|
| `lastName` | Text | Có | VR-PAX-01 | Người dùng nhập / Tự điền (quét, nói) |
| `firstAndMiddleName` | Text | Có | VR-PAX-02 | Người dùng nhập / Tự điền (quét, nói) |
| `dateOfBirth` | Date | Có | VR-PAX-03 → VR-PAX-05 | Người dùng nhập / Tự điền (quét, nói) |
| `gender` | Enum | Có | VR-PAX-09 | Người dùng nhập / Tự điền (quét, nói) |
| `documentNumber` | Text | Có | VR-PAX-06 → VR-PAX-08 | Người dùng nhập / Tự điền (quét, nói) |
| `accompanyingAdult` | Ref | Có với em bé | GBR-PAX-03, GBR-PAX-04 | Hệ thống gán, người dùng đổi |
| `paxType` | Enum | Có | Không sửa được trên màn | Hệ thống, từ cơ cấu khi tìm chuyến |
| `fieldSource`, `confirmed` | Enum, Boolean | Có | GBR-PAX-19, GBR-PAX-20 | Hệ thống |

**8. Phi chức năng:** Time-to-task: đo thời gian hoàn tất bước 1 theo số khách, không đặt mục tiêu bằng số · Độ mới dữ liệu: kiểm khi rời ô; dòng "Tên in trên vé" đổi sau mỗi ký tự · Truy cập: chữ từ 16px, WCAG 2.1 AA, lỗi được đọc bằng VoiceOver và TalkBack khi hiện, trạng thái có chữ và biểu tượng, không dựa riêng vào màu.

**9. Acceptance criteria:** AC-PAX-01 → AC-PAX-42, AC-PAX-50 → AC-PAX-61 (tệp tổng quan). AC riêng của màn:

| AC | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|
| AC-SCR-PAX-01-01 | Ô Ngày sinh khối 1 đang chọn, bàn phím số mở | Người dùng gõ 12031988 | Ô hiện 12/03/1988 (UI/UX Notes) |
| AC-SCR-PAX-01-02 | Ô Họ khối 1 đang chọn, bàn phím mở | Người dùng chạm `pax.kb.next` | Focus sang ô Tên đệm và tên, bàn phím không đóng (UI/UX Notes) |
| AC-SCR-PAX-01-03 | Khối 3 có lỗi lệch loại khách, đang ở cuối form | Người dùng bấm `Tiếp tục` | Tiêu đề khối 3 nằm ngay dưới thanh đầu trang; trình đọc màn hình đọc lời lỗi (UI/UX Notes) |

**10. Design system và prompt-seed**

Dùng component đang có trên app Vexere (khối hành khách, ô nhập, nút Nam / Nữ, nút chính). Prototype dựng lại không dùng logo Vexere và có dải chữ "Prototype cho bài take-home, không phải trang của Vexere".

```
Bối cảnh: bước 1 "Nhập thông tin hành khách" của đặt vé máy bay nội địa trên app, đơn 2 người lớn, 1 trẻ em, 1 em bé.
Ràng buộc: điện thoại dọc 360–390px, nút chính nửa dưới cao ≥48px, chữ ≥16px, lỗi có chữ và biểu tượng (không dựa riêng vào màu), chữ lấy nguyên từ bảng i18n pax.*.
Bố cục: dòng tuổi tính vào ngày bay; 4 khối theo thứ tự người lớn, trẻ em, em bé; mỗi khối: tiêu đề có loại khách và khoảng tuổi, hàng nút quét và nói, Họ, Tên đệm và tên, dòng Tên in trên vé, Ngày sinh, Nam/Nữ, ô giấy tờ; khối em bé có dòng đi cùng; khối liên hệ có ô chọn Người liên hệ là Hành khách 1; tổng tiền và nút Tiếp tục ở cuối.
Thành phần: ô nhập có nhãn, chữ lỗi đỏ kèm biểu tượng, cảnh báo cam kèm biểu tượng, nhãn nhỏ Chưa xác nhận, dòng gấp tóm tắt.
Trạng thái phải có: mặc định trống; khối 1 đã gấp; khối 3 lỗi lệch loại khách; khối 1 cảnh báo họ lặp; khối 2 có trường do AI điền chưa xác nhận.
Dữ liệu mẫu (giả): NGUYỄN VĂN MẪU 12/03/1988; TRẦN THỊ MẪU 05/08/1990; NGUYỄN MINH MẪU 02/05/2018; NGUYỄN AN MẪU 10/10/2025.
```

## 4. So sánh trước / sau

| Thay đổi | Trước | Sau | Nguyên nhân gốc | Rule |
|---|---|---|---|---|
| Tiêu đề khối | "Hành khách N" giống nhau `FACT · RA-32` | Ghi loại khách và khoảng tuổi | RC-1 | GBR-PAX-02 |
| Ngày sinh lệch cơ cấu | Hộp "Bạn có thay đổi hành khách ?" sau `Tiếp tục`, không nói khối nào `FACT · RA-48` | Lỗi ngay dưới ô khi rời ô, nói tuổi và loại khách của khối | RC-1, RC-2 | VR-PAX-05, GBR-PAX-07 → GBR-PAX-09 |
| Tên | Họ lặp, tên 1 chữ cái qua bước 1, bị từ chối ở bước 3 `FACT · RA-42, RA-46, RA-52` | Dòng "Tên in trên vé" và cảnh báo mềm tại ô | RC-2 | GBR-PAX-10 → GBR-PAX-14 |
| Số giấy tờ | Chuỗi 7 chữ cái, 11 chữ số không báo lỗi `FACT · RA-44` | Kiểm định dạng khi rời ô; nhãn riêng cho trẻ em | RC-1, RC-2 | GBR-PAX-15, GBR-PAX-16 |
| Người liên hệ | Gõ lại họ tên `FACT · RA-37` | Ô chọn lấy từ Hành khách 1 | RC-3 | GBR-PAX-17 |
| Khối đã xong | Không tự gấp `FACT · RA-32` | Gấp thành dòng tóm tắt | RC-3 | GBR-PAX-18 |
| Chuyển ô | Không có thanh Trước / Sau / Xong `FACT · RA-45` | Có thanh trên bàn phím | RC-3 | UI/UX Notes |

### Ảnh trước / sau và prototype

Prototype bấm được của form nền: [`mockup-nen-c1/form-nen-c1.html`](mockup-nen-c1/form-nen-c1.html) (mở bằng trình duyệt, không cần mạng). Bảng điều khiển bên phải chọn trạng thái của bản đề xuất và của app hiện tại (mô phỏng lại theo ảnh chụp 17/12/2026); gõ thử vào form thì mọi quy tắc ở bảng trên đều chạy.

<img src="mockup-nen-c1/png/10-truoc-sau-hanh-khach-3.png" width="720" alt="Hành khách 3, trước và sau: bên trái khối chỉ ghi Hành khách 3 và không báo gì khi nhập ngày sinh 14 tuổi; bên phải khối ghi Trẻ em 2–11 tuổi và báo lệch ngay dưới ô ngày sinh">

<sub>Cùng một ngày sinh 02/05/2012 (14 tuổi vào ngày bay) ở khối thứ 3, khối dành cho trẻ em. Trái: mô phỏng lại app hiện tại `FACT · R-10, RA-32, RA-48`. Phải: đề xuất C1 (GBR-PAX-02, VR-PAX-05, GBR-PAX-11). Dữ liệu giả.</sub>

<table>
<tr>
<td width="33%"><img src="mockup-nen-c1/png/02-c1-ten-in-tren-ve.png" width="220" alt="Tên in trên vé và cảnh báo họ lặp"><br><sub>"Tên in trên vé" cập nhật sau mỗi ký tự; họ lặp ở ô Tên đệm và tên là cảnh báo mềm (GBR-PAX-11, GBR-PAX-13)</sub></td>
<td width="33%"><img src="mockup-nen-c1/png/04-c1-gap-khoi-lien-he.png" width="220" alt="Khối đã xong tự gấp, người liên hệ lấy từ Hành khách 1"><br><sub>Khối đã xong gấp thành một dòng; "Người liên hệ là Hành khách 1" chép họ tên từ khối 1 (GBR-PAX-17, GBR-PAX-18)</sub></td>
<td width="33%"><img src="mockup-nen-c1/png/09-hien-tai-hop-lech.png" width="220" alt="App hiện tại: hộp Bạn có thay đổi hành khách"><br><sub>Hiện tại: chỉ khi bấm Tiếp tục mới hiện hộp lệch, không nói khối nào `FACT · RA-48`. C1 gỡ hộp này (GBR-PAX-09)</sub></td>
</tr>
</table>

Ảnh đủ 10 trạng thái ở `mockup-nen-c1/png/`.

## 5. Review

| # | Nguyên tắc | Đạt / Chưa | Ví dụ cụ thể |
|---|---|---|---|
| 1 | Phân cấp thị giác | Đạt | Tiêu đề khối ghi loại khách là điểm nhìn đầu tiên của mỗi khối |
| 2 | Nhất quán | Đạt | Lỗi đỏ, cảnh báo cam, cùng vị trí dưới ô cho mọi rule |
| 3 | Tối giản | Chưa | Mỗi khối thêm dòng "Tên in trên vé", hàng nút cách điền và có thể thêm nhãn nguồn: khối dài hơn hiện tại (≈1.160 px `FACT · RA-35`) |
| 4 | Gần nhau | Đạt | Lỗi và cảnh báo nằm ngay dưới ô gây ra |
| 5 | Phản hồi | Đạt | Kiểm khi rời ô; dòng tên đổi theo từng ký tự |
| 6a | Một tay | Chưa | Nút `Tiếp tục` ở cuối form, không cố định `FACT · RA-38`; giữ nguyên trong phạm vi này |
| 6b | Truy cập | Đạt | Chữ từ 16px, có biểu tượng kèm màu, lỗi được đọc |
| 6c | Mất mạng, hết phiên | Đạt | Kiểm tại ô không cần mạng; bước 1 không có đồng hồ |
| 6d | Trạng thái lỗi | Đạt | Mỗi VR và GBR có câu riêng, nói cách sửa |

- **Aesthetic-usability effect:** prototype hi-fi dễ làm người xem bỏ qua việc khối dài thêm; cần đo thời gian hoàn tất bước 1 theo số khách ở TN-1.
- **Automation bias:** người dùng có thể tin dòng "Tên in trên vé" mà không so với giấy tờ; dòng này chỉ phản ánh chữ đã gõ, không kiểm với giấy tờ.
- **Kết luận:** 7/9 · việc sửa quan trọng nhất: rút chiều cao khối (gộp hàng nút cách điền vào tiêu đề khối khi màn hẹp), kiểm bằng test người dùng.
- **Reviewer:** AI đóng vai, chưa phải phản biện bởi người thật.

## Decision Log

| # | Liên quan | Quyết định vẽ | Lý do | Ngày |
|---|---|---|---|---|
| DL-WF-PAX-01 | E17 | Giữ nút `Tiếp tục` ở cuối form, không cố định | Đổi vị trí nút chính là thay đổi ngoài Pain Anchor; tách để TN-1 chỉ đo C1 | 2026-12-19 |
| DL-WF-PAX-02 | E4 | Hàng nút cách điền đặt trong từng khối, không đặt một lần đầu form | Nút gắn với khối thì giá trị đọc được vào đúng khối người dùng đang điền; quét một ảnh nhiều người xử lý ở PRD-SCN | 2026-12-19 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 0.1 | 2026-12-19 | Bản nháp đầu | Đặc tả màn nền cho hai prototype dùng chung |
| 1.3 | 2026-12-20 | Luồng: giá trị AI chỉ vào trường trống (GBR-PAX-23). E11 thêm nhãn nhóm `pax.label.gender`; E16 trỏ GBR-PAX-34; ma trận thêm `pax.error.nameNoLetter` và tên liên hệ chưa xác nhận; AC tới AC-PAX-59. Số phiên bản nhảy lên 1.3 để khớp tệp tổng quan | Audit nhanh bản 1.2 (N-01, N-04, N-12, N-13); quyết định của tôi ngày 20/12/2026; đi cùng tệp tổng quan 1.3 |
| 1.3.1 | 2026-12-20 | E16 và ma trận trạng thái: bỏ chọn liên hệ theo GBR-PAX-37, khoá `pax.error.unconfirmedContact` cho khối liên hệ; AC tới AC-PAX-61; `title` bỏ gạch dài | Audit nhanh bản 1.3 (N-18 và nhận xét thêm); đi cùng tệp tổng quan 1.3.1 |
| 1.3.5 | 2026-12-21 | Mục 4: thêm cặp ảnh trước / sau cho dòng "Tiêu đề khối" (ảnh app Vexere đã che, `FACT · RA-32`; ảnh prototype, GBR-PAX-02, GBR-PAX-06). Mục 2: danh mục kiểm của sơ đồ tách mỗi mục một dòng, giữ nguyên chữ. H1 bỏ gạch dài, khớp `title`. Số phiên bản nhảy lên 1.3.5 để khớp bộ tài liệu. Sửa lần 2 trước khi nộp: bảng luồng hiện tại (mục 1) dẫn số ảnh của phụ lục bằng chứng discovery, file 02, mục 10, thay cho số ảnh gốc không có trong bộ nộp | Rà soát trước khi nộp: lần 1, nền C1 chưa có ảnh trước / sau và danh mục kiểm của sơ đồ viết dồn; lần 2, bảng luồng hiện tại dẫn ảnh không có trong bộ nộp |
| 1.3.6 | 2026-12-23 | Bỏ mã quyết định, câu hỏi và bước làm bài không tra được trong bộ nộp; lý do lựa chọn viết lại thành câu của tác giả. Không đổi quy tắc. Mục 4: thay cặp ảnh bằng ảnh trước / sau của Hành khách 3 và ba ảnh từ prototype riêng của form nền (`mockup-nen-c1/`). | Người đọc bài không tra được các mã này |
