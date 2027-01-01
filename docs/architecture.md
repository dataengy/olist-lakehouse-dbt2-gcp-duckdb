**EN** | [RU](architecture.ru.md)

# Architecture: dbt2-gcp-duckdb

*Planned.* This page shows the target of the setup as far as its README states it. What the
README does not name is shown as open and is decided by [spec 001](../specs/001-dbt2-gcp-duckdb-deployment/spec.md).
The system context and the other setups: `docs/architecture/c4/README.md` in the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse).

## Data path

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> st[("Files on GCP<br/>storage open")]
    st --> dk["DuckDB<br/>host open"]
    dbt["dbt 2.0<br/>models of the shared core"] -->|"runs SQL in"| dk
    dk --> out[("Marts<br/>storage open")]
```

## C4 level 2 — containers

```mermaid
C4Container
    title dbt2-gcp-duckdb — containers (planned)
    Person(eng, "Engineer")
    System_Ext(src, "Olist dataset")
    System_Boundary(s, "dbt2-gcp-duckdb setup, GCP") {
        ContainerDb(st, "Source files", "storage open", "CSV files of the dataset")
        Container(job, "Build job", "dbt 2.0 with DuckDB inside", "Loads raw tables, builds the models")
        ContainerDb(out, "Result", "storage open", "Raw, core and mart tables")
    }
    Rel(eng, job, "Starts")
    Rel(eng, src, "Downloads")
    Rel(eng, st, "Uploads files")
    Rel(job, st, "Reads files")
    Rel(job, out, "Writes tables")
```

## Deployment

DuckDB is a library, not a server: it works inside the process that runs dbt. The README does not say which GCP service hosts that process or where the files and results live, so the view shows roles, not services.

```mermaid
C4Deployment
    title dbt2-gcp-duckdb — deployment (planned, services open)
    Deployment_Node(gcp, "Google Cloud", "project of the owner") {
        Deployment_Node(cmp, "Compute", "service open") {
            Container(job, "Build job", "dbt 2.0 with DuckDB", "Runs, writes the result, stops")
        }
        Deployment_Node(sto, "Storage", "service open") {
            ContainerDb(st, "Source files", "CSV", "Uploaded by the engineer")
            ContainerDb(out, "Result", "format open", "Raw, core and mart tables")
        }
    }
    Rel(job, st, "Reads")
    Rel(job, out, "Writes")
```

## Differences from the local core

| Capability | Local core | This setup |
|---|---|---|
| dbt | `dbt-core` below 2, with the core | dbt 2.0 |
| Engine | Spark and ClickHouse, services in containers | DuckDB inside the dbt process |
| Where it runs | one machine | GCP |
| Broker, orchestration, BI | Redpanda or Kafka, Airflow or Dagster, Metabase | not stated |
| Cost | the machine only | billed cloud resources; a ceiling is set first |

## Open points

- Which dbt is meant. On 2026-12-25 the `dbt-core` package has 2.0 only as a release candidate, while the dbt documentation lists v2 with DuckDB as generally available for the command line (parent question 16). Rechecked on 2027-01-01: `dbt` 2.0.20 (proprietary licence) and `dbt-oss` 2.0.15 (Apache-2.0) are final on PyPI; only the name `dbt-core` still has release candidates.
- Whether the dbt package of the core builds under dbt 2.0: the core pins `dbt-core` below 2 and is tested only there.
- Which GCP service runs the job, and where the files and the result live (parent question 16).
- How this setup differs from the gcp setup for a reader who compares them (parent question 16).
- Orchestration, serving, semantic layer and BI: the README names none.
- The region and the spending ceiling.

**EN** | [RU](architecture.ru.md)
