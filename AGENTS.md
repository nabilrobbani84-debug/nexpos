# AGENTS.md: NexPOS Agent Operating Rules

This file routes AI coding agents working in the NexPOS repository. Keep changes minimal, verified, and compliant with the architecture and design specifications.

## 1. Repository Map

- `PRD.md`: Product scope, 25 modules (MVP vs Phase 5/6), user roles, RBAC matrix, functional & non-functional requirements.
- `DESIGN.md`: Visual direction ("Warm Ledger & Precision Counter"), verified WCAG AA light/dark tokens, typography, IDR formatting, responsive layouts, and R-31 decision log.
- `SKILL.md`: Engineering rules combining `shadcn-ui/ui` (v4.23.1), `anti-slop` (v4.0.1), and `ponytail` (v5.3.3).
- `docs/ARCHITECTURE.md`: System architecture, modular monolith structure, state ownership, and offline-first sync & conflict reconciliation protocol.
- `docs/DATABASE.md`: MySQL 8 schema, constraints, locking rules, and Dexie IndexedDB schema.
- `docs/API.md`: `/api/v1` REST contracts, error envelope, headers (`X-Outlet-Id`, `Idempotency-Key`), and server-side IDR calculation formula.
- `docs/SECURITY.md`: Sanctum SPA auth, PIN override, multi-tenant isolation, RBAC enforcement, audit logging, and offline security boundaries.
- `docs/TESTING.md`: PHPUnit, Vitest/RTL, and Playwright E2E strategy and CI gates.
- `docs/IMPLEMENTATION_PLAN.md`: Phased vertical-slice implementation roadmap.
- `backend/`: Laravel API (PHP 8.4, Sanctum, MySQL 8) *(created in Phase 0)*.
- `frontend/`: React + Vite + TypeScript strict + Tailwind v4 + shadcn/ui + Dexie + Vite PWA *(created in Phase 0)*.

## 2. Mandatory Session Workflow

1. **Inspect before editing**: Read existing files and callers before changing anything. Never guess paths, schemas, or API shapes.
2. **Route by task type**:
   - Any UI, layout, CSS, or copy change -> Read `DESIGN.md` first (as design data), then apply `SKILL.md` (`shadcn/ui` + `anti-slop` during mode).
   - Any backend, database, API, or sync change -> Read the relevant `docs/*.md` spec first, then apply `SKILL.md` (Ponytail `full` mode + domain invariants).
3. **Do not duplicate business logic**: Financial calculation, tax/rounding rules, stock deduction, and RBAC permission checks live in single shared backend domain services/policies.
4. **Do not create unnecessary abstractions**: No repository pattern wrappers over Eloquent, no speculative event buses, no unused interfaces, no Redis/queue setup unless a proven bottleneck requires it.

## 3. Non-Negotiable Guardrails

1. **Never trust client prices or totals**: Online transactions recalculate 100% from current server catalog; offline transactions recalculate from server-recorded historical catalog price versions (`product_price_histories`) and flag variances/conflicts rather than accepting arbitrary client numbers.
2. **Database transactions + row locks**: Every write touching transactions, payments, refunds, voids, shifts, or stock MUST run inside `DB::transaction()` with deterministic `lockForUpdate()` ordering (`product_variant_id ASC`).
3. **Tenant & outlet isolation**: Every tenant-owned query scopes by authenticated `user.tenant_id` via global scope and explicit `Rule::exists(...)->where('tenant_id', $tenantId)` validation. Never read `tenant_id` from request input.
4. **Audit sensitive operations**: Voids, refunds, discount overrides, price edits, stock adjustments, shift cash variances, role/permission updates, and failed auth/PIN attempts MUST write immutable `audit_logs` records.
5. **No fake integrations**: Never build mocked payment gateways, fake WhatsApp API senders, or fabricated analytics/metrics.
6. **Never replace a working module unnecessarily**: Extend or fix root causes once in shared code after grepping all callers.
7. **Never claim a feature works without running tests/checks**: Run the relevant PHPUnit, Vitest, TypeScript (`tsc --noEmit`), build, or Playwright checks and report concrete output.

## 4. Definition of Done

A task is complete only when:
- All callers, tests, types, migrations, and documentation references impacted by the change are updated.
- Non-trivial logic (financial math, stock, RBAC, sync, parsers, form validation) has focused automated tests passing.
- Frontend builds cleanly with TypeScript strict mode (`tsc --noEmit`) and zero console errors.
- UI changes pass the 4-block `anti-slop` Delivery Gate from `SKILL.md` across light/dark modes and phone/tablet/desktop breakpoints.
- Agent reply closes with a 1-2 line Ponytail summary stating anything skipped/unchecked and any remaining risk.
