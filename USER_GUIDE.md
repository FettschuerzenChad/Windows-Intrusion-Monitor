# Windows Intrusion Monitor 0.1.0-rc.1 — User Guide

This guide covers installation, first use, desktop application behavior, background monitoring,
detection features, storage, privacy, upgrade and troubleshooting for Windows Intrusion Monitor
`0.1.0-rc.1` (file version `0.1.0.0`).

Windows Intrusion Monitor is a local, **detection-only** intrusion detection and security monitoring
application. It observes local process, network, DNS, Windows access and authentication activity and
explains findings and incidents. It never terminates processes, blocks connections, modifies firewall
or audit policy, quarantines files, disables accounts or interferes with Microsoft Defender. It is
not a replacement for antivirus software.

## 1. System requirements and package contents

- **Operating system:** 64-bit Windows 10 (build 19041 or later) or Windows 11 intended. Only Windows
  10 Pro 22H2 (build 19045, x64) was technically validated. Other Windows versions have not been
  qualified.
- **.NET support note:** Windows 10 Pro 22H2 is technically tested but is outside Microsoft's
  official .NET 10 Windows 10 support matrix (official .NET 10 Windows 10 support is limited to LTSC
  editions). Official Microsoft support is not claimed.
- **Privileges:** Local administrator approval through normal Windows UAC is required for
  installation and protected administrative operations. The desktop application itself runs
  non-elevated.
- **Disk space:** About 450 MB free for the self-contained application and runtime. No .NET runtime,
  SDK, Visual Studio, Python, Node.js or Inno Setup is required on the target computer. Monitoring
  data has a separate managed storage budget (default 1 GiB).
- **Release files:**
  - `Windows_Intrusion_Monitor_Setup_0.1.0-rc.1_x64.exe` — unsigned self-contained installer
  - `SHA256SUMS.txt` — SHA-256 checksum for the installer
  - Public documentation (`README.md`, this guide, `KNOWN_LIMITATIONS.md`, `SECURITY.md`,
    `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` and `licenses/`)

The application is proprietary freeware. Its source code is private.

## 2. Installation

1. Verify the installer checksum before running it:

   ```powershell
   Get-FileHash .\Windows_Intrusion_Monitor_Setup_0.1.0-rc.1_x64.exe -Algorithm SHA256
   ```

   Compare the result with `SHA256SUMS.txt`.

2. Sign in as the interactive administrator and run the installer, approving the normal Windows UAC
   prompt in the same session. Over-the-shoulder elevation from a different administrator account is
   refused by this release candidate.
3. The installer is unsigned. Windows SmartScreen or antivirus reputation warnings may appear. Do not
   disable Windows security protections; verify the checksum and only run the installer if you trust
   the source.
4. Read the important information page. It covers detection-only behavior, privacy, compatibility
   and the unsigned status.
5. Review installation options:
   - **Start Menu shortcut** (default enabled)
   - **Desktop shortcut** (optional, default disabled)
   - **Start the desktop application at Windows login** (optional, default disabled; applies to the
     interactive user only and can be changed later in Settings)
   - **Launch the desktop application after installation** (enabled when Setup can safely launch it
     as the original non-elevated user; if Setup was started from an already elevated shell, launch
     the application from the Start Menu instead)
6. Setup performs a read-only ownership and state preflight before creating the application
   directory or copying payload. Setup installs to fixed protected locations:
   - Application: `C:\Program Files\WindowsIntrusionMonitor`
   - Data and configuration: `C:\ProgramData\WindowsIntrusionMonitor` (Administrators and SYSTEM
     only)
7. Setup registers the `WindowsIntrusionMonitor` Windows Service as LocalSystem with automatic startup
   and Service Control Manager recovery (restart after 5 s / 10 s / 30 s, 24 h reset period) and
   starts it after installation.

### Initial viewer authorization

The desktop application connects only over the authenticated local named pipe. The installer resolves
the interactive desktop user from the verified Windows shell process owner in the active session. That
user's Windows SID is added to `Ipc.AuthorizedViewerIdentities` together with
`BUILTIN\Administrators`. The elevated administrator account used to approve UAC is not treated as
the interactive user.

