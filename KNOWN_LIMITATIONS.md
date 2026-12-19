# Windows Intrusion Monitor 0.1.0-rc.1 — Known Limitations and Disclosures

This document lists the known limitations, unverified environments, security limitations and known
product defects for Windows Intrusion Monitor `0.1.0-rc.1` (file version `0.1.0.0`). It distinguishes
known product defects from unverified environment-specific observations. The application is
detection-only and is not a replacement for antivirus or endpoint protection software.

## Compatibility and platform support

- **Validated platform:** Windows 10 Pro 22H2 (build 19045, x64) was technically validated on the
  development host. Windows 10 builds 19041 and later, Windows 11 and other Windows editions are
  intended targets but have **not** been actually qualified. Complete Windows compatibility is not
  claimed.
- **Official .NET 10 support distinction:** Windows 10 Pro 22H2 is technically tested but lies
  outside Microsoft's currently documented official .NET 10 Windows 10 support matrix (official
  .NET 10 Windows 10 support is limited to LTSC editions, and Windows 10 22H2 consumer support ended
  on 2025-10-14). Official Microsoft support for this configuration is not claimed. This is a
  platform/compliance limitation, not a demonstrated product code defect.
- **Other environments:** multi-DPI and long-running behavior were not qualified on every display or
  hardware configuration. The 200% DPI tray and notification surfaces were not physically rendered
  because the test display's maximum scale was 175%; application windows were qualified at 200% on a
  2560×1440 display at actual 192 DPI.

## Installer and release candidate

- **Unsigned installer and binaries:** No code-signing certificate was available for this release
  candidate. The installer and all binaries are **unsigned**. Windows SmartScreen, download
  reputation or antivirus warnings may appear. No self-signed certificate was created and no trust
  store was modified. Verify the SHA-256 checksum in `SHA256SUMS.txt` before running the installer.
- **Interactive-session installation:** Initial installation is restricted to the interactive
  administrator's own session (same account that authorizes UAC). Over-the-shoulder elevation from
  another administrator account and unresolved interactive sessions are refused.
- **Inno Setup temporary Setup-engine extraction (residual framework limitation):** Inno Setup
  extracts its temporary Setup engine into a `%TEMP%` subdirectory before installer scripting runs;
  that location inherits the normal user temp ACL. Installer code cannot protect that pre-code
  extraction. The installer mitigates this by restricting installation to the interactive
  administrator's own session, staging and SHA-256-verifying all product helpers, configuration and
  payload in a SYSTEM-owned, SYSTEM/Administrators-only protected staging directory before
  privileged execution, hardening temporary directories used for logs, and enabling Inno Setup 7
  RedirectionGuard. Malicious software running as the same administrator account remains a residual
  risk; do not run untrusted software during installation. This release candidate is not qualified
  for over-the-shoulder deployment.
- **Failed-setup diagnostics:** A failed privileged helper step preserves protected diagnostics in
  `C:\ProgramData\WIM-Setup-0.1.0-rc.1` (`wim-preflight.kv`, `wim-preflight.log`, `wim-install.log`,
  Administrators/SYSTEM only). Review and remove that protected staging directory before retrying
  Setup; Setup refuses to reuse an existing staging directory. Pre-existing owner data and
  pre-upgrade database backups are preserved.
- **Installation privileges:** Installation and protected administrative operations require normal
  Windows UAC approval. If Windows or security software suppresses the UAC request and Setup reports
  that administrator rights are required, allow the unsigned installer if you trust it and retry
  from the interactive administrator's own non-elevated session.

## Detection and monitoring coverage

- **Detection-only operation:** The application never terminates processes, blocks connections,
  modifies firewall or audit policy, quarantines or deletes files, disables accounts, disconnects
  sessions or interferes with Microsoft Defender. It is not an antivirus replacement and does not
  prevent attacks or guarantee system safety.
- **No complete detection coverage:** No intrusion detection system detects every intrusion. No open
  incidents is not proof that a computer is secure. No YARA match is not proof of safety, and a YARA
  match is not proof of malicious intent.
- **Telemetry and audit-policy dependency:** Detection coverage depends on available local telemetry
  and Windows audit policy. Required ETW providers (`Microsoft-Windows-Kernel-Process`,
  `Microsoft-Windows-Kernel-Network`) require the privileged service; missing audit subcategories
  (for example Security System Extension event 4697) reduce effective coverage for dependent rules.
  Audit inspection is read-only and never modifies audit policy. The application reports degraded
  monitoring and names missing providers or policies rather than claiming healthy coverage.
- **No process command-line collection:** Process command-line data is not collected for privacy
  reasons. Native rule `LOL-008` is therefore explicitly `Unavailable`; other command-line-dependent
  detection is not possible.
- **DNS and network visibility limits:** DNS observation covers local DNS Client telemetry and does
  not see encrypted or application-managed DNS. Absence of DNS or network telemetry is not evidence
  of absence of communication. No reverse-DNS, reputation lookup or packet-content inspection is
  performed.
