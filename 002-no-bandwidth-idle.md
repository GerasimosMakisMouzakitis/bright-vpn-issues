# Bright VPN — No bandwidth shown when idle (In/Out ~0)

## Summary

**Affected Version:** <= 1.683.72

Bright VPN shows 0 B/s In/Out even with active Established connections. The `Get-Counter` IO Read/Write Bytes/sec for `net_updater64.exe` reads near-zero when the VPN is idle (only keepalive).

## Evidence

- `Get-Counter '\Process(net_updater64)\IO Read Bytes/sec'` → ~0
- `Get-Counter '\Process(net_updater64)\IO Write Bytes/sec'` → ~0
- 19 Established connections active at observation
- No user traffic (idle)

## Analysis

The IO counter measures **total process IO** (disk + network). When idle:
- Keepalive packets are tiny (bytes/min) → rounds to 0 in per-second counter.
- No user data flowing → 0.

This is **expected behavior**, not a bug. The counter is correct; the VPN is simply idle.

## Note

If the user expects to see bandwidth for **other users' traffic** routed through Bright VPN (since it's a peer/proxy network), the IO counter does NOT show that — it only shows the local process IO. Bright Data's model routes third-party traffic through the device, but that traffic may not appear in the process IO counter if it's handled at a lower layer (TUN/TAP driver).

## Severity

Low — informational, not a bug.

## Recommendation

Use `Get-NetAdapterStatistics` or packet capture (tshark) to see actual network throughput, not process IO counters.

---
Version: 1.0.000 | Last updated: 2026-11-28 23:49:57 EET
