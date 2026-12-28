# Working on NuruIQ

Read [PLAN.md](PLAN.md) for the current milestone and the `AGENTS.md` of the service you are changing.

## Boundaries

- Each `data-intelligence-*` directory is an independent Git repository, ignored by this one ([ADR 1](docs/adr/0001-repository-layout.md)). Commit in the repository that owns the file. Do not import code or read files across them. Only `data-intelligence-infrastructure` may refer to its siblings, for builds and mounts.
- No service reads another service's database. They talk through [docs/api-contracts.md](docs/api-contracts.md); change that file in the same change as the code.
- The core never names an indicator, unit or domain. Those live in domain packs and reference data.

## Rules

- Never invent a statistic, a test result or a source.
- Visibility fails closed: if you cannot tell whether a document is public, it is restricted.
- Do not commit secrets, push, deploy, or delete volumes that hold real content without approval.
- Add a dependency only with the feature that needs it, and check its licence in [docs/technology.md](docs/technology.md).
- Record significant decisions in `docs/adr/`, and actual test output in [docs/progress.md](docs/progress.md).

## Before you finish

Run the checks of every service you touched, then `sh data-intelligence-infrastructure/tests/smoke.sh` on a stack installed from empty volumes. Isolated tests alone once missed a leak that only a real installation showed ([progress](docs/progress.md#defects-found-while-testing)).

## Roles

The brief defines ten roles (project manager, architect, Drupal, frontend, backend, data, AI, infrastructure, security, QA). They are review perspectives, applied one after another. Do not claim that a separate agent reviewed something unless one ran.
