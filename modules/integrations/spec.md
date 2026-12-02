# Module Spec: Integrations (Import, Scanning, Notifications, Offline Sync)

> Source: requirements.md §6, FR-2, FR-4, FR-20, NFR-3, §10. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed. This module was derived from §6 and from cross-cutting needs; it is not a numbered FR section.

## 1. Purpose
Provide the shared connectors and services other modules depend on: ERP data import, barcode/GS1 scanning, outbound notifications, and offline-first device sync, so the MVP fits existing client systems without replacing them.

## 2. Scope
**In (MVP):** CSV import with validation and error reports (ingredients, suppliers, lots, recipes, optional costs), camera-based barcode and GS1 scanning, email notifications with templates and preferences, offline queue and sync protocol, SSO connector hand-off to users-access.
**Later (Phase 2):** ERP API connectors, Teams/Slack notifications, IoT sensor ingestion, SMS/push, webhook subscriptions for third parties.
**Out:** ERP replacement, two-way master-data synchronisation, EDI.

## 3. Requirements Covered
| Ref | Summary |
|---|---|
| §6 | ERP CSV import first, API later; IdP; barcode/GS1; email first, Teams/Slack later |
| FR-2, FR-4 | Delivery channel for expiry and reorder alerts |
| FR-8 | Notification of recall/hold impact |
| FR-11 | Notification on CCP breach |
| FR-20 | SSO protocol handling (config owned by users-access) |
| NFR-3 | Offline entry and later sync without data loss |
| NFR-1 | Scanning reduces taps |
| NFR-9 | Tests for all Must paths, CI |

## 4. Sub-components

### 4.1 CSV Import
- **Entities supported:** Supplier, Ingredient, Lot (opening stock), Recipe (with items), unit costs.
- **Flow:** upload file, choose entity and column mapping (saved per tenant), dry-run validation, review report, commit. Commit is all-or-nothing per file by default, with an option to import valid rows only.
- **Validation:** required fields, type and date format, unit recognised, referential integrity (supplier and ingredient exist or are created per option), duplicates by natural key (update vs skip, chosen by user), expiry later than received date.
- **Output:** downloadable error report with row number and reason, plus a data-quality summary (rows read, accepted, rejected, warnings) addressing the legacy-data risk in §10.
- **Idempotency:** each import has an id; re-uploading the same file hash warns before processing. Imports are audited and can be reversed within a window where nothing downstream consumed the data (**[ASSUMPTION]**).
- **Limits:** up to 50k rows per file for MVP, processed asynchronously with progress.

### 4.2 Barcode / GS1 Scanning
- Camera-based scanning in the tablet/mobile web app; supports Code 128, EAN-13, QR and GS1-128 / GS1 DataMatrix.
- GS1 Application Identifier parsing: (01) GTIN, (10) lot/batch, (17) expiry, (11) production date, (310x) net weight, (37) count.
- A scan resolves to an Ingredient via GTIN mapping and prefills lot code and expiry on receipt. Unknown GTIN opens a quick-link flow to map it. Failed or unreadable scans fall back to manual entry; scanning is never the only path.
- System-generated lot labels carry a QR code with the lot id so later scans select the lot for consumption and waste (label printing scope in §9).

### 4.3 Notification Service
- **Channel (MVP):** email. Pluggable channel interface so Teams/Slack can be added without changing producers.
- **Triggers:** `lot.expiring`, `stock.low`, `batch.flagged`, `check.failed`/`nc.opened`, `nc.overdue`, `import.finished`, `report.ready`.
- **Routing:** by role and site (for example expiry alerts to the Inventory Lead of that site). Users can choose immediate or daily digest per alert type; critical alerts (recall flags, CCP breach) ignore digest.
- **Behaviour:** templated, localised per site, de-duplicated by (type, entity, window), retried with backoff, delivery status stored. Failures never block the originating transaction (outbox pattern).
- **Content:** no more personal data than needed; links deep-link into the app with login required.

