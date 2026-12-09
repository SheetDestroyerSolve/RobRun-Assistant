# RobRun-Assistant

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-4f46e5?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0891b2?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-db2777?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-b45309?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

**RobRun-Assistant** is a versatile, open‑source command‑line helper designed to streamline the automation of repetitive tasks, data processing pipelines, and system orchestration on Windows, macOS, and Linux platforms. Built with Python 3.10+ and leveraging a modular plug‑in architecture, the project enables developers, DevOps engineers, and power users to define, schedule, and monitor custom workflows without writing boilerplate code. The repository contains the core engine, a collection of ready‑to‑use adapters (e.g., file watchers, HTTP clients, database connectors), extensive documentation, and a suite of unit‑ and integration‑tests that guarantee reliability across diverse environments.

---

## Overview

RobRun‑Assistant was born out of the need for a **lightweight yet extensible** automation framework that could be adopted quickly by teams of any size. Unlike heavyweight orchestration platforms, RobRun‑Assistant runs locally, requires only a standard Python interpreter, and can be invoked directly from a terminal or integrated into CI/CD pipelines.

Key design goals include:

* **Readability** – configuration files are written in clear YAML/JSON, making them approachable for non‑programmers.
* **Extensibility** – plug‑ins follow a simple abstract base class, allowing third‑party contributors to add new capabilities without modifying the core.
* **Reliability** – each execution step is wrapped in robust error handling, automatic retries, and optional transactional roll‑backs.
* **Observability** – built‑in logging, optional Prometheus metrics, and a lightweight web UI provide real‑time insight into workflow progress.

Whether you need to batch‑rename files, pull data from a REST API, transform CSV records, or spin up Docker containers, RobRun‑Assistant gives you a consistent, reusable interface.

---

## Key Features

- **Modular Plug‑in System**
 - Core engine discovers plug‑ins via entry‑points or a configurable directory.
 - Plug‑ins can be written in pure Python or compiled extensions, and they automatically inherit logging and configuration conventions.

- **Declarative Workflow Definition**
 - Define complex pipelines using YAML or JSON.
 - Support for conditional branches, loops, and parallel execution blocks.

- **Cross‑Platform Compatibility**
 - Tested on Windows 10/11, macOS 12+, and major Linux distributions (Ubuntu, Fedora, Alpine).
 - Uses `pathlib` and platform‑agnostic subprocess handling to avoid OS‑specific pitfalls.

- **Robust Error Management**
 - Automatic retries with exponential back‑off.
 - Configurable fallback actions (e.g., send Slack alert, write to error queue).

- **Scheduling & Triggering**
 - Native cron‑like scheduler for recurring jobs.
 - File‑system watchers (via `watchdog`) and webhook listeners for event‑driven execution.

- **Observability & Reporting**
 - Structured JSON logs with optional log rotation.
 - Optional Prometheus exporter exposing metrics such as job duration, success/failure counts, and queue length.
 - Minimal web UI (Flask‑based) for real‑time status dashboards.

- **Secure Credential Handling**
 - Integration with OS keyrings, HashiCorp Vault, and environment‑variable secrets.
 - All credentials are never written to plain‑text configuration files.

- **Testing & CI Integration**
 - Comprehensive test suite using `pytest` and `tox`.
 - GitHub Actions workflow supplied for automated linting, testing, and release packaging.

---

## Configuration

RobRun‑Assistant relies on a hierarchical configuration model. The primary configuration file (`config.yaml` by default) resides at the repository root or in a user‑specified location via the `--config` CLI flag.

### Sample `config.yaml`

```yaml
# Global settings
logging:
 level: INFO
 format: "%(asctime)s | %(levelname)s | %(name)s | %(message)s"
 rotation:
    when: "midnight"
    backupCount: 7

metrics:
 enabled: true
 endpoint: "http://localhost:9090/metrics"

scheduler:
 timezone: "UTC"
 max_concurrent_jobs: 5

secrets:
 backend: "keyring" # options: keyring, env, vault
 vault:
    address: "https://vault.example.com"
    token_env: "VAULT_TOKEN"

# Workflow definitions
workflows:
 data_ingest:
    description: "Pull CSV from remote API, transform, and store in PostgreSQL"
    schedule: "0 */2 * * *"          # every 2 hours
    steps:
      - name: fetch
        plugin: http_fetch
        args:
          url: "https://api.example.com/data.csv"
          auth_token: "{{ secret('API_TOKEN') }}"
      - name: transform
        plugin: csv_transform
        args:
          delimiter: ","
          columns:
            - name: id
              type: int
            - name: value
              type: float
      - name: load
        plugin: pg_load
        args:
          connection: "{{ secret('PG_CONN') }}"
          table: "public.raw_data"
```

### Configuration Sections Explained

| Section | Purpose | Common Keys |
|---------|---------|-------------|
| `logging` | Controls log level, format, and rotation. | `level`, `format`, `rotation.when`, `rotation.backupCount` |
| `metrics` | Enables Prometheus exporter. | `enabled`, `endpoint` |
| `scheduler` | Global scheduler behavior. | `timezone`, `max_concurrent_jobs` |
| `secrets` | Declares which secret backend to use and its parameters. | `backend`, `vault.address`, `vault.token_env` |
| `workflows` | Container for all defined automation pipelines. | `description`, `schedule`, `steps` |

All values may be overridden at runtime using environment variables prefixed with `RR_` (e.g., `RR_LOGGING_LEVEL=DEBUG`). The configuration loader merges defaults, file‑based settings, and environment overrides in that order.

---

## Usage Steps

### 1. Install the Package

```bash
# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate

# Install from source
pip install -e .
```

The `-e` flag installs the project in editable mode, allowing you to modify source files without reinstalling.

### 2. Verify Installation

```bash
robrun --version
# Expected output: RobRun-Assistant 1.3.0
```

Run the built‑in self‑test to ensure all core components are functional:

```bash
robrun selftest
```

### 3. Prepare Configuration

Copy the example configuration and adapt it to your environment:

```bash
cp examples/config.yaml config.yaml
# Edit config.yaml with your preferred editor
```

If you need to store secrets, add them to your OS keyring or set environment variables as described in the **Secrets** section of the configuration guide.

### 4. Run a Workflow Manually

```bash
robrun run data_ingest --config config.yaml
```

The command prints a concise progress bar and logs detailed output to `logs/robrun.log`. Upon completion you will see a summary:

```
[INFO] Workflow 'data_ingest' completed successfully in 02:13.45
```

### 5. Schedule Automatic Execution

RobRun‑Assistant ships with its own lightweight scheduler. To start it as a background daemon:

```bash
robrun scheduler start --config config.yaml
```

The scheduler reads the `schedule` field of each workflow and triggers them according to the cron expression. It also respects the `max_concurrent_jobs` limit.

### 6. Monitor via Web UI (Optional)

If you enabled the `metrics` and `webui` options, launch the UI:

```bash
robrun webui --host 0.0.0.0 --port 8080
```

Navigate to `http://localhost:8080` to view running jobs, recent logs, and metric charts.

### 7. Integrate with CI/CD

Add the following snippet to a GitHub Actions workflow to execute a test workflow on every push:

```yaml
jobs:
 robrun-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.11"
      - name: Install RobRun-Assistant
        run: |
          python -m venv .venv
          source .venv/bin/activate
          pip install -e .
      - name: Run workflow
        run: |
          source .venv/bin/activate
          robrun run ci_demo --config .github/robrun-ci.yaml
```

---
