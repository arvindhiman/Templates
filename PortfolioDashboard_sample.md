# Portfolio Dashboard (Week of Jan 26, 2026)

## Portfolio Headlines
- Repeat incidents in post-trade workflow traced to DB contention + retry storms; RCA corrective actions committed this week.
- Data contract/versioning gaps are causing downstream breaks (custodian confirms + reporting extracts); contract governance launching.
- Two modernization bets approved: (1) event-driven trade-state for allocation→confirmation slice, (2) automated controls evidence for key pipelines.

## Platform Snapshot
| Platform | Stability (RAG) | Trend | Top Risk (1) | Key Decision Needed | Next Milestone (date) | Asks / Blockers |
|---|---|---|---|---|---|---|
| Post-Trade Processing | 🟠 | ↗ | DB contention + workflow engine backlog during cutoffs | Cache vs DB tuning vs queue/backpressure approach | RCA actions plan published (Jan 30) | Need DBA + SRE time for load test + indexing |
| Derivatives & Collateral | 🟢 | → | Manual collateral breaks aging > 5 days | Standardize exception taxonomy + routing | Exception playbook v1 (Feb 7) | Ops SME availability |
| Cash Availability / Money Movement | 🟢 | → | Interface changes lack versioning | Enforce versioning + contract tests | Contract tests for top 5 APIs (Feb 10) | Security review slot |
| FoF Allocations & Instructions | 🟡 | → | Vendor file feeds lack lineage & SLAs | Minimum interface catalog + SLAs | Interface catalog top 10 (Feb 3) | Vendor contact delays |
| Performance & Attribution | 🟢 | ↘ | Inconsistent benchmark mappings | Define golden source + reconciliation | Mapping remediation plan (Feb 14) | Data governance decision |
| Regulatory / Shareholder Reporting | 🟡 | ↗ | Late upstream data causing report rework | Data timeliness SLA + alerting | SLA scorecard live (Feb 12) | Upstream owner alignment |

## Cross-Platform Dependencies
| Dependency | Platforms impacted | Risk | Owner | Next action |
|---|---|---|---|---|
| Reference data freshness + reconciliation standard | Post-Trade, Derivatives, Reporting | Breaks + audit exposure | Data Architect | Draft standard + ADR (Feb 5) |
| Schema versioning + contract tests | Cash, FoF, Reporting | Breaking changes | SA Lead | Pilot on top 5 interfaces (Feb 10) |

## Decision Log (This Week)
| Decision | Owner | Due date | Status | Link |
|---|---|---|---|---|
| Reference data local cache with freshness SLA + reconciliation | SA (Post-Trade) | Jan 30 | In progress | ADR-014 |
| Retry/backoff + backpressure standard for workflow consumers | SRE + SA | Feb 3 | Proposed | ADR-015 |

## Top Risks (Portfolio)
| Risk | Impact | Likelihood | Mitigation | Owner | Due |
|---|---|---|---|---|---|
| Repeat incidents during settlement cutoffs | High | Medium | Close RCA actions + game day | Eng Lead | Feb 14 |
| Breaking interface changes without versioning | Medium | High | Contract governance rollout | SA Lead | Feb 10 |
