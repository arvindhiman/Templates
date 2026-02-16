# Technical Architecture Document (TAD)

## Real-Time Cash Availability Platform (CAP)

---

## 1. Executive Summary

### Purpose

The **Cash Availability Platform (CAP)** delivers **decision-grade, near real-time investable cash** and **intraday projections** for **Portfolio Managers (PMs)** and **Trading desks** across funds, accounts, and currencies. CAP synthesizes:

* **Start-of-Day (SOD) baselines** (ABOR + custodian/bank starting positions),
* **Confirmed intraday cash movements** (settlements, wires, sweeps, bank balance updates),
* **Projected cash impacts** (unsettled trades, corporate actions, subscriptions/redemptions, fees, collateral/margin),
* **Controls/encumbrances** (holds, buffers, limits, compliance),
* **Funding capacity** (credit lines/overdraft facilities) to prevent or manage overdrafts.

### Scope (end-to-end)

* **Inputs (producers → CAP):** OMS/Trade Capture, ABOR/Accounting, Custodian/Bank feeds, Corporate Actions, Payments/Sweeps, Collateral/Margin, Treasury/Funding facilities.
* **Outputs (CAP → consumers):**

  * **Investable Cash** (unlevered),
  * **Spendable Capacity** (levered: includes eligible borrowing headroom),
  * **Projection curves (T+0..T+N)**,
  * **Explainability** (“why” and provenance),
  * **Reconciliation breaks** and operational workflow.

### Key outcomes

* **Low-latency cash views** for trading decisions.
* **Auditability & replay** for disputes and regulatory traceability.
* **Operational trust** through continuous reconciliation and explainability.
* **Overdraft prevention** via predictive alerts and funding workflows.

---

## 2. Business Domain Analysis (DDD)

### 2.1 Ubiquitous Language (standard m-o asset management terms)

**Balance & availability**

* **Settled Cash (Confirmed Cash / Ledger Cash):** Cash confirmed by custodian/bank settlement and/or accounting postings.
* **Unsettled Cash (Expected Settlement Cash):** Cash effects from unsettled trades expected to settle on **T+N**.
* **Projected Balance (Cash Forecast / Liquidity Forecast):** Forward-looking cash position including expected flows with confidence.
* **Investable Cash (Available/Usable Cash, Unlevered):** What can be safely used **without borrowing**, after holds/encumbrances, buffers, cutoffs.
* **Spendable Capacity (Levered Availability):** Investable Cash **plus** eligible **Borrowing Headroom** subject to constraints.

**Timing**

* **Value Date:** Date the cash is effective (trade settlement date, payment date, CA payable date).
* **T+N Settlement:** Settlement occurs N business days after trade date (e.g., bonds often T+2).
* **Cutoff Window:** Time after which same-day assumptions or funding execution changes; currency/custodian-specific.

**Movements**

* **Sweep:** Automated movement (cash concentration, MMF sweep, account-to-account transfers).
* **Payment/Wire:** Initiated, released, confirmed/failed lifecycle.
* **Corporate Action Cash Flow:** Announced/payable/paid cash impacts.

**Controls**

* **Hold / Reserve / Encumbrance:** Reduction of usable cash (margin, collateral, compliance, disputes, liquidity buffer, fee reserves).
* **Limit / Buffer:** Policy constraints applied even if cash exists (e.g., maintain minimum buffer).

**Funding / credit**

* **Overdraft Prediction:** Forecast that an account will go negative at a value date.
* **Credit Facility / LOC:** Borrowing arrangement for a fund/account (committed/uncommitted).
* **Borrowing Headroom:** Remaining eligible capacity = limit − utilization − pending draws − haircuts/constraints.
* **Drawdown / Repayment:** Borrow and repay events.
* **Covenants / Eligibility:** Constraints (max % NAV, eligible funds/currencies, approvals required, cutoffs).

> DDD rule: these terms appear in event names, APIs, data models, and operational runbooks—no “one cashBalance field.”

---

### 2.2 Subdomains (Core vs Supporting vs Generic)

**Core Domain**

* **Cash Projection & Availability Decisioning**

  * Produces investable cash and spendable capacity by horizon with confidence and explainability.

**Supporting Domains**

* Reconciliation & exception management
* Funding & credit eligibility/utilization
* Reference data (fund/account hierarchy, calendars, cutoffs, SSI references)
* Corporate actions normalization
* Collateral/margin encumbrance ingestion

