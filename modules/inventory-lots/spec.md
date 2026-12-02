# Module Spec: Inventory & Lots

> Source: requirements.md §4.1 (FR-1 to FR-5), §7, NFR-1/3/8. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Record every ingredient receipt as a traceable lot, track stock and expiry, and enforce rules that stop expired or held material from reaching production.

## 2. Scope
**In:** supplier and ingredient master data, lot receipt, stock balance per ingredient and site, expiry alerts, reorder flags, FEFO suggestion, expired-lot consumption block with Quality override, lot status (available, on hold, recalled, expired, depleted).
**Out:** purchase orders, supplier invoicing, pricing negotiation, warehouse bin/location management (**[ASSUMPTION]** a single storage location per site for MVP).

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-1 | M | Record receipt as a lot (supplier, qty, unit, received date, expiry) |
| FR-2 | M | Alert Inventory Lead when lot is within N days of expiry (configurable) |
| FR-3 | M | Block consuming an expired lot unless Quality overrides with reason |
| FR-4 | S | Flag ingredient below reorder threshold |
| FR-5 | S | Suggest FEFO lot selection on allocation |
| NFR-3 | | Receipt entry works offline and syncs |
| NFR-8 | | Units configurable per site |

## 4. Data Model
**Supplier**: id, name, contact, approved (bool), site-independent.
**Ingredient**: id, name, category, base_unit, reorder_threshold, expiry_alert_days (default override), allergens[] (read by food-safety), active.
**Lot**: id, ingredient_id, supplier_id, site_id, supplier_lot_code, quantity_received, quantity_on_hand, unit, unit_cost (nullable, used by waste cost), received_date, expiry_date, status, created_by, created_at, client_uuid.
**LotStatusChange**: id, lot_id, from_status, to_status, reason, user_id, timestamp.
**StockMovement**: id, lot_id, type (receipt, consume, waste, adjust, return), quantity, ref_type, ref_id, user_id, timestamp. `quantity_on_hand` is derived from movements; never edited directly.
**ExpiryOverride**: id, lot_id, batch_id, reason (required), quality_user_id, timestamp.

## 5. Functional Behaviour
1. **Receive lot (FR-1).** Required: ingredient, supplier, quantity > 0, unit, received date, expiry date. Reject expiry earlier than received date. Duplicate (supplier, supplier_lot_code, ingredient) triggers a warning, not a hard block. A StockMovement of type receipt is created in the same transaction.
2. **Expiry alerting (FR-2).** A daily job (and on-demand recompute after config change) finds lots with `0 < days_to_expiry <= threshold` and status available. One alert per lot per threshold crossing; re-alert only if threshold config changes. Delivered through the integrations notification service and shown on the dashboard.
3. **Expired lot block (FR-3).** On allocation or consumption, if `expiry_date < today` the call is rejected with `LOT_EXPIRED`. A user with Quality role may retry with `override_reason`; an ExpiryOverride row is written and the event goes to the audit log. Lots on hold or recalled cannot be overridden through this path; they require a status change first.
4. **Reorder flag (FR-4).** After every movement, if total available on-hand for an ingredient (excluding expired, held, recalled lots) is below threshold, set a procurement flag; clear it when stock recovers.
5. **FEFO suggestion (FR-5).** Given ingredient and required quantity, return lots ordered by earliest expiry, then earliest received, skipping non-available lots, split across lots until quantity is met. Return a shortfall figure if stock is insufficient. Suggestion only; the operator may pick another lot, with the choice recorded.
6. **Status changes.** Hold, release, and recall are explicit transitions with reason. A change to on hold or recalled publishes an event consumed by batch-production (FR-8).
7. **Unit handling.** Quantities are stored in the ingredient base unit; conversion applied at input and display per site setting (NFR-8).

## 6. Lot State Machine
`available -> on_hold -> available` | `available -> recalled` | `on_hold -> recalled` | `available -> expired` (automatic at expiry date) | `available -> depleted` (quantity_on_hand reaches 0). Recalled is terminal. Expired can only be consumed via override.

## 7. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| POST /lots | Receive a lot | Operator, Manager |
| GET /lots?ingredient=&status=&expiring_within= | List and filter | All |
| GET /lots/{id} | Detail and movement history | All |
| POST /lots/{id}/status | Hold, release, recall | Quality, Manager (recall: Quality) |
| POST /lots/{id}/consume | Consume against a batch; accepts override_reason | Operator, Quality |
| GET /ingredients/{id}/fefo?qty= | FEFO suggestion | Operator, Manager |
| GET /ingredients/low-stock | Reorder list | Manager, Procurement |
| CRUD /ingredients, /suppliers | Master data | Manager, Admin |

Events published: `lot.received`, `lot.status_changed`, `lot.expiring`, `stock.low`.

## 8. Non-Functional Notes
- Offline: receipts created with a client-generated UUID so replays are idempotent (NFR-3).
- Tablet entry: receipt achievable in 3 steps (select ingredient/scan, enter qty and expiry, confirm) (NFR-1).
- Every status change and override is written to the audit log (NFR-5).
- Lot and movement records are retained at least 2 years (NFR-7); no hard deletes, corrections via adjustment movements.

## 9. Acceptance Criteria
- Receiving a lot with all required fields creates the lot and a receipt movement; missing fields return field-level errors.
- A lot 5 days from expiry with a 7-day threshold raises exactly one alert to the Inventory Lead.
- Consuming an expired lot as an Operator fails with `LOT_EXPIRED`; as Quality with a reason it succeeds and an ExpiryOverride plus audit entry exist.
- FEFO returns lots sorted by expiry and excludes held, recalled and expired lots.
- Dropping stock below threshold sets the flag within one transaction; restoring stock clears it.
- A receipt submitted twice from an offline retry creates one lot.

## 10. Dependencies
- users-access (roles, site scoping), batch-production (consumes lots, receives hold/recall events), waste-tracking (writes waste movements), integrations (CSV import, barcode scan, email), food-safety (audit log).

## 11. Open Questions
- Is lot cost known at receipt, or imported later from the ERP? (affects FR-16)
- Are there multiple storage locations or cold zones per site that need tracking?
- Default expiry alert window per ingredient category?
- Can a partial lot be returned to supplier, and should it be a movement type in MVP?
