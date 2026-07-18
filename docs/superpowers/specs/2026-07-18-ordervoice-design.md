# SpeechToInvoice voice booking design

**Status:** Current design for the tracked planning path.

## Outcome

SpeechToInvoice is a Vietnamese AI Voice Agent đặt vé xe. A passenger can speak, type, or choose presets for a trip request. The system records final-message evidence, completes a deterministic booking draft, summarizes it, and creates one demo booking code only after explicit confirmation. A customer-care employee can observe the same conversation, reply manually, take over from automation, and confirm when permitted.

## Product boundary

- Canonical scenario: `Sài Gòn → Đà Lạt`, two passengers, evening departure.
- Required facts: origin, destination, travel date/time window, passenger count, selected trip, passenger name, Vietnamese phone, total fare, and evidence message identifiers.
- Browser text and presets are guaranteed controls. Browser recognition and device TTS are optional and always visibly controllable with replay and stop.
- A code, seat, or **Đã giữ vé** label is demo output only. The demo does not lock inventory, issue a real ticket, take payment, send messages, or start a live phone call.

## Architecture

```text
Passenger text / preset / optional microphone
                  │
                  v
      final message + deterministic booking rules
                  │
                  v
    shared transcript, booking facts, and evidence
                  │
         ┌────────┴────────┐
         v                 v
  automatic agent    customer-care employee
         └────────┬────────┘
                  v
     explicit confirmation → one demo booking code
```

The browser workspace is the active public transport. Realtime media, provider ASR/TTS, telephony, persistence, and LiveKit remain replaceable pilot seams and require separately recorded credentialed evidence.

## Interaction rules

1. Start a Web Call and select automatic or human mode.
2. A final passenger message updates draft facts and its evidence.
3. Automatic mode proposes a trip and asks only for missing facts; human mode never sends an automatic reply.
4. When all facts exist, the summary asks for explicit confirmation.
5. `Tôi xác nhận` produces a deterministic code once; repeating confirmation returns the same result.
6. Switching to human mode preserves transcript and draft but stops future automatic replies.

## UI and accessibility

The desktop workspace presents passenger and staff surfaces side by side; mobile stacks them. Native labels, 44px targets, keyboard access, status text, visible focus, contrast-safe semantic colors, and reduced-motion behavior are required. Speech never starts without a user gesture.

## Verification

- Unit tests cover booking extraction, missing-field clarification, confirmation gate, and duplicate confirmation.
- Component tests cover auto/human isolation, takeover, text/preset fallback, and speech controls.
- Browser checks cover the full scenario, desktop/mobile layout, and absence of error overlays.
- Credentialed pilots are documented separately; no public release claim depends on them.
