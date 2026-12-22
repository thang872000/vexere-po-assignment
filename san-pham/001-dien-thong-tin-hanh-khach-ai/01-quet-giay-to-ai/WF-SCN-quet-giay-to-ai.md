---
title: "Quét giấy tờ bằng AI, xử lý trong nước: luồng và đặc tả màn hình"
code: SCN
prd: "PRD-SCN-quet-giay-to-ai.md"
status: draft
version: "1.3.6"
date_created: 2026-12-19
date_updated: 2026-12-23
---

# Quét giấy tờ bằng AI, xử lý trong nước: luồng và đặc tả màn hình

> Số hiệu màn mang tiền tố `SCR-SCN`. Rule trích từ `PRD-SCN-quet-giay-to-ai.md` và `../mod-dien-thong-tin-hanh-khach-ai-overview.md`; file này không đặt rule riêng.

> Chữ giao diện lấy nguyên từ `### i18n` của PRD-SCN (khoá `scan.*`) và của overview (khoá `pax.*`). Prototype: `mockup/quet-giay-to-ai.html`, mở từng trạng thái bằng `#state=<tên>` (bảng ở cuối mục 3).

## 1. Luồng hiện tại

Đơn mẫu 2 người lớn, 1 trẻ em, 1 em bé trên app iOS, ngày 17/12/2026. Hiện app không có cách điền nào ngoài gõ và "Chọn nhanh từ danh sách đã lưu". Cột cảm xúc là ước lượng của người phân tích `ASSUMPTION`.

| # | Bước | Màn / ảnh | Cảm xúc (–2…+2) | Điểm gãy | Nhãn |
|---|---|---|---|---|---|
| 1 | Vào bước 1; "Chọn nhanh từ danh sách đã lưu" báo 0/4 với khách chưa lưu ai | Ảnh 1, Ảnh 2 | 0 | Không có cách điền nào khác ngoài gõ | FACT · RA-29 |
| 2 | Lấy thông tin người đi cùng: tìm thẻ, ảnh hoặc tin nhắn, rồi quay lại app | Không có ảnh | –1 | Chuyển qua lại giữa app và nơi lưu thông tin | ASSUMPTION |
| 3 | Gõ 19 ô cho 4 khách; bàn phím che khoảng 70% form | Ảnh 4, Ảnh 5, Ảnh 7 | –1 | Gõ lại từng chữ số của số định danh 12 số | FACT · RA-35, RA-45 |
| 4 | Gõ ngày sinh và số giấy tờ; ô giấy tờ không kiểm định dạng | Ảnh 5, Ảnh 6 | –1 | Gõ thiếu một chữ số không bị báo | FACT · RA-43, RA-44 |
| 5 | Bấm `Tiếp tục`; ngày sinh lệch cơ cấu thì gặp hộp "Bạn có thay đổi hành khách ?" | Ảnh 8 (lần 11:56) | –2 | Không nói khối nào lệch | FACT · RA-48 |
| 6 | Tên sai bị từ chối ở đầu bước 3 | Ảnh 10 | –2 | Tìm lại vé, gõ lại cả đoàn | FACT · RA-52 |

Số ảnh theo phụ lục bằng chứng discovery, mục 10.

## 2. Luồng mới

Một người dùng (người đặt), một thiết bị (app trên điện thoại). Desktop không có nút quét (SCR-SCN-05, BR-SCN-01).

```mermaid
flowchart TD
  Start([Bắt đầu: ở bước 1, khối N còn trống]) --> S1[SCR-SCN-01: bấm Quét giấy tờ trong khối N]
  S1 --> F{flag_pax_scan_image bật? BR-SCN-02}
  F -- Có --> S6[SCR-SCN-06: Chọn cách quét]
  F -- Không --> CA
  S6 -- Quét mã QR trên thẻ --> CA{Đã có đồng ý bản A? BR-SCN-03}
  S6 -- Chụp ảnh / Chọn ảnh có sẵn --> CB{Đã có đồng ý bản B? BR-SCN-03}
  CA -- Chưa --> S2A[SCR-SCN-02: đồng ý bản A]
  CB -- Chưa --> S2B[SCR-SCN-02: đồng ý bản B]
  S2A --> S3
  CA -- Có --> S3[SCR-SCN-03: camera quét mã QR]
  S2B --> SRC
  CB -- Có --> SRC{Nguồn ảnh}
  SRC -- Chụp --> S7[SCR-SCN-07: khung chụp]
  SRC -- Thư viện --> PK[Bộ chọn ảnh của hệ điều hành]
  S3 -- Quyền camera bị từ chối --> E1[/scan.error.cameraDenied: Mở Cài đặt, Nhập tay, Chọn ảnh có sẵn · BR-SCN-05/]
  S3 -- Mã không phải của thẻ --> E2[/scan.error.unrecognized, quét tiếp · BR-SCN-07/]
  E2 --> S3
  S3 -- Quá scanTimeoutSec --> E3[/scan.camera.noCode: Nhập tay, Chụp ảnh · BR-SCN-08/]
  S3 -- Đọc được, giải mã trên máy --> T{Tuổi khớp loại khách của khối N? BR-SCN-26}
  T -- Có --> R1[SCR-SCN-04 dạng một khối]
  T -- Không --> E4[/Lỗi nghiệp vụ: scan.review.wrongBlock, chọn khối trống cùng loại hoặc vẫn điền · BR-SCN-26, BR-SCN-27/]
  E4 --> R1
  S7 --> NET{Có mạng? BR-SCN-11}
  PK --> NET
  NET -- Không --> E5[/scan.error.offline: Thử lại, Nhập tay; ảnh đã xoá/]
  NET -- Có --> RD[SCR-SCN-07: AI đang đọc ảnh, máy chủ tại Việt Nam]
  RD -- Quá scanAiTimeoutSec --> E6[/scan.error.aiTimeout · BR-SCN-12/]
  RD -- Ảnh mờ --> E7[/scan.error.blurry · BR-SCN-14/]
  RD -- Không có hành khách --> E8[/scan.error.noPassenger · BR-SCN-15/]
  RD -- Có bản ghi --> G[Gán khối theo loại khách · BR-SCN-28 → BR-SCN-30]
  G --> R2[SCR-SCN-04 dạng nhiều người]
  R2 -. Người thừa, thiếu ngày sinh, CMND .-> NF[/Nhóm Chưa điền · BR-SCN-21, BR-SCN-29, BR-SCN-30/]
  R1 --> CF{Còn trường gắn cờ chưa chạm? BR-SCN-34}
  R2 --> CF
  CF -- Còn --> R1
  CF -- Hết --> OK[Xác nhận: điền khối, confirmed = true · BR-SCN-35]
  R1 -- Điền trước, kiểm sau --> LT[Điền khối, confirmed = false · BR-SCN-36]
  R2 -- Điền trước, kiểm sau --> LT
  LT --> S1
  S1 -- Kiểm tra thông tin đã quét · BR-SCN-36 --> RA[SCR-SCN-04 mở lại: một thẻ, giá trị đang có trong khối, chưa có lựa chọn nào · BR-SCN-43]
  RA -- Xác nhận --> OK2[Trường đã bỏ bị xoá khỏi ô; trường còn lại confirmed = true · BR-SCN-42]
  RA -- Huỷ --> S1
  OK2 --> S1
  R1 -- Quét lại · BR-SCN-39 --> S3
  R2 -- Quét lại · BR-SCN-39 --> S6
  E1 --> MAN[Nhập tay: focus ô trống đầu tiên · BR-SCN-37]
  E3 --> MAN
  E5 --> MAN
  E6 --> MAN
  E7 --> S6
  E8 --> S6
  OK --> End([Hoàn thành: khối đã điền đúng loại khách, đã xác nhận; quay lại SCR-SCN-01])
  MAN --> End2([Kết thúc: người dùng gõ tay trên form])
```

