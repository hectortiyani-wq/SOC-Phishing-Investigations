# Case 02 | Phishing: Unfolding

**Training exercise:** July 2026 | **Reported verdict:** True Positive | **Reported severity:** Critical

## Executive summary

An urgent overdue-payment phishing email contained a ZIP attachment. The original report documented subsequent suspicious endpoint activity, access to a financial-records share, local data collection and archive creation. Repeated DNS lookups with encoded-looking subdomains were consistent with suspected DNS tunnelling or attempted exfiltration. The report assessed the incident as Critical due to the potential exposure of sensitive financial information.

## Investigative approach

- Began with a suspicious parent-child process alert involving PowerShell and DNS lookup activity.
- Correlated related events using the affected host and shared parent process identifier.
- Reviewed email and file activity to connect the suspicious attachment with the affected workstation.
- Examined process and working-directory evidence associated with access to a network share and local file collection.
- Reviewed archive creation and ten related DNS lookup process events.

## Evidence and assessment

| Reported observation | Analytical significance |
| --- | --- |
| Email with an urgent financial lure and ZIP attachment | Suspected initial delivery |
| Attachment written to disk followed by suspicious endpoint activity | Supports temporal correlation; execution mechanism not independently established |
| Financial share access and file-copy activity | Supports unauthorised collection assessment |
| Archive creation | Consistent with local data staging |
| Ten DNS lookup process events with encoded-looking subdomains | Consistent with suspected attempted exfiltration; successful transfer and volume unknown |

The report records three correlated alerts classified as true positives and escalated. The Critical rating reflects the potential confidentiality impact. No destination IP or file hash was established in the original report's available evidence.

## Recommended response

Isolate the affected endpoint, preserve endpoint and DNS evidence, contain the affected account and revoke sessions, quarantine matching emails and restrict malicious communications. Review share-access and network logs to determine exposure and search for related activity. Improve email filtering, endpoint process monitoring, DNS anomaly detection and least-privilege access to sensitive shares.

## Lessons and limitations

Parent-process relationships and working-directory evidence help connect apparently separate alerts. The source report notes an approximately two-hour difference between the simulator queue and Kibana timestamps; exact times are omitted here rather than independently reconciled. The evidence does not establish successful DNS exfiltration, transfer volume or the complete attachment execution mechanism. This summary is based on the uploaded 3 August 2026 portfolio PDF (pp. 2–14), including its screenshots. The selected evidence is catalogued in the [evidence index](../evidence/README.md). Recommendations are not claims of completed response actions.
