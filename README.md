# Bright VPN Issues

Public issue tracker for Bright VPN (by Luminati / Bright Data).

## Purpose

This repository documents bugs, missing features, privacy concerns, and architectural observations about the Bright VPN Windows client (`net_updater64.exe`).

## What is Bright VPN?

**Bright VPN** is a free VPN service by **Luminati (Bright Data)**. The business model: users get a free VPN, and in exchange Bright Data routes third-party web traffic through the user's IP address for data collection (price comparison, ad verification, brand protection, SEO research, academic research).

- **Developer**: Luminati Networks Ltd (Bright Data)
- **Website**: https://brightvpn.com
- **Product**: Bright VPN (free tier)
- **Parent company**: Bright Data (formerly Luminati)

## How it installs on Windows

Bright VPN installs via an installer downloaded from brightvpn.com. The installer:

1. Creates `C:\Program Files (x86)\Bright VPN\` directory.
2. Installs `net_updater64.exe` (main executable, version 1.683.72).
3. Registers a Windows Service: `luminati_net_updater_win_brightvpn_com` (Manual start, SYSTEM account).
4. Creates a UI application (separate from the service).
5. Does **not** install a TUN/TAP network adapter (uses existing network stack).

The service starts when the user launches the UI for the first time, and persists after the UI is closed.

## Issues

| # | Title | Severity | Affected Version | Status |
|---|-------|----------|------------------|--------|
| [001](001-tcp-socket-leak-closewait-bound.md) | TCP Socket Leak (CloseWait / Bound accumulation) | Medium | <= 1.683.72 | Open |
| [002](002-no-bandwidth-idle.md) | No bandwidth shown when idle | Low | <= 1.683.72 | Open |
| [003](003-system-service-persistence.md) | Runs as SYSTEM service, survives window close | Low-Medium | <= 1.683.72 | Open |
| [004](004-no-public-repo.md) | No public GitHub repo / no bug tracker | Medium | <= 1.683.72 | Open |
| [005](005-architecture-data-flow.md) | Architecture & Data Flow | Informational | <= 1.683.72 | Open |
| [006](006-information-leak-service-mode.md) | Information Leak & Privacy (Service Mode, UI Closed) | High | <= 1.683.72 | Open |
| [007](007-security-vulnerabilities.md) | Security Vulnerabilities & Concerns | High | <= 1.683.72 | Open |
| [008](008-live-status-snapshot.md) | Live Status Snapshot (Example) | Informational | <= 1.683.72 | Open |

### Version Tracking

Each issue file includes an **Affected Version** field:
- `= 1.683.72` — affects only that specific version.
- `<= 1.683.72` — affects that version and all earlier.
- `>= X.Y.Z` — affects version X.Y.Z and later (future version).

**Current Bright VPN version: `1.683.72`** (ProductVersion, as of 2026-11-28).

When a new Bright VPN version is released, update the issue files with the new version number and adjust the **Affected Version** field accordingly.

## Contributing

Open an issue or submit a PR with additional findings. Please **remove all personal data** (IPs, usernames, computer names, etc.) before submitting — see our privacy policy.

## Privacy

All files in this repo are sanitized. No personal data (IPs, usernames, hostnames, emails) is included. See `prompt.md` Article 20 for the full policy.

## License

[MIT](LICENSE)

## Disclaimer

This repository is **not affiliated with, endorsed by, or sponsored by Bright VPN, Luminati, or Bright Data**. All trademarks belong to their respective owners. The issues documented here are based on independent observation and are provided for informational purposes only. Use at your own risk.

## AI Attribution

These reports were compiled in collaboration with the **Baidu: ERNIE-5.5-Flash-Preview** model.

---
Version: 1.9.000 | Last updated: 2026-11-29 00:26:18 EET
