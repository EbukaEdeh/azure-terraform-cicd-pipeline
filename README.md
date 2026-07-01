# Project 3 — CI/CD Pipeline (GitHub Actions)

**Build this one first.** It requires zero Azure access and is genuinely, fully live
the day you push it — GitHub Actions is free and unlimited (2,000+ min effectively
uncapped for standard runners) on a **public** repository, and GitHub Environments
with required-reviewer approval gates work on the free plan for public repos.

## What this proves to a hiring manager

Not "I can write a YAML file that runs `terraform apply`." It proves you understand
**change control**: nothing reaches an environment without passing static checks,
security scanning, and a human approval gate — the same discipline a real platform
team enforces. That's the actual Cloud Engineer skill being tested.

## Architecture

```mermaid
flowchart LR
    A[Push to feature branch] --> B[PR opened against main]
    B --> C[CI: fmt + validate + tflint + checkov/tfsec]
    C --> D[terraform plan -- posted as PR comment]
    D --> E{Branch protection}
    E -->|Required checks pass + 1 approval| F[Merge to main]
    F --> G[Environment: staging]
    G -->|auto| H[terraform apply -- staging]
    H --> I[Environment: production]
    I -->|Required reviewer approves| J[terraform apply -- production]
```

## Repo structure

GitHub repo name: **azure-terraform-cicd-pipeline**

```
azure-terraform-cicd-pipeline/
├── .github/
│   ├── workflows/
│   │   ├── pr-validate.yml       # runs on every PR
│   │   └── deploy.yml            # runs on merge to main
│   └── CODEOWNERS
├── infra/                        # symlink/copy of Project 1's Terraform, or submodule
├── docs/
│   └── pipeline-decisions.md     # why each gate exists
└── README.md
```

## Step 1 — Repo setup ($0)

1. Create a **public** GitHub repo (public is required for the free unlimited
   Actions minutes and free Environments protection rules).
2. Settings → Branches → add a protection rule on `main`:
   - Require a pull request before merging.
   - Require status checks to pass (you'll pick the CI job names once the workflow
     runs once).
   - Require conversation resolution before merging.
3. Settings → Environments → create `staging` and `production`.
   - On `production`, add yourself as a **required reviewer**. This is the
     "approval gate" the assignment asks for — GitHub will literally block the
     deploy job until you click Approve, and that approval is timestamped and
     visible in the Actions run, which is exactly what a screenshot/recording needs
     to show.

## Step 2 — PR validation workflow ($0, no Azure needed)

`.github/workflows/pr-validate.yml`:

```yaml
name: PR Validation

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  validate:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: infra
    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.9.0"

      - name: Terraform fmt check
        run: terraform fmt -check -recursive

      - name: Terraform init (no backend, no credentials needed)
        run: terraform init -backend=false

      - name: Terraform validate
        run: terraform validate

      - name: TFLint
        uses: terraform-linters/setup-tflint@v4
      - run: tflint --init && tflint

      - name: Checkov security scan
        uses: bridgecrewio/checkov-action@master
        with:
          directory: infra
          quiet: true

      - name: Terraform plan (mocked credentials — see note below)
        env:
          ARM_SUBSCRIPTION_ID: "00000000-0000-0000-0000-000000000000"
          ARM_TENANT_ID: "00000000-0000-0000-0000-000000000000"
          ARM_CLIENT_ID: "00000000-0000-0000-0000-000000000000"
          ARM_CLIENT_SECRET: "mock"
          ARM_SKIP_CREDENTIALS_VALIDATION: "true"
          ARM_SKIP_PROVIDER_REGISTRATION: "true"
        run: |
          terraform plan -out=tfplan || echo "plan requires real credentials once resources reference existing state — see README"
```

**Note on the mocked plan step:** whether `terraform plan` succeeds fully without a
real subscription depends on whether your Terraform code has any data sources (things
that read existing Azure state, e.g. looking up an existing resource group). A plan
that only *creates* new resources often gets further with fake credentials than one
with lookups. Don't fight this — the three steps that matter and **always** work with
zero Azure access are `fmt`, `validate`, `tflint`, and `checkov`/`tfsec`. Treat the
mocked plan as a bonus, and once you have real credentials (go-live day), this same
job becomes your real gate with a real `ARM_CLIENT_SECRET` GitHub secret.

## Step 3 — Deploy workflow with approval gate

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Apply to staging
        run: echo "terraform apply against staging — wire up real Azure creds on go-live day"

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production   # <- this line is what triggers the required-reviewer gate
    steps:
      - uses: actions/checkout@v4
      - name: Apply to production
        run: echo "terraform apply against production"
```

Right now the "apply" steps are placeholders (`echo`). That's fine and honest —
document it as "deploy steps are stubbed pending Azure account provisioning; the gate
mechanics (branch protection, required status checks, required reviewer approval) are
fully live and demonstrated in the Actions history." On go-live day, replace the
`echo` lines with real `terraform apply -input=false tfplan` and add
`ARM_CLIENT_SECRET` etc. as repo secrets.

## Step 4 — CODEOWNERS (optional but cheap to add)

```
# .github/CODEOWNERS
/infra/  @your-github-username
```

Shows you know ownership/review-routing exists as a concept even solo.

## Evidence to capture for the portfolio (no Azure needed for any of this)

- Screenshot of the branch protection rule settings page.
- Screenshot of a PR with the failed→fixed CI checks (deliberately break `terraform
  fmt` once, push, watch it fail, fix it, push again — this is a better story than a
  green run on the first try).
- Screenshot/recording of the production environment approval prompt and you clicking
  Approve.
- A short paragraph in the README titled "Why a manual gate on production and not
  staging" — this is the sentence that separates "copied a tutorial" from
  "understands change management."

## When you get Azure access (go-live day)

1. Add repo secrets: `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`,
   `ARM_TENANT_ID` (from an App Registration / Service Principal scoped to a single
   resource group with Contributor role — not subscription-wide).
2. Replace the `echo` lines in `deploy.yml` with real `terraform apply`.
3. Run the pipeline end to end once, capture the recording, then run
   `terraform destroy` (Project 1's README covers this) before the day ends.
4. Revoke/delete the service principal if you don't plan to reuse it immediately —
   cheap security hygiene that's worth one sentence in the README.

## What I'd do differently with a real budget/team

- Require 2 approving reviews on `production` instead of 1, and pull the reviewer
  from a different team than whoever authored the change — a solo required-reviewer
  gate proves the mechanism works, not real separation of duties.
- Add a required status check tying `main`'s branch protection directly to the
  `validate` job, rather than relying on the PR review step alone to catch a bad
  merge (this repo enables it as soon as the check has run once).
- Use OIDC federated credentials instead of a long-lived `ARM_CLIENT_SECRET` GitHub
  secret, removing a static credential from the pipeline entirely.
- Run `staging` and `production` as separate Terraform state files / workspaces
  instead of the same root module targeting different var files, so a bad staging
  apply structurally cannot touch production state.
- Add a scheduled `terraform plan` drift-detection workflow, so infrastructure
  changes made outside the pipeline (a manual portal click) get flagged instead of
  silently diverging from the repo.
