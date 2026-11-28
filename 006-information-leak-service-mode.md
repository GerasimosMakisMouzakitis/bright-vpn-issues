# Bright VPN — Information Leak & Privacy (Service Mode, UI Closed)

## Summary

**Affected Version:** <= 1.683.72

Bright VPN runs as a SYSTEM service even when the UI window is closed. In this state it makes **hundreds of external connections** to third-party IPs (443/80), routing traffic through the user's IP address. This was discovered **by accident** — the user believed the VPN was only active when the UI was open.

## What the user expected

- Closing the Bright VPN UI window = VPN disconnected.
- No traffic routed through the device when UI is closed.

## What actually happens

- The service `luminati_net_updater_win_brightvpn_com` keeps running under SYSTEM.
- The process `net_updater64.exe` (PID `<PID>`) maintains **100+ Bound, 70+ CloseWait, 15+ Established** connections to external IPs.
- Third-party traffic (Bright Data customers) is routed through the user's IP **even with UI closed**.
- The user was unaware of this until inspecting `Get-NetTCPConnection` by chance.

## Local Network Information (for reference)

| Item | Value |
|------|-------|
| Computer name | `<COMPUTERNAME>` |
| Local IP (Wi-Fi) | `<LOCAL_IP>` |
| Router / Gateway | `<ROUTER_IP>` |
| Public IP (ISP) | `<PUBLIC_IP>` |
| VPN service | `luminati_net_updater_win_brightvpn_com` (SYSTEM) |
| Process | `net_updater64.exe` (PID `<PID>`) |

## External Connections (sample, UI closed)

The process connects to **200+ external IPs** on ports 443/80 across multiple countries (US, DE, FR, CA, NL, SE, IE, BE, CH, IL, JP, AU, HK, CR, UY). Examples:

- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- `<IP>:443` (Established)
- Plus ~200 more in CloseWait/Bound.

## Privacy Implications

1. **IP exposure**: The user's real IP (`<PUBLIC_IP>`) is used as an exit node for third-party traffic.
2. **No UI indication**: No tray icon, no notification, no way to know the VPN is active.
3. **No easy disconnect**: Closing UI does not stop the service. Only `Stop-Service` or `taskkill` works.
4. **Bandwidth consumption**: Third-party traffic uses the user's bandwidth without explicit consent (buried in ToS).
5. **Legal/ToS**: The user's IP is associated with web scraping / data collection activity by Bright Data customers.

## Expected Behavior

- Closing the UI should **stop the service** and **close all connections**.
- A clear **tray icon** should indicate active/inactive state.
- An explicit **"Disconnect & Exit"** option should be available.

## Actual Behavior

- Silent background operation with no user feedback.
- Service persists until manually stopped.
- No indication that third-party traffic is being routed.

## Severity

**High** — privacy + security + bandwidth + legal exposure, all without user awareness.

## Recommendation

1. Bright VPN must provide a clear "Disconnect & Exit" that stops the service.
2. A tray icon must show active/inactive state.
3. The service should not start automatically or persist after UI close.
4. Users should be able to opt out of the "free VPN" data-sharing model at any time.

## Discovery

This issue was found **by accident** while monitoring network connections with `Get-NetTCPConnection`. The user did not know the service was running or making connections with the UI closed.

---
Version: 1.0.000 | Last updated: 2026-11-28 23:49:57 EET
