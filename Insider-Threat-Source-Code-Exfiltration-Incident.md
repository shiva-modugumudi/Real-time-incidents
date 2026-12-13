# Insider Threat Investigation – Suspected Source Code Exfiltration to Personal Git Repositories

## Executive Summary

During a period of anticipated workforce reductions and organizational change, security monitoring identified Git activity from developer endpoints that required investigation for possible unauthorized source-code transfer to personal or otherwise unapproved repositories.

With limited security-team capacity and no dedicated Git activity monitoring control available, the investigation relied on endpoint telemetry from CrowdStrike Falcon. Git-related process executions and push activity were reviewed, and endpoint investigation capabilities were used to inspect relevant command-line activity and Git configuration.

The investigation focused on determining whether code was being pushed to repositories outside the organization's approved development environment. This case study is anonymized; organization names, user identities, repository URLs, email addresses, timestamps, and proprietary details are intentionally omitted.

## Incident Context

- **Incident type:** Insider threat / suspected intellectual-property exfiltration
- **Primary activity:** Git push operations from developer workstations
- **Security telemetry:** CrowdStrike Falcon endpoint telemetry
- **Investigation approach:** Alert triage, process and command-line review, remote endpoint investigation, Git configuration and command-history review
- **Team context:** Investigation handled with limited security-team resources during an organizational transition

## Detection

There was no dedicated source-code exfiltration or Git governance monitoring capability available to the security team at the time.

CrowdStrike Falcon endpoint telemetry was used to identify and investigate Git-related process activity. Alerts and endpoint events involving Git commands and push operations were reviewed, with attention to the process tree, command-line arguments, user context, and parent process.

A Git push event alone does not prove data exfiltration. Each event required validation to determine the destination and whether it was an approved organizational repository.

## Investigation Workflow

### 1. Alert triage and process review

- Reviewed relevant CrowdStrike detections and endpoint events associated with Git activity.
- Examined process ancestry, command-line arguments, execution context, endpoint identity, and user context.
- Correlated repeated Git operations to identify activity requiring deeper review.
- Distinguished normal development activity from pushes that needed destination validation.

### 2. Remote endpoint investigation

Where additional validation was required, CrowdStrike's authorized remote response capability was used to investigate the endpoint.

The investigation reviewed available command history and Git-related configuration to understand the commands executed and the repositories configured as remotes.

### 3. Validate the Git destination and identity

The key question was whether the developer was pushing source code to an approved company repository or to a personal/unapproved repository.

Relevant evidence sources include:

- `git remote -v` or repository-level `.git/config` to identify configured remote URLs.
- `git config --get user.email` and `git config --global --get user.email` to identify the commit-author email configured locally or globally. **This email is not, by itself, proof of the destination account.**
- Available shell history and process command lines to reconstruct Git operations, subject to history availability and completeness.
- Git hosting organization audit logs, where available, to corroborate repository ownership, authentication, push events, and account activity.
- Endpoint and identity telemetry to correlate the activity with the relevant user and device.

Remote URLs may identify a hosting account, organization, or repository. For HTTPS remotes, the URL may not expose the authenticated account; for SSH remotes, the URL may identify a namespace but does not independently prove who authenticated. Therefore, destination validation should use multiple evidence sources rather than relying on a single command or email field.

### 4. Evidence correlation

The investigation correlated endpoint process telemetry with available Git configuration and command-history evidence. The objective was to establish:

- Which endpoint and user context initiated the Git operation.
- What Git command was executed and when.
- Which remote URL was configured for the repository.
- Whether the remote belonged to an approved organizational namespace.
- Whether available Git hosting audit records corroborated the push.

Only evidence actually available during an investigation should be recorded as confirmed. Missing audit logs, incomplete shell history, or unavailable repository access should be documented as visibility gaps.

## Response and Handling

The investigation was handled directly by the security function with limited team capacity. CrowdStrike endpoint telemetry and remote investigation capabilities were used to validate suspicious Git activity and assess whether source code was being transferred to personal or unapproved repositories.

Any confirmed unauthorized transfer should be handled through the organization's approved incident-response process, including evidence preservation, escalation to legal/HR and engineering leadership as appropriate, and access restriction or credential revocation only with the relevant authorization.

**Note:** This public case study does not disclose individual outcomes, repository names, code contents, employee identities, or internal disciplinary actions.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
| :--- | :--- | :--- |
| Exfiltration Over Web Service | T1567 | Potential transfer of source code through web-based Git hosting services; apply only where the transfer path is confirmed. |
| Exfiltration Over Alternative Protocol | T1048 | Consider only if evidence establishes an alternative protocol was used for exfiltration. |
| Command and Scripting Interpreter | T1059 | Relevant to command-line execution used during Git activity; map only where supported by process telemetry. |

MITRE mappings are investigative hypotheses unless supported by observed evidence. A Git push to an external repository is not automatically sufficient to assign every technique listed above.

## Detection and Prevention Opportunities

1. **Monitor Git execution:** Collect process command lines and parent-child relationships for Git clients and related command interpreters.
2. **Identify external remotes:** Where endpoint visibility permits, detect Git remote configuration changes and pushes to unapproved hosting namespaces.
3. **Integrate Git hosting audit logs:** Centralize organization audit events for repository creation, visibility changes, authentication, and push activity.
4. **Apply source-code controls:** Use approved repository policies, SSO, MFA, managed identities, branch protections, and least-privilege access.
5. **Strengthen endpoint and DLP coverage:** Establish controls for sensitive source-code movement and removable or cloud destinations, with appropriate tuning to reduce false positives.
6. **Preserve evidence:** Retain endpoint process telemetry, relevant command history, Git configuration snapshots, and hosting audit records in accordance with policy.
7. **Define an offboarding playbook:** Coordinate timely access reviews and revocation with HR, engineering, legal, and identity teams during workforce changes.

## Lessons Learned

- Git push activity is a useful investigation lead, but the destination and authorization context must be validated before concluding that exfiltration occurred.
- CrowdStrike endpoint telemetry can provide valuable visibility when dedicated Git monitoring is unavailable, but it does not replace Git hosting audit logs or repository governance.
- The configured Git commit email and the remote repository destination are different data points and must not be conflated.
- Limited staffing increases the importance of clear triage criteria, evidence preservation, escalation paths, and repeatable playbooks.
- Security monitoring should be maintained through organizational transitions, including workforce reductions and operational changes.

## Investigation Limitations

This report is based on an anonymized first-hand account. Exact dates, event counts, repository destinations, and final per-user outcomes are omitted. It does not claim that every observed Git push was unauthorized or that all attempted transfers were successfully blocked. The available evidence and conclusions should be described only to the level that can be substantiated.

---

*Anonymized security incident case study for defensive learning. No employer, employee, repository, or proprietary information is disclosed.*
