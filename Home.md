# history-service-api

Cosmic Arcana history service (NestJS): the read side. Consumes spread.created and projects it into a denormalized spread history, once and only once, behind an inbox.

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  history_db[(history-db)]:::store
  history_service_api[history-service-api]
  redis[(redis)]:::store
  tarot_service_api[tarot-service-api]
  cosmic_arcana_storefront -->|HTTP| history_service_api
  history_service_api -->|SQL| history_db
  history_service_api -->|Redis| redis
  history_service_api -->|HTTP| tarot_service_api
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Calls

- `history-db` over SQL
- `redis` over Redis
- [tarot-service-api](https://github.com/Cosmic-Arcana/tarot-service-api/wiki) over HTTP

### Called by

- [cosmic-arcana-storefront](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/wiki) over HTTP

## Contracts

- Depends on [cosmic-arcana-sdk](https://github.com/Cosmic-Arcana/cosmic-arcana-sdk/wiki), asking for `^0.1.0` (runtime)

## Security and dependencies

Open Dependabot alerts: 2 critical, 3 high, 2 medium, 1 low.
Packages in GitHub's dependency graph: 847.

- [Security policy](https://github.com/Cosmic-Arcana/history-service-api/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/history-service-api/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/history-service-api/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
