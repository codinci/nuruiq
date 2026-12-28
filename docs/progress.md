# Progress

## M0 Discovery and architecture: done, 2026-12-28

The repository held only a README and an icon. The host has Docker 29, Compose 5, PHP 8.5, Node 22, Python 3.11 and Ollama without models. The scarce resource is memory ([resources](deployment.md#resources)).

Deliverables: [architecture](architecture.md) (diagram, responsibilities), [technology](technology.md), [data ownership](data-model.md), [contracts](api-contracts.md), [resources](deployment.md#resources), [backlog](../PLAN.md), [threat model](threat-model.md), [testing strategy](testing-strategy.md), [decisions](adr/).

## M1 Infrastructure and Drupal: done, 2026-12-28

### Implemented

- Compose stack: MariaDB, one-shot initialiser, CMS, Nginx. Development and production image targets.
- Installation from exported configuration; safe on restart; refuses to overwrite a damaged site.
- Six content types, 22 content fields, seven vocabularies, 287 seeded reference terms.
- Editorial workflow with five states and seven transitions; researcher, reviewer, editor and administrator roles.
- `nuruiq_core`: access grants, processing status store, reference data command, health check.
- PHPUnit suite, HTTP smoke test, CI workflow.

### Test results

Run on 2026-12-28 on the final code.

| Check | Result |
|---|---|
| PHPCS (Drupal, DrupalPractice) | Pass |
| PHPStan level 6 | Pass, no errors |
| PHPUnit | 36 tests, 245 assertions, pass, 1 min 45 s |
| Smoke test on a stack installed from empty volumes | 22 of 22 pass |
| `dr config:status` after installation | No differences |
| Restart; configuration deploy; refusal on an unfinished installation | Each behaves as documented |
| Fault injection: access rule disabled | 6 access tests fail, as they should |
| `composer audit` | No advisories |
| Production image | Builds; contains no PHPUnit; runs as `www-data` |
| actionlint | Pass |

**Not run:** the CI workflow on GitHub (no remote), any browser or accessibility test, any load test, the production image inside the stack.

### Defects found while testing

1. **Restricted documents were public after a clean installation.** Drupal's installer adds a grant opening every published node, and installing from configuration only flags that a rebuild is due. All 35 kernel tests passed; the smoke test failed. Fixed in `NuruiqCoreInstallHooks`, with a regression test.
2. Restarting the stack failed, because `dr updatedb` has no `--yes` option. A clean installation never reaches that line.
3. The guard against reinstalling did not trigger, because `dr` exits with 0 when Drupal cannot boot. It now asks the database.

### Known limitations

- An editor can alter the text in the step from Approved to Published ([threat model](threat-model.md#accepted-for-now)).
- Processing status always reads `not_submitted`; nothing sends documents until M2.
- Countries are not linked to regions.
- `field_key` is not enforced as unique or immutable in the form.
- `docker compose exec` skips the entrypoint, so `dr` there does not see secrets given as `_FILE`. This does not affect development, which uses plain variables.
- On Linux, exporting configuration from the container needs write permission for `www-data` on `config/sync`.

### Verify by hand

1. Start the stack as in the [README](../README.md) and sign in as `admin`.
2. At `/admin/people/create`, create one user each for Researcher, Reviewer and Editor.
3. As the researcher, add a Research Report with a PDF, keep Access level on Restricted, and save it as Editorial Review.
4. As the reviewer, open the report. There is no Edit tab. Approve it with the form on the page.
5. As the editor, edit the report and publish it.
6. In a private window, open the report and the file link. Both are refused.
7. As the editor, create a new draft with access level Public and take it through review again. The private window now shows it.

### Outstanding

The decisions listed in [PLAN.md](../PLAN.md#decisions-needed-from-you), then M2.
