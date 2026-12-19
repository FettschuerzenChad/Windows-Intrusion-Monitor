# Changelog

All notable user-facing changes to Windows Intrusion Monitor are recorded here.

## 0.1.0-rc.1 — 2026-12-19 (Release Candidate, unsigned)

First installable public release candidate. Numeric Windows file version: `0.1.0.0`.

### Monitoring and detection

- Added continuous local ETW monitoring for process, TCP/UDP network, DNS Client and WinINet
  activity, with process attribution, traffic summaries and bounded history.
- Added Windows Security, System and Terminal Services Event Log collection, authentication and
  remote-session history, security-event history and durable Event Log bookmarks.
- Added 59 built-in native behavioral detection rules (58 evaluable), explainable risk scoring,
  independent-evidence corroboration, findings and promoted incidents with evidence and state
  history.
- Added a bounded Sigma subset rule engine with field mapping catalog and explicit local YAML rule
  import.
- Added an optional isolated YARA-X scanner worker using AppContainer and Job Object restrictions,
  snapshot-only local file scanning and explicit local rule import. YARA and automatic
  finding-triggered scanning are disabled by default.
- Added adaptive behavioral learning with a seven-day eligible-activity learning period, bounded
  state, poisoning safeguards, explainable deviations and checkpoint persistence.
- Added scoped trust exceptions with separate authorization, finding-suppression,
  incident-promotion and baseline-learning effects, governance and audit history.
- Added read-only Windows audit policy coverage analysis and per-rule effective coverage reporting,
  kept separate from operational rule status.
- Added protected local SQLite storage with versioned schema migrations, configurable managed storage
  budget, age-based retention, online backup with integrity checking and bounded JSON/CSV export.

### Desktop application

- Added a non-elevated WPF dark security console with Dashboard, Incidents, Findings, Live Network,
  Processes, DNS Activity, Access History, Detection Rules, YARA Scanner, Behavioral Learning, Trust
  & Exceptions, Monitoring Health and Settings/About pages.
- Added authenticated local named-pipe IPC with Windows token verification, explicit viewer/admin
  roles and an explicit protected pipe access list. The desktop never accesses the monitoring
  database directly.
- Added tray status icons for Operational, Degraded, Critical and Disconnected states, tray menu,
  per-user preferences, configurable refresh intervals, text scaling, compact table mode and
  multi-DPI window support.
- Added desktop notifications with severity thresholds, important remote-access and
  monitoring-integrity preferences, quiet mode, rate limiting, duplicate suppression, delivery
  history and a clearly labelled administrator test notification.
- Added a configurable per-user **"Stop monitoring service when exiting the desktop application"**
  preference (unchecked by default), a themed exit confirmation dialog with
  **"Exit desktop application only"** / **"Exit application and stop monitoring service"** choices,
  **"Remember my choice"**, graceful Service Control Manager stop/start with explicit UAC approval,
  and startup handling when the service is stopped.
- Added Monitoring Health → Audit Coverage and Detection Rules → Rule Coverage with summary metrics,
  sortable structured tables, filters/search and selected-item detail panels.
- Updated application, installer and system-tray icons, and improved user-facing terminology,
  coverage details and About/license information.
- Settings → About provides local license-document openers, dependency acknowledgments, privacy
  information and a selectable read-only Bitcoin support address.

### Installer, deployment and release

- Added a self-contained Windows x64 installer built with Inno Setup 7 and a reproducible Release
  build workflow.
- Added fixed protected installation and data directories, ownership-marker and service-binary
  preflight classification, SYSTEM/Administrators-only protected staging with SHA-256 verification
  of helpers, configuration and payload, and exact protected directory ACLs.
- Added same-session interactive administrator installation, refusal of over-the-shoulder and
  unresolved interactive sessions, and resolution of the initial viewer from the verified interactive
  shell user SID.
- Added optional Start Menu shortcut, desktop shortcut, per-user Windows login startup and safe
  original-user desktop launch after installation.
- Added upgrade/reinstall support preserving configuration, monitoring data, history, imported rules,
  baselines, exceptions, viewer authorization and preferences, with pre-upgrade database backup,
  downgrade refusal and rollback of changes made by a failed invocation.
- Added data-preserving uninstall by default and an explicit unchecked-by-default option to remove
  monitoring data and configuration with an irreversible-deletion warning.
- Added consistent product identity and version metadata across service, desktop, scanner worker,
  installer, file properties, uninstall registration and About view.
- Added release documentation, SHA-256 checksums, third-party notices and licenses, and completed the
  packaged dependency notices and Inno Setup license text.

### Licensing

- Windows Intrusion Monitor is Copyright (c) 2026 Fettschuerzen Chad. All rights reserved. It is
  Proprietary Freeware, free for personal and commercial use, all rights reserved. See `LICENSE.txt`.
- The release candidate remains unsigned.

### Known limitations

See [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md). Notable limits include the technically validated
Windows 10 Pro 22H2 platform being outside Microsoft's official .NET 10 Windows 10 support matrix,
unqualified other Windows versions, no bundled external Sigma/YARA rule collection, no process
command-line collection, telemetry/audit-policy coverage limits, behavioral learning requiring seven
eligible monitoring days, bounded-queue losses under extreme telemetry overload, detection-only
operation, and a known presentation defect in incident evidence collection fields.
