# Development and testing strategy

## How work is done

Small vertical slices, each usable and tested. Configuration and contracts change together with the code. For Drupal: change it in the UI, export it, review the YAML diff.

## Layers

| Layer | Question it answers | Now | Later |
|---|---|---|---|
| Static | Is it well-formed and typed? | PHPCS (Drupal, DrupalPractice), PHPStan level 6, Ruff, mypy strict, ESLint, tsc, actionlint | |
| Isolated | Do our rules hold? | PHPUnit kernel tests on SQLite, loading the **exported** configuration; pytest with a real PostgreSQL and Redis; Vitest | |
| Contract | Do two services agree? | One signature vector, tested on both sides; the smoke test sends real documents | Shared examples of metadata |
| System | Does the assembled product work? | `tests/smoke.sh`: through the proxy, on a stack installed from nothing. Playwright with accessibility checks, on the portal with made-up services | |
| Quality | Are extraction and answers right? | 245 figures in 34 real reports, labelled by hand; CI fails if the published results are not those of the code. 62 questions with known answers, put to the real model by hand | A second reader |
| Load | Does it hold up? | | k6 (M7) |

Kernel tests load `config/sync` rather than fixtures of their own, so a wrong permission in the export fails a test.

The system layer is not optional. All 35 kernel tests passed while restricted documents were public on a real installation, because the installer creates a database row that kernel tests do not have.

## Rules

- An access rule needs a test for direct access **and** for a listing.
- A defect gets a test that fails without the fix.
- For a security rule, break the rule on purpose once and see the test fail.
- Record real results in [progress.md](progress.md), including failures and what was not run.
- Quality metrics are published as measured. A set that was used to improve the code says nothing about new documents: that takes a set that was labelled first and run once.

## Commands

```sh
docker run --rm nuruiq/cms:dev phpcs
docker run --rm nuruiq/cms:dev phpstan analyse --no-progress --memory-limit=1G
docker run --rm nuruiq/cms:dev phpunit
sh data-intelligence-engine/scripts/test.sh
sh data-intelligence-web/scripts/test.sh
sh data-intelligence-infrastructure/tests/smoke.sh
```

The first three test what was copied into the image, so rebuild after a change: `docker compose build cms-init`. The smoke test creates and deletes content whose name starts with `smoke-`.
