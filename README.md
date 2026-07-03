# qa_pipeline

Central, reusable CI for all of `@mtgiguere`'s repositories. The canonical
quality logic lives here once; every other repo calls it with a tiny caller
workflow. Fix a gate here → every repo inherits it on its next run.

## Reusable workflows

| Workflow | Purpose |
|----------|---------|
| `.github/workflows/python-qa.yml` | ruff lint + format, optional mypy, pytest + coverage, pip-audit. Supports `pip` **and** `uv`. |
| `.github/workflows/python-qa-postgres.yml` | Same as python-qa, plus a parameterized PostGIS/Postgres service + DB-init step, for repos whose tests need a live database. |
| `.github/workflows/node-qa.yml` | npm install, lint/test/build (each auto-skipped if the script is absent). For `etharchy` and the `web/`/`dashboard/` frontends. |
| `.github/workflows/security-qa.yml` | gitleaks secret scan + CodeQL SAST, standardized across every repo. |
| `.github/workflows/notebook-qa.yml` | nbqa ruff + nbstripout verify + optional nbmake execution. For the Jupyter-heavy repos. |
| `.github/workflows/mutation-qa.yml` | Nightly mutmut mutation testing, report-only. Enable only on repos at the coverage floor. |
| `.github/workflows/nightly-audit.yml` | Scheduled pip-audit that **opens a tracking issue** on newly-disclosed CVEs (vs. per-PR audit which fails the build). |

Plus `templates/dependabot-*.yml` — copy the matching one to each repo's
`.github/dependabot.yml` (Dependabot config is native and must live per-repo).

## Standards these encode

- **Coverage floor: 85%** everywhere. Repos not yet there set
  `enforce-coverage: false` (warns instead of failing) until they catch up.
- **pip or uv** per repo via `package-manager:` — no forced migration.
- **Security on every repo**, not just the two that have it today.

## Required caller permissions

`security-qa.yml` has **no** static `permissions:` block — it inherits the
caller's. (A static block caps job permissions and makes any caller that grants
less fail at startup, so the contract lives in the caller instead.) Grant:

```yaml
permissions:
  contents: read
  security-events: write   # CodeQL analyze
  pull-requests: write     # gitleaks PR scan/comment on PRIVATE repos
```

Public repos can run gitleaks with just `contents: read`; `pull-requests: write`
is only needed for gitleaks on private repos. Grant `security-events: write`
whenever CodeQL runs.

## How a caller repo uses it

Add `.github/workflows/qa.yml` to the target repo:

### Python repo on pip (e.g. groundshift)

```yaml
name: QA
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
jobs:
  python:
    uses: mtgiguere/qa_pipeline/.github/workflows/python-qa.yml@main
    with:
      package-manager: pip
      coverage-package: groundshift
      enforce-coverage: false   # grace period until at 85%
  security:
    uses: mtgiguere/qa_pipeline/.github/workflows/security-qa.yml@main
    with:
      codeql-languages: '["python"]'
```

### Python repo on uv with strict types (e.g. geo-fluid-dynamics-engine)

```yaml
jobs:
  python:
    uses: mtgiguere/qa_pipeline/.github/workflows/python-qa.yml@main
    with:
      package-manager: uv
      coverage-package: geofluid
      coverage-min: 90         # already above the floor — keep the higher bar
      run-mypy: true
  web:
    uses: mtgiguere/qa_pipeline/.github/workflows/node-qa.yml@main
    with:
      working-directory: web
      build-env: |
        VITE_MAPBOX_TOKEN=pk.ci-typecheck-placeholder
  security:
    uses: mtgiguere/qa_pipeline/.github/workflows/security-qa.yml@main
    with:
      codeql-languages: '["python","javascript"]'
```

### Pure-Node repo (e.g. etharchy)

```yaml
jobs:
  node:
    uses: mtgiguere/qa_pipeline/.github/workflows/node-qa.yml@main
  security:
    uses: mtgiguere/qa_pipeline/.github/workflows/security-qa.yml@main
    with:
      codeql-languages: '["javascript"]'
```

## Scheduled jobs (nightly)

Per-PR gates catch what *you* change; scheduled jobs catch what the world
changes underneath you — new CVEs, dependency drift, hollow tests. The reusable
workflow owns the logic; **the caller owns the triggers** (GitHub silently skips
`schedule:` on quiet repos, so pair cron with `push`/`workflow_dispatch`).

### Nightly audit + weekly mutation (e.g. geo-fluid)

```yaml
name: Scheduled QA
on:
  schedule:
    - cron: "0 5 * * *"    # nightly 05:00 UTC — newly-disclosed CVEs
    - cron: "0 6 * * 1"    # weekly Mon 06:00 UTC — mutation backstop
  push:
    branches: [main]        # so a quiet repo still runs
  workflow_dispatch:
jobs:
  audit:
    uses: mtgiguere/qa_pipeline/.github/workflows/nightly-audit.yml@main
    with:
      package-manager: uv
  mutation:
    if: github.event_name != 'schedule' || github.event.schedule == '0 6 * * 1'
    uses: mtgiguere/qa_pipeline/.github/workflows/mutation-qa.yml@main
    with:
      package-manager: uv
```

### Notebook QA (e.g. freshwater, geo-fluid)

```yaml
jobs:
  notebooks:
    uses: mtgiguere/qa_pipeline/.github/workflows/notebook-qa.yml@main
    with:
      package-manager: uv
      run-nbmake: false     # flip on once notebooks run without external data
```

## Python repo needing a database (e.g. asteroid_prospecting_atlas)

```yaml
jobs:
  python:
    uses: mtgiguere/qa_pipeline/.github/workflows/python-qa-postgres.yml@main
    with:
      package-manager: pip
      db-init-command: "python -m asteroid_atlas.db.init_db"
      # database-url / postgres-* default to the asteroid_atlas dev values;
      # override them for another repo's schema.
      enforce-coverage: false
  security:
    uses: mtgiguere/qa_pipeline/.github/workflows/security-qa.yml@main
    with:
      codeql-languages: '["python","javascript"]'
```

## Input reference

See the `on.workflow_call.inputs` block at the top of each workflow file — every
input is documented inline with its default.
