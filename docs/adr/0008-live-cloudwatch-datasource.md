# 0008 — Live CloudWatch panels via shared platform data source

- **Status:** accepted
- **Date:** 2026-12-10

## Context

Env dashboards queried CloudFront metrics as Prometheus `aws_*` series from a
per-app Grafana Cloud Provider scrape (`enable_cloudwatch_scrape`). That scrape
calls `GetMetricData` on a fixed interval even when nobody opens a dashboard and
dominates CloudWatch cost. Platform ADR
[`0004-shared-cloudwatch-datasource`](https://github.com/7oas7er/platform/blob/staging/docs/adr/0004-shared-cloudwatch-datasource.md)
adds a shared live CloudWatch data source (`cloudwatch-platform`) for on-demand
queries.

## Decision

1. Dashboard generator panels that need CloudWatch (year traffic/errors only)
   query UID **`cloudwatch-platform`** (AWS/CloudFront in `us-east-1`,
   dimensions `DistributionId` + `Region=Global`, account `877710816497`).
   Latency panels are Infinity/Cloudflare Adaptive only (no CloudWatch
   OriginLatency series).
2. Keep `enable_cloudwatch_scrape` **default true in code** until Frank sets
   `enable_cloudwatch_scrape = false` in gitignored grafana `terraform.tfvars`
   and applies this root after the dashboards are published.
3. Do **not** create a second CloudWatch data source in this app root.

## Consequences

- Idle GetMetricData cost can drop once the per-app scrape is paused.
- Synthetics / Infinity / GitHub panels stay on their existing data sources.
- Agents must regenerate dashboards via
  `infra/terraform/grafana/scripts/generate-env-dashboards.py` and must not
  reintroduce Prometheus `aws_cloudfront_*` panel queries.
