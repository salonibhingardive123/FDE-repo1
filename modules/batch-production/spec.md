# Module Spec: Batch Production & Traceability

> Source: requirements.md §4.2 (FR-6 to FR-9), §8 acceptance, NFR-4. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Capture what was produced, from which ingredient lots, by whom, and give instant forward and backward traceability so a recall can be scoped in minutes.

## 2. Scope
**In:** versioned recipes, batch creation and completion, ingredient lot consumption, finished goods records, forward and backward trace, recall impact flagging, yield tracking and variance.
**Out:** production scheduling and capacity planning, machine integration, costing beyond lot unit cost, shipment/customer-level distribution tracing (**[ASSUMPTION]** trace ends at finished-good lot; downstream distribution is Phase 2).

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-6 | M | Batch record: product, recipe version, qty, date, operator, lots consumed |
| FR-7 | M | Forward trace (lot to batches) and backward trace (batch to lots) |
| FR-8 | M | Flag affected batches and finished goods within 60 s of lot hold/recall |
| FR-9 | S | Yield actual vs expected, highlight variance over threshold |
| NFR-4 | | Trace query ≤ 3 s at 1M batch-lot links |
| NFR-1 | | Batch record completable in ≤ 3 minutes on tablet |
| FR-3 | M | Expired lot rules enforced via inventory-lots at consumption |

## 4. Data Model
**Product**: id, name, category, unit, expected_yield_pct, yield_variance_threshold_pct.
**Recipe**: id, product_id, version (immutable once used), status (draft, active, retired), items[{ingredient_id, quantity_per_unit, unit}], allergens[] (derived), effective_from.
**Batch**: id, batch_code (human readable, unique per site), site_id, product_id, recipe_id, planned_qty, actual_qty, status (draft, in_progress, completed, cancelled), started_at, completed_at, operator_id, expected_yield, actual_yield, yield_variance_pct, flag_status (none, flagged, cleared), client_uuid.
**BatchLotUse**: id, batch_id, lot_id, ingredient_id, quantity_used, unit, recorded_by, recorded_at, expiry_override_id (nullable). Indexed on lot_id and batch_id.
**FinishedGood**: id, batch_id, product_id, fg_lot_code, quantity, produced_date, best_before_date, status (available, on_hold, recalled, shipped).
**BatchFlag**: id, batch_id, source_lot_id, reason (lot_hold, lot_recall), created_at, cleared_at, cleared_by.

## 5. Functional Behaviour
1. **Create batch (FR-6).** Choose product; the system selects the active recipe version and pins it to the batch. Planned quantity scales recipe items to required ingredient amounts.
2. **Allocate and consume lots.** For each ingredient the operator accepts the FEFO suggestion or chooses a lot. Consumption calls inventory-lots, which enforces FR-3. Quantity used cannot exceed lot on-hand. Consumed quantities create BatchLotUse and a consume movement atomically.
3. **Complete batch.** Requires actual quantity and at least one lot use per recipe ingredient (missing ingredient needs a reason). Completion creates FinishedGood record(s) and computes yield (FR-9). Completed batches are locked; corrections are superseding amendments with reason, not edits.
4. **Yield (FR-9).** `yield = actual_qty / expected_qty_from_inputs`. If `abs(variance) > threshold`, mark variance flag and surface on the dashboard.
5. **Trace (FR-7).** Forward: lot id returns batches, finished goods, and quantities. Backward: batch id returns lots with supplier, expiry and status. Responses include a recall-ready summary (counts, total finished quantity, date range). Export to CSV/PDF through food-safety reporting (FR-13).
6. **Recall/hold propagation (FR-8).** Subscribes to `lot.status_changed`. On hold or recalled, within 60 s: find all BatchLotUse for the lot, set BatchFlag on each batch, set affected FinishedGood status to on_hold or recalled, emit `batch.flagged`. Release of a hold clears flags only when no other flagging lot remains.
7. **Multi-level trace [ASSUMPTION].** Intermediate or sub-recipe batches (a batch used as an ingredient in another) are supported by treating the intermediate FinishedGood as a lot of an ingredient. Confirm need in §11.

## 6. Batch State Machine
`draft -> in_progress -> completed`; `draft|in_progress -> cancelled` (consumed lots are returned by reversal movements). Completed is immutable except amendment records.

## 7. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| POST /batches | Create batch | Operator, Manager |
| POST /batches/{id}/lot-uses | Record lot consumption | Operator |
| POST /batches/{id}/complete | Complete with actual qty | Operator, Manager |
| GET /batches?product=&status=&date_from=&flagged= | List | All |
| GET /trace/lot/{lotId} | Forward trace | Quality, Manager, Read-only |
| GET /trace/batch/{batchId} | Backward trace | Quality, Manager, Read-only |
| CRUD /recipes, /products | Master data, recipe versioning | Manager, Quality |
| GET /batches/flagged | Open flagged batches | Quality, Manager |

Events consumed: `lot.status_changed`. Events published: `batch.completed`, `batch.flagged`, `batch.yield_variance`.

## 8. Non-Functional Notes
- Performance: indexes on BatchLotUse(lot_id) and (batch_id); trace is a single indexed join, target ≤ 3 s at 1M links (NFR-4). Load test with 1M synthetic links.
- Flag propagation measured end-to-end ≤ 60 s from status change commit (FR-8); implemented as an async consumer with a queue depth alert.
- Offline: batch drafts and lot uses created offline with client UUIDs; conflicts on lot quantity resolved on sync, with the over-consumption surfaced to a Manager rather than silently dropped (NFR-3).
- Immutability: recipe versions and completed batches are never overwritten; all changes audited (NFR-5, FR-12 spirit).
- Retention at least 2 years (NFR-7).

## 9. Acceptance Criteria
- A recall drill on a sample lot returns every affected batch and finished good in under 5 minutes of user effort, and the API call returns within 3 s at 1M links.
- Marking a lot recalled flags all batches that used it, and their finished goods, within 60 s.
- Backward trace of a batch lists every consumed lot with supplier and expiry.
- A batch cannot be completed with a consumed lot quantity exceeding on-hand, or with an expired lot lacking a logged override.
- Yield variance beyond threshold appears on the dashboard.
- An operator can finish a batch record in under 3 minutes in pilot timing.
- Recipe edit after use creates a new version; old batches still reference the old version.

## 10. Dependencies
- inventory-lots (lot status, consumption, FEFO), food-safety (reports, audit trail, allergens), users-access, dashboard-reporting (yield, flagged batches), integrations (barcode scanning of lots).

## 11. Open Questions
- Is production single-stage or multi-stage with sub-assemblies?
- Do finished goods need their own lot codes and labels, and does the client print them?
- Is shipment/customer-level tracing needed for the recall drill baseline?
- Yield expectation basis: per recipe, per product, or per line?
