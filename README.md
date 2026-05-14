# github-actions-cicd

Six reusable GitHub Actions workflows: test matrix, lint, security scan, deploy-staging, promote-prod, and rollback. All deploy paths use OIDC instead of static AWS keys. Consumer repos call them in four lines.

I built this after watching every repo evolve its own `ci.yml`. They drift. One forgets the security scan. Another has a hardcoded access key in a job env. The standardisation problem fixes itself if the workflows live in one place and every repo just calls them.

## The workflows

| File                  | What it does                                                       |
| --------------------- | ------------------------------------------------------------------ |
| `test-matrix.yml`     | Node 18 / 20 / 22 × OS matrix, npm cache, test summary in PR.      |
| `lint.yml`            | ESLint, Prettier, actionlint, markdownlint.                        |
| `security-scan.yml`   | Trivy on image + npm audit. Trivy fails on CRITICAL.               |
| `deploy-staging.yml`  | Build image, OIDC-assume role, push to ECR, deploy to ECS.         |
| `promote-prod.yml`    | Same image SHA from staging, with a manual approval gate.          |
| `rollback.yml`        | Redeploy a previous SHA. Smoke test. Done in 30 seconds.           |

## Using them

In your consumer repo's `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  pull_request:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  test:
    uses: Kubes1598/github-actions-cicd/.github/workflows/test-matrix.yml@v1
    with:
      node-versions: '["18", "20", "22"]'

  lint:
    uses: Kubes1598/github-actions-cicd/.github/workflows/lint.yml@v1

  security:
    uses: Kubes1598/github-actions-cicd/.github/workflows/security-scan.yml@v1
    with:
      image: ${{ github.repository }}:${{ github.sha }}
```

## OIDC, not static keys

The deploy workflows assume an AWS role via `aws-actions/configure-aws-credentials@v4`. The consumer repo declares the role ARN. No AWS access keys ever live in a repo. This means:

- Nothing to rotate.
- Audit log shows the exact workflow run that did each deploy.
- A compromised personal access token can't trigger a prod deploy without a matching IAM trust policy.

You should be doing this everywhere by now. The migration cost is one IAM resource and a few config lines.

## Versioning

I tag releases (`v1`, `v1.2.0`). Consumer repos pin to `@v1` to get patches automatically while staying protected against breaking changes. Breaking changes ship as `v2` with a migration note.

## Companion

- The IAM and Workload Identity setup this consumes: [terraform-gcp-baseline](https://github.com/Kubes1598/terraform-gcp-baseline) (GCP equivalent).
- Portfolio case study: [ajimati-portfolio](https://github.com/Kubes1598/ajimati-portfolio).

## License

MIT. See [LICENSE](./LICENSE).
