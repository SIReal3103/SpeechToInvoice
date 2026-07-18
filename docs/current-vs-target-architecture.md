# Kiến trúc hiện tại so với main features

**Review date:** 2026-07-18  
**Integration baseline:** `feature/TASK-003-staff-live-call-console`, sau merge `dev` tại `915bc42`  
**Target source:** [`specs/features.md`](../specs/features.md)

## Kết luận

Code hiện tại đã vượt khỏi demo `/console` cùng trình duyệt: repo có `/call`, `/staff`, LiveKit token/session boundaries, Python Agent worker, VALSEA realtime STT/TTS adapter, live transcript, field evidence, missing-field suggestions, Human/Auto handoff, persistence seam và audit schema.

Tuy nhiên target product **chưa hoàn thành toàn bộ**. Ba gap lớn nhất:

1. Chưa có incoming-call notification queue, nút **Nhận cuộc gọi** và staff assignment trước nút **Trao quyền Agent**.
2. VALSEA/LiveKit/Neon code đã có nhưng chưa có credentialed production smoke với audio tiếng Việt khó; production web đang báo local fallback.
3. Chưa có enterprise dashboard và quản trị tuyến/chuyến/giá/ghế cập nhật hằng ngày.

Do đó prototype hiện đáp ứng semantic/workflow layer tốt, nhưng chưa thể tuyên bố đáp ứng đầy đủ challenge requirement bắt buộc về VALSEA ASR live trên real difficult Vietnamese sample.

## Cách đọc trạng thái

| Trạng thái | Ý nghĩa |
|---|---|
| **Đã có** | Capability chạy trong local/deterministic path và có test hoặc UI evidence. Không tự động đồng nghĩa production-live. |
| **Một phần** | Có UI, adapter, schema hoặc code path nhưng thiếu một phần workflow hay credentialed runtime evidence. |
| **Chưa có** | Không tìm thấy implementation đáp ứng target contract. |

## Runtime hiện tại

```text
Mobile caller /call                         Staff console /staff
        |                                           |
        +------- local event channel ---------------+
        |        hoặc LiveKit room/data             |
        |                                           |
        +------------------+------------------------+
                           |
                 typed vedi.events protocol
                           |
            +--------------+---------------+
            |                              |
            v                              v
 deterministic booking core       Python LiveKit Agent worker
 evidence + validation             VALSEA RTT STT
 suggestions + confirmation        guarded LLM + VALSEA TTS
            |                              |
            +--------------+---------------+
                           |
              memory repository hoặc Neon
              final transcript + snapshot
                 evidence + audit events
```

### Web và session plane

- [`/call`](../apps/web/src/app/call/page.tsx) là caller UI cho điện thoại; [`/staff`](../apps/web/src/app/staff/page.tsx) là staff cockpit.
- [`use-call-session.ts`](../apps/web/src/hooks/use-call-session.ts) quản lý state/event/persistence boundary.
- [`livekit-adapter.ts`](../apps/web/src/lib/call/livekit-adapter.ts) và [`live-call-room.tsx`](../apps/web/src/components/livekit/live-call-room.tsx) nối room data/audio khi configured.
- [`server.ts`](../apps/web/src/lib/livekit/server.ts) cấp token ngắn hạn, room-scoped và caller-only Agent dispatch.
- Khi thiếu credentials, [`demo-channel.ts`](../apps/web/src/lib/call/demo-channel.ts) dùng BroadcastChannel/localStorage giữa hai tab cùng browser.

### Voice Agent plane

- [`agent.py`](../agent/agent.py) chạy long-lived LiveKit worker, Human mặc định và chỉ tạo spontaneous reply ở Auto mode.
- [`valsea_stt.py`](../agent/valsea_stt.py) triển khai VALSEA realtime protocol với PCM16 mono 16 kHz, partial/final events và session lifecycle.
- [`booking_policy.py`](../agent/booking_policy.py) chặn spontaneous reply ở Human mode.
- [`transcript_translation.py`](../agent/transcript_translation.py) dịch final transcript khi staff chọn English, giữ original evidence và `store=false`.

### Semantic, booking và persistence plane

