# ABC Bank — Operating Control Procedures

> ILLUSTRATIVE — fictional ABC Bank; no real bank testing or approval performed. Existing numerical results are simulated. Policy approval is pending.

These procedures show what an analyst or control owner would actually do. They are the operational layer beneath the policies.

## PROC-IAM-01 Quarterly Access Review

**Frequency:** Quarterly  
**Owner:** IAM Manager  
**Evidence:** Access certification report, reviewer approvals, removal tickets

### Steps
1. Export active users and privileged accounts.
2. Reconcile users against HR's current employee population.
3. Identify terminated and transferred employees.
4. Send application/role listings to business owners.
5. Business owner confirms each user's continuing need.
6. IAM removes inappropriate access.
7. Evidence of removal is attached to the review record.
8. Exceptions are documented and escalated.
9. IAM Manager signs off the review.
10. Internal Audit/Security Assurance may sample the completed review.

**Control:** IAM-04  
**NIST:** AC-2, AC-6  
**CSF:** PR.AA

---

## PROC-IAM-02 Privileged Access Request

1. Requester submits a ticket with business justification.
2. Manager approves the request.
3. System owner confirms required role.
4. IAM verifies least privilege.
5. Security approval is required for sensitive administrative access.
6. Access is provisioned through PAM where applicable.
7. Session logging is enabled.
8. Access is assigned an expiration/review date.
9. Ticket is closed with evidence.

**Control:** IAM-02  
**NIST:** AC-6  
**CSF:** PR.AA

---

## PROC-IAM-03 MFA Enrollment Verification

1. Obtain current user population for in-scope systems.
2. Export MFA enrollment status.
3. Compare privileged and remote-access populations.
4. Identify users without MFA.
5. Open remediation tickets.
6. Verify enrollment after remediation.
7. Record exceptions and management approvals.
8. Retain report and evidence.

**Control:** IAM-03  
**NIST:** IA-2  
**CSF:** PR.AA

---

## PROC-SOC-01 Daily SIEM Alert Triage

1. Review high and critical severity alerts.
2. Validate whether the alert represents expected behavior.
3. Check user, endpoint, source IP, destination and timing.
4. Correlate related events.
5. Search for additional affected systems.
6. Assign severity.
7. Escalate confirmed or suspected incidents.
8. Record analyst disposition.
9. Preserve relevant evidence.
10. Close false positives only with a documented reason.

**Control:** LOG-02  
**NIST:** AU-6, AU-12, SI-4  
**CSF:** DE.CM, DE.AE

---

## PROC-VULN-01 Vulnerability Remediation

1. Run authorized authenticated and unauthenticated scans as applicable.
2. Reconcile scanner results to the asset inventory.
3. Remove duplicates and false positives.
4. Prioritize by severity, exploitability, exposure and asset criticality.
5. Assign remediation owner.
6. Create a ticket with SLA.
7. Apply patch/configuration change.
8. Rescan the asset.
9. Close only after remediation evidence is verified.
10. Escalate overdue items.

**Control:** END-01  
**NIST:** RA-5, SI-2  
**CSF:** ID.RA, PR.PS

---

## PROC-IR-01 Suspected Account Compromise

1. Open an incident record.
2. Confirm the affected user and systems.
3. Disable or restrict the compromised account when appropriate.
4. Revoke active sessions/tokens.
5. Preserve authentication and endpoint logs.
6. Review recent privileged or sensitive activity.
7. Search for lateral movement.
8. Reset credentials using approved procedures.
9. Determine whether customer/payment data was affected.
10. Escalate to Fraud, Legal, Compliance and management as required.
11. Document root cause and corrective actions.
12. Conduct a post-incident review.

**Control:** IR-01  
**NIST:** IR-4, IR-6  
**CSF:** RS.MA, RS.AN, RS.MI

---

## PROC-BCP-01 Critical System Restore Test

1. Select an in-scope critical application.
2. Confirm approved RTO/RPO.
3. Identify the backup set to be restored.
4. Restore to the approved test environment.
5. Validate data integrity.
6. Measure actual recovery time.
7. Compare actual results to RTO/RPO.
8. Record failures and dependencies.
9. Create remediation actions.
10. Obtain Infrastructure and Business Continuity sign-off.

**Control:** BCP-02  
**NIST:** CP-9, CP-10  
**CSF:** RC.RP

---

## PROC-TPRM-01 Vendor Security Review

1. Classify vendor criticality.
2. Identify data/system access.
3. Obtain security questionnaire and available independent assurance reports.
4. Review authentication, encryption, incident response, vulnerability management and continuity controls.
5. Record gaps.
6. Determine inherent vendor risk.
7. Establish remediation or compensating controls.
8. Obtain business/security approval.
9. Review material vendors periodically.