**Generic Domains**

* Notification/alerting
* Identity/access management
* Audit logging and operational workflow scaffolding

---

### 2.3 Bounded Contexts (CAP domain boundaries)

1. **Cash Ledger Context (Confirmed Cash)**

* Owns confirmed movements and confirmed balances derived from custodian/bank and/or ABOR postings.
* Focus: **what actually happened**.

2. **Cash Projection Context (Core)**

* Owns expected cash impacts (unsettled trades, forecast flows) and their confidence.
* Focus: **what is expected to happen**.

3. **Cash Controls Context**

* Owns holds, buffers, limits, overrides and approvals affecting investable cash.
* Focus: **what must be reserved / restricted**.

4. **Funding & Credit Context**

* Owns facilities, eligibility, headroom, utilization, pending draws, covenants, and funding execution constraints.
* Focus: **how to avoid/manage overdrafts with permissible borrowing**.

5. **Reconciliation Context**

* Owns break detection against ABOR and custodian/bank and the operational case lifecycle.
* Focus: **trust and operational integrity**.

6. **Serving Context (Query + Explainability)**

* Owns low-latency read APIs and explain “why” outputs.
* Focus: **desk-grade performance and transparency**.

---

### 2.4 Aggregates, Entities, Value Objects (DDD)

#### Aggregates (consistency boundaries)

* **CashAccountAvailability** *(Aggregate Root — Core)*
  Represents availability for `(Fund/Account, Currency)` across horizons at an as-of time.

  * Invariants:

    * Published snapshots are reproducible for a given ruleset + input event set.
    * Investable/Spendable values are derived from canonical impacts + controls + funding constraints.

* **CashImpactJournal** *(Aggregate Root — Write model)*
  Append-only normalized cash impacts with correction protocol.

  * Invariants: idempotent ingestion; corrections link to prior source events.

* **CreditFacility** *(Aggregate Root — Funding)*
  Facility definition and constraints.

  * Invariants: headroom cannot exceed limit; eligibility/covenants enforced; pending draws reserve capacity.

* **FundingInstruction** *(Aggregate Root — Funding workflow)*
  Requested → Approved → Executed → Confirmed/Failed → Reconciled.

  * Invariants: approvals required by policy; execution must respect cutoff windows.

* **ReconciliationCase** *(Aggregate Root — Ops integrity)*
  Break lifecycle and evidence tracking.

#### Entities (examples)

* `CashMovement` (confirmed movement)
* `ProjectedFlow` (expected impact)
* `Hold` (encumbrance)
* `TradeCashLeg` (cash leg of trade)
* `CorporateActionFlow`
* `FacilityUtilization`, `PendingDraw`, `RateSchedule`

#### Value Objects (examples)

* `Money(amount, currency)`
* `ValueDate`, `AsOfTimestamp`
* `SettlementCycle(T+N)`, `CutoffWindow`
* `ConfidenceLevel(Confirmed/High/Medium/Low)`
* `Provenance(sourceSystem, sourceEventId, version)`
* `Headroom`, `ApprovalPolicy`

---

## 2.5 Context Mapping: CAP Integration with OMS, Custodians/Banks, and ABOR (with ACLs)

### Purpose

CAP **consumes facts** from producer systems and publishes a stable **Published Language** (availability + projections + explainability) to investment users. Context mapping clarifies:

* **Semantic authority** (“whose meaning wins”),
* **Dependency** (who influences whose model),
* **Protection mechanisms** (Anti-Corruption Layers).

### Input producers → CAP (data flow)

* **OMS / Trade Capture**: trade lifecycle and expected cash legs
* **Custodians / Banks**: confirmations, settlement statuses, intraday balances/statements
* **ABOR / Accounting**: official postings and SOD baselines (often lagging intraday)
* **Treasury/Funding**: facilities, eligibility, utilization, funding execution status

### Semantic authority model

| Cash fact                          | Primary authority                          | CAP usage                                                 |
| ---------------------------------- | ------------------------------------------ | --------------------------------------------------------- |
| Confirmed cash movement/settlement | Custodian/Bank                             | Drives **Cash Ledger Context** and upgrades confidence    |
| Expected trade cash impacts        | OMS                                        | Drives **Cash Projection Context**                        |
| Official postings/baselines        | ABOR                                       | SOD baselines + reconciliation counterparty               |
| Holds/buffers/limits/overrides     | CAP Controls                               | Directly restricts investable cash                        |
| Borrowing eligibility/headroom     | Treasury/Funding (and CAP Funding context) | Expands spendable capacity; supports overdraft prevention |

