# Relay survey, 2026-12-07

The list stays as it is (v5): every relay in it passes, or none that fails has failed twice in a row yet.

## Warnings

- wss://nostr-01.uid.ovh failed the gates (accepted 98.4%; delivered 98.6%) this run; kept for now, it is replaced if it fails again next run

## The list

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| relay.chorus.community | nostr-rs-relay | 100% | 100% | 154 / 155 ms | pass |
| relay.cyberguy.fyi | fastr | 100% | 100% | 139 / 144 ms | pass |
| nostr-01.uid.ovh | nostr-relay.git | 100% | 98.6% | 261 / 337 ms | FAIL: accepted 98.4%; delivered 98.6% |
| nostr.computingcache.com | magnitude-relay | 100% | 100% | 35 / 38 ms | pass |
| nostrcity-club.fly.dev | nostr-rs-relay | 100% | 100% | 115 / 117 ms | pass |

## This run

- 373 candidates probed, 263 passed; 40 soaked for 3 h, 37 passed the gates.
- Gates: uptime ≥ 95%, accepted ≥ 99%, delivered ≥ 99%, keep-alive ≥ 98%, no rejected offer-sized events.
- Measured from the runner's network, one vantage point; history so far: 8 run(s).

## Best of the rest

| relay | software | uptime | delivered | heartbeat p50 / p95 | result |
|---|---|---|---|---|---|
| relay.substation.ninja | nostr-rs-relay | 100% | 100% | 12 / 15 ms | pass |
| relay.plebeain.com | nak | 100% | 100% | 25 / 26 ms | pass |
| nostrride.io |  | 100% | 100% | 28 / 31 ms | pass |
| nostr.zoracle.org | nostr-rs-relay | 100% | 100% | 13 / 18 ms | pass |
| nostr.tac.lol | nostr-rs-relay | 100% | 100% | 20 / 29 ms | pass |
| nostr-relay.corb.net | nostr-rs-relay | 100% | 100% | 32 / 34 ms | pass |
| relay.nostrian-conquest.com | nostr-rs-relay | 100% | 100% | 31 / 33 ms | pass |
| nostr-relay.zimage.com | nostr-rs-relay | 100% | 100% | 34 / 36 ms | pass |

