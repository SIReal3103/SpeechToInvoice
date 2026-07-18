# SpeechToInvoice

**SpeechToInvoice** là AI Voice Agent đặt vé xe bằng tiếng Việt. Sản phẩm cung cấp một Web Call trong trình duyệt, nơi hành khách nói hoặc nhập yêu cầu chuyến đi, còn nhân viên chăm sóc khách hàng và nhà xe cùng giữ quyền kiểm soát quy trình đặt vé.

## Vai trò

| Vai trò | Trách nhiệm |
|---|---|
| Hành khách | Cung cấp nhu cầu hành trình và thông tin người đi trong bản demo. |
| Nhân viên chăm sóc khách hàng | Quan sát hội thoại, trả lời thủ công, tiếp quản Agent và dùng nút xác nhận thủ công của bản demo. |
| Nhà xe | Cung cấp dữ liệu chuyến đi và vận hành dịch vụ; không có cam kết giữ chỗ thực trong bản demo. |

## Luồng bản demo hiện tại

1. Hành khách bắt đầu **Web Call** hai phía trong trình duyệt.
2. Chọn chế độ **Tự động** (`auto`) hoặc **Nhân viên** (`human`). Nhân viên có thể tiếp quản bất kỳ lúc nào mà không mất transcript hay bản nháp.
3. Agent tìm tuyến, đề xuất chuyến, rồi thu thập ngày đi, số hành khách, họ tên và số điện thoại Việt Nam.
4. Mỗi tin nhắn `customer` cuối cùng có thể làm thay đổi bản nháp được ghi vào mảng phẳng `evidenceMessageIds`; đây không phải bằng chứng theo từng trường.
5. Sau phần tóm tắt, Agent nhận các từ khóa xác nhận được hỗ trợ; nhân viên cũng có nút xác nhận thủ công. Bản demo không tạo confirmation event bền vững hoặc kiểm tra quyền nhân viên.
6. Bản nháp đã xác nhận trong bộ nhớ giữ nguyên mã đặt vé xác định khi gọi lại. Đây không phải API idempotency có key/phạm vi hoặc bảo đảm giữa các phiên.

Browser speech recognition và device TTS là progressive enhancement: preset và text input luôn là phương án dự phòng đáng tin cậy.

## Hợp đồng pilot mục tiêu, chưa có trong demo công khai

Pilot có credential và persistence sẽ dùng hợp đồng an toàn riêng: bảy trường `origin`, `destination`, `travelDate`, `passengerCount`, `selectedTrip`, `passengerName`, `vietnamesePhone`; bằng chứng theo trường; confirmation event rõ ràng; quyền xác nhận của nhân viên; và idempotency có phạm vi do server suy ra. Hợp đồng này không mô tả runtime demo hiện tại; xem [API contracts](specs/api-contracts.md).

## Chạy local

```bash
pnpm install
pnpm dev:web
```

Mở `http://localhost:3000/console`, sau đó demo theo thứ tự:

1. Chọn **Agent** và bắt đầu Web Call.
2. Nói hoặc nhập `Sài Gòn → Đà Lạt`, hai hành khách và chuyến buổi tối.
3. Cung cấp thông tin hành khách, nghe tóm tắt rồi dùng cụm từ xác nhận được hỗ trợ.
4. Chuyển sang **Nhân viên** để thể hiện nhân viên tiếp quản cuộc gọi.

## Phạm vi

Demo sử dụng danh mục chuyến tĩnh. Demo không xử lý persistence, thanh toán, khóa ghế thực, gửi tin nhắn giao nhận, PSTN/SIP, phòng media từ xa, hoặc xác nhận/ủy quyền phía server.

## Quality gates

```bash
pnpm lint
pnpm -r --if-present typecheck
pnpm test
pnpm test:e2e
pnpm build
```

## Tài liệu

- [Quy trình phát triển](workflow.md)
- [Product vision](specs/product-vision.md)
- [Features](specs/features.md)
- [Domain boundaries](specs/domains.md)
- [API contracts](specs/api-contracts.md)