- [x] Start, End rõ
- [x] ≥1 nhánh
- [x] ≥1 lỗi nghiệp vụ (lệch loại khách, CMND, người thừa)
- [x] đường mất mạng (trường hợp B; trường hợp A chạy không cần mạng)
- [x] một người dùng, một thiết bị
- Hết phiên: bước 1 không có đồng hồ giữ chỗ `FACT · RA-54`; không áp dụng.
- Dữ liệu đã nhập khi lỗi: khối giữ nguyên giá trị đang có; lượt quét lỗi không ghi gì vào khối (BR-SCN-37, GBR-PAX-23).

## 3. Màn hình

### SCR-SCN-01 — Thay đổi trên form nền SCR-PAX-01

Màn nền đặc tả ở `../WF-PAX-form-nen.md`, SCR-PAX-01. Mục này chỉ ghi phần khác.

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-01 (thay đổi trên SCR-PAX-01) |
| Thiết bị, hướng | Điện thoại dọc, app iOS, Android |
| Vai trò | Khách chưa đăng nhập và đã đăng nhập (Permission Matrix của overview) |
| US liên kết | US-SCN-01, US-SCN-07 |
| Flow | Mục 2, nút `SCR-SCN-01` |
| Phiên bản | v1.3.1 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Khi đang ở khối của một người, người đặt muốn chọn quét thay vì gõ, rồi thấy rõ khối nào đã điền từ giấy tờ. Bối cảnh: một tay cầm máy, tay kia cầm thẻ hoặc đang mở ảnh người thân gửi. Tần suất: mỗi khối tối đa một lượt quét thành công.

**3. Bố cục và phân cấp thị giác:** Như SCR-PAX-01. Trong mỗi khối, hàng nút cách điền (E4) nằm ngay dưới tiêu đề khối; nút "Quét giấy tờ" đứng đầu hàng. Khối đã điền từ giấy tờ có nhãn nguồn cạnh tiêu đề.

**4. Bảng Element (chỉ phần khác SCR-PAX-01)**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E4a | Nút "Quét giấy tờ" | `scan.action.start`, biểu tượng camera; mở SCR-SCN-06 hoặc SCR-SCN-03 | BR-SCN-01, BR-SCN-02 | Nút phụ viền, cao 48px |
| E13a | Nhãn nguồn | `pax.badge.source.scan` cạnh tiêu đề khối sau xác nhận | BR-SCN-35, UI/UX Notes của PRD-SCN | Nhãn nhỏ (E13 của SCR-PAX-01) |
| E13b | Nhãn chưa xác nhận | `pax.badge.unconfirmed` cạnh nhãn ô sau "Điền trước, kiểm sau" | BR-SCN-36, GBR-PAX-20 | Nhãn nhỏ cam |
| E19 | Nút "Kiểm tra thông tin đã quét" | `scan.action.reviewAgain`; mở lại SCR-SCN-04 cho khối; mất khi mọi trường của khối được xác nhận | BR-SCN-36 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Mỗi khối có nút "Quét giấy tờ" | BR-SCN-01 |
| Loading | Không áp dụng trên form; trạng thái chờ ở SCR-SCN-07 | BR-SCN-11 |
| Success | Khối có giá trị đã xác nhận, nhãn "Điền từ giấy tờ"; khối đủ và sạch thì gấp | BR-SCN-35, GBR-PAX-18 |
| Exception: chưa xác nhận | Nhãn "Chưa xác nhận", nút "Kiểm tra thông tin đã quét"; `Tiếp tục` giữ lại với `pax.error.unconfirmed` | BR-SCN-36, GBR-PAX-21 |
| Exception: giá trị quét lệch loại khách | `pax.error.ageMismatch` dưới ô ngày sinh | BR-SCN-26, GBR-PAX-22 |
| Exception: trường để trống | `pax.hint.fillManually` dưới ô | BR-SCN-17, GBR-PAX-24 |
| Mất mạng | Nút quét vẫn hiện; trường hợp A chạy được; trường hợp B báo ở SCR-SCN-07 | BR-SCN-06, BR-SCN-11 |
| Cờ hoặc nền tảng không đủ điều kiện | Form nền, không có nút quét | BR-SCN-01 |

**6. Dữ liệu mẫu (giả):** Bối cảnh chung của AC ở PRD-SCN (HK1 → HK4).

**7. Trường và validation:** như SCR-PAX-01 mục 7; nguồn "Tự điền (quét)" ghi `fieldSource` `scan_qr` hoặc `scan_image` (GBR-PAX-19).

**8. Phi chức năng:** Time-to-task: thời gian mỗi khối theo Success Metrics của PRD-SCN · Độ mới dữ liệu: giá trị vào khối ngay khi xác nhận · Truy cập: nút quét có nhãn đọc được `scan.a11y.startFor` ("Quét giấy tờ cho Hành khách {n} · {type}"); vùng chạm 48px.

**9. Acceptance criteria:** AC-SCN-01, AC-SCN-02, AC-SCN-44, AC-SCN-47, AC-SCN-48, AC-SCN-57, AC-SCN-59, AC-SCN-62 (PRD-SCN).

**10. Design system và prompt-seed:** component của SCR-PAX-01; thêm nút phụ có biểu tượng.

```
Bối cảnh: bước 1 nhập thông tin hành khách, đặt vé máy bay nội địa trên app, đơn 2 người lớn, 1 trẻ em, 1 em bé.
Ràng buộc: điện thoại dọc 390px, nút cao ≥48px, chữ ≥16px, trạng thái có chữ và biểu tượng; chữ lấy nguyên từ i18n pax.* và scan.*.
Bố cục: như SCR-PAX-01; trong mỗi khối, ngay dưới tiêu đề là nút "Quét giấy tờ" có biểu tượng camera.
Thành phần: nhãn "Điền từ giấy tờ", nhãn "Chưa xác nhận", nút chữ "Kiểm tra thông tin đã quét".
Trạng thái phải có: bốn khối trống; khối 1 điền từ giấy tờ đã xác nhận; khối 1 chưa xác nhận.
Dữ liệu mẫu (giả): NGUYỄN VĂN MẪU 12/03/1988 Nam 001099000000.
```

### SCR-SCN-02 — Màn đồng ý (bản A, bản B)

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-02 |
| Thiết bị, hướng | Điện thoại dọc, app |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | US-SCN-08 |
| Flow | Mục 2, nút `SCR-SCN-02` |
| Phiên bản | v1.3.5 · 2026-12-21 |

**2. Mục tiêu và bối cảnh (JTBD):** Trước lần quét đầu, người đặt muốn biết hình hay ảnh đi đâu, ai thấy, có bị lưu không, rồi mới quyết định dùng. Bối cảnh: thường là người đặt hộ cầm ảnh của người khác. Tần suất: một lần cho mỗi trường hợp trên mỗi thiết bị, và mỗi khi văn bản đổi phiên bản.

