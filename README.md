# 🔀 Azure DevOps Gitflow CI/CD

> Multi-stage Azure Pipelines following Gitflow — `feature/* → develop → release/* → main` — promoting one build artifact through **Dev → QA → Prod**, with manual approval before Prod.

![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

## ⭐ Based on NextOps
This pipeline pattern is based on my **[NextOps Dashboard](https://github.com/Maahesh24/nextops-dashboard)** project (Next.js, Docker, Azure Container Apps, GitHub Actions). This repo extracts the Azure DevOps + Gitflow delivery model so it can be reused for other apps.

## 🗺️ Branch & Stage Flow
```mermaid
flowchart LR
    F[feature/*] -->|PR + CI| D[develop]
    D -->|auto deploy| DEV[Dev environment]
    D --> R[release/*]
    R -->|auto deploy| QA[QA environment]
    R --> M[main]
    M -->|approval gate| PROD[Prod environment]
    H[hotfix/*] --> M
```

| Branch | Trigger | Stage | Approval |
|---|---|---|---|
| `feature/*` | PR to develop | Build + test (CI) | PR review |
| `develop` | merge | Deploy Dev | automatic |
| `release/*` | merge / push | Deploy QA | automatic |
| `main` | merge from release | Deploy Prod | **manual approval** |

## 🛠️ Tech Stack
Azure DevOps Pipelines (YAML) · Gitflow branching · Azure environments with approvals/checks · Docker image artifact promoted across stages · Variable groups / service connections (no secrets in YAML)

## ✨ Features
- **Build once, deploy many** — same artifact/image tag promoted Dev → QA → Prod
- Branch-based stage conditions (`eq(variables['Build.SourceBranch'], ...)`)
- Prod environment approval gate in Azure DevOps (Pipelines → Environments → Approvals)
- PR validation build for `feature/*` before merging to `develop`
- Parameterised image tag using `$(Build.BuildId)` for traceability

## 📁 Structure
```text
azure-pipelines.yml   # Build + Dev/QA/Prod stages
docs/gitflow.md       # Branching rules and release checklist
```

## ▶️ How to Run
1. In Azure DevOps, create a pipeline from this YAML (`azure-pipelines.yml`).
2. Create environments **dev**, **qa**, **prod**; add an **Approval** check on `prod`.
3. Create a Docker registry / Azure service connection and set pipeline variables (names only in YAML — secrets stay in Azure DevOps).
4. Push `develop` → Dev deploy; create `release/1.0` → QA; merge to `main` → approve Prod.

> ⚠️ Portfolio / template project — connect it to your own Azure DevOps org and Azure subscription.

## 🎯 Interview Talking Points
- Gitflow vs trunk-based development; when each fits release cadence
- Artifact promotion vs rebuilding per environment
- Environment approvals, branch policies and PR required reviewers
- Rollback by redeploying a previous BuildId / image tag

## 👤 Author
**Mahesh Potdar** — Azure DevOps Engineer · [GitHub](https://github.com/Maahesh24) · [NextOps](https://github.com/Maahesh24/nextops-dashboard)
