# Bright VPN — Runs as SYSTEM service, survives window close

## Summary

**Affected Version:** <= 1.683.72

Bright VPN runs as a Windows Service (`luminati_net_updater_win_brightvpn_com`) under SYSTEM account. Closing the UI window does not stop the service or the process. The service starts manually (not auto-start) but persists until explicitly stopped.

## Evidence

- Service name: `luminati_net_updater_win_brightvpn_com`
- Display: Bright VPN Updater
- State: Running
- StartMode: Manual
- PathName: `"C:/Program Files (x86)/Bright VPN/net_updater64.exe" --updater win_brightvpn.com`
- Process PID: `<PID>`
- Parent: `services.exe` (PID 1052)
- Owner: SYSTEM (elevated)
- StartTime: 2026-11-27 22:53:35

## Behavior

1. User closes Bright VPN window → process keeps running.
2. Service remains in `Running` state.
3. Network connections (Bound/Established/CloseWait) persist.
4. Only `Stop-Service` or `taskkill` terminates it.

## Impact

- **No clean shutdown**: User expects closing the app to disconnect the VPN. It doesn't.
- **Elevated privileges**: SYSTEM-level process with network access is a security consideration.
- **Boot persistence**: Although StartMode is Manual, the service can be triggered by other components.

## Expected

Closing the UI should either:
- Stop the service and close connections, OR
- Show a clear "minimized to tray" indication with an explicit disconnect option.

## Actual

Silent background persistence with no user feedback.

## Severity

Low-Medium — usability + security consideration.

## Recommendation

Bright VPN should provide a clear "Disconnect & Exit" option that stops the service and closes all connections.

---
Version: 1.0.000 | Last updated: 2026-11-28 23:49:57 EET
