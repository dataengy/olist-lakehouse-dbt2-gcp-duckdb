**EN** | [RU](README.ru.md)

# Olist Lakehouse: dbt2-gcp-duckdb

Standalone setup with dbt 2.0 and DuckDB on GCP.

This is a standalone setup repository: it must run when cloned alone, with its own `make run`
entry point and a generated `scripts/run/index.html`. It is also attached to the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse) as the git submodule `setups/dbt2-gcp-duckdb`.

**Status:** foundation. The repository holds a draft specification, an architecture page and a
deployment runbook stub; nothing is deployable yet. Everything marked *planned* describes the target.

## Stack

From the first paragraph above; "open" where it is silent and a specification has to decide.

| Capability | Technology |
|---|---|
| Transformation | dbt 2.0 |
| Processing | DuckDB; where it runs is open |
| Platform | GCP; the services are open |
| Storage | open: the README is silent |
| Orchestration | open: the README is silent |
| Serving, semantic layer, BI | open: the README is silent |

## Documents

| File | What it is |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Data path, C4 containers and deployment view |
| [docs/runbooks/deploy.md](docs/runbooks/deploy.md) | Deployment procedure: a stub, not verified |
| [specs/001-dbt2-gcp-duckdb-deployment/spec.md](specs/001-dbt2-gcp-duckdb-deployment/spec.md) | Draft specification of this setup |

## How work proceeds

Spec-Driven Development by the rules of the parent project: `specs/README.md`,
`specs/constitution.md` and `.ai/AGENTS.md` in [olist-lakehouse](https://github.com/dataengy/olist-lakehouse). The owner approves a
specification before any code or infrastructure is written. Documents are written in English
with a Russian twin `<name>.ru.md`.

## Repositories and relations

```mermaid
graph TD
  parent["olist-lakehouse"] -->|submodule setups/dbt2-gcp-duckdb| setup["olist-lakehouse-dbt2-gcp-duckdb"]
  setup -->|planned submodule core/| core["olist-lakehouse-core"]
```

| Repository | Owner | Relation type | How attached | Pin |
|---|---|---|---|---|
| [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) | dataengy | parent | this repository is its submodule `setups/dbt2-gcp-duckdb` | gitlink commit in the parent |
| [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core) | dataengy | shared core, submodule | planned at `core/`, with the first code | planned gitlink commit |

The setup never needs the parent to run. Why: ADR-0001 and ADR-0009 in the parent's `docs/adr/`.

**EN** | [RU](README.ru.md)