### 4.4 Offline Sync
- **Client:** local store holds reference data (ingredients, lots in stock, recipes, checklist templates, reasons) and a queue of pending writes. Each write has a client UUID, device id, local timestamp, and the user who made it.
- **Server:** idempotent endpoints keyed by client UUID; the server also stores receipt time. Ordered replay per entity.
- **Conflicts:** (a) duplicate submission is ignored via UUID; (b) over-consumption of lot stock is accepted but flagged for Manager review rather than dropped; (c) reference data changed while offline (for example recipe retired, lot recalled) is surfaced as a warning on sync; (d) edits to the same record from two devices create superseding entries, not overwrites.
- **Safety rules offline:** expired-lot block and CCP limit checks run locally from cached data; held or recalled status known only as of last sync, and the app shows a "last synced" indicator and warns when data is stale beyond a configurable age.
- **Integrity:** no queued write is discarded without an explicit, logged user action; a sync status screen lists pending and failed items.

### 4.5 SSO Connector
Protocol handling (SAML/OIDC metadata, token validation, clock skew) shared with users-access, which owns tenant configuration and role mapping.

## 5. Data Model
**ImportJob**: id, tenant_id, entity, file_name, file_hash, mapping_id, status (uploaded, validating, validated, committing, done, failed, reversed), counts (read, accepted, rejected, warnings), error_report_ref, created_by, created_at.
**ImportMapping**: id, tenant_id, entity, column_map (json), name.
**GtinMapping**: gtin, ingredient_id, default_unit, pack_size.
**NotificationRule**: id, tenant_id, event_type, role, site_id (nullable), channel, mode (immediate, digest), enabled.
**NotificationLog**: id, event_type, entity_ref, recipient_id, channel, status (queued, sent, failed), attempts, sent_at, dedupe_key.
**SyncBatch**: id, device_id, user_id, received_at, items_total, items_applied, items_conflicted, status.
**SyncItem**: client_uuid (unique), entity_type, payload, client_timestamp, server_received_at, result (applied, duplicate, conflict, rejected), detail.

## 6. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| POST /imports (multipart), GET /imports/{id}, POST /imports/{id}/commit | CSV import lifecycle | Manager, Admin |
| GET /imports/{id}/errors | Error report CSV | Manager, Admin |
| CRUD /import-mappings | Saved mappings | Admin |
| POST /scan/resolve | Parse scanned code, return suggested entity and prefill | Operator+ |
| CRUD /gtin-mappings | GTIN to ingredient map | Manager |
| GET/PUT /notification-rules | Routing and mode | Admin |
| GET /notifications/log | Delivery history | Admin |
| POST /sync | Submit offline batch, returns per-item result | Authed device |
| GET /sync/reference?since= | Delta of reference data | Authed device |

## 7. Non-Functional Notes
- Reliability: notifications and import commits use transactional outbox and retries; no lost events (NFR-2).
- Security: uploaded files virus-scanned **[ASSUMPTION]**, size-limited, stored encrypted and purged after a retention window; import runs under the importing user's permissions and site scope (NFR-5).
- Performance: scan-resolve ≤ 500 ms; 10k-row import validates in under 2 minutes; sync of 200 queued items completes in under 30 s on a typical connection.
- Localisation: email templates and date/unit formats follow site settings (NFR-8).
- Observability: sync conflicts, notification failures, and import errors are monitored with alerts to Admin.

## 8. Acceptance Criteria
- A sample ERP CSV of ingredients and lots imports with a validation report; invalid rows are listed with row number and reason; no partial data is committed in all-or-nothing mode.
- Scanning a GS1-128 label prefills lot code and expiry on the receipt form; an unreadable code falls back to manual entry without losing entered data.
- Email is sent to the Inventory Lead of the right site for an expiring lot, once per window, and a failed send is retried and logged without failing the lot transaction.
- A recall flag or CCP breach email is sent immediately even if the user chose digests.
- Entries created offline for 2 hours sync with no data loss; replaying the same batch twice creates no duplicates.
- Offline over-consumption is accepted and flagged for review; a lot recalled while the device was offline raises a warning on sync.
- Expired-lot and CCP-limit rules still block or prompt while offline.

## 9. Dependencies
- users-access (identity, roles for routing), inventory-lots, batch-production, food-safety, waste-tracking (consumers of scanning and sync; producers of notification events), dashboard-reporting (optional digest).

## 10. Open Questions
- Which ERP/WMS exists, what export formats and fields does it offer, and are APIs available (§9 Q5)?
- Do suppliers' labels carry GS1 barcodes, and which symbologies?
- Do finished-good or lot labels need printing, and on which printers?
- Email provider and domain constraints; is Teams required sooner than Phase 2?
- Maximum acceptable offline duration and staleness warning threshold?
- Tablet hardware and camera quality at the pilot site (§9 Q6)?
