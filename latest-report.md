# Relay survey, 2026-12-28

## Proposed change: list v5 → v6

- replace `wss://relay.cyberguy.fyi` with `wss://bucket.coracle.social` — failed the gates (accepted 93.8%; delivered 94.4%; keep-alive 97.0%; rejected offer-sized events), and again the run before
- replace `wss://nostr-01.uid.ovh` with `wss://nostrride.io` — failed the gates (accepted 98.1%; delivered 98.1%; keep-alive 97.7%; rejected offer-sized events), and again the run before

## Warnings

- wss://nostrcity-club.fly.dev failed the gates (uptime 0.0%; accepted 0.0%; delivered 0.0%; keep-alive 0.0%) this run; kept for now, it is replaced if it fails again next run

## The list

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| relay.chorus.community | nostr-rs-relay | 100% | 100% | 151 / 154 ms | pass |
| nostr.computingcache.com | magnitude-relay | 100% | 100% | 35 / 38 ms | pass |
| nostrcity-club.fly.dev |  | 0% | 0% | – / – ms | FAIL: uptime 0.0%; accepted 0.0%; delivered 0.0%; keep-alive 0.0% |
| bucket.coracle.social | bucket | 100% | 100% | 8 / 11 ms | pass |
| nostrride.io |  | 100% | 100% | 27 / 34 ms | pass |

## This run

- 373 candidates probed, 242 passed; 40 soaked for 3 h, 31 passed the gates.
- Gates: uptime ≥ 95%, accepted ≥ 99%, delivered ≥ 99%, keep-alive ≥ 98%, no rejected offer-sized events.
- Measured from the runner's network, one vantage point; history so far: 8 run(s).

## Best of the rest

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| nostr-relay.corb.net | nostr-rs-relay | 100% | 100% | 32 / 33 ms | pass |
| relay.sharegap.net | khatru | 100% | 100% | 32 / 42 ms | pass |
| relay.gulugulu.moe | gulugulu-relay | 100% | 100% | 29 / 39 ms | pass |
| relay.earthly.city | khatru | 100% | 100% | 39 / 42 ms | pass |
| relay.bowlafterbowl.com | nostr-rs-relay | 100% | 100% | 43 / 44 ms | pass |
| relay-us.zombi.cloudrodion.com | nostr-rs-relay | 100% | 100% | 46 / 48 ms | pass |
| denimroad.feeds.relay.tools | newlay | 100% | 100% | 49 / 49 ms | pass |
| nostr-rs-relay.dev.fedibtc.com | nostr-rs-relay | 100% | 100% | 65 / 66 ms | pass |

