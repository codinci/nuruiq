# Deployment and resources

Only local development is supported today. Nothing has been deployed.

## Resources

Development machine on 2026-12-28: 16 GB RAM (about 1 GB free), 12 threads, GTX 1650 with 4 GB, 90 GB of free disk. Docker has 7.7 GB, of which other projects used about 4.7 GB.

| Part | Memory | Basis |
|---|---|---|
| CMS stack, idle | 0.32 GB (limits total 0.96 GB) | Measured |
| Engine profile, idle: PostgreSQL, Redis, API, engine worker, CMS worker | 0.30 GB (limits total 1.3 GB) | Measured |
| OpenSearch, 512 MB heap | 1.0 GB (limit 1.25 GB) | Measured, with 34 reports |
| Portal, production image | 0.05 GB (limit 0.26 GB) | Measured |
| Prometheus, Grafana, tracing | about 0.7 GB | Estimate |
| Language model, 3.7 billion parameters, 4-bit | 1.6 GB (limit 3 GB), and 2.7 GB of the graphics card | Measured |

Each milestone adds its services behind a Compose profile: `engine`, `search`, `web`, `ai`, `monitoring`. The engine should fit beside your other projects. Adding OpenSearch probably means stopping some of them, or giving Docker more memory.

The development image is 1.5 GB on disk, the production image 1.2 GB.

## Start-up

`cms-init` runs before the CMS on every `docker compose up`:

| Database | Action |
|---|---|
| Empty | Install from `config/sync`, then seed reference terms |
| Installed, `CMS_CONFIG_IMPORT=false` | Database updates only. Keeps UI changes you have not exported |
| Installed, `CMS_CONFIG_IMPORT=true` | `dr deploy`: updates, configuration import, deploy hooks. **Discards** unexported changes |
| Tables, but no finished installation | Stops with an error. It never reinstalls over existing tables |

A first installation took 3 min 20 s on the busy development machine.

## Document processing

Compose starts it when `COMPOSE_PROFILES` in `.env` has `engine`, and the search when it has `search`; `.env.example` has both, and `web` for the portal at <http://localhost:8091>. Without it, published documents wait in the outbox and are sent once it runs.

An installation from before M2 needs new variables and the new module:

```sh
sh scripts/init-env.sh                             # adds missing variables, changes none
CMS_CONFIG_IMPORT=true docker compose up -d --build   # discards unexported configuration
```

| Task | Command |
|---|---|
| Follow the work | `docker compose logs -f cms-worker engine-worker` |
| See the state of all documents, and process one again | *Content → Processing* in the CMS (`/admin/content/documents`) |
| Process all failed documents again | `docker compose exec cms dr nuruiq:ingest:retry` |
| Process certain documents again, also ones published before M2 | `docker compose exec cms dr nuruiq:ingest:retry 12 15` |
| Find a document's request in all logs | Search for the `correlation_id` |

**Update from the first version of the engine** (before removals existed). The engine starts empty and receives all published documents again. Stop the old worker first, or it could deliver a document whose withdrawal the old CMS then forgets:

```sh
docker compose stop cms-worker
docker compose up -d --build --wait engine-api   # deletes what the engine holds
docker compose up -d --build                     # updates the CMS, then starts the worker
```

**After an update that adds a file format,** run `docker compose exec cms dr nuruiq:ingest:retry`. It processes the documents again that failed with `unsupported_format`.

**After the update that brings signing in,** run `sh scripts/init-env.sh` for the two new secrets, and start once with `CMS_CONFIG_IMPORT=true`. Drupal then sends all documents again, so that the engine learns whom they belong to. The search index is built anew; until then searches get `503`.

**Rotate the key** without an interruption: give the engine both, `ENGINE_INGESTION_KEYS=cms:OLD,cms2:NEW`; switch the CMS worker to `cms2`; then remove the old one. The Compose file has a single key, so locally just change it and restart.

`ENGINE_READER_KEYS` works the same way for `READER_SECRET`, with which the CMS signs who a reader is. After a change of `PORTAL_OAUTH_SECRET`, restart the CMS and the portal; everybody has to sign in again. So does deleting `private.key` and `public.key` in the volume `cms-keys`: `cms-init` makes new ones.

## Answers to questions

The profile `ai` is off by default. Turn it on in `.env`, after `sh scripts/init-env.sh` if the file is from before M5:

```sh
COMPOSE_PROFILES=engine,search,web,ai
MODEL_RUNTIME=nvidia    # not tried without such a graphics card; the engine waits 90 seconds for an answer
```

`docker compose up -d` then downloads 11 GB once. `docker compose logs -f model-download` shows how far it is. Until it is done, the page **Ask** says that there are no answers. After every start the model needs about three minutes more to load; `docker compose ps model` then says `healthy`.

## Before a production deployment

- Set `CMS_BUILD_TARGET=prod`, `APP_ENV=prod`, `CMS_CONFIG_IMPORT=true` and the real host in `DRUPAL_TRUSTED_HOSTS`.
- Remove the bind mounts of `config/sync`, `modules/custom` and `scripts` in `compose.yaml`; the production image contains them.
- Give the portal its own host name, and set `CMS_PUBLIC_URL` to the public address of the CMS: links to files lead there. Set `PORTAL_PUBLIC_URL` to that of the portal: the sources in an exported table lead there.
- With an `https` address in `PORTAL_PUBLIC_URL`, the cookie of the portal goes only over HTTPS. The CMS and the portal need different host names: a browser sends cookies to every port of one host.
- Terminate TLS at the proxy and forward the original scheme.
- Supply secrets as files, through `DB_PASSWORD_FILE`, `DRUPAL_HASH_SALT_FILE`, `DRUPAL_ADMIN_PASSWORD_FILE` and `INGESTION_SECRET_FILE`. The engine reads plain variables only.
- Run cron from a scheduler and remove `automated_cron`, which runs during page requests.
- Run `engine-worker` with `-B` in exactly one container. More workers must leave it out.
- Close the gaps marked "before production" in the [threat model](threat-model.md#accepted-for-now).

## Backup

The search index needs no backup. **When you restore PostgreSQL, delete the index before you start the engine.** It knows a later state, and could show what the restored one restricts. The engine then builds a new one, and searches get `503` until it is complete:

```sh
docker compose stop engine-api engine-worker
docker compose rm --stop --force opensearch
docker volume rm nuruiq_search-data
# restore PostgreSQL
docker compose up -d
```

Back up PostgreSQL too. The engine files can be sent again by the CMS. Redis needs no backup.

Back up MariaDB and the `cms-private` volume at the same time; one without the other leaves broken references. Keep `DRUPAL_HASH_SALT`. The volume `cms-keys` needs no backup: without it, everybody signs in again. This procedure has not been rehearsed (M7).