- [`bus-booking.ts`](../packages/core/src/bus-booking.ts) trích xuất field tăng dần, lưu evidence, giữ staff-confirmed values, tạo review items và gợi ý field tiếp theo.
- [`contracts`](../packages/contracts/src/index.ts) định nghĩa `vedi.events`, partial/final transcript, staff preferences, speech, field edit và confirmation events.
- [`session-repository.ts`](../apps/web/src/lib/db/session-repository.ts) lưu event/snapshot qua memory hoặc Drizzle repository.
- [`schema.ts`](../db/schema.ts) và migration [`0002_staff_live_call.sql`](../db/migrations/0002_staff_live_call.sql) có calls, final messages, booking snapshot/evidence và audit.

## Actual call flow và target call flow

### Flow đang có

```text
Staff hoặc caller mở URL có cùng session code
        -> caller bấm bắt đầu
        -> staff thấy caller presence/transcript
        -> Human mặc định
        -> staff chuyển toggle sang Agent tự động nếu muốn
        -> final caller turn tự điền field
        -> staff hoặc Agent hỏi field thiếu
        -> staff xác nhận khi gate mở
```

### Flow target đã duyệt

```text
Người dùng gọi đến
        -> dashboard nhà xe phát notification
        -> session vào incoming queue
        -> nhân viên bấm Nhận cuộc gọi
        -> staff ownership được ghi nhận
        -> nhân viên tự trả lời hoặc bấm Trao quyền Agent
        -> Agent hỏi và tự điền đến đủ field
        -> staff takeover/re-delegate khi cần
        -> explicit confirmation + idempotent booking
```

Current UI có caller-presence indicator và Human/Auto toggle, nhưng chưa có incoming queue, notification, accept action hoặc exclusive assignment. Vì vậy không được mô tả toggle hiện tại như full staff-accept/delegation workflow.

## Ma trận main features

