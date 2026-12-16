# SOC L1 Investigation Portfolio

Welcome to my SOC Level 1 investigation portfolio. This repository documents my hands-on practice in security alert triage, log analysis, threat intelligence research, and incident investigation using cybersecurity training platforms.


## Investigation Reports

| Case | Alert | Severity | Verdict | Report |
|---|---|---|---|---|
| SOC325 | Unauthorized Cloud Region Access Attempt Detected | Low | True Positive | [View Investigation](soc-investigation-portfolio/investigations/SOC325-unauthorized-cloud-region-access/README.md) |

### Featured Investigation: SOC325

**Platform:** LetsDefend  
**Alert:** Unauthorized Cloud Region Access Attempt Detected  
**Event ID:** 303

The investigation examined repeated login attempts from a cloud-hosted IP address. Firewall logs showed the requests were blocked, proxy logs returned HTTP 403, and the reviewed authentication logs contained no successful login from the source IP.

**Outcome:** The alert was classified as a True Positive because the activity matched the detection rule. No account compromise was confirmed from the evidence reviewed.

[**Read the full SOC325 investigation →**](soc-investigation-portfolio/investigations/SOC325-unauthorized-cloud-region-access/README.md)

## Skills Practised

- Security alert triage and validation
- Firewall, proxy, and authentication log analysis
- IP address threat intelligence research
- MITRE ATT&CK technique mapping
- Evidence-based investigation and verdict documentation
- Escalation decisions and recommended security actions

## Repository Structure

- `soc-investigation-portfolio/` — investigation reports, screenshots, and portfolio documentation.

## About This Portfolio

This portfolio is part of my ongoing development towards a SOC Analyst L1 role. The investigations are based on cybersecurity training exercises and are intended to demonstrate my analytical process, documentation, and security investigation skills.

*Training and lab investigations do not represent real-world incident response engagements.*
