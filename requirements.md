# Requirements: F&B Operations Platform (DRAFT v0.1)

> Workflow: spec-driven development using **EPIC** (Explore → Plan → Implement → Commit).
> This file is the source of truth. Nothing is planned or built until the open questions in §9 are answered and this file is approved.
> Items marked **[ASSUMPTION]** were inferred, not confirmed by the client.

## 1. Context & Problem Statement

A food and beverage (F&B) client needs software that reduces waste, protects food safety/compliance, and gives operations visibility across production, inventory, and distribution. Today these are assumed to be handled via spreadsheets, paper logs, and disconnected systems **[ASSUMPTION]**.

**Goal:** a first deliverable (MVP) that proves value on one high-impact workflow, then expands.

## 2. Stakeholders & Users

| Role | Needs |
|---|---|
| Plant / Kitchen Manager | Daily production and waste visibility, batch status |
| Quality & Food Safety Officer | Traceability, HACCP checks, recall readiness, audit evidence |
| Inventory / Procurement Lead | Stock levels, expiry tracking, reorder signals |
| Floor Operator | Fast, low-friction data entry (tablet/mobile, gloves, noisy) |
| Executive / Ops Head | KPIs: waste %, yield, on-time fulfilment, compliance score |
| Client IT | SSO, data residency, integration with existing ERP/POS |

## 3. Scope

### 3.1 MVP (In scope) **[ASSUMPTION — confirm in §9]**
- Ingredient/lot inventory with expiry tracking
- Batch production records linked to ingredient lots (traceability)
- Food-safety checklists (temperature, sanitation, CCP checks)
- Waste logging with reason codes
- Dashboard with core KPIs and alerts

### 3.2 Out of scope (for MVP)
- Full ERP replacement, payroll/HR, financial accounting
- Demand forecasting / ML (candidate for Phase 2)
- Consumer-facing apps, e-commerce
- IoT sensor integration (Phase 2; manual entry first)

## 4. Functional Requirements (EARS format)

Priority: **M** = Must, **S** = Should, **C** = Could.

### 4.1 Inventory & Lots
- **FR-1 (M)** The system shall record each ingredient receipt as a lot with supplier, quantity, unit, received date, and expiry/best-before date.
- **FR-2 (M)** When a lot is within a configurable number of days of expiry, the system shall raise an alert to the Inventory Lead.
- **FR-3 (M)** The system shall prevent consumption of an expired lot in a production batch unless a Quality Officer overrides with a recorded reason.
- **FR-4 (S)** When stock of an ingredient falls below its reorder threshold, the system shall flag it for procurement.
- **FR-5 (S)** The system shall suggest FEFO (first-expired-first-out) lot selection when allocating ingredients.

### 4.2 Batch Production & Traceability
- **FR-6 (M)** The system shall create a batch record with product, recipe version, quantity, date, operator, and ingredient lots consumed.
- **FR-7 (M)** Given a lot ID, the system shall list all batches that used it (forward trace); given a batch ID, it shall list all lots used (backward trace).
- **FR-8 (M)** When a lot is marked "on hold" or "recalled", the system shall flag all affected batches and finished goods within 60 seconds.
- **FR-9 (S)** The system shall record yield (actual vs. expected) per batch and highlight variance beyond a threshold.

### 4.3 Food Safety & Compliance
- **FR-10 (M)** The system shall present configurable checklists (e.g., cold-chain temperature, sanitation, CCP monitoring) and capture pass/fail, value, timestamp, and user.
- **FR-11 (M)** If a CCP reading is outside its critical limit, the system shall require a corrective action entry before the check can be closed.
- **FR-12 (M)** The system shall retain an immutable audit trail of safety records, with no deletion — only superseding entries.
- **FR-13 (S)** The system shall export audit-ready reports (PDF/CSV) by date range, product, or lot.
- **FR-14 (C)** The system shall track allergen declarations per recipe and warn on cross-contact risk when scheduling batches.

### 4.4 Waste Tracking
- **FR-15 (M)** The system shall log waste events with item, quantity, reason code (expired, spoilage, over-production, prep error, other), and stage.
- **FR-16 (S)** The system shall calculate waste cost using lot unit cost.

### 4.5 Dashboard & Reporting
- **FR-17 (M)** The system shall display: waste % by period, expiring-soon items, open safety non-conformances, and batch yield.
- **FR-18 (S)** The system shall allow filtering by site, product category, and date range.

