---
name: financeiro-domain
description: Base schema, REST endpoints, frontend services (AppApi, AppDemoStore), and functional scope for LeanApp Financeiro (Gestão Financeira).
---

# LeanApp Financeiro Domain

## Starter Schema & Endpoints (SQLite / MySQL)
- Tables: `users`, `bases` (`codigo`, `nome`, `logo_path`, `ativo`), `obras` (`base_id`, `nome`, `coordenador`, `gerente`, `meta_percentual`, `ativo`).
- REST endpoints:
  - `GET/POST/PUT/DELETE /bases`
  - `GET/POST/PUT/DELETE /obras`
  - `GET /dashboard`

## Frontend Services
- `AppApi` (`kore-front/app/services/app-api.js`): jQuery AJAX wrapper, `UI.toast`, `AppApi.confirm`, `America/Sao_Paulo` date helpers, `getBaseLogoUrl`, `buildPrintHeader`, `buildPrintFooter`.
- `AppDemoStore` (`docs/app/services/app-demo-store.js`): `localStorage` mock (`leanapp_financeiro_demo_db_v1`) activated when `window.KORE_STATIC_DEMO === true`.

## Target Functional Scope
- Orçamento vs. Realizado por obra
- Contas a pagar e a receber
- Medições de contratos e empreiteiros
- Fluxo de caixa e projeções

## Implementation Rules
1. Add schema changes via SQLite/MySQL-compatible migrations in `kore-api/app/migrations/`, then run `php kore-api/kore.php migrate` and `php kore-api/kore.php make:models`.
2. Build all views strictly with `UI.*` and `LeanAppRenderer` (zero raw HTML in JS), jQuery, `AppApi`, and Allman braces.
3. Keep `docs/` static demo (`docs/index.html` and `AppDemoStore`) in sync when adding new routes or endpoints.
