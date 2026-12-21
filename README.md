# Bài take-home PM Flight, Vexere: bước "Thông tin hành khách"

Thang Ho · 21/12/2026

**Đề bài (tóm tắt).** Ở bước "Passenger Information" của luồng đặt vé máy bay, chỉ 50/100 người đi tiếp sang bước sau. Vai trò là PM phụ trách Flight, làm từ discovery tới delivery: (1) tìm nguyên nhân gốc khiến người dùng rời bỏ; (2) đề xuất giải pháp giảm ma sát, tăng tỷ lệ hoàn tất mà không đánh đổi chất lượng, độ chính xác của dữ liệu thu được; nộp ít nhất ba artifact: PRD, Mockup solution, Launching document. Bài làm bằng tiếng Việt.

## Đọc trong 15 phút

1. [`san-pham/00-tom-tat-1-trang.html`](san-pham/00-tom-tat-1-trang.html) (bản chữ: [`.md`](san-pham/00-tom-tat-1-trang.md)), 2 phút: cách hiểu con số 50%, nguyên nhân ưu tiên, giải pháp, cách đo, rủi ro.
2. [`san-pham/01-proposal-tu-discovery-den-delivery.html`](san-pham/01-proposal-tu-discovery-den-delivery.html): hình hiện tại và đề xuất ở đầu trang, mục 0 (tóm tắt), mục 3 (nguyên nhân gốc), mục 5.2–5.3 và 6.1 (ưu tiên, lý do chọn).
3. Prototype bấm được và ảnh các màn: mục "Ảnh các màn chính" trong [`WF-SCN`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/WF-SCN-quet-giay-to-ai.md) và [`WF-VOI`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/WF-VOI-tro-ly-giong-noi-ai.md); hai file mockup ở mục "Xem prototype" bên dưới.
4. [`LAUNCH-SCN`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md) mục 3–4: ngưỡng chốt trước và ma trận quyết định của TN-1 (nền C1) và TN-2 (quét).

Thêm 15 phút: proposal mục 6.6 (giữ độ chính xác), 7 (đo, cỡ mẫu), 8 (lộ trình, nấc ra mắt, go/no-go, rủi ro); phần Success Metrics & Guardrails và Critical Assumptions của [`10`](san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md); [`LAUNCH-VOI`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md) mục 3.

## Số file và đường dẫn

Proposal và tóm tắt gọi file theo số. Bảng này đổi số thành đường dẫn.

| Số | File |
|---|---|
| 00 | [`san-pham/00-tom-tat-1-trang.html`](san-pham/00-tom-tat-1-trang.html), [`.md`](san-pham/00-tom-tat-1-trang.md) |
| 01 | [`san-pham/01-proposal-tu-discovery-den-delivery.html`](san-pham/01-proposal-tu-discovery-den-delivery.html) |
| 02 | [`san-pham/phu-luc-bang-chung-discovery.md`](san-pham/phu-luc-bang-chung-discovery.md) |
| 10 | [`mod-dien-thong-tin-hanh-khach-ai-overview.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md) |
| 11 | [`WF-PAX-form-nen.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/WF-PAX-form-nen.md) |
| 20 | [`PRD-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/PRD-SCN-quet-giay-to-ai.md) |
| 21 | [`WF-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/WF-SCN-quet-giay-to-ai.md) |
| 22 | [`LAUNCH-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md) |
| 30 | [`PRD-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/PRD-VOI-tro-ly-giong-noi-ai.md) |
| 31 | [`WF-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/WF-VOI-tro-ly-giong-noi-ai.md) |
| 32 | [`LAUNCH-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md) |
| Mockup quét giấy tờ | [`mockup/quet-giay-to-ai.html`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/mockup/quet-giay-to-ai.html) |
| Mockup trợ lý giọng nói | [`mockup/tro-ly-giong-noi-ai.html`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/mockup/tro-ly-giong-noi-ai.html) |

## Ba artifact của đề nằm ở đâu

| Artifact | File | Nội dung |
|---|---|---|
| PRD | `10`, `20`, `30` | Tổng quan nhóm tính năng và nền C1 (form ghi loại khách, kiểm tại ô, "Tên in trên vé"); quét giấy tờ; trợ lý giọng nói |
| Mockup solution | `11`, `21`, `31` và hai file mockup HTML | Luồng, đặc tả màn hình, ảnh các màn chính; hai prototype bấm được, mở không cần mạng |
| Launching document | `01` mục 7–8, `22`, `32` | Kế hoạch đo và ra mắt chung; `22` gồm TN-1 (nền C1) và TN-2 (quét); `32` gồm TN-3 và TN-VM (giọng nói) |

## Cách đọc từng loại file

- File `.md` xem thẳng trên GitHub; bảng và sơ đồ Mermaid hiển thị trên trang.
- File `.html` (tóm tắt, proposal, hai mockup): GitHub chỉ hiện mã nguồn. Clone hoặc tải repo về, rồi mở file bằng Chrome, Edge hoặc Safari; không cần mạng. Proposal có mục lục bên trái và các thẻ giải pháp mở, đóng được.

## Xem prototype

Mở hai file mockup HTML ở bảng trên. Mỗi file có bảng điều khiển để chọn trạng thái màn hình. Ảnh các màn nằm trong `mockup/png/` cạnh mỗi file.

## Cấu trúc repo

```
san-pham/
  00-tom-tat-1-trang.md, .html
  01-proposal-tu-discovery-den-delivery.html
  phu-luc-bang-chung-discovery.md
  001-dien-thong-tin-hanh-khach-ai/
    mod-dien-thong-tin-hanh-khach-ai-overview.md   PRD tổng quan, nền C1 (file 10)
    WF-PAX-form-nen.md                              file 11
    01-quet-giay-to-ai/      PRD, WF, LAUNCH (file 20–22), mockup/ (prototype HTML, ảnh PNG)
    02-tro-ly-giong-noi-ai/  PRD, WF, LAUNCH (file 30–32), mockup/
image UI/App-da-che/         ảnh chụp app Vexere đã che thông tin riêng; phụ lục (file 02) nhúng
```

## Quy ước

- Mỗi phát biểu thực tế có nhãn: **FACT** là có bằng chứng, kèm mã nguồn; **ASSUMPTION** là giả định hoặc ước lượng của người làm bài.
- Bài không có dữ liệu nội bộ của Vexere. Mọi con số về lưu lượng, tác động là ước lượng minh hoạ, có nhãn ASSUMPTION.
- Mã nguồn (R-, RA-, REG-, VEX-, OC-, VO-, VN-…), mã quy tắc (GBR-PAX-, BR-SCN-, BR-VOI-), mã thí nghiệm (TN-1 → TN-3) được giải nghĩa ở bảng mã cuối proposal và ở phụ lục mục 11.
- Mã Q-, M1-, M2-, P1-P3, P5-P8 và một số đường dẫn trong phần nguồn (front matter) của PRD trỏ tới sổ làm việc của người làm bài (phân tích từng bước, nhật ký quyết định). Sổ này không nằm trong repo; nội dung chính đã tóm trong proposal và phụ lục. Cần xem sổ thì người làm bài gửi.
