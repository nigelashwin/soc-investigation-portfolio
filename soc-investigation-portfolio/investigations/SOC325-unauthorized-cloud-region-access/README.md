# SOC L1 Alert Investigation Report

## SOC325 — Unauthorized Cloud Region Access Attempt

**Platform:** LetsDefend practice case  
**Event ID:** 303  
**Alert date:** 2024-09-24

| Verdict | Severity | Compromise confirmed | Device action |
|---|---|---|---|
| True Positive | Low | No | Blocked |

## 1. Alert Information

| Field | Details |
|---|---|
| Event ID | 303 |
| Rule | SOC325 - Unauthorized Cloud Region Access Attempt Detected |
| Alert Type | Web Attack |
| Severity | Low |
| Event Time | 2024-09-24 08:21:15 UTC+03:00 |
| Username | `test@letsdefend.io` |
| Source IP | `134.209.145.73` |
| Destination IP | `52.15.206.21` |
| Request | `POST /accounts/login HTTP/1.1` |
| HTTP Status | `403 Forbidden` |
| Device Action | Blocked |
| Trigger Reason | Too many access attempts with the same user in a short period from an unauthorized cloud region configured as unused or unsupported. |
| MITRE ATT&CK | T1535 (Unused/Unsupported Cloud Regions) was observed in the rule context. T1586, T1078, and T1133 were mapped by the rule but were not evidenced by this investigation. |


![Figure 1 — Alert details as displayed in the LetsDefend investigation channel](screenshots/figure-1-alert-details.png)

*Figure 1. Alert details as displayed in the LetsDefend investigation channel.*

## 2. Alert Summary

The detection rule fired on repeated login attempts against `test@letsdefend.io` from an IP address in a cloud region configured as unused or unsupported. The requests targeted the login endpoint (`POST /accounts/login`) and were denied with HTTP 403 Forbidden. The firewall recorded the activity as blocked.

## 3. Investigation Findings

| Area | Finding |
|---|---|
| Authentication activity | Repeated login-related requests from 12:25:12 to 13:21:11 (50 events in the log view). Firewall logs show every request as blocked and proxy logs return HTTP 403. Authentication logs show only failed logins from the source IP, with no successful login before or after the alert. |
| Related activity | The source IP only targeted `52.15.206.21`. No other alerts involved the target or target IP. |
| Endpoint check | Endpoint Security network actions (8 entries) contained no connection to or from `134.209.145.73`. |
| Cloud region | Flagged by the detection rule as an unauthorized region. The region and provider were not independently verified beyond the IP lookup described below. |
| User-Agent | `Mozilla/5.0` only. This is generic and cannot identify the client or establish intent on its own. |
| Request | `POST /accounts/login`, HTTP 403. |
| Security control | Firewall action was `blocked`; proxy `response_code` was `403`. Both controls denied the requests. |
| IP intelligence | Cisco Talos reported Bangalore, India; network owner DigitalOcean Inc.; sender IP reputation Neutral; web reputation Unknown. |

### 3.1 Log timeline

The log view contains 50 events from the source IP to the destination on port 443. Firewall entries carry the message “Suspicious activity from unused cloud region detected”, and proxy entries record the HTTP request details.


![Figure 2 — Firewall and proxy events](screenshots/figure-2-firewall-proxy-events.png)

*Figure 2. Firewall and proxy events from `134.209.145.73` to `52.15.206.21:443` (50 events).*

**Timestamp note:** Log timestamps (12:25:12–13:21:11) are later than the alert event time (08:21:15 UTC+03:00), and proxy entries show the date 25/Sep/2024. The time zone of each log source was not confirmed, so times are reported as displayed.

### 3.2 Blocking action and HTTP response

The firewall log records `action = blocked`, the proxy log records `response_code = 403`, and the proxy User-Agent is `Mozilla/5.0`.


![Figure 3 — Blocking action, HTTP response and User-Agent](screenshots/figure-3-blocking-action-http-response-user-agent.png)

*Figure 3. Key log fields: firewall action, proxy response code and User-Agent.*

### 3.3 Source IP intelligence

A Cisco Talos lookup for `134.209.145.73` reported the location as Bangalore, India, the network owner as DigitalOcean Inc., sender IP reputation as Neutral, and web reputation as Unknown. Geolocation describes the IP's reported location, not the operator's physical location or intent.


![Figure 4 — Cisco Talos IP intelligence](screenshots/figure-4-cisco-talos-ip-intelligence.png)

*Figure 4. Cisco Talos lookup for `134.209.145.73`: location, network owner and reputation.*

