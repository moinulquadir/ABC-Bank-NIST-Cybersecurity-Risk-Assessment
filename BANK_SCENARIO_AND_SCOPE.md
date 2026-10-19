# ABC Bank operating model — realism revision

**ILLUSTRATIVE DESIGN.** Every number, location, weakness and test result below is invented for this portfolio. No real bank, vendor, scan or control operation was verified. Original asset and risk IDs are preserved; meanings are refined with legacy names retained in the inventory.

## Operating boundary
Assume a small retail bank with five branches, 150 workforce identities/mailboxes, 110 managed laptops, 50 managed Windows/Linux servers and 12 ATM terminals. The 160-host EDR/scanner population excludes ATM embedded devices, network appliances, SaaS and offline recovery kits; those need separate controls. Only a subset of server roles is itemized in the logical inventory: 26 rows are service/asset groups, not a complete hardware CMDB or a count of 26 devices. Customer-account volume and balance-sheet size are intentionally unspecified.

The bank operates its core ledger, deposit database, workforce identity, payment operations, virtualization and segmentation in colocation facilities. Digital web/mobile services and customer identity use fictional Provider V-001; payment/ATM connectivity uses V-002; hosted email uses V-003; managed SOC monitoring uses V-004. These are placeholders, not real provider names or verified contracts. Customer identity is separate from workforce Active Directory. No SWIFT membership, direct payment-network membership, specific cardholder-data scope or vendor certification is claimed.

## Important distinctions
- The customer database stores customer master and deposit records; the KYC repository holds onboarding documents. They are not two undefined copies of the same database.
- Supplier risk records are governance assets. A failure in vendor oversight can expose vendor-supported production services; the register itself is not the attack gateway.
- EDR, SIEM and scanners are control services. Coverage failures expose protected endpoints/services and must be tied to those assets, not solely to the security console.
- Operational dependencies and recovery dependencies are separate. Recovery kits, independent backup administration and out-of-band access address circular dependency risks. DNS/firewalls/directory recovery order must be rehearsed; arrows do not establish proven recoverability.
- A facility or carrier has no transaction-data RPO. Configuration RPO is labeled separately from service-data RPO. These planning objectives are subject to BIA and feasibility review.

## Evidence status vocabulary
Verified repository fact: file or metadata read from GitHub. Authoritative framework fact: cited NIST/FFIEC guidance. Scenario assumption: fictional architecture, counts or controls. Simulated observation: fabricated test result. Proposed treatment: no implementation implied. Verified bank result: **none**.

The scenario is intentionally incomplete in operation: a backup-chain gap, two MFA exceptions, missing endpoint agents, log-source gaps and failed recovery timing generate linked issues. Other control weaknesses are risk hypotheses to validate, not automatically audit findings. Legal applicability and reporting deadlines remain unresolved implementation requirements.
