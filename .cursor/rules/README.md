# Cursor rules — platform vs product

Rules split so this repo can be cloned as a **solo + AI** template without fighting product-specific names forever.

**Naming note:** Cursor `app-*` rules are the **in-repo app pattern**. The **GitHub platform repository** [`7oas7er/platform`](https://github.com/7oas7er/platform) holds shared-edge + shared-obs. Do not conflate the two. Architecture: [`docs/architecture.md`](../../docs/architecture.md).

| Kind | Prefix | Role |
|------|--------|------|
| **App pattern** | `app-*` | Public web app in **one AWS account**, DNS-only Cloudflare in-app, Grafana-first, Terraform SoT; depends on `7oas7er/platform` for zone rulesets + shared Infinity/plugin |
| **Product** | `netrunner-*` | This catalog app (static `netrunner/`, domains, naming) |

When cloning for a new app: keep `app-*`, replace or delete `netrunner-*`, wire hosts into platform `shared-edge`, keep the cost-guardrail pointer (SoT: platform [`docs/cost-guardrail.md`](https://github.com/7oas7er/platform/blob/main/docs/cost-guardrail.md)), and follow Block Drop’s `new-app-from-template` skill.

When **gap-analyzing or migrating** an existing repo toward this pattern: `.cursor/skills/gap-against-app-template/` (also in personal Agent Store).

## Files

| Rule | Scope |
|------|--------|
| `app-core.mdc` | always — hosting, envs, secrets, Cloudflare-only, agents; GitHub security floor **public vs private** scanner fork (`docs/github-branch-protection.md`; private clones: Block Drop `docs/private-repo-github-floor.md`) |
| `app-aws-regions.mdc` | always — `eu-north-1` default |
| `app-observability.mdc` | always — Grafana pattern (dual-env dashboards: [`docs/grafana-dashboard-template.md`](../../docs/grafana-dashboard-template.md)) |
| `app-terraform.mdc` | `infra/terraform/**` — roots, state, CI plan |
| `app-deploy.mdc` | `.github/workflows/**` — OIDC deploy / promote; Action SHA pins |
| `netrunner-core.mdc` | always — product + pointers to platform |
| `netrunner-frontend.mdc` | `netrunner/**` |
| `netrunner-terraform.mdc` | `infra/terraform/**` — naming, domains |
| `netrunner-deploy.mdc` | `.github/workflows/**` — this app’s workflow |
| `netrunner-observability.mdc` | always — this app’s labels / dashboard path |
