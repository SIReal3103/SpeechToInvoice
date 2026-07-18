# API and Event Contracts — SpeechToInvoice

SpeechToInvoice public demo uses UTF-8 Vietnamese and a browser Web Call. The contract is transport-independent: browser speech is optional and text/preset input remains supported.

## Web surface

| Method | Path | Response | Invariant |
|---|---|---|---|
| `GET` | `/api/health` | `{ status: 'ok' }` | no provider or database dependency |
| `GET` | `/console` | SpeechToInvoice Web Call workspace | deterministic browser demo |
| `GET` | `/design-system` | shared token/component catalogue | same UI primitives as console |

## Core types

```ts
type CallMode = 'agent' | 'human'
type CallStatus = 'idle' | 'connected' | 'ended'
type CallRole = 'passenger' | 'staff' | 'agent' | 'system'
type BookingStatus =
  | 'collecting'
  | 'trip_proposed'
  | 'awaiting_confirmation'
  | 'confirmed'

type CallMessage = {
  id: string
  conversationId: string
  role: CallRole
  /** Persisted identity of the person or service that authored this message. */
  authorId: string
  text: string
  createdAt: string
  channel: 'voice' | 'text' | 'preset'
  final: boolean
}

type RequiredBookingField =
  | 'origin'
  | 'destination'
  | 'travelDate'
  | 'passengerCount'
  | 'selectedTrip'
  | 'passengerName'
  | 'vietnamesePhone'

type BookingDraft = {
  id: string
  conversationId: string
  status: BookingStatus
  origin: string | null
  destination: string | null
  travelDate: string | null
  passengerCount: number | null
  selectedTrip: BusTrip | null
  passengerName: string | null
  vietnamesePhone: string | null
  /** The final passenger message that supports the current value of each field. */
  fieldEvidenceMessageIds: Partial<Record<RequiredBookingField, string>>
  bookingCode: string | null
}
```

## State and provenance invariants

- `advanceBookingAgent` accepts only `CallMessage` values where `role === 'passenger'` and `final === true`.
- A final passenger message may fill or revise origin, destination, travel date, passenger count, selected trip, passenger name and Vietnamese phone number. Its message ID replaces the corresponding `fieldEvidenceMessageIds` entry; evidence for an earlier value is not sufficient for a revised value.
- Before the server may set `awaiting_confirmation`, **all seven** fields in `RequiredBookingField` must be non-null and valid, and every one must have a `fieldEvidenceMessageIds` entry. Each referenced message must exist in the same conversation and be a final (`final === true`) passenger (`role === 'passenger'`) message that supports that field's current value. A summary must also be available.
- `confirmed` has the same seven-field, field-level final-passenger-message evidence, and summary requirements as `awaiting_confirmation`, plus a valid explicit confirmation event and exactly one `bookingCode`.
- Intermediate speech and messages from staff or Agent cannot populate passenger facts.

## Agent and confirmation boundary

```ts
type AgentTurn = {
  draft: BookingDraft
  reply: string
}

type ConfirmationEvent = {
  id: string
  conversationId: string
  messageId: string
  actor: 'passenger' | 'staff'
  actorId: string
  kind: 'explicit_booking_confirmation'
}

type StaffConfirmationAuthorization = {
  staffId: string
  conversationId: string
  permission: 'booking:confirm'
  active: boolean
}

type ConfirmBookingInput = {
  /** ID of the persisted explicit-confirmation event, not inferred from draft state. */
  confirmationEventId: string
  actor: 'passenger' | 'staff'
  /** Required when actor is staff; it binds the authorization to this conversation. */
  staffAuthorization?: StaffConfirmationAuthorization
}

advanceBookingAgent(draft: BookingDraft, message: CallMessage): AgentTurn
confirmBooking(
  draft: BookingDraft,
  input: ConfirmBookingInput
): BookingDraft
```

`confirmBooking` validates before it may issue **or reuse** a booking code:

1. Validate the seven required values, the summary, and the field-level final-passenger-message evidence described above. A new confirmation must start from `awaiting_confirmation`; `confirmed` is accepted only to validate a repeat confirmation for code reuse.
2. Resolve `confirmationEventId`; it must exist, belong to the draft conversation, have `kind === 'explicit_booking_confirmation'`, and identify a persisted final message in the same conversation. That message's role must match `input.actor`.
3. If `input.actor === 'staff'`, require the confirmation message's `authorId` to equal `ConfirmationEvent.actorId`, then require `staffAuthorization` and verify `active === true`, `permission === 'booking:confirm'`, and that its `conversationId` and `staffId` match the confirmation event's `conversationId` and `actorId`. Passenger confirmation must be represented by a passenger event and cannot borrow staff authorization.
4. Only after these checks, return the existing `bookingCode` when present; otherwise atomically issue one code, persist it, and set the draft to `confirmed`. Concurrent successful retries must observe the same persisted code.

This contract makes confirmation explicit: the Agent cannot manufacture a confirmation event or autonomously call `confirmBooking`.

## Provider boundary and exclusions

Trip data may be static or provider-sourced when the provider is enabled and verified. No public contract claims payment, real seat lock, delivery messaging, PSTN/SIP, remote media rooms or autonomous confirmation.