**3. Bố cục và phân cấp thị giác:** Màn toàn trang. Trên xuống: tiêu đề `scan.consent.title` → danh sách 3 hoặc 4 dòng có biểu tượng → ô đồng ý → nút `scan.action.begin` ở đáy → nút chữ `scan.action.cancel`.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề | `scan.consent.title` | GBR-PAX-25 | Tiêu đề màn |
| E2 | Dòng nơi xử lý | Bản A: `scan.consent.qrWhat`. Bản B: `scan.consent.imageWhat` | BR-SCN-03, GBR-PAX-27, GBR-PAX-28 | Dòng có biểu tượng |
| E3 | Dòng thông tin người khác | Chỉ bản B: `scan.consent.imageOthers` | BR-SCN-04 | Dòng có biểu tượng |
| E4 | Dòng trường được giữ | `scan.consent.keep` | GBR-PAX-29 | Dòng có biểu tượng |
| E5 | Dòng màn soát | `scan.consent.review` | GBR-PAX-20 | Dòng có biểu tượng |
| E6 | Ô đồng ý | Bản A: `scan.consent.checkboxQr`. Bản B: `scan.consent.checkboxImage`. Mặc định không chọn | BR-SCN-04, GBR-PAX-25 | Ô chọn, vùng chạm 48px |
| E7 | Nút "Bắt đầu quét" | `scan.action.begin`; hoạt động khi E6 đã chọn | GBR-PAX-25, GBR-PAX-26 | Nút chính |
| E8 | Nút "Huỷ" | `scan.action.cancel`; về form, không lưu đồng ý | BR-SCN-37 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | E6 không chọn, E7 mờ và không hoạt động | GBR-PAX-25 |
| Loading | Không áp dụng: lưu `consentRecord` không chặn người dùng | GBR-PAX-26 |
| Success | Lưu `consentRecord`, mở SCR-SCN-03 (bản A) hoặc nguồn ảnh (bản B) | BR-SCN-03 |
| Exception: văn bản đổi phiên bản | Màn hiện lại dù đã từng đồng ý | GBR-PAX-26 |
| Mất mạng | Không ảnh hưởng tới việc hiện màn; bản ghi đồng ý gửi lên máy chủ khi có mạng | GBR-PAX-26 |

**6. Dữ liệu mẫu (giả):** không có dữ liệu hành khách.

**7. Trường và validation**

| Trường | Kiểu | Bắt buộc | Validation | Nguồn |
|---|---|---|---|---|
| Ô đồng ý | Boolean | Có, để bắt đầu | GBR-PAX-25 | Người dùng chọn |
| `consentRecord` | Bản ghi | Có | GBR-PAX-26, BR-SCN-03 | Hệ thống |

**8. Phi chức năng:** Time-to-task: đo bằng `scan_consent_result`; không đặt mục tiêu · Độ mới dữ liệu: phiên bản văn bản lấy từ `consentTextVersion.scanQr`, `consentTextVersion.scanImage` · Truy cập: cả dòng chữ của ô đồng ý là vùng chạm; chữ 16px.

**9. Acceptance criteria:** AC-SCN-05, AC-SCN-06, AC-SCN-07 (PRD-SCN); AC-PAX-43 → AC-PAX-45 (overview).

**10. Design system và prompt-seed**

```
Bối cảnh: màn hỏi đồng ý trước lần quét giấy tờ đầu tiên trong app đặt vé máy bay; bản B dành cho ảnh có thể chứa thông tin người khác.
Ràng buộc: điện thoại dọc 390px; nút chính ở đáy cao ≥48px; ô đồng ý không chọn sẵn; chữ lấy nguyên từ i18n scan.consent.*.
Bố cục: tiêu đề; 3 dòng (bản A) hoặc 4 dòng (bản B) có biểu tượng; ô đồng ý; nút Bắt đầu quét; nút chữ Huỷ.
Trạng thái phải có: chưa chọn ô (nút mờ); đã chọn ô.
```

### SCR-SCN-03 — Camera quét mã QR (trường hợp A)

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-03 |
| Thiết bị, hướng | Điện thoại dọc, app |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | US-SCN-01, US-SCN-07 |
| Flow | Mục 2, nút `SCR-SCN-03` |
| Phiên bản | v1.2 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Người đặt đưa mã QR của thẻ vào khung để lấy thông tin của một người mà không gõ. Bối cảnh: cầm thẻ một tay, điện thoại một tay; ánh sáng trong nhà. Tần suất: mỗi người lớn có thẻ một lượt.

**3. Bố cục và phân cấp thị giác:** Hình camera toàn màn, nền tối. Trên: nút `scan.action.cancel` và dòng `scan.camera.scanningFor`. Giữa: khung vuông. Dưới khung: `scan.camera.hint`. Đáy: nút `scan.action.manual`.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Dòng đang quét cho ai | `scan.camera.scanningFor` với số khối và loại khách | GBR-PAX-02 | Chữ trắng trên nền tối |
| E2 | Khung quét | Vùng giải mã; rung nhẹ khi đọc được | BR-SCN-06 | Khung vuông |
| E3 | Gợi ý | `scan.camera.hint` | UI/UX Notes | Chữ |
| E4 | Lỗi mã | `scan.error.unrecognized`, ẩn sau khi đọc được mã khác | BR-SCN-07 | Hộp báo trên khung |
| E5 | Không thấy mã | `scan.camera.noCode` kèm nút `scan.method.photo` | BR-SCN-08 | Hộp báo đáy |
| E6 | Quyền camera bị từ chối | `scan.error.cameraDenied` kèm `scan.action.openSettings`, `scan.action.manual`, và `scan.method.library` khi `flag_pax_scan_image` bật | BR-SCN-05 | Màn báo thay hình camera |
| E7 | Nút "Nhập tay" | `scan.action.manual` | BR-SCN-37 | Nút phụ, cao 48px |
| E8 | Nút "Huỷ" | `scan.action.cancel`; đóng camera, về form, khối không đổi | BR-SCN-37 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Camera chạy, khung trống | BR-SCN-06 |
| Loading | Chờ quyền camera lần đầu: hộp xin quyền của hệ điều hành | BR-SCN-05 |
| Success | Đọc được mã của thẻ: mở SCR-SCN-04 dạng một khối | BR-SCN-06, BR-SCN-09 |
| Exception: mã không phải của thẻ | E4, tiếp tục quét | BR-SCN-07 |
| Exception: không thấy mã sau `scanTimeoutSec` | E5 | BR-SCN-08 |
| Exception: quyền camera bị từ chối | E6 | BR-SCN-05 |
| Mất mạng | Không ảnh hưởng: giải mã trên thiết bị | BR-SCN-06 |

**6. Dữ liệu mẫu (giả):** G1 (CCCD gắn chip của HK1), G7 (CCCD của NGUYỄN HOÀNG MẪU, 14 tuổi), G12 (mã QR trang web).

**7. Trường và validation:** không có ô nhập; chuỗi giải mã được so với `scanQrFormats` (BR-SCN-07).

**8. Phi chức năng:** Time-to-task: `scan_code_detected.durationSec` · Độ mới dữ liệu: không áp dụng, không có dữ liệu từ máy chủ · Truy cập: trình đọc màn hình đọc E1, E3; khi đọc được mã thì đọc `scan.a11y.codeRead` ("Đã đọc được thẻ").

**9. Acceptance criteria:** AC-SCN-08 → AC-SCN-13, AC-SCN-49, AC-SCN-50, AC-SCN-53 (PRD-SCN).

**10. Design system và prompt-seed**

```
Bối cảnh: camera trong app quét mã QR trên CCCD gắn chip hoặc thẻ căn cước để điền một khối hành khách.
Ràng buộc: điện thoại dọc 390px; nền tối; nút Nhập tay cao ≥48px ở đáy; chữ ≥16px; lỗi có chữ và biểu tượng.
Bố cục: trên là Huỷ và dòng "Đang quét cho Hành khách 1 · Người lớn"; giữa là khung vuông; dưới là gợi ý; đáy là Nhập tay.
Trạng thái phải có: đang quét; mã không phải của thẻ; không thấy mã sau 20 giây; quyền camera bị từ chối.
```

### SCR-SCN-04 — Màn soát (dạng một khối, dạng nhiều người)

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-04 |
| Thiết bị, hướng | Điện thoại dọc, app |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | US-SCN-02 → US-SCN-06 |
| Flow | Mục 2, nút `SCR-SCN-04` (R1 dạng một khối, R2 dạng nhiều người) |
| Phiên bản | v1.3.1 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Người đặt xem máy đọc được gì, chạm vào chỗ máy chưa chắc, chọn khối cho từng người, rồi điền vào form trong một lần xác nhận. Bối cảnh: đang so màn với thẻ hoặc ảnh. Tần suất: mỗi lượt quét một lần.

