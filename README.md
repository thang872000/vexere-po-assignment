# Bài take-home PM Flight, Vexere: bước "Thông tin hành khách"

Thang Ho · nộp 21/12/2026 · sửa 23/12/2026

**Xem trên trình duyệt, không cần tải về:** https://thang872000.github.io/vexere-po-assignment/ (tóm tắt, proposal và ba prototype bấm được).

> Bản đã nộp ngày 21/12/2026 giữ nguyên ở tag [`nop-bai-2026-12-21`](https://github.com/thang872000/vexere-po-assignment/tree/nop-bai-2026-12-21). Ngày 23/12/2026 tôi sửa thêm: bỏ mã nội bộ dùng khi làm bài, thêm prototype riêng cho form nền C1, thêm launching document tổng hợp (file `12`), bật GitHub Pages. Không đổi giải pháp, quy tắc hay con số.

**Đề bài (tóm tắt).** Ở bước "Passenger Information" của luồng đặt vé máy bay, chỉ 50/100 người đi tiếp sang bước sau. Vai trò là PM phụ trách Flight, làm từ discovery tới delivery: (1) tìm nguyên nhân gốc khiến người dùng rời bỏ; (2) đề xuất giải pháp giảm ma sát, tăng tỷ lệ hoàn tất mà không đánh đổi chất lượng, độ chính xác của dữ liệu thu được; nộp ít nhất ba artifact: PRD, Mockup solution, Launching document. Bài làm bằng tiếng Việt.

## Đọc trong 5 phút

<img src="san-pham/001-dien-thong-tin-hanh-khach-ai/mockup-nen-c1/png/10-truoc-sau-hanh-khach-3.png" width="760" alt="Hành khách 3, trước và sau: bên trái khối chỉ ghi Hành khách 3 và không báo gì khi nhập ngày sinh 14 tuổi; bên phải khối ghi Trẻ em 2–11 tuổi và báo lệch ngay dưới ô ngày sinh">

<sub>Cùng ngày sinh 14 tuổi ở khối thứ 3 (khối dành cho trẻ em). Trái: app hiện tại, mô phỏng lại theo ảnh chụp 17/12/2026. Phải: đề xuất. Dữ liệu giả.</sub>

- **Vấn đề.** 50% người vào bước Nhập thông tin không sang được Tiện ích. Người đặt cho cả nhà phải điền 4 khối "Hành khách N" giống nhau (19 ô gõ), không biết khối nào là trẻ em hay em bé. Lệch tuổi chỉ bị báo khi bấm Tiếp tục, và không nói khối nào. Tên sai chỉ lộ ra khi giữ chỗ ở bước 3, lúc đó phải tìm lại chuyến và gõ lại cả đoàn.
- **Nguyên nhân (giả thuyết, chưa có dữ liệu hành vi).** Form không cho biết mỗi khối là ai và cần nhập gì; công sức gõ lặp lại tăng theo số khách; kiểm tra tên đến quá muộn.
- **Khuyến nghị.** Làm trước form nền C1: mỗi khối ghi loại khách và khoảng tuổi, kiểm ngày sinh ngay tại ô, hiện dòng "Tên in trên vé", lấy người liên hệ từ Hành khách 1. Trên nền đó, app có thêm hai cách điền bằng AI (quét giấy tờ, trợ lý giọng nói). Hai cách này đi sau C1, có cờ riêng, và được kiểm nhu cầu bằng fake door trước khi dựng hết. AI chỉ điền nháp vào ô trống; người dùng phải xác nhận rồi mới đi tiếp.
- **Cách đo.** Chỉ số chính là tỷ lệ người vào bước 1 sang được Tiện ích, đo bằng A/B. Thắng khi chỉ số này tăng có ý nghĩa thống kê, vé xuất không giảm quá 1 điểm %, lỗi giữ chỗ không tăng quá 0,5 điểm % và chỉ số độ chính xác không xấu đi. Trước A/B có 4 tuần baseline để biết người rời ở đâu.
- **Rủi ro lớn nhất.** Nếu phần lớn người rời trước khi chạm ô nào (tỷ lệ này trên 60% trong 4 tuần baseline), sửa form ít tác dụng: khi đó không chạy A/B, mà đo lại con số 50% và sửa lối từ web sang app.

Đọc tiếp: [tóm tắt 1 trang](san-pham/00-tom-tat-1-trang.md) (2 phút), rồi [proposal](https://thang872000.github.io/vexere-po-assignment/san-pham/01-proposal-tu-discovery-den-delivery.html) mục 3 (nguyên nhân gốc), 6.1 (lý do chọn), 7 (đo), và [launching document tổng hợp](san-pham/001-dien-thong-tin-hanh-khach-ai/LAUNCH-PAX-tong-hop.md).

## Ba artifact của đề nằm ở đâu

| Artifact | File | Nội dung |
|---|---|---|
| PRD | `10`, `20`, `30` | Tổng quan nhóm tính năng và nền C1; quét giấy tờ; trợ lý giọng nói |
| Mockup solution | `11`, `21`, `31` và ba prototype | Luồng, đặc tả màn hình, ảnh các màn; prototype bấm được của form nền C1 (có so sánh với app hiện tại), quét giấy tờ, trợ lý giọng nói |
| Launching document | `12` (đọc trước), `22`, `32`, proposal mục 7–8 | `12`: lịch có ngày và người phụ trách, RACI, truyền thông trong app, kịch bản CSKH, dashboard, quyền rollback, ngưỡng baseline. `22`, `32`: thí nghiệm và ma trận quyết định của từng tính năng |

## Số file và đường dẫn

Proposal và tóm tắt gọi file theo số. Bảng này đổi số thành đường dẫn. Cột "Xem trên web" mở bằng GitHub Pages.

| Số | File | Xem trên web |
|---|---|---|
| 00 | [`san-pham/00-tom-tat-1-trang.md`](san-pham/00-tom-tat-1-trang.md) | [bản in](https://thang872000.github.io/vexere-po-assignment/san-pham/00-tom-tat-1-trang.html) |
| 01 | [`san-pham/01-proposal-tu-discovery-den-delivery.html`](san-pham/01-proposal-tu-discovery-den-delivery.html) | [mở](https://thang872000.github.io/vexere-po-assignment/san-pham/01-proposal-tu-discovery-den-delivery.html) |
| 02 | [`san-pham/phu-luc-bang-chung-discovery.md`](san-pham/phu-luc-bang-chung-discovery.md) | |
| 10 | [`mod-dien-thong-tin-hanh-khach-ai-overview.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/mod-dien-thong-tin-hanh-khach-ai-overview.md) | |
| 11 | [`WF-PAX-form-nen.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/WF-PAX-form-nen.md) | |
| 12 | [`LAUNCH-PAX-tong-hop.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/LAUNCH-PAX-tong-hop.md) | |
| 20 | [`PRD-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/PRD-SCN-quet-giay-to-ai.md) | |
| 21 | [`WF-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/WF-SCN-quet-giay-to-ai.md) | |
| 22 | [`LAUNCH-SCN-quet-giay-to-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/LAUNCH-SCN-quet-giay-to-ai.md) | |
| 30 | [`PRD-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/PRD-VOI-tro-ly-giong-noi-ai.md) | |
| 31 | [`WF-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/WF-VOI-tro-ly-giong-noi-ai.md) | |
| 32 | [`LAUNCH-VOI-tro-ly-giong-noi-ai.md`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/LAUNCH-VOI-tro-ly-giong-noi-ai.md) | |
| Prototype form nền C1 | [`mockup-nen-c1/form-nen-c1.html`](san-pham/001-dien-thong-tin-hanh-khach-ai/mockup-nen-c1/form-nen-c1.html) | [mở](https://thang872000.github.io/vexere-po-assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/mockup-nen-c1/form-nen-c1.html) |
| Prototype quét giấy tờ | [`mockup/quet-giay-to-ai.html`](san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/mockup/quet-giay-to-ai.html) | [mở](https://thang872000.github.io/vexere-po-assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/01-quet-giay-to-ai/mockup/quet-giay-to-ai.html) |
| Prototype trợ lý giọng nói | [`mockup/tro-ly-giong-noi-ai.html`](san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/mockup/tro-ly-giong-noi-ai.html) | [mở](https://thang872000.github.io/vexere-po-assignment/san-pham/001-dien-thong-tin-hanh-khach-ai/02-tro-ly-giong-noi-ai/mockup/tro-ly-giong-noi-ai.html) |

## Cách đọc từng loại file

- File `.md` xem thẳng trên GitHub; bảng và sơ đồ Mermaid hiển thị trên trang.
- File `.html` (tóm tắt bản in, proposal, ba prototype): mở bằng link ở cột "Xem trên web". Trên GitHub các file này chỉ hiện mã nguồn. Mỗi prototype có bảng điều khiển để chọn trạng thái màn hình; ảnh các màn nằm trong thư mục `png/` cạnh mỗi file.

## Cấu trúc repo

```
index.html                   trang mở đầu của GitHub Pages
san-pham/
  00-tom-tat-1-trang.md, .html
  01-proposal-tu-discovery-den-delivery.html
  phu-luc-bang-chung-discovery.md
  001-dien-thong-tin-hanh-khach-ai/
    mod-dien-thong-tin-hanh-khach-ai-overview.md   PRD tổng quan, nền C1 (file 10)
    WF-PAX-form-nen.md                              file 11
    LAUNCH-PAX-tong-hop.md                          file 12
    mockup-nen-c1/           prototype form nền C1, ảnh PNG
    01-quet-giay-to-ai/      PRD, WF, LAUNCH (file 20–22), mockup/ (prototype HTML, ảnh PNG)
    02-tro-ly-giong-noi-ai/  PRD, WF, LAUNCH (file 30–32), mockup/
image UI/App-da-che/         ảnh chụp app Vexere đã che thông tin riêng; phụ lục (file 02) nhúng
```

## Quy ước

- Mỗi phát biểu thực tế có nhãn: **FACT** là có bằng chứng, kèm mã nguồn; **ASSUMPTION** là giả định hoặc ước lượng của tôi.
- Bài không có dữ liệu nội bộ của Vexere. Mọi con số về lưu lượng, tác động là ước lượng minh hoạ, có nhãn ASSUMPTION.
- Mã nguồn (R-, RA-, REG-, VEX-, OC-, VO-, VN-…), mã quy tắc (GBR-PAX-, BR-SCN-, BR-VOI-), mã thí nghiệm (TN-1 → TN-VM) được giải nghĩa ở bảng mã cuối proposal và ở phụ lục mục 11. `QS-tác giả` là điều tôi quan sát khi tự đặt thử trên app.
