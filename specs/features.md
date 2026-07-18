# Feature Specification — SpeechToInvoice

## F-01: Two-sided browser Web Call

`/console` hiển thị đồng thời phía hành khách và nhân viên chăm sóc khách hàng. Phiên chạy trong một trình duyệt; không tuyên bố kết nối PSTN/SIP hay remote media room.

## F-02: Agent and human modes

Mode selector cung cấp `agent` và `human`. Agent phản hồi sau final passenger message; human mode chỉ gửi phản hồi do nhân viên chủ động. Nhân viên có thể tiếp quản Agent và giữ transcript cùng booking draft.

## F-03: Route discovery and trip proposal

Agent nhận điểm đi, điểm đến, ngày đi và số hành khách, sau đó đề xuất chuyến từ danh mục tĩnh hoặc nguồn provider đã bật. Không có tuyên bố về việc khóa ghế thực.

## F-04: Passenger collection

Final passenger message điền hoặc sửa điểm đi, điểm đến, ngày đi, số hành khách, chuyến đã chọn, họ tên hành khách và số điện thoại Việt Nam. Từng giá trị phải giữ evidence message IDs.

## F-05: Summary and confirmation

Khi draft đã đủ dữ liệu, Agent hoặc nhân viên đọc tóm tắt và yêu cầu explicit confirmation. Agent không tự xác nhận. Hành khách hoặc nhân viên được ủy quyền là chủ thể hợp lệ để xác nhận.

## F-06: Idempotent booking code

Confirmation hợp lệ chuyển draft sang `confirmed` và tạo một `bookingCode`. Confirmation lặp lại giữ nguyên trạng thái và trả lại booking code hiện có.

## F-07: Browser voice enhancement

Browser speech recognition `vi-VN` và device TTS hỗ trợ nhập/phát lời nói khi thiết bị cho phép. Text input và preset phải luôn chạy được khi quyền microphone bị từ chối hoặc API không hỗ trợ.

## F-08: Staff takeover

Nhân viên thấy transcript, evidence và draft hiện tại; có thể trả lời thủ công, tiếp quản Agent và xác nhận theo chính sách. Takeover không làm mất trạng thái.

## F-09: Explicit exclusions

Phạm vi này không có payment, real seat lock, delivery messaging, PSTN/SIP, remote media rooms hoặc autonomous confirmation.
