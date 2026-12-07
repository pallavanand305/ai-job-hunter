# AI Job Hunter

A Python web application (FastAPI-style app served with Uvicorn) for job-hunting automation/assistance workflows.

## What it does

- Runs a web server via `run.py` (`uvicorn` serving `app.main:app`).
- Contains application code in `app/`, plus `scripts/`, `tests/`, and `data/` directories.
- Includes Dockerfile and Docker Compose for containerized execution.

## Tech stack

- Python
- Uvicorn / FastAPI-style app structure
- Docker / Docker Compose

## Project layout

- `app/` – application package
- `scripts/` – helper scripts
- `tests/` – tests
- `data/` – local data/assets
- `run.py` – local entry point
- `requirements.txt`, `requirements-optional.txt` – dependencies

## Setup

### Prerequisites

- Python 3.x

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optional:

```bash
pip install -r requirements-optional.txt
```

### Configure

```bash
copy .env.example .env
```

## Run

```bash
python run.py
```

## Usage example

After startup, open the local URL/port configured by `app.config.settings` (commonly `http://localhost:8000`).

```bash
curl http://localhost:8000/
```

## Tests

```bash
pytest
```
