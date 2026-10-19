# Risk assessment — realistic fictional bank scenario

ILLUSTRATIVE. No real bank operation, evidence or approval is verified. Scenario date 2026-10-19.

## Scope and conclusions
26 logical asset groups support deposit ledger, digital banking, payments, ATMs, customer documents and security operations. The 40 risks include the original 30 IDs plus ten missing dependency/workflow scenarios. Inherent/conservative current distribution: {'High': 30, 'Critical': 4, 'Medium': 6}. These counts are prioritization aids, not an enterprise loss total or assurance opinion. Current control effectiveness is unverified; projected reductions require independent tests and owner decision.

The key correlated pathways are workforce remote entry → privileged management → banking services, customer CIAM/recovery → unauthorized account access, and primary-service loss → backup/key/recovery dependency failure. Control-service risks now identify protected assets. Governance records are no longer confused with production gateways. A BIA assigns distinct service recovery windows; provider responsibilities and bank controls are explicit.

## First treatment wave
1. Resolve the two synthetic workforce MFA exceptions (R-008/F-001) and validate privileged entitlements. Customer account recovery remains separate R-002/R-035 and untested T-009.
2. Protect the deposit backup chain (R-001/F-004), separate destructive privileges (R-027), and verify key recovery (R-039). Test the complete recovery path, not just job status.
3. Correct four absent and six stale EDR agents, three sampled patch exceptions, and two missing critical log-source integrations. Scope population reconciliation before asserting percentage coverage.
4. Rehearse deposit recovery: fictional 6h20m actual vs proposed 4h RTO fails; fictional 12m data loss vs 15m RPO passes. Fix sequencing and capacity and retest. Neither value is real measurement.
5. Validate payment dual control, beneficiary-change verification and timeout/retry reconciliation in sandbox T-010. Obtain provider assurance and bank complementary-control evidence; no real payment testing is authorized.

## Decision and limitations
Board/CRO approvals, funding, real BIA and legal applicability remain pending. Verify actual architecture, complete inventories, control operation, provider contracts and threat context before production use. Risk priorities and scenario dates are internal assumptions; no regulator deadline or compliance status is asserted. No finding is closed, no risk accepted and no implementation claimed. Full scope, scoring, owners and dependencies are in the linked register, methodology, BIA and provider register.
