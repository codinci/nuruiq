# Technology assessment

Checked on 2026-12-28 against Packagist, PyPI, npm and Docker Hub. Versions for later milestones are candidates; check them again when they are introduced.

## In use

| Component | Version | Licence | Why |
|---|---|---|---|
| Drupal | 11.5.1 | GPL-2.0+ | Security support until [December 2028](https://www.drupal.org/about/core/policies/core-release-cycles/schedule). See [ADR 2](adr/0002-drupal-11-5.md) |
| PHP | 8.5.14 | PHP-3.01 | Drupal 11.5 accepts 8.3 or later; Drupal 12 needs 8.5 |
| Drush | 15.0.1 | GPL-2.0+ | Adds commands to core's `dr`; the `drush` command itself is gone |
| MariaDB | 11.8.10 (LTS) | GPL-2.0 | Drupal 12 needs [10.11 or later](https://www.drupal.org/about/core/blog/announcing-drupal-1200-platform-requirements) |
| Nginx | 1.30.9 | BSD-2-Clause | Stable branch |
| Python | 3.13.18 | PSF-2.0 | Supported by every package used |
| FastAPI, Uvicorn, Pydantic | 0.169.1, 0.58, 2.14.4 | MIT, BSD, MIT | FastAPI is still 0.x, so it is pinned to the minor version |
| Celery, redis-py | 5.7.0, 8.2.1 | BSD, MIT | |
| SQLAlchemy, Alembic, psycopg | 2.1.10, 1.20.1, 3.3 | MIT, MIT, LGPL-3.0 | psycopg is used unmodified as a library, which the LGPL permits for MIT code |
| PostgreSQL | 18.7 | PostgreSQL | |
| Redis | 8.6.8 | RSALv2, SSPLv1 or AGPLv3 | Fine as an unmodified service. Valkey (BSD) is a compatible replacement if AGPL is a problem for adopters |
| pytest, Ruff, mypy, uv | see `uv.lock` | MIT, MIT, MIT, MIT or Apache-2.0 | Not in the production image, except uv |
| PHPUnit, PHPStan, Coder | from `drupal/core-dev` | BSD, MIT, GPL | Development image only |

No contributed Drupal modules are installed.

## Candidates

| Component | Version seen | Licence | Assessment |
|---|---|---|---|
| pypdf, pdfplumber | 7.4.2, 0.11.11 | BSD, MIT | Preferred for PDF |
| python-docx | 1.2.0 | MIT | Not used. It loads the whole document into memory, and leaves out tracked changes and text boxes without saying so. The Python standard library is enough |
| **PyMuPDF** | 2.3 | **AGPL or commercial** | Avoid: it would put its terms on the whole engine |
| OpenSearch | 3.10.1 | Apache-2.0 | Good, but the largest consumer of memory |
| Ollama | 0.40.26 on the host | MIT | Installed, with no models. Model licences vary; check each |
| Next.js, React, Tailwind | 16.5.3, 19.3.1, 4.3.5 | MIT | Good |
| TypeScript | 7.1.2 | Apache-2.0 | New major version; check lint and editor tooling in M4 |
| ECharts, TanStack Query | 6.1.0, 5.109.0 | Apache-2.0, MIT | Good |
| MapLibre GL | 6.23.1 | BSD-3-Clause | Good. Needs a tile source: self-host, since public tile servers restrict use |
| Prometheus, Grafana | | Apache-2.0, AGPLv3 | Fine as unmodified services |