If the interactive user cannot be established reliably, only `BUILTIN\Administrators` is authorized
and Setup tells you to use this administrator-controlled procedure:

1. As an elevated administrator, edit
   `C:\ProgramData\WindowsIntrusionMonitor\config\monitor.json`.
2. Add the intended user's Windows SID (for example `S-1-5-21-...-1001`) to
   `Ipc.AuthorizedViewerIdentities`.
3. Restart the `WindowsIntrusionMonitor` service.

Additional viewers always require explicit administrator approval; all local or authenticated users
are never authorized automatically.

## 3. Starting and using the desktop application

- Start **Windows Intrusion Monitor** from the Start Menu or the optional desktop shortcut. Run it as
  a normal non-elevated Windows user. Never configure it to run as administrator or LocalSystem.
- The desktop application connects to the service over the authenticated local named pipe and shows
  the current monitoring state, pages and stored history. It never accesses the monitoring database
  directly.
- If the desktop cannot connect, confirm the service is running (`services.msc`), confirm your
  Windows account has an authorized viewer SID, and confirm the desktop is running non-elevated as
  that user.
- If the desktop starts while the monitoring service is stopped, a banner displays the actual
  Service Control Manager status and offers **Start monitoring service**. Starting requires normal
  UAC administrator approval; after a successful start the desktop reconnects automatically.
- The footer shows connection state, service status, last successful refresh, service version and
  your viewer/administrator role.

### Desktop pages

- **Dashboard** — connection and monitoring state, active incidents and severity, detection coverage,
  database usage, YARA and behavioral learning status, network activity chart, recent incidents,
  recent findings and recent monitoring interruptions.
- **Incidents** — confirmed incidents with filtering, explanation, promotion reason, risk
  contribution breakdown, triggered rules, related process identities, related entities,
  supporting evidence, related findings, unavailable data, suggested investigation actions and state
  history. Incident state actions require elevated administrator privileges. No automatic response
  action is taken.
- **Findings** — findings retained without incident promotion, with detail and evidence.
- **Live Network** — observed TCP/UDP endpoints and connections with filtering by protocol, address
  family, view, address scope and search. Connection detail includes process attribution, domain
  association from local DNS telemetry and related DNS observations. The application never blocks
  connections, modifies firewall rules or performs reputation lookups.
- **Processes** — composite process identity inventory and investigation, including process ancestry,
  related connections, findings and incidents.
- **DNS Activity** — DNS queries, aggregated domains/addresses and anomaly findings, with a stated
  limitation that encrypted or application-managed DNS is not visible.
- **Access History** — Windows authentication events, remote interactive sessions and related
  security events. A network logon (type 3) is not remote control; remote interactive logon (type
  10) and remote sessions are shown separately.
- **Detection Rules** — native rules with enablement state and detail; Sigma rule management and
  local YAML import; and Rule Coverage.
- **YARA Scanner** — YARA-X engine status, local rule import, manual local file snapshot scanning,
  security limitations and recent scan outcomes.
- **Behavioral Learning** — adaptive baseline learning mode, eligible monitoring duration, progress,
  feature table, recent deviations, limitations and administrator baseline reset/exclusion actions.
- **Trust & Exceptions** — scoped trust exceptions with separate authorization, suppression and
  baseline-learning effects and change history.
- **Monitoring Health** — service, telemetry sources, ETW providers, Event Log channels, detection
  engines, storage and gap health; and Audit Coverage.
- **Settings / About** — per-user desktop preferences, notifications, storage budget and retention,
  detection configuration state, exports, backup, licenses and support information.

### Audit Coverage and Rule Coverage

Monitoring Health → **Audit Coverage** and Detection Rules → **Rule Coverage** use a consistent
layout with a summary, a structured sortable table and a selected-item detail panel.

- **Audit Coverage** is strictly read-only. It shows Enabled, Partially enabled, Disabled and other
  states (for example Unknown) and the evaluated policy total. The table shows audit policy, status,
  event IDs and affected rule count. Details show audit settings, dependent rule names, monitoring
  limitation, administrator guidance (omitted for fully enabled policies) and expandable technical
  details. The application never changes audit policy.