### Relationship types (DDD integration patterns)

1. **CAP ← OMS (Customer/Supplier, ACL Required)**
   CAP is the customer of OMS facts; OMS supplies trade lifecycle.
   **ACL** translates OMS statuses and desk-specific semantics into CAP’s canonical cash-impact states.

2. **CAP ← Custodian/Bank (Upstream Authority for Confirmed Cash, ACL Required)**
   Custody/bank feeds are authoritative for “did cash actually move?”
   **ACL** normalizes heterogeneous statement/confirmation formats into canonical movements.

3. **CAP ← ABOR (Reference Authority + Reconciliation Counterparty, ACL Recommended)**
   ABOR is authoritative for official book/NAV but typically lags intraday.
   CAP ingests ABOR postings/baselines for SOD and reconciliation without conforming to ABOR’s internal classification model.

4. **CAP ← Treasury/Funding (Customer/Supplier, ACL Required)**
   Facilities, covenants, and utilization semantics differ across treasury platforms.
   **ACL** normalizes facilities and headroom into CAP’s funding language.

### Anti-Corruption Layers (ACL) — responsibilities

Each producer interface must provide:

* Canonical mapping to CAP events (see §3.3 topics)
* Idempotency keys and versioning
* Correction protocol (amend/cancel/backout)
* Enrichment (fund/account mapping, calendars, cutoffs)
* Data quality validation + DLQ strategy
* Observability (lag, missing events, schema drift)

### CAP Published Language (to investment users)

* `InvestableCashSnapshot` (unlevered), `SpendableCapacitySnapshot` (levered)
* `ProjectionCurve(T+0..T+N)`
* `ExplainabilityBreakdown` (contributors, holds, funding headroom, applied cutoffs, ruleset version, provenance)

---

## 3. Technical Architecture

### 3.1 Architectural Pattern: CQRS + Event Sourcing

**CQRS**

* Read-heavy (desk dashboards, pre-trade checks) + write-heavy ingestion (multiple event streams).
* Separates:

  * **Write model**: correctness, idempotency, traceability
  * **Read model**: low-latency, aggregated views by fund/currency/horizon

**Event Sourcing**

* Required for auditability in asset management:

  * “What was investable cash at 10:31:12 and why?”
  * “Recompute after late settlement confirmation / trade correction.”
* Enables:

  * Immutable fact history
  * Deterministic replay using versioned rulesets
  * Forensic trace for reconciliation breaks

---

### 3.2 Microservices Breakdown (event-driven)

**Ingestion & Normalization**

1. **Cash-Ingestion-Service**

* Connectors for OMS, ABOR, custodian/bank, CA, payments/sweeps, collateral, treasury.
* Produces raw source events to Kafka.

2. **Normalization + ACL Service**

* Translates source payloads into canonical CAP events.
* Applies dedupe, enrichment, correction protocol.

**Core computation**
3) **Forecasting-Engine (Core)**

* Consumes canonical events; maintains projection curve and availability snapshots.
* Incremental recomputation by partition key (fund/account + currency).

4. **Controls-Service**

* Holds/buffers/limits/overrides with approvals.
* Emits control events.

5. **Funding-Facility-Service**

* Facility master data, eligibility, covenants, rate schedules.

6. **Funding-Utilization-Service**

* Tracks utilization, pending draws/repayments; calculates headroom snapshots.

7. **Overdraft-Prevention Orchestrator (Process Manager/Saga)**

* Subscribes to forecasts; emits `OverdraftPredicted` and optionally triggers funding workflows.

**Integrity & ops**
8) **Reconciliation-Service**

* Compares CAP ledger/projection vs custodian/bank + ABOR; creates breaks/cases.

**Serving**
9) **Query-API**

* Low-latency availability retrieval; entitlements.

10. **Explain-API**

* “Why” output: contributors, holds, funding headroom, confidence, cutoffs, provenance.

**Platform**
11) **Ruleset-Service**

* Versioned rules: cutoffs, confidence gating, buffers, eligibility logic.

12. **Notification-Service (Generic)**

* Alerts for overdraft risk, limit breaches, feed lag, breaks.

---

### 3.3 Communication: Kafka / Messaging

**Event backbone:** Kafka topics with schema registry and compatibility rules.

