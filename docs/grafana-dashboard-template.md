# Grafana dashboard template (solo+AI apps)

Canonical **structure, content, and formatting** for public web apps cloned from Block Drop
(also proven on Netrunner). Product-specific hosts, probe job names, CloudFront `Name`
tags, and GitHub workflow file names are parameters — do not invent a different layout
per app.

Reference implementation (this repo):

- Generator: `infra/terraform/grafana/scripts/generate-env-dashboards.py`
- Published JSON: `infra/terraform/grafana/dashboards/netrunner-prod.json` and `netrunner-stg.json`
- Terraform: `grafana_folder` + `grafana_dashboard` `for_each` over those files (inject
  `cf_zone` / `gh_owner` / `gh_repo` textbox defaults from tfvars)
- Product overlay: `.cursor/rules/netrunner-observability.mdc` (`project=netrunner`;
  **site synthetics only** — no API probes)

Platform wiring (Infinity + GitHub **plugin** + CloudWatch DS `cloudwatch-platform`): [`7oas7er/platform`](https://github.com/7oas7er/platform) `shared-obs`. App root owns folder, dashboards, synthetics, optional CloudWatch scrape toggle, per-app GitHub DS only — see [ADR 0004](adr/0004-grafana-first-observability.md), [ADR 0007](adr/0007-shared-edge-and-obs-platform.md), and [ADR 0008](adr/0008-live-cloudwatch-datasource.md).

## Shape

| Item | Rule |
|------|------|
| Count | **Two** dashboards per app — Production and Staging — not one combined overview |
| Titles | `<Product> — Production` / `<Product> — Staging` |
| UIDs | `<slug>-prod` / `<slug>-stg` |
| Folder | One Grafana folder titled with the product name |
| Refresh | `1m` |
| Default time | `now-6h` → `now` (browser timezone) |
| Tags | `<slug>`, `prod`\|`stg`, `synthetics`, `observability`, `cloudflare`, `github` |
| Schema | Grafana schemaVersion **39** (match generator) |

Each dashboard is **environment-scoped**: panels filter to that env’s hostname, CloudFront
distribution `Name` tag, and synthetic probe jobs. Do not mix prod and stg series on one board.

## Variables (templating)

| Name | Type | Notes |
|------|------|--------|
| `datasource` | Prometheus | Grafana Cloud (synthetics / remaining Prom series) |
| `loki` | Loki | Synthetic check logs |
| `infinity` | Infinity | Default uid `infinity-cloudflare` (platform) |
| `github` | GitHub | Default uid `github-<slug>` (app DS) |
| `cf_zone` | textbox | Zone tag; Terraform injects from `cloudflare_zone_tag` |
| `cf_distribution_id` | textbox | CloudFront DistributionId for live CloudWatch panels; Terraform injects from AWS env remote state or `cloudfront_distribution_ids` |
| `gh_owner` / `gh_repo` | textbox (often hidden) | Terraform injects; used by CI panels + commit annotations |

CloudWatch panels hard-code datasource uid **`cloudwatch-platform`** (do not recreate that DS in the app).

## Locked viz decisions (inherit as-is)

Do not reopen these in new apps or “improve” overlays without superseding the cited PRs:

| Panel | Locked rule | Why / cite |
|-------|-------------|------------|
| **Traffic** | Plot **request rate (req/s)**, not raw Adaptive bucket counts. CF: `count / bucket_seconds` (`datetimeMinute` → `/60`, `datetimeHour` → `/3600`); year CloudWatch: `Requests` Sum / `PERIOD(m1)` via metric math on `cloudwatch-platform`. | Comparable y-axis across hour/day/month tiles. Locked in Block Drop [#143](https://github.com/7oas7er/block-drop/pull/143); year path updated in ADR 0008. |
| **Traffic** | **Prior-period timeshift stays parked** — no `timeCompare` / dual Infinity prior queries / `__previousPeriod` overlays. | Overlay attempts (Block Drop #144–#151) were reverted; stay on [#143](https://github.com/7oas7er/block-drop/pull/143) shape. |
| **Errors** | One CF Adaptive query per panel: `ratio { status4xx status5xx }` → columns as %; unit **`percentunit`** (0–1); **no** panel transforms. Year: CloudWatch `4xxErrorRate` / `5xxErrorRate` Average on `cloudwatch-platform` (already %). | Locked in Block Drop [#158](https://github.com/7oas7er/block-drop/pull/158); year path updated in ADR 0008. |
| **Errors** | **Forbid** separate total/4xx/5xx Infinity queries + `joinByField` + `calculateField`. | Join renames fields (`total A`, `4xx B`); by-name calc misses and `parseFloat("4xx…")` → flat ~400% clipped to 100%. See [#158](https://github.com/7oas7er/block-drop/pull/158). |

## Section order (top → bottom)

Keep this order and these row titles (env-specific hostnames/jobs inside panels):

1. **Traffic — request rate (req/s)** — five fixed windows (see locked table above).
2. **Errors — 4xx / 5xx (% of requests; CF Adaptive ≤30d; year = CloudWatch)** — see locked table above.
3. **Latency — CF edge TTFB + origin duration (Adaptive ≤30d; avg + P50/P95)**
4. **Synthetics — availability** — site uptime stats, success/latency charts, check logs. Netrunner: **site probes only** (no `/api/…` checks). Apps with APIs add critical API probes under the same row.
5. **Cloudflare — volume** — bandwidth, visits, status mix
6. **Cloudflare — cache & bots** — cache status, verified bots, countries
7. **Cloudflare — paths & firewall** — top paths; firewall **events table** (not aggregated groups)
8. **GitHub Actions CI** — deploy + terraform-plan workflow runs/usage (`deploy-netrunner.yml`, `terraform-plan.yml` here)

Annotation: **GitHub commits** on the GitHub DS (`owner`/`repository` from variables).

## Fixed time windows (traffic / errors / latency)

Metric tiles use **panel `timeFrom`**, not the dashboard picker alone — so hour/day/week/month/(year for traffic/errors) stay comparable.

| Window label | `timeFrom` | Source |
|--------------|------------|--------|
| Last hour | `now-1h` | Cloudflare Adaptive (`datetimeMinute`) |
| Last day | `now-1d` | Cloudflare Adaptive (`datetimeHour`) |
| Last week | `now-7d` | Cloudflare Adaptive (`datetimeHour`) |
| Last month | `now-29d` | Cloudflare Adaptive (`datetimeHour`) — Adaptive max span ≈ 30d; use **29d** so inclusive bounds stay under `maxDuration`; **no** `datetimeDay_ASC` |
| Last year | `now-365d` | Traffic/errors only: live CloudWatch DS `cloudwatch-platform` (AWS retains ~15 months). CloudFront: `us-east-1`, dimensions `DistributionId=${cf_distribution_id}` + `Region=Global`. **No** latency year tile. |

## Formatting / layout

- Grid width **24**. Traffic/errors/latency tiles: **h=4, w=8**, **3 per row** (traffic/errors five windows → two rows: 3+2; latency four Adaptive windows → 3+1).
- Timeseries: line width 2, light fill; request/error volume may use bars where the generator does.
- Legend list at bottom; multi tooltip.
- Synthetics uptime as **stat** panels; same tile size as metric windows where practical.
- Prefer env-scoped titles in synthetics (`prod site`, `stg site`).

## Cloudflare Adaptive constraints (do not “fix” by expanding queries)

- Query **`httpRequestsAdaptiveGroups`** for traffic/latency; **`firewallEventsAdaptive`** (table rows) for firewall — **never** `firewallEventsAdaptiveGroups` unless the zone entitles it (still unused in this template).
- Infinity GraphQL query must live in `url_options.body_graphql_query` (and/or `url_options.data`). A top-level `data` field is ignored → empty query → misleading JSONata errors.
- Fixed-window Infinity panels must use **`${__timeFrom:date:iso}` / `${__timeTo:date:iso}`** (Infinity backend macros). Do **not** use Grafana `${__from}` / `${__to}` — those follow the dashboard picker only, so panel `timeFrom` (hour/day/week/month) is ignored and longer tiles look empty.
- Filter by `clientRequestHTTPHost` for the env host; zone via `${cf_zone}`.
- Latency (Infinity-only): `avg` + quantiles P50/P95 for `edgeTimeToFirstByteMs` and `originResponseDurationMs` (Pro Website entitlements on `7oas7er.com`). No year tile — Adaptive max span ≈30d; do **not** add empty CloudWatch `OriginLatency`.
- Year-window traffic/errors: query shared live CloudWatch DS **`cloudwatch-platform`** (not Prometheus `aws_*` scrape series). CloudFront metrics: region `us-east-1`, dimensions `DistributionId` + `Region=Global`, account `877710816497`. Inject `${cf_distribution_id}` from AWS env remote state / `cloudfront_distribution_ids`.

## CloudWatch expectations

- **Panels** use platform DS `cloudwatch-platform` (on-demand `GetMetricData`). Do **not** recreate that DS in the app root.
- Year-window traffic/errors: CloudFront in `us-east-1` with `Region=Global`. Netrunner is static-site only — no Lambda metric tiles.
- No dedicated “CloudWatch section” on the dashboard — live queries feed traffic/errors year tiles only (alongside CF Adaptive for ≤29d). Latency is Infinity-only.
- **`enable_cloudwatch_scrape`** gates scrape jobs only (default unchanged); keep the Cloud Provider AWS account link managed for platform billing reuse. After panels are applied, set `enable_cloudwatch_scrape = false` in gitignored tfvars and apply to pause idle scrape cost ([ADR 0008](adr/0008-live-cloudwatch-datasource.md)).

## GitHub CI panels

- Targets put the workflow **file name** in `options.workflow` (not a top-level `workflow` field), or the plugin returns `workflow not found`.
- Cover at least the app’s **deploy** and **terraform-plan** workflows (`deploy-netrunner.yml` + `terraform-plan.yml` here).

## New app checklist

1. Copy/adapt `generate-env-dashboards.py` — replace product title, slug, hosts, probe job names, CloudFront `Name` tags, GitHub DS uid, workflow file names, `project=` label in PromQL (synthetics). Keep CloudWatch panels on uid `cloudwatch-platform`.
2. Emit `<slug>-prod.json` / `<slug>-stg.json`; wire `for_each` in `dashboard.tf` like this repo (inject `cf_zone` + `cf_distribution_id`).
3. Update product overlay rule (`*-observability.mdc`) with paths and whether API synthetics apply.
4. Apply app `infra/terraform/grafana/` after synthetics URLs exist; then pause scrape via `enable_cloudwatch_scrape = false` in gitignored tfvars when ready.
5. Do **not** recreate Infinity, the GitHub catalog plugin, or `cloudwatch-platform` in the app.

Anti-pattern: a single “overview” dashboard that mixes prod+stg or relies on the global time picker instead of fixed windows for the top metric rows.