**3. Bố cục và phân cấp thị giác:** Màn toàn trang. Trên: `scan.review.title` và nút chữ `scan.action.cancel`, dòng nguồn (`scan.review.source.qr` hoặc `scan.review.source.image`). Dạng nhiều người thêm `scan.review.found` và, khi có người thừa, hộp `scan.review.extraPeople`. Giữa: thẻ bản ghi; mỗi thẻ có dòng khối được gán, họ tên, dòng "Tên in trên vé", ngày sinh, giới tính, số giấy tờ. Cuối danh sách: nhóm `scan.review.notFilledTitle`. Đáy cố định: dòng `scan.review.mustCheck` khi còn trường gắn cờ, nút chính, nút phụ `scan.action.later`, nút chữ `scan.action.rescan`.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề, nguồn | `scan.review.title`; `scan.review.source.qr` hoặc `scan.review.source.image` | BR-SCN-35 | Tiêu đề màn |
| E2 | Số người đọc được | Dạng nhiều người: `scan.review.found` | BR-SCN-16 | Chữ phụ |
| E3 | Hộp người thừa | `scan.review.extraPeople`; điều kiện hiện sau khi đổi khối ở UI/UX Notes của PRD-SCN | BR-SCN-30, BR-SCN-31 | Hộp cam có biểu tượng |
| E4 | Dòng khối được gán | `scan.review.assignedTo`; chạm `scan.review.chooseBlock` mở danh sách mọi khối | BR-SCN-28, BR-SCN-31 | Ô chọn |
| E5 | Trường của bản ghi | Nhãn ô theo `pax.label.*` (dòng giới tính dùng `pax.label.gender`), giá trị đọc được; chạm mở `scan.review.fieldOk`, `scan.review.fieldClear`. Ở màn mở lại, `scan.review.fieldClear` xoá giá trị khỏi ô khi xác nhận | BR-SCN-33, BR-SCN-42 | Dòng chạm được |
| E6 | Cờ chưa chắc | Viền cam, biểu tượng, chữ `scan.review.lowConfidence` | BR-SCN-20 | Nhãn cảnh báo |
| E7 | Cờ họ 2 chữ | Viền cam, biểu tượng, chữ `scan.review.checkSurname` | BR-SCN-24 | Nhãn cảnh báo |
| E8 | Giá trị trống | `pax.hint.fillManually` | BR-SCN-17, GBR-PAX-24 | Chữ phụ |
| E9 | Tên in trên vé | `pax.label.ticketName` | GBR-PAX-10, GBR-PAX-11 | Chữ phụ đậm |
| E10 | Giá trị đang có | Khi trường của khối được gán đã có giá trị khác giá trị đọc được (do người dùng gõ hay do AI điền): `scan.review.currentValue` và ô chọn `pax.action.replace`. Không chọn thì trường giữ giá trị đang có | GBR-PAX-23, GBR-PAX-35 | Dòng phụ và ô chọn |
| E11 | Hộp sai khối | Dạng một khối: `scan.review.wrongBlock`, nút `scan.review.moveTo` cho mỗi khối trống cùng loại, nút `scan.review.keepBlock`; không có khối khớp thì `scan.review.noMatchingBlock`. E15 và E16 khoá tới khi người dùng chọn một nút trong hộp. Dạng nhiều người: khi người dùng chọn cho một bản ghi khối khác loại khách, thẻ của bản ghi hiện `scan.review.wrongBlock` ngay dưới E4, không khoá nút | BR-SCN-26, BR-SCN-27, BR-SCN-40, BR-SCN-41 | Hộp cam có biểu tượng |
| E12 | Nút bỏ người | `scan.review.remove` | BR-SCN-32 | Nút chữ |
| E13 | Nhóm Chưa điền | `scan.review.notFilledTitle`; thẻ ghi lý do `scan.review.reason.noDob`, `scan.review.noMatchingBlock` hoặc `scan.error.cmndExpired`. Thẻ bị đẩy khỏi khối khi người dùng chọn khối đó cho bản ghi khác không có dòng lý do, chỉ có nút `scan.review.chooseBlock` | BR-SCN-21, BR-SCN-29, BR-SCN-30, BR-SCN-31 | Danh sách thẻ mờ |
| E14 | Dòng còn phải kiểm | `scan.review.mustCheck` | BR-SCN-34 | Chữ cam có biểu tượng |
| E15 | Nút chính | Dạng một khối, hoặc dạng nhiều người chỉ còn 1 bản ghi được gán: `pax.action.confirm`. Dạng nhiều người từ 2 bản ghi được gán: `scan.review.confirmAll` với số bản ghi đó, và mỗi thẻ có thêm nút `pax.action.confirm` riêng để xác nhận từng người. Không còn bản ghi nào được gán (ví dụ chỉ có CMND): nút chính là `scan.action.manual` | BR-SCN-34, BR-SCN-35, BR-SCN-37 | Nút chính cao 48px; nút của thẻ là nút viền cao 48px |
| E16 | Nút "Điền trước, kiểm sau" | `scan.action.later` | BR-SCN-36 | Nút phụ |
| E17 | Nút "Quét lại" | `scan.action.rescan`; mở SCR-SCN-03 (trường hợp A) hoặc SCR-SCN-06 (trường hợp B) | BR-SCN-37, BR-SCN-39 | Nút chữ |
| E18 | Nút "Huỷ" | `scan.action.cancel` ở thanh trên; đóng màn soát, không ghi giá trị nào; khối giữ giá trị đang có | BR-SCN-37 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default (dạng một khối) | Một thẻ, nguồn mã QR, nút "Xác nhận" hoạt động | BR-SCN-09, BR-SCN-35 |
| Default (dạng nhiều người) | Thẻ bản ghi theo thứ tự trong ảnh, mỗi thẻ ghi khối được gán | BR-SCN-16, BR-SCN-28 |
| Empty | Không áp dụng: lượt không có bản ghi dừng ở SCR-SCN-07 | BR-SCN-15 |
| Loading | Không áp dụng: màn mở khi đã có kết quả | BR-SCN-11 |
| Success | Xác nhận: về SCR-SCN-01, khối có nhãn "Điền từ giấy tờ" | BR-SCN-35 |
| Exception: trường chưa chắc | E6; E15 khoá, E14 hiện số trường còn lại | BR-SCN-20, BR-SCN-34 |
| Exception: họ 2 chữ | E7; E15 khoá tới khi chạm | BR-SCN-24, BR-SCN-34 |
| Exception: trường trống | E8 | BR-SCN-17 |
| Exception: giấy tờ lệch loại khách của khối (A) | E11 | BR-SCN-26 |
| Exception: không có khối trống cùng loại (A) | E11 với `scan.review.noMatchingBlock` | BR-SCN-27 |
| Exception: người thừa (B) | E3, thẻ ở E13 | BR-SCN-30 |
| Exception: thiếu ngày sinh (B) | Thẻ ở E13 với `scan.review.reason.noDob` | BR-SCN-29 |
| Exception: CMND (B) | Thẻ ở E13 với `scan.error.cmndExpired`, không có E4 | BR-SCN-21 |
| Exception: không còn bản ghi nào được gán (chỉ có CMND, hoặc mọi người đã bị bỏ) | E15 là `scan.action.manual`; không có E16 | BR-SCN-21, BR-SCN-37 |
| Exception: bản ghi gán vào khối khác loại khách (B) | `scan.review.wrongBlock` trong thẻ của bản ghi; E15 vẫn hoạt động | BR-SCN-41 |
| Exception: khối đã có giá trị | E10 cho trường có giá trị khác giá trị đọc được; trường có giá trị trùng giữ nguyên, không hiện E10. Khi người dùng quét lại đúng giấy tờ vào khối đang chờ xác nhận sau "Điền trước, kiểm sau", trường trùng chuyển `confirmed = true` khi xác nhận; các trường hợp khác chờ OQ-SCN-10 | GBR-PAX-23, GBR-PAX-35, BR-SCN-35, BR-SCN-36 |
| Mở lại bằng "Kiểm tra thông tin đã quét" | Một thẻ của khối đó với giá trị đang có trong khối, chưa có lựa chọn `scan.review.fieldOk`, `scan.review.fieldClear` nào của lượt soát trước; E6, E7 chỉ ở trường còn chưa xác nhận; không có E2, E3, nút chọn khối của E4, E10, E12, E16, E17; E15 là `pax.action.confirm`: trường đã chọn `scan.review.fieldClear` bị xoá khỏi ô, trường còn lại chuyển `confirmed = true`; E18 đóng màn, khối giữ giá trị chưa xác nhận | BR-SCN-36, BR-SCN-42, BR-SCN-43 |
| Mất mạng | Không ảnh hưởng: bản ghi đã nằm trên thiết bị | BR-SCN-22 |

