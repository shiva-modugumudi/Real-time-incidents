# Real-Time Cybersecurity Incidents

**Threat Research | SOC Investigations | Detection Engineering | Incident Response**

A collection of cybersecurity incidents analyzed from a defensive security perspective. Maintained by [Siva Modugumudi](https://github.com/shiva-modugumudi).

## Incident library

| Incident | Threat actor | Initial access / detection | Analysis |
| --- | --- | --- | --- |
| LinkedIn recruitment attack (2022; disclosed 2023) | Lazarus Group | Fake recruitment assessment | [Read report](Lazarus-LinkedIn-Recruitment-Incident.md) |
| Vendor email compromise and payment redirection | Unknown | Altered bank account number in a legitimate-looking attachment | [Read report](Vendor-Email-Compromise-Payment-Redirection.md) |
| AWS test account cryptojacking | Unknown | Unusually high EC2 resource consumption | [Read report](AWS-Test-Account-Cryptojacking-Incident.md) |

## Research objectives

- Understand how real-world attacks unfold and identify defensive opportunities.
- Map observed adversary behavior to MITRE ATT&CK.
- Develop practical SIEM hunts and detection hypotheses.
- Document investigation, containment and remediation recommendations.

## Research areas

APT campaigns, social engineering, endpoint compromise, cloud security, identity attacks, insider threats, supply-chain compromise and AI security.

## Report methodology

Each case separates confirmed facts from analytical assessments, identifies relevant telemetry, discusses detection limitations and includes references where available. Detection examples are illustrative unless explicitly marked as validated. Firsthand incident reports are sanitized and limited to details that can be shared safely.

## Repository navigation

- [Incident report template](templates/incident-report.md)
- [Contribution guidelines](CONTRIBUTING.md)
- [Research safety policy](SECURITY.md)

## Disclaimer

These reports are intended for authorized defensive research and education. Publicly documented case studies are not claims of firsthand investigations. Firsthand reports are sanitized and do not include confidential client information, credentials or sensitive infrastructure details. This repository is not a live incident feed.

## Maintainer

**Siva Modugumudi** — SOC, threat hunting and detection engineering.

[GitHub profile](https://github.com/shiva-modugumudi)