**Canonical topics (examples)**

* Trades: `cap.trade.created`, `cap.trade.amended`, `cap.trade.cancelled`
* Settlements/bank: `cap.settlement.confirmed`, `cap.settlement.failed`, `cap.bank.balance.updated`
* Corporate actions: `cap.corpaction.cashflow.announced`, `cap.corpaction.cashflow.paid`
* Payments/sweeps: `cap.payment.initiated`, `cap.payment.confirmed`, `cap.sweep.executed`
* Controls: `cap.hold.placed`, `cap.hold.released`, `cap.policy.updated`
* Funding: `cap.facility.updated`, `cap.headroom.updated`, `cap.loan.drawn`, `cap.loan.repaid`
* Computation: `cap.availability.snapshot.computed`, `cap.projection.curve.updated`
* Risk/ops: `cap.overdraft.predicted`, `cap.recon.break.detected`

**Reliability**

* Idempotent producers + consumer dedupe (source_event_id + version + business key)
* Partition by `(fund/account, currency)` for ordering where required
* DLQ strategy and replay procedures for poison messages
* Exactly-once semantics where feasible; otherwise at-least-once with idempotent handlers

---

## 4. Data Architecture

### 4.1 Write Model (ledger of movements and decisions)

**Event Store / Journal**

* Append-only store for canonical CAP events (cash impacts, controls, funding, settlements).
* Supports deterministic replay:

  * input event range (offset/sequence)
  * ruleset version
  * provenance

### 4.2 Read Model (fast retrieval for PMs/Traders)

**Materialized views**

* `AvailabilitySnapshot` by (fund/account, currency, as_of)

  * Investable (unlevered)
  * Borrowing headroom (eligible)
  * Spendable capacity (levered)
* `ProjectionCurve` by value date (T+0..T+N)
* `Explainability` precomputations (top contributors, holds, funding constraints)
* `FeedFreshness` indicators per upstream

### 4.3 Storage choices (pattern-based)

* **Event Store / Journal:** append-optimized store (event DB or durable log + persistence)
* **Read model (snapshots):** key-value / wide-column store for low-latency point reads
* **Projection curve analytics:** time-series or columnar store
* **Reference data:** relational (fund hierarchy, calendars, cutoffs, entitlements)
* **Reconciliation/cases:** relational or document store for case workflow + evidence

### 4.4 Explainability & audit (mandatory)

Each published snapshot persists:

* `as_of_timestamp`
* `ruleset_version`
* `input_event_range` (offset/sequence window)
* `confidence_summary` (by contributor types)
* `contributors[]` (top impacts with provenance)
* `holds[]` (reason, amount, policy id)
* `funding_headroom[]` (facility id, constraints applied)
* applied cutoffs and buffers

---

## 5. Computation Model (Availability + Funding)

### 5.1 Unlevered investable cash

```
InvestableCash
= ConfirmedCash
+ ExpectedInflows
− ExpectedOutflows
− Holds/Encumbrances
− Buffers
(then adjusted by cutoff policies and confidence gating)
```

### 5.2 Levered spendable capacity (with funding)

```
SpendableCapacity
= InvestableCash
+ EligibleBorrowingHeadroom
```

Where `EligibleBorrowingHeadroom` is constrained by:

* facility limit − utilization − pending draws
* currency/fund/account eligibility
* covenants (e.g., max % NAV), approvals, cutoffs, execution path availability

**Explainability must show** when borrowing headroom is contributing and why it is eligible.

---

## 6. Diagrams (Mermaid JS)

### 6.1 Context Diagram (CAP between OMS, Custodians, ABOR/GL, and Funding)

