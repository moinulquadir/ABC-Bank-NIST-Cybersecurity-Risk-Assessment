# Assessment methodology — realism revision

ABC Bank is fictional. This is a qualitative portfolio assessment, not actual bank fieldwork. BANK_SCENARIO_AND_SCOPE.md sets the modeled boundary; asset groups, quantities, current controls and observations are illustrative.

## Lifecycle and scenario construction
Identify business service and accountable owner → locate supporting assets/providers → describe actor/event/entry path → identify specific weakness → state business consequence → assess likelihood and impact → identify existing assumed controls and uncertainty → select treatment → test design/operation → assess residual exposure → obtain authorized decision → monitor and reassess.

The 26 logical asset groups and 40 risk scenarios are a scoped selection, not exhaustive discovery. Business risk owners accept consequences; technical custodians operate controls. Avoid assigning all ownership to the security team. Separate related pathways: email payment deception vs malicious attachment, backup mutability vs destructive administrator rights vs missing key recovery. Shared events/dependencies mean ordinal risk scores cannot be summed into financial exposure.

## Scoring
Horizon: next 12 months. Likelihood Low=1 requires unusual preconditions/limited exposure; Medium=2 is credible with prerequisites; High=3 involves accessible or recurring exposure. These are ordinal judgments, not measured probabilities. Impact Low=1 is limited internal disruption; Medium=2 is contained customer/service effect; High=3 is material sensitive-data disclosure, transaction-integrity loss or critical-service outage. Use the most serious credible consequence. Business owners must challenge the scenario rather than assign High to every asset by default.

Score likelihood × impact: Low 1–2; Medium 3–4; High 6; Critical 9. This 3×3 model and appetite are project choices, not NIST mandates. Per-row rationales explain assumptions; no actual incident-frequency, loss amount or assurance confidence is invented.

Inherent assumes absent controls. Current residual is a conservative unvalidated estimate equal to inherent because no real control operation is verified. Existing controls are described as assumed, not omitted or claimed effective. Verified current residual remains undetermined. Projected residual models a proposed likelihood reduction; impact is normally retained. Privilege controls, encryption or backup improvements do not automatically turn material banking consequences into minor ones. R-002 customer takeover, R-004 payment deception and R-022 DDoS retain Medium projected likelihood due to customer/provider dependencies. Some Low-likelihood/High-impact risks remain Medium even after treatment.

## Evidence and testing
Separate framework facts, repository facts, scenario assumptions, synthetic observations and proposed changes. T-001–T-008 contain simulated examples; T-009/T-010 are unexecuted plans with no invented pass or finding. Samples are judgmental; counts have explicit units and reconciled synthetic populations. No customer assurance derives from workforce sampling. Missing evidence means Not Tested. A documentation deficiency does not prove exploitable connectivity. Distinguish control design, operation, coverage, agent health and evidence sufficiency.

## Decisions and follow-up
Every risk has a treatment backlog row; only eight simulated issues have findings. Risks without findings remain untested hypotheses, not clean audit results. All acceptance/approval/retest/closure decisions remain pending. Reassess after material change or incident and quarterly; follow findings monthly. Independent retesting, business impact review and authorized decision are required before claiming residual improvement.
