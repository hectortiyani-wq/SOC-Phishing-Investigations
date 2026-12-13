# Evidence correlation and response matrix

Analytical comparison of two simulated phishing investigations, derived from the two full uploaded portfolio PDFs. This is not raw telemetry.

| Dimension | Case 01: Credential phishing | Case 02: Phishing: Unfolding |
| --- | --- | --- |
| Initial vector | Impersonation email with suspicious link | Financial lure with ZIP attachment |
| Principal evidence sources | Email and firewall records | Email, file, process and DNS-related records |
| Correlation approach | Matching URL, affected endpoint and timing | Host and parent process relationships |
| Reported impact | Connection to phishing website | Endpoint compromise and financial data collection/staging |
| Reported verdict | True Positive | True Positive |
| Reported severity | High | Critical |
| Unconfirmed outcome | Credential submission or account compromise | Successful DNS exfiltration and transfer volume |

## Response priorities

| Response stage | Recommended actions |
| --- | --- |
| Preservation | Retain relevant email, endpoint, authentication and network records |
| Containment | Isolate affected systems as appropriate, contain exposed accounts, quarantine matching messages and restrict malicious indicators |
| Scope assessment | Review authentication, share access and DNS/network records; identify additional affected assets |
| Recovery | Validate affected systems and accounts before restoring access |
| Prevention | Strengthen email filtering, MFA, endpoint monitoring, DNS anomaly detection and access controls |

The matrix consolidates the reports' recommendations and generalises their recovery implications. It does not claim that response actions were carried out. The incidents are separate scenarios, not a single correlated attack. Both uploaded source reports have been reviewed. Selected, anonymised screenshot excerpts are catalogued in the [evidence index](../evidence/README.md); original documents and unredacted screenshots are excluded.
