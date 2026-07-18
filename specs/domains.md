# Domain Boundaries — SpeechToInvoice

## Web Call session

Owns browser session lifecycle, mode (`agent`/`human`), role presence and staff takeover. It keeps both sides visible and does not own PSTN/SIP or remote media connectivity.

## Conversation

Owns ordered messages from passenger, staff, agent and system. A passenger message has `final` and channel provenance. Only final passenger messages are input to extraction.

## Trip discovery

Owns supported routes, trip proposals and provider-sourced availability only when that provider is enabled. It does not promise a real seat lock.

## Booking draft

Owns origin, destination, travel date, passenger count, selected trip, passenger name, Vietnamese phone number, evidence IDs, status and booking code. It enforces the transition from collection through proposal and confirmation.

## Agent orchestration

Owns concise Vietnamese replies, missing-field prompts, trip proposals and summary requests. It may update a draft only from a final passenger message; it cannot autonomously confirm or issue a booking code.

## Customer care

Owns manual replies, staff takeover and staff confirmation when policy permits. It preserves conversation and draft state when changing mode.

## Confirmation

Owns explicit confirmation validation and idempotent issuance. Given an already confirmed draft, it returns the existing booking code without creating a new code.

## Voice interface

Owns optional browser speech recognition and device TTS. It degrades to text/preset input and cannot mutate a booking directly.
