# Gitflow Rules

## Branches
- `main` — production-ready code only; protected, PR required
- `develop` — integration branch; deploys to Dev
- `feature/<name>` — from develop; PR back to develop with CI validation
- `release/<version>` — from develop; deploys to QA; bugfixes only
- `hotfix/<name>` — from main; merge to main and develop

## Release checklist
- [ ] QA sign-off on release branch
- [ ] Version/tag updated
- [ ] PR release -> main approved
- [ ] Prod environment approval granted in Azure DevOps
- [ ] Smoke test Prod; rollback tag noted