**6. Dữ liệu mẫu (giả):** G1, G3, G6, G7 (dạng một khối); G8, G9 (dạng nhiều người); G5, G13 (nhóm Chưa điền). Chi tiết ở Bối cảnh chung của PRD-SCN.

**7. Trường và validation**

| Trường | Kiểu | Bắt buộc | Validation | Nguồn |
|---|---|---|---|---|
| Năm trường của bản ghi | Như `scanRecord.fields` | Không: trường trống được giữ trống | Không kiểm ở màn này; VR-PAX-01 → VR-PAX-09 chạy khi giá trị vào khối (GBR-PAX-22) | Tự điền (quét) |
| Khối được gán | Ref → `paxIndex` | Có với bản ghi được điền | BR-SCN-28, BR-SCN-31 | Hệ thống gán, người dùng đổi |

**8. Phi chức năng:** Time-to-task: từ lúc màn mở tới `scan_review_action` `confirm` hoặc `confirm_all` · Độ mới dữ liệu: giá trị là kết quả của lượt hiện tại; mở lại bằng "Kiểm tra thông tin đã quét" mang giá trị đang có trong khối (BR-SCN-36); bản ghi nằm trong bộ nhớ của app (BR-SCN-44) · Truy cập: trình đọc màn hình đọc số trường còn phải kiểm khi người dùng chạm nút đang khoá; mỗi cờ có chữ, không dựa riêng vào màu.

**9. Acceptance criteria:** AC-SCN-10, AC-SCN-21 → AC-SCN-28, AC-SCN-30 → AC-SCN-48, AC-SCN-50, AC-SCN-52, AC-SCN-54, AC-SCN-55, AC-SCN-57 → AC-SCN-63 (PRD-SCN); AC-PAX-40, AC-PAX-41, AC-PAX-59 (overview).

**10. Design system và prompt-seed**

```
Bối cảnh: màn soát sau khi quét mã QR trên thẻ (một khối) hoặc sau khi AI đọc một ảnh ghi chú có nhiều hành khách, trong app đặt vé máy bay.
Ràng buộc: điện thoại dọc 390px; nút chính cố định ở đáy, cao ≥48px; chữ ≥16px; trường chưa chắc có viền cam, biểu tượng và chữ; chữ lấy nguyên từ i18n scan.review.* và pax.*.
Bố cục: tiêu đề, nút chữ Huỷ và dòng nguồn; (nhiều người) số người đọc được và hộp người thừa; thẻ bản ghi có dòng "Điền vào: Hành khách n · loại", họ tên, Tên in trên vé, ngày sinh, giới tính, số giấy tờ; nhóm Chưa điền ở cuối; đáy là dòng còn phải kiểm, Xác nhận, Điền trước kiểm sau, Quét lại.
Trạng thái phải có: một khối hợp lệ; một khối sai loại khách; bốn người gán đủ; năm người, một người thừa; trường chưa chắc chưa chạm (nút khoá); họ 2 chữ; giá trị đang có và Thay thông tin đã nhập; CMND trong nhóm Chưa điền; một bản ghi bị chuyển sang khối khác loại khách; mở lại bằng Kiểm tra thông tin đã quét.
Dữ liệu mẫu (giả): HK1 → HK4 của Bối cảnh chung; LÊ VĂN MẪU 20/11/1975.
```

### SCR-SCN-05 — Desktop đối chiếu

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-05 |
| Thiết bị, hướng | Máy tính, trình duyệt, ngang từ 1.280px |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | Không có US riêng; màn đối chiếu cho DL-SCN-05 |
| Flow | Không nằm trong sơ đồ mục 2 (sơ đồ dành cho app) |
| Phiên bản | v1.0 · 2026-12-19 |

**2. Mục tiêu và bối cảnh (JTBD):** Người đặt trên máy tính điền form nền bằng bàn phím; màn này cho người chấm thấy desktop không có nút quét. Bối cảnh: ngồi bàn, có bàn phím. Tần suất: theo tỷ lệ đơn desktop, chưa có số.

**3. Bố cục và phân cấp thị giác:** Hai cột như web hiện tại: form nền SCR-PAX-01 bên trái, tóm tắt chuyến và giá bên phải. Hàng nút cách điền không có trong khối.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Khối hành khách | Như SCR-PAX-01, không có E4a | BR-SCN-01 | Khối của web |
| E2 | Tóm tắt chuyến | Giữ nguyên web hiện tại | Ngoài phạm vi | Có sẵn |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Form nền, không có nút "Quét giấy tờ" | BR-SCN-01 |
| Loading, Success, Exception | Như SCR-PAX-01 | Overview |
| Mất mạng | Như SCR-PAX-01 | Overview |

**6. Dữ liệu mẫu (giả):** Bối cảnh chung.

**7. Trường và validation:** như SCR-PAX-01.

**8. Phi chức năng:** Time-to-task, độ mới dữ liệu, truy cập: như SCR-PAX-01.

**9. Acceptance criteria:** AC-SCN-02 (PRD-SCN).

**10. Design system và prompt-seed**

```
Bối cảnh: bước nhập thông tin hành khách trên web desktop, đơn 2 người lớn, 1 trẻ em, 1 em bé.
Ràng buộc: rộng 1.280px; chữ ≥16px; chữ lấy nguyên từ i18n pax.*.
Bố cục: form bên trái, tóm tắt chuyến bên phải; khối ghi loại khách; không có nút quét.
```

### SCR-SCN-06 — Chọn cách quét

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-06 |
| Thiết bị, hướng | Điện thoại dọc, app |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | US-SCN-01, US-SCN-03 |
| Flow | Mục 2, nút `SCR-SCN-06` |
| Phiên bản | v1.2 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Người đặt chọn đúng cách theo thứ đang có trong tay: thẻ thật, hay ảnh. Bối cảnh: vừa bấm "Quét giấy tờ" trong một khối. Tần suất: mỗi lượt quét khi `flag_pax_scan_image` bật.

**3. Bố cục và phân cấp thị giác:** Bảng trượt từ dưới lên, che nửa dưới form. Tiêu đề `scan.method.title`; ba dòng lựa chọn, mỗi dòng cao từ 56px, có biểu tượng; dòng mô tả dưới lựa chọn A và dưới nhóm B; nút `scan.action.cancel` ở đáy.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Tiêu đề | `scan.method.title` | BR-SCN-02 | Tiêu đề bảng |
| E2 | Lựa chọn A | `scan.method.qr` kèm `scan.method.qrHint` | BR-SCN-02, BR-SCN-06 | Dòng chọn |
| E3 | Lựa chọn chụp | `scan.method.photo` | BR-SCN-02, BR-SCN-10 | Dòng chọn |
| E4 | Lựa chọn thư viện | `scan.method.library` | BR-SCN-02, BR-SCN-10 | Dòng chọn |
| E5 | Mô tả nhóm B | `scan.method.imageHint` | BR-SCN-11 | Chữ phụ |
| E6 | Nút "Huỷ" | `scan.action.cancel` | BR-SCN-37 | Nút chữ |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Ba lựa chọn | BR-SCN-02 |
| Loading | Không áp dụng | Không có |
| Success | Mở màn đồng ý (nếu chưa có) hoặc màn của lựa chọn | BR-SCN-03 |
| Exception: `flag_pax_scan_image` tắt | Bảng không hiện; nút quét mở thẳng SCR-SCN-03 | BR-SCN-02 |
| Mất mạng | Ba lựa chọn vẫn hiện; lựa chọn B báo ở SCR-SCN-07 | BR-SCN-11 |

