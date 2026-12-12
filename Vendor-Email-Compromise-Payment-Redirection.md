# Vendor Email Compromise: Payment Redirection Through an Altered Attachment

## Executive summary

I documented a vendor email compromise scenario in which a legitimate-looking business attachment was altered so that the bank account number in the payment details pointed to a different account. The attachment itself was not identified as malicious based on the information available for this report. The security risk was the manipulation of trusted business communication and payment instructions, rather than malware execution.

This is a business email compromise (BEC) pattern that can lead to fraudulent payments if the changed account details are accepted without independent verification.

## Incident profile

- Incident type: Vendor email compromise / payment redirection
- Affected process: Vendor invoice and payment processing
- Initial access: Vendor email communication was compromised; the precise access method is not established in this report.
- Malicious payload: No malicious attachment payload is established. The concern is altered business content.
- Key change: The bank account number in the attachment was changed.
- Confirmed financial impact: Not documented here.
- Attribution: Unknown.

## Incident overview

The communication appeared to relate to a genuine vendor interaction, and the attachment appeared to be an ordinary business document. However, the account number shown in the document had been changed.

This is important from a SOC perspective: a file can pass antivirus and sandbox checks and still be part of a fraud attempt. Content integrity, sender authenticity and payment-change verification must be considered alongside malware detection.

The available incident description does not establish whether the vendor mailbox was directly accessed by an attacker, whether an existing email thread was hijacked, or whether the attachment was modified before it was sent. Those details should not be assumed without supporting evidence.

## SOC investigation approach

I would investigate the incident across email, identity, endpoint and business-process evidence:

1. **Validate the message**
   - Review the sender address, display name, reply-to address, recipients and message headers.
   - Inspect SPF, DKIM and DMARC results, while recognizing that successful authentication does not rule out a compromised legitimate mailbox.
   - Compare the message with previous vendor correspondence and check for unusual changes in tone, timing or payment instructions.

2. **Verify the attachment**
   - Preserve the original email and attachment for evidence.
   - Compare the document with a previously approved vendor invoice or bank-details document.
   - Identify exactly where the account number differs; record file hashes, timestamps and document metadata where available.
   - Check whether the document contains unexpected edits, comments, revisions or metadata changes.

3. **Review mailbox and identity activity**
   - Look for unusual sign-ins, unfamiliar IP addresses, impossible-travel indicators, new inbox rules, forwarding settings, delegated access and suspicious OAuth application grants.
   - Review audit logs for mailbox access and configuration changes.
   - Establish whether other vendor conversations or recipients may have been affected.

4. **Trace the payment workflow**
   - Contact the vendor using a previously verified phone number or known contact channel, not the contact details in the suspicious email.
   - Ask Finance or Accounts Payable whether the new bank details were entered, approved or used.
   - If payment is pending or has been sent, escalate immediately through the organization's payment-fraud process and the relevant financial institution.

## Detection and threat hunting

| Suspicious behavior | Data source | SOC investigation |
| --- | --- | --- |
| Vendor sends an unexpected bank-account change | Email gateway / mail audit | Compare with established vendor communication history |
| Sender or reply-to details differ from prior correspondence | Email headers | Review sender identity, routing and authentication results |
| New inbox forwarding or redirect rule | Exchange / Microsoft 365 audit logs | Identify who created the rule, when and from where |
| Unusual sign-in to a vendor or employee mailbox | Identity provider logs | Review source IP, location, device and authentication method |
| Attachment contains changed payment details | Original email and document evidence | Compare against a trusted previous version and verify with the vendor |
| Multiple vendors or employees receive similar payment-change requests | Email telemetry | Search for related subjects, sender infrastructure, URLs and attachment hashes |

### Important detection limitation

Traditional antivirus, file reputation and sandbox analysis may report a clean result because the attachment can be a normal PDF, spreadsheet or document. Detection therefore needs to include business-context signals such as changes to beneficiary details, unusual payment requests and deviations from established vendor communication patterns.

## MITRE ATT&CK considerations

The following mapping is a starting point for analysis, not a claim that every technique was confirmed:

| Technique | ID | Relevance | Confidence |
| --- | --- | --- | --- |
| Financial Theft | T1657 | The objective may be to redirect a legitimate payment to an attacker-controlled account. | Relevant to the described payment-redirection pattern |
| Valid Accounts | T1078 | Could apply if an attacker used a legitimate compromised account. | Unconfirmed |
| Email Collection | T1114 | Could apply if mailbox access was used to study vendor conversations or payment workflows. | Unconfirmed |

## Containment and response recommendations

- Alert Finance and Accounts Payable to stop or hold payment against the changed account details until independently verified.
- Verify the correct bank details through a trusted, previously established communication channel.
- Preserve the original email, headers, attachment and relevant audit logs.
- If a mailbox compromise is confirmed, disable active sessions, reset credentials, enforce MFA and remove unauthorized inbox rules, forwarding and application grants.
- Coordinate with the vendor's security or IT team to investigate their mailbox and notify other potentially affected customers.
- If funds were transferred, activate the organization's financial-fraud escalation process immediately.
- Search for similar messages and payment-detail changes across the environment.

## Lessons learned

- A non-malicious attachment can still carry a high-impact business fraud risk.
- A trusted sender address does not guarantee that the message or its contents are trustworthy.
- Bank-account changes should require independent verification and a controlled approval process.
- Email security monitoring should cover mailbox rules, identity anomalies and payment-related language—not only malicious files and links.
- SOC, Finance, Procurement and vendor-management teams need a clear escalation path for suspected payment redirection.

## Scope and evidence note

This report is a sanitized SOC analysis based on the incident description available for documentation. No vendor identity, account number, payment amount, exact date, email headers, mailbox audit records or confirmed financial outcome are included. The precise compromise method and attacker attribution remain unverified. Investigation steps and ATT&CK mappings marked unconfirmed are analytical guidance, not claims of observed evidence.

## References

- [MITRE ATT&CK — Financial Theft (T1657)](https://attack.mitre.org/techniques/T1657/)
- [MITRE ATT&CK — Valid Accounts (T1078)](https://attack.mitre.org/techniques/T1078/)
- [MITRE ATT&CK — Email Collection (T1114)](https://attack.mitre.org/techniques/T1114/)
