# Module Spec: Users & Access

> Source: requirements.md §4.6 (FR-19 to FR-21), NFR-5, §2, §6. Status: DRAFT v0.1. Items marked **[ASSUMPTION]** are unconfirmed.

## 1. Purpose
Identify users, authorise what they can do per role and site, support the client's SSO, and provide the multi-site tenant structure every other module relies on.

## 2. Scope
**In:** tenant and site structure, user lifecycle, five roles, permission matrix, local login fallback, SSO (SAML/OIDC), session handling, shared-terminal quick sign-in, user and permission audit.
**Out:** HR/payroll, shift rostering, fine-grained custom role builder (**[ASSUMPTION]** fixed roles for MVP), customer or supplier portals.

## 3. Requirements Covered
| ID | Pri | Summary |
|---|---|---|
| FR-19 | M | RBAC with Operator, Manager, Quality, Admin, Read-only |
| FR-20 | S | SSO (SAML/OIDC) with client IdP |
| FR-21 | S | Multiple sites under one tenant |
| NFR-5 | | Least privilege; encryption; access audit |
| NFR-1 | | Fast sign-in on shared tablets |
| NFR-8 | | Language, unit and date settings per site |

## 4. Data Model
**Tenant**: id, name, default_locale, data_region.
**Site**: id, tenant_id, name, timezone, unit_system (metric/imperial), locale, active.
**User**: id, tenant_id, email, display_name, status (invited, active, suspended), auth_source (local, sso), idp_subject (nullable), last_login_at, pin_hash (nullable, shared-terminal use).
**UserSiteRole**: user_id, site_id, role. A user may hold different roles at different sites.
**Role** (fixed): Operator, Manager, Quality, Admin, Read-only.
**Session**: id, user_id, device_id, issued_at, expires_at, revoked_at.
**IdentityProviderConfig**: tenant_id, protocol (saml, oidc), metadata/discovery URL, client_id, secret (encrypted), attribute and group-to-role mapping.

## 5. Permission Matrix (default) **[ASSUMPTION — confirm with client]**
| Capability | Operator | Manager | Quality | Admin | Read-only |
|---|---|---|---|---|---|
| Receive lots, log waste, record batch and checks | Y | Y | Y | N | N |
| Create/edit recipes, products, ingredients, suppliers | N | Y | Y (recipes) | Y | N |
| Override expired-lot block (FR-3) | N | N | Y | N | N |
| Place lot on hold / recall | N | Y (hold) | Y (hold, recall) | N | N |
| Author checklist templates, verify/close NCs | N | N | Y | Y | N |
| Supersede waste events | N | Y | Y | N | N |
| View dashboard | limited | Y | Y | Y | Y |
| Export reports | N | Y | Y | Y | Y (own scope) |
| Manage users, sites, SSO, settings | N | N | N | Y | N |
| View audit log | N | N | Y | Y | N |

Authorisation is enforced on the server for every request; UI hiding is convenience only.

## 6. Functional Behaviour
1. **RBAC (FR-19).** Each request is checked for (user, site, role) against the endpoint's required capability. Cross-site access is denied unless the user has a role at that site.
2. **SSO (FR-20).** Admin configures an IdP; users sign in through it. Users are matched on `idp_subject` or verified email. Roles come from IdP group mapping, or are assigned manually if no mapping exists. Just-in-time user creation is optional, default off. Local accounts can be disabled once SSO is live; one break-glass Admin account is retained.
3. **Sites (FR-21).** Admin creates sites with timezone, locale and units. All business records carry `site_id`. Users see only assigned sites; Executives/Read-only users can be assigned many sites for roll-ups.
4. **User lifecycle.** Invite by email, activate, suspend, reactivate. Suspension revokes sessions immediately. Users are never hard-deleted so historical `recorded_by` references stay valid.
5. **Shared terminals.** Floor tablets support fast switching: a short PIN or badge scan within an already-authenticated device session, with idle auto-lock (**[ASSUMPTION]** 2 minutes) so each record is attributed to an individual (NFR-1).
6. **Sessions.** Short-lived access tokens with refresh; offline mode keeps a cached, time-limited credential so queued records are attributed correctly on sync (NFR-3).
7. **Audit.** Logins, failed logins, role changes, user status changes, SSO config changes and permission denials are written to the audit log.

## 7. API (REST, JSON) **[ASSUMPTION]**
| Method & path | Purpose | Roles |
|---|---|---|
| POST /auth/login, /auth/refresh, /auth/logout | Local auth | Public / authed |
| GET /auth/sso/{tenant}/start, POST /auth/sso/callback | SSO flow | Public |
| POST /auth/pin | Quick switch on shared device | Device-authed |
| GET /me | Profile, sites, roles, effective permissions | Authed |
| CRUD /users, POST /users/{id}/suspend | User admin | Admin |
| PUT /users/{id}/site-roles | Assign roles | Admin |
| CRUD /sites | Site admin | Admin |
| PUT /tenant/sso | IdP configuration | Admin |

## 8. Non-Functional Notes
- Passwords (local) hashed with a modern adaptive algorithm; PINs rate-limited and locked after repeated failures (NFR-5).
- Encryption in transit and at rest; IdP secrets encrypted with a managed key (NFR-5).
- Least privilege by default: new users have no access until a role is assigned.
- Data residency determined by tenant region once the client states it (§9 Q7).
- Retention of auth and audit logs at least 2 years (NFR-7).

## 9. Acceptance Criteria
- Each of the five roles can perform only the capabilities in the matrix; unauthorised calls return 403 and are logged.
- A user with a role at Site A cannot read or write Site B data by any endpoint.
- An SSO user can sign in through the client IdP, receives roles from group mapping, and a suspended IdP user cannot sign in.
- Suspending a user ends their active sessions within one minute.
- Records made on a shared tablet after a PIN switch are attributed to the switched-in user.
- Adding a new site requires no code change and its settings (timezone, units, locale) take effect in the UI.
- Role changes, logins and denied access appear in the audit log.

## 10. Dependencies
- Foundation for all modules; integrations (IdP, email invites); food-safety (shared audit log store).

## 11. Open Questions
- Which IdP (Entra ID, Okta, Google) and protocol, and is group-to-role mapping available?
- Do the five fixed roles cover all client job titles, or is a custom role needed?
- Are badge/PIN switching and idle lock acceptable under client security policy?
- Is multi-factor authentication required for local accounts?
- Data residency region and any restrictions on cloud provider?
