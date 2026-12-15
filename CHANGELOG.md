# Changelog

All notable changes to this project. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.0] - 2026-12-15

First release: Brazil's flight punctuality (ANAC's VRA data) in Oracle AI Database Free, from the raw
files to a star schema, with utPLSQL tests and a sample load in CI. The web application that reads it
is [aviation-otp-apex](https://github.com/Jano-Projects/aviation-otp-apex).

### Repository
- Contributing guide, security policy, code of conduct, issue and pull request templates.
- Dependabot keeps GitHub Actions and the Python packages up to date with one grouped pull request a month, merged
  automatically once CI passes.
- `tools/configure-github.sh`: repository settings as code (protected `main` and release tags,
  required CI checks, squash merges, secret scanning, CodeQL, labels).
- Social preview image in `docs/images/`.

### Changed (CI)
- `actions/checkout` v7 and `actions/setup-python` v7; the workflow token is read-only.

### Changed (documentation)
- README and `docker-compose.yml` name the database actually shipped by `gvenzl/oracle-free:23`:
  Oracle AI Database 26ai Free 23.26.3 (successor of 23ai), the version the project is tested with.

### Added (phase 2.2: star schema)
- `FACT_FLIGHT` (one row per flight, interval-partitioned by month, local indexes) with
  `DIM_DATE`, `DIM_HOUR`, `DIM_AIRLINE` and `DIM_AIRPORT` (surrogate keys, SCD type 1).
- `pkg_mart`: set-based calendar (Portuguese names, NLS-independent), dimension merges and an
  atomic month refresh, logged in `CORE_LOAD_RUN` as `MART YYYY-MM`; 9 utPLSQL tests.
- `python tasks.py mart`; `load` refreshes the star schema for the months it loads; `load-ref`
  updates the dimensions; `status` shows facts against flights.

### Fixed
- Fedora and other SELinux hosts: the folders shared with the database container are mounted
  with the `z` label, so the container can read the SQL scripts and the utPLSQL sources.

### Changed
- Installation guide covers Fedora (dnf, `wheel`, Docker CE, SELinux) next to Debian, and makes
  the Git identity step mandatory before the first commit.
- README links to the web app repository, aviation-otp-apex.

### Fixed (phase 2.2)
- Dimension primary keys are declared `RELY`, as required by the `RELY` foreign keys of
  `FACT_FLIGHT` (the first install stopped with ORA-25158).
- The install recompiles objects left invalid by an earlier step before checking for invalid
  objects, so an upgrade no longer reports a stale invalid test package.

### Added (phase 2.1: reference data)
- Airline and airport names from two sources with explicit precedence rules: ANAC statistics
  (official names in Portuguese, state, country) and OurAirports (official airport name, IATA,
  coordinates). New tables `REF_AIRLINE`, `REF_AIRPORT` and their staging tables.
- `pkg_ref_load` (merge, precedence, copy of names to the core dimensions) with 10 utPLSQL tests.
- `pkg_load_log`: the run log, now shared by every load package (refactored out of `pkg_vra_load`).
- `python tasks.py load-ref`; `load` now gives names to codes that new months add; `status`
  shows how many airlines and airports have a name.
- Streaming download for large files; 8 pytest tests for the reference readers.

### Changed
- README rewritten for first-time visitors: results, testing, documentation index, roadmap.
- Documentation reorganised: English reference in `docs/`, Portuguese guides in `docs/pt/`.

### Added
- `docs/architecture.md`: data model, PL/SQL API, load sequence and testing strategy.
- `docs/pt/como-funciona.md`: every file of the project explained (Portuguese).
- `CHANGELOG.md`.

### Removed
- A patch file committed to the repository root by mistake; `*.patch` is now ignored.

## [0.1.0] - 2026-11-09 (phase 1)

### Added
- Oracle Database 23ai Free in Docker (`docker-compose.yml`) and a cross-platform command
  runner (`tasks.py`).
- Staging and core schema, with `CORE_FLIGHT` interval-partitioned by month and delays as
  virtual columns.
- `pkg_vra_util` (parsing and validation rules) and `pkg_vra_load` (idempotent monthly load
  with audit log and reject table).
- Python loader for ANAC VRA files, supporting the current (2026) and legacy layouts.
- 18 utPLSQL tests, 15 pytest tests, and a GitHub Actions pipeline running both against a real
  Oracle container.

### Fixed
- utPLSQL and project scripts are now run from their own folders (the utPLSQL installer
  failed when started elsewhere); an incomplete utPLSQL install is detected and reinstalled.
- Audit rows created by unit tests are removed after the test run; `status` shows one decimal.
