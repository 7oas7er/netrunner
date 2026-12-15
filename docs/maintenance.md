# Ongoing maintenance

Solo + AI cadence for this template. Automation discovers updates; you merge when green and apply Terraform locally.

## Automation (already on)

| Source | What | Target |
|--------|------|--------|
| [Dependabot](../.github/dependabot.yml) | GitHub Actions, `tests/` npm, **Terraform providers** (per root lockfile) | Weekly PRs → `staging` |
| CI | Tests, Checkov, npm audit (high+), CodeQL, terraform plan, Action SHA pin check | Gates merges ([`github-actions-pinning.md`](github-actions-pinning.md)) |
| Grafana | Synthetics + error views | Catches runtime/edge regressions |

CI **never** runs `terraform apply` ([ADR 0003](adr/0003-local-terraform-apply.md)).

## Weekly (~15–30 min)

```text
[ ] Open Dependabot PRs on staging — merge when CI is green
[ ] Clear or explicitly waive high/critical Dependabot / code-scanning alerts
[ ] Glance Grafana synthetics (stg + prod) and obvious error panels
```

One red Dependabot PR: fix or split; don’t batch-merge majors with unknowns.

## Monthly (~1 hour)

```text
[ ] Patch management — survey libs/frameworks/Terraform CLI+providers/AWS engines; prefer open Dependabot PRs
[ ] Documentation accuracy — README/AGENTS/architecture/ADRs/maintenance vs code+Settings reality
[ ] Terraform providers: review Dependabot PRs (or `terraform init -upgrade` per root),
    plan stg → apply stg → plan/apply prod when ready
[ ] Terraform CLI: if CI pin in terraform-plan.yml drifted from local, bump both;
    keep required_version floors in versions.tf coherent
[ ] AWS Project= tag audit (eu-north-1; us-east-1 for CloudFront/ACM/Billing)
[ ] IaC coverage gaps — inventory live AWS / Cloudflare / Grafana / GitHub vs
      Terraform (app + platform); report unmanaged / drift / waive; propose import
      or TF PRs (do not adopt unmanaged resources without Frank)
[ ] GitHub security floor API verify (docs/github-branch-protection.md)
[ ] pre-commit autoupdate (then commit the config change via a normal PR)
[ ] npm audit high+ clean where lockfiles exist (tests/, infra/lambda/)
[ ] Secrets: rotate only if leak / offboarding / vendor forced expiry (see SECURITY.md)
[ ] Stale GitHub branches — list remote heads merged into staging (or abandoned);
      propose delete only (never force-delete protected main/staging); wait for Frank
```

Roots with lockfiles: `infra/terraform/aws/bootstrap`, `aws/envs/stg`, `aws/envs/prod`, `cloudflare`, `grafana`.

## After any infra merge

```text
[ ] Local apply when the plan showed real changes
[ ] Custom domain still 200; raw CloudFront URL still 403 (origin-verify)
```

## Quarterly (optional)

- Terraform / Node / Playwright **major** upgrades when pain or support ends
- Re-read [template-readiness-backlog.md](template-readiness-backlog.md) P2.3 / P3 — only if needed
- Confirm branch ruleset + CodeQL advanced setup + secret scanning / Dependabot alerts still as documented (`docs/github-branch-protection.md` verify commands)

## What not to add by default

- Renovate alongside Dependabot
- CI apply for routine patches
- A second monitoring or SCA SaaS
