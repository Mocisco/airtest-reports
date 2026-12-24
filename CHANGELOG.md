# Changelog

## v1.0.0 - 2026-12-24

First tagged release of the Airtest game graphics QA platform.

### Highlights

- Multi-device parallel screenshot tasks over ADB, with per-device
  graphics preset configuration (ultra / balanced / power-saving).
- Flask + SocketIO web console: device management, task control,
  real-time logs, report browsing and side-by-side comparison.
- Screenshot quality screening: black-frame, dark-block, color-cast
  and noise detection with automatic bad-frame quarantine.
- UI semantic labeling workflow: candidate icon extraction, manual
  labeling, and label-driven clicks in the execution layer.
- UI state exploration with pending-record review and state graph
  persistence.
- Cloud device pool integration via Playwright + Edge CDP, including
  occupy/release with on-disk recovery after restarts.
- Automatic archiving of expired screenshot directories.

### Repository

- Added MIT LICENSE, CONTRIBUTING, SECURITY and this changelog.
- Completed `requirements.txt` with runtime dependencies.
- Added CI that validates JSON configuration files.
