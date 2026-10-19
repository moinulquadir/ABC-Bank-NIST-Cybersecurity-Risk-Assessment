# ABC Bank — Security Control Catalog and Framework Mapping

> ILLUSTRATIVE — fictional ABC Bank; no real bank testing or approval performed. Existing numerical results are simulated. Policy approval is pending.

## Purpose
This document converts the high-level NIST CSF 2.0 outcomes in this portfolio into operational controls that a bank could actually implement, own, test, and evidence.

NIST CSF 2.0 is outcome-oriented and does not prescribe a particular implementation. For this project, ABC Bank uses NIST CSF 2.0 as the governing cybersecurity framework and NIST SP 800-53 Rev. 5 as a detailed control reference. NIST SP 800-53 organizes controls into families such as Access Control, Audit and Accountability, Configuration Management, Contingency Planning, Identification and Authentication, Incident Response, Risk Assessment, System and Communications Protection, and System and Information Integrity.

Because ABC Bank is a fictional bank, the control IDs below are a portfolio implementation model, not a claim that a real institution has adopted them.

| Control ID | Control Name | NIST CSF 2.0 | NIST SP 800-53 Ref. | Bank Policy | Primary Owner | Key Evidence |
|---|---|---|---|---|---|---|
| IAM-01 | User Account Lifecycle | PR.AA | AC-2 | Identity & Access Management Policy | IAM Manager | JML tickets, account reports |
| IAM-02 | Privileged Access | PR.AA | AC-6 | Privileged Access Management Standard | IAM/Security | PAM logs, admin inventory |
| IAM-03 | MFA | PR.AA | IA-2 | Authentication Standard | IAM Manager | MFA enrollment report |
| IAM-04 | Access Recertification | PR.AA | AC-2, AC-6 | Access Review Procedure | IAM Manager | Quarterly certification |
| LOG-01 | Security Logging | DE.CM | AU-2, AU-12 | Logging & Monitoring Policy | SOC Manager | SIEM source inventory |
| LOG-02 | Log Review | DE.CM, DE.AE | AU-6 | SOC Monitoring Procedure | SOC Manager | SIEM review records |
| END-01 | Vulnerability/Patch Management | PR.PS | SI-2, RA-5 | Vulnerability Management Policy | IT Operations | Scan reports, patch reports |
| END-02 | Secure Configuration | PR.PS | CM-2, CM-6 | Configuration Management Standard | IT Operations | Baselines, exceptions |
| NET-01 | Network Segmentation | PR.IR | SC-7 | Network Security Standard | Network Manager | Firewall rules, diagrams |
| NET-02 | Remote Access | PR.AA, PR.PS | AC-17, IA-2 | Remote Access Standard | Network/IAM | VPN logs, MFA report |
| DATA-01 | Data Classification | ID.AM, PR.DS | AC-3, MP-4 | Data Classification Policy | DPO | Data inventory |
| DATA-02 | Encryption | PR.DS | SC-8, SC-13 | Encryption Standard | Security Engineering | TLS/config evidence |
| BCP-01 | Backup | PR.DS, RC.RP | CP-9 | Backup & Recovery Policy | Infrastructure | Backup reports |
| BCP-02 | Recovery Testing | RC.RP | CP-10 | DR Testing Procedure | Business Continuity | Test results |
| IR-01 | Incident Response | RS.MA, RS.AN | IR-4 | Incident Response Policy | CISO/SOC | Incident tickets |
| IR-02 | Evidence Preservation | RS.AN | AU-9, IR-4 | Incident Response Procedure | SOC | Evidence checklist |
| VEND-01 | Third-Party Risk | GV.SC | SR-3 | Third-Party Risk Policy | TPRM | Vendor assessment |
| RISK-01 | Risk Assessment | GV.RM, ID.RA | RA-3 | Enterprise Cyber Risk Policy | Risk Manager | Risk register |
| RISK-02 | Vulnerability Risk | ID.RA | RA-5 | Vulnerability Management Policy | Vulnerability Lead | Scan/remediation data |
| SDLC-01 | Secure Development | PR.PS | SA-11, SI-10 | Secure SDLC Standard | AppSec | SAST/DAST results |
| HR-01 | Security Awareness | PR.AT | AT-2 | Security Awareness Policy | HR/Security | Training report |
| PHY-01 | Data Center Security | PR.PS | PE-2, PE-3 | Physical Security Policy | Facilities | Badge review |
| AUD-01 | Independent Control Testing | GV.RM | CA-2, CA-7 | Security Assurance Policy | Internal Audit | Test workpapers |

## Control hierarchy

**Policy -> Standard -> Procedure -> Control -> Evidence -> Testing -> Finding -> Remediation -> Retest**

A policy states management's requirement. A standard defines the minimum technical or operational requirement. A procedure explains how employees perform the control. Evidence proves the control operated. Testing determines whether the control was designed and operating effectively.

## Bank control ownership model

