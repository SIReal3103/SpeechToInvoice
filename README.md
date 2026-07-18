# SpeechToInvoice

**SpeechToInvoice** là AI Voice Agent đặt vé xe bằng tiếng Việt. Sản phẩm cung cấp một Web Call trong trình duyệt, nơi hành khách nói hoặc nhập yêu cầu chuyến đi, còn nhân viên chăm sóc khách hàng và nhà xe cùng giữ quyền kiểm soát quy trình đặt vé.

## Vai trò

| Vai trò | Trách nhiệm |
|---|---|
| Hành khách | Cung cấp nhu cầu hành trình, thông tin người đi và xác nhận rõ ràng trước khi nhận mã đặt vé. |
| Nhân viên chăm sóc khách hàng | Quan sát hội thoại, trả lời thủ công, tiếp quản Agent và xác nhận thay hành khách khi chính sách cho phép. |
| Nhà xe | Cung cấp dữ liệu chuyến đi và vận hành dịch vụ; không có cam kết giữ chỗ thực trong bản demo. |

## Luồng đặt vé

1. Hành khách bắt đầu **Web Call** hai phía trong trình duyệt.
2. Chọn chế độ **Agent** hoặc **Nhân viên**. Nhân viên có thể tiếp quản bất kỳ lúc nào mà không mất transcript hay bản nháp.
3. Agent tìm tuyến, đề xuất chuyến, rồi thu thập ngày đi, số hành khách, họ tên và số điện thoại Việt Nam.
4. Hệ thống đọc lại tóm tắt có bằng chứng từ các tin nhắn cuối cùng của hành khách.
5. Hành khách hoặc nhân viên được ủy quyền xác nhận rõ ràng.
6. Hệ thống cấp đúng một mã đặt vé idempotent. Một lần xác nhận lặp lại trả về mã hiện có.

Browser speech recognition và device TTS là progressive enhancement: preset và text input luôn là phương án dự phòng đáng tin cậy.

## Chạy local

```bash
pnpm install
pnpm dev:web
```

Mở `http://localhost:3000/console`, sau đó demo theo thứ tự:

1. Chọn **Agent** và bắt đầu Web Call.
2. Nói hoặc nhập `Sài Gòn → Đà Lạt`, hai hành khách và chuyến buổi tối.
3. Cung cấp thông tin hành khách, nghe tóm tắt và xác nhận rõ ràng.
4. Chuyển sang **Nhân viên** để thể hiện nhân viên tiếp quản cuộc gọi.

## Phạm vi

Demo sử dụng danh mục chuyến tĩnh hoặc dữ liệu từ provider khi có. Demo không xử lý thanh toán, khóa ghế thực, gửi tin nhắn giao nhận, PSTN/SIP, phòng media từ xa, hoặc xác nhận tự động.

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
