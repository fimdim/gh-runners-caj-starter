# GitHub Runners - Container App Jobs Starter

Starter repository for running ephemeral GitHub self-hosted runners on Azure Container Apps Jobs (CAJ), scaled by the KEDA `github-runner` scaler.

## High-Level Flow

1. A workflow builds and pushes a runner image to Azure Container Registry (ACR).
2. A second workflow provisions Azure Container Apps Environment + Job.
3. The job uses KEDA `github-runner` scaler metadata to watch GitHub queued jobs.
4. When a job is queued, CAJ starts a container.
5. Container entrypoint exchanges credentials for a short-lived registration token.
6. Runner registers with `--ephemeral`, executes one job, and exits.

## What This Repo Contains

- Three authentication variants for obtaining runner registration tokens:
	- Option 01: Personal Access Token (PAT)
	- Option 02: GitHub App token (minted during workflow run)
	- Option 03: GitHub App PEM (JWT generated inside container)
- Per-variant container image definitions under `runner/`
- Per-variant GitHub Actions workflows under `.github/workflows/`

## Folder Map

- `runner/pat/`
	- PAT-based token exchange in `entrypoint.sh`
- `runner/ghapp-token/`
	- GitHub App installation token passed from workflow in `entrypoint.sh`
- `runner/ghapp-pem/`
	- JWT + installation token generated in `entrypoint.sh` from PEM
- `.github/workflows/`
	- 3 workflows per auth option:
		- `01`: build/push image
		- `02`: provision runner infra
		- `03`: test runner label

## Quick Start

1. Pick one variant: `pat`, `ghapp-token`, or `ghapp-pem`.
2. Set required repository secrets (Azure + GitHub auth).
3. Run workflows in order:
	 - `*-01-prepare-runner-image`
	 - `*-02-provision-runner`
	 - `*-03-test-runner`

## Workflow Sets

- PAT:
	- `.github/workflows/pat-01-prepare-runner-image.yml`
	- `.github/workflows/pat-02-provision-runner.yml`
	- `.github/workflows/pat-03-test-runner.yml`
- GitHub App token:
	- `.github/workflows/ghapp-token-01-prepare-runner-image.yml`
	- `.github/workflows/ghapp-token-02-provision-runner.yml`
	- `.github/workflows/ghapp-token-03-test-runner.yml`
- GitHub App PEM:
	- `.github/workflows/ghapp-pem-01-prepare-runner-image.yml`
	- `.github/workflows/ghapp-pem-02-provision-runner.yml`
	- `.github/workflows/ghapp-pem-03-test-runner.yml`

## Auth Variants Compared

| Variant | Secret in CAJ | Token Source | Runner Label |
|---|---|---|---|
| PAT | `GH_PAT` | PAT calls registration-token API | `runner-pat` |
| GitHub App token | `GH_APP_TOKEN` | token created in workflow by `actions/create-github-app-token` | `runner-ghapp-token` |
| GitHub App PEM | `GH_APP_PEM` + app metadata | container builds JWT, gets installation token, then registration token | `runner-ghapp-pem` |

## Workflow Naming Pattern

Every variant follows:

- `*-01-prepare-runner-image.yml`
	- Creates resource group + ACR
	- Builds and pushes variant image
- `*-02-provision-runner.yml`
	- Creates Log Analytics Workspace
	- Creates Container Apps Environment
	- Creates Container Apps Job with KEDA GitHub scaler
- `*-03-test-runner.yml`
	- Runs a tiny workflow on `runs-on: [self-hosted, <label>]`

Run them in that order.

## Key Runtime Settings

In `az containerapp job create`:

- `--trigger-type Event`
- `--max-executions 10`
- `--polling-interval 30`
- `--scale-rule-type github-runner`
- `targetWorkflowQueueLength=1`
- label in scale metadata must match the label used in runner `config.sh`

If labels do not match, jobs can queue indefinitely.

## Required Secrets

Azure (all variants):

- `AZ_CLIENT_ID`
- `AZ_TENANT_ID`
- `AZ_SUBSCRIPTION_ID`

Variant-specific:

- PAT:
	- `GH_PAT`
- GitHub App token:
	- `GH_APP_ID`
	- `GH_APP_PRIVATE_KEY`
 	- `GH_APP_TOKEN` (runtime secret/env var generated during workflow execution)
- GitHub App PEM:
	- `GH_APP_ID`
	- `GH_APP_INSTALL_ID`
	- `GH_APP_PRIVATE_KEY`

Notes:

- For the GitHub App token variant, `GH_APP_TOKEN` is not expected as a static repository secret. It is minted in `ghapp-token-02-provision-runner.yml` by `actions/create-github-app-token@v2` and then passed into the Container App Job secret/env.

## Troubleshooting Tips

- Registration token fetch fails:
	- verify token/API URL permissions and organization/repo names
- Job scales but runner does not pick jobs:
	- verify label parity between scaler metadata, `config.sh --labels`, and `runs-on`
- Azure auth fails in workflows:
	- check OIDC federated credential setup for `azure/login`
- Container starts then exits quickly:
	- inspect CAJ execution logs for token exchange or `config.sh` failures

## GitHub App Permissions

Repository permissions:

- Actions - Read-only
- Administration - Read & Write
- Metadata - Read-only

Organization permissions:

- Actions - Read-only
- Metadata - Read-only
- Self-hosted Runners - Read & write

## Resources

- [KEDA - Github Runner Scaler](https://keda.sh/docs/scalers/github-runner)
- [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [About creating GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)
