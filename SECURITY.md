# Security Policy

## Supported versions

| Version | Status | Security reports accepted |
| --- | --- | --- |
| `0.1.0-rc.1` | Current pre-release release candidate | Yes |
| Any other or earlier build | Unsupported / pre-release | No |

Only the current release candidate is monitored for security issues. This is a release candidate;
fixes may be delivered in a later release candidate or release.

## Reporting a vulnerability privately

Please use **GitHub private vulnerability reporting** for this repository:

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Provide a clear description of the issue, the affected version (`0.1.0-rc.1`), the affected
   component or page, reproduction steps, observed impact and any suggested mitigation.

Private vulnerability reporting keeps the details visible only to the repository maintainer while
the report is reviewed. If private vulnerability reporting is not available, open a minimal public
issue asking for a private reporting channel without including vulnerability details.

Do not include real monitoring databases, logs, exported monitoring data, configuration files,
credentials, personal system information or live malicious payloads in a report. Use sanitized
examples or synthetic reproduction data.

## Responsible disclosure

- **Do not publish vulnerability details, working exploits or sensitive monitoring data in public
  issues or discussions.** Public disclosure before a fix or mitigation is available may put users at
  risk.
- Give the maintainer a reasonable opportunity to investigate and prepare a fix before public
  disclosure. There is no invented response-time guarantee or stated service-level commitment.
- Do not access, modify or test systems or accounts you do not own or have explicit permission to
  test. Testing must be local and authorized.
- Do not use real attack infrastructure, credential attacks, malware or unauthorized remote access.
- When reporting, describe the security impact and the smallest safe reproduction. Redact usernames,
  host names, local account SIDs, private addresses, personal paths, domains and security events.

## Sensitive monitoring data warning

Windows Intrusion Monitor is a security monitoring product. Its logs, database, exports, configuration
and failure diagnostics can contain sensitive system information, including:

- Windows usernames, account SIDs and host names
- local file paths and executable metadata
- network addresses, ports, DNS queries and browsing-related telemetry
- Windows security, authentication and remote-session events
- detection findings, incidents, evidence and protection configuration

Never attach a monitoring database (`monitor.db*`), log file, exported monitoring data, protected
configuration file, protected setup diagnostics or an unredacted screenshot to a public GitHub issue.
If a maintainer requests diagnostic data, provide only the minimum sanitized excerpt required and
explain what was removed.

## Scope notes

- Report suspected defects in the application, installer, service, local IPC, YARA worker isolation,
  update/reinstall/rollback behavior and documentation handling privately first.
- The following are known limitations and design constraints rather than new vulnerabilities unless
  they have an unexpected impact: detection-only behavior; administrator/LocalSystem/kernel
  attacker capabilities; unsigned release warnings; absence of a bundled external rule collection;
  and lossless-operation limits under extreme telemetry overload. See
  [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).
- This project does not offer a bug bounty or payment program.
