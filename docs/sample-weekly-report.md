# Sample weekly executive report

**Reporting week ending December 27, 2026**  
Prepared from the n8n/Jira test execution. Current issues were retrieved from a live Jira test site containing synthetic data; December 13 and 20 are simulated historical snapshots.

## Executive summary

Portfolio completion reached **56% (42 of 75 work items)**. There are 33 open items, six overdue items, one open blocker and two critical issues. Two of the three projects are Red; Rootstock remains Green. Completion increased by 6.67 percentage points versus the simulated prior week, but risk increased.

| Project | Health | Done / total | Completion | Overdue | Blockers | Critical |
|---|---|---:|---:|---:|---:|---:|
| Project Alpha — Oracle Fusion | Red | 11/25 | 44% | 5 | 1 | 2 |
| Project Beta — NetSuite | Red | 12/25 | 48% | 1 | 0 | 0 |
| Project Gamma — Rootstock | Green | 19/25 | 76% | 0 | 0 | 0 |
| Portfolio | 2 Red, 1 Green | 42/75 | 56% | 6 | 1 | 2 |

## Week-over-week progress

| Project | Week ending | Completion | Health | Overdue | Blockers | Critical | Source |
|---|---|---:|---|---:|---:|---:|---|
| Fusion | 2026-12-13 | 32% | Amber | 2 | 1 | 1 | Simulated |
| Fusion | 2026-12-20 | 40% | Red | 4 | 1 | 2 | Simulated |
| Fusion | 2026-12-27 | 44% | Red | 5 | 1 | 2 | Jira test |
| NetSuite | 2026-12-13 | 32% | Green | 0 | 0 | 0 | Simulated |
| NetSuite | 2026-12-20 | 44% | Amber | 0 | 0 | 0 | Simulated |
| NetSuite | 2026-12-27 | 48% | Red | 1 | 0 | 0 | Jira test |
| Rootstock | 2026-12-13 | 48% | Amber | 1 | 0 | 0 | Simulated |
| Rootstock | 2026-12-20 | 64% | Green | 0 | 0 | 0 | Simulated |
| Rootstock | 2026-12-27 | 76% | Green | 0 | 0 | 0 | Jira test |

Portfolio completion: 37.33%, 49.33%, 56%. Overdue items increased from four to six versus the prior week. Fusion and NetSuite each improved by four percentage points and Rootstock by 12; completion momentum slowed relative to the previous interval. The historical health classifications were manually seeded.

## Schedule risk and recovery priorities

| Issue | Milestone | Baseline | Forecast | Forecast slippage |
|---|---|---|---|---:|
| FUSION-15 | Data migration acceptance | 2026-12-10 | 2026-12-29 | 19 days |
| FUSION-16 | Integration testing completion | 2026-12-21 | 2026-12-30 | 9 days |
| FUSION-17 | UAT start | 2026-12-15 | 2027-01-05 | 21 days |
| NETSUITE-16 | Integration testing completion | 2026-12-21 | 2026-12-26 | 5 days |

- **Oracle Fusion:** Prioritize FUSION-18 (data reconciliation exceptions) and FUSION-22 (supplier import validation error), both impacting migration acceptance. Assign accountable owners and prepare recovery actions for FUSION-15, FUSION-16, and FUSION-17.
- **NetSuite:** Review NETSUITE-16, update the forecast because the December 26 forecast has already passed, and address testing resource or execution constraints.
- **Rootstock:** Maintain monitoring. No overdue items or open blockers were reported at the time of the test.

These are recommendations; no Jira changes were made. Forecast slippage measures forecast minus baseline, not elapsed overdue days. Formal milestone dependencies are not confirmed in Jira.

## Executive escalation

The deterministic escalation condition was true because two projects were Red. The weekly reporting workflow requested human approval before sending an escalation. In final tests, approval sent the escalation to the test inbox and disapproval selected the non-approval path.

## Limitations

Completion reflects item counts rather than effort or budget. Historical snapshots are simulated and project-level only; no formal sprint or issue-duration history is provided. Schedule evidence is synthetic and forecasts are not confirmed commitments. This sample is a concise reconstruction from the recorded test outputs, not a raw execution log.