**6. Dữ liệu mẫu (giả):** bấm từ khối 1 "Hành khách 1 · Người lớn từ 12 tuổi".

**7. Trường và validation:** không có ô nhập.

**8. Phi chức năng:** Time-to-task: một chạm · Độ mới dữ liệu: không áp dụng · Truy cập: mỗi dòng là một nút có nhãn đọc được gồm cả dòng mô tả.

**9. Acceptance criteria:** AC-SCN-03, AC-SCN-04, AC-SCN-52 (PRD-SCN).

**10. Design system và prompt-seed**

```
Bối cảnh: bảng chọn cách quét giấy tờ trong app đặt vé máy bay.
Ràng buộc: điện thoại dọc 390px; mỗi dòng cao ≥56px; chữ ≥16px; chữ lấy nguyên từ i18n scan.method.*.
Bố cục: tiêu đề; Quét mã QR trên thẻ (mô tả: đọc trên điện thoại, không gửi ảnh); Chụp ảnh giấy tờ hoặc ghi chú; Chọn ảnh có sẵn; mô tả: AI đọc trên máy chủ tại Việt Nam; Huỷ.
```

### SCR-SCN-07 — Chụp ảnh và AI đang đọc (trường hợp B)

**1. Meta**

| Trường | Giá trị |
|---|---|
| Mã màn | SCR-SCN-07 |
| Thiết bị, hướng | Điện thoại dọc, app |
| Vai trò | Như SCR-SCN-01 |
| US liên kết | US-SCN-02, US-SCN-03 |
| Flow | Mục 2, nút `SCR-SCN-07` và `RD` |
| Phiên bản | v1.2 · 2026-12-20 |

**2. Mục tiêu và bối cảnh (JTBD):** Người đặt chụp tờ ghi chú hay giấy tờ (hoặc vừa chọn một ảnh), rồi chờ AI đọc. Bối cảnh: ảnh người thân gửi qua tin nhắn đã lưu trong máy, hoặc tờ giấy trên bàn. Tần suất: thường một lượt cho cả đoàn.

**3. Bố cục và phân cấp thị giác:** Hai pha trên cùng màn. Pha chụp: hình camera, `scan.camera.photoHint`, nút tròn `scan.action.capture`, nút `scan.action.manual` ở đáy, nút `scan.action.cancel`. Pha đọc: ảnh thu nhỏ mờ, vòng chờ, `scan.reading`, nút `scan.action.cancel`. Lỗi thay vòng chờ bằng hộp báo có hai nút.

**4. Bảng Element**

| ID | Thành phần | Mô tả, hành vi | Rule | Component |
|---|---|---|---|---|
| E1 | Gợi ý chụp | `scan.camera.photoHint` | UI/UX Notes | Chữ trên nền tối |
| E2 | Nút "Chụp" | `scan.action.capture`; gửi ảnh ngay; ảnh không được ghi vào thư viện ảnh của máy | BR-SCN-10, BR-SCN-11, BR-SCN-38 | Nút tròn 72px |
| E3 | Trạng thái đọc | `scan.reading` | BR-SCN-11 | Vòng chờ và chữ |
| E4 | Lỗi mất mạng | `scan.error.offline` kèm `scan.action.retry`, `scan.action.manual` | BR-SCN-11 | Hộp báo |
| E5 | Lỗi hết giờ | `scan.error.aiTimeout` kèm `scan.action.retry`, `scan.action.manual` | BR-SCN-12 | Hộp báo |
| E6 | Lỗi ảnh mờ | `scan.error.blurry` kèm `scan.action.rescan`, `scan.action.manual` | BR-SCN-14 | Hộp báo |
| E7 | Lỗi không có hành khách | `scan.error.noPassenger` kèm `scan.action.rescan`, `scan.action.manual` | BR-SCN-15 | Hộp báo |
| E8 | Nút "Huỷ" | `scan.action.cancel`; dừng yêu cầu, ảnh bị xoá | BR-SCN-37, GBR-PAX-28 | Nút chữ |
| E9 | Nút "Nhập tay" | Pha chụp: `scan.action.manual` ở đáy; đóng camera, về form, không gửi ảnh | BR-SCN-37 | Nút phụ, cao 48px |

**5. Ma trận trạng thái**

| Trạng thái | Hành vi màn | Rule |
|---|---|---|
| Default | Pha chụp, hoặc pha đọc ngay sau khi chọn ảnh từ thư viện | BR-SCN-10 |
| Loading | Pha đọc: E3, tối đa `scanAiTimeoutSec` | BR-SCN-11, BR-SCN-12 |
| Success | Mở SCR-SCN-04 dạng nhiều người | BR-SCN-16, BR-SCN-28 |
| Exception: ảnh mờ | E6 | BR-SCN-14 |
| Exception: không có hành khách | E7 | BR-SCN-15 |
| Exception: hết giờ | E5 | BR-SCN-12 |
| Mất mạng | E4; ảnh không được gửi | BR-SCN-11 |

**6. Dữ liệu mẫu (giả):** G8 (ghi chú 4 người), G9 (5 người), G10 (ảnh mờ), ảnh phong cảnh.

**7. Trường và validation:** không có ô nhập.

**8. Phi chức năng:** Time-to-task: `scan_result.durationSec` · Độ mới dữ liệu: kết quả thuộc lượt hiện tại, không lưu (BR-SCN-22) · Truy cập: trình đọc màn hình đọc `scan.reading` một lần và đọc lời lỗi khi hiện.

**9. Acceptance criteria:** AC-SCN-15 → AC-SCN-20, AC-SCN-51, AC-SCN-56 (PRD-SCN).

**10. Design system và prompt-seed**

```
Bối cảnh: chụp ảnh giấy tờ hoặc ghi chú thông tin hành khách để AI đặt tại Việt Nam đọc, trong app đặt vé máy bay.
Ràng buộc: điện thoại dọc 390px; nút chụp ≥72px; nút trong hộp lỗi cao ≥48px; chữ ≥16px; chữ lấy nguyên từ i18n scan.*.
Bố cục: pha chụp (camera, gợi ý, nút Chụp, Nhập tay, Huỷ); pha đọc (ảnh thu nhỏ mờ, vòng chờ, "AI đang đọc ảnh…", Huỷ); hộp lỗi thay vòng chờ.
Trạng thái phải có: đang đọc; ảnh mờ; không có hành khách; mất mạng; hết giờ.
```

### Trạng thái mở được trong prototype