**Control:** VEND-01  
**NIST:** SR-3, SR-5, SR-6  
**CSF:** GV.SC

## PROC-ASSET-01
Owner: IT Operations. Frequency: Monthly critical/quarterly full. Policy: POL-01.

1. Obtain discovery, procurement, cloud and application lists.
2. Normalize identifiers.
3. Reconcile to owners and dependencies.
4. Investigate missing/retired assets.
5. Confirm classification and bia objectives.
6. Record owner attestation.

Output: Source exports, differences, approvals and unresolved tickets. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-RISK-01
Owner: Risk Manager. Frequency: Quarterly and on change. Policy: POL-10.

1. Validate asset and business owner.
2. Describe threat/vulnerability/consequence.
3. Score with rationale.
4. Challenge assumptions.
5. Choose treatment.
6. Record current and projected exposure separately.
7. Seek authorized acceptance if needed.
8. Monitor expiry.

Output: Risk decision record and treatment/retest links. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-GOV-01
Owner: CISO/CRO. Frequency: Monthly/annual policy review. Policy: POL-01.

1. Collect sourced metrics with denominators.
2. Review open risks and expired exceptions.
3. Record committee challenge and resource decisions.
4. Version and approve policy changes.
5. Communicate to affected staff.

Output: Committee agenda, decision log, policy version and receipt. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-LOG-01
Owner: SOC. Frequency: Daily. Policy: POL-03.

1. Reconcile required log sources to critical inventory.
2. Inspect last event and timestamp.
3. Generate authorized synthetic event.
4. Verify ingestion parsing alert and ticket.
5. Investigate missing sources.
6. Protect retention and access.

Output: Source inventory, test event, alert and correction ticket. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-EDR-01
Owner: SOC/IT Operations. Frequency: Daily. Policy: POL-04.

1. Reconcile endpoint population to edr.
2. Distinguish unsupported/offline/retired devices.
3. Verify last heartbeat and tamper protection.
4. Deploy missing agents by approved change.
5. Use safe vendor test event in lab.
6. Verify alert and response.

Output: Population report, agent health, change and detection record. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-NET-01
Owner: Network Manager. Frequency: Quarterly/on change. Policy: POL-11.

1. Export rules and zones.
2. Verify owner purpose expiry and minimal ports.
3. Approve removals.
4. Test prohibited and permitted paths in approved environment.
5. Test resilience with provider approval.
6. Retain rollback and change review.

Output: Rule export, approvals, path-test results and rollback. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-CONFIG-01
Owner: Infrastructure. Frequency: Monthly/on change. Policy: POL-11.

1. Approve baseline.
2. Compare configuration export.
3. Prioritize drift.
4. Approve and deploy correction with rollback.
5. Rescan.
6. Track any time-limited exception.

Output: Baseline version, drift report and verified correction. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-PAY-01
Owner: Payments/IAM. Frequency: Quarterly/on role change. Policy: POL-12.

1. Obtain roles and approval limits.
2. Identify conflicting entitlements.
3. Have business owner adjudicate.
4. Remove conflicts.
5. Attempt synthetic self-approval in test environment.
6. Confirm denial and audit trail.

Output: Role matrix, removal ticket and synthetic transaction result. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-PHY-01
Owner: Facilities. Frequency: Quarterly/maintenance cycle. Policy: POL-13.

1. Reconcile badges to hr and approved contractors.
2. Revoke invalid badges.
3. Inspect visitor escort records.
4. Test alerts and power failover under safe maintenance approval.
5. Record exceptions.

Output: Badge reconciliation, visitor sample and maintenance test. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-DATA-01
Owner: DPO/Security Engineering. Frequency: Quarterly/on change. Policy: POL-05.

1. Locate restricted data stores/flows.
2. Approve retention and authorized roles.
3. Inspect encryption/key separation and tls configuration.
4. Test unauthorized access denial with synthetic data.
5. Log exceptions.
6. Validate corrections.

Output: Data flow, key/access report and authorized negative test. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-SDLC-01
Owner: AppSec. Frequency: Each release. Policy: POL-14.

1. Review threat model and dependencies.
2. Peer-review authorization and parameterized input handling.
3. Run positive/negative tests with synthetic accounts.
4. Fix failures and rerun.
5. Obtain release approval.

Output: Review record, SAST/DAST and negative authorization results. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-MAIL-01
Owner: Messaging/HR. Frequency: Monthly/annual awareness. Policy: POL-09.