- Board/Risk Committee: approves risk appetite and receives material cyber-risk reporting.
- CISO: accountable for the information security program.
- Risk Management: maintains enterprise cyber-risk methodology and reporting.
- IAM: identity lifecycle, authentication and privileged access.
- SOC: monitoring, detection, triage and incident response.
- Infrastructure/Network: systems, network controls, patching and resilience.
- Application Security: secure SDLC and application testing.
- Third-Party Risk Management: vendor cyber-risk assessments.
- Internal Audit: independent assurance; does not own management controls.

## Control status terminology

- Effective: design is adequate and operating evidence supports the control.
- Partially Effective: control exists but has exceptions, inconsistent operation, or incomplete coverage.
- Ineffective: control is absent or materially fails to address the risk.
- Not Tested: evidence was not sufficient to reach a conclusion.

## Catalog completion and reference corrections

The original 23 controls remain in scope. The following controls fill gaps in the original catalog. Policy titles previously naming an absent standard are governed by POL-02 for IAM, POL-03 for logging, POL-04 for patching, POL-05 for data, POL-07 for backup, POL-10 for risk exceptions, POL-11 for configuration/network, POL-13 for physical, POL-14 for SDLC and POL-15 for assurance. All are drafts.

| ID | Requirement | CSF outcome | SP 800-53 Rev. 5 | Policy / procedure | Owner / evidence |
|---|---|---|---|---|---|
| GOV-01 | Approve policy and review risk performance | GV.PO-01;GV.OV-03 | PM-1;PM-6 | POL-01 / PROC-GOV-01 | CISO / version and committee record |
| ASSET-01 | Reconcile hardware/software/service population | ID.AM-01;ID.AM-02 | CM-8 | POL-01 / PROC-ASSET-01 | IT Operations / reconciliation |
| END-03 | Deploy healthy EDR across in-scope endpoints | DE.CM-09 | SI-3;SI-4 | POL-04 / PROC-EDR-01 | SOC / agent reconciliation |
| MAIL-01 | Inspect malicious email and escalate | DE.CM-09 | SI-3;SI-4 | POL-09 / PROC-MAIL-01 | Messaging / synthetic message test |
| PAY-01 | Separate payment initiation and authorization | PR.AA-05 | AC-5;AC-6 | POL-12 / PROC-PAY-01 | Payments / role-conflict test |
| NET-03 | Maintain denial-of-service resilience | PR.IR-03 | SC-5 | POL-11 / PROC-NET-01 | Network / approved resilience exercise |
| VEND-02 | Time-limit vendor access and review use | PR.AA-05 | AC-17;AC-6 | POL-08 / PROC-TPRM-01 | TPRM/IAM / expiry and session record |

For PHY-01 use PR.AA-06 for access and PR.IR-02 for environment. For AUD-01 use ID.IM-01 and GV.OV-03 with CA-2/CA-7; Audit does not operate continuous monitoring. DATA-02 additionally references SC-28 for at-rest protection. BCP-02 adds CP-4 for exercises. Enrollment screenshots alone do not prove MFA enforcement. All original category-level mappings are broad context; 12_Control_Traceability.csv and the scoped Profile provide selected subcategories.

## Realism revision: additional controls

| ID | Implementation | CSF relationship | SP 800-53 Rev. 5 | Policy / procedure | Evidence required |
|---|---|---|---|---|---|
| CIAM-01 | Customer authentication, recovery proofing, session and step-up controls | PR.AA-02/03 | IA-8;IA-12;AC-3;AC-7;AC-12 | POL-02 / PROC-CIAM-01 | Sandbox path tests; T-009 |
| CERT-01 | Certificate ownership, expiry and independent recovery | PR.PS-02 | SC-12;SC-17 | POL-11 / PROC-CERT-01 | Live-endpoint inventory and approved renewal exercise |
| PAY-02 | Instruction idempotency, acknowledgement and settlement reconciliation | PR.DS-02 | SI-10;SI-7;AU-12 | POL-12 / PROC-PAY-02 | Sandbox ambiguous-timeout/retry reconciliation; T-010 |
| CLOUD-01 | Tenant application grants and token lifecycle | PR.AA-05 | AC-3;AC-6;CA-7 | POL-02 / PROC-CLOUD-01 | App grant review and revocation validation |
| KEY-01 | Recover encryption keys independently of failed production identity | PR.DS-11 | SC-12;CP-9;CP-10 | POL-07 / PROC-KEY-01 | Authorized offline escrow recovery and restore test |

All relationships are selected and partial. For R-015 the exposed asset is the digital provider service; A-018 is the supporting risk record. For R-028 the entry path is VPN/PAM/core, not the supplier register. For scanner/EDR/SIEM risks, affected business assets are explicitly included. Existing workforce MFA mappings remain IA-2; customer identity uses IA-8 context and separate testing. PCI DSS applicability is not established by the mere presence of ATMs or payments.
