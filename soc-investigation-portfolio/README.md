# SOC Investigation Portfolio

A collection of hands-on SOC investigations completed in cybersecurity training environments such as LetsDefend. Each case documents alert triage, evidence reviewed, analysis, verdict, and recommended follow-up actions.

## Investigations

| Investigation | Summary | Verdict |
|---|---|---|
| [SOC325 — Unauthorized Cloud Region Access Attempt](investigations/SOC325-unauthorized-cloud-region-access/README.md) | Reviewed repeated login requests, firewall and proxy logs, authentication results, endpoint network activity, and source IP intelligence. | True Positive |

## Skills Demonstrated

- SOC Level 1 alert triage
- Firewall and proxy log analysis
- Authentication log review
- HTTP request and response analysis
- Source IP threat-intelligence research
- Evidence-based assessment and incident documentation
- Escalation recommendations

## Tools and Platforms

- LetsDefend
- Cisco Talos Intelligence
- GitHub

## Repository Structure

```text
soc-investigation-portfolio/
├── README.md
├── HOW-TO-UPDATE.md
└── investigations/
    └── SOC325-unauthorized-cloud-region-access/
        ├── README.md
        └── screenshots/
            ├── figure-1-alert-details.png
            ├── figure-2-firewall-proxy-events.png
            ├── figure-3-blocking-action-http-response-user-agent.png
            ├── figure-4-cisco-talos-ip-intelligence.png
            └── figure-5-endpoint-network-actions.png
```

## Disclaimer

These are training investigations for educational purposes, not professional incident-response engagements. Conclusions are limited to the evidence recorded in each report. Only publish screenshots and training material that you are permitted to share, and redact sensitive information before uploading.
