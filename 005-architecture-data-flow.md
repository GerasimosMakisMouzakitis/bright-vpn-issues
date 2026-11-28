# Bright VPN — Architecture & Data Flow

## Overview

Bright VPN is a free VPN service by Luminati (Bright Data). The business model: users get free VPN, and in exchange Bright Data routes third-party web traffic through the user's IP address for data collection (price comparison, ad verification, brand protection, etc.).

## Components

| Component | Details |
|-----------|---------|
| Process | `net_updater64.exe` |
| Service | `luminati_net_updater_win_brightvpn_com` (SYSTEM, Manual) |
| Path | `C:\Program Files (x86)\Bright VPN\net_updater64.exe` |
| Updater target | `win_brightvpn.com` |
| UI | Separate window (closing it does not stop the service) |

## Network Behavior

- **Bound sockets**: Local ports bound but no active remote (idle, ready for new connections).
- **Established**: Active connections (user traffic + Bright Data traffic).
- **CloseWait**: Remote closed, local not yet closed (leak — see #001).

## Traffic Model

1. **User VPN traffic**: User's browsing goes through Bright VPN tunnel.
2. **Bright Data traffic**: Third-party requests routed through user's IP (this is the "payment" for free VPN).
3. **Keepalive**: Tunnel maintenance packets.

The process IO counter (`Get-Counter`) shows total process IO, which may not reflect Bright Data's proxied traffic if handled at driver level.

## Logging & Visibility

- **pfirewall.log**: 0 Bright VPN entries (traffic not logged by Windows Firewall).
- **Sysmon Event ID 3**: 0 Bright VPN events (no Sysmon coverage).
- **Get-NetTCPConnection**: Only live snapshot (no history).
- **No packet capture**: tshark not installed.

## Privacy Note

Bright Data claims: "We don't see, collect or send any personal data." However, the model inherently routes third-party traffic through the user's IP, which has privacy implications (see service-terms-simplified).

## Severity

Informational.

---
Version: 1.0.000 | Last updated: 2026-11-28 23:49:57 EET
