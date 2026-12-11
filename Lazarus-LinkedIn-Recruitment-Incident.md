# Lazarus Group — LinkedIn Recruitment Attack

## Executive summary

In 2022, Lazarus compromised an unnamed Spanish aerospace company through a fake Meta recruiter on LinkedIn. ESET publicly documented the incident in September 2023 and attributed it to Operation DreamJob with high confidence. The attackers exploited trust in recruitment rather than a vulnerability in LinkedIn itself.

Related North Korea-aligned campaigns have subsequently targeted software developers through malicious coding projects. This report distinguishes the confirmed aerospace incident from the later developer-focused campaign.

## Incident profile

| Attribute | Details |
|---|---|
| Threat actor | Lazarus Group (North Korea-linked) |
| Campaign | Operation DreamJob |
| Incident year | 2022 |
| Public disclosure | September 2023 |
| Target | Spanish aerospace company |
| Initial vector | LinkedIn recruiter impersonation |
| Malware | LightlessCan backdoor |
| Suspected objective | Cyber espionage |

## Attack overview

1. An individual impersonating a Meta recruiter contacted an employee through LinkedIn.
2. The employee received a fraudulent technical assessment.
3. Opening the malicious assessment on a corporate endpoint resulted in compromise.
4. ESET identified LightlessCan, a previously undocumented backdoor, during its investigation.

The victim organization's name and complete business impact were not publicly disclosed.

## Related campaign: Contagious Interview

Microsoft's March 11, 2026 report describes North Korea-linked recruitment campaigns targeting developers through untrusted repositories and dependency installation workflows. ESET also documented similar activity under the name DeceptiveDevelopment.

Unlike the 2022 aerospace case, these later campaigns involve software development ecosystems such as GitHub and npm. Malicious projects can expose developer credentials, source code and cloud access. BeaverTail and InvisibleFerret are associated with related developer-targeting activity. Vendor campaign labels and attribution boundaries differ; these are not evidence that every incident belongs to the exact same Lazarus operational cluster.

## SOC detection and threat hunting

| Detection opportunity | Telemetry | Investigation focus |
|---|---|---|
| Suspicious assessment execution | EDR, Windows 4688, Sysmon 1 | Unexpected executables launched from downloads or temporary folders |
| Developer tool spawning unusual processes | EDR process trees | Unexpected shell or script execution originating from IDEs or package managers |
| Suspicious outbound connections | DNS, proxy, EDR network events | Rare destinations correlated with newly executed software |
| Potential credential exposure | EDR file telemetry, identity logs | Unexpected access to developer secrets followed by unusual authentication |
| Cloud access anomalies | Cloud audit logs | New locations, unusual API activity or unexpected token usage |

### Elastic hunting example (KQL)

```kql
event.category: process and event.type: start and
process.parent.name: ("node.exe" or "node" or "Code.exe" or "Code") and
process.name: ("powershell.exe" or "cmd.exe" or "bash" or "sh")
```

This is a broad behavioral hunt, not a validated Lazarus-specific signature. Legitimate development and build workflows frequently match. Correlate with repository provenance, user activity, network connections and endpoint baselines before escalation. Field availability depends on the data integration.

## MITRE ATT&CK mapping

| Technique | Relevance |
|---|---|
| T1566.003 — Spearphishing via Service | Recruitment outreach through social platforms |
| T1204.002 — Malicious File | Victim execution of a fraudulent assessment |
| T1059 — Command and Scripting Interpreter | Relevant to later malicious developer workflow activity |

Mapping is analytical and does not imply every technique occurred in every incident.

## Incident response

- Isolate affected endpoints and preserve process, network and file evidence.
- Collect recruitment messages, repository metadata and file hashes without executing untrusted content.
- Scope affected identities and systems; revoke exposed sessions and rotate affected credentials from a clean device.
- Review source-control, CI/CD and cloud audit logs where developer credentials may have been exposed.
- Block verified malicious indicators and report fraudulent recruiter profiles.
- Rebuild compromised systems where necessary and validate recovery.

## Prevention

Verify recruiter identity through official company channels. Use isolated, disposable environments without production credentials for external coding assessments. Apply endpoint monitoring, least privilege, phishing-resistant MFA and software dependency review.

## References

- ESET, September 2023: [Lazarus luring employees with trojanized coding challenges](https://www.welivesecurity.com/en/eset-research/lazarus-luring-employees-trojanized-coding-challenges-case-spanish-aerospace-company/)
- ESET: [DeceptiveDevelopment targets freelance developers](https://www.eset.com/blog/en/research/deceptivedevelopment-targets-freelance-developers/)
- Microsoft, March 11, 2026: [Contagious Interview: Malware delivered through fake developer job interviews](https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/)
- MITRE ATT&CK: [Lazarus Group](https://attack.mitre.org/groups/G0032/)

This is an open-source threat research case study, not a claim of firsthand incident response. Detection examples require validation in the reader's environment.
