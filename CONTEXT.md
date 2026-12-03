# CONTEXT — Domain glossary

Cross-cutting domain vocabulary for ELI PANDA. Authoritative definitions live in the per-feature pages under [`docs/technical/`](Technical-Documentation); this file is a lightweight index so reviewers, AI agents, and new contributors can pick the right name without bouncing between pages.

When you sharpen a term during a design conversation, update both this file and the relevant per-feature page. Vocabulary drift across docs is the most common cause of repeat-suggested refactors.

## How to use this file

- **Pick names from here first** when proposing modules, hooks, or table columns.
- **Add an entry** the moment a design conversation names a concept that isn't already here. Keep entries short (one or two lines + a link to the page that owns the long definition).
- **Don't duplicate** the long-form definition. The per-feature page is the source of truth.

## Terms

> Each entry: short gloss → page that owns the full definition.

### Cross-cutting

- **Feature module** — a folder under `src/modules/<feature>/` containing `*.cont.tsx` + `*.comp.tsx` + hooks/queries/store/types. See [`app-architecture.md`](Technical-Documentation-App-architecture#module-organization).
- **Container / Component split** — `.cont.tsx` wires data, mutations, navigation; `.comp.tsx` is pure presentation. See [`app-architecture.md`](Technical-Documentation-App-architecture#module-organization).
- **PANDA API gateway** — external REST surface reached via `queryFetcher` / `queryMutate` against `PANDA_API_GW_URL`. See [`app-architecture.md`](Technical-Documentation-App-architecture#data-layer).
- **In-process GraphQL** — `/api/graphql` (Apollo + `@neo4j/graphql`); JWT-gated; schema in `src/server/apollo/schema.graphql`. See [`app-architecture.md`](Technical-Documentation-App-architecture#data-layer).
- **Dynamic modal system** — `useDynamicModalStore` + `DynamicModalProvider`; current modal surface. See [`app-architecture.md`](Technical-Documentation-App-architecture#app-shell).
- **Legacy modal system** — `ModalProvider` + `useModalStore` / `useModalFormStateStore` / `useModalGlobalStore`. Being retired.
- **Form Wizard V3** — multi-step RHF wizard in `src/modules/shared/form/wizardV3`. See the `wizard` skill.
- **`@authorization` directive** — per-entity JWT-gated rule in the GraphQL schema. See [`permissions-model.md`](Technical-Documentation-Permissions-model).
- **JWT role** — string entry in `session.user.roles` (e.g. `systems-view`, `systems-edit`, `admin`). See [`permissions-model.md`](Technical-Documentation-Permissions-model).
- **Per-system edit responsibility** — beyond the `systems-edit` role, is-the-user-responsible-for-*this*-system (direct responsible / `responsibleTeam` / ancestor). Backend `GET /system/{uid}/can-edit`. Implemented as a **soft lock**. See [`permissions-model.md`](Technical-Documentation-Permissions-model#per-system-edit-responsibility).
- **Soft lock** — editing a system you are not responsible for is allowed after a one-time confirmation per system and session (`confirmSystemEdit`); the API flags such changes `outsideResponsibility` in history. See [ADR 0002](Adr-0002-system-edit-soft-lock-and-rest-patch).
- **Recent visits** — per-user, browser-only (`localStorage`) list of system / order / catalogue item details the user opened; shown in the dashboard *Recently visited* section. See [`app-architecture.md`](Technical-Documentation-App-architecture#integration-points).
- **Codebook** — generic admin-managed reference list (`CODEBOOK` enum). See [`codebooks.md`](Technical-Documentation-Codebooks).

### Systems family

- **System** — facility item with hierarchy and relations. See [`systems-family/systems-overview.md`](Technical-Documentation-Systems-family-Systems-overview).
- **System hierarchy** — parent/child tree of systems. See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy).
- **Systems Explorer** — the three-panel tree / leaves / detail page at `/systems/explorer` (code module `systemHierarchy`; `/systems/hierarchy` redirects). See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy).
- **Edit System sheet** — the quick-edit side sheet (one column of collapsible sections) editing one system inline, shared with the explorer's tabs; replaced the device info overlay. See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy#edit-system-sheet).
- **Concurrency token** — a system's `lastUpdateTime`, sent with every write; a mismatch is `409 STALE`. See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy#mutations).
- **End system** — a system with no subsystems of its own that is not a *folder*; the API calls these *leaves*. Never shown in the hierarchy tree (which lists only folders and nodes that have children) — they live in the leaves table. See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy#direct-end-systems).
- **Folder** — a system with `isTreeNode = true`: always shown in the hierarchy tree, never in leaves lists, even without children. Set on create, by the detail switch, by *Convert to folder*, or automatically when a child is created under it. See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy#folders-istreenode).
- **Direct end systems** — the end systems hanging *immediately* below a node, as opposed to every end system anywhere beneath it. Surfaced by the *Direct only* checkbox (`?direct=1` → `directOnly=true`). See [`systems-family/system-hierarchy.md`](Technical-Documentation-Systems-family-System-hierarchy#direct-end-systems) and [ADR 0001](Adr-0001-direct-only-param-on-leaves-endpoint).
- **System item** — leaf attached to a system. The `systemItem` module / `/system/<uid>` page is **deprecated** — detail now lives in the Systems Explorer (`/systems/explorer?leaf=<uid>`). See [`systems-family/system-item.md`](Technical-Documentation-Systems-family-System-item).
- **System type** — schema/template that drives a system's editable fields. See [`systems-family/system-type-edit.md`](Technical-Documentation-Systems-family-System-type-edit).
- **Moving flow / Multi-move** — bulk re-parenting of systems. See [`systems-family/moving.md`](Technical-Documentation-Systems-family-Moving).
- **Relations / Spares** — non-hierarchical links between systems. See [`systems-family/relations-and-spares.md`](Technical-Documentation-Systems-family-Relations-and-spares).

### Catalogue & items

- **Catalogue category** — node in the category hierarchy.
- **Catalogue item** — purchasable thing; three-layer property model (category / type / instance). See [`catalogue-and-items.md`](Technical-Documentation-Catalogue-and-items).
- **Image manager v2** — current image-attachment subsystem.

### Orders

- **Order** — purchase header.
- **Order line / line item** — single purchasable entry on an order.
- **Service line** — service variant of an order line. See [`orders-and-order-items.md`](Technical-Documentation-Orders-and-order-items).
- **Delivery flow** — receive-against-line lifecycle. See [`orders-and-order-items.md`](Technical-Documentation-Orders-and-order-items).

### Services

- **ServiceType** — REST-side catalogue entry.
- **ServiceItem** — graph-side instance. See [`services.md`](Technical-Documentation-Services).

### Room cards

- **RoomCard** — operational record for a room. See [`room-cards.md`](Technical-Documentation-Room-cards).
- **Hall / department contact** — responsible person attached to a RoomCard.
- **Operational state** — audited status field on a RoomCard.

### Control systems

- **System code** — auto-generated identifier produced by the bulk factory. See [`control-systems.md`](Technical-Documentation-Control-systems).
- **Preview → Create flow** — two-stage creation pipeline for system codes.

### Zones

- **Zone** — graph node with `HAS_SUBZONE` self-reference. See [`zones.md`](Technical-Documentation-Zones).

### Publications

- **Publication / Researcher / Grant** — REST-only entities. See [`publications.md`](Technical-Documentation-Publications).
- **RIV export** — periodic report-generation flow.

### Administration

- **User** — `User` node with row-level `@authorization`. See [`administration.md`](Technical-Documentation-Administration).
- **Role** — see *JWT role* above.
- **Responsible team** — a `System`'s `responsibleTeam`. Now enforced for system edits (backend REST 403 + frontend guard) via [*Per-system edit responsibility*](#per-system-edit-responsibility); still policy-only at the GraphQL schema layer.

## See also

- [`docs/technical/README.md`](Technical-Documentation) — per-feature engineering pages (authoritative).
- [`docs/adr/README.md`](Adr) — architecture decision records.
- [`CLAUDE.md`](../CLAUDE.md) — coding conventions and canonical patterns.
- [`.agents/skills/improve-codebase-architecture/SKILL.md`](../.agents/skills/improve-codebase-architecture/SKILL.md) — uses this file as the domain-vocabulary source.
