# Case 01 | Credential Phishing Investigation

**Training exercise:** July 2026 | **Reported verdict:** True Positive | **Reported severity:** High

**Review status:** Full source PDF reviewed (30 July 2026 portfolio edition).

## Executive summary

An email impersonating Microsoft directed a recipient to a lookalike sign-in site. The investigation correlated the embedded link with a subsequent permitted HTTPS connection from the recipient's endpoint. The original report assessed the incident as High severity due to potential credential exposure. Credential submission and subsequent account compromise were not established.

## Investigative approach

- Reviewed the suspicious domain and located the related email.
- Examined the embedded URL and correlated it with network events from the recipient's endpoint.
- Checked the firewall disposition and identified an allowed HTTPS connection to the same URL 69 seconds after the recorded email event, using the report's displayed Kibana timestamps.
- Used the matching URL and timing to support the phishing classification.

## Evidence and assessment

| Reported observation | Analytical significance |
| --- | --- |
| Microsoft impersonation and lookalike domain | Consistent with a credential-phishing attempt |
| Matching email link and firewall URL | Supports correlation of email and network activity |
| Allowed HTTPS connection | Endpoint reached the suspicious site; does not demonstrate credential submission |

The report classified the alert as a true positive and raised severity from Medium to High. The report records escalation. No attachment or file hash was identified in the available evidence.

## Recommended response

Preserve email, browser, firewall and endpoint evidence; isolate the affected endpoint as appropriate; reset exposed credentials, revoke sessions and confirm MFA. Quarantine matching emails and restrict the malicious indicators. Review authentication and browser activity for evidence of credential submission or further compromise, and search for additional affected endpoints.

## Lessons and limitations

An email alert alone does not establish compromise. Correlating the email and firewall events supports a more defensible severity assessment. This summary is based on the full 30 July 2026 portfolio edition (pp. 2–9), including its screenshots. The report's alert timestamp precedes the recorded email event; this discrepancy has not been independently resolved. Source identifiers are omitted. The selected evidence is catalogued in the [evidence index](../evidence/README.md). Recommended actions are not represented as completed.
