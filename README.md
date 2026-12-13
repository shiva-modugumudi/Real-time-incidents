# Real-Time Incident Response Case Studies

End-to-end SOC investigation reports covering detection triggers, timeline reconstruction, IOCs, MITRE ATT&CK mapping, and containment actions.

| Incident Report | Attack Vector | Primary Tactic (MITRE ATT&CK) | Key Telemetry |
| :--- | :--- | :--- | :--- |
| [AWS Test Account Cryptojacking](AWS-Test-Account-Cryptojacking-Incident.md) | Compromised IAM Keys | Resource Hijacking (`T1496`) | AWS CloudTrail, GuardDuty |
| [Lazarus LinkedIn Recruitment Campaign](Lazarus-LinkedIn-Recruitment-Incident.md) | Malicious Coding Assessment | Spearphishing / Execution (`T1204`) | Endpoint / EDR, Process Tree |
| [Vendor Email Compromise (VEC)](Vendor-Email-Compromise-Payment-Redirection.md) | Third-Party Account Takeover | Financial Theft / BEC (`T1566`) | Email Gateway, Sign-in Logs |
| [Insider Threat – Source Code Exfiltration Investigation](Insider-Threat-Source-Code-Exfiltration-Incident.md) | Suspected unauthorized Git push to personal repositories | Potential Exfiltration Over Web Service (`T1567`) | CrowdStrike Falcon, process telemetry, Git configuration/history |
