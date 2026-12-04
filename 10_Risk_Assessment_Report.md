# ABC Bank – Risk Assessment Summary Report

*Portfolio exercise on a fictional bank. All results are simulated.*

## Scope

26 asset groups supporting deposits, online and mobile banking, payments, ATMs, customer documents and security operations. Assessment horizon: 12 months. Framework: NIST CSF 2.0, with control references to NIST SP 800-53 Rev. 5.

## Overall conclusion

The 40 risk scenarios are rated 4 Critical, 30 High and 6 Medium (inherent). Ratings are inherent because current controls were not tested enough to give them credit. Three risk paths matter most:

1. Remote workforce access → privileged administration → core banking systems
2. Customer login and account recovery → unauthorized account access
3. Loss of a primary service → failed backup or recovery

## Test results

8 controls were tested against simulated data; 2 tests are planned but not executed (customer authentication T-009, payment authorization T-010). All 8 tested controls produced findings (see [remediation plan](05_Remediation_Plan.csv)).

## Recommended first actions

1. **MFA (F-001):** remove the two MFA exclusions on privileged/remote accounts and retest.
2. **Backups (F-004):** make the deposit backup chain immutable, separate backup administration, and run a full restore test.
3. **Endpoint coverage (F-002, F-003):** fix missing and stale EDR agents and overdue patches; confirm full host population before reporting coverage percentages.
4. **Logging (F-007):** onboard the missing critical log sources to the SIEM.
5. **Recovery (F-008):** fix startup sequencing and capacity so deposit recovery meets the 4-hour RTO, then rerun the test.

## Open items

- Customer authentication and payment-integrity tests (T-009, T-010) still to be executed.
- Risk ratings should be revisited after remediation and retesting.
- Provider assurance reports (e.g., SOC reports) to be obtained for the four outsourced services.
