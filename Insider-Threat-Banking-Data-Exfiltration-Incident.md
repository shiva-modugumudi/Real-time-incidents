# Insider Threat Investigation – Suspected Business-Loan Data Exfiltration During Employee Notice Period

## Executive Summary

A banking client raised concerns about suspected data exfiltration involving employees who were serving their notice period. The information of concern related to business-loan operations. One possible motive considered during the investigation was the transfer of commercially sensitive information to competing banks; however, motive and destination were not independently established and are not presented as confirmed facts.

The SOC had limited visibility into data-level sharing activity. Available monitoring did not provide a direct view of the contents of files or prove what information, if any, had been transferred. This created an evidence gap and increased pressure on the managed security service provider (MSSP), as the client expected actionable findings that could support further internal or legal review.

I took ownership of the investigation, identified the relevant notice-period employee population with the client, developed a query to retrieve and correlate available endpoint and network-level logs for their systems, and reviewed unusual activity patterns. I then shared an evidence-led assessment and a list of potential persons of interest with the stakeholders for further validation.

This case study is anonymized. It does not disclose the bank, employee identities, customer information, exact dates, internal query syntax, or proprietary telemetry.

## Incident Context

- **Incident type:** Suspected insider threat / potential sensitive business-data exfiltration
- **Industry:** Banking
- **Data category under concern:** Business-loan-related information
- **Population reviewed:** Employees serving their notice period
- **Primary challenge:** Limited visibility into data-level sharing and content inspection
- **Investigation approach:** Employee and asset scoping, custom log retrieval, endpoint/network telemetry correlation, anomaly review, and stakeholder reporting
- **SOC delivery model:** Managed Security Service Provider (MSSP)

## Initial Challenge

The client suspected that employees in their notice period might be moving sensitive business-loan information outside the organization. A potential concern was that the information could be shared with competing financial institutions, but the intended recipient and motive could not be confirmed from the available SOC telemetry alone.

The SOC did not have sufficient data-level visibility to directly establish the content of a transfer. In particular, network and endpoint events could help identify unusual activity, but could not independently prove that specific loan records had been disclosed.

The lack of immediately conclusive evidence had reduced stakeholder confidence in the investigation and created significant pressure on the MSSP to provide a defensible assessment.

## Investigation Workflow

### 1. Establish the investigation scope

- Took ownership of the investigation and aligned the scope with the client.
- Compiled the list of employees serving their notice period, using information provided through the appropriate client stakeholders.
- Mapped the in-scope employees to their relevant systems and available telemetry.
- Kept the review focused on the approved investigation scope and business justification.

### 2. Build a targeted log-retrieval query

Developed a query to retrieve available logs associated with the in-scope systems across relevant endpoint and network telemetry sources.

The query enabled a consolidated review of activity rather than relying on isolated alerts. The investigation considered available records such as:

- Endpoint process and system activity.
- Network connection and traffic metadata.
- Authentication and access events, where available.
- File or application activity, where the relevant telemetry was collected.
- Time-based correlations between endpoint and network events.

The exact query, field names, data sources, and retention coverage are intentionally omitted because they are environment-specific and may expose client detection logic.

### 3. Review unusual activity patterns

- Established a baseline from the available records and reviewed deviations requiring investigation.
- Examined unusual or repeated activity involving the in-scope systems.
- Correlated endpoint and network events by user context, device, destination, and time window where those fields were available.
- Prioritized patterns that could be relevant to unauthorized access or data movement.
- Distinguished suspicious indicators from normal business activity and documented gaps where telemetry was insufficient.

### 4. Reassess potential persons of interest

After correlating the available evidence, reassessed the activity and identified employees whose system activity warranted further review. Shared the potential persons of interest, supporting observations, and investigation rationale with the relevant stakeholders.

These were investigative leads, not a determination of individual guilt. Attribution and any employment or legal conclusions require corroboration through authorized client investigations and additional evidence.

## Outcome and Stakeholder Communication

- Restored investigative momentum by creating a focused, repeatable method to retrieve and correlate logs for the scoped employee population.
- Produced a consolidated assessment of unusual activity instead of relying on disconnected alerts.
- Shared potential persons of interest and supporting telemetry observations with the client for further validation.
- Made the visibility limitations explicit, particularly the inability to prove data contents or the exact information transferred from network metadata alone.

The investigation provided the client with actionable leads and a clearer evidence trail for follow-up. It did not, by itself, establish that business-loan data was successfully exfiltrated or identify a confirmed recipient.

## MITRE ATT&CK Mapping

| Tactic / Technique | ID | Relevance |
| :--- | :--- | :--- |
| Exfiltration | TA0010 | The suspected objective under investigation; the tactic does not establish that data transfer occurred. |
| Exfiltration Over Web Service | T1567 | Consider only if evidence confirms that data was transferred through a web service. |
| Exfiltration Over Alternative Protocol | T1048 | Consider only if the observed transfer path supports this technique. |
| Exfiltration Over C2 Channel | T1041 | Consider only if evidence establishes that data left through a command-and-control channel. |

All technique mappings above are conditional investigation considerations, not confirmed observations. Do not assign a technique solely because unusual network activity was identified.

## Detection and Prevention Opportunities

1. **Improve data-level visibility:** Evaluate DLP and data-classification controls that can identify sensitive business-loan information moving to unauthorized destinations.
2. **Centralize telemetry:** Correlate endpoint, network, identity, application, and cloud audit events in the SIEM with consistent user and device identifiers.
3. **Monitor high-risk data movement:** Create risk-based detections for unusual downloads, bulk access, uploads, external sharing, and transfers to unapproved destinations.
4. **Strengthen access governance:** Apply least privilege, periodic access reviews, and appropriate controls for sensitive banking applications and repositories.
5. **Formalize notice-period reviews:** Use a proportionate, HR/legal-approved offboarding process for access reviews and heightened monitoring, with documented authorization and privacy safeguards.
6. **Preserve evidence:** Retain relevant logs and investigation notes with timestamps, source details, integrity controls, and a documented chain of custody where evidence may support formal proceedings.
7. **Define escalation criteria:** Establish clear thresholds for escalation to client security leadership, HR, legal, privacy, and law enforcement through approved channels.

## Lessons Learned

- A notice period can be a useful scoping factor in an insider-risk investigation, but it is not evidence of malicious intent.
- Network metadata can reveal patterns and destinations, but it generally cannot prove the contents of a transfer.
- A targeted query that brings endpoint and network events together can accelerate investigation when alerts are fragmented across sources.
- Potential persons of interest should be reported with supporting facts and confidence levels, not described as confirmed perpetrators without corroboration.
- Early agreement on evidence requirements, data visibility, retention, and escalation ownership helps manage client expectations during sensitive investigations.

## Investigation Limitations

This report is based on an anonymized first-hand account. Exact dates, employee counts, query syntax, SIEM platform, event volumes, destinations, and individual outcomes are omitted. The available SOC telemetry supported the identification of unusual activity and potential persons of interest; it did not independently prove the contents or successful transfer of business-loan information, the intended recipient, or a specific motive.

---

*Anonymized defensive SOC case study. Employee identities, bank details, customer information, and proprietary investigation logic are intentionally excluded.*
