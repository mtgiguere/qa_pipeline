# qa_pipeline

Central, reusable CI for all of `@mtgiguere`'s repositories. The canonical
quality logic lives here once; every other repo calls it with a tiny caller
workflow. Fix a gate here → every repo inherits it on its next run.

## Reusable workflows

| Workflow | Purpose |
|----------|---------|
| `.github/workflows/python-qa.yml` | ruff lint + format, optional mypy, pytest + coverage, pip-audit. Supports `pip` **and** `uv`. |
| `.github/workflows/node-qa.yml` | npm install, lint/test/build (each auto-skipped if the script is absent). For `etharchy` and the `web/`/`dashboard/` frontends. |
| `.github/workflows/security-qa.yml` | gitleaks secret scan + CodeQL SAST, standardized across every repo. |

## Standards these encode

- **Coverage floor: 85%** everywhere. Repos not yet there set
  `enforce-coverage: false` (warns instead of failing) until they catch up.
- **pip or uv** per repo via `package-manager:` — no forced migration.
- **Security on every repo**, not just the two that have it today.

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

## Known variant not yet covered

`asteroid_prospecting_atlas` needs a live PostGIS service and a DB-init step
before tests. Reusable workflows can't inject a `services:` block by input, so
that repo either keeps a dedicated test job or gets a `python-qa-postgres.yml`
variant. Flagged for a follow-up.

## Input reference

See the `on.workflow_call.inputs` block at the top of each workflow file — every
input is documented inline with its default.
