[EN](README.md) | **RU**

# Olist Lakehouse: dbt2-gcp-duckdb

Самостоятельный сетап: dbt 2.0 и DuckDB в GCP.

Это самостоятельный репозиторий сетапа: он должен запускаться, будучи склонированным отдельно,
со своей точкой входа `make run` и сгенерированным `scripts/run/index.html`. Он же подключён к
родительскому проекту [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) как git-сабмодуль `setups/dbt2-gcp-duckdb`.

**Статус:** фундамент. В репозитории лежат черновик спецификации, страница архитектуры и
заготовка runbook развёртывания; развёртывать пока нечего. Всё, что помечено *план*, описывает цель.

## Стек

По первому абзацу выше; «открыто» там, где он молчит и решать должна спецификация.

| Возможность | Технология |
|---|---|
| Трансформации | dbt 2.0 |
| Обработка | DuckDB; где работает, не решено |
| Платформа | GCP; сервисы не выбраны |
| Хранилище | открыто: README об этом молчит |
| Оркестрация | открыто: README об этом молчит |
| Витрины, семантический слой, BI | открыто: README об этом молчит |

## Документы

| Файл | Что это |
|---|---|
| [docs/architecture.ru.md](docs/architecture.ru.md) | Путь данных, контейнеры C4 и схема развёртывания |
| [docs/runbooks/deploy.ru.md](docs/runbooks/deploy.ru.md) | Процедура развёртывания: заготовка, не проверено |
| [specs/001-dbt2-gcp-duckdb-deployment/spec.ru.md](specs/001-dbt2-gcp-duckdb-deployment/spec.ru.md) | Черновик спецификации этого сетапа |

## Как идёт работа

Spec-Driven Development по правилам родительского проекта: `specs/README.md`,
`specs/constitution.md` и `.ai/AGENTS.md` в [olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Владелец утверждает
спецификацию до того, как пишется код или инфраструктура. Документы пишутся на английском
с русским двойником `<name>.ru.md`.

## Репозитории и связи

```mermaid
graph TD
  parent["olist-lakehouse"] -->|submodule setups/dbt2-gcp-duckdb| setup["olist-lakehouse-dbt2-gcp-duckdb"]
  setup -->|planned submodule core/| core["olist-lakehouse-core"]
```

| Репозиторий | Владелец | Тип связи | Как подключён | Пин |
|---|---|---|---|---|
| [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) | dataengy | родитель | этот репозиторий — его сабмодуль `setups/dbt2-gcp-duckdb` | коммит gitlink в родителе |
| [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core) | dataengy | общее ядро, сабмодуль | планируется в `core/`, вместе с первым кодом | планируемый коммит gitlink |

Для запуска сетапу родитель не нужен. Почему: ADR-0001 и ADR-0009 в `docs/adr/` родителя.

[EN](README.md) | **RU**
