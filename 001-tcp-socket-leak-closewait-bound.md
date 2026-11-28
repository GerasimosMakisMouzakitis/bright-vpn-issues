# Bright VPN — TCP Socket Leak (CloseWait / Bound accumulation)

## Summary

**Affected Version:** <= 1.683.72

Bright VPN (`net_updater64.exe`) accumulates TCP sockets in `CloseWait` and `Bound` states that are never cleaned up. Over time this grows the total connection count and can lead to ephemeral port exhaustion.

## Evidence

Observed on Windows 11 (26100) via `Get-NetTCPConnection -OwningProcess <PID>`:

| State       | Count |
|-------------|-------|
| Bound       | 100   |
| CloseWait   | 73    |
| Established | 19    |

- Process: `net_updater64.exe` (PID `<PID>`)
- Service: `luminati_net_updater_win_brightvpn_com` (Manual start, parent `services.exe`)
- Path: `C:\Program Files (x86)\Bright VPN\net_updater64.exe --updater win_brightvpn.com`
- Owner: SYSTEM (elevated)
- StartTime: 2026-11-27 22:53:35 (uptime > 24h at observation)

The `CloseWait` sockets persist for hours with no active data transfer (In/Out ~0 B/s). The `Bound` sockets are idle (local bound, no remote).

## Impact

- **Ephemeral port exhaustion**: Windows default range ~49152–65535 (~16K ports). With 100+ Bound + 73 CloseWait, the process consumes a significant share.
- **Resource leak**: Each socket holds kernel memory (non-paged pool).
- **No cleanup on window close**: Closing the Bright VPN UI window does not terminate the process or close sockets.

## Reproduction

1. Install Bright VPN for Windows.
2. Run for >24h with normal browsing.
3. Observe `Get-NetTCPConnection -OwningProcess (Get-Process net_updater64).Id`.
4. CloseWait and Bound counts grow monotonically.

## Expected

Sockets in `CloseWait` should be closed within seconds (FIN handshake completed). `Bound` sockets should be reused or closed when idle.

## Actual

Sockets remain in `CloseWait`/`Bound` indefinitely. No RST/FIN is sent to complete the close.

## Similar Issues (other products)

- AdguardForWindows #6358 — AdguardSvc leaks TCP sockets in CloseWait/Bound
- docker/for-win #15067 — com.docker.backend leaks Bound sockets
- openai/codex #54696 — codex app-server leaks CLOSE_WAIT sockets

## Environment

- OS: Windows 11 Pro 26100
- Bright VPN version: (latest as of 2026-11)
- Service mode: Windows Service (SYSTEM)

## Severity

Medium — not immediately breaking, but long-term resource leak.

---
Version: 1.0.000 | Last updated: 2026-11-28 23:49:57 EET