| Main feature | Status | Current implementation | Evidence | Missing / next proof |
|---|---|---|---|---|
| Incoming-call notification | **Chưa có** | Staff page chỉ hiển thị `Đang chờ người gọi` hoặc caller presence. | [`call-toolbar.tsx`](../apps/web/src/components/staff/call-toolbar.tsx) | Realtime incoming queue, visual/audio notification, timeout/escalation. |
| Staff nhận và sở hữu cuộc gọi | **Chưa có** | Session được mở trực tiếp bằng query code; chưa có `ringing → accepted_by_staff` command hay owner lock. | [`staff/page.tsx`](../apps/web/src/app/staff/page.tsx), [`session-state.ts`](../apps/web/src/lib/call/session-state.ts) | Nút **Nhận cuộc gọi**, atomic assignment, reassignment/audit. |
| Nút Trao quyền Agent | **Một phần** | Human mặc định; toggle **Agent tự động** gửi `staff.preferences`; có thể đổi lại Human. | [`call-toolbar.tsx`](../apps/web/src/components/staff/call-toolbar.tsx), [`staff-workspace.tsx`](../apps/web/src/components/staff/staff-workspace.tsx), [`booking_policy.py`](../agent/booking_policy.py) | Đổi copy thành explicit delegation sau accept; scope, owner check và revoke audit. |
| Hai thiết bị qua LiveKit | **Một phần** | Token route, room component, caller/staff roles và Agent dispatch đã implement; local fallback hoạt động. | [`server.test.ts`](../apps/web/src/lib/livekit/server.test.ts), [`live-call-room.test.tsx`](../apps/web/src/components/livekit/live-call-room.test.tsx) | Credentialed two-device smoke, reconnect/latency/deployment evidence. |
| VALSEA ASR bắt buộc | **Một phần** | Worker dùng custom VALSEA RTT STT; protocol fixtures và 5 adapter tests có. | [`valsea_stt.py`](../agent/valsea_stt.py), [`test_valsea_stt.py`](../agent/test_valsea_stt.py) | Sandbox key smoke với real difficult Vietnamese audio; record sample/latency/output. |
| Live partial/final transcript | **Đã có** | UI tách partial/final; partial không điền field; final có speaker/source/confidence. Local event path có component tests. | [`live-transcript.tsx`](../apps/web/src/components/staff/live-transcript.tsx), [`staff-workspace.test.tsx`](../apps/web/src/components/staff/staff-workspace.test.tsx) | VALSEA-backed production observation vẫn thiếu. |
| Giọng vùng miền, noisy/telephony, VN/EN code-switch | **Một phần** | Audio normalization/noise suppression và Vietnamese VALSEA config có; original transcript được giữ. | [`live-call-room.tsx`](../apps/web/src/components/livekit/live-call-room.tsx), [`valsea_stt.py`](../agent/valsea_stt.py) | Chưa có benchmark/sample evidence theo accent, noise, telephony và embedded English retention. |
| Tự điền thông tin khách hàng | **Đã có** | Incremental extraction điền hành trình, ngày/giờ, số vé, tên, phone, pickup/dropoff, trip và optional fields. | [`bus-booking.ts`](../packages/core/src/bus-booking.ts), [`bus-booking.test.ts`](../packages/core/test/bus-booking.test.ts) | Mở rộng ngoài catalog demo và đo Critical Field Accuracy. |
| Evidence từng field | **Đã có** | Mỗi machine field giữ message ID, exact quote, confidence, source và revision history; partial/staff/Agent không ghi caller facts. | [`bus-booking.test.ts`](../packages/core/test/bus-booking.test.ts), [`booking-form.tsx`](../apps/web/src/components/staff/booking-form.tsx) | Chuẩn hóa typed evidence table thay JSONB aggregate cho pilot scale. |
| Điều hướng field còn thiếu/mơ hồ | **Đã có** | Core tính missing fields, hỏi tối đa hai field liên quan, tạo blocking review item thay vì đoán. | [`bus-booking.ts`](../packages/core/src/bus-booking.ts), [`assistant-rail.tsx`](../apps/web/src/components/staff/assistant-rail.tsx) | Benchmark hội thoại ngoài fixture; escalation policy theo confidence. |
| Gợi ý trả lời cho nhân viên | **Đã có** | Staff xem suggestion, copy, gửi/nói hoặc nhập custom reply. Human mode không spontaneous speech. | [`assistant-rail.tsx`](../apps/web/src/components/staff/assistant-rail.tsx), [`staff-workspace.test.tsx`](../apps/web/src/components/staff/staff-workspace.test.tsx) | Staff analytics: accept/edit rate và suggestion quality. |
| Agent tự trả lời theo quyền | **Một phần** | Local deterministic Agent auto-reply hoạt động; worker có guarded LLM Auto mode. | [`staff-workspace.tsx`](../apps/web/src/components/staff/staff-workspace.tsx), [`agent.py`](../agent/agent.py), [`test_booking_policy.py`](../agent/test_booking_policy.py) | Live worker/LLM/TTS smoke và explicit delegation contract sau staff accept. |
| Đề xuất chuyến theo catalog | **Đã có** | Core chỉ chọn chuyến/giá/ghế từ static demo catalog; Agent không tự sinh catalog fact. | [`createBusDemoCatalog`](../packages/core/src/bus-booking.ts), [`bus-booking.test.ts`](../packages/core/test/bus-booking.test.ts) | Thay static catalog bằng operator-published data và inventory availability thật. |
| Human takeover và trao lại quyền | **Một phần** | Human/Auto toggle hai chiều giữ shared state; preferences là room event. | [`call-toolbar.tsx`](../apps/web/src/components/staff/call-toolbar.tsx), [`session-state.test.ts`](../apps/web/src/lib/call/session-state.test.ts) | Session owner authorization, delegation scope, reason và dedicated audit event. |
| Field validation trước xác nhận | **Đã có** | Gate kiểm tra required fields, evidence, review items và total; UI chỉ bật confirm khi ready. | [`getBookingConfirmationState`](../packages/core/src/bus-booking.ts), [`assistant-rail.tsx`](../apps/web/src/components/staff/assistant-rail.tsx) | Align target required-field schema với production catalog/inventory provider. |
| Explicit confirmation + idempotency | **Một phần** | Staff confirmation event, deterministic stable code và duplicate event dedupe có trong demo/core. | [`use-call-session.ts`](../apps/web/src/hooks/use-call-session.ts), [`bus-booking.test.ts`](../packages/core/test/bus-booking.test.ts) | Durable confirmation authorization, scoped idempotency request/summary hash và transaction evidence. |
| Enterprise dashboard | **Một phần** | Có single-session staff cockpit: transcript, booking, suggestion, integration status. | [`staff-workspace.tsx`](../apps/web/src/components/staff/staff-workspace.tsx) | Incoming queue, active-call list, metrics, search, roles và cross-session audit UI. |
| Nhà xe cập nhật dữ liệu hằng ngày | **Chưa có** | Core dùng static demo catalog Sài Gòn/Đà Lạt/Nha Trang. | [`createBusDemoCatalog`](../packages/core/src/bus-booking.ts) | Operator CRUD, effective dates, validation/publish, CSV/API import. |
| Persistence và audit | **Một phần** | Schema/migration/repository có; thiếu DB thì memory fallback `durable:false`. | [`session-repository.test.ts`](../apps/web/src/lib/db/session-repository.test.ts), [`schema.ts`](../db/schema.ts) | Credentialed Neon migration, transaction/retry test và retention job evidence. |
| Multilingual đồng thời | **Một phần** | Staff chọn original/vi/en; final translation giữ original evidence và có failure fallback. | [`transcript_translation.py`](../agent/transcript_translation.py), [`test_transcript_translation.py`](../agent/test_transcript_translation.py) | STT vẫn configured Vietnamese; chưa chứng minh simultaneous multilingual/code-switch ASR. |
| Safe fallback | **Đã có** | Local two-tab path, text/preset, browser STT/TTS labels và provider readiness API. | [`demo-channel.ts`](../apps/web/src/lib/call/demo-channel.ts), [`integration-test-status.md`](integration-test-status.md) | Production incident exercise và measurable recovery targets. |
| Demo deliverables | **Một phần** | Production web URL, GitHub remote, architecture/deployment docs và release manifest có. | [`vedi-release-manifest.md`](vedi-release-manifest.md), [`livekit-valsea-deployment.md`](livekit-valsea-deployment.md) | Chưa xác minh anonymous access của repo; còn thiếu credentialed demo/video evidence và roadmap 1–2 trang có metrics. |