### 4.6 Users & Access
- **FR-19 (M)** The system shall support role-based access control (Operator, Manager, Quality, Admin, Read-only).
- **FR-20 (S)** The system shall support SSO (SAML/OIDC) with the client's identity provider.
- **FR-21 (S)** The system shall support multiple sites under one tenant.

## 5. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Usability | Core data-entry flows completable in ≤ 3 taps/steps on a tablet; large touch targets for gloved use |
| NFR-2 | Availability | ≥ 99.5% uptime during operating hours **[ASSUMPTION]** |
| NFR-3 | Offline | Floor data entry shall work offline and sync later without data loss (plants often have poor Wi-Fi) |
| NFR-4 | Performance | Trace query returns in ≤ 3 s for 1M batch-lot links |
| NFR-5 | Security | Encryption in transit and at rest; least-privilege access; audit log of access to safety records |
| NFR-6 | Compliance | Designed to support FSMA 204 / HACCP / ISO 22000 and local regulation **[confirm jurisdiction]** |
| NFR-7 | Data retention | Safety and traceability records retained ≥ 2 years (or per regulation) |
| NFR-8 | Localisation | Units (metric/imperial), date formats, and language configurable per site |
| NFR-9 | Maintainability | Automated tests for all "Must" requirements; CI on every commit |

## 6. Integrations **[ASSUMPTION]**
- Existing ERP/inventory system: CSV import first, API later
- Identity provider (SSO)
- Barcode / GS1 label scanning (camera-based for MVP)
- Notifications: email first; Teams/Slack later

## 7. Data Entities (high level)
Site · User · Supplier · Ingredient · Lot · Recipe (versioned) · Batch · BatchLotUse · FinishedGood · Checklist · CheckEntry · NonConformance · WasteEvent · AuditLog

## 8. Acceptance Criteria & Success Metrics

**MVP acceptance**
- A recall drill on a sample lot identifies all affected batches in under 5 minutes (vs. client baseline: TBD).
- 100% of CCP out-of-limit readings have a corrective action recorded.
- Expired lots cannot be consumed without a logged override.
- Operators complete a batch record in under 3 minutes on a tablet in pilot.

**Business KPIs (pilot, 90 days)**
- Reduce logged waste % by a target agreed with the client (TBD)
- Reduce audit-prep time by a target agreed with the client (TBD)

## 9. Open Questions (blockers for the Plan phase)

1. **Domain segment:** manufacturing plant, restaurant/QSR chain, beverage bottler, or distributor? This changes the MVP significantly.
2. **Top pain point:** traceability/recall, waste, compliance, or inventory? Which one leads the MVP?
3. **Sites & scale:** how many sites, users, and batches per day?
4. **Jurisdiction & standards:** FSMA, EU 178/2002, FSSAI, BRC, SQF, etc.?
5. **Existing systems:** which ERP/POS/WMS, and are APIs available?
6. **Devices & connectivity:** tablets, shared terminals, offline needs?
7. **Tech constraints:** preferred stack, cloud provider, data residency?
8. **Timeline & team:** target pilot date and who the client-side owner is?
9. **Baseline data:** current waste %, recall-drill time, audit-prep effort, for measuring success?

## 10. Risks

| Risk | Mitigation |
|---|---|
| Operators resist new data entry | Co-design with floor users; minimise taps; pilot at one site |
| Poor connectivity on the floor | Offline-first design (NFR-3) |
| Scope creep into ERP territory | Hold the MVP boundary in §3; defer via backlog |
| Messy legacy data | Time-boxed import tooling and validation; data-quality report |
| Regulatory misinterpretation | Review with the client's QA lead before the Plan phase sign-off |

## 11. EPIC Workflow & Next Steps

| Phase | Output | Gate |
|---|---|---|
| **Explore** | Answers to §9, workflow observation notes, existing-system review | Requirements approved |
| **Plan** | `design.md` (architecture, data model, API) and `tasks.md` (ordered, testable tasks mapped to FR/NFR IDs) | Plan reviewed |
| **Implement** | Code and tests, one task at a time, traced to requirement IDs | Tests green |
| **Commit** | Small commits referencing requirement IDs; update specs if reality diverged | Review/merge |

**Next:** answer §9, then I'll refine this file and create `design.md` and `tasks.md`. I'd also add a `CLAUDE.md` with project conventions once the stack is chosen.
