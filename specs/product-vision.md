# Product Vision — SpeechToInvoice

## Purpose

SpeechToInvoice là AI Voice Agent đặt vé xe bằng tiếng Việt. Hành khách và nhân viên chăm sóc khách hàng cùng làm việc trong một Web Call hai phía: Agent thu thập yêu cầu và đề xuất chuyến; nhân viên giữ quyền quan sát, trả lời và tiếp quản. Nhà xe vận hành dữ liệu chuyến và chính sách dịch vụ.

## Users

| User | Need | Product outcome |
|---|---|---|
| Hành khách | Đặt chuyến nhanh bằng giọng nói hoặc text | Tìm tuyến, đề xuất chuyến, tóm tắt rõ ràng và mã đặt vé sau xác nhận. |
| Nhân viên chăm sóc khách hàng | Can thiệp an toàn khi cuộc gọi cần hỗ trợ | Transcript chung, bản nháp có evidence, trả lời thủ công và takeover. |
| Nhà xe | Giới thiệu dịch vụ mà vẫn kiểm soát vận hành | Dữ liệu chuyến, chính sách xác nhận và không có cam kết vượt quá provider đã bật. |

## Product principles

1. Web Call luôn có hai phía: hành khách và nhân viên chăm sóc khách hàng.
2. Agent và human là các mode chuyển đổi được; takeover không mất trạng thái.
3. Chỉ final passenger message mới có thể điền hoặc sửa booking draft.
4. Mọi dữ liệu trích xuất lưu evidence message IDs.
5. Tóm tắt và explicit confirmation là cổng bắt buộc trước khi cấp booking code.
6. Repeated confirmation trả lại booking code có sẵn.
7. Browser speech và device TTS là progressive enhancement; text/preset là fallback.

## Success scenario

Hành khách đặt Sài Gòn → Đà Lạt cho hai người: Agent tìm tuyến, đề xuất chuyến buổi tối, thu thập ngày đi cùng thông tin hành khách, đọc tóm tắt và chờ xác nhận. Hệ thống phát hành một mã đặt vé. Nhân viên sau đó có thể tiếp quản mà không mất hội thoại hay bản nháp.

## Scope

Included: browser Web Call, Agent/human modes, route discovery, trip proposal, passenger collection, evidence-backed draft, summary, explicit confirmation, idempotent booking code, staff takeover, text/preset input và browser voice enhancement.

Excluded: payment, real seat lock, delivery messaging, PSTN/SIP, remote media rooms và autonomous confirmation.
