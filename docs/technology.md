# Technology assessment

Checked on 2026-12-28 against Packagist, PyPI, npm and Docker Hub. Versions for later milestones are candidates; check them again when they are introduced.

## In use

| Component | Version | Licence | Why |
|---|---|---|---|
| Drupal | 11.5.1 | GPL-2.0+ | Security support until [December 2028](https://www.drupal.org/about/core/policies/core-release-cycles/schedule). See [ADR 2](adr/0002-drupal-11-5.md) |
| PHP | 8.5.14 | PHP-3.01 | Drupal 11.5 accepts 8.3 or later; Drupal 12 needs 8.5 |
| Drush | 15.0.1 | GPL-2.0+ | Adds commands to core's `dr`; the `drush` command itself is gone |
| Simple OAuth | 6.1.5 | GPL-2.0+ | Signing in to the portal ([ADR 9](adr/0009-signing-in.md)). Brings Consumers 1.24 (GPL-2.0+), lcobucci/jwt 5.7 (BSD-3-Clause), and league/oauth2-server 9.5 with ten small packages (MIT) |
| MariaDB | 11.8.10 (LTS) | GPL-2.0 | Drupal 12 needs [10.11 or later](https://www.drupal.org/about/core/blog/announcing-drupal-1200-platform-requirements) |
| Nginx | 1.30.9 | BSD-2-Clause | Stable branch |
| Python | 3.13.18 | PSF-2.0 | Supported by every package used |
| FastAPI, Uvicorn, Pydantic | 0.169.1, 0.58, 2.14.4 | MIT, BSD, MIT | FastAPI is still 0.x, so it is pinned to the minor version |
| Celery, redis-py | 5.7.0, 8.2.1 | BSD, MIT | |
| SQLAlchemy, Alembic, psycopg | 2.1.10, 1.20.1, 3.3 | MIT, MIT, LGPL-3.0 | psycopg is used unmodified as a library, which the LGPL permits for MIT code |
| pdfminer.six | 20260107 | MIT | Reads PDF. The parser is written in Python. zlib and cryptography below it are native, so a hostile file can reach native code; the container of the worker limits what that could do. Brings cryptography 51.0 (Apache-2.0 or BSD), cffi 2.1 (MIT), pycparser 3.12 (BSD) and charset-normalizer 3.5 (MIT) |
| PostgreSQL | 18.7 | PostgreSQL | |
| Redis | 8.6.8 | RSALv2, SSPLv1 or AGPLv3 | Fine as an unmodified service. Valkey (BSD) is a compatible replacement if AGPL is a problem for adopters |
| OpenSearch | 3.10.1 | Apache-2.0 | Good, but the largest consumer of memory |
| httpx | 0.29 | BSD-3-Clause | Six requests to OpenSearch. Its own client is Apache-2.0, but brings gRPC and Protocol Buffers along |
| Ollama | 0.40.26 | MIT | Runs the language model, in a container of its own. The image has 8.7 GB |
| Granite 4.2, 3.7 billion parameters | `granite4.2:3b` | Apache-2.0 | Answers questions ([why this one](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md#why-this-model)). Any model in Ollama can take its place; check its licence |
| pytest, Ruff, mypy, uv | see `uv.lock` | MIT, MIT, MIT, MIT or Apache-2.0 | Not in the production image, except uv |
| PHPUnit, PHPStan, Coder | from `drupal/core-dev` | BSD, MIT, GPL | Development image only |
| Next.js, React | 16.5.3, 19.3.1 | MIT | The portal. Pages are made on the server |
| TypeScript, ESLint, Vitest | 6, 9, 5.1.2 | Apache-2.0, MIT, MIT | Checks of the portal |
| Playwright, axe-core | 1.66.1, 4.14.1 | Apache-2.0, MPL-2.0 | Browser and accessibility tests. Not in the product |

Simple OAuth and Consumers are the only contributed Drupal modules.

## Candidates

| Component | Version seen | Licence | Assessment |
|---|---|---|---|
| pypdf, pdfplumber | 7.4.2, 0.11.11 | BSD, MIT | Not used. pypdf does not give the place of each character. pdfplumber builds on pdfminer.six and adds pictures and PDFium, which are not needed |
| pypdfium2 (PDFium) | | BSD or Apache-2.0 | Not used in the product: native code on hostile files. Good for comparing results during development |
| i18n-iso-countries, iso-3166 | 4.4.0 (iso-3166) | MIT | Only their data: the codes and names in the list of places of the engine. No code of them runs. [Sources](https://github.com/codinci/data-intelligence-engine/blob/main/src/nuruiq_engine/reference/SOURCES.md) |
| python-docx | 1.2.0 | MIT | Not used. It loads the whole document into memory, and leaves out tracked changes and text boxes without saying so. The Python standard library is enough |
| **PyMuPDF** | 2.3 | **AGPL or commercial** | Avoid: it would put its terms on the whole engine |
| Tailwind | 4.3.5 | MIT | Not used. The portal needs one short stylesheet |
| TypeScript 7 | 7.1.2 | Apache-2.0 | Not yet. The portal uses 6, which the lint rules support |
| sharp | | Apache-2.0, with LGPL libvips | Comes with Next.js to resize pictures. Left out of the image, because the portal shows none |
| Natural Earth | 5.1.2 | Public domain | The outlines of the countries on the map. At 1:110 million, so small states are missing |
| ECharts, TanStack Query | 6.1.0, 5.109.0 | Apache-2.0, MIT | Not used. The server draws the few charts as SVG, and they work without scripts |
| MapLibre GL | 6.23.1 | BSD-3-Clause | Not used. The figures are about whole countries, so a drawing is enough. Streets or rivers would need it, with tiles of our own, since public tile servers restrict use |
| Prometheus, Grafana | | Apache-2.0, AGPLv3 | Fine as unmodified services |
