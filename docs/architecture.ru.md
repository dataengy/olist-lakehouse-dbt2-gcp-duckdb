[EN](architecture.md) | **RU**

# Архитектура: dbt2-gcp-duckdb

*План.* Страница показывает цель сетапа настолько, насколько она описана в его README. То,
чего README не называет, показано как открытое и решается [спецификацией 001](../specs/001-dbt2-gcp-duckdb-deployment/spec.ru.md).
Контекст системы и остальные сетапы: `docs/architecture/c4/README.md` в родительском проекте
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Подписи внутри схем оставлены английскими: это имена компонентов и команд.

## Путь данных

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> st[("Files on GCP<br/>storage open")]
    st --> dk["DuckDB<br/>host open"]
    dbt["dbt 2.0<br/>models of the shared core"] -->|"runs SQL in"| dk
    dk --> out[("Marts<br/>storage open")]
```

## C4, уровень 2 — контейнеры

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

## Развёртывание

DuckDB — библиотека, а не сервер: она работает внутри процесса, который запускает dbt. README не говорит, какой сервис GCP размещает этот процесс и где лежат файлы и результат, поэтому на схеме роли, а не сервисы.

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

## Отличия от локального ядра

| Возможность | Локальное ядро | Этот сетап |
|---|---|---|
| dbt | `dbt-core` ниже 2, вместе с ядром | dbt 2.0 |
| Движок | Spark и ClickHouse, сервисы в контейнерах | DuckDB внутри процесса dbt |
| Где работает | одна машина | GCP |
| Брокер, оркестрация, BI | Redpanda или Kafka, Airflow или Dagster, Metabase | не указано |
| Расходы | только сама машина | платные облачные ресурсы; сначала задаётся потолок |

## Открытые пункты

- Какой dbt имеется в виду. На 2026-12-25 у пакета `dbt-core` версия 2.0 есть только как release candidate, а документация dbt называет v2 с DuckDB общедоступной для командной строки (вопрос 16 родителя). Перепроверено 2027-01-01: `dbt` 2.0.20 (проприетарная лицензия) и `dbt-oss` 2.0.15 (Apache-2.0) вышли на PyPI как финальные; release candidate остался только под именем `dbt-core`.
- Собирается ли dbt-пакет ядра под dbt 2.0: ядро закрепляет `dbt-core` ниже 2 и проверено только там.
- Какой сервис GCP запускает задание и где лежат файлы и результат (вопрос 16 родителя).
- Чем этот сетап отличается от сетапа gcp для читателя, который их сравнивает (вопрос 16 родителя).
- Оркестрация, витрины, семантический слой и BI: README не называет ни одного.
- Регион и потолок расходов.

[EN](architecture.md) | **RU**
