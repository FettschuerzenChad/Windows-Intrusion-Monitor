<p align="center">
  <img src="assets/icon.png" alt="Windows Intrusion Monitor icon" width="128" />
</p>

# Windows Intrusion Monitor

![Release](https://img.shields.io/badge/release-0.1.0--rc.1-orange)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-lightgrey)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Monitoring](https://img.shields.io/badge/monitoring-local%20only-2EA043)

**Windows Intrusion Monitor** is a local, detection-only intrusion detection and security monitoring
application for 64-bit Windows. It monitors process, network, DNS, Windows access and authentication
activity on the local computer, evaluates native behavioral detection rules and optional Sigma and
YARA-X rules, and stores explainable findings, incidents, evidence and monitoring history on the
computer.

The application is proprietary freeware. Its source code is private; this repository provides
public documentation, screenshots, issue reporting and release downloads only.

## Introduction

Windows Intrusion Monitor combines a privileged background Windows Service with a non-elevated WPF
desktop console:

- The **Windows Service** collects local ETW and Windows Event Log telemetry, correlates activity,
  evaluates detection rules and optional behavioral baselines, and writes bounded history to a
  protected local SQLite database.
- The **desktop application** displays monitoring status, incidents, findings, network activity,
  detection rules, coverage, behavioral learning and history over an authenticated local named pipe.
  It never accesses the monitoring database directly.

The application is **detection-only**. It observes and explains activity; it does not block,
terminate, quarantine or otherwise interfere with the computer. It is not a replacement for
antivirus or endpoint protection software, and no intrusion detection system detects every
intrusion.

This is release candidate `0.1.0-rc.1` (file version `0.1.0.0`). See [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md)
for the complete list of limitations and disclosures.

## Features

- **Network, DNS and process monitoring** — ETW-based process, TCP/UDP connection, DNS client and
  WinINet observation with process attribution, traffic summaries and bounded history.
- **Windows access and authentication monitoring** — selected Windows Security, System and Terminal
  Services event channels, logon and authentication events, remote interactive sessions and security
  events.
- **Native behavioral detection rules** — 59 built-in detection rules (58 evaluable), explainable risk
  scoring, independent-evidence corroboration, findings and promoted incidents with evidence history.
- **Sigma rule support** — native bounded Sigma subset engine with documented field mapping and local
  rule import. External Sigma rule collections are not bundled and are never downloaded
  automatically.
- **Isolated YARA-X scanning** — optional YARA-X worker isolated with an AppContainer and Job Object,
  snapshot-only scanning up to 4 MiB per file, disabled by default. External YARA rule collections
  are not bundled.
- **Adaptive behavioral learning** — bounded per-identity behavioral baselines with a seven-day
  eligible-activity learning period, explainable deviations and checkpoint persistence.
- **Incident and evidence history** — durable findings, incidents, evidence, risk contributions,
  state history and trust exceptions in a protected local SQLite database.
- **Windows audit coverage analysis** — read-only inspection of Windows audit policy subcategories
  shows which policies are enabled, partial or disabled and which detection rules lose coverage.
- **Configurable storage budget** — managed storage budget (default 1 GiB), age-based retention,
  validation/preview of configuration changes, protected backup and local export.
- **Background Windows Service** — runs as LocalSystem with automatic startup and Service Control
  Manager recovery, and reports degraded monitoring honestly when providers or coverage are missing.
- **Desktop notifications** — non-elevated tray notifications for important incidents, remote access
  and monitoring-integrity events, with severity thresholds, quiet mode and rate limiting.
- **Configurable service shutdown on desktop exit** — by default exiting the desktop application
  leaves monitoring running. An optional per-user setting preselects stopping the Windows Service on
  exit through a graceful Service Control Manager stop with an explicit warning and administrator
  approval.

## Screenshots

The screenshots below show the actual `0.1.0-rc.1` Release desktop application. They use
**sanitized illustrative demonstration data** from an isolated local fixture, not real monitoring
results from a computer. All account names, host names, addresses, domains and events shown are
fictional demonstration values. The stopped-service banner shown in the captures reflects the
capture computer; after installation the Windows Service starts automatically.

### Dashboard

![Dashboard](screenshots/dashboard.png)

| | |
|---|---|
| **Incidents** ![Incidents](screenshots/incidents.png) | **Live Network** ![Live Network](screenshots/live-network.png) |
| **Rule Coverage** ![Rule Coverage](screenshots/rule-coverage.png) | **Audit Coverage** ![Audit Coverage](screenshots/audit-coverage.png) |
| **YARA Scanner** ![YARA Scanner](screenshots/yara-scanner.png) | **Behavioral Learning** ![Behavioral Learning](screenshots/behavioral-learning.png) |
| **About** ![About](screenshots/about.png) | |

Additional screenshots are included in the `screenshots/` folder: Detection Rules, incident details and
settings.

## Download and installation

Release assets are published on the repository's **Releases** page:

- `Windows_Intrusion_Monitor_Setup_0.1.0-rc.1_x64.exe` — self-contained Windows x64 installer
  (Inno Setup, unsigned release candidate)
- `SHA256SUMS.txt` — SHA-256 checksum for the installer

This is a **pre-release release candidate** and the installer is **unsigned**. Windows SmartScreen
or antivirus reputation warnings may appear. Verify the SHA-256 checksum before running the
installer:

```powershell
Get-FileHash .\Windows_Intrusion_Monitor_Setup_0.1.0-rc.1_x64.exe -Algorithm SHA256
```

Compare the output with the entry in `SHA256SUMS.txt`.

1. Sign in as the interactive administrator and run the installer, approving the normal Windows UAC
   prompt in the same session. Over-the-shoulder elevation from a different administrator account is
   refused by this release candidate.
2. Review the important information page and installation options:
   - Start Menu shortcut (default enabled)
   - Desktop shortcut (optional, default disabled)
   - Start the desktop application automatically at Windows login (optional, default disabled)
   - Launch the desktop application after installation
3. Installation uses fixed protected locations:
   - Application: `C:\Program Files\WindowsIntrusionMonitor`
   - Data, configuration and logs: `C:\ProgramData\WindowsIntrusionMonitor`
4. The installer registers and starts the `WindowsIntrusionMonitor` service as LocalSystem with
   automatic startup and recovery settings. The non-elevated desktop application connects over the
   authenticated local named pipe.
5. The initial interactive user is authorized as a viewer from the verified Windows shell session
   owner. Additional viewers require explicit administrator authorization in the protected service
   configuration. See [USER_GUIDE.md](USER_GUIDE.md) for details.

Upgrades preserve configuration, monitoring data, history, imported rules, baselines, exceptions
and viewer authorization, and create a pre-upgrade database backup. Uninstall preserves monitoring
data and configuration by default; an explicit unchecked-by-default option removes monitoring data.

Detailed installation, first-run, operation, upgrade and troubleshooting instructions are in
[USER_GUIDE.md](USER_GUIDE.md).

## System requirements

- **Operating system:** 64-bit Windows 10 (build 19041 or later) or Windows 11 intended. Only
  Windows 10 Pro 22H2 (build 19045, x64) was technically validated. Other Windows versions have not
  been qualified.
- **.NET support note:** Windows 10 Pro 22H2 is technically tested but lies outside Microsoft's
  official .NET 10 Windows 10 support matrix (official .NET 10 Windows 10 support is limited to LTSC
  editions). Official Microsoft support for this configuration is not claimed.
- **Privileges:** local administrator approval through normal Windows UAC is required for
  installation and protected administrative operations. The desktop application runs non-elevated.
- **Disk space:** about 450 MB free for the self-contained application and runtime; no .NET runtime,
  SDK, Visual Studio, Python, Node.js or Inno Setup is required on the target computer. Monitoring
  data has a separate configurable managed budget (default 1 GiB).
- **Installer status:** unsigned; verify `SHA256SUMS.txt`.

## Privacy

- All monitoring data stays on the local computer. There is no cloud service, online account,
  external telemetry transmission, automatic rule download or embedded remote web content.
- Process command-line collection is disabled and not implemented for privacy reasons.
- URL query strings, fragments and user information are redacted before persistence and display.
- The monitoring database, configuration, logs and backups are protected to Administrators and
  SYSTEM. The desktop application runs without elevation and uses only the authenticated local
  named pipe; it never opens the database directly.
- Windows Event Log and ETW telemetry is stored locally only. Sensitive monitoring logs, database
  files, exports and configuration can contain usernames, host names, paths, addresses and security
  events; do not publish them in public issues. See [SECURITY.md](SECURITY.md).

## Known limitations

- **Detection-only:** no automatic process termination, connection blocking, firewall or audit-policy
  modification, file quarantine/deletion, account action or Defender interference. Not a replacement
  for antivirus software.
- **No command-line data:** process command-line collection is not implemented; one native rule is
  unavailable because it depends on command-line data.
- **No bundled external rule collections:** Sigma and YARA engines support local rule import, but no
  external Sigma or YARA rule collection is bundled or downloaded automatically. The default Sigma
  and YARA rule libraries are empty until an administrator imports approved local rules.
- **Audit-policy and telemetry coverage:** detection coverage depends on available telemetry, Windows
  audit policy and the monitored operating system. Missing or partial audit policies reduce coverage;
  encrypted or application-managed DNS is not visible.
- **Behavioral learning time:** adaptive behavioral baselines require seven eligible monitoring days
  (168 eligible hours) before deviation detection is fully active and pause or slow when monitoring
  stops.
- **Extreme telemetry overload:** monitoring and storage use bounded queues; extreme event bursts can
  cause dropped events or storage losses. Lossless operation is not claimed.
- **Monitoring can stop:** monitoring stops if the service is explicitly stopped (through
  Services/SCM, the desktop exit option that stops the service, or an administrator action). Normal
  tray minimization, desktop crashes, Windows logoff and shutdown do not stop the service.
- **Unsigned release candidate:** the installer and binaries are unsigned; Windows or antivirus
  reputation warnings may appear.
- **Performance targets:** some preferred CPU and working-set targets were not met (for example,
  desktop and service working sets around 150–225 MiB and desktop page-switching CPU around 4.6% in
  measurement). No claim is made that preferred resource targets are met.
- **No complete detection guarantee:** no intrusion detection system detects every intrusion; no open
  incidents is not proof that a computer is secure, and no YARA match is not proof of safety.
- **Known product defect in this release candidate:** in the incident detail pane, supporting evidence
  "Measured values" and "Missing information" fields may display .NET collection type names instead
  of formatted values. Evidence data is still stored correctly; the issue affects presentation only.
- **Unverified environment observations:** installation, multi-DPI, tray and long-running behavior
  were not qualified on every Windows version or display configuration. The 200% DPI tray and
  notification surface was not physically rendered on the test display (maximum scale 175%), although
  application windows were tested at 200% on a 2560×1440 display.

See [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) for the complete disclosures, including installer
security limitations and their mitigations.

## License

Windows Intrusion Monitor  
Copyright (c) 2026 Fettschuerzen Chad. All rights reserved.

License: **Proprietary Freeware** — free for personal and commercial use, all rights reserved. The
source code is private and is not published. Availability of this public distribution repository and
release downloads does not make the application open source and does not replace the license terms.

See [LICENSE.txt](LICENSE.txt) for the complete license. Third-party components remain governed by
their own licenses; see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and the
[licenses](licenses/) folder. The same license and third-party notice documents are installed with the
application.

## Support development

Donations are voluntary and are not required to use the application. If you find Windows Intrusion
Monitor useful, you can support development with Bitcoin:

`bc1pxur9qvufxc8nsv5u4s492tps3ncjcw0jsp3waq6n6n9rcrzf5raqj2jnmz`

Always verify the address before sending a payment.
