**EN** | [RU](deploy.ru.md)

# Runbook: deploying dbt2-gcp-duckdb

*Not verified: nothing is deployable yet.* This page fixes the shape of the procedure and what
must be known before the first deployment. A command appears here only after it was run.
Target picture: [architecture](../architecture.md). Requirements: [spec 001](../../specs/001-dbt2-gcp-duckdb-deployment/spec.md).

## Before the first deployment

- [ ] The specification is approved and its plan is written.
- [ ] The cost drivers below are reviewed and a spending ceiling is set.
- [ ] The teardown command exists and was tried on an empty deployment.

## Prerequisites (expected)

- A Google Cloud project with billing enabled.
- The `gcloud` command-line tool.
- The nine CSV files of the Olist dataset in a folder outside the repository.
- `make` and `just`.

## Configuration (planned)

`make init` creates `.env` from `.env.template`. Every key is required; there are no defaults.
Secrets stay outside the repository.

## Deploy (planned)

`make doctor` checks the prerequisites, `make run` deploys. The run generates and opens
`scripts/run/index.html` with the service URLs.

## Verify (planned)

Every URL on the run page answers; the served datasets pass the shared data contracts.

## Tear down (planned)

One command removes everything the deployment created. After it, none of the cost drivers below may show a running resource.

## Cost drivers

- Compute for the build job, while it runs.
- Storage for the source files and the result, while they exist.
- Traffic out of the region, if results are read elsewhere.

## Troubleshooting

Empty until the first deployment.

**EN** | [RU](deploy.ru.md)
