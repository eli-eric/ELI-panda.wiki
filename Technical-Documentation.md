# Technical Documentation

Engineering-facing reference material for developers and operators of ELI PANDA.

Content is being authored module by module. The list below tracks what is published vs. still planned.

## Cross-cutting

- [**App architecture**](Technical-Documentation-App-architecture) — Next.js frontend, Neo4j backend, GraphQL layer, module organization, request lifecycle.
- [**Authentication**](Technical-Documentation-Authentication) — Microsoft Entra ID app registration, NextAuth, JWT/session shape, middleware role gates.
- [**Permissions model**](Technical-Documentation-Permissions-model) — `systems-view`, `systems-edit`, `admin`, per-module roles, `@authorization` rules, audit trail.
- [**Deployment & runbook**](Technical-Documentation-Deployment-runbook) — Azure Container Apps + Czechia compose, GitHub Actions, env vars, rollback, common failures.
- [**Local development & conventions**](Technical-Documentation-Local-development) — prereqs, common commands, lint/format/test setup, canonical patterns, troubleshooting.

## Modules

- [**Systems family**](Technical-Documentation-Systems-family) — `systemHierarchy`, `systems`, `systemItem`, `systemsRelations`, moving flows, `system-type-edit`.
- [**Catalogue & Items**](Technical-Documentation-Catalogue-and-items) — category hierarchy, three-layer property model, item form architecture, image manager v2, cross-module integration.
- [**Orders & Order Items**](Technical-Documentation-Orders-and-order-items) — order/line/service-line model, delivery flow, optimistic concurrency, form architecture.
- [**Services**](Technical-Documentation-Services) — `ServiceType` catalogue (REST) vs. graph-side `ServiceItem`, property-bag reuse, integration with orders.
- [**Room Cards**](Technical-Documentation-Room-cards) — `RoomCard` model, hall/dept contacts, operational-state audit, field-level edit gate.
- [**Codebooks**](Technical-Documentation-Codebooks) — generic codebook surface, `CODEBOOK` enum, REST-vs-schema duality, `/codebooks` admin UI, cross-module gotchas.
- [**Control Systems**](Technical-Documentation-Control-systems) — bulk system-code factory, Zod-first schemas, preview→create flow, REST endpoints.
- [**Zones**](Technical-Documentation-Zones) — `Zone` graph + `HAS_SUBZONE` self-reference, REST surface, CSV import, cross-module consumers.
- [**Publications**](Technical-Documentation-Publications) — `Publication` / `Researcher` / `Grant` (REST-only), media-type variants, RIV export, deprecation cluster.
- [**Administration (Users & Roles)**](Technical-Documentation-Administration) — `User` row-level `@authorization`, role assignment, profile pages, password handling.

## Other planned sections

- **Data model & migrations** — Neo4j schema migrations, codebooks, seeding.
- **Observability & monitoring** — logs, metrics, alerts, dashboards.

## In the meantime

If you need engineering details right now, the codebase itself is the authoritative source:

- **Source code:** <https://github.com/eli-eric/ELI-panda>
- **GraphQL schema:** [`src/server/apollo/schema.graphql`](https://github.com/eli-eric/ELI-panda/blob/dev/src/server/apollo/schema.graphql) — full entity and authorization rules.
- **Permissions today:** see *Access & Responsibilities* in each [User Guide](User-Guide) module page.
- **Repository conventions:** [`CLAUDE.md`](https://github.com/eli-eric/ELI-panda/blob/dev/CLAUDE.md) at the repo root summarizes coding style, build commands, and architecture.

## Contributing

Technical documentation lives alongside user docs in `docs/technical/` in the main repository. To add a section:

1. Create a new `.md` file under `docs/technical/`.
2. Open a pull request against `dev`.
3. On merge, the [GitHub wiki](https://github.com/eli-eric/ELI-panda/wiki) is automatically updated.