| `#state=` | Màn | Nội dung | AC minh hoạ |
|---|---|---|---|
| `form` | SCR-SCN-01 | Bốn khối trống, có nút quét | AC-SCN-01 |
| `method` | SCR-SCN-06 | Ba lựa chọn | AC-SCN-03 |
| `consentA`, `consentB` | SCR-SCN-02 | Đồng ý bản A, bản B | AC-SCN-05 |
| `camera` | SCR-SCN-03 | Đang quét cho Hành khách 1 | AC-SCN-10 |
| `unrecognized`, `noCode`, `cameraDenied` | SCR-SCN-03 | Lỗi của trường hợp A | AC-SCN-11, AC-SCN-12, AC-SCN-08 |
| `reviewA` | SCR-SCN-04 | G1 vào khối 1 | AC-SCN-10 |
| `surname` | SCR-SCN-04 | G6, họ 2 chữ | AC-SCN-30 |
| `wrongBlock`, `noMatch` | SCR-SCN-04 | G7 vào khối 3 | AC-SCN-32, AC-SCN-35 |
| `wrongBlockB` | SCR-SCN-04 | G8; bản ghi HK1 chuyển sang Hành khách 3 · Trẻ em | AC-SCN-54 |
| `replace` | SCR-SCN-04 | G2 vào khối 2 đang có "THI MAUU" | AC-SCN-46 |
| `filledA` | SCR-SCN-01 | Khối 1 điền từ giấy tờ | AC-SCN-44 |
| `later` | SCR-SCN-01 | Khối 1 chưa xác nhận, `Tiếp tục` bị giữ | AC-SCN-47 |
| `reviewAgain` | SCR-SCN-04 | Khối 1 chưa xác nhận, mở lại bằng "Kiểm tra thông tin đã quét"; chưa có lựa chọn nào | AC-SCN-48, AC-SCN-63 |
| `rescanPending` | SCR-SCN-04 | Khối 1 chờ xác nhận, quét lại G1 vào khối 1; ghi chú tím: ô trùng được xác nhận luôn là phương án minh hoạ của OQ-SCN-10 | AC-SCN-57 |
| `photo`, `reading` | SCR-SCN-07 | Pha chụp, pha đọc | AC-SCN-15 |
| `picker` | Giả lập | Bộ chọn ảnh của hệ điều hành, vẽ giả trong khung tím nét đứt; không thuộc phạm vi thiết kế | AC-SCN-16 |
| `reviewB` | SCR-SCN-04 | G8, bốn người | AC-SCN-21, AC-SCN-36 |
| `reviewB5` | SCR-SCN-04 | G9, năm người | AC-SCN-38 |
| `lowConf` | SCR-SCN-04 | G3, ngày sinh chưa chắc | AC-SCN-26 |
| `cccdBlank` | SCR-SCN-04 | G11, giới tính trống | AC-SCN-27 |
| `cmnd` | SCR-SCN-04 | G5 trong nhóm Chưa điền | AC-SCN-28 |
| `noDob` | SCR-SCN-04 | G13 trong nhóm Chưa điền | AC-SCN-22 |
| `filledB` | SCR-SCN-01 | Bốn khối điền từ ảnh | AC-SCN-45 |
| `blurry`, `noPassenger`, `offline`, `aiTimeout` | SCR-SCN-07 | Lỗi của trường hợp B | AC-SCN-19, AC-SCN-20, AC-SCN-17, AC-SCN-18 |
| `desktop` | SCR-SCN-05 | Form nền trên desktop | AC-SCN-02 |

### Ảnh các màn chính

Ảnh chụp prototype, khung 390px. Bảng trên liệt kê đủ 33 trạng thái mở được trong `mockup/quet-giay-to-ai.html`; tám ảnh dưới đây là các màn chính.

<table>
<tr>
<td width="25%"><img src="mockup/png/01-form-nut-quet.png" width="180" alt="Form nền, khối trống có nút Quét giấy tờ"><br><sub>1. Form nền: khối trống có nút Quét giấy tờ · <code>form</code> · SCR-SCN-01</sub></td>
<td width="25%"><img src="mockup/png/02-chon-cach-quet.png" width="180" alt="Bảng Chọn cách quét với ba lựa chọn"><br><sub>2. Chọn cách quét: ba lựa chọn · <code>method</code> · SCR-SCN-06</sub></td>
<td width="25%"><img src="mockup/png/03-dong-y-ban-b.png" width="180" alt="Màn đồng ý bản B, ô chưa chọn"><br><sub>3. Đồng ý bản B: ô chưa chọn, nút Bắt đầu quét chưa bấm được · <code>consentB</code> · SCR-SCN-02</sub></td>
<td width="25%"><img src="mockup/png/08-soat-nhieu-nguoi.png" width="180" alt="Màn soát bốn người đọc từ ảnh"><br><sub>4. Soát nhiều người: G8, bốn người đọc từ ảnh · <code>reviewB</code> · SCR-SCN-04</sub></td>
</tr>
<tr>
<td width="25%"><img src="mockup/png/10-sai-khoi.png" width="180" alt="Cảnh báo người 14 tuổi quét vào khối Trẻ em"><br><sub>5. Sai khối: G7, 14 tuổi, quét vào khối 3 Trẻ em; gợi ý khối 1, 2 Người lớn · <code>wrongBlock</code> · SCR-SCN-04</sub></td>
<td width="25%"><img src="mockup/png/11-tin-cay-thap.png" width="180" alt="Ngày sinh gắn cờ chưa chắc"><br><sub>6. G3, ngày sinh chưa chắc; nút Xác nhận khoá · <code>lowConf</code> · SCR-SCN-04</sub></td>
<td width="25%"><img src="mockup/png/16-chua-xac-nhan.png" width="180" alt="Khối 1 chưa xác nhận trên form"><br><sub>7. Khối 1 chưa xác nhận: lời báo đỏ, nút Kiểm tra thông tin đã quét · <code>later</code> · SCR-SCN-01</sub></td>
<td width="25%"><img src="mockup/png/28-form-da-dien-tu-anh.png" width="180" alt="Bốn khối đã điền từ ảnh"><br><sub>8. Bốn khối điền từ ảnh, nhãn Điền từ giấy tờ · <code>filledB</code> · SCR-SCN-01</sub></td>
</tr>
</table>

## 4. So sánh trước / sau

| Thay đổi | Trước | Sau | Nguyên nhân gốc | Rule |
|---|---|---|---|---|
| Cách điền | Chỉ gõ hoặc chọn từ danh sách đã lưu `FACT · RA-29, RA-35` | Thêm nút "Quét giấy tờ" trong mỗi khối | RC-3 | BR-SCN-01 |
| Số định danh 12 số | Gõ từng chữ số, không kiểm `FACT · RA-44` | Đọc từ mã QR trên máy, rồi qua VR-PAX-07 | RC-3, RC-2 | BR-SCN-06, GBR-PAX-22 |
| Thông tin cả đoàn trong ảnh người thân gửi | Mở ảnh, gõ lại từng người `ASSUMPTION` | Một ảnh, một màn soát, gán khối theo loại khách | RC-3, RC-1 | BR-SCN-16, BR-SCN-28 |
| Người lớn vào khối trẻ em | Báo bằng hộp "Bạn có thay đổi hành khách ?" sau `Tiếp tục` `FACT · RA-48` | Báo ở màn soát, kèm khối trống cùng loại | RC-1 | BR-SCN-26 |
| Tên trước khi giữ chỗ | Không có dòng tên in trên vé `FACT · RA-52` | Dòng "Tên in trên vé" ngay ở màn soát | RC-2 | GBR-PAX-11 |

## 5. Review

| # | Nguyên tắc | Đạt / Chưa | Ví dụ cụ thể |
|---|---|---|---|
| 1 | Phân cấp thị giác | Đạt | Ở SCR-SCN-04, trường gắn cờ có viền cam và chữ, nổi hơn trường bình thường; nút chính cố định ở đáy |
| 2 | Nhất quán | Đạt | Cờ cam ở màn soát dùng cùng màu và biểu tượng với cảnh báo cam của form nền (SCR-PAX-01 E8) |
| 3 | Tối giản | Chưa | Dạng nhiều người có 4 thẻ, mỗi thẻ 6 dòng: màn dài khoảng 2 lần chiều cao điện thoại; chưa thử dạng gọn (một dòng mỗi người, chạm để mở) |
| 4 | Gần nhau | Đạt | Dòng "Điền vào: Hành khách n" nằm đầu mỗi thẻ, cạnh họ tên của người đó |
| 5 | Phản hồi | Đạt | Camera rung khi đọc được mã; nút khoá có dòng "Còn k thông tin cần kiểm" nói lý do |
| 6a | Một tay | Đạt | Nút chính của SCR-SCN-02, SCR-SCN-04 ở đáy, cao 48px; ba lựa chọn của SCR-SCN-06 nằm nửa dưới |
| 6b | Truy cập | Đạt | Chữ từ 16px; cờ và lỗi có chữ, biểu tượng, ngoài màu |
| 6c | Mất mạng, hết phiên | Đạt | Trường hợp A chạy không cần mạng; trường hợp B báo `scan.error.offline`, khối giữ giá trị đang có |
| 6d | Trạng thái lỗi | Đạt | 33 trạng thái trong bảng `#state=` phủ các Exception của mục 5; hai Exception của SCR-SCN-04 bản 1.2 (không còn bản ghi được gán, khối khác loại ở trường hợp B) mở bằng `cmnd` và `wrongBlockB`; trạng thái mở lại của bản 1.3 mở bằng `reviewAgain`; quét lại vào khối đang chờ (bản 1.3.4) mở bằng `rescanPending` |

