# TimeKeeper — Analysis

## 2026-10-22

- Read `desc.txt` and the workspace solving criteria. The flag must be recovered without submitting it via `creds.txt`.
- The service exposes `POST /api/track` with JSON `{ "tracking": "TK-2026-0001" }` and deliberately returns a uniform public response.
- The challenge description explicitly identifies response latency as the observable side channel. Next step: collect repeated timing samples for controlled tracking-code prefixes and determine the comparison model.

## 2026-10-23

- Fresh HTTPS connections introduce roughly 0.6 seconds of additional latency and obscure the signal. Reusing HTTP/1.1 keep-alive connections yields a stable roughly 300 ms baseline with low-millisecond jitter.
- Repeated prefix tests point to a secret tracking code beginning `TK`; subsequent probes will use persistent sessions and robust (trimmed/median) aggregation.
