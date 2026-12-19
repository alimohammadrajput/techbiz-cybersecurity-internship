# SOC Analyst Track — TechBiz Security

Documentation and lab reports from the **SOC Analyst** remote internship track at **TechBiz Security** (November – December 2026).

## Tools & Focus Areas
- **SIEM & Log Analysis:** Splunk (SPL) · Linux authentication logs (`auth.log`)
- **Alert Triage & DFIR:** LetsDefend · False-positive verification · Incident timeline reconstruction
- **Reporting:** Structured investigation summaries and evidence documentation

## Key Labs & Investigations

### 1. LetsDefend Alert Triage (`SOC113`)
- **Event ID:** `44`
- **Workflow:** Reviewed alert details, validated context/artifacts, and investigated potential malicious activity.
- **Outcome:** Closed as a **False Positive** with documented triage justification.

### 2. Splunk Capstone Investigation (`soc_capstone_auth.log`)
- **Target Host:** `web-srv-01`
- **Scope:** Built and ran Splunk queries to analyze:
  - SSH login attempts (successful and failed)
  - Targeted usernames from failed authentication events
  - Privilege escalation / `sudo` command execution logs
  - Chronological incident timeline reconstruction

## Uploaded Reports
*(PDF reports and sanitized evidence screenshots will be added directly to this folder.)*