- **Rule Coverage** shows Full, Partial, Unavailable and Unknown counters, total rules, a coverage
  filter and search by rule ID, rule name or category. Operational rule status and effective
  telemetry coverage are independent concepts. Full coverage reflects currently available telemetry
  and does not guarantee intrusion detection.

## 4. Background service behavior

- The `WindowsIntrusionMonitor` Windows Service runs as LocalSystem with automatic startup and SCM
  recovery. It collects local ETW process, network, DNS and WinINet telemetry and selected Windows
  Event Log channels, correlates activity, evaluates detection and persists history to the protected
  SQLite database at `C:\ProgramData\WindowsIntrusionMonitor\data\monitor.db` (database schema
  version 5).
- Monitoring is detection-only and does not intervene in the system.
- Health and Degraded text names failed ETW providers or missing coverage. The application does not
  claim healthy monitoring when a required provider failed or when telemetry is incomplete.
- Missing or partial audit policies reduce effective detection coverage; absence of findings is not
  evidence that activity did not occur.

### Exiting the desktop application and service lifecycle

By default, exiting the desktop application (main window or tray **Exit desktop**) leaves the
monitoring service running in the background.

Settings → **General** includes **"Stop monitoring service when exiting the desktop application"**
(per-user preference, unchecked by default) with a consequence explanation. Main-window and tray
Exit open the same themed exit confirmation dialog with two choices:

1. **Exit desktop application only** — background monitoring continues.
2. **Exit application and stop monitoring service** — stopping suspends security monitoring and
   requires normal UAC administrator approval. The dialog displays an explicit warning and offers
   **Remember my choice**.

Stopping uses a graceful Windows Service Control Manager stop operation only (no forced
termination):

- Telemetry sources stop and pending telemetry is drained.
- The storage writer drains and Event Log bookmarks are committed.
- Behavioral baseline checkpoint is forced.
- YARA worker is cancelled and cleaned up.
- SQLite connections close cleanly.

An intentional stop does not trigger SCM failure recovery, and automatic startup at boot is
preserved. Cancelled UAC approval or a stop failure reports the error with **Retry**, **Cancel** or
**Exit desktop only**; the desktop does not exit until the requested stop is confirmed.

Minimizing to tray, desktop crashes, Windows logoff and Windows shutdown never stop the service.

## 5. Tray and notifications

- The tray icon reflects monitoring state with distinct Operational, Degraded, Critical and
  Disconnected states and supports 16–64 px icon sizes.
- The tray menu opens the main window, incidents or monitoring health, toggles notifications/quiet
  mode, or exits the desktop application using the same configured exit behavior and confirmation
  dialog as the main window.
- Closing or minimizing to tray and start-minimized behavior are configurable in Settings → General.
  The optional per-user login startup entry is independent of the Windows Service automatic startup
  and applies only to the current user.
- Desktop notifications are shown by the non-elevated desktop process. Settings → **Notifications**
  configures:
  - Enable/disable desktop notifications
  - Minimum severity for ordinary incidents
  - Important remote-access notifications
  - Monitoring-integrity / coverage-loss notifications
  - Historical replay notifications (disabled by default)
  - Sound, quiet mode with suppressed digest, and maximum notifications per minute
- Default policy: Medium/High/Critical incidents notify; Low/Informational ordinary findings do not;
  important verified remote-access observations notify per dedicated preference; significant
  monitoring-integrity loss notifies; historical replay is suppressed; duplicates and unchanged
  incidents are suppressed with escalation notifications. Lock-screen-safe text omits account names,
  addresses and paths.
- **Send clearly marked test notification** requires elevated administrator privileges and is
  disabled in the normal production configuration. Notifications are delivered by the desktop
  application, not by the background service.

## 6. Incidents, findings and evidence

- Incidents aggregate related findings with explainable risk scoring, evidence snapshots, risk
  contribution breakdown and state history. Independent supporting facts contribute risk separately;
  duplicated or repeated observations are suppressed.
- Open an incident from the Incidents page to review explanation, promotion reason, triggered rules,
  risk contributions, related process identities, related entities, supporting evidence, related
  findings, unavailable data/limitations, contradictory evidence, suggested investigation actions
  and state history.