### 3.4 Endpoint network activity

The Network Action tab in Endpoint Security was reviewed for a link to the source IP. None of the listed destinations matched `134.209.145.73`, so no endpoint network activity relating to that IP was identified in the entries reviewed.


![Figure 5 — Endpoint Security network actions](screenshots/figure-5-endpoint-network-actions.png)

*Figure 5. Endpoint Security network actions: no entries relating to `134.209.145.73`.*

## 4. Observables

| Type | Value | Context |
|---|---|---|
| Source IP | `134.209.145.73` | Talos: Bangalore, India; owner DigitalOcean Inc.; reputation Neutral |
| Destination IP | `52.15.206.21` | Target of the requests, port 443 |
| Account | `test@letsdefend.io` | Account targeted by the login attempts |
| Endpoint | `POST /accounts/login` | Returned HTTP 403 |
| User-Agent | `Mozilla/5.0` | Generic; not identifying |

## 5. Validation Checklist

| Check | Status | Result |
|---|---|---|
| Firewall action confirmed as blocked | Completed | `action = blocked` in firewall logs |
| Proxy response confirmed | Completed | HTTP 403 Forbidden |
| Source IP checked with threat intelligence | Completed | Talos lookup completed; Neutral sender IP reputation |
| Authentication logs for the affected account | Completed | Only failed logins from the source IP; no successful login before or after the alert |
| Endpoint Security network actions | Completed | No activity relating to the source IP |
| Related alerts for the same account, source, or destination | Completed | Source IP only targeted `52.15.206.21`; no other alerts involved the target or its IP |

## 6. Analysis

The source IP belongs to DigitalOcean, a cloud hosting provider, which provides context for the rule's trigger involving access from an unauthorized cloud region. The volume and spacing of attempts over roughly an hour are consistent with automated or scripted activity, but this is not confirmed. Both the firewall and proxy denied every request, and the authentication logs show only failed logins from the source IP. The endpoint network activity reviewed showed nothing relating to that IP, so the attempts were stopped and no follow-on activity was identified in the reviewed endpoint entries.

Points to keep in mind:

- An IP geolocation result describes where the IP is registered or routed, not where the operator is or what they intend.
- A generic User-Agent such as `Mozilla/5.0` is easy to set and proves nothing by itself.
- MITRE techniques other than T1535 were mapped by the rule but were not supported by evidence in this investigation because no login succeeded.

## 7. Assessment and Verdict

| Assessment item | Result |
|---|---|
| Activity | Suspicious authentication attempts from a region classified as unauthorized by the detection rule |
| Potential risk | Unauthorized account access |
| Confirmed compromise | Not established from the evidence reviewed |
| Escalation to SOC L2 | Not required at this stage; escalate if the triggers in Section 8 occur |
| Final verdict | **True Positive** |

The alert is classified as True Positive because the activity matched the detection rule, not because a compromise was established. The requests were blocked by the firewall and returned HTTP 403 at the proxy, authentication logs showed no successful login before or after the alert, and the endpoint review showed no activity relating to the source IP.

## 8. Recommended Actions

1. **Monitor:** Watch for further attempts involving the same source IP, account, or destination IP.
2. **Escalate if needed:** Escalate to SOC L2 if there is evidence of a successful login, persistent activity, or possible account compromise.
3. **Review access controls:** Verify that the cloud-region policy is configured correctly and that unauthorized-region attempts are consistently blocked.
4. **Preserve records:** Retain the firewall and proxy logs, IP intelligence findings, and investigation notes for future reference.

## Appendix A — Reusable Report Structure

Use a consistent structure for other alert investigations:

| Section | What to include |
|---|---|
| Verdict summary | Verdict, severity, whether compromise is confirmed, and device action |
| Alert information | Alert fields, trigger reason, and ATT&CK mapping if shown |
| Alert summary | Two or three sentences explaining what fired and why |
| Investigation findings | Each area examined, supported by captioned evidence |
| Observables | IPs, accounts, URLs, hashes, and user agents with context |
| Validation checklist | Checks performed and checks still outstanding |
| Analysis | Why the evidence supports the verdict and limitations |
| Assessment and verdict | Activity, risk, compromise status, escalation decision, and classification |
| Recommended actions | Follow-up actions with enough detail for another analyst |

## Disclaimer

This is a LetsDefend training investigation, not a professional incident-response engagement. Findings are limited to the evidence reviewed in the exercise. Publish only screenshots and material you are permitted to share, and redact sensitive information before uploading.