1. Reconcile training completion to hr.
2. Use approved benign email simulation.
3. Verify filtering and reporting path.
4. Coach exceptions.
5. Measure outcomes without exposing personal data.

Output: Training reconciliation and sanitized benign test record. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## PROC-AUD-01
Owner: Internal Audit. Frequency: Risk-based plan and monthly follow-up. Policy: POL-15.

1. Confirm independence and scope.
2. Request complete populations.
3. Select documented risk-based sample.
4. Examine interview and test.
5. Record deviations.
6. Discuss management response.
7. Issue reviewed report.
8. Independently retest before closing.

Output: Planning memo, workpapers, report and follow-up decisions. Escalate unresolved exceptions to risk owner/CISO; close only after verification. All execution is illustrative, not performed.

## Procedure execution safeguards and completion criteria

Existing procedures inherit the policy standards and exception route above. PROC-IAM-03 must test enforcement, conditional-access exclusions, recovery/break-glass paths and actual authorized authentication behavior; enrollment alone is insufficient. Add portal-specific authentication scope for R-002; workforce tests cannot establish customer controls. PROC-BCP-01 must validate clean backup integrity before restoration, isolated/immutable configuration, privileged deletion resistance, data reconciliation and business-owner sign-off. Compare actual recovery time and data loss to BIA-approved RTO/RPO. Never restore onto production during this portfolio exercise.

PROC-IR-01 includes incident commander activation, severity escalation, approved containment, timestamped chain of custody, clean recovery authorization and post-incident improvement tracking. Legal/Compliance determines notification obligations and deadlines for the actual entity. Recovery updates follow an approved stakeholder matrix; public statements require authorized approval. PROC-TPRM-01 also reconciles supplier identities, access scope/expiry, contract controls and exit/revocation requirements; risk approval precedes access and critical renewals.

## PROC-CIAM-01

Owner: Head of Digital Banking / CIAM Engineering. Policy: POL-02. Frequency: each material change and at least quarterly for reconciliation; recovery exercises follow the approved test schedule.

1. Inventory customer web mobile and assisted-recovery paths.
2. Approve synthetic test identities.
3. Test proofing recovery throttling and support overrides.
4. Verify step-up and cross-customer authorization.
5. Revoke sessions and validate denial after reset.
6. Retain t-009 results and remediate any failures.

Evidence: dated source record, approved scope, actual results and independent review. Execution status: not performed. Escalate failures to accountable business owner and CISO; no automatic closure.

## PROC-CERT-01

Owner: Platform and PKI Operations. Policy: POL-11. Frequency: each material change and at least quarterly for reconciliation; recovery exercises follow the approved test schedule.

1. Reconcile live public and internal certificates to owner inventory.
2. Alert before expiry with escalation.
3. Verify renewal credentials remain available independently.
4. Perform controlled renewal and certificate-chain validation.
5. Document rollback and next expiry.

Evidence: dated source record, approved scope, actual results and independent review. Execution status: not performed. Escalate failures to accountable business owner and CISO; no automatic closure.

## PROC-PAY-02

Owner: Payments Operations. Policy: POL-12. Frequency: each material change and at least quarterly for reconciliation; recovery exercises follow the approved test schedule.

1. Use provider sandbox and synthetic instructions.
2. Document unique identifiers and acknowledgement states.
3. Simulate timeout without assuming rejection.
4. Reconcile pending status before approved retry.
5. Verify one ledger/settlement outcome and independently review exception queue.

Evidence: dated source record, approved scope, actual results and independent review. Execution status: not performed. Escalate failures to accountable business owner and CISO; no automatic closure.

## PROC-CLOUD-01

Owner: Messaging/IAM Operations. Policy: POL-02. Frequency: each material change and at least quarterly for reconciliation; recovery exercises follow the approved test schedule.

1. Export app consent and privileged service grants.
2. Compare permissions to approved business purpose.
3. Remove excess grants with change approval.
4. Revoke tokens and verify access denial.
5. Inspect mailbox-export and unusual app-access alerts.

Evidence: dated source record, approved scope, actual results and independent review. Execution status: not performed. Escalate failures to accountable business owner and CISO; no automatic closure.

## PROC-KEY-01

Owner: Infrastructure / independent key custodians. Policy: POL-07. Frequency: each material change and at least quarterly for reconciliation; recovery exercises follow the approved test schedule.

1. Verify approved key escrow inventory and separate custody.
2. Authorize isolated recovery exercise.
3. Recover key without production directory.
4. Restore encrypted test data and validate integrity.
5. Reseal recovery materials and retain custody log.

Evidence: dated source record, approved scope, actual results and independent review. Execution status: not performed. Escalate failures to accountable business owner and CISO; no automatic closure.
