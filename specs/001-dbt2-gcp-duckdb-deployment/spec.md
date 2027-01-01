**EN** | [RU](spec.ru.md)

# 001 — dbt2-gcp-duckdb deployment

- Status: draft
- Created: 2026-12-25
- Owner: repository owner
- Related: [architecture](../../docs/architecture.md), [deployment runbook](../../docs/runbooks/deploy.md); milestone M3 of the parent's `docs/ROADMAP.md`

## Why

The README of this repository promises: "Standalone setup with dbt 2.0 and DuckDB on GCP."
Nothing is deployable yet. This spec defines what "deployed" means for this setup before any
technology detail is fixed, and collects what the README leaves open.

## Users and scenarios

### S1 — Deploy from a clean clone (P1)

As an engineer who cloned only this repository, I want one command that deploys the setup and
shows where everything is, so that I do not need the parent project.

Acceptance:
- Given a filled `.env` and access to the platform, when I run `make run`, then the setup is deployed and
  `scripts/run/index.html` opens with the service URLs.

### S2 — Same data, same answers (P1)

As an analyst, I want the datasets and metrics of this setup to match the local core, so that
setups can be compared.

Acceptance:
- Given the same source data, when the pipeline has run, then the served datasets pass the
  same data contracts as in the local core.
- The raw tables follow the contract of the shared core, and the models come from its dbt package
  (submodule `core/`, parent ADR-0009).

### S3 — Tear down and know the cost (P1)

As the owner, I want one command that removes the deployment, and the cost drivers written down before the first run.

## Requirements

- **FR-001** The setup deploys the stack named in its README.
- **FR-002** It runs when cloned alone: `make run` is the entry point and generates
  `scripts/run/index.html`.
- **FR-003** Settings come from `.env` without defaults; secrets never enter the repository.
- **FR-004** The served datasets are validated against the shared data contracts.
- **FR-005** One command tears the deployment down; cost drivers and a spending ceiling are documented before the first deployment.
- **FR-006** The infrastructure is described as code and can be created and destroyed repeatedly.
- **FR-007** The models of the shared core are built with dbt 2.0 without changes made only for this setup.

## Out of scope

- The shared core itself (data model, contracts, metric definitions): the repository [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core).
- Production concerns: high availability, backups, fine-grained access control.

## Open questions

- [NEEDS CLARIFICATION: Which package of dbt v2: `dbt`, with a proprietary licence and free to use, or `dbt-oss`, Apache-2.0. Both are final on PyPI on 2027-01-01; only the name `dbt-core` still has release candidates. Default: `dbt-oss` (parent question 16).]
- [NEEDS CLARIFICATION: Whether the dbt package of the core builds under dbt v2: *not verified*. The core caps `dbt-core` below 2 for its own tests only; that does not bind a consumer.]
- [NEEDS CLARIFICATION: Which GCP service runs the job, and where the files and the result live (parent question 16).]
- [NEEDS CLARIFICATION: How DuckDB reads the source files on GCP: directly from Cloud Storage, which needs an extension and credentials, or from a copy or a mount next to the job.]
- [NEEDS CLARIFICATION: What the run page links to: the job stops after the build, so there may be no service with a URL.]
- [NEEDS CLARIFICATION: How this setup differs from the gcp setup for a reader who compares them (parent question 16).]
- [NEEDS CLARIFICATION: Orchestration, serving, semantic layer and BI: the README names none.]
- [NEEDS CLARIFICATION: The region and the spending ceiling.]
- [NEEDS CLARIFICATION: Contracts of the served marts. FR-004 needs them; the core covers only the raw tables (parent question 17).]

## Done when

- [ ] From a clean clone, `make init`, `make doctor` and `make run` succeed.
- [ ] Every URL on the run page answers.
- [ ] The served datasets pass the shared data contracts.
- [ ] The teardown leaves nothing running; no cost driver shows a resource after it.
- [ ] The deployment runbook contains only commands that were run.

**EN** | [RU](spec.ru.md)
