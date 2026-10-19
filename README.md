# ABC Bank – NIST Cybersecurity Risk Assessment

A hypothetical cybersecurity risk assessment portfolio project for a small U.S. financial institution, using the NIST Cybersecurity Framework (CSF) 2.0.

## Project purpose
This project demonstrates a practical risk-management lifecycle:
**Identify → Analyze → Assess → Assign Owner → Select Treatment → Implement Control → Test → Determine Residual Risk → Management Review → Monitor → Remediate/Reassess**

## Included artifacts
- Asset inventory with 26 contextualized logical banking/support asset groups
- 40-scenario cybersecurity risk register
- NIST CSF 2.0 category mapping
- Control tests with evidence, results and findings
- Remediation findings with owners, priorities and due dates

## Key risk themes
- Identity and privileged-access weaknesses
- Endpoint patching and EDR coverage
- Backup immutability and recovery testing
- SIEM logging and detection coverage
- Firewall and network segmentation
- Third-party access and supply-chain risk
- Vulnerability-management coverage
- Disaster-recovery readiness

## Disclaimer
ABC Bank is fictional. No real customer, employee, financial or confidential information is used. This repository is a cybersecurity portfolio project and does not represent work performed for a real bank.

## Related ISO 27001 Portfolio Project
The ISO/IEC 27001:2022 software-company ISMS project has been separated into its own repository:

**Northstar Software Labs — ISO/IEC 27001:2022 ISMS Portfolio Project**  
https://github.com/moinulquadir/Northstar-Software-ISO27001-ISMS

The two repositories are intentionally separate so that the banking NIST assessment and SaaS ISO 27001 ISMS can each be reviewed as an independent GRC portfolio project.

## Complete portfolio review path

**All bank assets, risks, results and evidence are illustrative. No bank testing or approvals occurred.** Repository facts and cited NIST framework content are the only verified source facts.

1. Read [governance charter](00_Governance_Charter.md), [methodology](PROJECT_METHODOLOGY.md) and [risk assessment](10_Risk_Assessment_Report.md).
2. Explore the original 26 asset groups and 40 risks in the expanded inventory/register CSVs.
3. Compare [Current and Target Profiles](11_Current_Target_Profiles.csv), [scope](11_Profile_Scope.md) and [profile actions](14_Profile_Action_Plan.csv).
4. Trace [risk/control mappings](12_Control_Traceability.csv), policies, procedures and [residual decisions](13_Residual_Risk_Review.csv).
5. Review [all-risk treatment backlog](15_Risk_Treatment_Backlog.csv), ten test workpapers (eight simulated examples and two unexecuted plans) and clearly labeled [synthetic evidence](evidence/README.md).
6. Follow [audit lifecycle](audit/Audit_Plan_and_Follow_Up.md), [open follow-up tracker](audit/Follow_Up_Tracker.csv), management response and risk-acceptance template.

The scoped Profile covers selected outcomes in all six CSF 2.0 Functions and 22 Categories; it is not a complete Core assessment. SP 800-53 Rev. 5 references are tailored implementation relationships, not an official equivalence crosswalk. See [source and mapping notes](REFERENCES_AND_MAPPING_NOTES.md). Current risk is not reduced merely because treatment is planned. Preserve this distinction when presenting the work in interviews.

This project demonstrates preparation of simulated GRC artifacts; it does not claim employment, bank compliance, independently verified control effectiveness or a real audit engagement. The separate Northstar ISO project remains unchanged.

## Start with the revised banking model

Read [realism review](REALISM_REVIEW.md), [bank scenario](BANK_SCENARIO_AND_SCOPE.md), [business impact and recovery](16_Business_Impact_and_Recovery.csv) and [provider responsibilities](17_Provider_Responsibility_Register.csv). The current draft has 26 logical asset groups, 40 specific risk scenarios, eight illustrative tests/findings and two additional unexecuted test plans. Asset quantities are coherent assumptions, not discovered bank facts. Legacy asset names are retained for traceability.
