# Finance Notebook

Exploratory notebooks for a personal bank export (Dutch CSV format): making a
privacy-safe anonymised copy, comparing **pandas**, **Polars** and **PyArrow**
on small and large versions of the data, and loading it into **Apache Iceberg**.

## Requirements

- Python 3.12 or newer (tested on 3.15)
- Docker Desktop (or another Docker engine) with Compose v2 for the Iceberg notebook
- About 2 GB of free disk space if you generate the large benchmark files

## Setup

### With pip

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### With uv (optional)

```bash
uv sync --extra dev
source .venv/bin/activate
```

## Running the notebooks

```bash
jupyter lab
```

The notebooks live in `notebooks/files/`; the data and `pyproject.toml` stay at
the repository root. Each notebook starts by switching to the repository root,
so the relative data paths work from Jupyter's notebook directory.

Open the printed URL and make sure the kernel points at this environment
(`.venv`). If no kernel shows up, register it once:

```bash
python -m ipykernel install --user --name finance-notebook
```

## Notebooks

| Notebook | What it does |
| --- | --- |
| `notebooks/files/pandas-test.ipynb` | Loads `all_transactions.csv` with pandas, cleans amounts and dates, sorts by amount. |
| `notebooks/files/polars-test.ipynb` | Eager Polars version; expects `transactions.parquet` in the repo root and writes `transactions.parquet` / `transactions.json`. |
| `notebooks/files/polars-lazy-test.ipynb` | Lazy/streaming Polars version of the same pipeline. |
| `notebooks/files/big-data-test.ipynb` | Generates 1,000,000-row files in `bigdata/` and benchmarks eager vs lazy Polars and PyArrow, including peak memory. |
| `notebooks/files/anonymize-data.ipynb` | Streams every supported file and writes pseudonymised copies to `anonymized/`. Originals are never modified. |
| `notebooks/iceberg/iceberg-setup.ipynb` | Starts a local Iceberg REST catalog in Docker, generates 1,000,000 typed transactions and appends them in ten snapshots, partitioned by month. |
| `notebooks/iceberg/iceberg-performance.ipynb` | Benchmarks batch generation, query strategies (Polars, Arrow, pandas, PyIceberg pushdown), write strategies (append batching, partitioning, compression), and the app's two-month query on each partition layout. |

The Iceberg notebooks use `notebooks/iceberg/docker-compose.yml` to run the
catalog and show how to stop it again. `iceberg-performance.ipynb` expects the
table created by `iceberg-setup.ipynb`. New test variants can go in
`notebooks/iceberg/` alongside the file-based tests in `notebooks/files/`.

Suggested order:

1. `notebooks/files/pandas-test.ipynb` / `notebooks/files/polars-test.ipynb` for a first look at the data.
2. `notebooks/files/anonymize-data.ipynb` to create the shareable copies in `anonymized/`.
3. `notebooks/files/big-data-test.ipynb` for the large-file benchmarks (set `N_RECORDS` in its
   config cell first; the default takes a few minutes and a lot of disk).
4. `notebooks/iceberg/iceberg-setup.ipynb` to start a local Iceberg REST catalog
   and load the generated transactions into a partitioned table.
5. `notebooks/iceberg/iceberg-performance.ipynb` to compare generation, query
   and write strategies against that table.

`polars-test.ipynb` reads `transactions.parquet` from the repo root, which is not
committed. Either copy it from `anonymized/transactions.parquet` or uncomment the
`pl.read_csv(...)` line and comment out the parquet read. The same applies to
`polars-lazy-test.ipynb`.

## Data and generated files

| Path | Description |
| --- | --- |
| `all_transactions.csv` | Source export used by all notebooks. |
| `anonymized/` | Output of `anonymize-data.ipynb` (git-ignored). |
| `bigdata/` | Generated benchmark files, ~1.5 GB (git-ignored; recreate with `big-data-test.ipynb`). |
| `notebooks/iceberg/warehouse/` | Iceberg table data, ~34 MB at 1,000,000 rows (git-ignored; recreate with `iceberg-setup.ipynb`). |
| `notebooks/iceberg/catalog/` | SQLite catalog metadata for the local REST catalog (git-ignored). |
| `.anon-salt` | Secret salt for pseudonymisation (git-ignored). Delete it to get a completely new pseudonym space. |

Commit code and notebooks, not the generated data. The anonymised output is only
as safe as the redaction rules in the notebook — spot-check it before sharing.
