# ABC Bank cybersecurity governance charter

ILLUSTRATIVE — fictional ABC Bank; no real bank testing or approval performed. Draft v1.0; scenario assessment date 2026-10-19; approval status: not approved.

## Mission, scope and assumptions
Protect customer confidentiality, payment integrity and availability of deposits, digital banking and settlement services. The scenario is a small U.S. retail bank using hosted email, on-premises identity and core systems, online/mobile channels and outsourced services. Size, architecture, vendors and vulnerabilities are assumptions; the original inventory represents logical asset groups, not discovered devices. Scope includes all 26 inventory groups, associated people, facilities, suppliers and data. Detailed transaction-fraud models, source-code review and regulatory examinations are outside this exercise; their cyber dependencies remain in scope. No penetration test or production access is authorized by this charter.

Customers, operations, employees, vendors, the board and oversight bodies are stakeholders. Legal/Compliance must establish the actual charter, regulators, jurisdictions, contractual obligations, record retention and notification requirements before operational use. This project does not establish regulatory compliance or a federal control baseline.

## Decision rights and accountability

| Role | Responsibility and authority | Cadence/output |
|---|---|---|
| Board Risk Committee | Approves charter, appetite and material risk acceptance; challenges resource constraints | Quarterly risk pack and annual charter review |
| Executive Risk Committee/CRO | Owns enterprise risk decisions; escalates high/critical exposures to board | Monthly risk and overdue-action review |
| CISO | Owns security program and control design; proposes investment | Monthly profile and control metrics |
| Business risk owner | Owns business consequences and treatment decision; cannot self-approve beyond delegation | Monthly risk attestation |
| IT/IAM/SOC/Facilities/TPRM | Operate controls and retain evidence; technology owners do not substitute for business risk owners | Operational records |
| Second-line Risk/Compliance | Challenges scoring, exceptions and legal assumptions independently of operations | Monthly challenge record |
| Internal Audit | Independently scopes, samples, reports and verifies findings; does not operate controls or approve risk acceptance | Risk-based audit plan and follow-up |

For the portfolio, Md. Moinul Quadir prepares the simulated assessment. Named role assignments are fictional positions, not real approvals or assertions of employment.

## Proposed risk appetite and escalation
Use the 3×3 model in PROJECT_METHODOLOGY.md. Critical (9) and High (6) exceed appetite; seek immediate risk-owner/CISO attention and Executive Risk Committee decision within 5 business days. Critical containment is initiated within 24 hours where operationally safe; high treatment planning within 10 business days. Medium (3–4) requires a funded plan or time-limited CRO acceptance within 30 days. Low (1–2) may be accepted by the business owner with second-line review. Board approval is required for temporary High/Critical acceptance; maximum 30 days, with compensating safeguards and escalation on expiry. These are proposed scenario targets, not statutory deadlines. Never mark risk accepted without a recorded decision.

## Governance operation
Approve and version policies annually and on material change. Inventory owners attest monthly to critical assets and quarterly to the full scope. Reassess risks quarterly and after incidents, major changes, acquisitions, material vendor changes or audit failures. Track current exposure separately from projected improvement; resource shortfalls go to the risk committee. Monthly metrics: critical MFA enforcement coverage, overdue exploitable vulnerabilities, critical log-source freshness, restore success against RTO/RPO, aged exceptions, overdue findings and repeat failures. Every metric needs a denominator, source, date, owner and limitations; sample percentages are not enterprise coverage.

Charter approval fields: Board representative [pending]; CRO [pending]; CISO [pending]; decision/date [pending]; next review [one year after approval].
