# SOC Phishing Investigations

**Defensive security | Email threat analysis | SIEM-based event correlation**

Two simulated phishing investigations conducted during cybersecurity training in July 2026 using Elastic Stack (ELK) and Kibana in the TryHackMe SOC Simulator. The cases demonstrate how email, network and endpoint evidence supports incident classification, severity assessment and response planning.

## Investigations

| Case | Reported verdict | Reported severity | Evidence boundary |
| --- | --- | --- | --- |
| [Credential phishing](investigations/Credential-Phishing-Investigation.md) | True Positive | High | Allowed connection to phishing site; credential submission not confirmed |
| [Phishing: Unfolding](investigations/Phishing-Unfolding-Investigation.md) | True Positive | Critical | Endpoint compromise and data staging reported; successful DNS exfiltration not established |

## Supporting analysis

[Evidence correlation and response matrix](analysis/Evidence-Correlation-and-Response.md) compares the reported findings, limitations and recommended response priorities.

## Competencies demonstrated

- Email threat analysis and identification of impersonation indicators.
- SIEM searches, evidence pivots and cross-source correlation.
- Process relationship and file activity analysis.
- Evidence-based escalation, impact assessment and remediation planning.
- Communication of findings and investigative uncertainty.

## Scope and confidentiality

These are anonymised summaries of simulated training investigations, not production incidents or employment experience. Case 01 is a preliminary summary based on indexed extracts of the original report; its full document and screenshots could not be reopened. Case 02 is derived from the final written report. Raw telemetry has not been independently revalidated. Original assessment files, screenshots, names, email addresses, host identifiers, network addresses, malicious domains and command strings are excluded. Recommended response actions are not claims of completed containment.

Keep this repository private until the remaining source review and applicable publication permission are complete.
