# Why each gate exists

## Branch protection + required status checks on `main`
Nothing reaches `main` without a PR, passing CI, and conversation resolution. This
is the baseline "no direct pushes" discipline any team enforces once more than one
person touches infrastructure code — including a team of one, since it stops a
rushed local change from skipping review.

## Static checks before plan (`fmt`, `validate`, `tflint`, `checkov`)
These catch the cheap mistakes — formatting drift, invalid syntax, bad naming,
overly permissive security rules — before spending any time or credentials on a
plan. Ordering matters: fail fast on free checks before the more expensive ones.

## Mocked `terraform plan` in CI
`ARM_SKIP_CREDENTIALS_VALIDATION` and `ARM_SKIP_PROVIDER_REGISTRATION` let a plan
run without a real subscription. This repo's Terraform only *creates* resources
(no data sources reading existing Azure state), so the plan step gets meaningfully
far even with fake credentials. It's treated as a bonus signal, not a hard gate —
the four steps that always work with zero Azure access are `fmt`, `validate`,
`tflint`, and `checkov`. Once real credentials exist (go-live day), this same job
becomes the real gate with a real `ARM_CLIENT_SECRET` secret.

## Why a manual approval gate on production and not staging
Staging exists to catch integration issues automatically and cheaply — blocking it
on a human just slows down feedback without adding safety, since a bad staging
apply is cheap to fix. Production is where a mistake is expensive and often
customer-visible, so a human explicitly reviewing the plan output and clicking
Approve is the last line of defense before an irreversible or costly change. This
mirrors how real platform teams gate environments: fast/automatic for low-risk
environments, deliberate/manual for high-risk ones — the point isn't distrust of
the pipeline, it's matching the review effort to the blast radius.

## Deploy steps are currently stubbed (`echo`)
No Azure subscription is provisioned yet. The gate mechanics — branch protection,
required status checks, required reviewer approval on the `production`
environment — are fully live and demonstrated in the Actions history today. On
go-live day the `echo` lines in `deploy.yml` are replaced with
`terraform apply -input=false tfplan`, and `ARM_CLIENT_ID` / `ARM_CLIENT_SECRET` /
`ARM_SUBSCRIPTION_ID` / `ARM_TENANT_ID` are added as repo secrets, scoped to a
single resource group via a dedicated service principal (not subscription-wide
Owner/Contributor).

## `infra/` is a copy of Project 1's Terraform, not a submodule
A git submodule is the "more correct" answer once both repos are live on GitHub,
but it adds setup friction for a reviewer just cloning this repo. A plain copy
keeps this repo self-contained and buildable standalone; the tradeoff is that
`infra/` must be manually re-synced from Project 1 when that Terraform changes.
Documented here so it reads as a deliberate choice, not an oversight.
