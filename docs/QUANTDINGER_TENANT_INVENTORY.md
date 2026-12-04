# QuantDinger tenancy T0：静态 schema inventory

> Read-only inventory of the local upstream source clone (`backend_api_python/migrations/init.sql` and `backend_api_python/migrations/*.sql`). It does not inspect the user's Mac database, runtime-created schemas outside these SQL files, or all Python-generated SQL. Treat this as the initial migration checklist, not as proof of runtime access safety.

## Scan summary

- Migration directory: `init.sql` plus 41 additional `.sql` migration/schema files (42 SQL files total; some additional files are not date-numbered).
- Unique `CREATE TABLE` names found across those SQL files: **107**.
- Tables with a direct `user_id` column: **67**.
- Tables with a direct `tenant_id` column: **0**.
- Tables with no direct `user_id`: **40**. Many are child/ledger/runtime tables and must inherit tenant scope through a validated parent chain or gain explicit tenant ownership.
- A static scan found **23** table definitions with `user_id DEFAULT 1`; this requires careful legacy ownership review before migration. Do not assume all historical rows belong to user 1 or silently expose them to a new organization.

## Tables without direct `user_id` (40)

### Identity, platform configuration, or shared catalog candidates

`qd_users`, `qd_billing_plans`, `qd_oauth_states`, `qd_verification_codes`, `qd_login_attempts`, `qd_script_templates`, `qd_market_assets`, `qd_fundamental_snapshots`, `qd_market_symbols`, `qd_market_sync_runs`, `qd_market_symbol_aliases`, `qd_advertisement_config`.

These are not all globally shareable by default: user credentials/verification are identity-scoped, billing plans may be platform catalogue while subscription state should become tenant-scoped, and some catalogs may contain licensed/private data.

### Parent-owned business/resource descendants — require tenant inheritance review

- Trading and runtime: `qd_grid_cells`, `qd_grid_resting_orders`, `qd_strategy_logs`, `qd_strategy_event_subscriptions`, `strategy_runtime_state`, `strategy_runtime_events`, `strategy_runtime_locks`, `qd_strategy_runtime_leases`, `qd_strategy_shard_leases`, `qd_grid_actor_state`, `qd_grid_actor_events`.
- Orders and execution ledger: `qd_portfolio_rebalance_orders`, `qd_live_order_binding_identifiers`, `qd_execution_fee_components`, `qd_execution_fee_projections`, `qd_execution_owner_projections`, `qd_execution_stream_health`, `qd_exchange_order_pnl`, `strategy_order_intents`, `strategy_order_fills`.
- Backtest/research: `qd_backtest_equity_points`.
- Universe/fundamental jobs: `qd_universe_members`, `qd_fundamental_sync_items`.
- Agent idempotency: `qd_agent_idempotency`.

For these tables, an ID such as `strategy_id`, `run_id`, `credential_id`, `plan_id`, `job_id`, or `agent_token_id` is not itself an authorization check. The query must resolve the owning tenant and verify it equals the authenticated tenant context, including nested joins and worker execution.

### Platform / worker coordination (must not accidentally become customer-readable)

`qd_event_inbox`, `qd_process_leases`, `qd_worker_heartbeats`.

These are operational infrastructure data. Tenant-facing APIs should not expose them; logs/metrics must avoid leaking cross-tenant identifiers or secrets.

### Marketplace / ownership rule still required

`qd_indicator_purchases` has buyer/seller identity fields rather than `user_id`; determine whether ownership/catalog is platform-global, seller-owned, or tenant-owned and how purchases/usage rights behave when a seller belongs to multiple organizations.

## `user_id DEFAULT 1` definitions flagged for migration review (23)

`qd_factor_research_runs`, `qd_strategy_funding_fees`, `qd_live_order_bindings`, `qd_execution_events`, `qd_position_reservations`, `qd_strategies_trading`, `qd_strategy_positions`, `qd_strategy_trades`, `qd_strategy_review_reports`, `qd_account_positions`, `pending_orders`, `qd_strategy_notifications`, `qd_indicator_signal_alerts`, `qd_indicator_codes`, `qd_watchlist`, `qd_analysis_tasks`, `qd_backtest_runs`, `qd_backtest_trades`, `qd_exchange_credentials`, `qd_manual_positions`, `qd_position_alerts`, `qd_position_monitors`, `strategy_runs`.

The default may support legacy/self-hosted behavior, fixtures, or bootstrap rows. Before making `tenant_id NOT NULL`, inspect live row counts, user IDs, parent/child references, and application code paths; create an explicit, auditable mapping or quarantine uncertain rows. Never map every `user_id=1` row into the first new organization without proving ownership.

## Backend integration points found

- Authentication is centralized in `app/utils/auth.py::login_required`; it sets `g.user`, `g.user_id`, and `g.user_role`. No tenant context is currently attached there or by a separate tenant middleware.
- `admin_required` checks the platform-level `g.user_role`; organization roles must be separate so membership `admin` cannot become platform admin.
- Static Python-source grep found **54** occurrences of `user_id or 1` / equivalent fallback patterns across **30** files. Examples occur in quick-trade, exchange credential resolution, backtest job payloads, execution streams, grid runners, and live trading. These defaults are unsafe as implicit tenant authority; async payloads need explicit actor/tenant identity and missing scope must fail closed.
- Current business code contains many inline SQL queries, so a context object alone is insufficient: repository/service queries and indirect child lookups must actually constrain tenant ownership.

## Follow-up before any production migration

1. Extend the inventory to DDL generated in Python and runtime SQL, including app routes, Celery/Kafka workers, websocket handlers, webhooks, and scheduled jobs.
2. For every table, record classification (`platform-global`, `user-private`, `tenant-owned`, `tenant-descendant`, `secret`, `ledger`) plus owner resolution path.
3. Identify existing foreign keys and add composite tenant consistency constraints where practical (for example, child `(tenant_id, strategy_id)` references parent `(tenant_id, id)`).
4. Remove/replace implicit `user_id=1` authority on tenant-owned paths; require explicit validated tenant context in request and worker execution.
5. Write baseline integration tests with two tenants and assert isolation for direct resources, descendants, exports, token scopes, websocket events, caches, and asynchronous jobs.
6. Snapshot and quantify live database rows before deciding backfill rules; test migration and rollback on a copy of the Mac deployment database.
