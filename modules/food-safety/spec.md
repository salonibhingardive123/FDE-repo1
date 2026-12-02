# Module Spec: Food Safety & Compliance

> Source: requirements.md §4.3 (FR-10 to FR-14), NFR-5/6/7, §8. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Digitise HACCP-style checks, force corrective action when limits are breached, keep an immutable audit trail, and produce audit-ready evidence.

## 2. Scope
**In:** configurable checklists, check entries with values and pass/fail, critical limits, non-conformance and corrective action workflow, immutable audit log with superseding entries, report export, allergen declarations and cross-contact warnings.
**Out:** automated sensor capture (Phase 2), supplier audit management, training records, document control for SOPs, certification body integrations.

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-10 | M | Configurable checklists; capture pass/fail, value, timestamp, user |
| FR-11 | M | Out-of-limit CCP reading requires corrective action before closing |
| FR-12 | M | Immutable audit trail, no deletion, superseding entries only |
| FR-13 | S | Export audit-ready PDF/CSV by date range, product, lot |
| FR-14 | C | Allergen declarations per recipe; cross-contact warning on scheduling |
| NFR-5 | | Encryption; audit log of access to safety records |
| NFR-6 | | Supports FSMA 204 / HACCP / ISO 22000 (jurisdiction to confirm) |
| NFR-7 | | Retain records at least 2 years or per regulation |
| NFR-3 | | Offline check entry |

## 4. Data Model
**ChecklistTemplate**: id, name, type (cold_chain, sanitation, ccp, receiving, other), site_id (nullable for all sites), frequency (per shift, daily, per batch, ad hoc), version, status, items[].
**ChecklistItem**: id, template_id, label, input_type (pass_fail, numeric, text, photo), unit, is_ccp (bool), critical_min, critical_max, corrective_action_required (derived from is_ccp).
**CheckRun**: id, template_id, template_version, site_id, context (batch_id or lot_id nullable), started_by, started_at, closed_at, status (open, closed, closed_with_nc), client_uuid.
**CheckEntry**: id, run_id, item_id, value, result (pass, fail), recorded_by, recorded_at, device_id, supersedes_entry_id (nullable).
**NonConformance**: id, entry_id, severity, description, status (open, in_progress, closed), opened_at, closed_at.
**CorrectiveAction**: id, nc_id, action_text, taken_by, taken_at, verified_by (nullable), verified_at.
**AllergenDeclaration**: id, recipe_id, allergens[] (from a fixed list of major allergens, configurable per jurisdiction).
**AuditLog**: id, timestamp, actor_id, action, entity_type, entity_id, before (json), after (json), ip/device, hash (chain), site_id. Append-only. Covers writes and reads of safety records (NFR-5).

## 5. Functional Behaviour
1. **Checklists (FR-10).** Managers or Quality author templates; versions are immutable once used. Operators open a CheckRun (optionally linked to a batch or lot) and record entries. Each entry stores value, computed result, timestamp, and user.
2. **Pass/fail evaluation.** Numeric items compute `fail` when value is outside `[critical_min, critical_max]`. Pass/fail items take operator input.
3. **CCP breach (FR-11).** A failed CCP entry creates a NonConformance automatically. The CheckRun cannot be closed until every NC from that run has at least one CorrectiveAction. Closing with an NC sets status `closed_with_nc`. NC closure itself needs Quality verification. A breach linked to a batch or lot raises an alert to the Quality Officer and offers to place the lot or batch on hold (action requires confirmation).
4. **Immutability (FR-12).** There is no update or delete endpoint for entries, NCs, corrective actions or audit rows. A correction creates a new CheckEntry with `supersedes_entry_id`; the original stays visible with a "superseded" marker. Audit rows are hash-chained so tampering is detectable; database role for the app has insert/select only on these tables.
5. **Reports (FR-13).** Filters: date range, product, lot, site, template type. Output PDF (human audit) and CSV (data). A lot-based report assembles receiving checks, batch checks, NCs and corrective actions in time order. Generation is asynchronous for large ranges and the report itself is logged.
6. **Allergens (FR-14).** Allergens derive from recipe ingredients plus manual additions. When a batch is scheduled or started on a line, the system compares with the previous batch on that line (**[ASSUMPTION]** line identity captured at batch start) and warns if the new product lacks an allergen the previous product had without a cleaning check recorded. Warning only for MVP.
7. **Access audit.** Reading a safety record or exporting a report writes an AuditLog read entry (NFR-5).

## 6. State Machines
- CheckRun: `open -> closed | closed_with_nc`. Closing blocked while an NC lacks a corrective action.
- NonConformance: `open -> in_progress -> closed`; closed only after Quality verification.

## 7. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| CRUD /checklist-templates (versioned) | Author templates | Quality, Admin |
| POST /check-runs | Start run | Operator, Manager |
| POST /check-runs/{id}/entries | Add entry (or supersede) | Operator |
| POST /check-runs/{id}/close | Close, validates NCs | Operator, Manager |
| GET /non-conformances?status= | List | Quality, Manager |
| POST /non-conformances/{id}/corrective-actions | Record action | Operator, Quality |
| POST /non-conformances/{id}/close | Verify and close | Quality |
| GET /audit-log?entity=&actor=&from=&to= | Query | Quality, Admin |
| POST /reports | Request export | Quality, Manager |
| GET/PUT /recipes/{id}/allergens | Declarations | Quality |

Events published: `check.failed`, `nc.opened`, `nc.closed`, `report.ready`.

## 8. Non-Functional Notes
- No deletion at the application or database permission level (FR-12); retention at least 2 years, configurable longer per regulation (NFR-7).
- Encryption in transit and at rest; audit table writes are synchronous with the business transaction (NFR-5).
- Offline: runs and entries cached locally with timestamps from device clock plus server receipt time; both stored so late syncs remain defensible (NFR-3).
- Tablet UI: checklist items one per screen or large rows, numeric keypad, 3-step flows (NFR-1).
- Regulatory content (limits, templates, allergen list) is configuration, not code, so jurisdiction can change (NFR-6).

## 9. Acceptance Criteria
- 100% of out-of-limit CCP entries produce an NC, and a run with such an entry cannot be closed without a corrective action.
- Attempting to delete or edit an entry, NC, action or audit row through any API or role is rejected; a correction yields a superseding entry with both visible.
- Changing a stored audit row directly in the database breaks hash-chain verification, which a verification job detects.
- A PDF and CSV report for a lot or date range contains all runs, entries, NCs and corrective actions in range, and generates for a typical month in under 60 s.
- Viewing a record or exporting a report appears in the access log.
- (Could) Scheduling a batch with an allergen mismatch shows a cross-contact warning.

## 10. Dependencies
- users-access (roles, identities), inventory-lots and batch-production (hold actions, context links), dashboard-reporting (open NCs), integrations (notifications, optional photo capture), shared audit log used by all modules.

## 11. Open Questions
- Which standards and jurisdiction set the required fields, limits and retention (FSMA 204, FSSAI, EU)?
- Which existing paper checklists should be digitised first, and can we get samples?
- Electronic signature requirements for corrective action sign-off (for example 21 CFR Part 11 style)?
- Allergen list and labelling rules per jurisdiction?
- Is a photo attachment required on failed checks?
