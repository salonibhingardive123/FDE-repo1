# Module Spec: Dashboard & Reporting

> Source: requirements.md §4.5 (FR-17, FR-18), §8 KPIs. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Give each role an at-a-glance view of waste, expiry risk, safety non-conformances and yield, with filters, so issues are seen and acted on the same day.

## 2. Scope
**In:** KPI tiles and charts, alert lists, filtering by site, product category and date range, role-appropriate views, drill-down links to source records, scheduled refresh.
**Out:** custom report builder, BI tool integration, forecasting, free-form ad hoc SQL (Phase 2). Audit-format exports belong to food-safety (FR-13).

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-17 | M | Show waste % by period, expiring-soon items, open safety NCs, batch yield |
| FR-18 | S | Filter by site, product category, date range |
| FR-2 / FR-4 | | Surfaces expiry and low-stock alerts from inventory-lots |
| FR-8 | | Surfaces flagged batches from batch-production |
| FR-21 | | Multi-site roll-up for Executive |
| NFR-1/8 | | Tablet-readable; units and dates per site |

## 4. Data Model
Read-model only; no business source of truth lives here.
**KpiSnapshot** (optional cache): id, kpi_key, site_id, category, period (day/week/month), period_start, value, numerator, denominator, computed_at.
**DashboardPreference**: user_id, default_site, default_range, pinned_tiles[].
KPIs are computed from waste-tracking, inventory-lots, batch-production and food-safety data via queries or events.

## 5. KPIs and Panels
| Panel | Definition | Source |
|---|---|---|
| Waste % by period | waste / (consumed + waste), by day/week/month, cost-based with quantity fallback | waste-tracking |
| Top waste reasons | Ranked by cost or quantity | waste-tracking |
| Expiring soon | Available lots within alert window, sorted by days left, with quantity and value | inventory-lots |
| Low stock | Ingredients below reorder threshold | inventory-lots |
| Open non-conformances | Count and list by age and severity | food-safety |
| Flagged batches | Batches/finished goods flagged by hold or recall | batch-production |
| Batch yield | Average yield vs expected, variance outliers | batch-production |
| Compliance score | % of scheduled checklists completed on time and with no open NC (**[ASSUMPTION]** formula, client to approve) | food-safety |

## 6. Functional Behaviour
1. **Role views (FR-17).** Defaults: Manager sees all panels for own site; Quality sees NCs, flagged batches, compliance; Inventory Lead sees expiry and low stock; Executive sees multi-site KPIs only; Operator sees a minimal "my tasks and alerts" view (**[ASSUMPTION]**).
2. **Filtering (FR-18).** Site (multi, limited to user's sites), product category, date range (presets: today, 7 days, 30 days, month to date, custom). Filters apply to all panels where meaningful; panels where a filter is irrelevant show a note instead of silently ignoring it.
3. **Drill-down.** Every number links to the filtered list in its source module.
4. **Freshness.** Alerts and NC counts are near real time (≤ 60 s); trend KPIs may be cached up to 5 minutes. Each panel shows "as of" time.
5. **Empty and partial data.** Missing cost data shows "cost unknown" counts; a site with no data in range shows an empty state, not zero KPIs.
6. **Targets.** Waste % target and yield threshold are configurable so tiles can show against-target status. Colours never carry meaning alone (icon or text too).

## 7. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose |
|---|---|
| GET /dashboard?site=&category=&from=&to= | All panels for the caller's role |
| GET /kpi/waste?group_by=day\|week\|month | Waste % series |
| GET /kpi/expiring?days= | Expiring lots |
| GET /kpi/non-conformances | Open NC summary |
| GET /kpi/yield | Yield and variance |
| GET /kpi/compliance | Compliance score |
| GET/PUT /dashboard/preferences | Per-user defaults |

All endpoints enforce site scoping from users-access.

## 8. Non-Functional Notes
- Performance: first dashboard render ≤ 3 s for a site with a year of data **[ASSUMPTION target]**; use pre-aggregation where needed.
- Read-only queries run against indexed tables or a read replica so they cannot slow floor data entry.
- Accessibility: readable on a wall-mounted tablet and in phone width; large type for key tiles.
- Units, number and date formats follow site settings (NFR-8).
- Access to safety panels is logged consistent with NFR-5.

## 9. Acceptance Criteria
- Dashboard shows waste % by period, expiring-soon items, open NCs and batch yield for the selected filters.
- Changing the site, category or date range updates every relevant panel and each shows its as-of time.
- Waste % on the dashboard equals the value computed from raw waste and consumption records for the same filter (tested on a seeded dataset).
- A user can only see sites assigned to them; an Executive sees the roll-up across all assigned sites.
- Clicking any KPI opens the matching filtered list.
- A new open NC or flagged batch appears on the dashboard within 60 s.
- A site with no data renders empty states without errors.

## 10. Dependencies
- waste-tracking, inventory-lots, batch-production, food-safety (data); users-access (roles, site scoping); integrations (email digest of alerts, optional later).

## 11. Open Questions
- Which KPIs does the executive actually review weekly, and what are current baseline numbers?
- Precise definitions of waste % and compliance score the client already uses?
- Is a daily email or PDF summary required for managers?
- Display devices: wall screens, tablets, desktop only?
