# github-actions-cicd

Production-grade GitHub Actions CI/CD pipeline for containerised Node.js application deployment to Azure App Service. Includes security scanning, multi-environment deployment with slot swap, and automatic rollback.

## Pipeline Overview

```
Push to develop/main
        │
        ▼
┌─────────────────┐
│ Lint & Security │  ESLint + Trivy FS scan + PSScriptAnalyzer
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Unit Tests    │  Jest with coverage report
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Build & Push    │  Docker build → ACR push → Trivy image scan
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
 develop     main
    │         │
    ▼         ▼
 Staging   Staging → Production (slot swap)
```

## Jobs

| Job | Trigger | Description |
|---|---|---|
| `lint-and-scan` | All pushes/PRs | ESLint, Trivy FS, PSScriptAnalyzer |
| `test` | After lint | Jest unit tests + coverage |
| `build` | After test | Docker build, ACR push, image scan |
| `deploy-staging` | develop branch | Deploy to staging slot |
| `deploy-production` | main branch | Slot swap to production + rollback on failure |

## Security Features

- Trivy filesystem scan (pre-build) — blocks on CRITICAL/HIGH CVEs
- Trivy image scan (post-build) — blocks on CRITICAL CVEs
- PSScriptAnalyzer — PowerShell script linting
- Layer caching — reduces build time and attack surface
- Environment protection rules — manual approval gate for production

## Required Secrets

| Secret | Description |
|---|---|
| `ACR_USERNAME` | Azure Container Registry username |
| `ACR_PASSWORD` | Azure Container Registry password |
| `AZURE_CREDENTIALS_STAGING` | Azure service principal JSON (staging) |
| `AZURE_CREDENTIALS_PROD` | Azure service principal JSON (production) |

## Setup

```bash
# Create Azure service principal for GitHub Actions
az ad sp create-for-rbac \
  --name "github-actions-myapp" \
  --role contributor \
  --scopes /subscriptions/<sub-id>/resourceGroups/myapp-prod-rg \
  --sdk-auth
```

Paste the JSON output as `AZURE_CREDENTIALS_PROD` in GitHub → Settings → Secrets.

## Author

Ali Lihic — [linkedin.com/in/ali-lihic](https://linkedin.com/in/ali-lihic)
