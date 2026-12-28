<img src="assets/icon.svg" width="64" height="64" alt="">

# NuruIQ

An open-source platform that turns documents into searchable, structured data in which every figure can be traced to its source. Environmental intelligence is the first domain; the core is not specific to it.

**Status: M1 complete.** The Drupal CMS works: content model, editorial workflow, roles, access control and a reproducible Docker environment. Ingestion, extraction, search, the web portal and AI features are designed but not built. See [PLAN.md](PLAN.md).

## Run it

Needs Docker with about 1 GB of free memory, and a POSIX shell (Git Bash on Windows).

```sh
cd data-intelligence-infrastructure
sh scripts/init-env.sh          # writes .env with random secrets
docker compose up -d --build    # the first start installs Drupal; allow several minutes
```

Open <http://localhost:8090/user/login>. The user is `admin`; the password is `DRUPAL_ADMIN_PASSWORD` in `data-intelligence-infrastructure/.env`.

```sh
sh tests/smoke.sh                                # HTTP checks on the running stack
docker run --rm nuruiq/cms:dev phpunit           # isolated tests, no stack needed
```

## Services

Each is an independent repository, checked out inside this directory ([why](docs/adr/0001-repository-layout.md)).

| Repository | Owns | State |
|---|---|---|
| `data-intelligence-cms` | Documents, editorial workflow, users, access decisions | Working |
| `data-intelligence-infrastructure` | Compose stack, proxy, cross-service tests | Working for the CMS |
| `data-intelligence-engine` | Extraction, indicators, search index, AI | M2 |
| `data-intelligence-web` | Public portal | M4 |

## Documentation

- [Architecture](docs/architecture.md), [API contracts](docs/api-contracts.md), [data model](docs/data-model.md)
- [Technology assessment](docs/technology.md), [decision records](docs/adr/)
- [Threat model](docs/threat-model.md), [testing strategy](docs/testing-strategy.md), [deployment and resources](docs/deployment.md)
- [Progress and test results](docs/progress.md), [learning notes](docs/learning-notes/)

## Licence

[MIT](LICENSE). Drupal, which the CMS runs on, is GPL-2.0-or-later and is not included in these repositories.
