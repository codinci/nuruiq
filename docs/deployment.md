# Deployment and resources

Only local development is supported today. Nothing has been deployed.

## Resources

Development machine on 2026-12-28: 16 GB RAM (about 1 GB free), 12 threads, GTX 1650 with 4 GB, 90 GB of free disk. Docker has 7.7 GB, of which other projects used about 4.7 GB.

| Part | Memory | Basis |
|---|---|---|
| CMS stack, idle | 0.32 GB (limits total 0.96 GB) | Measured |
| PostgreSQL, Redis, API, one worker | about 1.3 GB | Estimate |
| OpenSearch, 512 MB heap | about 1.2 GB | Estimate |
| Portal in development mode | about 0.8 GB | Estimate |
| Prometheus, Grafana, tracing | about 0.7 GB | Estimate |
| Ollama, 3 to 4 billion parameters, 4-bit | about 3 GB of GPU memory | Estimate; runs on the host |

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

## Before a production deployment

- Set `CMS_BUILD_TARGET=prod`, `APP_ENV=prod`, `CMS_CONFIG_IMPORT=true` and the real host in `DRUPAL_TRUSTED_HOSTS`.
- Remove the bind mounts of `config/sync`, `modules/custom` and `scripts` in `compose.yaml`; the production image contains them.
- Terminate TLS at the proxy and forward the original scheme.
- Supply secrets as files, through `DB_PASSWORD_FILE`, `DRUPAL_HASH_SALT_FILE` and `DRUPAL_ADMIN_PASSWORD_FILE`.
- Run cron from a scheduler and remove `automated_cron`, which runs during page requests.
- Close the gaps marked "before production" in the [threat model](threat-model.md#accepted-for-now).

## Backup

Back up MariaDB and the `cms-private` volume at the same time; one without the other leaves broken references. Keep `DRUPAL_HASH_SALT`. This procedure has not been rehearsed (M7).
