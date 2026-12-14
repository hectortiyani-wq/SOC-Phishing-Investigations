# SOC Phishing Investigations

**Defensive security | Email threat analysis | SIEM-based event correlation**

This portfolio contains two simulated phishing investigations that were conducted during a cybersecurity training in July 2026 using Elastic Stack (ELK) and Kibana in the TryHackMe SOC Simulator. The cases demonstrate how email, network and endpoint evidence supports incident classification, severity assessment and response planning.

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

These are anonymised summaries of simulated training investigations, not production incidents or employment experience. Both uploaded source PDFs and their embedded screenshots were reviewed. Raw telemetry has not been independently revalidated. Original assessment files, unredacted screenshots, names, email addresses, host identifiers, network addresses, malicious domains and raw command strings are excluded. Selected anonymised screenshot excerpts are catalogued in the [evidence index](evidence/README.md). Recommended response actions are not claims of completed containment.

The selected redacted evidence has been uploaded and visually reviewed. Keep this repository private until applicable publication permission is confirmed.
