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
    dk --> out[("Raw, core, marts<br/>storage open")]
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

- Which package of dbt v2: `dbt`, with a proprietary licence and free to use, or `dbt-oss`, Apache-2.0. Both are final on PyPI on 2027-01-01; only the name `dbt-core` still has release candidates. Default: `dbt-oss` (parent question 16).
- Whether the dbt package of the core builds under dbt v2: *not verified*. The core caps `dbt-core` below 2 for its own tests only; that does not bind a consumer.
- Which GCP service runs the job, and where the files and the result live (parent question 16).
- How DuckDB reads the source files on GCP: directly from Cloud Storage, which needs an extension and credentials, or from a copy or a mount next to the job.
- What the run page links to: the job stops after the build, so there may be no service with a URL.
- How this setup differs from the gcp setup for a reader who compares them (parent question 16).
- Orchestration, serving, semantic layer and BI: the README names none.
- The region and the spending ceiling.

**EN** | [RU](architecture.ru.md)
