# TrustedSQL

TrustedSQL is a policy-grounded Text-to-SQL method.

## Project Layout

```text
configs/                    Runtime, provider, method, dataset, and GNN configuration
data/                       Model-development datasets
resources/                  Policy and runtime schema definitions
artifacts/                  Runtime model and compact-schema artifacts
src/                        Runtime, baselines, GNN, and evaluation
evaluation/                 Protocol, notebook, and evaluation entrypoint
tools/                      Preprocessing, validation, and maintenance utilities
tests/                      Runtime, GNN, and evaluation regression tests
```

## Evaluation Artifacts

The [TrustedSQL Zenodo release](https://doi.org/10.5281/zenodo.24738412) provides
the evaluation benchmark, PostgreSQL snapshot, and experimental results.

| Archive | Contents |
| --- | --- |
| `trustedsql-benchmark.zip` | 1,878 benchmark records in five JSON files |
| `trustedsql-database.zip` | PostgreSQL schema and seed data, with restore instructions and checksums in the manifest |
| `trustedsql-results.zip` | `result_all_3times.csv` and 27 run-level metrics JSON files under `run_metrics/` |

## Setup

Use Python 3.11 with the release dependency constraints.

```powershell
python -m pip install -c requirements-lock.txt -e ".[train,dev]"
python tools/preprocessing/fetch_text_encoder.py
```

Extract `trustedsql-benchmark.zip` and place the five JSON files directly in
`data/benchmark/v3/full/`, as listed in the [dataset profile](configs/datasets/v3_full.yaml).

Extract `trustedsql-database.zip`. From the extracted `trustedsql-database/`
directory, restore the snapshot into a fresh database with PostgreSQL 17.12.

```powershell
createdb -T template0 trustedsql_benchmark
psql -X -v ON_ERROR_STOP=1 --single-transaction -d trustedsql_benchmark -f benchmark_snapshot.sql
```

In the repository root, create `.env` using [`.env.example`](.env.example) as a
template. Set `TRUSTEDSQL_DATABASE_URL` to the restored database using a role with
read access to the benchmark tables, and configure credentials for the selected
LLM provider. Run the commands below from the repository root.

## Run

```powershell
python run_trustedsql.py run --run-id <run_id>
python evaluation/run_evaluation.py evaluate --run-id <run_id>
```

## Experiments

```powershell
python evaluation/run_experiment.py --experiment configs/experiments/ex1_main_full_results.yaml --phase all
python evaluation/run_experiment.py --experiment configs/experiments/ex2_baseline_comparison.yaml --phase all
python evaluation/run_experiment.py --experiment configs/experiments/ex3_ablation.yaml --phase all
```

## GNN

The model-development train/validation/internal-test corpus is under
`data/training/intent_gnn/v1/`.

```powershell
trustedsql-gnn prepare --run-id <gnn_run>
trustedsql-gnn train --run-id <gnn_run> --device cuda
trustedsql-gnn evaluate --run-id <gnn_run> --checkpoint <checkpoint>
```
