# dbt + DuckDB Data Pipeline

A training project for learning [dbt](https://www.getdbt.com/) using [DuckDB](https://duckdb.org/) as the data warehouse.

Created by **Ivars Getins**, based on the original course by **Luke Barousse**.

## Overview

This project explores a local dbt workflow: loading source data, transforming it with SQL models, testing data quality, and documenting the resulting data pipeline. DuckDB keeps the setup lightweight, so the project can run entirely on a local machine without external database infrastructure.

## Features

- dbt project structure and configuration
- SQL-based staging and transformation models
- Data quality tests
- Local analytics with DuckDB
- Reproducible, version-controlled pipeline setup

## Project structure

```text
.
├── analyses/       # Ad hoc analytical queries
├── macros/         # Reusable Jinja macros
├── models/         # Staging, intermediate, and mart models
├── seeds/          # Small CSV datasets loaded by dbt
├── snapshots/      # Slowly changing dimension snapshots
├── tests/          # Custom data tests
├── dbt_project.yml # dbt project configuration
└── README.md
```

Some directories may vary as the project develops.

## Prerequisites

- Python 3.10 or newer
- uv
- dbt with the DuckDB adapter
- Git

## Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd dbt-duckdb-pipeline
   ```

2. Create and activate a virtual environment with uv:

   ```bash
   uv venv

   # Windows
   .venv\Scripts\activate

   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   uv pip install dbt-duckdb
   ```

4. Configure dbt's DuckDB connection in `profiles.yml`.

## dbt profile example

```yaml
dbt_duckdb_pipeline:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: dev.duckdb
      threads: 4
```

The profile name must match the `profile:` value in `dbt_project.yml`.

## Common commands

```bash
# Verify the dbt installation and profile
 dbt debug

# Load CSV files from the seeds directory
dbt seed

# Run all models
dbt run

# Run source, model, seed, and snapshot tests
dbt test

# Build the complete project
dbt build

# Generate and serve documentation
dbt docs generate
dbt docs serve

# Run one model
dbt run --select <model-name>

# Run and test a model with downstream dependencies
dbt build --select <model-name>+
```

## Development workflow

1. Add or update raw data in `seeds/` or configure a source.
2. Create staging models to clean and standardize source fields.
3. Add intermediate models for reusable transformations.
4. Build marts for reporting and analytics.
5. Add dbt schema tests and custom tests.
6. Run `dbt build` and inspect failures.

## Learning goals

- Understand dbt project organization
- Separate staging, intermediate, and mart layers
- Use Jinja and dbt macros in SQL
- Configure sources and dependencies
- Apply generic and custom data tests
- Generate lineage and project documentation
- Build a reproducible local analytics workflow

## Testing

Run:

```bash
dbt test
```

Tests may include uniqueness, not-null constraints, accepted values, relationships, and project-specific validation rules.

## DuckDB

DuckDB data can be inspected with dbt, Python, or a SQL-capable client. For example:

```bash
python -c "import duckdb; print(duckdb.sql('SHOW TABLES').fetchall())"
```

## License

This is a personal training project. Add a license if you plan to distribute or reuse it publicly.

## Author

**Ivars Getins**