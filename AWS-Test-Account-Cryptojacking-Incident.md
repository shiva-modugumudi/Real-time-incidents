# AWS Test Account Cryptojacking Incident

## Executive summary

During monitoring of our AWS test environment, we identified a cryptojacking incident involving an EC2 instance. The instance started consuming unusually high resources, which caught our attention and led us to investigate.

One of the security gaps in the environment was that Amazon GuardDuty was not enabled. Because this detection capability was unavailable, we did not have GuardDuty findings to help identify the suspicious activity. We noticed the issue through abnormal resource consumption instead.

This incident was a reminder that even test accounts need baseline security controls and continuous monitoring. An AWS test environment should not be treated as an environment where security can be ignored.

## Incident profile

| Attribute | Details |
|---|---|
| Environment | AWS test account |
| Affected asset | EC2 instance |
| Incident type | Suspected cryptojacking / resource hijacking |
| Initial detection | Unusually high instance resource consumption |
| Security gap | Amazon GuardDuty was not enabled |
| Initial access | Not established from the available incident details |
| Threat actor | Unknown |
| Business impact | Not quantified |
| MITRE ATT&CK | T1496 — Resource Hijacking |

## What happened

1. An EC2 instance in our AWS test account began consuming unusually high resources.
2. The resource utilization was higher than expected for the instance's normal activity.
3. We noticed the abnormal consumption and started investigating the instance.
4. The activity was identified as a cryptojacking incident.
5. During the review, we found that GuardDuty had not been enabled in the test account. This left an important cloud threat-detection capability unavailable.

The exact initial access path, malware family, mining pool and duration of the activity were not established in the information available for this report. I have left these details unspecified rather than making assumptions.

## How we detected it

The incident came to our attention because of abnormal resource consumption on the EC2 instance.

| Signal | Why it mattered |
|---|---|
| Unusually high CPU/resource usage | The instance was consuming more resources than expected for its workload |
| Deviation from normal instance behaviour | The activity warranted investigation rather than being treated as routine workload |
| GuardDuty unavailable | We could not rely on GuardDuty findings because the service was not enabled |

High CPU utilization by itself does not prove cryptojacking. It is an investigation trigger. The process activity, network connections, instance changes and other available evidence should be reviewed to confirm the cause.

## Security gaps and lessons learned

- GuardDuty was not enabled in the AWS test account.
- The environment did not have sufficient preventive and detective controls in place.
- Resource consumption became the signal that exposed the suspicious activity.
- Test accounts also need security baselines, monitoring and ownership.

## Recommended defensive controls

- Enable Amazon GuardDuty in every AWS account and region in use. Where appropriate, manage coverage centrally through AWS Organizations.
- Enable and retain AWS CloudTrail management-event logging, and review high-risk API activity.
- Use Amazon CloudWatch alarms for unusual CPU, network and instance behaviour, with thresholds based on each workload's baseline.
- Restrict inbound access to EC2 instances and allow only required outbound network traffic.
- Apply least-privilege IAM policies, rotate exposed credentials and review unexpected access-key usage.
- Keep operating systems and workloads patched; use hardened, approved instance images.
- Investigate suspicious processes, scheduled tasks, startup mechanisms, outbound connections and changes to instance configuration.
- Preserve relevant logs and snapshots before rebuilding or modifying a potentially compromised instance.

## MITRE ATT&CK mapping

| Technique | Relevance | Confidence |
|---|---|---|
| T1496 — Resource Hijacking | Cryptojacking uses compromised compute resources for unauthorized activity | High, based on the incident classification |

This mapping describes the observed incident type. It does not identify the threat actor or establish the initial access technique.

## SOC takeaway

The main takeaway from this incident is that we caught the activity because the EC2 instance was consuming unusually high resources. We should not depend on resource spikes as our primary detection method. GuardDuty, CloudTrail, CloudWatch and proper account-level security baselines should be enabled from the beginning, including in test environments.

## Disclaimer

This report is a sanitized account of an AWS test-environment incident, written from the available investigation details. Account identifiers, hostnames, dates, indicators and other sensitive information are intentionally omitted. Unknown details are not presented as confirmed facts.
