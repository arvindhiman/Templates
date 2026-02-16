# Platform Architecture One-Pager — Post-Trade Processing (Jan 28, 2026)

## Scope
- Allocation → confirmation workflow orchestration, exception routing, and operational tooling.
- Interfaces to reference data, custodian confirms, and downstream reporting extracts.

## Business Outcomes (This quarter)
- Reduce repeat settlement exceptions by 30%.
- Cut exception triage time by 20% through better classification + runbooks.
- Achieve “audit-ready evidence” for key workflow steps (who/what/when/why).

## Current State
- Workflow engine backlog spikes during cutoffs; DB contention suspected; retries amplify load.
- Interface contracts are implicit; schema changes propagate breaks.
- Operational evidence (why a state changed) is incomplete/fragmented.

## Target State
- Explicit trade-state transitions with replay-safe, idempotent processing + backpressure.
- Contract-first interfaces (versioning + tests) for top flows.
- Audit evidence captured as part of workflow state transitions.

## Key Decisions (Link ADRs)
1) Introduce local reference-data cache with freshness SLA + reconciliation (ADR-014)
2) Standard retry/backoff + circuit breaking for workflow consumers (ADR-015)

## Top Interfaces
| Interface | Type | Producer → Consumer | Contract/Version | SLA/Cutoff |
|---|---|---|---|---|
| Security reference lookup | API | Reference svc → Post-trade | v2 / ADR-014 | p95 < 200ms; cutoff 6pm |
| Custodian confirmations | File/API | Custodian → Post-trade | v1 | by 7am T+1 |
| Allocation feed | Event | OMS → Post-trade | v3 | near-real-time |

## NFR Baselines
- Latency/Throughput: p95 state transition < 500ms; 2k msgs/min peak
- Cutoff windows: settlement prep by 6pm local
- RTO/RPO: RTO 1hr, RPO 15min (workflow state)
- Data integrity controls: reconciliation vs golden reference; idempotency keys for events
- Observability: trace IDs, dashboards for backlog/latency/retry rate, alerts tied to runbooks

## Top Risks
| Risk | Impact | Mitigation | Owner | Due |
|---|---|---|---|---|
| DB contention during peak | High | index + query plan + backpressure | Eng Lead | Feb 7 |
| Retry storms | High | standardized retry + circuit break | SRE | Feb 3 |
| Contract drift | Medium | contract tests for top 10 | SA | Feb 10 |

## Next 3 Milestones
1) Jan 30 — RCA corrective action plan published
2) Feb 10 — Contract tests for top interfaces live
3) Feb 14 — Resilience game day executed

## Measures of success
- Repeat incident rate down 30%
- MTTR down 20%
