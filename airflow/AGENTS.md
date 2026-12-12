# Airflow & Data Pipeline Guidelines (`airflow/AGENTS.md`)

Applies to Apache Airflow DAGs, Snowflake extraction SQL, pandas transforms, and PostgreSQL loading.

## Code Quality & Structure Standards
- **Separate I/O from pure transforms:** Keep DAG wiring, Snowflake queries, and Postgres loaders thin; place pandas cleaning/aggregation/validation rules in pure Python functions that can be unit-tested on frozen fixture DataFrames without a live Snowflake connection.
- **Fast DAG parsing:** Never run heavy Snowflake queries, large pandas loads, or network calls at top-level DAG import time (`DagBag` parse must stay fast and side-effect-free).
- **Idempotent weekly loads:** Re-running a weekly pipeline for the same period must be safe and must never corrupt frozen/signed-off historical versions.
- **Explicit schemas & validation:** Validate expected source columns, dtypes, and non-null keys before writing to PostgreSQL.

## Dynamic References to Protect During Dead-Code Cleanup
- Top-level `DAG` variables discovered implicitly by Airflow's `DagBag` scanner.
- `@dag` / `@task` decorated callables, custom operators/hooks, Jinja SQL templates/macros, and XCom keys.
- Connection IDs, Airflow Variables, and environment variables referenced in templates or OpenShift ConfigMaps.

## Required Verification Commands
```bash
pytest tests/airflow
ruff check airflow/
deptry airflow/
```