## Challenge requirement check

| Challenge requirement | Verdict | Lý do |
|---|---|---|
| VALSEA ASR endpoint mandatory | **Chưa chứng minh end-to-end** | Code và protocol tests có; thiếu sandbox-key smoke với sample thật. |
| Workflow-ready output | **Đạt trong local/code path** | Final transcript tạo structured booking, evidence, validation, suggestion và confirmation gate. |
| Additional semantic endpoint hoặc own logic | **Đạt bằng own logic** | Deterministic booking core thực hiện extraction, slot filling, catalog match và state transitions. |
| Messy Vietnamese input | **Chưa chứng minh** | Chưa có recorded accent/code-switch/noisy/telephony sample result. |
| Vietnamese diacritics + embedded English | **Một phần** | Unicode/original transcript được giữ; live ASR retention chưa đo. |
| Named vertical and workflow | **Đạt** | Nhà xe khách liên tỉnh; nhận cuộc gọi và đặt vé. |
| Simultaneous multilingual bonus | **Chưa đạt đầy đủ** | Có final translation, chưa có simultaneous multilingual ASR. |
| Demoable prototype | **Đạt local/public-web fallback** | Production web chạy local fallback; provider path chưa live. |
| Public GitHub repo | **Chưa chứng minh public** | `origin` fetch được trong môi trường hiện tại, nhưng anonymous web access/discovery chưa xác minh được. |
| Explainable architecture | **Đạt** | Field evidence, deterministic core, trust boundaries và audit seams được mô tả. |
| Pilot/deployment roadmap 1–2 trang | **Một phần** | Có roadmap/deployment docs; cần review độ dài và gắn exit metrics/evidence. |

## Thứ tự hoàn thiện recommended

1. **VALSEA proof:** chạy sample giọng vùng miền hoặc code-switch/noisy qua sandbox endpoint; lưu redacted request ID, transcript, latency và critical-field result.
2. **Inbound staff workflow:** thêm call queue, notification, **Nhận cuộc gọi**, atomic owner và explicit **Trao quyền Agent**.
3. **Durable safety:** thêm confirmation authorization cùng scoped idempotency transaction; audit assignment/delegation/takeover.
4. **Enterprise operations:** call list, metrics, roles, search và operator catalog CRUD/version/publish.
5. **Pilot hardening:** credentialed LiveKit two-device + Neon smoke, reconnect/failure drills, retention/redaction.
6. **Multilingual benchmark:** VN/EN intra-sentence samples và breakdown theo accent/noise/telephony.

## Verification evidence của integration

Trước khi tạo tài liệu này, integration merge đã chạy:

```text
pnpm typecheck                      PASS — 0 TypeScript errors
pnpm test                           PASS — 93 TypeScript tests
agent/.venv/bin/python -m pytest    PASS — 13 Python tests
git diff --check                    PASS
unresolved conflict marker scan     PASS — 0 markers
```

Full lint, E2E và production build phải chạy lại trước khi merge feature branch vào `main`.
