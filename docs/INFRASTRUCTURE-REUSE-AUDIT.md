# OPERATOR-001 — Existing Infrastructure Reuse Audit

**Date:** 2026-12-25  
**Scope:** Read-only discovery for an existing backend/database that could safely support Operator Cockpit.  
**Branch:** `feature/operator-001-secure-foundation`  
**Production impact:** None. No project, database, environment variable, secret, deployment, or billing setting was changed.

## Executive decision

**NO-GO for reusing an existing application database.** No currently accessible, active, product-appropriate database was verified.

Keep Operator Cockpit isolated. Continue with a local-only backend/database development path until the owner explicitly approves a dedicated hosted environment and its cost.

## Evidence

### 1. Operator Cockpit — Vercel

- Existing Vercel project: `coooerator-pdf`
- Team: `h4ck3d`, Hobby plan
- Framework: Vite
- Default Vercel Functions region: `iad1` (US East)
- Latest deployment record: READY; this does not establish that a backend exists.
- Read-only environment-variable inventory: **0 variables**, 0 hidden production variables.
- Frontend source `src/services/api.ts` explicitly describes the preview as shipping without a deployed API backend and requires public `VITE_API_BASE_URL` to configure one.

**Conclusion:** Vercel is already available for the frontend and could host server-side API routes later, subject to runtime/security review. It does not currently provide the missing persistent application database or backend.

### 2. Accessible Supabase account

The connected Supabase account exposes one organization and two projects:

| Project | Region | Status | Decision |
|---|---|---|---|
| `forzaxteligent` | `eu-west-1` | INACTIVE | Do not reuse; unrelated and paused |
| `SEO4WEB Stripe Sandbox` | `eu-central-1` | INACTIVE | Do not reuse; unrelated sandbox and paused |

Neither project is an active, dedicated Operator Cockpit database. No project was restored or modified.

### 3. Propulse Rent — related but separate product

Repository: `EB-EU-s-r-o/propulse-rent`  
Vercel project: `propulse-rent`  
Supabase project reference found in tracked `supabase/config.toml`: `lamvblbycsmxxagdcntq`

The source contains Supabase Auth, organization membership, properties, units, tenants, leases, leads and payments. Its data model is oriented toward property/tenant/lease management, not Operator Cockpit's short-stay reservations, availability, channel synchronization and housekeeping workflows.

The Supabase project reference is **not present** in the connected account's project inventory. A read-only project lookup returned a permission error, so its live status, actual schema, RLS state, data contents, backups and billing cannot be independently verified through the available connection. No attempt was made to read its environment file or any credential.

#### Static migration review — risks identified

The committed SQL migrations show several patterns that must not be copied into a new commercial multi-tenant backend without remediation:

1. Organization-scoped tables use independent foreign keys to properties, units, tenants and leases. They do not consistently enforce tenant-aware composite foreign keys. A row can therefore potentially reference a related record belonging to a different organization unless additional database constraints or policies prevent it.
2. The organization helper functions use `SECURITY DEFINER` with `search_path = public`. Their execution is granted to authenticated users. These functions require a dedicated privilege-boundary review; they should not be copied as a default RLS solution.
3. Regular organization members have broad SELECT/INSERT/UPDATE policies across organization data. The policy model does not express a complete least-privilege matrix for the product roles.
4. The frontend chooses the first organization membership. That is not a sufficient organization-selection model for users who may belong to multiple organizations.
5. The global `user_roles` model coexists with organization-scoped membership roles. This creates two authorization sources that need careful reconciliation.

These are findings from the checked-in migrations and frontend source, **not a live penetration-test result**. Live policies and deployed schema could differ.

### 4. Other infrastructure visibility

The connected tool inventory exposes Vercel, Supabase, Lovable Cloud and Macaly Cloud integrations, but no connected Railway, Neon, Cloudflare D1 or standalone PostgreSQL control plane suitable for verifying another existing Operator Cockpit database. No unverified resource is treated as available.


### 5. Local development host availability

The connected Desktop Commander devices were all offline during this check. Therefore the Fedora host, Docker daemon and local Supabase CLI could not be verified or used in this session. No local process was started.

### 6. Repository hygiene note — Propulse Rent

The Propulse Rent Git tree contains a tracked `.env` file (350 bytes). Its contents were deliberately **not** opened because it may contain credentials. This is a separate repository hygiene/security item: an owner should verify whether it contains any live secret and rotate affected credentials if necessary. This observation does not establish that the file contains a secret.


## Recommended path

1. Keep the existing Vercel project for the frontend only.
2. Do not share or reuse Propulse Rent, SEO4WEB or ForzaX database data.
3. Develop and test the schema locally with disposable data first; do not connect to a hosted database during this step.
4. Keep API credentials server-side. The browser receives only the public application URL and publishable client key when a dedicated backend is approved.
5. Before hosted provisioning, present the exact organization, region, plan and recurring/usage cost, then obtain explicit owner approval.
6. Before the first production migration, complete the organization/role matrix, tenant-aware foreign keys, RLS policy tests, cross-tenant negative tests, audit logging, backup/restore test and data-retention design.

## Decision

**Existing infrastructure reuse: NO-GO.**  
**Local-only implementation and security design: GO.**  
**New paid project / hosted database / production changes: NOT AUTHORIZED.**
