# Draft LIVE event vocabulary

This vocabulary is a developer contract proposal, not a claim that TikTok exposes these events through a public API.

| Event | Meaning |
| --- | --- |
| `live.session.created` | A session draft was created in KANNYJOHN. |
| `live.session.approval_requested` | The session is awaiting owner review. |
| `live.session.approved` | The configured owner approved the session. |
| `live.session.blocked` | A launch gate prevented a start attempt. |
| `live.session.started` | A provider-confirmed broadcast start was observed. |
| `live.session.ended` | A provider-confirmed broadcast end was observed. |
| `live.session.failed` | A start or active session failed. |

## Envelope rules

- `event_id` is unique per event.
- `schema_version` is explicit.
- `occurred_at` is an ISO 8601 UTC timestamp.
- `actor_type` is a constrained category, not a personal identity field.
- `data` must not contain credentials, stream keys, voice samples, raw chat dumps, or unnecessary personal information.
- A `started` event must be emitted only after the streaming provider confirms the broadcast is active. A local button click is not confirmation.

## Delivery semantics

Consumers should expect duplicate delivery and make handlers idempotent. Ordering is not guaranteed across independent transports. Persist an event before acknowledging it when durable delivery is introduced. Sign or authenticate messages at the transport boundary in production.