- **Persistence inventory scope:** Only registry Run/RunOnce entries and Startup folders are
  inventoried; WMI subscriptions and other autostart mechanisms are not covered. Per-user inventory
  can be incomplete for unavailable or inaccessible user profiles.
- **No external rule collections bundled:** The native rule catalog contains 59 rules (58 evaluable).
  Sigma and YARA-X engines are implemented and support explicit local rule import, but **no external
  Sigma or YARA rule collection is approved, bundled or downloaded automatically**. Default external
  rule libraries are empty. Native-only operation is the default.
- **YARA-X scanning limits:** YARA is optional, disabled by default, snapshot-only and bounded to
  4 MiB per scanned file; automatic finding-triggered scanning is disabled by default. The worker is
  isolated with AppContainer and Job Object restrictions, but native YARA-X engine vulnerabilities
  remain external and the worker is not a complete OS security boundary against all host threats. No
  automatic rule updates exist.
- **Behavioral learning time:** Adaptive behavioral baselines require seven eligible monitoring days
  (168 eligible hours) of actual monitored activity before deviation detection is fully active.
  Learning pauses or slows when monitoring stops or telemetry is unavailable. A mature baseline
  describes previously observed behavior and is not proof that an application or identity is safe or
  authorized.
- **Extreme telemetry overload:** Monitoring and storage use bounded queues. Severe telemetry bursts
  can cause dropped events, incomplete findings or storage losses; lossless operation during
  arbitrary overload is not claimed. Capacity-driven losses are reported in service health.
- **Monitoring can stop:** Monitoring stops when the monitoring service is explicitly stopped (for
  example through Services/SCM, the optional desktop exit action that stops the service, or an
  administrator action). Stopping suspends monitoring until the service is started again or Windows
  starts it automatically at boot. Minimizing to the tray, an unexpected desktop crash, Windows
  logoff and system shutdown never stop the service. Automatic startup and SCM recovery are
  preserved for unexpected failures.
- **Self-protection boundary:** Administrator, LocalSystem or kernel-level attackers can bypass
  user-mode monitoring and controls by design.
- **Preferred performance targets:** Some preferred CPU and working-set targets were not met and are
  not claimed as met. Measured examples include desktop working set around 162–225 MiB and service
  steady working set around 150–185 MiB (preferred target below 150 MiB), desktop page-switching CPU
  around 4.6% total, and dashboard full-sequence CPU around 0.45–0.86% (preferred below 0.5% with run
  variance).

## Desktop application and administration

- **Administrative operations require explicit UAC elevation:** Service configuration, rule,
  baseline and exception changes require a separate explicitly elevated desktop launch through
  normal Windows UAC. There is no general in-app elevation broker or silent elevation. The only
  in-app UAC helper is the narrow installed helper used for the explicit monitoring service
  start/stop lifecycle action; ordinary users gain no service-control permissions.
- **Viewer authorization:** Only explicitly authorized Windows viewer identities can connect through
  the local named pipe. If the interactive user cannot be resolved reliably during installation,
  only `BUILTIN\Administrators` is authorized and an administrator must add the intended user SID to
  `Ipc.AuthorizedViewerIdentities` in the protected configuration and restart the service.
- **Session 0 worker isolation:** Running the AppContainer YARA worker from the session 0 service
  requires a narrow windowstation/desktop read access entry as part of its isolation setup.
- **Tray/notification DPI 200%:** The 200% DPI tray and notification surface was not physically
  rendered on the test display because its maximum scale was 175%.

## Known product defects in this release candidate

- **Incident evidence collection presentation:** In the incident detail pane, the supporting evidence
  lines labelled **"Measured values"** and **"Missing information"** can display .NET collection type
  names (for example `System.Collections.Generic.Dictionary` or `System.Collections.Generic.List`)
  instead of the formatted values. The underlying evidence data is stored correctly in the database;
  the defect affects presentation in the desktop detail pane only and does not change detection,
  risk scoring or incident state.

## Unverified environment-specific observations

The following are observations about the test environment, not established product defects:

- The desktop application displays an amber stopped-service banner when the Windows Service is
  stopped or not installed on the test computer. The public screenshots were captured on an isolated
  fixture with the test computer's service stopped; this is not a normal post-installation monitoring
  state.
- Live audit-policy inspection reports `Unknown` when the process cannot read audit policy on the
  host; it does not mean audit policy was modified by the application.

## License and third-party components

Windows Intrusion Monitor is Copyright (c) 2026 Fettschuerzen Chad. All rights reserved. It is
Proprietary Freeware, free for personal and commercial use, all rights reserved; see `LICENSE.txt`.
Third-party components remain governed by their own licenses and copyright notices in
`THIRD_PARTY_NOTICES.txt` and the `licenses/` folder. The release candidate is unsigned; publisher
metadata names Fettschuerzen Chad but is not a code-signing certificate subject.
