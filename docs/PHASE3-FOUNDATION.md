# OPERATOR-001 — Secure Multi-Tenant Foundation

Status: **Architecture proposal — implementation blocked on backend project approval**
Branch: `feature/operator-001-secure-foundation`
Base: `0bde1f2550d507962b677d959f8b474252a8771f`

## 1. Baseline verified

Repository: `youh4ck3dme/coooerator-pdf`

- Main HEAD at audit: `0bde1f2550d507962b677d959f8b474252a8771f`.
- React 19 + TypeScript + Vite + Zustand + Tailwind; static Vercel SPA.
- Existing frontend API client in `src/services/api.ts` expects an external authenticated backend but no server implementation exists.
- `server-reference/providers.ts` is reference-only, excluded from the deployed app. It is not a secure or verified Booking/Airbnb integration.
- Current Zustand values (occupancy, arrivals, revenue) are demo values and must not be treated as customer records.
- `/channels` is a placeholder route.
- Current CI runs Node 24, npm ci, runtime dependency audit, lint, TypeScript/Vite build and PWA smoke tests.
- Main branch CI latest observed run succeeded.

## 2. Proposed architecture (not provisioned)

Proposed default, pending explicit approval:

- Frontend: existing React 19/Vite app on Vercel.
- Identity + PostgreSQL: a **new dedicated Supabase project** for Operator Cockpit, using Supabase Auth and Postgres RLS.
- Server-only operations: authenticated server endpoints (Vercel Functions or Supabase Edge Functions; choose one after deployment and runtime constraints are confirmed). Provider credentials remain server-side.
- Browser receives only a publishable/anon key and public API URL. Never expose `service_role`, secret keys, Booking credentials, Airbnb tokens or OpenAI keys through `VITE_*`.
- No customer PII, provider credentials or real reservation data in demo/local storage.

No existing Supabase project was identified as an Operator Cockpit backend during the read-only account check. The two visible projects were inactive and named for unrelated workloads. Do not reuse either project.

## 3. Initial data model

Initial migration scope, subject to review:

- `organizations`: tenant root, display name, owner metadata, timestamps.
- `organization_memberships`: `organization_id`, `user_id`, role, active status, invited/accepted timestamps; unique membership per organization/user.
- `properties`: tenant-owned accommodation property.
- `units`: tenant-owned units/rooms, with composite tenant-aware foreign keys to properties.
- `audit_events`: append-only security and business audit trail, with actor, organization, event type, target, request correlation ID and timestamp. Avoid secrets and unnecessary PII.

Every tenant-owned row carries `organization_id`. Foreign keys and unique constraints must include tenant scope where relations cross entities. Use database constraints and transactions for invariants; do not rely on Zustand or frontend checks.

## 4. Authorization model

Roles: `owner`, `manager`, `reception`, `housekeeping`, `viewer`.

- Authorization is enforced server-side and by database RLS; hiding buttons is not authorization.
- Membership is resolved from the authenticated user ID, never from a client-supplied role or organization ID alone.
- `user_metadata` is not trusted for authorization. Any JWT app metadata used for authorization must be server-managed and refreshed appropriately; database membership remains authoritative.
- Membership changes and invitations are server-mediated. Ordinary clients cannot self-promote, change their organization, or write audit events.
- RLS is enabled on every exposed tenant table. Policies are role-specific and tested using at least two organizations and multiple roles.
- Avoid broad `SECURITY DEFINER` functions. If one is genuinely required, isolate it in a non-exposed schema, set a fixed search_path, check `auth.uid()`, revoke default PUBLIC execution and test it explicitly.
- Views over protected tables must use `security_invoker = true` or be kept inaccessible to API roles.

## 5. Required acceptance tests

1. Unauthenticated user cannot read or mutate tenant data.
2. User A cannot read, update, delete, export or infer Organization B rows by changing UUIDs, filters or request bodies.
3. User cannot grant themselves a role or create another membership.
4. Viewer and housekeeping cannot perform manager/owner operations.
5. Cross-tenant foreign-key combinations are rejected by PostgreSQL.
6. Concurrent conflicting operations preserve database invariants.
7. Audit events identify actor, tenant and action but contain no secrets.
8. Browser build and source maps contain no server credentials.
9. API responses and logs do not disclose tokens, provider payloads or stack traces.
10. Backup and restore is demonstrated against an isolated non-production environment.

## 6. Release boundaries

- Work only on this feature branch; preserve `main`.
- No production database changes, provider integrations, production secrets, billing activation or production deploy in this sprint.
- No live Booking.com/Airbnb calls. Existing provider sample remains quarantined until official partner access, API contract and security review are confirmed.
- No new hosted database/project is created until the owner selects the organization and approves any quoted recurring/usage cost.
- First deliverable is a reviewed schema + RLS migration and automated tenant-isolation tests in a disposable local or dedicated non-production backend.

## 7. Current external blocker

The connected Supabase account currently shows no active Operator Cockpit project. The available projects are inactive and have unrelated names. Creating a dedicated backend may incur recurring cost. Before provisioning, obtain the owner's explicit organization choice and review the current cost quote.

Supabase CLI v3 changed defaults: commands target local environments by default and confirm hosted changes. Pin and inspect the CLI version and command help before any migration or deploy action.

## 8. Definition of Done

A reviewed, reproducible migration; RLS enabled and verified; auth and membership flows tested; tenant isolation tests passing; secrets kept server-side; CI green; preview verified; no production changes without a separate approval.