- **Aesthetic-usability effect:** prototype dùng ảnh ghi chú vẽ gọn, chữ rõ; ảnh thật người thân gửi có thể nghiêng, mờ, viết tắt. Bản vẽ đẹp làm màn soát nhiều người trông dễ hơn thực tế. Cần kiểm bằng CA-SCN-05 (bộ ảnh thử) và CA-SCN-06 (test 5–6 người với ảnh xấu).
- **Automation bias:** đã phản biện một lựa chọn quen thuộc của công cụ quét: cho sửa chữ ngay trên màn soát. Giữ lựa chọn đó thì màn soát phải chạy lại VR-PAX-01 → VR-PAX-09; bản này chỉ cho "Đúng" hoặc bỏ giá trị, sửa chữ làm ở form (DL-SCN-04). Rủi ro còn lại: trường không gắn cờ nhưng sai vẫn qua được nếu người dùng không đọc; dòng "Tên in trên vé" là chỗ kiểm cuối trước khi giữ chỗ.
- **Kết luận:** 8/9 · việc sửa quan trọng nhất: thử dạng gọn của màn soát nhiều người trong test khả dụng.
- **Reviewer:** AI đóng vai, chưa phải phản biện bởi người thật.

## Decision Log

| # | Liên quan | Quyết định vẽ | Lý do | Ngày |
|---|---|---|---|---|
| DL-WF-SCN-01 | SCR-SCN-06 | Chọn cách quét bằng bảng trượt trước khi mở camera, thay vì camera có nút chuyển chế độ | Người chỉ có ảnh không phải cấp quyền camera; báo cáo TN-2 tách được A và B theo `scan_method_chosen` | 2026-12-19 |
| DL-WF-SCN-02 | SCR-SCN-07 | Chụp xong gửi ngay, không có bước xem lại ảnh | Bớt một chạm; ảnh hỏng được báo ở E6 với nút "Quét lại" | 2026-12-19 |

## Version History

| Version | Ngày | Thay đổi | Lý do |
|---|---|---|---|
| 1.0 | 2026-12-19 | Bản đầu: luồng A và B, SCR-SCN-01 → SCR-SCN-07, bảng trạng thái của prototype | Đi cùng PRD-SCN 1.0 |
| 1.1 | 2026-12-19 | SCR-SCN-04: E11 khoá E15, E16 tới khi chọn; E15 ghi nút xác nhận theo từng thẻ và trường hợp không còn bản ghi được gán; thêm trạng thái `picker` (30 trạng thái) | Khớp prototype và BR-SCN-26 bản 1.1 |
| 1.2 | 2026-12-20 | Luồng: nhánh Quét lại theo BR-SCN-39. SCR-SCN-04: E18 (Huỷ), E11 thêm trường hợp B (BR-SCN-41), hai dòng ma trận trạng thái mới. SCR-SCN-07: E9 (Nhập tay ở pha chụp), E2 trỏ BR-SCN-38. SCR-SCN-03: E6 đủ nút, nhãn trình đọc màn hình theo `scan.a11y.codeRead`. SCR-SCN-01: nhãn theo `scan.a11y.startFor`. Trạng thái prototype `wrongBlockB` (31 trạng thái) | Audit độc lập ngày 20/12/2026 (AF-02, AF-03, AF-08, BR-SCN-31 ở trường hợp B), quyết định của tôi ngày 20/12/2026; đi cùng PRD-SCN 1.2 |
| 1.3 | 2026-12-20 | SCR-SCN-04: E10 hiện khi trường đã có giá trị khác giá trị đọc được, do người dùng gõ hay do AI điền (GBR-PAX-23 "chỉ ghi vào trường trống", GBR-PAX-35); E13 ghi thẻ bị đẩy theo BR-SCN-31; E5 dùng `pax.label.gender`; thêm dòng ma trận "Mở lại bằng Kiểm tra thông tin đã quét"; AC thêm AC-SCN-57, AC-SCN-58, AC-PAX-40, AC-PAX-41, AC-PAX-59. SCR-SCN-01: AC-SCN-57. Trạng thái prototype `reviewAgain` (32 trạng thái) | Audit nhanh bản 1.2 (N-01, N-03, N-13); quyết định của tôi ngày 20/12/2026; đi cùng PRD-SCN 1.3 |
| 1.3.1 | 2026-12-20 | Luồng: thêm đường "Kiểm tra thông tin đã quét" → SCR-SCN-04 mở lại → Xác nhận (BR-SCN-36, BR-SCN-42, BR-SCN-43). SCR-SCN-04: ma trận "khối đã có giá trị" ghi trường trùng chuyển `confirmed = true` khi xác nhận (BR-SCN-35); dòng "Mở lại" ghi cờ và xoá giá trị đã bỏ; E3 trỏ điều kiện hiện sau khi đổi khối; E5 ghi bỏ giá trị ở màn mở lại; phi chức năng trỏ BR-SCN-44; AC tới AC-SCN-61. SCR-SCN-01: E19, AC-SCN-59. `title` bỏ gạch dài | Audit nhanh bản 1.3 (N-15, N-16 và nhận xét thêm); quyết định của tôi ngày 20/12/2026; đi cùng PRD-SCN 1.3.1 |
| 1.3.4 | 2026-12-20 | H1 bỏ gạch dài. Luồng và dòng "Mở lại" của SCR-SCN-04 ghi màn mở lại không mang lựa chọn của lượt soát trước (BR-SCN-43). Dòng "khối đã có giá trị" thu về phạm vi BR-SCN-35 bản 1.3.4, phần còn lại trỏ OQ-SCN-10. AC tới AC-SCN-63; SCR-SCN-01 thêm AC-SCN-62. Trạng thái `reviewAgain` trỏ thêm AC-SCN-63; thêm trạng thái `rescanPending` có ghi chú OQ-SCN-10 (33 trạng thái) | Audit nhanh bản 1.3.3 (N-22, N-26); quyết định của tôi ngày 20/12/2026; đi cùng PRD-SCN 1.3.4 |
| 1.3.5 | 2026-12-21 | Mục 3: thêm "Ảnh các màn chính", tám ảnh PNG của prototype (`form`, `method`, `consentB`, `reviewB`, `wrongBlock`, `lowConf`, `later`, `filledB`). Mục 2: danh mục kiểm của sơ đồ tách mỗi mục một dòng, giữ nguyên chữ. Sửa lần 2 trước khi nộp: mục 1 dẫn ảnh theo số Ảnh N của phụ lục bằng chứng discovery, mục 10, là ảnh có trong bộ nộp; SCR-SCN-02 dòng Loading và Mất mạng theo GBR-PAX-26, bản ghi đồng ý gửi lên máy chủ khi có mạng, bỏ chữ "trên thiết bị" | Rà soát trước khi nộp |
| 1.3.6 | 2026-12-23 | Bỏ mã quyết định, câu hỏi và bước làm bài không tra được trong bộ nộp; lý do lựa chọn viết lại thành câu của tác giả. Không đổi quy tắc. | Người đọc bài không tra được các mã này |
