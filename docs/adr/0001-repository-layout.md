# 1. Independent repositories, checked out side by side

Status: accepted by the owner, December 2026.

## Decision

Each service is its own Git repository with its own licence, dependencies, tests and CI. This repository, `nuruiq`, holds what belongs to no single service: the plan, architecture, contracts, threat model and learning notes.

```text
nuruiq/                                this repository
├── docs/
├── data-intelligence-cms/             own repository, ignored here
├── data-intelligence-engine/          own repository, ignored here
├── data-intelligence-infrastructure/  own repository, ignored here
└── data-intelligence-web/             own repository, ignored here
```

The service repositories must sit next to each other, because Compose builds from `../data-intelligence-cms` and `../data-intelligence-engine`. They need not be inside this one.

## Alternatives

- **One repository.** One pull request could change a contract and both sides of it. The owner chose clear ownership and separate history instead.
- **Submodules.** They pin exact versions of each service, but every change needs a second commit here.

## Consequences

- A contract change spans repositories. Make it backward compatible, and merge the receiving side first.
- Each side tests its half of a contract against the same fixture, copied into both repositories.
- The integration workflow in the infrastructure repository tests the default branches together.
- Service documents refer to this repository by name, not by relative link.
