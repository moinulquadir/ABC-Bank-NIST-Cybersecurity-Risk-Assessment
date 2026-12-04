# ABC Bank – NIST CSF 2.0 Cybersecurity Risk Assessment

A self-directed portfolio project: a qualitative cybersecurity risk assessment and control-testing exercise for a **fictional** small U.S. retail bank, using the NIST Cybersecurity Framework (CSF) 2.0, with control references to NIST SP 800-53 Rev. 5.

> ABC Bank, its systems, providers, test results and evidence are invented for practice. No real bank data was used and no real testing was performed.

## Scenario

A five-branch retail bank with about 150 staff, 110 laptops, 50 servers and 12 ATMs. Core banking, the deposit database and payment operations run in a colocation facility. Online banking, payment connectivity, email and SOC monitoring are outsourced to four (fictional) providers.

## What I did

1. **Scoped the assessment** – defined business services, 26 asset groups and their dependencies ([scenario](BANK_SCENARIO_AND_SCOPE.md), [asset inventory](01_Asset_Inventory.csv)).
2. **Built a risk register** – 40 risk scenarios with owners, likelihood/impact ratings and treatment decisions ([risk register](02_Risk_Register.csv), [methodology](PROJECT_METHODOLOGY.md)).
3. **Mapped to NIST CSF 2.0** – current vs. target profile for selected outcomes across all six Functions ([mapping](03_NIST_CSF_2.0_Mapping.csv), [profiles](11_Current_Target_Profiles.csv)).
4. **Designed and documented control tests** – 10 workpapers covering population, sample selection, test steps and pass/fail criteria; 8 executed against simulated data, 2 written as test plans only ([workpapers](audit/workpapers/), [sampling](evidence/Population_and_Sampling.csv)).
5. **Reported findings and remediation** – 8 findings with owners, priorities and due dates ([remediation plan](05_Remediation_Plan.csv), [finding and management response](audit/Finding_and_Management_Response.md), [follow-up tracker](audit/Follow_Up_Tracker.csv)).
6. **Wrote supporting governance** – policy summaries, control procedures, a business impact analysis and a provider shared-responsibility register.

## Key findings (simulated)

| ID | Finding | Priority |
|---|---|---|
| F-001 | 2 of 25 sampled privileged/remote accounts not enforcing MFA | Critical |
| F-004 | One critical backup chain not immutable | Critical |
| F-002 | 3 of 30 sampled laptops past patch SLA | High |
| F-003 | 4 of 160 hosts missing EDR; 6 reporting stale | High |
| F-006 | Exceptions found in access recertification | High |
| F-007 | Critical systems not sending logs to SIEM | High |
| F-008 | Deposit-service recovery took 6h20m vs. 4h RTO | High |
| F-005 | Undocumented and expired firewall rules | Medium |

Summary report: [10_Risk_Assessment_Report.md](10_Risk_Assessment_Report.md)

## Skills demonstrated

NIST CSF 2.0 · NIST SP 800-53 Rev. 5 · risk assessment and scoring · control testing and sampling · audit workpapers · findings and remediation tracking · business impact analysis · third-party risk

## Limitations

- Ratings are my qualitative judgments on a fictional scenario, not measured probabilities.
- The CSF profile covers selected outcomes, not a full assessment.
- SP 800-53 references are my own mapping, not an official crosswalk.

## Related project

[Northstar Software Labs – ISO/IEC 27001:2022 ISMS](https://github.com/moinulquadir/Northstar-Software-ISO27001-ISMS)
