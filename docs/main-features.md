# Tính năng chính — VéĐi AI Voice Agent

## 1. Tổng quan sản phẩm

**VéĐi** là AI Voice Agent dành cho **nhà xe khách liên tỉnh tại Việt Nam**, tập trung vào workflow **tiếp nhận cuộc gọi và đặt vé xe**. Sản phẩm biến lời nói tiếng Việt thực tế thành dữ liệu đặt vé có cấu trúc, thay vì dừng ở bản chép lời.

Hệ thống được thiết kế cho âm thanh khó trong vận hành thật: giọng vùng miền, câu nói xen kẽ tiếng Việt và tiếng Anh, tiếng ồn tại quầy, âm thanh điện thoại băng thông hẹp và thuật ngữ đặc thù ngành vận tải. VALSEA ASR là endpoint nhận dạng giọng nói bắt buộc trong pipeline mục tiêu.

Tài liệu này mô tả **target product**. Một tính năng chỉ được xem là đã chứng minh trong bản thi khi có bằng chứng chạy thật theo mục [Tiêu chí demo và nghiệm thu](#8-tiêu-chí-demo-và-nghiệm-thu).

## 2. Vertical và workflow mục tiêu

| Hạng mục | Phạm vi đã chọn |
|---|---|
| Vertical | Nhà xe khách liên tỉnh tại Việt Nam |
| Người dùng trực tiếp | Hành khách, nhân viên chăm sóc khách hàng/tổng đài, điều phối viên, quản lý nhà xe |
| Workflow chính | Cuộc gọi đến → dashboard thông báo → nhân viên nhận → nhân viên trả lời hoặc trao quyền Agent → thu thập thông tin → kiểm tra → xác nhận → tạo mã đặt vé |
| Workflow doanh nghiệp | Khai báo nhà xe → cập nhật tuyến/chuyến/giá/ghế hằng ngày → theo dõi hội thoại và đơn đặt vé → xử lý ngoại lệ |
| Kết quả workflow-ready | `BookingDraft` có dữ liệu, nguồn bằng chứng, trạng thái kiểm tra và quyền xác nhận; không chỉ là transcript sạch |

### Luồng nghiệp vụ chuẩn

1. Hành khách gọi đến nhà xe. Dashboard phát thông báo cuộc gọi mới và đưa phiên vào hàng đợi `ringing`.
2. Nhân viên bấm **Nhận cuộc gọi**. Hệ thống gán session cho nhân viên và mở workspace có transcript, booking draft cùng dữ liệu nhà xe.
3. Nhân viên chọn tự trả lời hoặc bấm **Trao quyền Agent**. Agent chỉ được tự trả lời sau thao tác cấp quyền rõ ràng cho session đó.
4. Sau khi cuộc gọi được nhận, audio tiếng Việt tự nhiên—kể cả giọng vùng miền, VN/EN code-switching hoặc âm thanh nhiễu—được chuẩn hóa và gửi đến **VALSEA ASR endpoint**.
5. Semantic/workflow layer trích xuất ý định và tự điền tuyến, ngày đi, giờ đi, số khách, loại ghế, họ tên cùng số điện thoại từ final transcript.
6. Nếu được trao quyền, Agent đối chiếu dữ liệu nhà xe, tự trả lời theo suggestion đã qua policy check và hỏi tiếp đúng field còn thiếu hoặc mơ hồ.
7. Nhân viên theo dõi transcript live, evidence và tiến độ; có thể takeover hoặc trao lại quyền Agent mà không mất trạng thái.
8. Khi đủ dữ liệu, hệ thống đọc lại tóm tắt đặt vé và yêu cầu xác nhận rõ ràng.
9. Hành khách hoặc nhân viên được ủy quyền xác nhận. Hệ thống kiểm tra lần cuối và tạo đúng một mã đặt vé idempotent.
10. Booking, transcript final, bằng chứng, lịch sử nhận cuộc gọi và thay đổi quyền xuất hiện trên dashboard doanh nghiệp.

## 3. Tính năng chính

### 3.1. Thông báo và nhận cuộc gọi đến

- Dashboard phát thông báo realtime khi có cuộc gọi mới, gồm caller ID khi được phép, nguồn cuộc gọi, thời điểm và thời gian chờ.
- Cuộc gọi mới vào hàng đợi `ringing`; cơ chế assignment bảo đảm một nhân viên sở hữu phiên tại một thời điểm.
- Nút **Nhận cuộc gọi** chuyển phiên sang `accepted_by_staff` và mở workspace của đúng session.
- Sau khi nhận, nhân viên có hai lựa chọn rõ: **Nhân viên trả lời** hoặc **Trao quyền Agent**.
- Agent không được tự trả lời cuộc gọi trước khi nhân viên bấm **Trao quyền Agent**.
- Nếu không nhân viên nào nhận trong ngưỡng cấu hình, hệ thống nhắc lại hoặc escalates theo chính sách nhà xe; không tự giả lập cuộc gọi đã được xử lý.

### 3.2. VALSEA-first Vietnamese speech recognition

- Gọi VALSEA ASR cho mọi luồng giọng nói dùng để chấm demo; Browser SpeechRecognition chỉ là fallback phát triển, không dùng làm bằng chứng đáp ứng đề.
- Nhận dạng tiếng Việt có dấu và giữ nguyên dấu thanh trong final transcript.
- Giữ lại thuật ngữ tiếng Anh được nói xen trong câu tiếng Việt, ví dụ: “booking”, “VIP cabin”, “check-in”, “pickup point”.
- Xử lý giọng Bắc, Trung, Nam; tiếng ồn bến xe/quầy vé; audio điện thoại hoặc field audio.
- Hiển thị partial transcript để theo dõi gần thời gian thực, nhưng chỉ final transcript mới được phép cập nhật booking.
- Cho phép phát lại file audio mẫu có consent khi môi trường demo không có cuộc gọi thật.

### 3.3. Live transcript cho nhân viên

- Hiển thị hội thoại theo speaker: hành khách, Agent và nhân viên.
- Cập nhật partial transcript tức thời; đánh dấu rõ nội dung chưa final.
- Giữ tonal diacritics và embedded English terms, không tự dịch hoặc loại bỏ từ tiếng Anh.
- Đánh dấu đoạn có độ tin cậy thấp, nhiễu hoặc mơ hồ để nhân viên xác minh.
- Lưu final transcript cùng timestamp, speaker, source và ASR provider phục vụ audit.

### 3.4. Agent hiểu ý định và điền phiếu đặt vé

AI agents biến transcript thành `BookingDraft` có schema, gồm:

| Nhóm dữ liệu | Trường cần thu thập |
|---|---|
| Hành trình | Điểm đi, điểm đến, điểm đón, điểm trả |
| Chuyến | Ngày đi, khung giờ/chuyến đã chọn, loại xe hoặc loại ghế |
| Hành khách | Số lượng khách, họ tên, số điện thoại Việt Nam |
| Vận hành | Nhà xe, giá lấy từ catalog, ghi chú hỗ trợ |
| Kiểm soát | Evidence message IDs, trạng thái validation, người xác nhận, thời điểm xác nhận |

Mỗi giá trị do hành khách cung cấp phải gắn với evidence từ final passenger message. Agent hoặc nhân viên có thể đề xuất correction, nhưng correction chỉ trở thành dữ liệu đặt vé sau khi hành khách xác nhận trong final message mới. Agent không được tự bịa giá, lịch chạy, số ghế hoặc thông tin hành khách.

### 3.5. Slot filling và điều hướng tự điền field

- Sau mỗi final passenger message, tự trích xuất và điền mọi field có evidence; hành khách hoặc nhân viên không phải nhập lại dữ liệu đã nói.
- Tính lại danh sách field còn thiếu, sai hoặc mơ hồ sau mỗi lượt hội thoại.
- Tự chọn câu hỏi tiếp theo dựa trên field bắt buộc và dependency; nhóm các field liên quan khi câu hỏi vẫn tự nhiên, tránh hỏi lại dữ liệu đã đủ.
- Hiển thị tiến độ hoàn thành booking và lý do field chưa hợp lệ cho cả Agent lẫn nhân viên.
- Phát hiện mâu thuẫn, ví dụ ngày đi đã qua, tuyến không tồn tại, số điện thoại sai định dạng hoặc số khách vượt ghế khả dụng.
- Hỏi lại khi ASR confidence thấp hoặc có nhiều cách hiểu; không âm thầm chọn một giá trị.
- Đề xuất chuyến từ catalog do nhà xe cung cấp, không sinh chuyến giả bằng LLM.
- Hỗ trợ sửa thông tin giữa cuộc gọi; giá trị mới thay giá trị cũ nhưng vẫn giữ audit trail.
- Chỉ chuyển sang `awaiting_confirmation` khi toàn bộ field bắt buộc hợp lệ và có evidence từ final passenger message.

### 3.6. Gợi ý trả lời và quyền tự động gửi

- Tạo câu trả lời dựa trên transcript, booking draft, catalog chuyến và chính sách nhà xe.
- Gợi ý câu hỏi tiếp theo để lấy đủ field còn thiếu.
- Gợi ý cách xử lý ngoại lệ: hết chuyến, đổi ngày, đổi điểm đón, thông tin mơ hồ hoặc khách cần hỗ trợ.
- Hỗ trợ ba mức quyền theo từng session: `suggest_only`, `staff_approve_send` và `delegated_auto_reply`.
- Ở `suggest_only`, Agent chỉ soạn nội dung. Ở `staff_approve_send`, nhân viên duyệt hoặc sửa trước khi gửi.
- Ở `delegated_auto_reply`, Agent được tự gửi suggestion đã qua schema, catalog và policy validation; không cần nhân viên bấm duyệt từng lượt.
- Hệ thống ghi suggestion gốc, nội dung thực gửi, mode, actor và policy result vào audit log.
- Không tự hứa giữ ghế, hoàn tiền hoặc chính sách ngoài dữ liệu doanh nghiệp đã cấu hình.

### 3.7. Agent tự trả lời, human takeover và trao quyền lại

- **Quyền mặc định:** nhân viên vừa nhận cuộc gọi giữ reply authority.
- **Human mode:** nhân viên tự trả lời, có transcript và AI suggestions hỗ trợ.
- **Agent mode:** chỉ bắt đầu sau khi nhân viên bấm **Trao quyền Agent**; Agent tự hỏi, trả lời, đề xuất chuyến và hướng dẫn khách hoàn thiện thông tin.
- **Takeover:** nhân viên tiếp quản bất kỳ lúc nào mà không mất transcript, booking draft hoặc bằng chứng.
- **Delegate to Agent:** sau khi takeover, nhân viên có thể trao lại quyền trả lời cho Agent trong cùng session và chọn mức `staff_approve_send` hoặc `delegated_auto_reply`.
- Handoff hoạt động hai chiều `agent → human → agent`; mọi lần đổi quyền phải lưu actor, thời điểm, lý do và scope.
- Khi được trao quyền tự động, Agent dùng suggestion engine để hỏi field thiếu, nhận final passenger message, tự điền field có evidence và tiếp tục cho đến khi booking đủ dữ liệu.
- Tin nhắn của Agent hoặc nhân viên không được dùng làm passenger-field evidence.
- Nhân viên có thể giới hạn scope, tạm dừng hoặc thu hồi quyền Agent ngay lập tức; transcript và booking state không đổi.
- Agent phải chuyển cho người thật khi confidence thấp, khách yêu cầu, có tranh chấp hoặc hành động vượt quyền.
- Agent không được tự xác nhận thay hành khách; delegated reply authority không bao gồm confirmation authority.

### 3.8. Field validation và xác nhận đơn hàng

Trước khi phát hành mã đặt vé, hệ thống phải kiểm tra:

- đủ tuyến, ngày, chuyến, số khách, họ tên và số điện thoại;
- ngày/giờ hợp lệ và chuyến tồn tại trong catalog;
- số điện thoại đúng định dạng Việt Nam;
- giá và loại ghế đến từ dữ liệu nhà xe;
- trường mơ hồ đã được xác minh;
- mỗi trường quan trọng có evidence;
- khách hoặc nhân viên được ủy quyền đã xác nhận rõ ràng sau khi nghe/đọc bản tóm tắt.

Xác nhận lặp lại phải trả về cùng booking code, không tạo đơn trùng. Khi có kết nối inventory thật, bước giữ ghế phải là transaction riêng và trả lỗi rõ nếu ghế vừa hết.

### 3.9. Dashboard doanh nghiệp

Dashboard dành cho quản lý và nhân viên nhà xe gồm:

- thông báo realtime bằng hình ảnh/âm thanh cho cuộc gọi mới và nút **Nhận cuộc gọi**;
- hàng đợi theo trạng thái `ringing`, `accepted_by_staff`, `human_active`, `agent_delegated`, `needs_human` và `ended`;
- assignment rõ nhân viên đang sở hữu session, tránh hai người cùng nhận;
- nút **Nhân viên trả lời**, **Trao quyền Agent**, **Takeover** và **Thu hồi quyền Agent** ngay trong workspace;
- tổng quan số cuộc gọi, tỷ lệ hoàn tất, tỷ lệ Agent xử lý, tỷ lệ human takeover và lý do thất bại;
- danh sách hội thoại đang diễn ra với live transcript và trạng thái booking;
- hàng đợi các phiên cần nhân viên xử lý;
- tra cứu booking theo mã, số điện thoại, tuyến, ngày và trạng thái;
- xem evidence, thay đổi field, người xác nhận và audit log;
- báo cáo ASR theo accent/noise/code-switch, latency, confidence và correction rate;
- phân quyền quản trị, điều phối, chăm sóc khách hàng và chỉ đọc;
- cấu hình consent, retention và quyền truy cập dữ liệu.

### 3.10. Quản trị nhà xe và cập nhật hằng ngày

- Nhập thông tin nhà xe, chi nhánh, hotline, chính sách và khu vực phục vụ.
- Quản lý tuyến, điểm đón/trả, lịch chạy, loại xe, loại ghế, giá và sức chứa.
- Cập nhật trực tiếp hằng ngày qua form dashboard; hỗ trợ import CSV hoặc API integration trong pilot.
- Ghi `effectiveFrom`, `effectiveTo`, người sửa và thời điểm sửa cho dữ liệu thay đổi theo ngày.
- Validate dữ liệu trước khi publish; ngăn tuyến thiếu điểm, giá âm, lịch trùng hoặc sức chứa không hợp lệ.
- Agent chỉ đọc phiên bản catalog đã publish; thay đổi nháp không ảnh hưởng cuộc gọi đang chạy.

### 3.11. Multilingual và code-switching

- Bắt buộc xử lý tiếng Việt với VN/EN code-switching trong cùng câu.
- Giữ nguyên từ tiếng Anh và dấu tiếng Việt trong transcript cũng như booking evidence.
- Target bonus: nhận dạng đồng thời nhiều ngôn ngữ trong cùng phiên, tối thiểu Vietnamese + English; có thể mở rộng Khmer, Lao hoặc Thai theo thị trường.
- Khi không chắc ngôn ngữ hoặc ý nghĩa, Agent phải hỏi lại thay vì tự dịch dữ liệu định danh.

## 4. Kiến trúc AI có thể giải thích

```text
Incoming call / Web Call / consented audio replay
                    |
                    v
       Business dashboard notification
                    |
                    v
       Staff accepts + owns call session
                    |
          +---------+----------+
          |                    |
          v                    v
     Human reply       Delegate reply to Agent
          |                    |
          +---------+----------+
                    v
       Audio normalization + session metadata
                    |
                    v
          VALSEA ASR endpoint (mandatory)
          partial + final transcript
                    |
                    v
     Semantic/workflow layer (schema-constrained)
      intent + entities + evidence + confidence
                    |
          +---------+----------+
          |                    |
          v                    v
 Deterministic booking core   Reply Agent
 validation + state machine   question/suggestion
          |                    |
          +---------+----------+
                    v
        Human review / explicit confirmation
                    |
                    v
     Booking code + persistence + audit log
                    |
                    v
             Business dashboard
```

### Trách nhiệm từng lớp

| Lớp | Trách nhiệm | Cách giải thích quyết định |
|---|---|---|
| VALSEA ASR | Audio → partial/final transcript | Lưu provider, timestamp, sample ID và final transcript |
| Semantic layer | Transcript → intent và structured fields | Mỗi field có source message ID, confidence và validation status |
| Booking core | State transition, catalog lookup, validation, confirmation | Rule xác định; log input, rule result và state transition |
| Reply Agent | Hỏi field thiếu, gợi ý chuyến, soạn phản hồi | Chỉ dùng booking state và catalog đã publish |
| Human control | Review, sửa, takeover, trao lại quyền Agent, xác nhận theo quyền | Lưu actor, mode, scope, thay đổi trước/sau và thời gian |
| Persistence | Booking, transcript final, audit, configuration | Không lưu raw audio mặc định; retention theo consent/policy |

Semantic layer có thể dùng thêm VALSEA semantic/workflow endpoint hoặc logic của đội. Dù chọn cách nào, output phải qua schema validation và deterministic booking core trước khi tác động tới đơn.

## 5. Trạng thái và nguyên tắc an toàn

```text
call: incoming → ringing → accepted_by_staff → connected → ended

reply_authority: staff ↔ agent_delegated

booking: collecting
             ↓
         trip_proposed
             ↓
       awaiting_confirmation
             ↓
          confirmed

exception: any active state → needs_human
```

- Partial transcript không được cập nhật field hoặc xác nhận đơn.
- Final transcript mới được đưa vào semantic extraction.
- Nhân viên phải nhận session trước; Agent chỉ có reply authority sau sự kiện delegation hợp lệ.
- LLM không tạo giá, lịch, ghế hoặc booking code ngoài tool/schema được phép.
- Xác nhận luôn cần explicit intent và actor hợp lệ.
- Mọi correction, takeover và delegation phải giữ before/after value hoặc mode, actor, scope và thời điểm.
- Provider secret chỉ tồn tại server-side.
- Raw audio chỉ được lưu khi có consent, mục đích và retention period rõ ràng.

## 6. Ma trận đáp ứng đề bài

| Yêu cầu | Thiết kế đáp ứng | Bằng chứng cần có trong demo |
|---|---|---|
| Gọi VALSEA ASR endpoint | VALSEA nằm trên critical path của mọi audio demo | Request/response hoặc server log đã ẩn secret, sample ID và final transcript |
| Real Vietnamese speech | Bộ mẫu gồm accent vùng miền, code-switching và noisy/telephony audio | Phát ít nhất một mẫu khó end-to-end; nên có ba mẫu bao phủ ba điều kiện |
| Tonal diacritics preserved | Transcript final và evidence lưu Unicode tiếng Việt đầy đủ | So sánh audio với transcript hiển thị trên UI |
| Embedded English not dropped | Code-switch-aware transcript và semantic extraction | Câu test chứa thuật ngữ tiếng Anh trong cùng câu tiếng Việt |
| Workflow-ready output | Transcript được chuyển thành `BookingDraft`, validation, summary và booking code | UI hiển thị structured fields, evidence, field status và confirmation |
| Incoming call và Human/Agent orchestration | Dashboard báo cuộc gọi; nhân viên nhận rồi mới trả lời hoặc trao quyền Agent; handoff hai chiều | Demo `ringing → accepted_by_staff → agent_delegated → human → agent`, audit đủ actor/scope; Agent dừng trước confirmation |
| Ít nhất một semantic layer bổ sung | VALSEA semantic endpoint hoặc own schema-constrained logic + deterministic core | Trace transcript → extracted fields → validation → state transition |
| Named vertical and workflow | Nhà xe khách liên tỉnh; tiếp nhận cuộc gọi đặt vé | Nêu trên slide mở đầu, README và demo script |
| Near-real-time | Partial transcript, incremental UI và Agent response | Đo ASR final latency, semantic latency, time-to-first-reply |
| Simultaneous multilingual bonus | Vietnamese + English trong cùng phiên; target mở rộng ngôn ngữ khu vực | Một sample chuyển ngôn ngữ không làm rơi dữ liệu |
| Demoable prototype | Web Call/telephony/replay chạy end-to-end | Live URL hoặc video có timestamp/version |
| Public GitHub repo | Source, setup, `.env.example`, test và docs công khai | URL repository và commit SHA dùng cho demo |
| Explainable AI architecture | Evidence-backed fields, deterministic core, audit log | Architecture diagram và một field-level trace |
| Pilot/deployment roadmap 1–2 trang | Roadmap riêng từ public demo đến two-device/telephony pilot | Tài liệu [`pilot-roadmap.md`](pilot-roadmap.md) được mở rộng đủ 1–2 trang |

## 7. Bộ dữ liệu demo tối thiểu

Nên chuẩn bị tối thiểu bốn sample anonymized hoặc synthetic có consent:

| Sample | Nội dung cần chứng minh |
|---|---|
| Regional accent | Một booking giọng Bắc, Trung hoặc Nam khác giọng dùng để tune hệ thống |
| VN/EN code-switch | Câu tiếng Việt chứa nhiều English terms liên quan chuyến/ghế/điểm đón |
| Noisy field audio | Âm thanh có tiếng bến xe, quầy vé hoặc môi trường ngoài trời |
| Telephony | Audio 8 kHz hoặc audio từ cuộc gọi đã được phép sử dụng |

Mỗi sample cần `sampleId`, consent/source, accent/noise tag, expected critical fields và transcript reference. Không cần transcript phải giống tuyệt đối từng từ; critical booking fields, dấu tiếng Việt và embedded English terms phải đúng.

## 8. Tiêu chí demo và nghiệm thu

Một demo hợp lệ phải hoàn thành end-to-end:

1. Tạo incoming-call event; dashboard nhà xe phải phát thông báo và hiển thị session ở trạng thái `ringing`.
2. Nhân viên bấm **Nhận cuộc gọi**; UI hiển thị đúng session owner.
3. Nhân viên bấm **Trao quyền Agent**; trước thao tác này Agent không được tự gửi phản hồi.
4. Chọn hoặc thu một sample tiếng Việt khó, không dùng clean studio clip làm mẫu duy nhất.
5. Hiển thị sample ID và điều kiện accent/code-switch/noise.
6. Gửi audio thật đến VALSEA ASR; không thay bằng transcript preset.
7. Hiển thị partial/final transcript, giữ dấu tiếng Việt và từ tiếng Anh.
8. Chuyển final transcript thành booking fields có evidence.
9. Agent tự trả lời, hỏi field thiếu và tiếp tục tự điền đến khi booking đủ dữ liệu.
10. Nhân viên xem live transcript, takeover, rồi có thể trao lại quyền Agent.
11. Đối chiếu dữ liệu với catalog nhà xe đã publish.
12. Đọc lại tóm tắt và nhận explicit confirmation.
13. Tạo một booking code; xác nhận lặp lại không tạo đơn thứ hai.
14. Hiển thị booking, lịch sử nhận cuộc gọi và handoff audit trên dashboard.
15. Công bố latency, lỗi nhận dạng quan trọng và giới hạn còn lại.

### Chỉ số pilot

- Critical Field Accuracy: độ đúng của tuyến, ngày, chuyến, số khách, tên và số điện thoại.
- Booking Completion Rate: tỷ lệ phiên tạo booking hợp lệ.
- Correction Rate: tỷ lệ field cần nhân viên sửa.
- Human Takeover Rate: tỷ lệ và nguyên nhân chuyển người thật.
- ASR Final Latency và End-to-End Response Latency.
- Duplicate Booking Rate: mục tiêu bằng 0 dưới retry/duplicate confirmation.
- Accent/Noise/Code-switch breakdown: báo cáo theo nhóm sample, không chỉ một số trung bình.

## 9. Đánh giá mức độ đáp ứng

### Target product

Phạm vi tính năng trên **đáp ứng đầy đủ hướng sản phẩm của đề bài** vì có:

- vertical và workflow cụ thể;
- VALSEA ASR bắt buộc trên critical path;
- input tiếng Việt khó, code-switching và noisy/telephony;
- semantic extraction và workflow-ready booking output;
- Agent tự động, human-in-the-loop, handoff hai chiều, delegated auto-reply và explainable evidence;
- dashboard vận hành cùng dữ liệu nhà xe cập nhật hằng ngày;
- checklist cho prototype, GitHub, architecture và roadmap.

### Điều kiện để tuyên bố bản demo đã đáp ứng

Không được tuyên bố “đáp ứng đủ” chỉ dựa trên target design. Bản demo cần bổ sung và lưu bằng chứng cho:

1. live call đến VALSEA ASR bằng sandbox key;
2. ít nhất một sample tiếng Việt khó chạy end-to-end;
3. semantic/workflow output có schema và evidence;
4. VN/EN code-switching giữ từ tiếng Anh và dấu tiếng Việt;
5. dashboard nhận booking cùng audit log;
6. live URL hoặc video, public GitHub repo và commit SHA;
7. architecture trace có thể giải thích;
8. pilot/deployment roadmap dài 1–2 trang.

Nếu thiếu mục 1, prototype không đạt requirement bắt buộc dù Browser SpeechRecognition hoặc transcript preset hoạt động tốt.

## 10. Phạm vi ngoài pilot

- Thanh toán và hoàn tiền thật.
- Giữ ghế/inventory thật nếu chưa có provider contract.
- Tự động xác nhận thay hành khách.
- Lưu raw audio vô thời hạn.
- Tự sinh giá, lịch chạy hoặc chính sách bằng LLM.
- Claim PSTN, Zalo, LiveKit hoặc multilingual live khi chưa có credentialed production evidence.
