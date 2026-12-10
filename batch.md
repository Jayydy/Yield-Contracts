# Yield-Contracts — Upstream Commit Batches

This document organizes the contents of **Yield-Contracts** (stripped of prior git commit history and git credentials) into logical commit batches for pushing to a new upstream branch.

---

## 0. Initialize Clean Repository & Upstream Branch

Ensure no prior `.git` history or local credentials exist, then initialize a fresh repository and create a new upstream branch:

```bash
# Confirm no .git directory or credential files remain
ls -la

# Initialize a fresh git repository on a new branch
git init -b main
git checkout -b feat/yield-contracts-initial

# Configure author locally (replace with your own identity)
git config user.name "<your-name>"
git config user.email "<your-email>"

# Add your new upstream remote
git remote add upstream <NEW_UPSTREAM_REPO_URL>
```

---

## Batch 1: Repository Root, Tooling & CI/CD

**Commit message:** `chore: add repository root config, documentation, and GitHub workflows`

**Contents:**
- `.gitignore`
- `Cargo.toml`
- `Cargo.lock`
- `clippy.toml`
- `README.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `THREAT_MODEL.md`
- `MIGRATIONS.md`
- `BENCHMARKS.md`
- `IMPLEMENTATION_SUMMARY.md`
- `PR_DESCRIPTION.md`
- `pr.md`
- `pr_message.md`
- `batch.md`
- `docs/` (`TROUBLESHOOTING.md`, `RELEASE_NOTES_TEMPLATE.md`, `REVIEW_CHECKLIST.md`)
- `.github/` (`ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `workflows/ci.yml`, `workflows/close-issues.yml`, `workflows/auto-merge.yml`)

```bash
git add .gitignore Cargo.toml Cargo.lock clippy.toml \
  README.md CONTRIBUTING.md SECURITY.md THREAT_MODEL.md \
  MIGRATIONS.md BENCHMARKS.md IMPLEMENTATION_SUMMARY.md \
  PR_DESCRIPTION.md pr.md pr_message.md batch.md \
  docs/ .github/
git commit -m "chore: add repository root config, documentation, and GitHub workflows"
```

---

## Batch 2: Soroban Smart Contracts

**Commit message:** `feat(contracts): add single_rwa_vault and vault_factory Soroban contracts`

**Contents:**
- `soroban-contracts/README.md`
- `soroban-contracts/Makefile`
- `soroban-contracts/contracts/single_rwa_vault/`
- `soroban-contracts/contracts/vault_factory/`

```bash
git add soroban-contracts/
git commit -m "feat(contracts): add single_rwa_vault and vault_factory Soroban contracts"
```

---

## Batch 3: TypeScript SDK & Workspace Packages

**Commit message:** `feat(sdk): add TypeScript SDK, backend-client, and validation packages`

**Contents:**
- `sdk/package.json`
- `sdk/package-lock.json`
- `sdk/.gitignore`
- `sdk/eslint.config.js`
- `sdk/tsconfig.json`
- `sdk/README.md`
- `sdk/src/`
- `sdk/packages/backend-client/`
- `sdk/packages/validation/`

```bash
git add sdk/
git commit -m "feat(sdk): add TypeScript SDK, backend-client, and validation packages"
```

---

## Batch 4: Backend API & Indexer

**Commit message:** `feat(backend): add Express API, event indexer, GraphQL, and tests`

**Contents:**
- `backend/package.json`
- `backend/package-lock.json`
- `backend/tsconfig.json`
- `backend/eslint.config.js`
- `backend/vitest.config.ts`
- `backend/Dockerfile`
- `backend/.dockerignore`
- `backend/docker-compose.yml`
- `backend/docker-compose.test.yml`
- `backend/.env.example`
- `backend/README.md`
- `backend/CHANGELOG.md`
- `backend/FULL_TEXT_SEARCH_IMPLEMENTATION.md`
- `backend/api/`
- `backend/docs/`
- `backend/dev/`
- `backend/load-tests/`
- `backend/src/`
- `backend/tests/`

```bash
git add backend/
git commit -m "feat(backend): add Express API, event indexer, GraphQL, and tests"
```

---

## Batch 5: Frontend Application & Deployment Scripts

**Commit message:** `feat(frontend,scripts): add React frontend app and deployment scripts`

**Contents:**
- `frontend/` (`package.json`, `package-lock.json`, `.gitignore`, `.env.example`, `index.html`, `vite.config.ts`, `tsconfig.json`, `vercel.json`, `README.md`, `DEPLOYMENT.md`, `src/`)
- `scripts/` (`deploy-demo.sh`, `deploy-testnet.sh`, `create-vault.sh`, `fund-vault.sh`)

```bash
git add frontend/ scripts/
git commit -m "feat(frontend,scripts): add React frontend app and deployment scripts"
```

---

## 6. Push to New Upstream Branch

Verify working tree is clean and push all batches to the new upstream branch:

```bash
git status
git log --oneline
git push -u upstream feat/yield-contracts-initial
```
