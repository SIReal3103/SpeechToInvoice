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
  text: string
  createdAt: string
  channel: 'voice' | 'text' | 'preset'
  final: boolean
}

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
  evidenceMessageIds: string[]
  bookingCode: string | null
}
```

## State and provenance invariants

- `advanceBookingAgent` accepts only `CallMessage` values where `role === 'passenger'` and `final === true`.
- A final passenger message may fill or revise origin, destination, travel date, passenger count, selected trip, passenger name and Vietnamese phone number; each filled value must be traceable through `evidenceMessageIds`.
- A draft is `awaiting_confirmation` only after the required data and a summary are available.
- `confirmed` requires a selected trip, passenger count, passenger name, valid Vietnamese phone number, explicit confirmation and one `bookingCode`.
- Intermediate speech and messages from staff or Agent cannot populate passenger facts.

## Agent and confirmation boundary

```ts
type AgentTurn = {
  draft: BookingDraft
  reply: string
}

advanceBookingAgent(draft: BookingDraft, message: CallMessage): AgentTurn
confirmBooking(
  draft: BookingDraft,
  actor: 'passenger' | 'staff'
): BookingDraft
```

`confirmBooking` may be called after explicit confirmation by the passenger or an authorized staff member. It is idempotent: if `draft.bookingCode` exists, return the existing draft and code.

## Provider boundary and exclusions

Trip data may be static or provider-sourced when the provider is enabled and verified. No public contract claims payment, real seat lock, delivery messaging, PSTN/SIP, remote media rooms or autonomous confirmation.
