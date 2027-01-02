<img src="assets/icon.svg" width="64" height="64" alt="">

# NuruIQ

An open-source platform that turns documents into searchable, structured data in which every figure can be traced to its source. Environmental intelligence is the first domain; the core is not specific to it.

**Status: M5 in progress.** A CSV, Word or PDF file published in the Drupal CMS is sent to the engine, which stores its text and looks for figures about eight environmental indicators. Each figure keeps its source. Doubtful ones wait until a person confirms or rejects them, and in new reports that is nearly all of them ([how good it is](docs/progress.md#how-good-it-is)). The public portal searches all public documents and shows the page of each passage. It lists the accepted figures with their source, and exports them. An overview, a map and charts compare countries. After signing in, people also find the restricted documents that their role allows. A local language model answers questions from the reports, always in the words of a report and with its page; this part is [optional](docs/deployment.md#answers-to-questions). See [PLAN.md](PLAN.md).

## Run it

Needs Docker with about 2.5 GB of free memory, and a POSIX shell (Git Bash on Windows).

```sh
git clone https://github.com/codinci/nuruiq.git && cd nuruiq
for service in cms engine infrastructure web; do
  git clone https://github.com/codinci/data-intelligence-$service.git
done
cd data-intelligence-infrastructure
sh scripts/init-env.sh          # writes .env with random secrets
docker compose up -d --build    # the first start installs Drupal; allow several minutes
```

The portal is at <http://localhost:8091>, and the CMS at <http://localhost:8090/user/login>. The user for both is `admin`; the password is `DRUPAL_ADMIN_PASSWORD` in `data-intelligence-infrastructure/.env`.

```sh
sh tests/smoke.sh                                # HTTP checks on the running stack
docker run --rm nuruiq/cms:dev phpunit           # isolated tests, no stack needed
sh ../data-intelligence-engine/scripts/test.sh   # the same for the engine
```

## Services

Each is an independent repository, checked out inside this directory ([why](docs/adr/0001-repository-layout.md)).

| Repository | Owns | State |
|---|---|---|
| [`data-intelligence-cms`](https://github.com/codinci/data-intelligence-cms) | Documents, editorial workflow, users, access decisions | Working |
| [`data-intelligence-infrastructure`](https://github.com/codinci/data-intelligence-infrastructure) | Compose stack, proxy, cross-service tests | Working |
| [`data-intelligence-engine`](https://github.com/codinci/data-intelligence-engine) | Extraction, indicators, search index, AI | Extraction, figures, search and answers work |
| [`data-intelligence-web`](https://github.com/codinci/data-intelligence-web) | Public portal | Search, document pages, figures, overview, comparison, questions and signing in work |

## Documentation

- [Architecture](docs/architecture.md), [API contracts](docs/api-contracts.md), [data model](docs/data-model.md)
- [Technology assessment](docs/technology.md), [decision records](docs/adr/)
- [Threat model](docs/threat-model.md), [testing strategy](docs/testing-strategy.md), [deployment and resources](docs/deployment.md)
- [Progress and test results](docs/progress.md), [learning notes](docs/learning-notes/)

## Licence

[MIT](LICENSE). Drupal, which the CMS runs on, is GPL-2.0-or-later and is not included in these repositories. If you distribute the two together, for example as an image, the GPL applies to the combination.