- Incident state actions (**Acknowledge**, **Resolve**, **Mark false positive**, **Reopen**) require
  elevated administrator privileges and explicit confirmation. Original evidence and state history
  are preserved. Marking false positive does not create a trust exception.
- **Propose exception** opens Trust & Exceptions with an unvalidated proposal; explicit administrator
  review and confirmation are required before saving.
- Findings that are not promoted to incidents remain queryable as bounded findings.
- No automatic response action is taken for any finding or incident.

## 7. Detection rules, Sigma, YARA and trust exceptions

### Native detection rules

- The application contains 59 native rules, of which 58 are evaluable.
- Rule `LOL-008` is explicitly `Unavailable` because it depends on process command-line data, which is
  not collected for privacy reasons.
- Coverage is reported separately from execution health; partial audit-policy, metadata enrichment or
  persistence-inventory coverage is shown with its reasons.
- Enabling or disabling a native rule requires elevated administrator privileges, writes protected
  configuration and requires a service restart; the service is never restarted automatically.

### Sigma rules

- Native bounded Sigma subset engine with a documented supported rule format and field mapping
  catalog.
- External Sigma rule imports are available through **Detection Rules → Sigma Rules → Import local
  YAML rules**. Rule files are read from your computer only; no rule collection is downloaded or
  activated automatically.
- The default production Sigma rule directory is empty until an administrator imports approved local
  rules. No production external Sigma rule collection is bundled.
- Rule management (import, enable, disable, remove, revalidate) requires elevated administrator
  privileges. Every rule must validate before the existing set is replaced.

### YARA-X scanner

- Optional isolated YARA-X scanner worker (`yara-worker\Monitor.Detection.Yara.Worker.exe`) runs in
  a no-capability AppContainer with Job Object resource limits, snapshot-only bounded scanning and
  read-only per-invocation sandbox.
- YARA is disabled by default and automatic finding-triggered scanning is disabled by default.
- External YARA rule imports are available; rule directories are empty until an administrator imports
  approved local rule files.
- Manual scanning reads a snapshot of a local file you select (up to 4 MiB) and sends it to the
  service for scanning. The service never accepts a server-side filesystem path. No file is modified,
  quarantined or deleted.
- A no-match result does not establish that a file is safe; a match is not proof of malicious intent;
  an incomplete scan is not a negative result. Native YARA-X engine vulnerabilities remain external.

### Trust exceptions

- Trust exceptions are scoped and have separate effects: explicit authorization, suppress findings,
  suppress incident promotion and exclude from behavioral learning.
- Creating, enabling, disabling or removing exceptions requires elevated administrator privileges and
  explicit confirmation. Changes are audited with actor and reason. Protected significant categories
  remain visible as required.

## 8. Behavioral learning

- Adaptive behavioral baselines are enabled by default in `InitialLearning` mode.
- Initial learning requires **seven eligible monitoring days (168 eligible hours)** of actual
  monitored activity, not installation elapsed time.
- The Behavioral Learning page shows learning mode, progress, eligible duration, mature/immature
  feature counts, behavioral identity count, checkpoint/restore state, excluded observations,
  monitoring gaps and deviations.
- Learned baselines are bounded, use poisoning safeguards and persist through checkpoints with the
  protected database.
- A mature behavioral baseline describes previously observed behavior; it is not proof that an
  application or identity is safe or authorized. Learning pauses or slows when monitoring is stopped
  or telemetry is unavailable.
- Baseline management actions (freeze/resume adaptation, reset feature, reset all baselines, exclude
  identity) require elevated administrator privileges and explicit confirmation.

## 9. Storage, retention, backup and export

- The managed storage budget defaults to **1 GiB** and is configurable in Settings → **Storage**
  (512 MiB, 1 GiB, 2 GiB, 5 GiB, 10 GiB, 20 GiB or custom MiB).
- Default retention values:
  - Process history: 7 days
  - Detailed network history: 7 days
  - DNS and web request history (WinINet): 7 days
  - Network summary history: 30 days
  - DNS summary history: 30 days
  - Security events: 90 days
  - Health and gap history: 90 days
  - Incident history: 180 days
  - Unresolved incidents: 365 days
  - Unpromoted findings: 168 hours
