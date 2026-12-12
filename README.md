# Real-Time Cybersecurity Incidents

**SOC Investigations | Threat Research | Detection Engineering | Incident Response**

A structured collection of cybersecurity incident reports, maintained by [Siva Modugumudi](https://github.com/shiva-modugumudi).

## Incident reports

This is the main list of cases documented in this repository.

| No. | Incident | Category | Key security issue | Report |
|---:|---|---|---|---|
| 01 | **Lazarus Group – LinkedIn Recruitment Attack** | APT / Social Engineering | Fake recruitment process used to deliver malware. | [Read incident report](Lazarus-LinkedIn-Recruitment-Incident.md) |
| 02 | **Vendor Email Compromise – Payment Redirection** | Email Security / Business Email Compromise (BEC) | Vendor payment details changed to redirect funds to a different bank account. | [Read incident report](Vendor-Email-Compromise-Payment-Redirection.md) |
| 03 | **AWS Test Account – Cryptojacking** | Cloud Security / Cryptojacking | Suspicious EC2 resource consumption associated with cryptocurrency mining activity. | [Read incident report](AWS-Test-Account-Cryptojacking-Incident.md) |

**Current collection: 3 incident reports.**

## How to read this repository

- Start with the **Incident reports** table above. Each linked Markdown file is a separate case study.
- The `templates/` folder contains the reusable format for documenting future incidents.
- `CONTRIBUTING.md` explains how to add or improve reports.
- `SECURITY.md` describes safe and responsible research practices.

## What each report covers

Reports use a consistent defensive-security approach where applicable:

- Incident summary and available evidence
- Attack sequence and relevant MITRE ATT&CK techniques
- SOC investigation and detection opportunities
- Containment, remediation and lessons learned
- References and limitations

Confirmed facts are separated from hypotheses. Detection examples are illustrative unless explicitly marked as validated. Firsthand reports are sanitized and exclude confidential client information.

## Research areas

APT campaigns, social engineering, email security, endpoint compromise, cloud security, identity attacks, insider threats, supply-chain compromise and AI security.

## Disclaimer

These reports are intended for authorized defensive research and education. Publicly documented case studies are not claims of firsthand investigations. Firsthand reports are sanitized and limited to details that can be shared safely. This repository is not a live incident feed.

## Maintainer

**Siva Modugumudi** — SOC, threat hunting and detection engineering.

[GitHub profile](https://github.com/shiva-modugumudi)
