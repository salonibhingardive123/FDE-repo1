# Module Spec: Waste Tracking

> Source: requirements.md §4.4 (FR-15, FR-16), §8 KPIs. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Make waste visible by logging every waste event with a reason and stage, quantifying its cost, and feeding waste % KPIs.

## 2. Scope
**In:** waste event logging, fixed reason codes, production stage, link to lot or batch, cost calculation from lot unit cost, waste history and totals.
**Out:** waste disposal contractor management, sustainability/carbon reporting, donation workflows, scale/IoT capture (Phase 2).

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-15 | M | Log waste: item, quantity, reason code, stage |
| FR-16 | S | Calculate waste cost using lot unit cost |
| FR-17 | M | Waste % surfaces on dashboard (see dashboard-reporting) |
| NFR-1 | | Log a waste event in ≤ 3 taps |
| NFR-3 | | Works offline |
| NFR-8 | | Units per site |

## 4. Data Model
**WasteReason** (config, seeded): code (`expired`, `spoilage`, `over_production`, `prep_error`, `other`), label, requires_note (true for `other`), active. Sites may add reasons only if the client approves (**[ASSUMPTION]** fixed set for MVP).
**WasteStage**: `receiving`, `storage`, `prep`, `production`, `holding`, `packaging`, `service_or_dispatch` (**[ASSUMPTION]** confirm against client process).
**WasteEvent**: id, site_id, item_type (ingredient, finished_good, work_in_progress), item_id, lot_id (nullable), batch_id (nullable), quantity, unit, reason_code, stage, note, unit_cost_snapshot, total_cost, occurred_at, recorded_by, recorded_at, client_uuid, supersedes_event_id (nullable).

## 5. Functional Behaviour
1. **Log event (FR-15).** Required: item, quantity > 0, unit, reason, stage. If the item is an ingredient, a lot is required when more than one active lot exists (the FEFO lot is preselected). If reason is `other`, a note is required. Occurred time defaults to now and can be backdated within the same shift window (**[ASSUMPTION]** 24 h, configurable).
2. **Stock effect.** Logging waste for a lot creates a waste StockMovement through inventory-lots; quantity cannot exceed lot on-hand (offline conflicts follow the same Manager review as consumption). Finished-good waste reduces finished-good quantity.
3. **Cost (FR-16).** `total_cost = quantity * lot.unit_cost` snapshotted at logging so later cost changes do not rewrite history. When lot cost is missing, cost is null and the event is counted under "cost unknown" rather than zero. Finished-good waste cost uses the batch's rolled-up ingredient cost **[ASSUMPTION]**, otherwise null.
4. **Corrections.** Events are not deleted. A correction creates a superseding event; the original is excluded from totals but retained.
5. **Auto-suggestions.** When a lot passes expiry with stock remaining, the system prompts a Manager to log an `expired` waste event for the remaining quantity (one tap confirm). It never writes waste automatically.
6. **Waste % definition.** `waste % = waste quantity (or cost) / (consumed + waste)` for the period, per site and category. Basis (quantity vs cost) is configurable; default cost-based where cost is known **[ASSUMPTION]**.

## 6. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| POST /waste-events | Log event | Operator, Manager |
| GET /waste-events?site=&reason=&stage=&from=&to=&lot= | List | Manager, Quality, Read-only |
| POST /waste-events/{id}/supersede | Correct an event | Manager |
| GET /waste/summary?group_by=reason,stage,item,day | Aggregates incl. cost | Manager, Executive |
| GET /waste-reasons | Reason list | All |
| GET /waste/expired-pending | Lots expired with stock, awaiting write-off | Manager |

Events published: `waste.logged` (consumed by inventory-lots and dashboard-reporting).

## 7. Non-Functional Notes
- Fast entry on gloved tablet: reason and stage as large buttons, last-used defaults, quantity keypad, ≤ 3 taps for the common path (NFR-1).
- Offline with client UUID idempotency (NFR-3).
- Audit entries for create and supersede (NFR-5); retained at least 2 years (NFR-7).
- Aggregation queries over a year of data for one site return in ≤ 2 s **[ASSUMPTION target]**.

## 8. Acceptance Criteria
- A waste event with item, quantity, reason and stage is stored, reduces lot on-hand, and appears in the summary.
- `other` without a note is rejected.
- Waste cost equals quantity times the lot unit cost at the time of logging; a later cost change does not alter it; missing cost shows as unknown, not zero.
- A waste quantity above lot on-hand is rejected online and flagged for review when synced late.
- A superseded event is excluded from totals but remains visible in history.
- The summary grouped by reason matches the sum of listed events for the same filters.

## 9. Dependencies
- inventory-lots (lot, cost, stock movements), batch-production (batch link, finished goods), dashboard-reporting (waste %), users-access, integrations (offline sync, barcode scan of lot).

## 10. Open Questions
- Quantity-based or cost-based waste % as the headline KPI, and what is the client baseline?
- Exact list of stages and whether reason codes need a client-specific extension?
- Is lot cost available (ERP import) or must it be entered?
- Who may log waste: any operator, or supervisor approval above a value threshold?
