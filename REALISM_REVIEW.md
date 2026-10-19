# Realism review and proposed revisions

## Findings from reviewing the earlier draft

| Issue | Revision |
|---|---|
| Logical asset names lacked an operating model | Defined a fictional five-branch bank, named service boundaries, quantities and technical custodians |
| Default dependencies included self-references and cloud services depending on a local data center | Rebuilt explicit operational and separate recovery dependencies; offline recovery kit added |
| All critical services had 4h/1h objectives | Added service BIA: payments 2h/15m, deposits/digital 4h/15m, KYC 24h/4h; facility/circuit RPO N/A |
| Workforce MFA result linked to customer online banking | Reassigned F-001 to R-008; separate CIAM and unexecuted customer T-009 |
| Security console named as sole affected asset | Linked scanner/EDR/SIEM gaps to protected hosts and banking services |
| Supplier register treated as attacker entry point | Distinguished provider oversight from VPN/PAM access and hosted-service exposure |
| Generic threats and repeated consequences | Rewrote all 30 existing risks as event/path/weakness/business-consequence scenarios with owners and rationales |
| Projected ratings often reduced impact without justification | Retained impact after treatment and allowed Medium/High projected risk where uncertainty persists |
| 1000-host denominator invented for a small bank | Replaced with coherent 160-host population: 110 laptops + 50 servers; 150 healthy + 6 stale + 4 absent |
| Recovery test lacked measured scenario duration | Added explicitly fictional 6h20m recovery/12m loss and pass/fail comparison to service objectives |
| Missing dependencies and bank workflow risks | Added CIAM, processor, management plane, DNS/PKI, WAN and offline kit; ten added risks including duplicate payment retry, consent, keys and provider exit |
| Provider controls and bank duties conflated | Added four-provider shared-responsibility/evidence register |

Original IDs remain; original source content can be compared in the reviewed GitHub commit. Revisions intentionally refine original labels and assumptions rather than promise unchanged values. Nothing is verified real bank evidence. No GitHub changes, commits, pushes or PRs are authorized by this revision request.

## What makes the project defensible in an interview
Explain one complete scenario: business service → asset and provider → specific threat/weakness → existing assumed controls → likelihood/impact rationale → proposed control → reproducible test → finding if failed → remediation → independent retest → residual decision. Be clear which records were simulated and which tests were merely planned. The portfolio demonstrates assessment design and judgment, not actual bank audit experience.
