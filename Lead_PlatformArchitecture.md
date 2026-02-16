# VP Platform Architecture — <Platform Name>
Owner (VP Architecture): <You>  
Primary SA Lead: <Name> | Eng Lead: <Name> | Product Lead: <Name> | Ops Lead: <Name>  
Last updated: <Date>  | Review cadence: Monthly pulse + Quarterly deep review

---

## 1. Platform North Star (1 paragraph)
What this platform enables for the firm (business outcomes), and what “great” looks like over the next 12–18 months.

---

## 2. Platform Boundary and Contracts (VP view)
### 2.1 What this platform owns (in/out)
- In scope:
- Out of scope:

### 2.2 External contracts (top 10 only)
List the most critical interfaces/contract surfaces at a **business/operational level** (not schema-level).
| Contract surface | Type (API/Event/File) | Partners (Producer/Consumer) | Business SLA / window | Change risk |
|---|---|---|---|---|

---

## 3. Current State Snapshot (what matters to leadership)
### 3.1 Health today (RAG + 2 bullets each)
- Stability: 🟢/🟡/🟠/🔴 — 
- Data integrity & controls: 🟢/🟡/🟠/🔴 — 
- Delivery / throughput: 🟢/🟡/🟠/🔴 — 
- Architecture health (simplicity): 🟢/🟡/🟠/🔴 —

### 3.2 “Top truths” (5 bullets max)
Facts you can repeat to leadership: where we are strong, where we’re exposed, and why.

---

## 4. Target State (12–18 month direction, not a blueprint)
### 4.1 Architectural direction (5 bullets)
Examples: contract-first, event-driven where it reduces breaks, explicit state, automation of evidence, measurable NFRs, de-risked data flows.

### 4.2 Non-negotiables (VP guardrails)
- Data integrity guardrails:
- Resilience guardrails:
- Audit/control guardrails:
- Security guardrails:
- Operational readiness guardrails:

---

## 5. Value Stream View (high level)
Show the major flow(s) and where risk/cost concentrates.
- Value stream 1:
- Value stream 2:
- Primary failure points (top 3):

---

## 6. Portfolio Risk Register (VP top 10)
| Risk | Impact (business) | Likelihood | Leading indicator | Mitigation theme | Owner | Target date |
|---|---|---|---|---|---|---|

---

## 7. Decisions and Tradeoffs Log (VP-level)
Keep only decisions that affect cross-team alignment, risk posture, cost, or strategic direction.
| Decision | Why it matters | Status | Owner | Date | Link (ADR/options memo) |
|---|---|---|---|---|---|

---

## 8. Investment Plan (what we’re buying with time/money)
### 8.1 Modernization bets (next 2–4 quarters)
| Bet | Outcome | Measurable success | Investment | Dependencies | Target quarter |
|---|---|---|---|---|---|

### 8.2 Run / Change allocation (rough)
- Run (stability/ops/controls):
- Change (features/regulatory):
- Modernize (debt retirement / simplification):

---

## 9. Dependency Map (top 10, leadership-relevant)
| Dependency | On whom | What we need | Risk if late | Plan |
|---|---|---|---|---|

---

## 10. Operating Model (how we run this platform)
- Monthly pulse owner: <SA Lead>
- Governance: what standards apply + exception path
- Escalation path: when it comes to you vs stays with SA/Eng
- “Stop the line” criteria: when we halt/revert changes

---

## 11. Narrative for Leadership (copy/paste)
### This platform’s story (3 lines)
- What improved recently:
- What risk we are retiring next:
- What decision/help we need:

---

## 12. Child Pages (Monthly Pulses)
- <MMM YYYY Pulse>
- <MMM YYYY Pulse>
- ...
