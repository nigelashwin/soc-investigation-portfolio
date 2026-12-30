# SOC L1 Investigation Portfolio

Welcome to my SOC Level 1 investigation portfolio. This repository documents my hands-on practice in alert triage, log and endpoint analysis, threat intelligence research, and incident investigation using cybersecurity training platforms.

## Investigation Reports

| Case | Alert | Type | Severity | Verdict | Compromise | Report |
|---|---|---|---|---|---|---|
| SOC335 | CVE-2024-49138 Exploitation Detected | Privilege Escalation | Medium | True Positive | Confirmed | [View](soc-investigation-portfolio/investigations/SOC335%20%E2%80%94%20CVE-2024-49138%20Exploitation%20Detected/README.md) |
| SOC325 | Unauthorized Cloud Region Access Attempt Detected | Web Attack | Low | True Positive | Not confirmed | [View](soc-investigation-portfolio/investigations/SOC325-unauthorized-cloud-region-access/README.md) |

## Featured Investigation: SOC335

**CVE-2024-49138 Exploitation Detected**  
**Platform:** LetsDefend | **Event ID:** 313 | **Device action:** Allowed

This investigation examined a suspected privilege escalation on a Windows host.

- **Access:** Failed RDP logins from an external IP were followed by a successful logon from the same address.
- **Execution:** PowerShell downloaded a password-protected archive, extracted it and launched `svohost.exe`.
- **Analysis:** The file hash matched the alert, and VirusTotal described behaviour consistent with CVE-2024-49138 exploitation.
- **Escalation of privilege:** PowerShell was then recorded running as `NT AUTHORITY\SYSTEM` with `svohost.exe` as its parent.

**Outcome:** True Positive with host compromise confirmed. Escalation to SOC L2 and host containment were recommended. The link in time between the RDP logon and the endpoint activity remains unconfirmed because log time zones were not verified.

[**Read the full SOC335 investigation →**](soc-investigation-portfolio/investigations/SOC335%20%E2%80%94%20CVE-2024-49138%20Exploitation%20Detected/README.md)

## Skills Practised

| Area | Skills |
|---|---|
| Alert triage | Alert validation, verdict classification, escalation decisions |
| Log analysis | Firewall, proxy and authentication logs, including RDP logon events |
| Endpoint investigation | Process relationships, PowerShell command history, network activity review |
| Threat intelligence | IP reputation lookups, file hash analysis, CVE research |
| Reporting | MITRE ATT&CK mapping, evidence-based documentation, response recommendations |

**Tools used:** LetsDefend, VirusTotal, Cisco Talos

## Repository Structure

- `soc-investigation-portfolio/investigations/`: one folder per case, each with its report and screenshots.

## About This Portfolio

This portfolio is part of my ongoing development towards a SOC Analyst L1 role. The investigations are based on cybersecurity training exercises and are intended to demonstrate my analytical process, documentation and investigation skills.

*Training and lab investigations do not represent real-world incident response engagements.*
