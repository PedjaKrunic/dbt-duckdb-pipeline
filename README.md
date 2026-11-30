# Automated Job Postings Pipeline (v1) - dbt + DuckDB

![dbt pipeline diagram](/img/dbt_pipeline.png)

A public dbt + DuckDB pipeline over ~692k real job postings, rebuilt and republished automatically on every push

- Models the raw postings into tested, documented insight marts
- Publishes the docs site and the finished warehouse - open to anyone, no credentials
- Runs itself on GitHub Actions: every push and every Monday

> **v1 of this pipeline** - everything free and local-friendly: DuckDB as the warehouse, GitHub as the scheduler. [v2](../project_2) rebuilds it production-grade on Databricks.

| What i Built | How i Implemented | Where to Look |
| --- | --- | --- |
| **dbt pipeline** | sources → cleaned model → insight marts | [`analytics/models/`](/analytics/models/) |
| **Data tests** | `unique` / `not null` on every mart grain | [`schema.yml`](/analytics/models/schema.yml) |
| **Hosted dbt docs** | lineage, descriptions, column tests | [Live docs site](https://pedjakrunic.github.io/dbt-duckdb-pipeline/) |
| **Public CI** | build + test + publish on every push | [Action workflow](https://github.com/PedjaKrunic/dbt-duckdb-pipeline/actions) |
| **Environments** | local `dev` vs CI `prod` targets | [`ci/profiles.yml`](/ci/profiles.yml) |
| **Published warehouse** | one `ATTACH`, queryable by anyone | 


## The dbt Pipeline

Raw postings flow through three dbt layers — declared sources → cleaned staging views → insight marts — with tests gating every build. The DAG below is the whole flow: