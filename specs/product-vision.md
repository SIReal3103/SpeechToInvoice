# Product Vision — SpeechToInvoice / VéĐi

## Purpose

SpeechToInvoice là AI Voice Agent đặt vé xe cho nhà xe khách liên tỉnh Việt Nam. Sản phẩm biến cuộc gọi tiếng Việt thực tế thành booking có cấu trúc: staff nhận phiên, theo dõi transcript, tự trả lời hoặc trao quyền Agent; Agent hỏi và tự điền field còn thiếu; booking chỉ được xác nhận qua safety gate.

## Users

| User | Need | Product outcome |
|---|---|---|
| Hành khách | Đặt chuyến nhanh bằng giọng nói tự nhiên | Được hỏi đúng field thiếu, nhận chuyến phù hợp, nghe summary và xác nhận rõ ràng. |
| Nhân viên chăm sóc khách hàng | Nhận cuộc gọi, giám sát và can thiệp an toàn | Incoming queue, live transcript, suggestion, Agent delegation, takeover và evidence-backed booking. |
| Điều phối/quản lý nhà xe | Kiểm soát vận hành nhiều phiên và dữ liệu chuyến | Dashboard, audit, metrics, tuyến/chuyến/giá/ghế được version và cập nhật hằng ngày. |

## Product principles

1. Staff nhận và sở hữu session trước khi Agent có reply authority.
2. Agent delegation có scope, revocable và audit; handoff không mất transcript hoặc booking state.
3. VALSEA ASR nằm trên production voice path; browser speech chỉ là labeled fallback.
4. Chỉ final caller message mới điền hoặc sửa booking facts.
5. Mọi machine-extracted value giữ message ID, exact quote, confidence, source và revision.
6. Catalog/rules quyết định chuyến, giá và validation; LLM không bịa inventory hoặc chính sách.
7. Summary, explicit confirmation, authorization và scoped idempotency chặn booking issuance.
8. Provider failure luôn degrade về Human/text path, không tạo success claim giả.

## Success scenario

Hành khách gọi đặt hai vé Sài Gòn → Đà Lạt. Dashboard báo cuộc gọi mới; nhân viên nhận rồi bấm **Trao quyền Agent**. VALSEA tạo final transcript; Agent tự điền hành trình, ngày/giờ, số khách, tên, phone và điểm đón/trả, hỏi phần còn thiếu, đề xuất chuyến từ catalog và đọc summary. Nhân viên theo dõi evidence, takeover khi cần. Confirmation hợp lệ tạo đúng một booking code; retry không tạo booking thứ hai.

## Delivery profiles

- **Local/public fallback:** `/call` và `/staff` trong hai tab cùng browser, text/preset và optional browser speech; không claim VALSEA/LiveKit/Neon live.
- **Credentialed pilot:** hai thiết bị qua LiveKit, separate Agent worker, VALSEA-first STT/TTS và Neon persistence sau consent/credential smoke.
- **Target operations:** incoming queue/assignment, enterprise dashboard và nhà xe quản trị catalog hằng ngày.

## Scope

Included target: incoming call intake, staff acceptance, Human/Agent authority, LiveKit pilot transport, VALSEA-first ASR, live transcript, evidence-backed slot filling, suggestions, confirmation/idempotency, dashboard, catalog management, persistence/audit và safe fallback.

Excluded until separately verified: payment, real seat lock, PSTN/SIP, Zalo raw call audio, delivery messaging và autonomous confirmation.

