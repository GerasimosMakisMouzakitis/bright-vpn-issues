# Bright VPN — Live Status Snapshot (Example)

## Summary

**Affected Version:** <= 1.683.72

This is a real snapshot of the Bright VPN Status card from the dashboard, showing what the monitor sees while Bright VPN runs as a background service.

## Snapshot

**Bright VPN Status:** Total: **1395** | Bound: **717** | Established: **57** | CloseWait: **621** | In: **0 B/s** | Out: **0 B/s**

**Global:** PID `<PID>` | Uptime: 25h 30m | Mem: 162.9 MB | Threads: 33
- Runs as **Windows Service**: `luminati_net_updater_win_brightvpn_com` (Manual start, parent: services.exe)
- Path: `C:/Program Files (x86)/Bright VPN/net_updater64.exe` --updater win_brightvpn.com
- Owner: SYSTEM (elevated) · Starts at boot via service · Survives window close

**Workflow:** Global (μία φορά): Initial connection → Tunnel established → Keepalive → Reconnect. Per-connection: New destination → Close. Total αυξάνεται από νέα destinations· CloseWait = κλειστές αλλά όχι καθαρισμένες.

**Global Workflow Status:**
- **Initial Connection:** active — PID `<PID>` running
- **Tunnel Established:** active — 57 established
- **Keepalive:** unknown — cannot detect directly
- **Reconnect:** inactive — uptime 25h 30m

**Per-connection:**
- **New destination:** 717 bound (new connections)
- **Active:** 57 established
- **Closing:** 621 closewait

**Logging Sources with Bright VPN data:**
- **Get-NetTCPConnection** — Live connections (PID `<PID>`). Fields: LocalAddress, LocalPort, RemoteAddress, RemotePort, State. Status: LIVE
- pfirewall.log — 0 Bright VPN entries (not logged)
- Sysmon Event ID 3 — 0 Bright VPN events
- Security Event ID 5156 — INACTIVE
- Packet Capture (tshark) — NOT INSTALLED

## What We See (Explanation)

### Connection States
| State | Count | Meaning |
|-------|-------|---------|
| **Bound** | 717 | Local ports bound but no active remote. Idle, ready for new connections. |
| **Established** | 57 | Active connections (user traffic + Bright Data traffic). |
| **CloseWait** | 621 | Remote closed, local not yet closed. **Leak** — should be cleaned up but isn't (see issue #001). |
| **Total** | 1395 | All connections combined. |

### Key Observations
1. **CloseWait = 621** is abnormally high. These are half-closed connections that the process never cleans up. This is the TCP socket leak (issue #001).
2. **Bound = 717** means the process keeps many ports open/idle. Combined with CloseWait, this is 1338 of 1395 connections in non-active states.
3. **In/Out = 0 B/s** — the VPN is idle (only keepalive). No user data flowing.
4. **Uptime 25h 30m** — the service has been running for over a day, accumulating connections.
5. **No logging** — pfirewall.log and Sysmon have 0 Bright VPN entries. Only live `Get-NetTCPConnection` shows activity.
6. **SYSTEM service** — runs with elevated privileges, survives UI close.

### Why This Matters
- The high CloseWait/Bound counts confirm the socket leak is real and grows over time.
- The lack of logging means there's no audit trail of what Bright VPN does.
- The SYSTEM-level service with 1395 connections is a significant resource and security surface.

---
Version: 1.0.000 | Last updated: 2026-11-29 00:26:00 EET