- Configuration changes in Storage are validated, written safely to protected configuration and
  require an explicit service restart. The service is never restarted automatically. Changing
  capacity or retention never directly deletes the database; changes apply through existing retention
  mechanisms after restart.
- **Create protected backup** uses the SQLite online backup API and verifies integrity. Requires
  elevated administrator privileges.
- **Export** writes historical data (processes, connections, traffic, traffic-by-process,
  DNS, authentication, security events, remote sessions) as JSON or CSV to a local path chosen by the
  user, using the signed-in user's filesystem permissions. Limits are bounded (1–2000 records).
- Storage health reports write-ahead log, database, budget, available disk and drops. Storage pressure
  or degradation is reported honestly.

## 10. Upgrade, reinstall and uninstall

- Upgrading/reinstalling with a newer installer stops the service gracefully, verifies product
  ownership, preserves configuration, monitoring data, history, behavioral baselines, imported
  Sigma/YARA rules, exceptions, viewer authorization and preferences, creates a consistent
  pre-upgrade database backup, and replaces binaries safely.
- Downgrades are refused.
- Uninstall through **Settings → Apps** or **Control Panel → Programs and Features**.
- Uninstall **preserves** monitoring data, incident history, behavioral baselines, imported rules,
  exceptions, protected configuration, backups and exports by default.
- The uninstaller offers an explicit unchecked-by-default option **Also remove monitoring data and
  configuration** with an additional irreversible-deletion warning. Reinstalling after a
  data-preserving uninstall recognizes and reuses existing protected data.
- Setup refuses to overwrite a service or directory that does not carry the product ownership marker.
  Do not bypass such a refusal.

## 11. Privacy

- All monitoring data stays on the local computer. There is no cloud service, online account,
  external telemetry transmission, automatic rule download or embedded remote web content.
- Process command-line data is not collected.
- URL query strings, fragments and user information are redacted before persistence and display.
- The SQLite database, configuration, logs, backups and exports are protected to Administrators and
  SYSTEM (owner-chosen export destinations use the signed-in user's filesystem permissions).
- The desktop application runs without elevation, communicates only with the local monitoring service
  over the authenticated local named pipe and never accesses the monitoring database directly.
- The application is detection-only and performs no automatic intervention.

## 12. Troubleshooting

- **Desktop cannot connect / authorization denied:** confirm the `WindowsIntrusionMonitor` service is
  Running; confirm your Windows account/SID is in `Ipc.AuthorizedViewerIdentities`; confirm the
  desktop is running non-elevated as the authorized user.
- **Degraded monitoring:** open Monitoring Health. Missing audit policy or failed ETW providers are
  reported by name. The application does not claim healthy monitoring when required telemetry failed.
- **Setup reports an unrelated service or directory:** Setup refuses to overwrite a service or
  directory that does not carry the product ownership marker; review the message and do not bypass
  it.
- **Setup failed and rolled back:** review the protected failure staging diagnostics at
  `C:\ProgramData\WIM-Setup-0.1.0-rc.1\wim-install.log` (Administrators/SYSTEM only) and Setup's own
  `%TEMP%\Setup Log*.txt`. Pre-existing owner data and pre-upgrade database backups are preserved.
  Review and remove that protected staging directory before retrying (Setup refuses to reuse an
  existing staging directory).
- **Windows warns about the installer:** expected for the unsigned release candidate. Verify the
  SHA-256 checksum and do not disable SmartScreen or antivirus protections.
- **License documents:** Settings → **About** opens the installed `LICENSE.txt` and
  `THIRD_PARTY_NOTICES.txt` locally without an internet connection.

## 13. Additional information

- [README.md](README.md) — overview, features, screenshots and download instructions
- [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) — full limitations and disclosures
- [SECURITY.md](SECURITY.md) — private vulnerability reporting and sensitive-data guidance
- [LICENSE.txt](LICENSE.txt) — Proprietary Freeware license
- [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and [licenses/](licenses/) — third-party notices