```mermaid
flowchart LR
  subgraph Producers[Data Producers to CAP]
    OMS[OMS / Trade Capture]
    ABOR[ABOR / Accounting]
    CA[Corporate Actions]
    PAY[Payments / Sweeps]
    COL[Collateral & Margin]
    TREAS[Treasury / Funding System]
    CUST[Custodians]
    BANK[Banks]
  end

  subgraph CAP[Cash Availability Platform (MO)]
    ING[Cash-Ingestion-Service]
    ACL[Normalization + ACL]
    EVS[Event Store / Journal]
    RULES[Ruleset-Service]
    CTRL[Controls-Service]
    FUND[Funding Services\n(Facility + Utilization)]
    FE[Forecasting-Engine (Core)]
    ODP[Overdraft-Prevention Orchestrator]
    REC[Reconciliation-Service]
    RM[Read Model Store]
    QAPI[Query-API]
    XAPI[Explain-API]
  end

  subgraph Consumers[Consumers]
    DESK[PMs / Traders]
    OPS[MO Ops]
  end

  OMS -->|Trade Events| ING
  ABOR -->|Postings + SOD Baselines| ING
  CA -->|CA Cash Flows| ING
  PAY -->|Payments/Sweeps| ING
  COL -->|Encumbrance Events| ING
  TREAS -->|Facilities/Utilization| ING
  CUST -->|Settlement/Statements| ING
  BANK -->|Intraday Balances| ING

  ING --> ACL --> EVS
  CTRL --> EVS
  FUND --> EVS

  EVS --> FE --> RM
  EVS --> REC --> RM
  EVS --> ODP

  RM --> QAPI -->|Availability + Curves| DESK
  RM --> XAPI -->|Explainability| DESK
  RM --> OPS

  ABOR -->|Official Books| GL[General Ledger]
```

---

### 6.2 Sequence Diagram: Bond Purchase updates intraday availability and triggers overdraft prevention

```mermaid
sequenceDiagram
  autonumber
  participant Trader as Trader/Desk
  participant OMS as OMS/Trade Capture
  participant Ingest as Cash-Ingestion-Service
  participant ACL as Normalizer + ACL
  participant Kafka as Kafka
  participant Journal as Event Store/Journal
  participant Rules as Ruleset-Service
  participant Ctrl as Controls-Service
  participant Fund as Funding-Utilization-Service
  participant FE as Forecasting-Engine
  participant ODP as Overdraft-Prevention Orchestrator
  participant RM as Read Model Store
  participant API as Query-API

  Trader->>OMS: Book Bond Purchase (BUY)\nSettlement T+2
  OMS->>Ingest: TradeCreated(tradeId, fund, ccy, cashLeg, settleDate)
  Ingest->>ACL: Raw OMS payload
  ACL->>Kafka: cap.trade.created (canonical)
  Kafka->>Journal: Append event

  Journal->>FE: Notify new event
  FE->>Rules: Get effective ruleset (cutoffs, buffers, confidence)
  FE->>Ctrl: Get active holds/limits/overdraft policies
  FE->>Fund: Get eligible borrowing headroom snapshot
  FE->>FE: Update ProjectionCurve(T+0..T+N)\nCompute Investable + Spendable capacity
  FE->>Kafka: cap.availability.snapshot.computed
  Kafka->>RM: Materialize snapshot + curve

  FE-->>ODP: Publish projected minimum cash by value date
  ODP->>ODP: Detect overdraft risk at T+2
  ODP->>Kafka: cap.overdraft.predicted (fund, ccy, amount, valueDate)
  ODP->>Kafka: cap.funding.requested (optional)\n(if policy allows auto-initiation)

  Trader->>API: Get Availability(fund, ccy, asOf=now)
  API->>RM: Read latest snapshot
  RM-->>API: InvestableCash + SpendableCapacity + Curve
  API-->>Trader: Updated view includes T+2 outflow\nand funding headroom (if eligible)
```

---

## 7. Non-Functional Requirements (Tier-1 expectations)

* **Latency:** desk queries low latency (sub-second target); ingestion-to-read-model near real-time (seconds-level), with feed freshness indicators.
* **Availability:** multi-AZ resilience; graceful degradation by confidence when a feed is stale.
* **Auditability:** deterministic replay with ruleset versioning; immutable journal.
* **Security:** entitlements by fund/account/currency; full audit trail for overrides and funding actions.
* **Operability:** monitoring for lag, missing events, schema drift, break volumes; runbooks for replay and backfill.

---

## 8. Summary

CAP is a **DDD-aligned, event-sourced, CQRS-based** m-o platform that converts disparate producer-system facts into a **stable, explainable, decision-grade** availability signal. It explicitly models:

* confirmed vs projected cash,
* controls/encumbrances,
* and **funding capacity** to prevent overdrafts—enabling PMs and traders to act with speed and confidence while preserving auditability and operational trust.

If you want, I can add a compact appendix with:

* canonical event schemas (`CashImpactRecorded`, `CashMovementPosted`, `HeadroomUpdated`),
* a topic/service ownership matrix,
* and sample API payloads for `AvailabilitySnapshot` + `Explainability`.
