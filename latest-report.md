# Relay survey, 2026-12-21

The list stays as it is (v5): every relay in it passes, or none that fails has failed twice in a row yet.

## Warnings

- wss://relay.cyberguy.fyi failed the gates (accepted 98.6%; delivered 98.6%) this run; kept for now, it is replaced if it fails again next run
- wss://nostr-01.uid.ovh failed the gates (accepted 98.2%; delivered 98.6%) this run; kept for now, it is replaced if it fails again next run

## The list

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| relay.chorus.community | nostr-rs-relay | 100% | 100% | 95 / 100 ms | pass |
| relay.cyberguy.fyi | fastr | 100% | 98.6% | 90 / 92 ms | FAIL: accepted 98.6%; delivered 98.6% |
| nostr-01.uid.ovh | nostr-relay.git | 100% | 98.6% | 196 / 200 ms | FAIL: accepted 98.2%; delivered 98.6% |
| nostr.computingcache.com | magnitude-relay | 100% | 100% | 97 / 100 ms | pass |
| nostrcity-club.fly.dev | nostr-rs-relay | 100% | 100% | 7 / 8 ms | pass |

## This run

- 400 candidates probed, 251 passed; 40 soaked for 3 h, 36 passed the gates.
- Gates: uptime ≥ 95%, accepted ≥ 99%, delivered ≥ 99%, keep-alive ≥ 98%, no rejected offer-sized events.
- Measured from the runner's network, one vantage point; history so far: 8 run(s).

## Best of the rest

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| conduit-congee.fly.dev | congee | 100% | 100% | 7 / 9 ms | pass |
| relay.conduit.market | congee | 100% | 100% | 7 / 9 ms | pass |
| relay.thewired.app | thewired-relay | 100% | 100% | 9 / 11 ms | pass |
| nostr-rs-relay.dev.fedibtc.com | nostr-rs-relay | 100% | 100% | 7 / 8 ms | pass |
| relay.tapestry.ninja | nostr-rs-relay | 100% | 100% | 13 / 14 ms | pass |
| bridge.tagomago.me | nostr-rs-relay | 100% | 100% | 18 / 19 ms | pass |
| relay.phostrich.com | nostr-rs-relay | 100% | 100% | 13 / 20 ms | pass |
| relay-can.zombi.cloudrodion.com | nostr-rs-relay | 100% | 100% | 21 / 27 ms | pass |

