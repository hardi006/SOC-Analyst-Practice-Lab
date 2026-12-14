# Incident 01 | Suspected unauthorized forwarding

**Simulated case · 12 June 2026 · All times UTC**

## Decision

Escalate the Finance account `a.rao` as a high-priority suspected compromise. The owner denies both the new session and the forwarding rule. The evidence supports urgent investigation, but the extent of any data exposure remains unknown.

## Evidence

| UTC | Event | Finding |
| --- | --- | --- |
| 08:54 | E01 | The usual device FIN-07 starts session S14. |
| 09:08–09:10 | E02, E03 | A failed attempt and a successful sign-in share the address 203.0.113.42. The successful sign-in starts S92 on an unknown device. |
| 09:14 | E05 | S92 creates R7 to forward messages with “invoice” in the subject to copy@relay.example. |
| 09:16 | E06 | The approval register shows no exception for this rule. |
| 09:17–09:18 | E07, E08 | The gateway blocks the external copy of M41. A separate message, M42, reaches an internal recipient. |
| 09:23 | E09 | On a verified callback, the owner confirms using FIN-07 and denies both the 09:10 sign-in and R7. |

## Impact and open questions

No external delivery is confirmed in these records. The block applies to one message. It does not establish whether someone read other mail or whether other messages were forwarded earlier.

## Requested actions

1. Preserve the sign-in records, mailbox audit events, rule configuration, and message traces.
2. Ask authorized responders to revoke active sessions and disable the unauthorized rule under the organization's incident response procedure.
3. Review earlier delivery traces for the mailbox and destination. Check mailbox access records for other activity and update the impact assessment.

[Return to the case](README.md)
