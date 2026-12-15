# Netrunner — Grafana Cloud observability

Observability for Netrunner lives in **Grafana Cloud Free** (synthetics, live CloudWatch panels, Cloudflare edge analytics via GraphQL, GitHub Actions). Cloudflare stays DNS/edge only — metrics are **pulled into** Grafana; do not add a second monitoring SaaS in Cloudflare.

**CloudWatch panels** query the shared live data source UID **`cloudwatch-platform`** (name `AWS CloudWatch`, owned by [`7oas7er/platform`](https://github.com/7oas7er/platform) `shared-obs` — platform ADR 0004). Do **not** recreate that DS here.

Per-app Cloud Provider **scrape** remains in code and defaults to on (`enable_cloudwatch_scrape = true`) so existing applies stay safe. After publishing the regenerated dashboards, set `enable_cloudwatch_scrape = false` in gitignored `terraform.tfvars` and apply this root to pause idle GetMetricData cost. Org RCP `ManagedAccountResourceControlPolicy` must exempt Grafana Labs account `008923505280` from the outside-org `sts:*` deny, or AssumeRole (scrape or shared DS) fails with `aws_authentication_error`.

## What this root manages

| Resource | Purpose |
|----------|---------|
| `shared-netrunner-grafana-cloudwatch-role` | IAM role Grafana Labs assumes for optional Cloud Provider scrape |
| `grafana_cloud_provider_aws_account` | Links the AWS account to the Grafana stack (when scrape enabled) |
| `grafana_cloud_provider_aws_cloudwatch_scrape_job` | Optional CloudFront scrape (`us-east-1`), 900s — static site, no Lambda |
| Synthetic HTTP checks | Prod/stg site (prod: ≤2 EU probes @ 15m; stg: 1 probe @ 30m) |
| Infinity data source | Cloudflare GraphQL edge traffic + firewall / rate-limit events (optional until token set) |
| GitHub data source | Actions workflow runs / usage for deploy + terraform-plan (optional until token set) |
| Folder + dashboards `Netrunner — Production` / `Netrunner — Staging` | Fixed-window traffic/errors/latency + synthetics + Cloudflare edge + GitHub CI |

Canonical dual-env shape / locked viz: [`docs/grafana-dashboard-template.md`](../../../docs/grafana-dashboard-template.md).

State key: `grafana/terraform.tfstate` in `shared-netrunner-terraform-state-bucket`.

## One-time Grafana setup

1. Create a [Grafana Cloud Free](https://grafana.com/products/cloud/) account and stack.
2. Create a Cloud access policy token with `stacks:read`, `stack-service-accounts:write` (for dashboards), `stack-plugins:read|write|delete` (to install the GitHub plugin), and `integration-management:read|write` for Cloud Provider (or a separate token). Infinity is pre-provisioned on Grafana Cloud — do not try to install it via Terraform (API returns 409).
3. In the stack: **Synthetics → Config** — create an SM access token (`sm_access_token`).
4. Copy `terraform.tfvars.example` → `terraform.tfvars` and fill values (never commit `terraform.tfvars`).
   - IAM trust External ID defaults to the stack `prometheus_user_id`. If account create fails with `aws_authentication_error` and CloudTrail shows no `AssumeRole`, copy the External ID from **Cloud Provider → AWS → Add account** into `grafana_aws_external_id`.
   - Cloud Provider API URL comes from the stack `cloud_provider_url` automatically (do not invent it from `region_slug`; they can differ).
   - Terraform creates a stack service account `netrunner-terraform` to publish the Netrunner Production and Staging dashboards.

### Cloudflare edge analytics (Free plan)

Infinity DS `infinity-cloudflare` is owned by
[`7oas7er/platform`](https://github.com/7oas7er/platform) `shared-obs` (shared Free
stack). This root only sets `cloudflare_zone_tag` for the dashboard zone variable.

Optional probe: `./scripts/probe-cloudflare-graphql.sh` or platform
`shared-obs/scripts/`.

### GitHub Actions CI

1. Create a fine-grained PAT for repo `7oas7er/netrunner` with **Actions: Read**,
   **Metadata: Read**, and **Contents: Read** if the plugin requires it.
2. Set `github_access_token` in `terraform.tfvars` (or export `TF_VAR_github_access_token`).
3. For CI Plan Grafana, also set Environment **`terraform`** secret `GRAFANA_GITHUB_TOKEN`
   to the same PAT (see [`../docs/terraform-plan-ci.md`](../docs/terraform-plan-ci.md)).
   Without it, every CI plan proposes destroying DS `github-netrunner`.
   (Actions forbids secret names starting with `GITHUB_`.)
4. The `grafana-github-datasource` **plugin** is installed by platform `shared-obs`.
   This root only creates DS `github-netrunner`.
5. Both env dashboards include GitHub panels for `deploy-netrunner.yml` and `terraform-plan.yml`.
   Panel targets must put the file name in `options.workflow` (not a top-level `workflow`
   field) — otherwise the plugin queries an empty name and returns `workflow not found`.

Without the GitHub token, synthetics + CloudWatch still apply; the GitHub DS is skipped.

## Dashboards

Two dashboards replace the old single overview:

| Dashboard | Host / CloudFront `Name` tag |
|-----------|------------------------------|
| Netrunner — Production | `netrunner.7oas7er.com` / `prod-netrunner-site-distribution` |
| Netrunner — Staging | `netrunner-stg.7oas7er.com` / `stg-netrunner-site-distribution` |

Top rows use **fixed relative ranges** (hour / day / week / month / year):

- **Traffic (req/s) / Errors (% of requests)** — Cloudflare GraphQL Adaptive for ≤29d windows (`${__timeFrom}`/`${__timeTo}` so panel `timeFrom` is honored); Errors = Cloudflare `ratio { status4xx status5xx }` (`count(4xx|5xx) / count` per bucket) in one query, unit `percentunit`, no panel transforms (`scripts/probe-cloudflare-graphql.sh` checks the field on the zone). **Year panels use live CloudWatch** via `cloudwatch-platform` (`AWS/CloudFront` Requests → `m1/PERIOD(m1)` req/s; `4xxErrorRate` / `5xxErrorRate` Average %; `us-east-1`, dimensions `DistributionId` + `Region=Global`; Adaptive max span ≈ 4w2d)
- **Latency** — Infinity-only Cloudflare Adaptive: Edge TTFB + origin response duration (avg + P50/P95) for hour/day/week/month. No year latency panel (Adaptive ≤30d; CloudWatch `OriginLatency` stays empty without additional CloudFront metrics)
- Month window is `now-29d` with hourly buckets (`datetimeDay_ASC` is not a valid Adaptive orderBy; `now-30d` can exceed Adaptive `maxDuration`)

Below that: synthetics (env-scoped); Cloudflare volume / cache & bots / paths & firewall; GitHub CI. No dedicated CloudWatch dashboard section — year traffic/errors hit `cloudwatch-platform` on demand.

Infinity GraphQL panels must put the query in `url_options.body_graphql_query` (or `url_options.data`). A top-level `data` field is ignored by the backend parser, so Cloudflare gets an empty query, returns `null`, and Infinity surfaces a misleading “JSONata / paths” frame error. Fixed-window Infinity panels must use `${__timeFrom:date:iso}` / `${__timeTo:date:iso}` — not Grafana `${__from}` / `${__to}`, which follow the dashboard picker only.

Regenerate JSON after layout edits:

```bash
python3 infra/terraform/grafana/scripts/generate-env-dashboards.py
```

Distribution IDs live in `scripts/generate-env-dashboards.py` (`ENVS[*].cf_distribution_id`). Update them if CloudFront distributions are replaced.

## Apply

```bash
cd infra/terraform/grafana
cp terraform.tfvars.example terraform.tfvars   # first time
terraform init
terraform plan
terraform apply
```

AWS profile: `7oas7er`. Tokens may also be supplied via `GRAFANA_*` env vars where the provider supports them.

## Notes

- After dashboards use `cloudwatch-platform`, set `enable_cloudwatch_scrape = false` in `terraform.tfvars` and apply to remove the Cloud Provider AWS account + scrape jobs without deleting the IAM role (idle GMD cost). Default in code stays `true` until that tfvars change.
- Set `enable_cloudflare_edge = false` to skip Cloudflare zoneTag dashboard wiring; `enable_github_ci = false` skips DS `github-netrunner`.
- Live CloudWatch panels: CloudFront only (`us-east-1`); other AWS namespaces would use `eu-north-1` (none on these dashboards — static site, no Lambda).
- Optional scrape keep-list (if left enabled): CloudFront Requests/5xxErrorRate/OriginLatency (dashboards no longer plot OriginLatency). No Lambda scrape.
- Metrics-only for now — no CloudWatch Logs shipping into Grafana.
