# SDIP analytics stack: additions on top of #6348

Nothing here changes what deploys by default.

## 1. Analytics PostgreSQL (optional, DevOps action)

A PostgreSQL database for SDIP analytics tables, inside the cluster so SDIP
developers can load **synthetic** data through `kubectl port-forward` (the
Azure server cannot be port-forwarded).

1. On `backbone-3-0` PostgreSQL 18, run once as admin:
   `psql -v rw_pw='<pw>' -v ro_pw='<pw>' -f docs/sdip/postgres-accounts.sql`
   (database `sdip_analytics`; roles `sdip_analytics_rw`, owner, and `sdip_analytics_ro`, read-only).
2. Add `sdipPgPassword` (the `sdip_analytics_ro` password) under
   `cluster-configs.secrets.sdip-analytics-stack` in `unified-sdip-dev-secrets.yaml`.
3. Set `sdip-trino.postgres.enabled: true` in `unified-sdip-dev.yaml`.
   Trino then gains a read-only `sdip_pg` catalog.

## 2. Service addresses

`egov-service-host` gains `sdip-trino` (HTTPS 8443), `sdip-analytics` and
`sdip-clickhouse`, so SDIP services can look them up like other dependencies.

## 3. Loading data from laptops

With the read-only cluster role, SDIP developers port-forward
`svc/sdip-clickhouse` 8123/9000, `svc/sdip-sqlserver` 1433, `svc/sdip-oracle` 1521,
`svc/sdip-trino` 8443 and `svc/postgresql-18-rw` (backbone-3-0) 5432, and load
with the write accounts (ClickHouse `default`, SQL Server `sa`, Oracle `sdip`,
`sdip_analytics_rw`). Synthetic data only.
